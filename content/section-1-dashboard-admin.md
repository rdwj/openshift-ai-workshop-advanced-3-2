# Section 1: Managing Administration Tasks from the OpenShift AI Dashboard

**Duration:** 75-100 minutes total

**Prerequisites verified before starting:**

- Each student has their own OpenShift cluster with RHOAI 3.2 installed
- Student is logged in as `admin1` (password: `wfcatalog`) for both the dashboard and `oc` CLI. This HTPasswd user was created by the setup playbook with cluster-admin privileges. We use `admin1` instead of `kubeadmin` because OpenShift maps `kubeadmin` to the internal identity `kube:admin`, and the colon in that name breaks group management commands like `oc adm groups add-users`.
- A GPU node (g6e.4xlarge) is provisioned and the NVIDIA GPU Operator is running
- The Section 1 prep playbook has been run, creating the `sample-project` namespace with a running `sample-workbench` Notebook
- Student has both the OpenShift AI dashboard and the OpenShift web console open in browser tabs

**Before beginning:** Confirm you can reach your OpenShift AI dashboard. Navigate to your cluster's URL and verify you see the dashboard landing page. If you see an authentication error, resolve it before proceeding -- everything in this section depends on dashboard access.

---

## Orientation: Touring the OpenShift and OpenShift AI Dashboards

**Duration:** 10-15 minutes

Before diving into administrative tasks, take a few minutes to get familiar with the two web interfaces you will use throughout this workshop: the **OpenShift web console** and the **OpenShift AI dashboard**. These are separate interfaces with different purposes.

### The OpenShift Web Console

Open the OpenShift web console (the URL typically looks like `https://console-openshift-console.apps.<cluster>.<domain>`). Log in as `admin1` / `wfcatalog`.

**Switch to the Administrator perspective** using the dropdown in the upper-left corner. This is where platform-level management happens.

**Explore the installed operators.** Navigate to **Operators > Installed Operators**. You should see several operators that were installed during cluster setup:

- **Node Feature Discovery** -- detects hardware features (GPUs, CPU flags) on nodes and labels them automatically
- **NVIDIA GPU Operator** -- installs GPU drivers, device plugins, and monitoring on GPU-capable nodes
- **Red Hat OpenShift AI** -- the main operator that manages the AI/ML platform (dashboards, workbenches, model serving, pipelines)
- **Web Terminal** -- provides a browser-based terminal directly in the OpenShift console

Click on **Red Hat OpenShift AI** to explore its components:

- **DataScienceCluster** (`default-dsc`) -- this is the central CR that controls which RHOAI components are enabled. Click on it and look at the `spec.components` section. You will see components like `dashboard`, `workbenches`, `kserve`, `modelregistry`, and others, each with a `managementState` of `Managed`, `Removed`, or `Unmanaged`. Throughout this workshop, you will modify some of these settings.
- **DSCInitialization** (`default-dsci`) -- handles one-time initialization tasks like monitoring configuration and service mesh setup. You generally do not need to edit this directly.

**Check the GPU node.** Navigate to **Compute > Nodes**. You should see your cluster nodes listed. One of them is a `g6e.4xlarge` instance -- this is your GPU node. Click on it and scroll to the **Allocated resources** section. You should see `nvidia.com/gpu` listed with a capacity of 1.

> **Note:** You can also verify this from the CLI:
> ```bash
> oc get nodes -l nvidia.com/gpu.present=true -o custom-columns='NAME:.metadata.name,GPU:.status.capacity.nvidia\.com/gpu'
> ```

**Check the ClusterPolicy.** Navigate to **Operators > Installed Operators > NVIDIA GPU Operator > ClusterPolicy**. Click on `gpu-cluster-policy`. Under the **Status** section, it should show `ready`. This confirms the GPU drivers, device plugin, and monitoring stack are all healthy.

### The OpenShift AI Dashboard

Now switch to the OpenShift AI dashboard (the URL typically looks like `https://rhods-dashboard-redhat-ods-applications.apps.<cluster>.<domain>`). If you are not already logged in, use `admin1` / `wfcatalog`.

