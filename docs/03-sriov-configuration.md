# SR-IOV Configuration for Kubernetes

## Table of Contents
1. [SR-IOV Overview](#sriov-overview)
2. [Hardware Prerequisites](#hardware-prerequisites)
3. [Enable SR-IOV on NICs](#enable-sriov-on-nics)
4. [SR-IOV CNI Plugin Installation](#sriov-cni-plugin-installation)
5. [SR-IOV Device Plugin](#sriov-device-plugin)
6. [Network Attachment Definitions](#network-attachment-definitions)
7. [Testing and Validation](#testing-and-validation)

## SR-IOV Overview

### What is SR-IOV?

SR-IOV (Single Root I/O Virtualization) is a hardware specification that allows a PCIe device to appear as multiple separate physical devices. In the context of network interfaces:

- **Physical Function (PF)**: The main NIC interface with full feature set
- **Virtual Functions (VFs)**: Lightweight PCIe functions that can be assigned to pods
- **Benefits**: Near-native network performance with minimal CPU overhead

### SR-IOV in Kubernetes Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Kubernetes Pod                      │
│  ┌──────────────┐              ┌──────────────┐    │
│  │ Container 1  │              │ Container 2  │    │
│  │  (eth0)      │              │  (net1)      │    │
│  └──────┬───────┘              └──────┬───────┘    │
│         │                             │             │
│    ┌────▼────────────────────────────▼────┐        │
│    │      Pod Network Namespace           │        │
│    │  eth0 (Multus)    net1 (SR-IOV VF)   │        │
│    └────┬──────────────────────┬──────────┘        │
└─────────┼──────────────────────┼───────────────────┘
          │                      │
          │                      │ (Direct passthrough)
          │                      │
    ┌─────▼──────┐         ┌────▼──────┐
    │ CNI Bridge │         │ VF (eth1) │
    │  (Calico)  │         │  SR-IOV   │
    └─────┬──────┘         └────┬──────┘
          │                     │
          │              ┌──────▼────────┐
          │              │ PF (Physical  │
          │              │   Function)   │
    ┌─────▼──────────────▴───────────────┐
    │         Physical NIC                │
    │  (e.g., Intel X710, Mellanox CX-6) │
    └─────────────────────────────────────┘
```

## Hardware Prerequisites

### Verify SR-IOV Support

```bash
# Check if SR-IOV is supported by the NIC
lspci -vvv | grep -i "Single Root I/O Virtualization"

# List all network devices
lspci | grep -i ethernet

# Example output:
# 3b:00.0 Ethernet controller: Intel Corporation Ethernet Controller X710 for 10GbE SFP+ (rev 02)
# 3b:00.1 Ethernet controller: Intel Corporation Ethernet Controller X710 for 10GbE SFP+ (rev 02)

# Check detailed NIC info
ethtool -i ens1f0
lshw -class network -businfo
```

### Supported NICs

| Vendor | Model | Driver | Max VFs | Notes |
|--------|-------|--------|---------|-------|
| Intel | X710 | i40e | 128 | Popular choice, stable |
| Intel | XL710 | i40e | 128 | Higher throughput |
| Intel | E810 | ice | 256 | Latest generation |
| Mellanox | ConnectX-4 | mlx5_core | 127 | Excellent performance |
| Mellanox | ConnectX-5 | mlx5_core | 127 | RoCE support |
| Mellanox | ConnectX-6 | mlx5_core | 127 | IPsec offload |
| Broadcom | P2100G | bnxt_en | 128 | Good for cloud |

## Enable SR-IOV on NICs

### Load Required Kernel Modules

```bash
# Load VFIO modules for SR-IOV
sudo modprobe vfio
sudo modprobe vfio-pci

# Make modules load at boot
cat <<EOF | sudo tee /etc/modules-load.d/sriov.conf
vfio
vfio-pci
EOF
```

### Intel NICs (i40e driver)

```bash
# Find the PF interface names
ip link show

# Example: ens1f0 and ens1f1 are the PFs

# Create SR-IOV VFs (32 VFs per PF)
echo 32 | sudo tee /sys/class/net/ens1f0/device/sriov_numvfs
echo 32 | sudo tee /sys/class/net/ens1f1/device/sriov_numvfs

# Verify VFs are created
ip link show | grep vf
lspci | grep "Virtual Function"

# Make persistent across reboots
# Create udev rule
cat <<EOF | sudo tee /etc/udev/rules.d/10-sriov.rules
ACTION=="add", SUBSYSTEM=="net", ENV{ID_NET_DRIVER}=="i40e", \
    ATTR{device/sriov_numvfs}="32"
EOF
```

### Mellanox NICs (mlx5_core driver)

```bash
# Mellanox requires setting the NIC to switchdev mode for container networking

# Install Mellanox OFED drivers (optional but recommended)
wget https://www.mellanox.com/downloads/ofed/MLNX_OFED-5.8-1.0.1.1/MLNX_OFED_LINUX-5.8-1.0.1.1-ubuntu22.04-x86_64.tgz
tar -xzf MLNX_OFED_LINUX-5.8-1.0.1.1-ubuntu22.04-x86_64.tgz
cd MLNX_OFED_LINUX-5.8-1.0.1.1-ubuntu22.04-x86_64
sudo ./mlnxofedinstall --upstream-libs --dpdk
sudo /etc/init.d/openibd restart

# Enable SR-IOV
echo 32 | sudo tee /sys/class/net/ens1f0/device/sriov_numvfs

# Configure switchdev mode (for OVS hardware offload)
sudo devlink dev eswitch set pci/0000:3b:00.0 mode switchdev
sudo devlink dev eswitch set pci/0000:3b:00.0 inline-mode transport

# Verify
devlink dev eswitch show pci/0000:3b:00.0
```

### Configure VF Parameters

```bash
#!/bin/bash
# Set VF parameters for all VFs on ens1f0

PF="ens1f0"
NUM_VFS=32

for vf in $(seq 0 $((NUM_VFS - 1))); do
    # Set VF MAC address (optional)
    sudo ip link set $PF vf $vf mac 00:00:00:00:00:$(printf '%02x' $vf)
    
    # Set VF VLAN (if needed)
    # sudo ip link set $PF vf $vf vlan 100
    
    # Enable VF trust (required for MAC/VLAN changing)
    sudo ip link set $PF vf $vf trust on
    
    # Set VF spoof checking
    sudo ip link set $PF vf $vf spoofchk off
    
    # Set VF link state
    sudo ip link set $PF vf $vf state enable
done

# Verify VF configuration
ip link show $PF
```

### Bind VFs to VFIO-PCI Driver

```bash
#!/bin/bash
# Bind all VFs to vfio-pci for container use

# Find all VF PCI addresses
VF_PCIS=$(lspci | grep "Virtual Function" | awk '{print $1}')

for pci in $VF_PCIS; do
    # Get vendor and device ID
    VENDOR=$(cat /sys/bus/pci/devices/0000:$pci/vendor)
    DEVICE=$(cat /sys/bus/pci/devices/0000:$pci/device)
    
    # Unbind from current driver
    echo "0000:$pci" | sudo tee /sys/bus/pci/devices/0000:$pci/driver/unbind 2>/dev/null
    
    # Add ID to vfio-pci
    echo "$VENDOR $DEVICE" | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id
    
    # Bind to vfio-pci
    echo "0000:$pci" | sudo tee /sys/bus/pci/drivers/vfio-pci/bind
done

# Verify
lspci -k | grep -A 3 "Virtual Function"
```

## SR-IOV CNI Plugin Installation

### Install Multus CNI (Meta-plugin)

Multus allows attaching multiple network interfaces to pods.

```bash
# Install Multus using kubectl
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset.yml

# Verify Multus pods are running
kubectl get pods -n kube-system | grep multus

# Check Multus CNI config
kubectl get network-attachment-definitions --all-namespaces
```

### Install SR-IOV CNI Plugin

```bash
# Clone SR-IOV CNI repository
git clone https://github.com/k8snetworkplumbingwg/sriov-cni.git
cd sriov-cni

# Build and install
make
sudo cp build/sriov /opt/cni/bin/

# Or use pre-built binaries
SRIOV_CNI_VERSION=v2.7.0
wget https://github.com/k8snetworkplumbingwg/sriov-cni/releases/download/$SRIOV_CNI_VERSION/sriov-cni-$SRIOV_CNI_VERSION.tar.gz
sudo tar -xzf sriov-cni-$SRIOV_CNI_VERSION.tar.gz -C /opt/cni/bin/

# Verify installation
ls -la /opt/cni/bin/sriov
```

### Configure SR-IOV CNI

Create CNI configuration at `/etc/cni/net.d/10-sriov.conf`:

```json
{
  "cniVersion": "0.3.1",
  "name": "sriov-network",
  "type": "sriov",
  "deviceID": "0000:3b:02.0",
  "vf": 0,
  "ipam": {
    "type": "host-local",
    "subnet": "192.168.50.0/24",
    "rangeStart": "192.168.50.10",
    "rangeEnd": "192.168.50.100",
    "gateway": "192.168.50.1"
  }
}
```

## SR-IOV Device Plugin

### Deploy SR-IOV Network Device Plugin

The device plugin discovers and advertises SR-IOV VFs as allocatable resources.

```bash
# Create namespace
kubectl create namespace sriov-network-operator

# Deploy SR-IOV device plugin using helm
helm repo add sriov-network-operator https://k8snetworkplumbingwg.github.io/sriov-network-operator
helm repo update

helm install sriov-network-operator sriov-network-operator/sriov-network-operator \
  --namespace sriov-network-operator \
  --set images.operator=ghcr.io/k8snetworkplumbingwg/sriov-network-operator:latest

# Or deploy using kubectl
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/sriov-network-device-plugin/master/deployments/sriovdp-daemonset.yaml

# Verify device plugin is running
kubectl get pods -n kube-system | grep sriov-device-plugin
```

### Configure SR-IOV Network Node Policy

Create `sriov-network-node-policy.yaml`:

```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetworkNodePolicy
metadata:
  name: policy-intel-x710
  namespace: sriov-network-operator
spec:
  resourceName: intelx710
  nodeSelector:
    feature.node.kubernetes.io/network-sriov.capable: "true"
  priority: 10
  numVfs: 32
  nicSelector:
    vendor: "8086"       # Intel
    deviceID: "1572"     # X710
    pfNames:
      - ens1f0#0-31      # PF ens1f0, VFs 0-31
      - ens1f1#0-31      # PF ens1f1, VFs 0-31
  deviceType: vfio-pci   # or netdevice for kernel driver
```

Apply the policy:

```bash
kubectl apply -f sriov-network-node-policy.yaml

# Verify node has SR-IOV resources
kubectl get node <node-name> -o json | jq '.status.allocatable'

# Expected output should include:
# "intel.com/intelx710": "64"
```

### Alternative: Manual Device Plugin Configuration

Create ConfigMap for device plugin at `/etc/pcidp/config.json`:

```json
{
  "resourceList": [
    {
      "resourceName": "intel_sriov_netdevice",
      "selectors": {
        "vendors": ["8086"],
        "devices": ["154c", "10ed", "1889"],
        "drivers": ["i40evf", "iavf"]
      }
    },
    {
      "resourceName": "intel_sriov_dpdk",
      "selectors": {
        "vendors": ["8086"],
        "devices": ["154c", "10ed", "1889"],
        "drivers": ["vfio-pci"]
      }
    },
    {
      "resourceName": "mlnx_sriov_netdevice",
      "selectors": {
        "vendors": ["15b3"],
        "devices": ["1018"],
        "drivers": ["mlx5_core"]
      }
    }
  ]
}
```

Deploy as ConfigMap:

```bash
kubectl create configmap sriovdp-config \
  --from-file=/etc/pcidp/config.json \
  --namespace kube-system
```

## Network Attachment Definitions

### Create Network Attachment Definition

Network Attachment Definitions (NADs) define additional networks for pod attachment.

```yaml
# sriov-net-attach-def.yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: sriov-net1
  namespace: default
  annotations:
    k8s.v1.cni.cncf.io/resourceName: intel.com/intelx710
spec:
  config: '{
    "cniVersion": "0.3.1",
    "type": "sriov",
    "vlan": 100,
    "vlanQoS": 0,
    "ipam": {
      "type": "static"
    }
  }'
```

Apply multiple NADs for different networks:

```bash
# Data plane network 1
cat <<EOF | kubectl apply -f -
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: dataplane-net1
  namespace: default
  annotations:
    k8s.v1.cni.cncf.io/resourceName: intel.com/intelx710
spec:
  config: '{
    "cniVersion": "0.3.1",
    "type": "sriov",
    "vlan": 100,
    "ipam": {
      "type": "host-local",
      "subnet": "192.168.100.0/24",
      "rangeStart": "192.168.100.10",
      "rangeEnd": "192.168.100.250",
      "gateway": "192.168.100.1"
    }
  }'
EOF

# Data plane network 2
cat <<EOF | kubectl apply -f -
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: dataplane-net2
  namespace: default
  annotations:
    k8s.v1.cni.cncf.io/resourceName: intel.com/intelx710
spec:
  config: '{
    "cniVersion": "0.3.1",
    "type": "sriov",
    "vlan": 200,
    "ipam": {
      "type": "host-local",
      "subnet": "192.168.200.0/24",
      "rangeStart": "192.168.200.10",
      "rangeEnd": "192.168.200.250",
      "gateway": "192.168.200.1"
    }
  }'
EOF

# Verify NADs
kubectl get network-attachment-definitions -A
```

## Testing and Validation

### Deploy Test Pod with SR-IOV Interface

```yaml
# test-sriov-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-sriov-pod
  annotations:
    k8s.v1.cni.cncf.io/networks: dataplane-net1, dataplane-net2
spec:
  containers:
  - name: test-container
    image: nicolaka/netshoot:latest
    command: ["sleep", "infinity"]
    securityContext:
      capabilities:
        add: ["NET_ADMIN", "NET_RAW", "IPC_LOCK"]
    resources:
      requests:
        memory: "1Gi"
        cpu: "2"
        intel.com/intelx710: "2"
      limits:
        memory: "1Gi"
        cpu: "2"
        intel.com/intelx710: "2"
  nodeSelector:
    kubernetes.io/hostname: worker-node-1
```

Deploy and verify:

```bash
kubectl apply -f test-sriov-pod.yaml

# Wait for pod to be running
kubectl wait --for=condition=ready pod/test-sriov-pod --timeout=60s

# Check pod has SR-IOV interfaces
kubectl exec -it test-sriov-pod -- ip link show

# Expected output:
# 1: lo: <LOOPBACK,UP,LOWER_UP> ...
# 3: eth0@if123: <BROADCAST,MULTICAST,UP,LOWER_UP> ...  (default K8s network)
# 5: net1: <BROADCAST,MULTICAST,UP,LOWER_UP> ...        (SR-IOV VF 1)
# 7: net2: <BROADCAST,MULTICAST,UP,LOWER_UP> ...        (SR-IOV VF 2)
```

### Performance Testing

```bash
# Install iperf3 in the pod (if not already present)
kubectl exec -it test-sriov-pod -- apk add iperf3

# On another node, run iperf3 server
iperf3 -s -B 192.168.100.50

# From the pod, test throughput
kubectl exec -it test-sriov-pod -- iperf3 -c 192.168.100.50 -t 30 -P 4

# Expected results for 10G NIC: ~9.5 Gbps
# Expected results for 25G NIC: ~23 Gbps
```

### Verify VF Assignment

```bash
# Check which VFs are assigned to the pod
kubectl describe pod test-sriov-pod | grep -A 5 "intel.com/intelx710"

# On the worker node, check VF usage
sudo lspci | grep "Virtual Function"
ip link show | grep -A 2 "vf "

# Check device plugin logs
kubectl logs -n kube-system -l app=sriov-device-plugin
```

### Troubleshooting

```bash
# Check SR-IOV device plugin logs
kubectl logs -n kube-system -l app=sriov-device-plugin --tail=100

# Check Multus logs
kubectl logs -n kube-system -l app=multus --tail=100

# Verify node resources
kubectl describe node <node-name> | grep -A 10 "Allocatable"

# Check if VFs are properly bound
lspci -k | grep -A 3 "Virtual Function"

# Verify IOMMU groups
find /sys/kernel/iommu_groups/ -type l | sort -V

# Check kubelet logs
journalctl -u kubelet -n 100 --no-pager
```

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| VFs not appearing | IOMMU not enabled | Add `intel_iommu=on iommu=pt` to kernel params |
| Pod stuck in ContainerCreating | VF allocation failure | Check device plugin logs, verify VF availability |
| No network connectivity | Wrong VLAN/subnet | Verify NAD configuration and switch VLAN setup |
| Low performance | VF not bound to DPDK driver | Rebind VFs to vfio-pci driver |
| Resource not found | Device plugin not running | Restart device plugin, check node selector |

## Next Steps

1. [DPDK Setup](04-dpdk-setup.md)
2. [Cluster Installation](05-cluster-installation.md)
3. [Performance Tuning](06-performance-tuning.md)
