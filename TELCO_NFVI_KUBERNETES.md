# Telco-Grade NFVI Kubernetes Cluster Documentation

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Hardware Requirements](#hardware-requirements)
- [SR-IOV Configuration](#sr-iov-configuration)
- [DPDK Integration](#dpdk-integration)
- [Huge Pages Setup](#huge-pages-setup)
- [Additional Accelerators](#additional-accelerators)
- [Cluster Deployment](#cluster-deployment)
- [Performance Tuning](#performance-tuning)
- [Monitoring and Troubleshooting](#monitoring-and-troubleshooting)
- [Best Practices](#best-practices)

## Overview

This documentation provides comprehensive guidance for building a production-ready, telco-grade Network Functions Virtualization Infrastructure (NFVI) powered by Kubernetes. It covers essential technologies and optimizations required for running high-performance Network Functions (NFs) and Virtual Network Functions (VNFs) in containerized environments.

### Key Technologies Covered
- **SR-IOV**: Direct hardware access for network devices
- **DPDK**: High-performance packet processing
- **Huge Pages**: Memory optimization for packet processing
- **Hardware Accelerators**: CPU pinning, GPU, FPGA support
- **Real-time Kernel**: Low-latency optimizations

## Architecture

### High-Level Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Control Plane                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  API Server  │  │  Controller  │  │   Scheduler  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
┌────────▼─────────┐ ┌───────▼────────┐ ┌───────▼────────┐
│  Worker Node 1   │ │  Worker Node 2 │ │  Worker Node N │
│                  │ │                │ │                │
│ ┌──────────────┐ │ │ ┌────────────┐ │ │ ┌────────────┐ │
│ │  CNF/VNF Pod │ │ │ │ CNF/VNF Pod│ │ │ │ CNF/VNF Pod│ │
│ ├──────────────┤ │ │ ├────────────┤ │ │ ├────────────┤ │
│ │ SR-IOV VF    │ │ │ │ DPDK PMD   │ │ │ │ GPU Accel. │ │
│ │ Huge Pages   │ │ │ │ CPU Pinning│ │ │ │ Huge Pages │ │
│ └──────────────┘ │ │ └────────────┘ │ │ └────────────┘ │
└──────────────────┘ └────────────────┘ └────────────────┘
```

### Component Overview
- **Control Plane**: Manages cluster orchestration and scheduling
- **Worker Nodes**: Host telco workloads with hardware acceleration
- **Device Plugins**: Expose specialized hardware to Kubernetes
- **CNI Plugins**: Provide high-performance networking (Multus, SR-IOV CNI)

## Hardware Requirements

### Minimum Requirements

| Component | Specification | Purpose |
|-----------|--------------|---------|
| CPU | Intel Xeon or AMD EPYC with VT-x/AMD-v | Hardware virtualization support |
| CPU Cores | 16+ physical cores | Sufficient for VNF workloads and OS |
| RAM | 64GB+ | VNF workloads and huge pages |
| NIC | Intel 82599/X710 or Mellanox ConnectX-5+ | SR-IOV and DPDK support |
| Storage | NVMe SSD 500GB+ | Fast I/O for logs and temporary data |
| BIOS | Latest version | Stability and hardware feature support |

### BIOS Configuration

Essential BIOS settings for telco workloads:

```bash
# Required BIOS Settings
- Intel VT-x / AMD-V: Enabled
- Intel VT-d / AMD IOMMU: Enabled
- SR-IOV: Enabled
- Hyper-Threading: Enabled (for most workloads)
- Power Management: Performance Mode
- C-States: Disabled (for low latency)
- Turbo Boost: Enabled
```

### CPU Feature Verification

```bash
# Check for required CPU features
lscpu | grep -E "Virtualization|VT-x|AMD-V"
cat /proc/cpuinfo | grep -E "vmx|svm"  # Should show vmx (Intel) or svm (AMD)

# Verify IOMMU support
dmesg | grep -E "DMAR|IOMMU"
```

## SR-IOV Configuration

Single Root I/O Virtualization (SR-IOV) enables network cards to present multiple virtual functions (VFs) that can be directly assigned to containers, providing near-native performance.

### 1. Enable SR-IOV on Host

#### Enable IOMMU in Kernel

Edit GRUB configuration:
```bash
# Edit /etc/default/grub
sudo vi /etc/default/grub

# For Intel CPUs:
GRUB_CMDLINE_LINUX="intel_iommu=on iommu=pt"

# For AMD CPUs:
GRUB_CMDLINE_LINUX="amd_iommu=on iommu=pt"

# Update GRUB
sudo update-grub
sudo reboot
```

Verify IOMMU is enabled:
```bash
dmesg | grep -i iommu
# Expected output: DMAR: IOMMU enabled
```

#### Configure SR-IOV Virtual Functions

```bash
# Identify network interface
ip link show

# Example: Create 8 VFs on eth0
echo 8 | sudo tee /sys/class/net/eth0/device/sriov_numvfs

# Verify VFs created
ip link show | grep -E "eth0|vf"

# Make persistent across reboots
cat <<EOF | sudo tee /etc/systemd/system/sriov-config.service
[Unit]
Description=SR-IOV VF Configuration
After=network.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'echo 8 > /sys/class/net/eth0/device/sriov_numvfs'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable sriov-config.service
sudo systemctl start sriov-config.service
```

### 2. Install SR-IOV Device Plugin

Deploy the SR-IOV Network Device Plugin:

```bash
# Clone SR-IOV device plugin
git clone https://github.com/k8snetworkplumbingwg/sriov-network-device-plugin.git
cd sriov-network-device-plugin

# Create configuration
cat <<EOF > deployments/sriovdp-config.json
{
    "resourceList": [
        {
            "resourceName": "intel_sriov_netdevice",
            "selectors": {
                "vendors": ["8086"],
                "devices": ["154c", "10ed", "1889"],
                "drivers": ["i40evf", "iavf", "ixgbevf"]
            }
        },
        {
            "resourceName": "intel_sriov_dpdk",
            "selectors": {
                "vendors": ["8086"],
                "devices": ["154c", "10ed", "1889"],
                "drivers": ["vfio-pci"]
            }
        }
    ]
}
EOF

# Deploy the device plugin
kubectl create -f deployments/k8s-v1.16/sriovdp-daemonset.yaml
```

### 3. Install Multus CNI

Multus enables attaching multiple network interfaces to pods:

```bash
# Deploy Multus
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset.yml

# Install SR-IOV CNI plugin
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: sriovdp-config
  namespace: kube-system
data:
  config.json: |
    {
      "resourceList": [{
          "resourceName": "intel_sriov",
          "selectors": {
              "vendors": ["8086"],
              "devices": ["154c", "10ed"],
              "drivers": ["i40evf", "ixgbevf"]
          }
      }]
    }
EOF
```

### 4. Create Network Attachment Definition

```yaml
# sriov-net-attach-def.yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: sriov-network
  namespace: default
spec:
  config: '{
    "cniVersion": "0.3.1",
    "type": "sriov",
    "name": "sriov-network",
    "ipam": {
      "type": "host-local",
      "subnet": "10.56.217.0/24",
      "routes": [{
        "dst": "0.0.0.0/0"
      }],
      "gateway": "10.56.217.1"
    }
  }'
```

```bash
kubectl apply -f sriov-net-attach-def.yaml
```

### 5. Deploy Pod with SR-IOV

```yaml
# sriov-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: sriov-pod
  annotations:
    k8s.v1.cni.cncf.io/networks: sriov-network
spec:
  containers:
  - name: sriov-container
    image: ubuntu:22.04
    command: ["sleep", "infinity"]
    resources:
      requests:
        intel.com/intel_sriov_netdevice: '1'
      limits:
        intel.com/intel_sriov_netdevice: '1'
    securityContext:
      capabilities:
        add:
        - IPC_LOCK
        - NET_ADMIN
```

```bash
kubectl apply -f sriov-pod.yaml

# Verify SR-IOV interface in pod
kubectl exec -it sriov-pod -- ip link show
```

## DPDK Integration

Data Plane Development Kit (DPDK) provides libraries for fast packet processing by bypassing the kernel network stack.

### 1. Host Preparation

#### Install DPDK on Host

```bash
# Install dependencies
sudo apt-get update
sudo apt-get install -y build-essential libnuma-dev python3-pyelftools \
    python3-pip ninja-build meson pkg-config

# Download DPDK (example: version 23.11)
wget https://fast.dpdk.org/rel/dpdk-23.11.tar.xz
tar xf dpdk-23.11.tar.xz
cd dpdk-23.11

# Build DPDK
meson setup build
cd build
ninja
sudo ninja install
sudo ldconfig
```

#### Load DPDK Kernel Modules

```bash
# Load vfio-pci module
sudo modprobe vfio-pci

# Make persistent
echo "vfio-pci" | sudo tee -a /etc/modules

# Bind network interfaces to DPDK
# Install dpdk-devbind script
cd /usr/local/share/dpdk/usertools

# Check available interfaces
sudo ./dpdk-devbind.py --status

# Bind interface to vfio-pci
sudo ./dpdk-devbind.py --bind=vfio-pci 0000:03:00.0
```

### 2. Configure Huge Pages for DPDK

```bash
# Allocate huge pages (2MB pages)
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Or for 1GB pages
echo 4 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages

# Mount huge pages
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# Make persistent in /etc/fstab
echo "nodev /mnt/huge hugetlbfs defaults 0 0" | sudo tee -a /etc/fstab
```

### 3. Deploy DPDK-enabled Pod

```yaml
# dpdk-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: dpdk-testpod
  annotations:
    k8s.v1.cni.cncf.io/networks: sriov-network
spec:
  containers:
  - name: dpdk-app
    image: dpdk-app:latest  # Your DPDK application image
    command: ["sleep", "infinity"]
    securityContext:
      privileged: true
      capabilities:
        add:
        - IPC_LOCK
        - NET_ADMIN
        - NET_RAW
    resources:
      requests:
        memory: 4Gi
        hugepages-2Mi: 2Gi
        intel.com/intel_sriov_dpdk: '2'
      limits:
        memory: 4Gi
        hugepages-2Mi: 2Gi
        intel.com/intel_sriov_dpdk: '2'
    volumeMounts:
    - name: hugepage
      mountPath: /mnt/huge
    - name: vfio
      mountPath: /dev/vfio
  volumes:
  - name: hugepage
    emptyDir:
      medium: HugePages
  - name: vfio
    hostPath:
      path: /dev/vfio
```

### 4. DPDK Application Example

```c
// Simple DPDK application skeleton
#include <rte_eal.h>
#include <rte_ethdev.h>
#include <rte_mbuf.h>

#define NUM_MBUFS 8191
#define MBUF_CACHE_SIZE 250
#define BURST_SIZE 32

int main(int argc, char *argv[])
{
    struct rte_mempool *mbuf_pool;
    uint16_t nb_ports;
    uint16_t portid;

    // Initialize EAL
    int ret = rte_eal_init(argc, argv);
    if (ret < 0)
        rte_exit(EXIT_FAILURE, "Error with EAL initialization\n");

    // Create mbuf pool
    mbuf_pool = rte_pktmbuf_pool_create("MBUF_POOL", NUM_MBUFS,
        MBUF_CACHE_SIZE, 0, RTE_MBUF_DEFAULT_BUF_SIZE,
        rte_socket_id());

    if (mbuf_pool == NULL)
        rte_exit(EXIT_FAILURE, "Cannot create mbuf pool\n");

    // Process packets here...

    return 0;
}
```

### 5. Build DPDK Application Container

```dockerfile
# Dockerfile for DPDK application
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    build-essential \
    libnuma-dev \
    python3-pyelftools \
    libpcap-dev \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Install DPDK
COPY dpdk-23.11 /usr/src/dpdk
WORKDIR /usr/src/dpdk
RUN meson setup build && \
    cd build && \
    ninja && \
    ninja install && \
    ldconfig

# Copy and build your application
COPY myapp.c /app/
WORKDIR /app
RUN gcc -O3 myapp.c -o myapp $(pkg-config --cflags --libs libdpdk)

CMD ["./myapp"]
```

## Huge Pages Setup

Huge pages improve performance by reducing TLB (Translation Lookaside Buffer) misses for memory-intensive applications.

### 1. Configure Huge Pages on Host

#### Check Current Configuration

```bash
# Check huge page support
grep -i huge /proc/meminfo

# Check available huge page sizes
ls -lh /sys/kernel/mm/hugepages/
```

#### Enable Huge Pages at Boot

```bash
# Edit GRUB configuration
sudo vi /etc/default/grub

# Add huge pages to kernel command line
# For 1GB pages (requires CPU support):
GRUB_CMDLINE_LINUX="default_hugepagesz=1G hugepagesz=1G hugepages=8"

# For 2MB pages:
GRUB_CMDLINE_LINUX="default_hugepagesz=2M hugepagesz=2M hugepages=1024"

# For mixed sizes:
GRUB_CMDLINE_LINUX="default_hugepagesz=1G hugepagesz=1G hugepages=4 hugepagesz=2M hugepages=1024"

# Update GRUB
sudo update-grub
sudo reboot
```

#### Configure at Runtime

```bash
# Allocate 2MB huge pages
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Allocate 1GB huge pages
echo 4 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages

# Verify allocation
cat /proc/meminfo | grep -i huge
```

#### Make Configuration Persistent

```bash
# Create systemd service
cat <<EOF | sudo tee /etc/systemd/system/hugepages.service
[Unit]
Description=Configure Huge Pages
DefaultDependencies=no
Before=sysinit.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages'
ExecStart=/bin/bash -c 'echo 4 > /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages'

[Install]
WantedBy=sysinit.target
EOF

sudo systemctl enable hugepages.service
```

### 2. Configure Kubernetes for Huge Pages

#### Enable Feature Gates (if needed for older versions)

For Kubernetes 1.22+, huge pages support is GA. For older versions:

```yaml
# /etc/kubernetes/manifests/kube-apiserver.yaml
# /etc/kubernetes/manifests/kube-controller-manager.yaml
# /etc/kubernetes/manifests/kube-scheduler.yaml
spec:
  containers:
  - command:
    - kube-apiserver
    - --feature-gates=HugePages=true
```

#### Configure kubelet

```bash
# Edit kubelet configuration
sudo vi /var/lib/kubelet/config.yaml

# Add feature gates if needed
featureGates:
  HugePages: true

# Restart kubelet
sudo systemctl restart kubelet
```

### 3. Deploy Pods with Huge Pages

#### Using 2MB Huge Pages

```yaml
# pod-hugepages-2mi.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hugepages-2mi-pod
spec:
  containers:
  - name: app
    image: ubuntu:22.04
    command: ["sleep", "infinity"]
    resources:
      requests:
        memory: 2Gi
        hugepages-2Mi: 1Gi
      limits:
        memory: 2Gi
        hugepages-2Mi: 1Gi
    volumeMounts:
    - mountPath: /hugepages-2Mi
      name: hugepage-2mi
  volumes:
  - name: hugepage-2mi
    emptyDir:
      medium: HugePages-2Mi
```

#### Using 1GB Huge Pages

```yaml
# pod-hugepages-1gi.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hugepages-1gi-pod
spec:
  containers:
  - name: app
    image: ubuntu:22.04
    command: ["sleep", "infinity"]
    resources:
      requests:
        memory: 4Gi
        hugepages-1Gi: 2Gi
      limits:
        memory: 4Gi
        hugepages-1Gi: 2Gi
    volumeMounts:
    - mountPath: /hugepages-1Gi
      name: hugepage-1gi
  volumes:
  - name: hugepage-1gi
    emptyDir:
      medium: HugePages-1Gi
```

### 4. Verify Huge Pages Usage

```bash
# Check node capacity
kubectl describe node <node-name> | grep -i huge

# Check in pod
kubectl exec -it hugepages-2mi-pod -- cat /proc/meminfo | grep -i huge

# Monitor huge pages
watch -n 1 'cat /proc/meminfo | grep -i huge'
```

## Additional Accelerators

### 1. CPU Manager

CPU Manager enables CPU pinning for guaranteed QoS pods, providing dedicated CPU cores.

#### Enable CPU Manager

```bash
# Edit kubelet configuration
sudo vi /var/lib/kubelet/config.yaml

# Add CPU Manager configuration
cpuManagerPolicy: static
cpuManagerReconcilePeriod: 10s
topologyManagerPolicy: single-numa-node  # or best-effort, restricted
kubeReserved:
  cpu: "1000m"
systemReserved:
  cpu: "1000m"

# Restart kubelet
sudo systemctl restart kubelet
```

#### Deploy Pod with CPU Pinning

```yaml
# cpu-pinned-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-pinned-pod
spec:
  containers:
  - name: app
    image: ubuntu:22.04
    command: ["sleep", "infinity"]
    resources:
      requests:
        memory: 2Gi
        cpu: 4  # Must be integer for CPU pinning
      limits:
        memory: 2Gi
        cpu: 4
  # QoS class must be Guaranteed for CPU pinning
```

```bash
# Verify CPU affinity in pod
kubectl exec -it cpu-pinned-pod -- taskset -cp 1
```

### 2. Topology Manager

Topology Manager aligns resource allocation (CPU, devices, memory) to NUMA nodes.

```bash
# Edit kubelet configuration
sudo vi /var/lib/kubelet/config.yaml

# Configure Topology Manager
topologyManagerPolicy: single-numa-node  # Most strict
# Options: none, best-effort, restricted, single-numa-node

topologyManagerScope: pod  # or container

# Restart kubelet
sudo systemctl restart kubelet
```

### 3. Node Feature Discovery (NFD)

NFD detects hardware features and labels nodes accordingly.

```bash
# Deploy NFD
kubectl apply -k https://github.com/kubernetes-sigs/node-feature-discovery/deployment/overlays/default?ref=v0.15.0

# Verify NFD labels
kubectl get nodes -o json | jq '.items[].metadata.labels' | grep feature.node

# Example labels:
# feature.node.kubernetes.io/cpu-cpuid.AVX2=true
# feature.node.kubernetes.io/cpu-cpuid.AVX512=true
# feature.node.kubernetes.io/network-sriov.capable=true
```

### 4. GPU Support

#### Install NVIDIA GPU Operator

```bash
# Add Helm repository
helm repo add nvidia https://nvidia.github.io/gpu-operator
helm repo update

# Install GPU operator
helm install gpu-operator nvidia/gpu-operator \
  --namespace gpu-operator-resources \
  --create-namespace \
  --wait

# Verify GPU nodes
kubectl get nodes -l nvidia.com/gpu.present=true
```

#### Deploy GPU Pod

```yaml
# gpu-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  containers:
  - name: cuda-app
    image: nvidia/cuda:12.0.0-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      limits:
        nvidia.com/gpu: 1
```

### 5. FPGA/Accelerator Cards

For Intel FPGAs or other accelerator cards:

```bash
# Install device plugin (example for Intel FPGA)
kubectl apply -f https://raw.githubusercontent.com/intel/intel-device-plugins-for-kubernetes/main/deployments/fpga_plugin/fpga_plugin.yaml

# Example pod using FPGA
apiVersion: v1
kind: Pod
metadata:
  name: fpga-pod
spec:
  containers:
  - name: fpga-app
    image: fpga-workload:latest
    resources:
      limits:
        fpga.intel.com/region-ce48969398f05f33946d560708be108a: 1
```

## Cluster Deployment

### 1. Cluster Setup with kubeadm

#### Initialize Control Plane

```bash
# Initialize cluster with specific configurations
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --kubernetes-version=v1.28.0 \
  --apiserver-advertise-address=<CONTROL_PLANE_IP>

# Configure kubectl
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

#### Install CNI Plugin

For high-performance networking, use Calico or Cilium:

```bash
# Install Calico
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

# Or install Cilium
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --version 1.14.5 \
  --namespace kube-system \
  --set ipam.mode=kubernetes
```

### 2. Join Worker Nodes

```bash
# On worker nodes, run the join command from kubeadm init output
sudo kubeadm join <CONTROL_PLANE_IP>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

### 3. Label Worker Nodes

```bash
# Label nodes for specific workloads
kubectl label node worker-1 node-role.kubernetes.io/worker=worker
kubectl label node worker-1 workload=nfvi
kubectl label node worker-1 sriov=enabled
kubectl label node worker-1 dpdk=enabled
```

## Performance Tuning

### 1. Kernel Tuning

```bash
# Create sysctl configuration for performance
cat <<EOF | sudo tee /etc/sysctl.d/99-telco-nfvi.conf
# Network performance
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728
net.core.rmem_default = 16777216
net.core.wmem_default = 16777216
net.ipv4.tcp_rmem = 4096 87380 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864
net.core.netdev_max_backlog = 250000
net.core.somaxconn = 65535

# Disable IPv6 if not needed
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1

# VM tuning
vm.swappiness = 0
vm.min_free_kbytes = 1048576

# Kernel tuning for real-time
kernel.sched_rt_runtime_us = -1
kernel.numa_balancing = 0
EOF

sudo sysctl -p /etc/sysctl.d/99-telco-nfvi.conf
```

### 2. CPU Isolation

Isolate CPUs for VNF workloads:

```bash
# Edit GRUB
sudo vi /etc/default/grub

# Isolate CPUs 4-15 for VNF workloads
GRUB_CMDLINE_LINUX="isolcpus=4-15 nohz_full=4-15 rcu_nocbs=4-15"

sudo update-grub
sudo reboot
```

### 3. Real-time Kernel (Optional)

For ultra-low latency requirements:

```bash
# Install real-time kernel
sudo apt-get install linux-image-rt-amd64

# Update GRUB to use RT kernel
sudo update-grub
sudo reboot

# Verify RT kernel
uname -r | grep rt
```

### 4. IRQ Affinity

Pin network device interrupts to specific CPUs:

```bash
# Install irqbalance
sudo apt-get install irqbalance

# Disable irqbalance for manual control
sudo systemctl stop irqbalance
sudo systemctl disable irqbalance

# Set IRQ affinity for network device
# Find IRQ number
cat /proc/interrupts | grep eth0

# Set affinity to CPU 2-3
echo 0c | sudo tee /proc/irq/<IRQ_NUMBER>/smp_affinity
```

## Monitoring and Troubleshooting

### 1. Performance Monitoring

#### Deploy Prometheus and Grafana

```bash
# Add Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace

# Access Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
```

#### Monitor SR-IOV

```bash
# Check SR-IOV device plugin logs
kubectl logs -n kube-system -l app=sriovdp -f

# Check VF allocation
kubectl get node <node-name> -o json | jq '.status.allocatable'
```

#### Monitor Huge Pages

```bash
# Check huge pages status on node
ssh node-name cat /proc/meminfo | grep -i huge

# Check pod huge pages usage
kubectl describe pod <pod-name> | grep -i huge
```

### 2. Troubleshooting Common Issues

#### SR-IOV VF Not Available

```bash
# Check if VFs are created
ip link show | grep vf

# Check device plugin status
kubectl get pods -n kube-system | grep sriov

# Check node resources
kubectl describe node <node-name> | grep intel.com/intel_sriov
```

#### DPDK Application Not Starting

```bash
# Check huge pages
cat /proc/meminfo | grep Huge

# Check IOMMU groups
ls /sys/kernel/iommu_groups/

# Check vfio-pci binding
lspci -k | grep -A 3 Ethernet

# Check container privileges
kubectl describe pod <pod-name> | grep -i securityContext
```

#### CPU Pinning Not Working

```bash
# Check CPU Manager policy
kubectl get --raw /api/v1/nodes/<node-name>/proxy/configz | jq '.kubeletconfig.cpuManagerPolicy'

# Check pod QoS class
kubectl get pod <pod-name> -o json | jq '.status.qosClass'
# Should be "Guaranteed" for CPU pinning

# Check CPU allocation in pod
kubectl exec -it <pod-name> -- taskset -cp 1
```

### 3. Logging and Debugging

```bash
# Collect kubelet logs
sudo journalctl -u kubelet -f

# Check device plugin logs
kubectl logs -n kube-system <device-plugin-pod> -f

# Debug network attachments
kubectl describe network-attachment-definitions

# Check pod events
kubectl describe pod <pod-name>
```

## Best Practices

### 1. Resource Management

- **Reserve Resources**: Always reserve CPUs and memory for system and Kubernetes components
- **Use QoS Classes**: Deploy critical VNFs with Guaranteed QoS class
- **Huge Pages Allocation**: Allocate huge pages at boot time for better reliability
- **NUMA Awareness**: Use Topology Manager with `single-numa-node` policy for best performance

### 2. Security

```yaml
# Use Pod Security Standards
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: telco-psp
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  allowedCapabilities:
    - NET_ADMIN
    - IPC_LOCK
    - SYS_NICE
  volumes:
    - 'emptyDir'
    - 'configMap'
    - 'secret'
    - 'hostPath'
  hostNetwork: false
  hostIPC: false
  hostPID: false
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
```

### 3. High Availability

- **Multi-Master Setup**: Deploy 3+ control plane nodes for HA
- **Spread Workloads**: Use pod anti-affinity to distribute VNFs across nodes
- **Backup ETCD**: Regular ETCD backups for disaster recovery

```yaml
# Example pod anti-affinity
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vnf-deployment
spec:
  replicas: 3
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - vnf
            topologyKey: kubernetes.io/hostname
```

### 4. Capacity Planning

```bash
# Calculate required resources:
# - Control plane: 4 vCPU, 8GB RAM minimum
# - Worker node: 16+ vCPU, 64GB+ RAM
# - Huge pages: 30-50% of total memory
# - SR-IOV VFs: Plan 2-4 VFs per VNF
# - Storage: NVMe for logs and temporary data
```

### 5. Testing and Validation

```bash
# Performance testing tools
# Install iperf3 for network testing
kubectl run iperf3-server --image=networkstatic/iperf3 -- -s
kubectl run iperf3-client --image=networkstatic/iperf3 -- -c <server-ip> -t 30

# Latency testing
kubectl run ping-test --image=busybox -- ping -c 100 <target-ip>

# Stress testing for VNFs
kubectl run stress-test --image=polinux/stress -- stress --cpu 4 --io 2 --vm 2 --vm-bytes 1G --timeout 60s
```

### 6. Documentation and Change Management

- Maintain documentation for all hardware configurations
- Document BIOS settings for each server model
- Keep track of SR-IOV VF allocations per node
- Document network topology and VLAN assignments
- Version control all Kubernetes manifests

### 7. Upgrade Strategy

```bash
# Always test upgrades in staging environment
# Upgrade order:
# 1. Backup ETCD
# 2. Upgrade control plane (one node at a time)
# 3. Upgrade CNI plugins
# 4. Upgrade device plugins
# 5. Upgrade worker nodes (cordon and drain first)

# Example node upgrade
kubectl cordon worker-1
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
# Perform upgrade on worker-1
kubectl uncordon worker-1
```

## Conclusion

Building a telco-grade NFVI Kubernetes cluster requires careful planning and configuration of multiple components. This documentation provides a comprehensive guide to deploying SR-IOV, DPDK, huge pages, and other hardware accelerators necessary for high-performance VNF/CNF workloads.

Key takeaways:
- Hardware selection and BIOS configuration are critical
- SR-IOV provides near-native network performance
- DPDK bypasses the kernel for ultra-fast packet processing
- Huge pages reduce memory overhead for large workloads
- CPU pinning and NUMA awareness optimize performance
- Proper monitoring and troubleshooting procedures ensure reliability

For production deployments, always test configurations in a staging environment and maintain comprehensive documentation of your infrastructure.

## References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [SR-IOV Network Device Plugin](https://github.com/k8snetworkplumbingwg/sriov-network-device-plugin)
- [DPDK Official Documentation](https://doc.dpdk.org/)
- [Multus CNI](https://github.com/k8snetworkplumbingwg/multus-cni)
- [Node Feature Discovery](https://github.com/kubernetes-sigs/node-feature-discovery)
- [CPU Manager](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/)
- [Topology Manager](https://kubernetes.io/docs/tasks/administer-cluster/topology-manager/)
- [NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator)

## Contributing

Contributions to improve this documentation are welcome. Please submit issues or pull requests to the repository.

## License

This documentation is provided as-is for educational and reference purposes.
