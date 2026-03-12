<!--
title: "Running Windows Kubernetes Worker Nodes on VMware Tanzu Kubernetes Service (VKS)"
description: "Create a VMware Tanzu Kubernetes Service (VKS) cluster with Windows Server 2022 worker nodes, from OS image build to running containerized Windows workloads."
author: Julius Nicolescu
date: 2026-03-12
keywords: Kubernetes, VKS, vSphere Kubernetes Service, VMware Cloud Foundation, VCF 9, Kubernetes node image, vks-image-builder, kubernetes-image-builder, Tanzu Kubernetes Cluster
-->
# Running Windows Kubernetes Worker Nodes on VMware Tanzu Kubernetes Service (VKS)

This guide walks through creating a VMware Tanzu Kubernetes Service (VKS) cluster with Windows Server 2022 worker nodes, from OS image build to running containerized Windows workloads. It is the second part of a two-part series:

- **Part 1 — Build the Windows Node OS Image** (`vks-image-builder-windows2022`): Builds a VKS-compatible Windows Server 2022 node image using the Tanzu image builder and publishes it to the vSphere content library.
- **Part 2 — Create the Cluster and Deploy Windows Workloads** (this repo): Provisions a mixed-OS Kubernetes cluster (Linux control plane + Windows workers) and validates it with real Windows container workloads.

---

## Why Windows Worker Nodes?

Kubernetes has supported Windows worker nodes since v1.14, but operationalizing them in an enterprise vSphere environment requires more than just flipping a switch. Windows containers run on a fundamentally different kernel than Linux, which means:

- The OS image must be purpose-built for the Kubernetes runtime (containerd, kubelet, kube-proxy).
- Worker nodes carry a taint (`os=windows:NoSchedule`) to prevent Linux workloads from landing on them accidentally.
- Pods targeting Windows nodes must declare a `nodeSelector` **and** a matching toleration.
- Pod Security Standards and namespace labels behave the same way as on Linux — Windows is not an escape hatch.

VKS (VMware Kubernetes Service) handles the lifecycle complexity through Cluster API, letting you declare the entire cluster topology — including mixed OS pools — in a single manifest.

---

## Prerequisites

| Requirement | Detail |
|---|---|
| vSphere / VCF | Tanzu enabled, supervisor namespace `lab-namespace-01` provisioned |
| Content library | `vcf9-content-library` with the Windows Server 2022 node image published from Part 1 |
| Network | Pod CIDR `192.168.156.0/20` and service CIDR `10.96.0.0/12` routable and non-overlapping |
| Storage policy | `tanzu-storage-policy` available in the supervisor namespace |
| VM classes | `best-effort-medium` (control plane) and `best-effort-large` (Windows workers) available |
| Harbor registry | Private registry reachable from cluster nodes, CA certificate on hand |
| `kubectl` | Configured against the VKS supervisor cluster |

---

## Part 1 Reference — Building the Windows Node Image

Before creating the cluster you need a Windows Server 2022 node image in your vSphere content library. That process lives in the companion repository:

```
../vks-image-builder-windows2022
```

At a high level the image builder:
1. Provisions a temporary Windows Server 2022 VM.
2. Installs and configures containerd, kubelet, kube-proxy, and all required Windows features.
3. Runs Sysprep and seals the image.
4. Exports the OVA and imports it into the vSphere content library (`vcf9-content-library`) so VKS can discover it via the `run.tanzu.vmware.com/resolve-os-image` annotation at cluster creation time.

Once that image is in the library, come back here.

---

## Repository Contents

```
vks-create-cluster-windows2022/
├── create-dev-cluster-05.yaml          # Cluster API manifest — full cluster topology
├── dev-cluster-05-additional-ca.yaml   # Kubernetes Secret — Harbor registry CA certificate
├── sample-app.yaml                     # Test workload — ASP.NET Framework sample app
└── win-iis-lb.yaml                     # Test workload — Windows IIS web server
```

---

## Step 1 — Add the Harbor CA Certificate

If your cluster nodes need to pull images from a private Harbor registry secured with a custom CA, that certificate must be registered in the supervisor namespace **before** the cluster is created. VKS injects it into each node during bootstrap so containerd trusts the registry.