**Walk through the left navigation.** As a cluster admin, you see the full menu:

| Section | Items | Purpose |
|---------|-------|---------|
| **Home** | -- | Landing page with quick links |
| **Projects** | -- | Data science projects (namespaces with workbenches, pipelines, models) |
| **AI hub** | Catalog, Registry, Deployments, Learning resources | Model discovery, registration, deployment tracking |
| **Applications** | Enabled, Explore | Third-party integrations and ISV partner tools |
| **Settings** | Cluster settings, Environment setup, Model resources and operations | Platform administration (this is where most of your work happens) |

**Explore the Settings sub-menus.** Click through each one to see what is available:

- **Cluster settings > General settings** -- model serving platforms, PVC size, idle timeout, tolerations, telemetry
- **Cluster settings > Storage classes** -- manage which storage classes are available to users
- **Environment setup > Workbench images** -- custom notebook images (currently empty)
- **Environment setup > Hardware profiles** -- resource profiles for workbenches and model serving (you should see `default-profile` and `NVIDIA GPU`)
- **Environment setup > Connection types** -- templates for external data connections (S3, databases, etc.)
- **Model resources and operations > Serving runtimes** -- model serving runtime configurations
- **Model resources and operations > AI registry settings** -- model registry instances
- **Model resources and operations > User management** -- admin and user group assignments

**What would a non-admin user see?** A user who is not a cluster-admin and is not a member of an admin group would see a reduced menu. They would not see **Settings** at all. They would see **Home**, **Projects** (only their own), **AI hub**, and **Applications**. They can create workbenches and deploy models within projects they have access to, but they cannot change platform-level configuration. This distinction between admin and user views is central to the access control exercises in the next topic.

> **Note:** You can test this yourself later in Topic 1 by restricting dashboard access to specific groups. When you assign a non-admin group, users in that group lose the Settings menu entirely.

---

## Topic 1: Overview of Dashboard Administration and User Access

**Duration:** 15-20 minutes

### Background

This topic establishes the mental model for the rest of the section. There are three key concepts: (1) the OpenShift AI dashboard is the primary admin interface, not the OpenShift web console; (2) the **Settings** menu is where most admin work happens; and (3) access control is group-based, not user-based.

The left navigation includes: **Home**, **Projects**, **AI hub** (Catalog, Registry, Deployments, Learning resources), **Applications** (Enabled, Explore), and **Settings**. The **Settings** menu only appears for users who are cluster-admin or members of the admin group -- group membership controls what users see.

The sub-menus under **Settings** are:

- **User management** -- controls who can access the dashboard and who gets admin rights
- **Cluster settings** -- cluster-wide policies (timeouts, PVC defaults, model serving, telemetry)
- **Environment setup** -- workbench images, connection types, and other environment configuration

The default access model: when RHOAI is first installed, all authenticated OpenShift users can access the dashboard and create data science projects. There are no restrictions. This is fine for small teams but becomes a problem at scale. The solution is group-based access control using two special groups:

- **rhods-admins** -- members see the Settings menu and can manage the platform
- **rhods-users** -- members can use the platform (create projects, workbenches, etc.)

When you assign specific groups to either role, only members of those groups get access. Everyone else is locked out. This is an important distinction: assigning groups is a restriction, not an expansion.

### Student Exercise: Explore the Settings Menu and Configure User Groups

**Step 1: Open the Settings menu.**

In the OpenShift AI dashboard, click **Settings** in the left navigation. You should see sub-menus organized into three groups: **Cluster settings** (General settings, Storage classes), **Environment setup** (Workbench images, Hardware profiles, Connection types), and **Model resources and operations** (Serving runtimes, AI registry settings, User management). Click through each one briefly to get oriented.

**Step 2: Examine the current User management configuration.**

Navigate to **Settings > User management**. You should see two sections:

- **Data science administrator groups** -- controls who gets admin access
- **Data science user groups** -- controls who gets user access

By default, both should show "All OpenShift users" or have no specific groups assigned. Note the current state before making changes.

**Step 3: View available groups from the CLI.**

