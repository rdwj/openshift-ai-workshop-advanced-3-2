## Managing OpenShift AI -- Admin Tasks for Users, Resources, Accelerators, and Workloads

**Duration:** 90-120 minutes

**Description:**
As a cluster administrator, gain hands-on expertise in managing Red Hat OpenShift AI Self-Managed 3.2 at scale. This session covers essential admin operations to control access, customize environments, optimize hardware, enforce quotas on distributed workloads, integrate identity providers, and ensure data protection and observability.

**Audience:** Cluster administrators and DevOps engineers supporting data science/ML teams.

**Prerequisites (covered in Section 1 and prep playbook):**

- Each student has their own OpenShift cluster with RHOAI 3.2 installed
- `oc` CLI installed and authenticated as `admin1` (password: `wfcatalog`). We use this HTPasswd user instead of `kubeadmin` because OpenShift maps `kubeadmin` to `kube:admin` internally, and the colon breaks group management commands.
- GPU node (g6e.4xlarge) running with NFD + GPU Operator + ClusterPolicy applied
- The `my-project` namespace exists (created by prep playbook)
- An NVIDIA GPU HardwareProfile is already applied (from `exercises/hardware-profile-nvidia-gpu.yaml`)

**Key Outcomes:** By the end of this section, participants will be able to:

- Configure users and groups for secure multi-tenancy
- Enable and import custom notebook images
- Customize the OpenShift AI dashboard
- Verify accelerator detection and HardwareProfile configuration
- Set up Kueue for quota management and distributed workload scheduling
- Understand OIDC integration, backup strategies, and monitoring concepts

---

### Topic 1: Managing Users and Groups (15-20 min)

### Background

By default, every authenticated OpenShift user gets access to the OpenShift AI dashboard. This is fine for small teams, but in production you almost always want to restrict access using groups. The key concepts to understand before the exercise:

- **Default access:** All authenticated OpenShift users get basic dashboard access. Cluster admins automatically get full admin rights.
- **Group-based restriction:** Create groups like `rhods-users` (standard users) and `rhods-admins` (admin users), then configure the dashboard to use those groups instead of allowing all authenticated users.
- **User lifecycle:** When removing a user, always stop their workbenches first, back up any PVCs they own, then remove them from groups and clean up their resources (PVCs, ConfigMaps, Secrets).
- **Best practice:** Integrate with your identity provider's group sync (e.g., LDAP group sync) rather than managing group membership manually in production.

**Student Exercise: Create Groups and Configure Access**

1. **Create the admin and user groups:**

   ```bash
   oc adm groups new rhods-admins
   oc adm groups new rhods-users
   ```

   Expected output for each:

   ```
   group.user.openshift.io/rhods-admins created
   group.user.openshift.io/rhods-users created
   ```

2. **Add your user to both groups** (since you are the admin for this cluster):

   ```bash
   # Add yourself to the admin group
   oc adm groups add-users rhods-admins admin1

   # Add yourself to the user group as well
   oc adm groups add-users rhods-users admin1
   ```

3. **Verify group membership:**

   ```bash
   oc get groups
   ```

   Expected output:

   ```
   NAME           USERS
   rhods-admins   admin1
   rhods-users    admin1
   ```

4. **Configure the dashboard to use these groups.** Open the OpenShift AI dashboard and navigate to **Settings --> User management**. You will see two fields:

   - **Data science administrator groups** -- set this to `rhods-admins`
   - **Data science user groups** -- set this to `rhods-users`

   Click **Save** after making changes.

   Alternatively, you can patch the `OdhDashboardConfig` directly:

   ```bash
   oc patch odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications \
     --type merge \
     -p '{"spec":{"groupsConfig":{"adminGroups":"rhods-admins","allowedGroups":"rhods-users"}}}'
   ```

   > **Note (RHOAI 3.2):** In RHOAI 3.2, group configuration has migrated to the `Auth` custom resource. When you update groups through the dashboard UI, the changes are written to the `Auth` CR rather than `OdhDashboardConfig`. The `OdhDashboardConfig` patch above may still work for initial setup, but the `Auth` CR is the authoritative source. To patch groups via the `Auth` CR directly:
   >
   > ```bash
   > oc patch auth auth \
   >   --type merge \
   >   -p '{"spec":{"adminGroups":["rhods-admins"],"allowedGroups":["rhods-users"]}}'
   > ```