The secret lives in the same namespace as the cluster (`lab-namespace-01`):

```yaml
# dev-cluster-05-additional-ca.yaml
apiVersion: v1
kind: Secret
metadata:
  name: harbor-user-trusted-ca-secret
  namespace: lab-namespace-01
data:
  harbor-ca: <base64-encoded PEM certificate>
type: Opaque
```

Apply it first:

```bash
kubectl apply -f dev-cluster-05-additional-ca.yaml
```

Verify:

```bash
kubectl get secret harbor-user-trusted-ca-secret -n lab-namespace-01
```

---

## Step 2 — Create the Cluster

### Understanding the Cluster Manifest

The full cluster topology is declared in a single Cluster API `Cluster` object:

```yaml
# create-dev-cluster-05.yaml
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: dev-cluster-05
  namespace: lab-namespace-01
```

#### Network Configuration

```yaml
spec:
  clusterNetwork:
    pods:
      cidrBlocks:
        - 192.168.156.0/20      # 4094 pod IPs
    services:
      cidrBlocks:
        - 10.96.0.0/12          # 1,048,574 service IPs
    serviceDomain: cluster.local
```

These CIDRs must not overlap with your physical network or any other cluster. `/20` for pods gives you room to scale to many nodes without exhausting the space.

#### Cluster Class and Kubernetes Version

```yaml
  topology:
    class: builtin-generic-v3.5.0
    classNamespace: vmware-system-vks-public
    version: v1.34.1---vmware.1-vkr.5
```

`builtin-generic-v3.5.0` is the VMware-managed ClusterClass that encodes the opinionated defaults for VKS clusters. The version string `v1.34.1---vmware.1-vkr.5` maps to upstream Kubernetes 1.34.1 with VMware's patch set applied.

#### Global Variables

```yaml
    variables:
      - name: vsphereOptions
        value:
          persistentVolumes:
            defaultStorageClass: tanzu-storage-policy

      - name: kubernetes
        value:
          certificateRotation:
            enabled: true
            renewalDaysBeforeExpiry: 90
          security:
            podSecurityStandard:
              audit: restricted
              auditVersion: latest
              enforce: privileged
              enforceVersion: latest
              warn: privileged
              warnVersion: latest

      - name: vmClass
        value: best-effort-medium
      - name: storageClass
        value: tanzu-storage-policy
```

A few things worth noting:

- **Certificate rotation** is enabled at 90 days before expiry. In a production cluster this prevents the silent expiry that can take down a cluster overnight.
- **Pod Security Standards** are set at the cluster level. `enforce: privileged` may look permissive, but the intent here is to allow the Windows workloads (which often require `hostProcess` or elevated privileges) while still auditing against `restricted`. Individual namespaces can tighten this further.

#### Control Plane

```yaml
    controlPlane:
      replicas: 1
      metadata:
        annotations:
          run.tanzu.vmware.com/resolve-os-image: os-name=photon, content-library=vcf9-content-library
      variables:
        overrides:
          - name: volumes
            value:
              - name: containerd
                mountPath: /var/lib/containerd
                storageClass: tanzu-storage-policy
                capacity: 30Gi
```

The `resolve-os-image` annotation tells VKS to look up the latest Photon Linux image from `vcf9-content-library` at provisioning time. The `containerd` volume is a dedicated persistent disk mounted at the containerd data root — keeping container layers off the system disk prevents image pull storms from filling the OS volume.

#### Windows Worker Pool

```yaml
    workers:
      machineDeployments:
        - class: node-pool
          name: win2022
          replicas: 1
          metadata:
            annotations:
              run.tanzu.vmware.com/resolve-os-image: os-type=windows, content-library=vcf9-content-library
          variables:
            overrides:
              - name: vmClass
                value: best-effort-large
              - name: volumes
                value:
                  - name: containerd
                    mountPath: C:\ProgramData\containerd
                    storageClass: tanzu-storage-policy
                    capacity: 30Gi
```

