# DPDK Setup and Configuration

## Table of Contents
1. [DPDK Overview](#dpdk-overview)
2. [DPDK Installation](#dpdk-installation)
3. [DPDK Configuration](#dpdk-configuration)
4. [CPU Manager Configuration](#cpu-manager-configuration)
5. [Building DPDK Applications](#building-dpdk-applications)
6. [DPDK in Kubernetes](#dpdk-in-kubernetes)
7. [Performance Testing](#performance-testing)

## DPDK Overview

### What is DPDK?

DPDK (Data Plane Development Kit) is a set of libraries and drivers for fast packet processing. It enables:

- **Kernel bypass**: Direct user-space access to NICs
- **Zero-copy networking**: Eliminates memory copies
- **Poll-mode drivers (PMD)**: Reduces interrupt overhead
- **Lock-free queues**: Minimizes synchronization overhead
- **CPU affinity**: Pins threads to specific cores

### DPDK Benefits for Telco Workloads

| Feature | Benefit | Use Case |
|---------|---------|----------|
| **Line-rate processing** | 10-100 Gbps per core | 5G UPF, DPI, Firewall |
| **Low latency** | < 10 microseconds | IMS, VoLTE, RAN |
| **High PPS** | Millions of packets/sec | DNS, DHCP, RADIUS |
| **Hardware offload** | Checksums, RSS, VLAN | All CNFs |

### DPDK Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  DPDK Application                        │
│            (VPP, OVS-DPDK, DPDK-based CNF)              │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                 DPDK Libraries                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │ EAL Core │  │ Mbuf Lib │  │ Ring Lib │             │
│  │ (Init)   │  │ (Buffers)│  │ (Queues) │             │
│  └──────────┘  └──────────┘  └──────────┘             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │Mempool   │  │ Hash Lib │  │ LPM Lib  │             │
│  │  Lib     │  │          │  │(Routing) │             │
│  └──────────┘  └──────────┘  └──────────┘             │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                Poll Mode Drivers (PMD)                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │Intel i40e│  │Mellanox  │  │ VirtIO   │             │
│  │   PMD    │  │mlx5 PMD  │  │   PMD    │             │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘             │
└───────┼─────────────┼─────────────┼───────────────────┘
        │             │             │
┌───────▼─────────────▼─────────────▼───────────────────┐
│              Hardware (NICs, VFs)                      │
└────────────────────────────────────────────────────────┘
```

## DPDK Installation

### Install Dependencies

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y \
    build-essential \
    libnuma-dev \
    libpcap-dev \
    python3-pip \
    python3-pyelftools \
    pkg-config \
    meson \
    ninja-build \
    libbsd-dev \
    libelf-dev \
    zlib1g-dev

# RHEL/Rocky/CentOS
sudo dnf install -y \
    gcc \
    make \
    numactl-devel \
    libpcap-devel \
    python3-pip \
    python3-pyelftools \
    pkgconfig \
    meson \
    ninja-build \
    libbsd-devel \
    elfutils-libelf-devel \
    zlib-devel
```

### Download and Install DPDK

```bash
# Download DPDK (LTS version recommended)
cd /opt
DPDK_VERSION=23.11
sudo wget https://fast.dpdk.org/rel/dpdk-${DPDK_VERSION}.tar.xz
sudo wget https://fast.dpdk.org/rel/dpdk-${DPDK_VERSION}.tar.xz.sha256

# Verify checksum before extracting
sha256sum -c dpdk-${DPDK_VERSION}.tar.xz.sha256

sudo tar xf dpdk-${DPDK_VERSION}.tar.xz
cd dpdk-${DPDK_VERSION}

# Configure build with meson
meson setup build \
    -Dexamples=all \
    -Dtests=true \
    -Denable_kmods=true \
    -Dmax_ethports=32 \
    -Dmax_numa_nodes=2

# Build DPDK
cd build
ninja
sudo ninja install
sudo ldconfig

# Verify installation
pkg-config --modversion libdpdk
```

### Alternative: Install from Package Manager

```bash
# Ubuntu 22.04
sudo apt install -y dpdk dpdk-dev

# RHEL/Rocky 9
sudo dnf install -y dpdk dpdk-devel dpdk-tools
```

## DPDK Configuration

### Load Required Kernel Modules

```bash
# Load UIO module (older method)
sudo modprobe uio_pci_generic

# Or load VFIO module (preferred, better security)
sudo modprobe vfio-pci

# Make persistent
cat <<EOF | sudo tee /etc/modules-load.d/dpdk.conf
vfio-pci
uio_pci_generic
EOF
```

### Configure Huge Pages for DPDK

DPDK requires huge pages for efficient memory management.

```bash
# Allocate huge pages (if not done during node preparation)
# 1GB pages (preferred for DPDK)
echo 32 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages

# 2MB pages (alternative)
echo 4096 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Mount huge pages
sudo mkdir -p /dev/hugepages
sudo mount -t hugetlbfs -o pagesize=1G none /dev/hugepages

# Verify
cat /proc/meminfo | grep Huge
```

### Bind NICs to DPDK-Compatible Driver

Use `dpdk-devbind.py` script to bind NICs:

```bash
# Find the script location
DEVBIND_SCRIPT=$(find /opt /usr -name "dpdk-devbind.py" 2>/dev/null | head -1)

# Check network device status
sudo $DEVBIND_SCRIPT --status

# Bind NICs to vfio-pci (recommended)
# First, identify the PCI address: e.g., 0000:3b:00.0
sudo $DEVBIND_SCRIPT --bind=vfio-pci 0000:3b:00.0

# Or bind to uio_pci_generic
sudo $DEVBIND_SCRIPT --bind=uio_pci_generic 0000:3b:00.0

# Bind multiple VFs at once
for vf_pci in $(lspci | grep "Virtual Function" | awk '{print $1}'); do
    sudo $DEVBIND_SCRIPT --bind=vfio-pci 0000:$vf_pci
done

# Unbind from DPDK (return to kernel)
sudo $DEVBIND_SCRIPT --bind=i40e 0000:3b:00.0
```

### Configure DPDK Environment Variables

```bash
# Add to ~/.bashrc or /etc/environment
export RTE_SDK=/opt/dpdk-23.11
export RTE_TARGET=x86_64-native-linuxapp-gcc
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig

# DPDK runtime options
export DPDK_NUM_MBUF=8192
export DPDK_MBUF_SIZE=2048
```

### Test DPDK Installation

```bash
# Run testpmd application
sudo testpmd -l 0-3 -n 4 -- -i

# In testpmd prompt:
# show port info all
# start
# show port stats all
# stop
# quit
```

## CPU Manager Configuration

Kubernetes CPU Manager ensures pods get dedicated CPUs for DPDK workloads.

### Enable CPU Manager in Kubelet

Edit `/var/lib/kubelet/config.yaml`:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cpuManagerPolicy: static
cpuManagerReconcilePeriod: 10s
topologyManagerPolicy: single-numa-node
reservedSystemCPUs: "0-1"  # Reserve CPUs for system/kubelet
```

Or add flags to kubelet service:

```bash
# Edit /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
# Add these flags:
--cpu-manager-policy=static
--topology-manager-policy=single-numa-node
--reserved-cpus=0-1

# Restart kubelet
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# Verify CPU Manager is active
sudo journalctl -u kubelet | grep -i "cpu manager"
```

### Label Nodes for DPDK Workloads

```bash
# Label nodes that have DPDK-capable hardware
kubectl label node worker-1 dpdk=enabled
kubectl label node worker-1 hugepages=1Gi

# Verify
kubectl get nodes -L dpdk,hugepages
```

## Building DPDK Applications

### Example: Simple DPDK Packet Forwarder

```c
// simple-fwd.c
#include <rte_eal.h>
#include <rte_ethdev.h>
#include <rte_mbuf.h>

#define RX_RING_SIZE 1024
#define TX_RING_SIZE 1024
#define NUM_MBUFS 8191
#define MBUF_CACHE_SIZE 250
#define BURST_SIZE 32

static struct rte_mempool *mbuf_pool;

static void port_init(uint16_t port) {
    struct rte_eth_conf port_conf = {0};
    struct rte_eth_rxconf rxconf;
    struct rte_eth_txconf txconf;
    
    // Configure port
    rte_eth_dev_configure(port, 1, 1, &port_conf);
    
    // Allocate RX queue
    rte_eth_rx_queue_setup(port, 0, RX_RING_SIZE,
        rte_eth_dev_socket_id(port), &rxconf, mbuf_pool);
    
    // Allocate TX queue
    rte_eth_tx_queue_setup(port, 0, TX_RING_SIZE,
        rte_eth_dev_socket_id(port), &txconf);
    
    // Start device
    rte_eth_dev_start(port);
    rte_eth_promiscuous_enable(port);
}

int main(int argc, char *argv[]) {
    struct rte_mbuf *bufs[BURST_SIZE];
    uint16_t port, nb_rx, nb_tx;
    
    // Initialize EAL
    int ret = rte_eal_init(argc, argv);
    if (ret < 0)
        rte_exit(EXIT_FAILURE, "Error with EAL initialization\n");
    
    // Create mbuf pool
    mbuf_pool = rte_pktmbuf_pool_create("MBUF_POOL", NUM_MBUFS,
        MBUF_CACHE_SIZE, 0, RTE_MBUF_DEFAULT_BUF_SIZE, rte_socket_id());
    
    // Initialize port 0
    port_init(0);
    
    // Main loop: receive and transmit packets
    while (1) {
        nb_rx = rte_eth_rx_burst(0, 0, bufs, BURST_SIZE);
        if (nb_rx > 0) {
            nb_tx = rte_eth_tx_burst(0, 0, bufs, nb_rx);
            
            // Free unsent packets
            for (uint16_t i = nb_tx; i < nb_rx; i++)
                rte_pktmbuf_free(bufs[i]);
        }
    }
    
    return 0;
}
```

### Compile DPDK Application

```bash
# Using pkg-config
gcc simple-fwd.c -o simple-fwd \
    $(pkg-config --cflags --libs libdpdk) \
    -lnuma -lpthread

# Or using meson
cat > meson.build <<EOF
project('simple-fwd', 'C')
dpdk = dependency('libdpdk')
executable('simple-fwd', 'simple-fwd.c', dependencies: dpdk)
EOF

meson setup build
cd build && ninja
```

## DPDK in Kubernetes

### Create DPDK-Enabled Pod

```yaml
# dpdk-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: dpdk-testpmd
  annotations:
    k8s.v1.cni.cncf.io/networks: dataplane-net1, dataplane-net2
spec:
  containers:
  - name: testpmd
    image: dpdk:23.11
    command: ["/bin/bash", "-c"]
    args:
    - |
      testpmd -l 2-5 -n 4 --huge-dir /dev/hugepages \
        --proc-type auto --file-prefix pg -- \
        --forward-mode=macswap --nb-cores=2 \
        --rxq=2 --txq=2 --port-topology=chained
    securityContext:
      privileged: true
      capabilities:
        add:
        - IPC_LOCK
        - NET_ADMIN
        - NET_RAW
    resources:
      requests:
        memory: "8Gi"
        cpu: "4"
        hugepages-1Gi: "4Gi"
        intel.com/intelx710: "2"
      limits:
        memory: "8Gi"
        cpu: "4"
        hugepages-1Gi: "4Gi"
        intel.com/intelx710: "2"
    volumeMounts:
    - name: hugepages
      mountPath: /dev/hugepages
    - name: lib-modules
      mountPath: /lib/modules
      readOnly: true
  volumes:
  - name: hugepages
    emptyDir:
      medium: HugePages-1Gi
  - name: lib-modules
    hostPath:
      path: /lib/modules
      type: Directory
  nodeSelector:
    dpdk: enabled
  restartPolicy: Never
```

### Build DPDK Container Image

```dockerfile
# Dockerfile
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV DPDK_VERSION=23.11

# Install dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    libnuma-dev \
    libpcap-dev \
    python3-pip \
    python3-pyelftools \
    pkg-config \
    meson \
    ninja-build \
    wget \
    pciutils \
    kmod \
    && rm -rf /var/lib/apt/lists/*

# Download and build DPDK
WORKDIR /opt
RUN wget https://fast.dpdk.org/rel/dpdk-${DPDK_VERSION}.tar.xz && \
    tar xf dpdk-${DPDK_VERSION}.tar.xz && \
    cd dpdk-${DPDK_VERSION} && \
    meson setup build && \
    cd build && \
    ninja && \
    ninja install && \
    ldconfig

# Set environment
ENV RTE_SDK=/opt/dpdk-${DPDK_VERSION}
ENV PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig

WORKDIR /app
CMD ["/bin/bash"]
```

Build and push:

```bash
docker build -t myregistry/dpdk:23.11 .
docker push myregistry/dpdk:23.11
```

### Deploy DPDK Application with Helm

Create Helm chart structure:

```bash
helm create dpdk-app
cd dpdk-app

# Edit values.yaml
cat > values.yaml <<EOF
replicaCount: 1

image:
  repository: myregistry/dpdk-app
  tag: "1.0"
  pullPolicy: IfNotPresent

resources:
  requests:
    memory: "8Gi"
    cpu: "4"
    hugepages-1Gi: "4Gi"
    intel.com/intelx710: "2"
  limits:
    memory: "8Gi"
    cpu: "4"
    hugepages-1Gi: "4Gi"
    intel.com/intelx710: "2"

nodeSelector:
  dpdk: enabled

networks:
  - dataplane-net1
  - dataplane-net2
EOF

# Install
helm install dpdk-app ./dpdk-app
```

## Performance Testing

### Testpmd Benchmarking

```bash
# Start testpmd with 4 cores, 2 RX/TX queues
kubectl exec -it dpdk-testpmd -- testpmd \
  -l 2-5 -n 4 -- \
  --forward-mode=io \
  --nb-cores=2 \
  --rxq=2 --txq=2 \
  --port-topology=chained

# In testpmd:
testpmd> show port info all
testpmd> set fwd io
testpmd> start
testpmd> show port stats all
```

### Expected Performance Metrics

| NIC Speed | Packet Size | Expected PPS | Expected Throughput |
|-----------|-------------|--------------|---------------------|
| 10 GbE | 64 bytes | 14.88 Mpps | 10 Gbps |
| 10 GbE | 1518 bytes | 0.81 Mpps | 10 Gbps |
| 25 GbE | 64 bytes | 37.2 Mpps | 25 Gbps |
| 100 GbE | 64 bytes | 148.8 Mpps | 100 Gbps |

### Packet Generator Testing

```bash
# Use pktgen-dpdk for traffic generation
git clone http://dpdk.org/git/apps/pktgen-dpdk
cd pktgen-dpdk
make

# Run pktgen
sudo ./app/x86_64-native-linuxapp-gcc/pktgen \
  -l 0-3 -n 4 -- \
  -P -m "[1:2].0, [3:4].1"

# In pktgen:
# set 0 count 1000000
# set 0 size 64
# set 0 rate 100
# start 0
```

### Monitoring DPDK Performance

```bash
# Check CPU utilization
top -H -p $(pgrep testpmd)

# Monitor huge pages usage
watch -n 1 "cat /proc/meminfo | grep Huge"

# Check NIC statistics
kubectl exec -it dpdk-testpmd -- ethtool -S net1

# Monitor packet drops
kubectl exec -it dpdk-testpmd -- cat /proc/net/dev
```

### Troubleshooting DPDK Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| EAL init failed | Huge pages not available | Check huge pages allocation |
| Cannot bind NIC | IOMMU not enabled | Enable IOMMU in BIOS and kernel |
| Poor performance | CPU frequency scaling | Disable C-states, P-states |
| Packet drops | Insufficient RX queues | Increase queue count |
| Memory allocation failed | Not enough huge pages | Increase huge pages allocation |
| VF not found | VF not created | Enable SR-IOV and create VFs |

## Next Steps

1. [Cluster Installation](05-cluster-installation.md)
2. [Performance Tuning](06-performance-tuning.md)
3. [Monitoring and Observability](07-monitoring.md)