5. **Verify the change took effect:**

   First, check the `Auth` CR (the authoritative source in RHOAI 3.2):

   ```bash
   oc get auth auth -o yaml
   ```

   Look for the `adminGroups` and `allowedGroups` fields in the spec.

   You can also check the legacy `OdhDashboardConfig`:

   ```bash
   oc get odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications \
     -o jsonpath='{.spec.groupsConfig}' | python3 -m json.tool
   ```

   Expected output:

   ```json
   {
       "adminGroups": "rhods-admins",
       "allowedGroups": "rhods-users"
   }
   ```

6. **Refresh the OpenShift AI dashboard** in your browser and confirm you still have access. If you removed yourself from the groups, you would lose access -- this is why we added ourselves to both groups first.

**Troubleshooting:**

- If you lock yourself out of the dashboard, you can always fix it via `oc` since you are a cluster admin. Patch the `Auth` CR to restore access: `oc patch auth auth --type merge -p '{"spec":{"allowedGroups":["system:authenticated"]}}'`. You can also patch the `OdhDashboardConfig` as a fallback.
- Group changes can take 30-60 seconds to propagate. Refresh the dashboard and wait if access does not change immediately.
- If group changes made via the dashboard UI do not appear in `OdhDashboardConfig`, check the `Auth` CR instead: `oc get auth auth -o yaml`. In RHOAI 3.2, this is the authoritative source for group configuration.

---

### Topic 2: Enabling Custom Images in OpenShift AI (10-15 min)

### Background

The default notebook images cover common frameworks (PyTorch, TensorFlow, standard data science), but teams often need specific library versions, OS-level packages, or accelerator-specific tooling. Custom images let you provide those pre-built environments through the dashboard so data scientists can select them directly. Before importing a custom image, it must meet these compatibility requirements:

- **Non-root execution:** The image must run as UID 1001 (not root). OpenShift enforces this.
- **Working directory:** Use `/opt/app-root/src` as the home/working directory.
- **Health probes:** The image should respond on `/api` endpoints for liveness/readiness probes.
- **Base images:** Building on top of existing RHOAI notebook images is the easiest way to ensure compatibility.

The image used in this exercise is the InstructLab code-server with CUDA support:
`quay.io/rh-aiservices-bu/instructlab-workbench-code-server-cuda:0.21.0`

**Student Exercise: Import a Custom Image**

> **Note:** If you already imported this image in Section 1, skip to step 4 to verify it is still available. If you are starting fresh with this section, follow all steps.

1. **Open the OpenShift AI dashboard** and navigate to **Settings > Environment setup > Workbench images**.

2. **Click "Import new image"** and fill in:

   - **Image location:** `quay.io/rh-aiservices-bu/instructlab-workbench-code-server-cuda:0.21.0`
   - **Name:** `InstructLab Code Server`
   - **Description:** `InstructLab workbench with code-server IDE and CUDA GPU support`
   - **Software:** Add entries for `InstructLab` and `code-server`
   - **Packages:** Add entries for `CUDA` and `Python 3.11` (or whatever is relevant)

3. **Click Import.** The image should appear in the list of notebook images with its status showing as "Enabled".

4. **Verify the image is available.** Navigate to **Projects > my-project** and click **Create workbench**. In the **Notebook image** dropdown, you should see "InstructLab Code Server" as an option. Do not actually create a workbench -- just confirm the image appears in the list, then cancel.

5. **Verify via CLI** that the ImageStream was created:

   ```bash
   oc get imagestreams -n redhat-ods-applications | grep instructlab
   ```

   You should see an entry for the imported image.

   Look for the labels and annotations that make the image visible in the dashboard, including `opendatahub.io/notebook-image: "true"`.

**Troubleshooting:**

- If the image does not appear in the workbench creation dropdown, check that it shows as "Enabled" in **Settings > Environment setup > Workbench images**. You can toggle it off and on.
- If the import fails with a pull error, the image may require authentication. For public images like the one in this exercise, no credentials are needed.
- The `BYON` label (Bring Your Own Notebook) is automatically applied by the dashboard when you import via the UI.

