# OpenShift AI 3.2 Advanced Administration Workshop

Hands-on lab content for the OpenShift AI 3.2 advanced administration workshop. This workshop covers platform administration tasks for cluster administrators and DevOps engineers managing Red Hat OpenShift AI at scale.

## Workshop Modules

### Section 1: Managing Administration Tasks from the OpenShift AI Dashboard

**Duration:** 75-100 minutes

A UI-focused session covering dashboard administration, user/group access control, custom workbench images, storage management, workbench lifecycle, and telemetry.

[Start Section 1](content/section-1-dashboard-admin.md)

### Section 2: Managing OpenShift AI -- Admin Tasks for Users, Resources, Accelerators, and Workloads

**Duration:** 90-120 minutes

A CLI and YAML-focused session covering user/group management, custom images, dashboard application configuration, GPU accelerator verification, Kueue workload scheduling, and an overview of OIDC/backup/monitoring capabilities.

[Start Section 2](content/section-2-admin-tasks.md)

## Prerequisites

Each student needs:

- An OpenShift 4.x cluster with Red Hat OpenShift AI 3.2 installed (one cluster per student)
- A GPU node (e.g., g6e.4xlarge) with the NVIDIA GPU Operator and Node Feature Discovery running
- Login credentials for `admin1` (an HTPasswd user with cluster-admin privileges)
- The `oc` CLI installed and authenticated
- A web browser with access to both the OpenShift web console and the OpenShift AI dashboard

Your instructor will provide the cluster URL and credentials before the session begins.

## Exercise Files

The `exercises/` directory contains YAML manifests referenced in the lab exercises:

| File | Used in | Purpose |
|------|---------|---------|
| `hardware-profile-nvidia-gpu.yaml` | Section 2, Topic 4 | NVIDIA GPU HardwareProfile (pre-applied by cluster setup) |
| `kueue-resource-flavor.yaml` | Section 2, Topic 5 | ResourceFlavors for CPU and GPU workloads |
| `kueue-cluster-queue.yaml` | Section 2, Topic 5 | ClusterQueue with CPU, memory, and GPU quotas |
| `kueue-local-queue.yaml` | Section 2, Topic 5 | LocalQueue for the `my-project` namespace |

To use these files, clone this repository to your workstation:

```bash
git clone https://github.com/redhat-ai-americas/openshift-ai-workshop-advanced-3-2.git
cd openshift-ai-workshop-advanced-3-2
```

## For Instructors

Cluster provisioning and setup automation is maintained in a separate repository. If you are setting up clusters for this workshop, contact the workshop organizer for access to the setup tooling.