Open a terminal and list the existing OpenShift groups:

```bash
oc get groups
```

If no custom groups exist yet, you may see an empty list or only system groups. That is expected on a fresh cluster.

**Step 4: Create test groups.**

Create two groups that we will use for access control:

```bash
oc adm groups new rhods-admins
oc adm groups new rhods-users
```

> **Note:** If the groups already exist, you will see an `AlreadyExists` error. That is expected -- proceed to the next step.

Add your admin user to the admins group:

```bash
oc adm groups add-users rhods-admins admin1
```

Verify the groups were created:

```bash
oc get groups
```

Expected output:

```
NAME            USERS
rhods-admins    admin1
rhods-users
```

**Step 5: Assign groups in the dashboard.**

Return to **Settings > User management**. Under **Data science administrator groups**, click the dropdown and select **rhods-admins**. Under **Data science user groups**, select **rhods-users**.

Click **Save changes**.

**Step 6: Verify the configuration.**

After saving, the dashboard should still be fully accessible to you because your user is in the `rhods-admins` group. If you were to log in as a user who is not in either group, that user would not see the dashboard at all.

To confirm the settings took effect, check the underlying configuration:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications -o jsonpath='{.spec.groupsConfig}' | python3 -m json.tool
```

Expected output (approximately):

```json
{
    "adminGroups": "rhods-admins",
    "allowedGroups": "rhods-users"
}
```

> **RHOAI 3.2 Auth CR migration:** In RHOAI 3.2, group configuration has migrated from `OdhDashboardConfig.spec.groupsConfig` to a separate `Auth` custom resource (`services.platform.opendatahub.io/v1alpha1`). The first patch to `groupsConfig` may succeed as a one-time migration, but subsequent patches will fail with an error pointing to the Auth resource. If the command above returns empty or an error, verify the groups through the Auth CR instead:
>
> ```bash
> oc get auth auth -n redhat-ods-applications -o yaml
> ```
>
> Look for `spec.adminGroups` and `spec.allowedGroups` in the output.

**Step 7: Restore open access.**

For the remaining exercises, we want all users to have access. Go back to **Settings > User management** and clear the group selections so it returns to the default (all authenticated users). Click **Save changes**.

### Troubleshooting

- **Settings menu missing after assigning groups:** If you accidentally removed yourself from the admin group before saving, you have locked yourself out of the admin UI. In RHOAI 3.2, group configuration is managed through the `Auth` CR. Fix this from the CLI:

  ```bash
  oc patch auth auth -n redhat-ods-applications \
    --type merge -p '{"spec":{"adminGroups":["system:authenticated"],"allowedGroups":["system:authenticated"]}}'
  ```

  If the Auth CR does not exist on your cluster (older RHOAI versions), fall back to patching the dashboard config:

  ```bash
  oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
    --type merge -p '{"spec":{"groupsConfig":{"adminGroups":"system:authenticated","allowedGroups":"system:authenticated"}}}'
  ```

  Then refresh the dashboard.

- **Groups not appearing in the dropdown:** The dashboard reads groups from the OpenShift OAuth system. If a group was just created, wait a few seconds and refresh the page. If it still does not appear, verify with `oc get groups` that it exists.

---

## Topic 2: Customizing the Dashboard and Importing Images

**Duration:** 15-20 minutes

### Background

This topic covers two related areas: configuring the dashboard's behavior through the `OdhDashboardConfig` custom resource, and importing custom workbench images that data scientists can use when creating workbenches.

`OdhDashboardConfig` is the central CR that controls what features are visible and enabled in the dashboard. It lives in the `redhat-ods-applications` namespace and is named `odh-dashboard-config`. While many settings are exposed through the Settings UI, some advanced options (like hiding specific menu items or disabling Tech Preview features) require editing this CR directly.

To view the current configuration:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications -o yaml
```

Key fields in the `spec` section: `dashboardConfig` contains boolean flags like `disableDistributedWorkloads`, `disableModelServing`, `disableFineTuning`, etc. Changing these hides or shows entire sections of the dashboard. This is a powerful tool for simplifying the UI for teams that only need a subset of features.