---

### Topic 3: Managing Applications in the Dashboard (15-20 min)

### Background

The OpenShift AI dashboard is highly customizable through the `OdhDashboardConfig` custom resource. Nearly every dashboard feature can be toggled via this single resource. Key concepts:

- The `OdhDashboardConfig` CR named `odh-dashboard-config` lives in the `redhat-ods-applications` namespace.
- It controls feature flags, component visibility, and user-facing settings.
- Applications can be added via `OdhApplication` CRs, but you can prevent users from adding their own.
- Hiding defaults (e.g., the Jupyter tile) is done by toggling specific flags.
- Info panels and ISV partner badges can be shown or hidden.

**Student Exercise: Explore and Modify OdhDashboardConfig**

1. **Examine the current dashboard configuration:**

   ```bash
   oc get odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications -o yaml
   ```

   Take a moment to review the structure. The `spec` section contains feature flags like `dashboardConfig`, `notebookController`, and `groupsConfig`.

2. **Disable the ability for users to add applications.** This prevents non-admin users from adding ISV application tiles to the dashboard:

   ```bash
   oc patch odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications \
     --type merge \
     -p '{"spec":{"dashboardConfig":{"enablement":false}}}'
   ```

3. **Refresh the dashboard** and verify. The "Explore" page should no longer show enable buttons for ISV applications to non-admin users.

4. **Toggle the notebook controller visibility.** This controls whether the basic workbench creation tile is visible:

   ```bash
   # Check current state
   oc get odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications \
     -o jsonpath='{.spec.notebookController}' | python3 -m json.tool
   ```

5. **Experiment with disabling an info panel.** For example, to hide the "Getting Started" info resources:

   ```bash
   oc patch odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications \
     --type merge \
     -p '{"spec":{"dashboardConfig":{"disableInfo":true}}}'
   ```

   Refresh the dashboard and observe the change. The info panel on the home page should disappear.

6. **Re-enable the info panel** (so the dashboard is back to normal for later exercises):

   ```bash
   oc patch odhdashboardconfig odh-dashboard-config \
     -n redhat-ods-applications \
     --type merge \
     -p '{"spec":{"dashboardConfig":{"disableInfo":false}}}'
   ```

7. **Review available OdhApplication CRs** to see what application tiles exist:

   ```bash
   oc get odhapplications -n redhat-ods-applications
   ```

   Each of these corresponds to a tile in the dashboard's Explore or Enabled pages.

**Troubleshooting:**

- Dashboard changes from `OdhDashboardConfig` patches are usually reflected within a few seconds after a browser refresh. If changes do not appear, try a hard refresh (Ctrl+Shift+R / Cmd+Shift+R).
- If you accidentally break the dashboard config, you can restore it by examining the operator's default values. The RHOAI operator will reconcile certain fields back to defaults if they are removed entirely.
- Be careful with `notebookController.enabled: false` in a real environment -- it hides the ability to create workbenches from the dashboard entirely.

---

### Topic 4: Custom Deployment Resources and Accelerators (15-20 min)

### Background

The prep playbook has already created an NVIDIA GPU HardwareProfile and the GPU node is running. This topic is about verification and understanding rather than creation. The full chain works as follows: physical hardware (GPU on the node) is detected by NFD, managed by the GPU Operator, exposed via ClusterPolicy, and made selectable in the dashboard via a HardwareProfile.

Key concepts for HardwareProfiles:

- HardwareProfiles replaced the older AcceleratorProfile mechanism in RHOAI 3.x
- They define what hardware resources are available and how they appear in the dashboard
- They can include GPU counts, node selectors, and tolerations
- The `infrastructure.opendatahub.io/v1` API version is specific to OpenShift AI

**Student Exercise: Verify GPU Detection and HardwareProfile**

1. **Find the GPU node and verify NVIDIA GPU capacity:**

   ```bash
   oc get nodes -l nvidia.com/gpu.present=true
   ```

   You should see one node (the g6e.4xlarge instance). Now inspect its GPU capacity:

   ```bash
   oc get nodes -l nvidia.com/gpu.present=true \
     -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}gpu-capacity: {.status.capacity.nvidia\.com/gpu}{"\t"}gpu-allocatable: {.status.allocatable.nvidia\.com/gpu}{"\n"}{end}'
   ```

   Expected output shows 1 allocatable GPU:

   ```
   ip-10-x-x-x.ec2.internal   gpu-capacity: 1   gpu-allocatable: 1
   ```

