# Performance Tuning for Telco Kubernetes

## Table of Contents
1. [Performance Overview](#performance-overview)
2. [CPU Performance Tuning](#cpu-performance-tuning)
3. [Memory Optimization](#memory-optimization)
4. [Network Performance](#network-performance)
5. [Storage Optimization](#storage-optimization)
6. [Kubernetes Scheduler Tuning](#kubernetes-scheduler-tuning)
7. [Real-time Kernel Configuration](#real-time-kernel-configuration)

## Performance Overview

### Performance Requirements for Telco Workloads

| Metric | Target | Workload Example |
|--------|--------|------------------|
| **Latency (P99)** | < 1 ms | 5G UPF, vFW |
| **Throughput** | Line rate (10-100 Gbps) | DPI, Load Balancer |
| **Packet Loss** | < 0.001% | All CNFs |
| **Jitter** | < 100 μs | VoLTE, IMS |
| **CPU Efficiency** | > 80% utilization | All workloads |

### Performance Tuning Checklist

- [ ] CPU frequency scaling disabled
- [ ] CPU isolation configured
- [ ] Huge pages allocated
- [ ] NUMA awareness enabled
- [ ] IRQ affinity set
- [ ] Network tuning applied
- [ ] Real-time kernel (if needed)
- [ ] Container resource limits set

## CPU Performance Tuning

### Disable CPU Frequency Scaling

```bash
# Disable Intel P-states
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Make persistent
sudo apt install -y cpufrequtils
echo 'GOVERNOR="performance"' | sudo tee /etc/default/cpufrequtils

# For newer kernels, use tuned
sudo apt install -y tuned
sudo tuned-adm profile latency-performance

# Verify
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

### CPU Pinning for Pods

```yaml
# Example pod with dedicated CPUs
apiVersion: v1
kind: Pod
metadata:
  name: cpu-pinned-pod
spec:
  containers:
  - name: app
    image: my-telco-app:latest
    resources:
      requests:
        cpu: "4"      # Must be integer for exclusive CPUs
        memory: "4Gi"
      limits:
        cpu: "4"      # Must match requests
        memory: "4Gi"
  # Guaranteed QoS class required for CPU pinning
  nodeSelector:
    cpumanager: "true"
```

### Verify CPU Pinning

```bash
# Check CPU allocation in pod
kubectl exec cpu-pinned-pod -- taskset -cp 1

# Check CPU Manager state
cat /var/lib/kubelet/cpu_manager_state

# Monitor CPU usage per core
kubectl exec cpu-pinned-pod -- mpstat -P ALL 1
```

### CPU Isolation Validation

```bash
# Check isolated CPUs
cat /sys/devices/system/cpu/isolated

# Verify no processes on isolated CPUs (except pinned workloads)
for cpu in {2..31}; do
  echo "CPU $cpu:"
  ps -eLo psr,comm | awk -v cpu=$cpu '$1 == cpu {print $2}' | sort | uniq -c
done
```

### Disable Turbo Boost (for deterministic performance)

```bash
# Intel
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# AMD
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost

# Verify
cat /sys/devices/system/cpu/intel_pstate/no_turbo  # Should show 1
```

## Memory Optimization

### NUMA Configuration

```bash
# Check NUMA topology
numactl --hardware
lscpu | grep NUMA

# Verify NUMA balancing is disabled
cat /proc/sys/kernel/numa_balancing  # Should be 0

# Check NUMA statistics
numastat

# Per-process NUMA stats
numastat -p $(pidof kubelet)
```

### Huge Pages in Pods

```yaml
# Pod using huge pages
apiVersion: v1
kind: Pod
metadata:
  name: hugepages-pod
spec:
  containers:
  - name: app
    image: dpdk-app:latest
    resources:
      requests:
        memory: "2Gi"
        hugepages-1Gi: "2Gi"
      limits:
        memory: "2Gi"
        hugepages-1Gi: "2Gi"
    volumeMounts:
    - name: hugepages
      mountPath: /dev/hugepages
  volumes:
  - name: hugepages
    emptyDir:
      medium: HugePages-1Gi
```

### Memory Pinning

```yaml
# Pod with memory and CPU on same NUMA node
apiVersion: v1
kind: Pod
metadata:
  name: numa-aligned-pod
spec:
  containers:
  - name: app
    image: my-app:latest
    resources:
      requests:
        cpu: "4"
        memory: "8Gi"
      limits:
        cpu: "4"
        memory: "8Gi"
  # Topology Manager ensures NUMA alignment
  nodeSelector:
    topology-manager: "true"
```

### Verify NUMA Alignment

```bash
# Check pod's NUMA allocation
POD_ID=$(kubectl get pod numa-aligned-pod -o jsonpath='{.status.containerStatuses[0].containerID}' | cut -d/ -f3)
CONTAINER_PID=$(sudo crictl inspect $POD_ID | jq -r .info.pid)

# Check NUMA memory binding
cat /proc/$CONTAINER_PID/numa_maps

# Verify CPU and memory are on same NUMA node
numactl --show $CONTAINER_PID
```

## Network Performance

### NIC Tuning

```bash
# Increase ring buffer sizes
sudo ethtool -G ens1f0 rx 4096 tx 4096

# Enable hardware offloads
sudo ethtool -K ens1f0 rx on tx on gso on tso on gro on lro on

# Set interrupt coalescing (reduce interrupts)
sudo ethtool -C ens1f0 rx-usecs 50 tx-usecs 50

# Enable RSS (Receive Side Scaling)
sudo ethtool -L ens1f0 combined 8

# Verify settings
sudo ethtool -g ens1f0
sudo ethtool -k ens1f0
sudo ethtool -c ens1f0
```

### Sysctl Network Tuning

Create `/etc/sysctl.d/99-network-performance.conf`:

```ini
# TCP buffer sizes
net.core.rmem_max = 536870912
net.core.wmem_max = 536870912
net.core.rmem_default = 33554432
net.core.wmem_default = 33554432
net.ipv4.tcp_rmem = 4096 87380 536870912
net.ipv4.tcp_wmem = 4096 65536 536870912

# Increase max connections
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.core.netdev_max_backlog = 250000

# TCP optimization
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_no_metrics_save = 1
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_keepalive_intvl = 15

# UDP buffer
net.ipv4.udp_rmem_min = 8192
net.ipv4.udp_wmem_min = 8192

# Connection tracking
net.netfilter.nf_conntrack_max = 1048576
net.netfilter.nf_conntrack_tcp_timeout_established = 600
```

Apply:

```bash
sudo sysctl -p /etc/sysctl.d/99-network-performance.conf
```

### IRQ Affinity for Network

```bash
#!/bin/bash
# Set IRQ affinity for NIC queues to specific CPUs

NIC="ens1f0"
START_CPU=2  # Start from CPU 2 (0-1 reserved for system)

# Get IRQ numbers for the NIC
IRQS=$(grep $NIC /proc/interrupts | awk '{print $1}' | tr -d ':')

CPU=$START_CPU
for irq in $IRQS; do
    # Set CPU affinity (bitmask)
    printf "%x" $((1 << $CPU)) | sudo tee /proc/irq/$irq/smp_affinity
    echo "IRQ $irq -> CPU $CPU"
    CPU=$((CPU + 1))
done

# Disable irqbalance (conflicts with manual affinity)
sudo systemctl disable irqbalance
sudo systemctl stop irqbalance
```

### CNI Performance Tuning

#### Calico Performance Mode

```yaml
# Enable eBPF dataplane for better performance
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    linuxDataplane: BPF
    mtu: 9000  # Jumbo frames
  calicoNetwork:
    nodeAddressAutodetectionV4:
      interface: "ens.*"
---
# Disable kube-proxy (eBPF replaces it)
apiVersion: v1
kind: ConfigMap
metadata:
  name: calico-config
  namespace: kube-system
data:
  bpf_enabled: "true"
  bpf_kube_proxy_iptables_cleanup_enabled: "true"
```

### Network Policy Performance

```bash
# Use ipset for better iptables performance
kubectl patch felixconfiguration default --type='merge' -p \
  '{"spec":{"iptablesBackend":"NFT"}}'

# Reduce iptables refresh rate
kubectl patch felixconfiguration default --type='merge' -p \
  '{"spec":{"iptablesRefreshInterval":"60s"}}'
```

## Storage Optimization

### Local NVMe Configuration

```bash
# Check NVMe status
sudo nvme list

# Set I/O scheduler to none for NVMe
echo none | sudo tee /sys/block/nvme0n1/queue/scheduler

# Increase queue depth
echo 1024 | sudo tee /sys/block/nvme0n1/queue/nr_requests

# Disable NCQ on SATA (if applicable)
echo 1 | sudo tee /sys/block/sda/device/queue_depth
```

### Storage Class Optimization

```yaml
# High-performance local storage
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-nvme-performance
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: "local"
---
# Persistent volume with performance options
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-nvme
spec:
  capacity:
    storage: 100Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-nvme-performance
  local:
    path: /mnt/nvme0n1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - worker-1
```

### Mount Options for Performance

```yaml
# Pod with optimized volume mount
apiVersion: v1
kind: Pod
metadata:
  name: storage-performance-pod
spec:
  containers:
  - name: app
    image: my-app:latest
    volumeMounts:
    - name: data
      mountPath: /data
      mountPropagation: HostToContainer
  volumes:
  - name: data
    hostPath:
      path: /mnt/nvme0n1/data
      type: DirectoryOrCreate
  # XFS mount options for better performance
  # (applied at host level)
  # mount -o noatime,nodiratime,nobarrier /dev/nvme0n1 /mnt/nvme0n1
```

## Kubernetes Scheduler Tuning

### Custom Scheduler Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scheduler-config
  namespace: kube-system
data:
  scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: telco-scheduler
      plugins:
        # Prioritize nodes with best NUMA alignment
        score:
          enabled:
          - name: NodeResourcesFit
            weight: 10
          - name: NodeResourcesBalancedAllocation
            weight: 5
      pluginConfig:
      - name: NodeResourcesFit
        args:
          scoringStrategy:
            type: LeastAllocated
            resources:
            - name: cpu
              weight: 1
            - name: memory
              weight: 1
            - name: intel.com/intelx710
              weight: 2  # Prioritize SR-IOV resources
```

### Pod Priority and Preemption

```yaml
# High priority class for critical CNFs
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: telco-critical
value: 1000000
globalDefault: false
description: "Critical telco network functions"
---
# Medium priority for standard workloads
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: telco-standard
value: 100000
globalDefault: true
description: "Standard telco workloads"
---
# Use in pod
apiVersion: v1
kind: Pod
metadata:
  name: critical-cnf
spec:
  priorityClassName: telco-critical
  containers:
  - name: cnf
    image: critical-cnf:latest
```

## Real-time Kernel Configuration

### Install Real-time Kernel

```bash
# Ubuntu
sudo apt install -y linux-image-realtime linux-headers-realtime

# Update GRUB to boot RT kernel
sudo sed -i 's/GRUB_DEFAULT=0/GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux realtime"/' /etc/default/grub
sudo update-grub

# Reboot
sudo reboot

# Verify RT kernel
uname -a | grep PREEMPT
```

### RT Kernel Tuning

```bash
# Set RT throttling (default is too restrictive)
echo -1 | sudo tee /proc/sys/kernel/sched_rt_runtime_us

# Make persistent
echo "kernel.sched_rt_runtime_us = -1" | sudo tee -a /etc/sysctl.conf

# Verify
cat /proc/sys/kernel/sched_rt_runtime_us  # Should be -1
```

### RT Pod Configuration

```yaml
# Pod with real-time priority
apiVersion: v1
kind: Pod
metadata:
  name: rt-pod
spec:
  containers:
  - name: rt-app
    image: rt-app:latest
    securityContext:
      privileged: true
      capabilities:
        add:
        - SYS_NICE
        - IPC_LOCK
    resources:
      requests:
        cpu: "4"
        memory: "4Gi"
      limits:
        cpu: "4"
        memory: "4Gi"
    env:
    - name: RT_PRIORITY
      value: "80"  # SCHED_FIFO priority (1-99)
```

## Performance Monitoring

### Install Performance Tools

```bash
# Install monitoring tools
sudo apt install -y \
    sysstat \
    iotop \
    iftop \
    htop \
    perf-tools-unstable \
    bpfcc-tools \
    linux-tools-common

# Enable sysstat
sudo systemctl enable sysstat
sudo systemctl start sysstat
```

### Performance Benchmarking

```bash
# CPU performance
sysbench cpu --threads=16 --time=60 run

# Memory bandwidth
sysbench memory --memory-total-size=100G --threads=16 run

# Network performance
iperf3 -s &  # On server
iperf3 -c <server-ip> -t 60 -P 16 -w 1M

# Storage IOPS
fio --name=random-write --ioengine=libaio --iodepth=32 \
  --rw=randwrite --bs=4k --direct=1 --size=1G --numjobs=4 \
  --runtime=60 --group_reporting
```

### Continuous Performance Monitoring

```bash
# Monitor system performance
sar -u 1 60  # CPU utilization
sar -r 1 60  # Memory utilization
sar -n DEV 1 60  # Network utilization

# Monitor context switches (should be low)
sar -w 1 60

# Check for CPU migrations (should be zero for pinned processes)
perf stat -e migrations,context-switches -p <pid> sleep 60
```

## Performance Validation Checklist

```bash
#!/bin/bash
echo "=== Performance Validation ==="

# 1. CPU frequency
echo "CPU Frequency Governor:"
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor | sort -u

# 2. CPU isolation
echo "Isolated CPUs:"
cat /sys/devices/system/cpu/isolated

# 3. NUMA balancing
echo "NUMA Balancing (should be 0):"
cat /proc/sys/kernel/numa_balancing

# 4. Transparent Huge Pages (should be never)
echo "THP:"
cat /sys/kernel/mm/transparent_hugepage/enabled

# 5. Huge Pages
echo "Huge Pages:"
grep Huge /proc/meminfo

# 6. Network optimization
echo "TCP Congestion Control:"
sysctl net.ipv4.tcp_congestion_control

# 7. IRQ balance (should be inactive)
echo "IRQBalance Status:"
systemctl is-active irqbalance

# 8. RT throttling
echo "RT Throttling (should be -1):"
cat /proc/sys/kernel/sched_rt_runtime_us

echo "=== Validation Complete ==="
```

## Next Steps

1. [Monitoring and Observability](07-monitoring.md)
2. [Hardware Accelerators](08-accelerators.md)
3. [Security Hardening](09-security.md)