RHOAI ships with several built-in notebook images (Standard Data Science, PyTorch, TensorFlow, etc.), but organizations often need custom images with specific libraries, tools, or accelerator support. The dashboard provides a UI for importing these without writing YAML.

The image used in this exercise is an InstructLab workbench with code-server (VS Code in the browser) and CUDA support: `quay.io/rh-aiservices-bu/instructlab-workbench-code-server-cuda:0.21.0`. This is a real-world example of a custom image that bundles a specialized IDE with GPU libraries.

### Student Exercise: Explore the Dashboard Config and Import a Custom Image

**Step 1: View the current dashboard configuration.**

From the CLI, examine the dashboard config:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig}' | python3 -m json.tool
```

Review the output. Note which features are enabled and disabled. Common fields include:

- `disableModelServing` -- hides the model serving UI
- `disableDistributedWorkloads` -- hides distributed workload metrics
- `disablePipelines` -- hides the pipelines section
- `enablement` -- controls whether users can add ISV applications

> **Note:** On a fresh installation, you may see only a few fields. Fields like `disableModelServing` or `disableDistributedWorkloads` appear only after being explicitly set (either through the dashboard UI or a CLI patch). Their absence means the default value is in effect.

You do not need to change any of these now. This is for awareness -- you will use this in production to tailor the dashboard for your teams.

**Step 2: Navigate to the workbench images settings.**

In the dashboard, go to **Settings > Environment setup > Workbench images**.

This page manages **custom** workbench images only. On a fresh cluster, you will see "No custom workbench images" with a prompt to import one. The built-in images (Standard Data Science, CUDA, PyTorch, TensorFlow, etc.) are managed separately through ImageStreams in the `redhat-ods-applications` namespace and are always available in the workbench creation dropdown. This page is where you add your organization's own images alongside those defaults.

**Step 3: Import the InstructLab code-server image.**

Click the **Import new image** button. Fill in the form:

| Field | Value |
|---|---|
| **Image location** | `quay.io/rh-aiservices-bu/instructlab-workbench-code-server-cuda:0.21.0` |
| **Name** | `InstructLab Code Server` |
| **Description** | `InstructLab workbench with VS Code (code-server) and CUDA support for GPU-accelerated model customization` |

Under **Accelerator identifier**, if your cluster has a GPU node with the NVIDIA GPU Operator running, you can optionally add:

- Click **Add accelerator** (or the accelerator association field, if present)
- Enter `nvidia.com/gpu` as the accelerator identifier

This tells RHOAI that this image is designed to work with NVIDIA GPUs and will show the appropriate hardware profile options when a user selects this image.

Click **Import**.

**Step 4: Verify the imported image appears.**

After import, the image should appear in the **Workbench images** list with the name **InstructLab Code Server** and a green toggle indicating it is enabled.

Verify from the CLI that an ImageStream was created:

```bash
oc get imagestreams -n redhat-ods-applications | grep -i instructlab
```

Expected output (similar to):

```
instructlab-code-server   quay.io/rh-aiservices-bu/instructlab-workbench-code-server-cuda   0.21.0   ...
```

**Step 5: Confirm the image is available in workbench creation.**

Navigate to **Projects** and click into any project (or create a temporary one). Click **Create workbench**. In the **Image selection** dropdown, scroll down to find **InstructLab Code Server**. It should appear alongside the built-in images.

You do not need to actually create a workbench -- just confirm the image is selectable. Click **Cancel** to exit the form.

**Step 6 (Optional): Examine the OdhDashboardConfig for advanced customization.**

To see how feature flags work, here is how to disable a feature. For example, to hide the Distributed Workload Metrics section:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  --type merge -p '{"spec":{"dashboardConfig":{"disableDistributedWorkloads":true}}}'
```