2. **Get detailed GPU information from the node labels:**

   ```bash
   oc get nodes -l nvidia.com/gpu.present=true \
     -o jsonpath='{range .items[*]}Node: {.metadata.name}{"\n"}  GPU Product: {.metadata.labels.nvidia\.com/gpu\.product}{"\n"}  GPU Memory: {.metadata.labels.nvidia\.com/gpu\.memory}{"\n"}  CUDA Driver: {.metadata.labels.nvidia\.com/cuda\.driver\.major}{"\n"}{end}'
   ```

3. **Verify the NVIDIA ClusterPolicy is ready:**

   ```bash
   oc get clusterpolicy gpu-cluster-policy -o jsonpath='{.status.state}'
   ```

   Expected output: `ready`

4. **Examine the HardwareProfile that the prep playbook created:**

   ```bash
   oc get hardwareprofile nvidia-gpu \
     -n redhat-ods-applications -o yaml
   ```

   Review the key fields in the output:

   ```yaml
   apiVersion: infrastructure.opendatahub.io/v1
   kind: HardwareProfile
   metadata:
     name: nvidia-gpu
     namespace: redhat-ods-applications
     labels:
       app.opendatahub.io/hardwareprofile: "true"
     annotations:
       opendatahub.io/display-name: "NVIDIA GPU"
       opendatahub.io/description: "NVIDIA GPU accelerator for AI/ML workloads"
       opendatahub.io/disabled: "false"
   spec:
     identifiers:
       - displayName: CPU
         identifier: cpu
         defaultCount: 2
         maxCount: 8
         minCount: 1
         resourceType: CPU
       - displayName: Memory
         identifier: memory
         defaultCount: 8Gi
         maxCount: 32Gi
         minCount: 2Gi
         resourceType: Memory
       - displayName: GPU
         identifier: nvidia.com/gpu
         defaultCount: 1
         maxCount: 1
         minCount: 1
         resourceType: Accelerator
     scheduling:
       type: Node
       node:
         tolerations:
           - key: nvidia.com/gpu
             operator: Exists
             effect: NoSchedule
   ```

   Key things to note:
   - The `app.opendatahub.io/hardwareprofile: "true"` label makes it visible in the dashboard
   - Display name and description are in annotations, not spec fields
   - The `identifier: nvidia.com/gpu` maps to the Kubernetes extended resource
   - The `scheduling.node.tolerations` allow pods to schedule onto GPU nodes with a `NoSchedule` taint
   - `maxCount: 1` matches the single GPU on our g6e.4xlarge node
   - CPU and memory identifiers let users customize resource requests within the defined ranges

5. **Verify the HardwareProfile appears in the dashboard.** Navigate to **Settings > Environment setup > Hardware profiles** in the OpenShift AI dashboard. You should see "NVIDIA GPU" listed and enabled.

6. **Confirm the profile is selectable for workbenches.** Go to **Projects --> my-project --> Create workbench**. Under the **Hardware profile** section, you should see "NVIDIA GPU" as an option. Do not create a workbench -- just verify it appears, then cancel.

**Troubleshooting:**

- If `nvidia.com/gpu` does not appear in node capacity, check that the GPU Operator pods are running:

  ```bash
  oc get pods -n nvidia-gpu-operator
  ```

  All pods should be in `Running` or `Completed` state. Look for the `nvidia-driver-daemonset` and `nvidia-device-plugin-daemonset` pods specifically.

- If the HardwareProfile does not appear in the dashboard, verify the label is correct:

  ```bash
  oc get hardwareprofile nvidia-gpu -n redhat-ods-applications \
    -o jsonpath='{.metadata.labels.app\.opendatahub\.io/hardwareprofile}'
  ```

  It must return `true`.

- If the dashboard shows the profile but it is grayed out or unavailable when creating a workbench, check that `enabled: true` is set in the spec.

---

### Topic 5: Workload Resources with Kueue and Distributed Workloads (20-25 min)