The key differences from the Linux control plane:
- `os-type=windows` triggers resolution of the Windows Server 2022 image built in Part 1.
- The VM class is overridden to `best-effort-large` — Windows nodes need more CPU and RAM baseline than a Linux node.
- The containerd mount path is a Windows path (`C:\ProgramData\containerd`) while the volume name and storage class are identical — VKS handles the OS-specific formatting.

VKS automatically applies the `os=windows:NoSchedule` taint to all nodes in this pool. This ensures that no Linux workload accidentally lands on a Windows node (which would fail to start).

### Apply the Manifest

```bash
kubectl apply -f create-dev-cluster-05.yaml
```

### Monitor Cluster Provisioning

Watch the cluster come up. Provisioning typically takes 10–20 minutes depending on image download time and VM startup:

```bash
# Watch the overall cluster phase
kubectl get cluster dev-cluster-05 -n lab-namespace-01 -w

# Watch machine provisioning (control plane + workers)
kubectl get machines -n lab-namespace-01 -w

# Detailed status with conditions
kubectl describe cluster dev-cluster-05 -n lab-namespace-01
```

The cluster is ready when:
- `PHASE` is `Provisioned`
- All machines show `Running`

### Retrieve the Kubeconfig

```bash
kubectl get secret dev-cluster-05-kubeconfig \
  -n lab-namespace-01 \
  -o jsonpath='{.data.value}' | base64 -d > ~/.kube/dev-cluster-05.kubeconfig

export KUBECONFIG=~/.kube/dev-cluster-05.kubeconfig
```

### Verify the Cluster

```bash
kubectl get nodes -o wide
```

Expected output shows two nodes — a Linux control plane and a Windows worker:

```
NAME                                    STATUS   ROLES           AGE   VERSION               OS-IMAGE
dev-cluster-05-<hash>-control-plane-0   Ready    control-plane   10m   v1.34.1+vmware.1      VMware Photon OS
dev-cluster-05-win2022-<hash>-0         Ready    <none>          8m    v1.34.1+vmware.1      Windows Server 2022 Datacenter
```

Confirm the Windows node carries the expected taint:

```bash
kubectl describe node dev-cluster-05-win2022-<hash>-0 | grep -A5 Taints
```

```
Taints: os=windows:NoSchedule
```

---

## Step 3 — Validate with Windows Workloads

With the cluster running, deploy two real Windows container workloads to confirm the node is functional end-to-end: pulling images from the registry, starting containers, and serving traffic through a LoadBalancer service.

### How Windows Scheduling Works

Every Windows workload needs two things in its pod spec to land on the Windows node:

```yaml
spec:
  nodeSelector:
    kubernetes.io/os: windows          # "Only schedule me on Windows nodes"
  tolerations:
  - key: "os"
    operator: "Equal"
    value: "windows"
    effect: "NoSchedule"               # "I tolerate the Windows-only taint"
```

Without the `nodeSelector` the scheduler might place the pod on the Linux control plane (where a Windows container image will fail to run). Without the `toleration` the taint blocks scheduling entirely.

### Test 1 — ASP.NET Framework Sample App

This deploys Microsoft's official ASP.NET Framework sample from MCR onto the Windows node and exposes it via a LoadBalancer.

```bash
kubectl apply -f sample-app.yaml
```

`sample-app.yaml` creates:
- **Namespace** `sample-app` with pod security labels
- **Deployment** `sample` — 1 replica, image `mcr.microsoft.com/dotnet/framework/samples:aspnetapp`, resource limits of 1 CPU / 800 Mi memory
- **Service** `sample` — `LoadBalancer` on port 80

Wait for the pod to start (Windows container pulls are large — allow a few minutes):

```bash
kubectl get pods -n sample-app -w
```

Once `Running`, get the external IP:

```bash
kubectl get svc sample -n sample-app
```

```
NAME     TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)        AGE
sample   LoadBalancer   10.96.45.123   192.168.10.201   80:31234/TCP   2m
```

Open `http://192.168.10.201` in a browser or test with curl:

```bash
curl -s -o /dev/null -w "%{http_code}" http://192.168.10.201
# Expected: 200
```

### Test 2 — Windows IIS Web Server

This deploys a Windows Server Core IIS image — a lower-level test that confirms the Windows Server 2022 LTSC image layer compatibility with the node OS.

