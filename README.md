# Talos Kubernetes Cluster on VMware

This repository provides guide for setting up a [Talos-based Kubernetes cluster](https://github.com/siderolabs/talos) on VMware. It is intended for users who want to deploy Kubernetes clusters with static IP addresses and custom hostnames.

The main documentation, [Step-by-step Installation](./install/README.md), guides you through the process of preparing your environment and deploying Kubernetes nodes on VMware vSphere. The guide adapts official Talos documentation to cover advanced scenarios such as static networking and custom node hostnames.

- For detailed, step-by-step instructions, please refer to the [Step-by-step Installation](./install/README.md) document.
- For TrueNAS backed PVCs on Talos Kubernetes using Democratic CSI, please refer to the [NFS and iSCSI Configuration](storage/README.md) document.
- For Talos and Kubernetes upgrade instructions, please refer to the [maintenance/upgrade.talos.and.k8s.md](./maintenance/upgrade.talos.and.k8s.md) document.
- For `kubectl` client certification renewal, please refer to the [maintenance/renew.kubectl.client.cert.md](./maintenance/renew.kubectl.client.cert.md) document.
- For `talosctl` client certificate renewal, please refer to the [maintenance/renew.talos.client.cert.md](./maintenance/renew.talos.client.cert.md) document.

---

#### Upgrade Talos In-Place

Checks the node's current Talos version against the latest release on GitHub (or `TALOS_VERSION` if set) and runs `talosctl upgrade` using the Image Factory schematic image. Exits if the node is already up to date.

```shell
# Upgrade by role and node number (reads IP from controlplane-x.yaml / worker-x.yaml)
./vmware-deploy-node.py upgrade worker 3
./vmware-deploy-node.py upgrade worker 2
./vmware-deploy-node.py upgrade worker 1
./vmware-deploy-node.py upgrade cp 3
./vmware-deploy-node.py upgrade cp 2
./vmware-deploy-node.py upgrade cp 1

# Or upgrade by IP address directly
./vmware-deploy-node.py upgrade 10.1.1.21
```

#### Upgrade Talos and Kubernetes by Recreating Nodes

```shell
# Perform the Python delete-if-present and upload steps with one command
./vmware-deploy-node.py update_ova

./vmware-deploy-node.py replace worker 3
./vmware-deploy-node.py replace worker 2
./vmware-deploy-node.py replace worker 1
./vmware-deploy-node.py replace cp 3
./vmware-deploy-node.py replace cp 2
./vmware-deploy-node.py replace cp 1
```