### Background

This is the most hands-on topic in the section. You will enable Kueue, create all the queue resources, and verify everything works end to end. Here is the Kueue architecture:

- **Kueue** is a Kubernetes-native job queuing system that manages quotas, priorities, and fair scheduling for batch and AI/ML workloads.
- **ResourceFlavor** defines a type of resource (e.g., "default CPU/memory" or "GPU nodes with specific labels/tolerations").
- **ClusterQueue** is cluster-scoped and defines the total resource budget across flavors.
- **LocalQueue** is namespace-scoped and connects a project to a ClusterQueue, allowing workloads in that namespace to be admitted.
- Kueue is especially important for distributed workloads (Ray clusters, PyTorch distributed training) where multiple pods compete for GPU resources.

The flow is: Workload --> LocalQueue --> ClusterQueue --> ResourceFlavor --> actual cluster nodes.

**Student Exercise: Enable and Configure Kueue**

This is a full hands-on exercise. Follow each step carefully.

> **Working directory:** All `cat` and `oc apply -f` commands below use relative paths from the root of the `workshop-setup` repository. Make sure you are in that directory:
> ```bash
> cd ~/workshop-setup   # or wherever you cloned the repo
> ```

**Step 1a: Install the Kueue Operator.**

RHOAI 3.2 only supports `Unmanaged` and `Removed` states for the Kueue component -- it does not manage Kueue directly. You must install the Kueue operator separately from OperatorHub first.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-kueue-operator
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: kueue-operator
  namespace: openshift-kueue-operator
spec:
  targetNamespaces: []
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: kueue-operator
  namespace: openshift-kueue-operator
spec:
  channel: stable-v1.3
  installPlanApproval: Automatic
  name: kueue-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

Wait for the operator CSV to succeed:

```bash
oc get csv -n openshift-kueue-operator -w
```

Press Ctrl+C once it shows `Succeeded`.

**Step 1b: Enable Kueue in the DataScienceCluster.**

```bash
oc patch datasciencecluster default-dsc \
  --type merge \
  -p '{"spec":{"components":{"kueue":{"managementState":"Unmanaged"}}}}'
```

Expected output:

```
datasciencecluster.datasciencecluster.opendatahub.io/default-dsc patched
```

**Step 1c: Wait for the Kueue component to be ready.**

```bash
oc get kueue default-kueue -w
```

Press Ctrl+C once it shows a Ready status.

**Step 1d: Verify Kueue pods are running.**

```bash
oc get pods -n openshift-kueue-operator
```

Wait until you see pods in `Running` state. This may take 1-2 minutes.

> **Note:** Setting kueue to `Unmanaged` means the RHOAI operator will create supporting resources (default ResourceFlavor, ClusterQueue, LocalQueue) but delegates the actual Kueue workload management to the standalone operator. This is different from components like `dashboard` which support `Managed` state.

> **Note:** When Kueue is enabled, the RHOAI operator automatically creates default resources: a `default-flavor` ResourceFlavor, an `nvidia-gpu-flavor` ResourceFlavor, a `default` ClusterQueue, and a `default` LocalQueue. In the following steps, we create additional custom resources to understand how the pieces fit together. You may see these auto-created resources alongside the ones you create.

**Step 2: Create the ResourceFlavors.**

Review the resource flavor definitions. We are creating two flavors: one for general CPU/memory workloads and one for GPU workloads that targets nodes with NVIDIA GPUs.

```bash
cat exercises/kueue-resource-flavor.yaml
```

The file contains:

```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: default-flavor
spec: {}
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: gpu-flavor
spec:
  nodeLabels:
    nvidia.com/gpu.present: "true"
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
```

The `default-flavor` is a simple flavor with no constraints -- it matches any node. The `gpu-flavor` targets nodes labeled `nvidia.com/gpu.present=true` and includes a toleration for GPU node taints.

Apply the flavors:

```bash
oc apply -f exercises/kueue-resource-flavor.yaml
```

Expected output:

```
resourceflavor.kueue.x-k8s.io/default-flavor created
resourceflavor.kueue.x-k8s.io/gpu-flavor created
```

Verify:

```bash
oc get resourceflavors
```

**Step 3: Create the ClusterQueue.**