Refresh the dashboard. Distributed workload features should no longer be visible in the dashboard. Re-enable it:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  --type merge -p '{"spec":{"dashboardConfig":{"disableDistributedWorkloads":false}}}'
```

This demonstrates the power of the `OdhDashboardConfig` CR for tailoring the user experience without changing any code.

### Troubleshooting

- **Image import fails with "unable to pull" error:** The dashboard validates the image URL during import. Ensure the image is publicly accessible or that a pull secret for the registry is configured on the cluster. For `quay.io` public images, no pull secret is needed.

- **Image does not appear in workbench creation dropdown:** The image may take a minute to propagate. Refresh the page. Also verify the image toggle is set to **Enabled** in **Settings > Environment setup > Workbench images**.

- **Accelerator association not available:** If the accelerator identifier field does not appear during import, you can associate the accelerator after import by clicking the image name in the Workbench images list and editing its details.

---

## Topic 3: Managing Storage Resources (PVC, Classes, Connections)

**Duration:** 15-20 minutes

### Background

This topic covers three related storage and connectivity concepts that admins manage through the dashboard: default PVC sizes, storage class configuration, and connection types.

When a user creates a workbench or adds cluster storage to a project, the default storage size is 20 GiB. Admins can change this default to match their organization's needs. This only affects new PVCs -- existing ones are not resized. Very large defaults can waste storage quota.

OpenShift clusters typically have one or more storage classes (e.g., `gp3-csi` on AWS). RHOAI lets admins control which storage classes are visible to users in the dashboard and set display names, descriptions, and access modes. Not all storage classes are appropriate for data science workloads -- for example, some may not support the access mode needed for shared workbenches.

Connections are how workbenches access external resources like S3 buckets, databases, or model registries. RHOAI ships with several pre-installed connection types (S3-compatible storage, URI, etc.). Admins can create custom connection types for organization-specific integrations. Connection types define the form fields that users fill in when creating a connection.

### Student Exercise: Configure PVC Defaults, Storage Classes, and Connection Types

**Step 1: View and adjust the default PVC size.**

Navigate to **Settings > Cluster settings**. Scroll to the **PVC size** section (labeled **Notebook PVC size** or **Default PVC size**).

Note the current default value (should be 20 GiB). Change it to **25 GiB** using the input field.

Click **Save changes**.

Verify from the CLI:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.notebookController.pvcSize}' && echo
```

Expected output:

```
25Gi
```

Now change it back to the default:

Set the value back to **20 GiB** in the dashboard and save. This confirms you can adjust and restore the setting.

**Step 2: Explore storage class settings.**

In **Settings > Cluster settings**, scroll to the **Storage classes** section. You should see the storage classes available on your cluster.

For an AWS-based cluster, you will likely see `gp3-csi` (or `gp2-csi`). Each storage class entry shows:

- **Enable/Disable toggle** -- controls whether this class appears in the dashboard
- **Display name** -- what users see
- **Description** -- optional help text
- **Access mode** -- RWO (ReadWriteOnce) or RWX (ReadWriteMany)

Note the default settings. If `gp3-csi` is present, click on it to expand its details and note the access mode. AWS EBS-backed classes typically support only RWO (a single node can mount the volume). RWX requires a shared filesystem like EFS or CephFS.

**Note:** If your cluster has an additional storage class (e.g., `efs-sc` for AWS EFS), you can enable it here and use it when RWX is useful (shared data across multiple workbenches). Do not enable RWX on a storage class that does not support it -- this will cause PVC binding failures.

**Step 3: Explore connection types.**

Navigate to **Settings > Environment setup > Connection types**. You should see several pre-installed connection types:

- **S3 compatible object storage** -- for S3/MinIO connections
- **URI** -- for generic URL-based connections
- **OCI compliant registry** -- for container/model registries

Click on **S3 compatible object storage** to view its details. Note the fields it defines: Access Key, Secret Key, Endpoint, Bucket, Region, etc. These fields become the form that users fill in when creating a connection of this type in their data science project.

**Step 4: Create a custom connection type.**

Click **Create connection type**. This opens a form builder where you define a new connection template.

Fill in the following:

| Field | Value |
|---|---|
| **Category** | Select **Object storage** (or create a new category) |
| **Name** | `Workshop Demo Connection` |
| **Description** | `A demonstration connection type for the workshop` |
| **Enable** | Toggle on |

