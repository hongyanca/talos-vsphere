## Install Talos Linux on VMware vSphere

https://docs.siderolabs.com/talos/v1.14/getting-started/getting-started

https://docs.siderolabs.com/talos/v1.14/platform-specific-installations/virtualized-platforms/vmware

### Install `talosctl`

Install `talosctl` on macOS or Linux via Homebrew (see the [talosctl installation guide](https://docs.siderolabs.com/talos/v1.14/getting-started/talosctl) for other platforms):

```shell
brew tap siderolabs/tap
brew trust siderolabs/tap
brew install siderolabs/tap/talosctl
```

Or install `talosctl` to `/usr/local/bin/talosctl`:

```shell
curl -sL https://talos.dev/install | sh
```

Install `kubectl`. https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

```shell
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
```

Or [install `kubectl` using native package management](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-native-package-management)

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubectl
```

### Create the Machine Configuration Files

This example creates a cluster with 3 control plane nodes and 3 worker nodes. All nodes use static IP addresses.

```
cp-1      10.1.1.11
cp-2      10.1.1.12
cp-3      10.1.1.13
worker-1  10.1.1.21
worker-2  10.1.1.22
worker-3  10.1.1.23
```

Install `govc` cli to `/usr/local/bin/`. https://github.com/vmware/govmomi/tree/main/govc#installation

```shell
curl -L -o - "https://github.com/vmware/govmomi/releases/latest/download/govc_$(uname -s)_$(uname -m).tar.gz" | tar -C /usr/local/bin -xvzf - govc
```

First, download `cp.patch.yaml` to your local machine and edit the VIP to match your chosen IP. You can do this by issuing:

```shell
curl -fsSLO https://raw.githubusercontent.com/siderolabs/docs/main/static/talos/v1.14/vmware/cp.patch.yaml
```

The downloaded `cp.patch.yaml` looks like this:

```yaml
apiVersion: v1alpha1
kind: Layer2VIPConfig
name: <VIP>
link: eth0
```

Set a static IP for control plane VM `cp-1`, set a custom hostname, replace `<VIP>` with IP address `10.1.1.10`, and configure `cp.patch.yaml` to [deploy Cilium](https://docs.siderolabs.com/kubernetes-guides/cni/deploying-cilium) without `kube-proxy`.

> [!NOTE]
>
> Starting with Talos v1.14, `talosctl gen config` generates multi-document machine configurations by default (`HostnameConfig`, `LinkConfig`, `ResolverConfig`, `KubeFlannelCNIConfig`, `KubeProxyConfig`, etc.). Deprecated `v1alpha1` fields (such as `/cluster/network/cni` and `/cluster/proxy`) are mutually exclusive with their replacement documents and will be rejected if both are set.

```yaml
apiVersion: v1alpha1
kind: Layer2VIPConfig
name: 10.1.1.10
link: eth0
---
apiVersion: v1alpha1
kind: HostnameConfig
$patch: delete
---
apiVersion: v1alpha1
kind: HostnameConfig
hostname: cp-1
---
apiVersion: v1alpha1
kind: LinkConfig
name: eth0
up: true
addresses:
  - address: 10.1.1.11/16
routes:
  - gateway: 10.1.0.1
---
apiVersion: v1alpha1
kind: ResolverConfig
nameservers:
  - address: 1.1.1.1
---
apiVersion: v1alpha1
kind: KubeFlannelCNIConfig
$patch: delete
---
apiVersion: v1alpha1
kind: KubeProxyConfig
enabled: false
```

With the patch in hand, generate machine configs with:

```shell
talosctl gen config <cluster-name> <cluster-endpoint> --config-patch-control-plane @cp.patch.yaml
```

Generate config for a cluster named `vsphere-k8s`, cluster-endpoint at `<VIP>:6443`:

```
talosctl gen config vsphere-k8s https://10.1.1.10:6443 --config-patch-control-plane @cp.patch.yaml

generating PKI and tokens
Created ~/talos-vsphere/controlplane.yaml
Created ~/talos-vsphere/worker.yaml
Created ~/talos-vsphere/talosconfig
```

Create config yaml files from `controlplane.yaml` and `worker.yaml`

```
cp controlplane.yaml controlplane-1.yaml
cp controlplane.yaml controlplane-2.yaml
cp controlplane.yaml controlplane-3.yaml
cp worker.yaml worker-1.yaml
cp worker.yaml worker-2.yaml
cp worker.yaml worker-3.yaml
```

Keep `controlplane-1.yaml` as is.

Modify `controlplane-2.yaml` to update `hostname` in `HostnameConfig` (`cp-2`) and `address` in `LinkConfig` (`10.1.1.12/16`):

![cp2-net-config](./README.assets/cp2-net-config.webp) 

Modify `controlplane-3.yaml` to update `hostname` in `HostnameConfig` (`cp-3`) and `address` in `LinkConfig` (`10.1.1.13/16`).

Modify `worker-1.yaml`, `worker-2.yaml`, and `worker-3.yaml` to set each worker node's static hostname and IP address: replace `auto: stable` in the generated `HostnameConfig` document with `hostname: worker-x`, and append a `LinkConfig` document (and optionally `nameservers` under the existing `ResolverConfig` document):

```yaml
# worker-1.yaml
# Update the existing HostnameConfig document:
apiVersion: v1alpha1
kind: HostnameConfig
hostname: worker-1
---
# Append LinkConfig:
apiVersion: v1alpha1
kind: LinkConfig
name: eth0
up: true
addresses:
  - address: 10.1.1.21/16
routes:
  - gateway: 10.1.0.1
```

```yaml
# worker-2.yaml
# Update the existing HostnameConfig document:
apiVersion: v1alpha1
kind: HostnameConfig
hostname: worker-2
---
# Append LinkConfig:
apiVersion: v1alpha1
kind: LinkConfig
name: eth0
up: true
addresses:
  - address: 10.1.1.22/16
routes:
  - gateway: 10.1.0.1
```

```yaml
# worker-3.yaml
# Update the existing HostnameConfig document:
apiVersion: v1alpha1
kind: HostnameConfig
hostname: worker-3
---
# Append LinkConfig:
apiVersion: v1alpha1
kind: LinkConfig
name: eth0
up: true
addresses:
  - address: 10.1.1.23/16
routes:
  - gateway: 10.1.0.1
```

`KubeFlannelCNIConfig` and `KubeProxyConfig` are control-plane-only documents, so no CNI or `kube-proxy` patch is needed in `worker-x.yaml`.

#### Validate the Configuration Files

```
talosctl validate --config controlplane-1.yaml --mode cloud 
controlplane-1.yaml is valid for cloud mode

talosctl validate --config controlplane-2.yaml --mode cloud 
controlplane-2.yaml is valid for cloud mode

talosctl validate --config controlplane-3.yaml --mode cloud 
controlplane-3.yaml is valid for cloud mode

talosctl validate --config worker-1.yaml --mode cloud
worker-1.yaml is valid for cloud mode

talosctl validate --config worker-2.yaml --mode cloud
worker-2.yaml is valid for cloud mode

talosctl validate --config worker-3.yaml --mode cloud
worker-3.yaml is valid for cloud mode
```

> [!IMPORTANT]
>
> Note: Using VMXNET network interfaces in VMware will cause the default [Flannel CNI](https://github.com/flannel-io/flannel) backend (vxlan) to not work between nodes. To avoid this problem (if using Flannel), it is recommended to use Intel e1000 network interfaces or apply the `EthernetConfig` patch below to [disable incompatible hardware acceleration features](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md):
>
> ```yaml
> apiVersion: v1alpha1
> kind: EthernetConfig
> name: flannel.1
> features:
>   tx-checksum-ip-generic: false
> ```
>
> If you are deploying Cilium CNI as shown in this guide, Flannel is disabled and this workaround is only needed if you use Flannel.

### Scripted Install

https://docs.siderolabs.com/talos/v1.14/platform-specific-installations/virtualized-platforms/vmware#scripted-install

Download `vmware.sh`:

```shell
curl -fsSL "https://raw.githubusercontent.com/siderolabs/docs/main/static/talos/v1.14/vmware/vmware.sh" | sed s/latest/v1.14.7/ > vmware.sh

chmod +x vmware.sh
```

This script has default variables for things like Talos version and cluster name that may be interesting to tweak before deploying.

#### Get Talos Linux Image schematic ID with Extensions

Visit https://factory.talos.dev/

Hardware Type: Cloud Server -> Choose Talos Linux Version -> Cloud: VMware -> Machine Architecture amd64 -> System Extensions: search and select vmtoolsd-guest-agent iscsi-tools nfs-utils -> Customization: BIOS only

Under Schematic Ready, copy the Schematic ID `80966aaec211a8562cd422cdfb2fb67644db9f135e5bf5f26017eefe71391b67`

![image-schematic-id](./README.assets/image-schematic-id.webp) 

#### Tweak `vmware.sh`

- Replace all occurances of `-control-plane-` with `-cp-`.
- `govc` makes use of the following environment variables. Set Environment Variables in `vmware.sh`
- Use array for `CONTROL_PLANE_MACHINE_CONFIG_PATH` and `WORKER_MACHINE_CONFIG_PATH`

```bash
export GOVC_URL=https://192.168.0.14
export GOVC_USERNAME='VCENTER_USERNAME'
export GOVC_PASSWORD='VCENTER_PASSWORD'
export GOVC_INSECURE=true
export GOVC_DATASTORE='datastore1'
export GOVC_NETWORK='LANSeg - 10.1.0.0'

CLUSTER_NAME=${CLUSTER_NAME:=k8s}
TALOS_VERSION=${TALOS_VERSION:=v1.14.7}
# OVA_PATH=${OVA_PATH:="https://factory.talos.dev/image/903b2da78f99adef03cbbd4df6714563823f63218508800751560d3bc3557e40/${TALOS_VERSION}/vmware-amd64.ova"}
# OVA with vmtoolsd-guest-agent, iscsi-tools and nfs-utils extension from Image Factory
OVA_PATH=${OVA_PATH:="https://factory.talos.dev/image/80966aaec211a8562cd422cdfb2fb67644db9f135e5bf5f26017eefe71391b67/${TALOS_VERSION}/vmware-amd64.ova"}


CONTROL_PLANE_COUNT=${CONTROL_PLANE_COUNT:=3}
CONTROL_PLANE_CPU=${CONTROL_PLANE_CPU:=4}
CONTROL_PLANE_MEM=${CONTROL_PLANE_MEM:=8192}
CONTROL_PLANE_DISK=${CONTROL_PLANE_DISK:=15G}
#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
# CONTROL_PLANE_MACHINE_CONFIG_PATH=${CONTROL_PLANE_MACHINE_CONFIG_PATH:="./controlplane.yaml"}
# Three control plane machine configs with static IP and custom hostname
CONTROL_PLANE_MACHINE_CONFIG_PATHS=("./controlplane-1.yaml" "./controlplane-2.yaml" "./controlplane-3.yaml")

WORKER_COUNT=${WORKER_COUNT:=3}
WORKER_CPU=${WORKER_CPU:=4}
WORKER_MEM=${WORKER_MEM:=8192}
WORKER_DISK=${WORKER_DISK:=30G}
#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
# WORKER_MACHINE_CONFIG_PATH=${WORKER_MACHINE_CONFIG_PATH:="./worker.yaml"}
# Three worker machine configs with static IP and custom hostname
WORKER_MACHINE_CONFIG_PATHS=("./worker-1.yaml" "./worker-2.yaml" "./worker-3.yaml")

...

create() {
  ## Encode machine configs
  #~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
  # CONTROL_PLANE_B64_MACHINE_CONFIG=$(cat ${CONTROL_PLANE_MACHINE_CONFIG_PATH} | base64 | tr -d '\n')
  # WORKER_B64_MACHINE_CONFIG=$(cat ${WORKER_MACHINE_CONFIG_PATH} | base64 | tr -d '\n')

  ## Create control plane nodes and edit their settings
  for i in $(seq 1 ${CONTROL_PLANE_COUNT}); do
    echo ""
    echo "launching control plane node: ${CLUSTER_NAME}-cp-${i}"
    echo ""

    #~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
    CONTROL_PLANE_B64_MACHINE_CONFIG=$(cat ${CONTROL_PLANE_MACHINE_CONFIG_PATHS[$((i - 1))]} | base64 | tr -d '\n')
    
    govc library.deploy ${CLUSTER_NAME}/talos-${TALOS_VERSION} ${CLUSTER_NAME}-cp-${i}

    govc vm.change \
      -c ${CONTROL_PLANE_CPU} \
      -m ${CONTROL_PLANE_MEM} \
      -e "guestinfo.talos.config=${CONTROL_PLANE_B64_MACHINE_CONFIG}" \
      -e "disk.enableUUID=1" \
      -vm ${CLUSTER_NAME}-cp-${i}

    govc vm.disk.change -vm ${CLUSTER_NAME}-cp-${i} -disk.name disk-1000-0 -size ${CONTROL_PLANE_DISK}

    if [ -z "${GOVC_NETWORK+x}" ]; then
      echo "GOVC_NETWORK is unset, assuming default VM Network"
    else
      echo "GOVC_NETWORK set to ${GOVC_NETWORK}"
      govc vm.network.change -vm ${CLUSTER_NAME}-cp-${i} -net "${GOVC_NETWORK}" ethernet-0
    fi

    govc vm.power -on ${CLUSTER_NAME}-cp-${i}
  done

  ## Create worker nodes and edit their settings
  for i in $(seq 1 ${WORKER_COUNT}); do
    echo ""
    echo "launching worker node: ${CLUSTER_NAME}-worker-${i}"
    echo ""

    #~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
    WORKER_B64_MACHINE_CONFIG=$(cat ${WORKER_MACHINE_CONFIG_PATHS[$((i - 1))]} | base64 | tr -d '\n')
    
    govc library.deploy ${CLUSTER_NAME}/talos-${TALOS_VERSION} ${CLUSTER_NAME}-worker-${i}
...
```

To create a content library and import the Talos OVA corresponding to the mentioned Talos version, simply issue:

```
./vmware.sh upload_ova
```

With the OVA uploaded to the **content library**, you can create a cluster with name defined in `vmware.sh` `CLUSTER_NAME=${CLUSTER_NAME:=k8s}`. If `vmware.sh create` is interrupted, run `./vmware.sh upload_ova` again.

```
./vmware.sh create

launching control plane node: k8s-cp-1

[26-09-25 14:29:43] Deploying library item...
GOVC_NETWORK set to LANSeg - 10.1.0.0
Powering on VirtualMachine:vm-24040... OK

launching control plane node: k8s-cp-2

[26-09-25 14:30:19] Deploying library item...
GOVC_NETWORK set to LANSeg - 10.1.0.0
Powering on VirtualMachine:vm-24041... OK

launching control plane node: k8s-cp-3

[26-09-25 14:30:40] Deploying library item...
GOVC_NETWORK set to LANSeg - 10.1.0.0
Powering on VirtualMachine:vm-24042... OK

launching worker node: k8s-worker-1

[26-09-25 14:31:01] Deploying library item...
GOVC_NETWORK set to LANSeg - 10.1.0.0
Powering on VirtualMachine:vm-24043... OK

launching worker node: k8s-worker-2

[26-09-25 14:31:21] Deploying library item...
GOVC_NETWORK set to LANSeg - 10.1.0.0
Powering on VirtualMachine:vm-24044... OK

launching worker node: k8s-worker-3

[26-09-25 14:31:41] Deploying library item...
GOVC_NETWORK set to LANSeg - 10.1.0.0
Powering on VirtualMachine:vm-24045... OK
```

Create a `.env` file

```shell
export GOVC_URL=https://192.168.0.14
export GOVC_USERNAME='VCENTER_USERNAME'
export GOVC_PASSWORD='VCENTER_PASSWORD'
export GOVC_INSECURE=true
export GOVC_DATASTORE='datastore1'
export GOVC_NETWORK='LANSeg - 10.1.0.0'
```

Replace the NIC type `vmxnet3` with `e1000e` on all nodes.

```
source .env
govc device.ls -vm=k8s-cp-1

ide-200       VirtualIDEController       IDE 0
ide-201       VirtualIDEController       IDE 1
ps2-300       VirtualPS2Controller       PS2 controller 0
pci-100       VirtualPCIController       PCI controller 0
sio-400       VirtualSIOController       SIO controller 0
keyboard-600  VirtualKeyboard            Keyboard
pointing-700  VirtualPointingDevice      Pointing device; Device
video-500     VirtualMachineVideoCard    Video card
vmci-12000    VirtualMachineVMCIDevice   Device on the virtual machine PCI bus that provides support for the virtual machine communication interface
pvscsi-1000   ParaVirtualSCSIController  VMware paravirtual SCSI
disk-1000-0   VirtualDisk                11,534,336 KB
ethernet-0    VirtualVmxnet3             LANSeg - 10.1.0.0

govc device.remove -vm=k8s-cp-1 ethernet-0
govc vm.network.add -vm k8s-cp-1 -net "LANSeg - 10.1.0.0" -net.adapter e1000e
govc device.remove -vm=k8s-cp-2 ethernet-0
govc vm.network.add -vm k8s-cp-2 -net "LANSeg - 10.1.0.0" -net.adapter e1000e
govc device.remove -vm=k8s-cp-3 ethernet-0
govc vm.network.add -vm k8s-cp-3 -net "LANSeg - 10.1.0.0" -net.adapter e1000e
govc device.remove -vm=k8s-worker-1 ethernet-0
govc vm.network.add -vm k8s-worker-1 -net "LANSeg - 10.1.0.0" -net.adapter e1000e
govc device.remove -vm=k8s-worker-2 ethernet-0
govc vm.network.add -vm k8s-worker-2 -net "LANSeg - 10.1.0.0" -net.adapter e1000e 
govc device.remove -vm=k8s-worker-3 ethernet-0
govc vm.network.add -vm k8s-worker-3 -net "LANSeg - 10.1.0.0" -net.adapter e1000e 
```

Or you can delete `vmxnet3` NICs and add `e1000e` NICs to the VMs in vCenter.

#### Bootstrap Cluster

In the vSphere UI, open a console to one of the control plane nodes. You should see some output stating that `etcd` should be bootstrapped. This text should look like:

```
"etcd is waiting to join the cluster, if this node is the first node in the cluster, please run `talosctl bootstrap` against one of the following IPs:
```

![talos-bootstrap-ip-info](./README.assets/talos-bootstrap-ip-info.webp) 

Add `endpoints` and `nodes` to `talosconfig` file.

```yaml
# Before modification
context: vsphere-k8s
contexts:
    vsphere-k8s:
        endpoints: []
        ca: LS0tLS1C...
```

```yaml
# After modification
context: vsphere-k8s
contexts:
    vsphere-k8s:
        endpoints:
            - 10.1.1.11
        nodes:
            - 10.1.1.11
        ca: LS0tLS1C...
```

By default, `talosctl` expects a config file at `~/.talos/config` (sometimes called `talosconfig`). With  `~/.talos/config`, `--talosconfig talosconfig` can be omitted in `talosctl`.

```shell
mkdir -p ~/.talos/
cp -f talosconfig ~/.talos/config
```

Run the following command to bootstrap the cluster:

```
talosctl --talosconfig talosconfig bootstrap -e 10.1.1.11 -n 10.1.1.11
```

> [!IMPORTANT]
>
> You only need to bootstrap **ONCE**.

Once `STAGE: v Running` appears under `SIDEROLINK n/a`, you should be able to ping `<VIP>`.

> [!NOTE]
>
> `STAGE: v Running` may not appear without reboot the node.

![cp1-node-details](./README.assets/cp1-node-details.webp) 

#### Retrieve the `kubeconfig`

```shell
talosctl --talosconfig talosconfig config endpoints 10.1.1.11
talosctl --talosconfig talosconfig config node 10.1.1.11
talosctl --talosconfig talosconfig kubeconfig .
```

Use `kubeconfig`

```shell
mkdir -p ~/.kube
cp -f ./kubeconfig ~/.kube/config

kubectl get nodes -o wide
NAME       STATUS   ROLES           AGE    VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE          KERNEL-VERSION   CONTAINER-RUNTIME
cp-1       Ready    control-plane   210d   v1.37.1   10.1.1.11     <none>        Talos (v1.14.7)   6.18.24-talos    containerd://2.1.7
cp-2       Ready    control-plane   210d   v1.37.1   10.1.1.12     <none>        Talos (v1.14.7)   6.18.24-talos    containerd://2.1.7
cp-3       Ready    control-plane   210d   v1.37.1   10.1.1.13     <none>        Talos (v1.14.7)   6.18.24-talos    containerd://2.1.7
worker-1   Ready    worker          210d   v1.37.1   10.1.1.21     <none>        Talos (v1.14.7)   6.18.24-talos    containerd://2.1.7
worker-2   Ready    worker          210d   v1.37.1   10.1.1.22     <none>        Talos (v1.14.7)   6.18.24-talos    containerd://2.1.7
worker-3   Ready    worker          210d   v1.37.1   10.1.1.23     <none>        Talos (v1.14.7)   6.18.24-talos    containerd://2.1.7
```

#### Label the Worker Nodes

```
kubectl label nodes worker-1 node-role.kubernetes.io/worker=worker
kubectl label nodes worker-2 node-role.kubernetes.io/worker=worker
kubectl label nodes worker-3 node-role.kubernetes.io/worker=worker

kubectl get nodes
NAME       STATUS   ROLES           AGE    VERSION
cp-1       Ready    control-plane   210d   v1.37.1
cp-2       Ready    control-plane   210d   v1.37.1
cp-3       Ready    control-plane   210d   v1.37.1
worker-1   Ready    worker          210d   v1.37.1
worker-2   Ready    worker          210d   v1.37.1
worker-3   Ready    worker          210d   v1.37.1
```

#### Check Node Extensions

```
talosctl get extensions --nodes 10.1.1.23
NODE      NAMESPACE TYPE            ID VERSION NAME                  VERSION
10.1.1.23 runtime   ExtensionStatus 0  1       iscsi-tools           v0.2.0
10.1.1.23 runtime   ExtensionStatus 1  1       nfs-utils             v0.1.1
10.1.1.23 runtime   ExtensionStatus 2  1       vmtoolsd-guest-agent  v1.5.0
10.1.1.23 runtime   ExtensionStatus 3  1       schematic             80966aaec211a8562cd422cdfb2fb67644db9f135e5bf5f26017eefe71391b67

talosctl service ext-iscsid --nodes 10.1.1.22
NODE     10.1.1.22
ID       ext-iscsid
STATE    Running
HEALTH   ?
EVENTS   [Running]: Started task ext-iscsid (PID 2994) for container ext-iscsid (11m56s ago)
         [Preparing]: Creating service runner (11m56s ago)
         [Preparing]: Running pre state (11m56s ago)
         [Waiting]: Waiting for service "cri" to be "up" (11m56s ago)
         [Waiting]: Waiting for service "cri" to be registered (11m57s ago)
         [Waiting]: Waiting for service "cri" to be registered, network (12m1s ago)
         [Waiting]: Waiting for service "containerd" to be "up", service "cri" to be registered, network (12m2s ago)
         [Waiting]: Waiting for service "containerd" to be "up", service "cri" to be "up", network, file "/etc/iscsi/initiatorname.iscsi" to exist (12m3s ago)
         [Starting]: Starting service (12m3s ago)
```

#### Deploying Cilium CNI - Helm manifests install

https://docs.siderolabs.com/kubernetes-guides/cni/deploying-cilium#method-2-helm

Cilium helm chart version: https://helm.cilium.io/

Add the helm repo for Cilium.

```shell
helm repo add cilium https://helm.cilium.io/
helm repo update
```

Check the lastest release of cilium at: https://github.com/cilium/cilium

```shell
helm template \
    cilium \
    cilium/cilium \
    --version 1.20.5 \
    --namespace kube-system \
    --set ipam.mode=kubernetes \
    --set kubeProxyReplacement=true \
    --set securityContext.capabilities.ciliumAgent="{CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID}" \
    --set securityContext.capabilities.cleanCiliumState="{NET_ADMIN,SYS_ADMIN,SYS_RESOURCE}" \
    --set cgroup.autoMount.enabled=false \
    --set cgroup.hostRoot=/sys/fs/cgroup \
    --set k8sServiceHost=localhost \
    --set k8sServicePort=7445 > cilium.yaml

kubectl apply -f cilium.yaml

# Check if cilium-xxx pods are running
kubectl get pods -n kube-system
```

#### Upgrading Talos Linux

https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos

To upgrade a Talos node, specify the node’s IP address and the installer container image for the version of Talos to upgrade to.

> [!IMPORTANT]
>
> Starting with Talos v1.14, `ghcr.io/siderolabs/installer` is no longer published. Installer images are served by [Image Factory](https://docs.siderolabs.com/talos/v1.14/learn-more/image-factory) as `factory.talos.dev/metal-installer/<schematic-id>:<version>`. Use your node's schematic ID (which carries its system extensions), or `376567988ad370138ad8b2698212367b8edcb69b5fd68c80be1f2ec7d603b4ba` for a machine without customizations. The `--image` flag can be omitted only when upgrading a node without system extensions to the version matching `talosctl`.

For instance, if your Talos node has the IP address `10.1.1.21` and uses the schematic ID from this guide (`vmtoolsd-guest-agent`, `iscsi-tools`, `nfs-utils`), upgrade it with:

```shell
talosctl upgrade --nodes 10.1.1.21 \
  --image factory.talos.dev/metal-installer/80966aaec211a8562cd422cdfb2fb67644db9f135e5bf5f26017eefe71391b67:v1.14.7
```

> [!WARNING]
>
> If your cluster uses the `multipath-tools` system extension (not included in this guide's default schematic), migrate `ExtensionServiceConfig` (`multipathd`) to `EtcFileConfig` (`multipath.conf`) **before** upgrading to v1.14.7, as described in the [Upgrading Talos Linux](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos#before-upgrade-to-v1147) guide.

#### Upgrading a Talos Node by Recreating It

For Talos and Kubernetes upgrade instructions, please refer to the [upgrade.talos.and.k8s.md](../maintenance/upgrade.talos.and.k8s.md) document.