Review the ClusterQueue definition:

```bash
cat exercises/kueue-cluster-queue.yaml
```

The file contains:

```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: cluster-queue
spec:
  namespaceSelector: {}
  resourceGroups:
    - coveredResources: ["cpu", "memory"]
      flavors:
        - name: default-flavor
          resources:
            - name: "cpu"
              nominalQuota: 8
            - name: "memory"
              nominalQuota: 32Gi
    - coveredResources: ["nvidia.com/gpu"]
      flavors:
        - name: gpu-flavor
          resources:
            - name: "nvidia.com/gpu"
              nominalQuota: 1
```

Key things to note:
- `namespaceSelector: {}` means any namespace with a LocalQueue pointing here can use this ClusterQueue
- The CPU/memory resource group uses the `default-flavor` with a quota of 8 CPUs and 32Gi memory
- The GPU resource group uses the `gpu-flavor` with a quota of 1 GPU (matching our single GPU node)

Apply:

```bash
oc apply -f exercises/kueue-cluster-queue.yaml
```

Expected output:

```
clusterqueue.kueue.x-k8s.io/cluster-queue created
```

Verify the ClusterQueue is active:

```bash
oc get clusterqueue cluster-queue
```

The output should show the queue with `PENDING WORKLOADS` at 0 initially.

**Step 4: Create the LocalQueue in the my-project namespace.**

Review the LocalQueue definition:

```bash
cat exercises/kueue-local-queue.yaml
```

The file contains:

```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  name: local-queue
  namespace: my-project
  annotations:
    kueue.x-k8s.io/default-queue: "true"
spec:
  clusterQueue: cluster-queue
```

The `kueue.x-k8s.io/default-queue: "true"` annotation makes this the default queue for the `my-project` namespace, so workloads submitted without specifying a queue will automatically use it.

Apply:

```bash
oc apply -f exercises/kueue-local-queue.yaml
```

Expected output:

```
localqueue.kueue.x-k8s.io/local-queue created
```

**Step 5: Label the namespace for Kueue enforcement.**

This label tells Kueue to manage workloads in this namespace:

```bash
oc label namespace my-project kueue.openshift.io/managed=true
```

Verify:

```bash
oc get namespace my-project --show-labels | grep kueue
```

**Step 6: Enable Kueue visibility in the OpenShift AI dashboard.**

By default, the Kueue/distributed workloads UI may be hidden. Enable it:

```bash
oc patch odhdashboardconfig odh-dashboard-config \
  -n redhat-ods-applications \
  --type merge \
  -p '{"spec":{"dashboardConfig":{"disableDistributedWorkloads":false}}}'
```

**Step 7: Verify the full Kueue setup.**

Check all resources are in place:

```bash
echo "=== ResourceFlavors ==="
oc get resourceflavors

echo ""
echo "=== ClusterQueue ==="
oc get clusterqueue cluster-queue

echo ""
echo "=== LocalQueue ==="
oc get localqueue -n my-project

echo ""
echo "=== Namespace Label ==="
oc get namespace my-project -o jsonpath='{.metadata.labels.kueue\.openshift\.io/managed}'
echo ""
```

All resources should exist and the namespace label should return `true`.

Now verify from the dashboard. A **Distributed workload metrics** section should be visible in the OpenShift AI dashboard (the exact location may vary — check the left navigation or look within the project view). You should see the `cluster-queue` listed and the `my-project` project associated with it.

> **Note:** The dashboard location for distributed workload metrics may change depending on the RHOAI version. If students cannot find it, have them verify via CLI instead using the commands above.

**Troubleshooting:**

- **Kueue pods not starting:** Check the DataScienceCluster status:

  ```bash
  oc get datasciencecluster default-dsc \
    -o jsonpath='{.status.conditions}' | python3 -m json.tool
  ```

- **ClusterQueue shows as inactive:** Ensure the ResourceFlavors referenced in the ClusterQueue actually exist. The names must match exactly.

- **LocalQueue not admitting workloads:** Verify the namespace label is applied and the `clusterQueue` field in the LocalQueue spec matches the ClusterQueue name exactly (`cluster-queue`).

- **Webhook errors when submitting workloads:** The Kueue webhook may take a minute to become ready after enabling the component. Wait and retry.