Now add fields that users will see when creating this connection type. Click **Add field** and create these fields:

1. **Field name:** `API Endpoint`; **Type:** `Short text`; **Required:** Yes
2. **Field name:** `API Key`; **Type:** `Hidden` (password field); **Required:** Yes
3. **Field name:** `Project ID`; **Type:** `Short text`; **Required:** No

Click **Preview** to see what the connection form will look like to users. This preview shows the exact form that appears when a user creates a connection of this type.

Click **Create** to save the connection type.

**Step 5: Verify the new connection type.**

Navigate to any data science project. Click **Add connection** (or go to the connections tab). In the **Connection type** dropdown, you should see **Workshop Demo Connection** alongside the pre-installed types.

You do not need to actually create a connection -- just confirm the type is available. Click **Cancel** to exit.

**Step 6: Clean up the demo connection type.**

Return to **Settings > Environment setup > Connection types**. Find **Workshop Demo Connection**, click the kebab menu (three dots), and select **Delete**. Confirm the deletion.

### Troubleshooting

- **PVC size change not reflected in new workbenches:** The default PVC size applies at workbench creation time. If a workbench was created before the change, its existing PVC retains the old size. Only newly created workbenches pick up the new default.

- **Storage class toggle grayed out:** The default storage class cannot be disabled through the dashboard. If you need to change which class is default, do so from the OpenShift web console or CLI:

  ```bash
  oc annotate storageclass gp3-csi storageclass.kubernetes.io/is-default-class=true --overwrite
  ```

- **Custom connection type not appearing in projects:** Ensure the toggle is set to **Enabled** when creating the connection type. Disabled types do not appear in the connection creation form.

---

## Topic 4: Administering Workbenches and Cluster Policies

**Duration:** 15-20 minutes

### Background

This topic brings together workbench lifecycle management and cluster-wide policies. The Section 1 prep playbook has already created a `sample-project` namespace with a running `sample-workbench` Notebook, giving you something concrete to manage.

When a user with admin rights opens the dashboard, they can see workbenches across all projects, not just their own. This is critical for operations -- an admin may need to stop a runaway workbench consuming excessive GPU resources, or restart a workbench that has gotten into a bad state.

Idle workbench timeout is the most impactful cluster policy for cost management. GPU workbenches are expensive, and users often forget to stop them. The idle timeout automatically stops workbenches after a period of inactivity (no kernel activity, no terminal commands). The default is no timeout, meaning workbenches run indefinitely.

In Kubernetes, nodes can be "tainted" to repel pods that don't explicitly tolerate the taint. This is commonly used with GPU nodes -- you taint the GPU nodes so that only workloads that need GPUs (and declare a toleration) get scheduled there. RHOAI provides a dashboard setting to add tolerations to all notebook pods, which is simpler than requiring users to configure tolerations manually.

### Student Exercise: Manage Workbenches and Configure Cluster Policies

**Step 1: Verify the sample workbench is running.**

From the CLI, confirm that the prep playbook's workbench is up:

```bash
oc get notebooks -n sample-project
```

Expected output:

```
NAME               AGE
sample-workbench   ...
```

> **Note:** In RHOAI 3.2, the Notebook CRD does not include a `READY` printer column. You will see only `NAME` and `AGE` in the output. To check readiness, inspect the pod status instead.

Also check the pod:

```bash
oc get pods -n sample-project -l app=sample-workbench
```

You should see a pod in `Running` status.

**Step 2: Access the workbench administration view.**

In the OpenShift AI dashboard, navigate to **Projects**. You should see **sample-project** in the project list. Click into it.

Under the **Workbenches** tab, you should see **sample-workbench** with a green status indicator showing it is running.

> **Note on "Deleted" image labels:** You may see the workbench image column display "Deleted" even though the workbench is running fine. This happens when the workbench was created with a direct image reference rather than through the dashboard's ImageStream system. The dashboard cannot match the image to a known ImageStream, so it reports it as "Deleted." The workbench is fully functional — this is a cosmetic label, not an error. In production, you may encounter this with workbenches created programmatically (via YAML or automation) that reference images by URL instead of by ImageStream tag.