```bash
kubectl apply -f win-iis-lb.yaml
```

`win-iis-lb.yaml` creates:
- **Namespace** `win-iis` with pod security labels
- **Deployment** `win-iis` — 1 replica, image `mcr.microsoft.com/windows/servercore/iis:windowsservercore-ltsc2022`
- **Service** `win-iis` — `LoadBalancer` on port 80

The container image tag `windowsservercore-ltsc2022` must match the host OS version. Mismatches between container base image and node OS result in a `CreateContainerError`. The node image built in Part 1 is Windows Server 2022, so `ltsc2022` images are compatible.

```bash
kubectl get pods -n win-iis -w
kubectl get svc win-iis -n win-iis
```

```bash
curl -s -o /dev/null -w "%{http_code}" http://<EXTERNAL-IP>
# Expected: 200
```

### Verify Both Workloads Are Running on the Windows Node

```bash
kubectl get pods -n sample-app -o wide
kubectl get pods -n win-iis -o wide
```

Both pods should show the Windows node name in the `NODE` column, confirming that node selection, toleration, and image pull all worked correctly.

---

## Key Design Decisions

### Dedicated Containerd Volume

Both the control plane and the Windows worker have a separate 30 Gi persistent disk for containerd at the OS-appropriate path. This is critical for Windows nodes because Windows container base images (Server Core, Nano Server) are large — often 4–8 GB per layer. Without a dedicated volume, large image pulls can exhaust the system disk and render the node unschedulable.

### Windows Taint Isolation

The `os=windows:NoSchedule` taint is automatically applied by VKS to every node in the `win2022` machine deployment. This means:
- Linux system pods (CNI, metrics-server, etc.) that don't tolerate the taint will never land on Windows nodes.
- Only workloads that explicitly opt in with a matching toleration can be scheduled there.
- You don't need to worry about a misconfigured Linux pod crashing because it ended up on a Windows node.

### Pod Security Standards at the Cluster Level

The cluster-level `podSecurityStandard` configuration sets a baseline for all namespaces. Individual namespaces (like `sample-app` and `win-iis`) carry their own labels that can match or override the cluster default. The `privileged` enforce level for Windows workloads is intentional — Windows containers frequently require capabilities that the `restricted` profile disallows.

### OS Image Resolution via Annotation

Rather than hardcoding an image UUID, the `run.tanzu.vmware.com/resolve-os-image` annotation performs a lookup in the specified content library at cluster provisioning time. This means updating the node image (e.g., for a security patch) is a matter of publishing a new image to the library and triggering a rolling node replacement — no manifest changes required.

---

## Troubleshooting

**Node stuck in `Provisioning`**
Check if the content library has the Windows image: `os-type=windows` must resolve in `vcf9-content-library`. If the image build from Part 1 didn't complete, the node machine will stay in `WaitingForInfrastructure`.

**Pod stuck in `ContainerCreating` on Windows node**
Usually a registry TLS issue. Confirm the `harbor-user-trusted-ca-secret` was applied before cluster creation and that the CA data is a valid base64-encoded PEM certificate.

**`CreateContainerError` on IIS pod**
Container OS version mismatch. The `windowsservercore-ltsc2022` image requires a host running Windows Server 2022. Verify the node image with `kubectl describe node <windows-node> | grep "OS Image"`.

**LoadBalancer service stuck in `<pending>`**
The supervisor namespace must have a network range allocated for LoadBalancer IPs. Check with your vSphere admin that an IP pool is assigned to `lab-namespace-01`.

---

## What's Next

- **Scale the Windows worker pool**: Edit `replicas` in the `win2022` machineDeployment and re-apply the manifest.
- **Add a second Windows node pool**: Duplicate the `machineDeployments` entry with a different VM class or node image to support heterogeneous Windows workloads.
- **Enable Windows HostProcess containers**: For node-level DaemonSets (logging agents, monitoring) that need to run on Windows nodes, explore the `hostProcess: true` pod spec option introduced in Kubernetes 1.26.
- **Persistent storage for Windows workloads**: Add a `PersistentVolumeClaim` backed by `tanzu-storage-policy` to a Windows deployment — the CSI driver handles Windows volume mounting automatically.