- **Dashboard does not show distributed workloads section:** Confirm the patch was applied:

  ```bash
  oc get odhdashboardconfig odh-dashboard-config \
    -n redhat-ods-applications \
    -o jsonpath='{.spec.dashboardConfig.disableDistributedWorkloads}'
  ```

  Should return `false`.

---

### Topic 6: Configuring External OIDC Identity Providers and Data Backup (10-15 min)

### Context

This topic is **overview only** -- do not perform these steps on your cluster. The goal is awareness: understand what these capabilities are, when you would use them, and roughly how they are configured.

**OIDC Identity Providers (Technology Preview)**

OpenShift AI supports external OIDC identity providers as a Technology Preview feature in RHOAI 3.2. This is separate from OpenShift's built-in OAuth -- it allows OpenShift AI components (model serving endpoints, workbenches) to authenticate directly against an external IdP like Keycloak, Azure AD, or Okta. The configuration is done through a `GatewayConfig` patch on the Service Mesh or Authorino integration.

The following example illustrates the configuration -- **do not apply it**:

```yaml
# EXAMPLE ONLY - do not apply in this workshop
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayConfig
metadata:
  name: odh-gateway
  namespace: opendatahub-gateway
spec:
  oidc:
    issuerURL: "https://keycloak.example.com/realms/my-realm"
    clientID: "openshift-ai"
    clientSecretRef:
      name: oidc-client-secret
      namespace: opendatahub-gateway
```

Key points:

- The `issuerURL` points to the OIDC provider's discovery endpoint
- A Kubernetes Secret holds the client secret
- After configuration, you map IdP groups to OpenShift ClusterRoles (e.g., `odh-users`, `odh-admins`)
- This is Technology Preview -- not for production use yet, but important to understand for planning

**Data Backups with OADP**

OADP (OpenShift API for Data Protection) is the recommended approach for backing up OpenShift AI data. Critical data to back up includes PVCs (workbench data, pipeline artifacts), ConfigMaps, Secrets, and project-scoped CRs. Common backup scenarios include before removing a user, before upgrading RHOAI, before cluster migration, and as routine disaster recovery.

High-level workflow:

1. Install the OADP Operator from OperatorHub
2. Configure a `DataProtectionApplication` CR with an S3-compatible backup target
3. Create `Backup` CRs to snapshot specific namespaces or resources
4. Use `Restore` CRs to recover from backups

This is an operational best practice to implement in production clusters. We do not have time to set it up in this workshop, but the steps above provide the starting point.

**Monitoring and Observability (Brief Overview)**

- RHOAI integrates with OpenShift's built-in monitoring stack (Prometheus, Alertmanager).
- Observability settings are controlled through the `DataScienceClusterInitialization` (DSCI) CR.
- You can enable metrics collection for model serving, pipeline runs, and workbench usage.
- The DSCI CR supports configuring log levels for the operator:

  ```bash
  # Example: check current DSCI observability settings (do not modify)
  oc get dsci default-dsci \
    -o jsonpath='{.spec.monitoring}' | python3 -m json.tool
  ```

- For audit logging, OpenShift's built-in node logs capture API server audit events:

  ```bash
  # Example: view audit logs on a node (reference only)
  oc adm node-logs <node-name> --path=kube-apiserver/audit.log | tail -20
  ```

OIDC, OADP, and monitoring are topics you will likely implement post-workshop as you move toward production. The key takeaway is knowing these capabilities exist and where to find the documentation.

---

**Section 2 Summary**

At this point, you have completed the following hands-on work:

- Created user groups (`rhods-admins`, `rhods-users`) and configured dashboard access
- Imported a custom notebook image (InstructLab code-server with CUDA)
- Explored and modified the `OdhDashboardConfig` to control dashboard behavior
- Verified GPU detection, node capacity, and the NVIDIA GPU HardwareProfile
- Enabled Kueue and created the full queue hierarchy (ResourceFlavor, ClusterQueue, LocalQueue)
- Labeled the `my-project` namespace for Kueue enforcement

You also have an overview understanding of OIDC integration, OADP backups, and monitoring configuration for production readiness.

**Suggested break:** 10-15 minutes before proceeding to Section 3.