As a cluster admin, you have full control over this workbench even though it may have been created by a different user or automation.

**Step 3: Stop the sample workbench from the dashboard.**

Click the toggle switch next to the **sample-workbench** status to stop it. A confirmation dialog may appear. Confirm the action.

The status should change from **Running** to **Stopped**. This may take 15-30 seconds.

Verify from the CLI:

```bash
oc get pods -n sample-project -l app=sample-workbench
```

Expected output: No pods running (or a pod in `Terminating` state).

Also check the Notebook resource status:

```bash
oc get notebooks sample-workbench -n sample-project -o jsonpath='{.metadata.annotations.kubeflow-resource-stopped}' && echo
```

If the workbench was stopped through the dashboard, this annotation will contain a timestamp indicating when it was stopped.

**Step 4: Restart the workbench.**

Click the toggle switch again to restart the workbench. Wait for the status to return to **Running** (this may take 1-2 minutes as the pod starts and passes readiness probes).

Verify:

```bash
oc get pods -n sample-project -l app=sample-workbench
```

Expected output: A pod in `Running` status with `1/1` containers ready.

**Step 5: Configure idle workbench timeout.**

Navigate to **Settings > Cluster settings**. Scroll to the **Stop idle notebooks** section (may also be labeled **Idle workbench timeout**).

Enable the idle timeout toggle and set the value to **30 minutes**. This means any workbench with no activity for 30 minutes will be automatically stopped.

Click **Save changes**.

Verify the setting from the CLI:

```bash
oc get configmap notebook-controller-culler-config -n redhat-ods-applications \
  -o jsonpath='{.data}' && echo
```

> **Note:** In RHOAI 3.2, this ConfigMap may not exist. The idle timeout may be managed entirely through the `OdhDashboardConfig` CR or the `notebook-controller-config` ConfigMap. If the command above returns a `NotFound` error, use the fallback command below instead -- it is the reliable approach across versions.

If the ConfigMap does not exist, check the dashboard config CR directly:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.notebookController}' && echo
```

**Note:** The idle timeout mechanism works by monitoring kernel activity in Jupyter-based workbenches. Active kernels (running code, training models) prevent the timeout from triggering. However, an open browser tab alone does not count as activity -- having the tab open does not keep the workbench alive.

**Step 6: Add a toleration for GPU-tainted nodes.**

Navigate to **Settings > Cluster settings**. Scroll to the **Tolerations** section (may be labeled **Notebook pod tolerations**).

Click **Add toleration** and enter:

| Field | Value |
|---|---|
| **Key** | `nvidia.com/gpu` |
| **Operator** | `Exists` |
| **Effect** | `NoSchedule` |

Click **Save changes**.

This toleration will be added to all new notebook pods, allowing them to be scheduled on GPU-tainted nodes. Existing running workbenches are not affected -- only workbenches started after this change.

Verify the setting:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.notebookController.notebookTolerationSettings}' | python3 -m json.tool
```

> **Note:** If tolerations have not been configured yet, the jsonpath returns empty output, which causes `python3 -m json.tool` to fail with a parse error. This is harmless -- it just means no custom tolerations are set. You can omit the `| python3 -m json.tool` pipe to see the raw (possibly empty) output.

**Step 7: Verify the toleration in a running pod (optional).**

If you want to confirm tolerations are applied to notebook pods, restart the sample workbench (stop and start it via the dashboard), then inspect the pod:

```bash
oc get pod -n sample-project -l app=sample-workbench -o jsonpath='{.items[0].spec.tolerations}' | python3 -m json.tool
```

Look for the `nvidia.com/gpu` toleration in the output alongside the default Kubernetes tolerations.

### Troubleshooting

- **Workbench stuck in "Starting" state:** This usually means the pod cannot pull the image or cannot schedule (resource constraints). Check pod events:

  ```bash
  oc describe pod -n sample-project -l app=sample-workbench
  ```

  Look at the **Events** section at the bottom for error messages about image pulls, resource limits, or scheduling failures.

- **Idle timeout not stopping workbenches:** The culler runs on an interval and checks for activity. It may take slightly longer than the configured timeout to actually stop a workbench. Also note that workbenches with active kernel computations (even background ones) are not considered idle.

- **Toleration not appearing on new pods:** Ensure you saved the changes in **Settings > Cluster settings**. The toleration is injected by the notebook controller at pod creation time, so only workbenches started after the change will have it. Pre-existing running workbenches must be restarted.

- **sample-workbench not found:** If the prep playbook was not run or failed, you can manually create the workbench resources. The manifest is at `exercises/sample-workbench.yaml` in the workshop repository:

  ```bash
  oc apply -f exercises/sample-workbench.yaml
  ```

  Wait 2-3 minutes for the workbench pod to reach `Running` state.

---

## Topic 5: Telemetry and Usage Data Collection

**Duration:** 5-10 minutes

### Background

This is a short topic covering RHOAI's built-in telemetry. The key points are:

1. RHOAI collects anonymized usage data by default to help Red Hat improve the product.
2. The data includes metrics about which applications and features are used, deployment configurations, and image usage. It does not include personal data, notebook contents, model data, or connection credentials.
3. Data is sent to third-party analytics providers (Segment/equivalent).
4. Admins can disable this at any time with no impact on platform functionality.
5. Disconnected (air-gapped) environments have telemetry disabled by default since data cannot be sent.

The main reason to know about this is compliance. Organizations with strict data governance policies may require telemetry to be disabled. You should know where the toggle is and what it controls.

### Student Exercise: Check and Toggle Telemetry Settings

**Step 1: View the current telemetry status.**

Navigate to **Settings > Cluster settings**. Scroll to the **Usage data collection** section (may also be labeled **Allow collection of usage data**).

Note whether the toggle is currently enabled or disabled. On a standard installation, it is enabled by default.

**Step 2: Examine the setting from the CLI.**

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.disableTracking}' && echo
```

If the output is `false` or empty, telemetry is enabled. If `true`, telemetry is disabled.

**Step 3: Disable telemetry.**

Toggle the **Usage data collection** switch to **off** in the dashboard. Click **Save changes**.

Verify:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.disableTracking}' && echo
```

Expected output:

```
true
```

**Step 4: Re-enable telemetry.**

Toggle the switch back to **on** and save. This is the recommended default unless your organization's policy requires it to be off.

**Note:** Disabling telemetry has zero impact on platform functionality. No features are degraded or removed. The only consequence is that Red Hat receives less usage data, which is used for product improvement prioritization. For production environments, check with your organization's security and compliance team before making a decision.

### Troubleshooting

- **Toggle appears grayed out:** This should not happen for cluster admins. If it does, verify your user has admin access by checking **Settings > User management** or confirming your group membership with `oc get groups`.

---

## Section 1 Wrap-Up

### Summary

1. The OpenShift AI dashboard's **Settings** menu is the central hub for admin operations. Most day-to-day administrative tasks do not require the OpenShift web console or CLI.

2. Group-based access control via **rhods-admins** and **rhods-users** controls who can see and do what. The dashboard becomes invisible to users outside the configured groups.

3. Custom workbench images can be imported directly through the dashboard UI. The `OdhDashboardConfig` CR provides advanced control over which features and UI elements are visible.

4. Storage defaults (PVC size, storage classes) and connection types are managed through **Cluster settings** and **Environment setup** respectively. These affect the experience for all users creating new resources.

5. Workbench lifecycle management (start/stop/idle timeout) and tolerations for tainted nodes are critical for cost management and GPU scheduling.

6. Telemetry is a simple toggle with no functional impact -- decide based on organizational policy.

**Transition to Section 2:** The next section covers deeper administrative tasks using the CLI and YAML manifests, including user and group management at the OpenShift level, accelerator configuration, Kueue for workload scheduling, and more. The dashboard UI work in this section is the foundation; Section 2 adds the programmatic layer.
