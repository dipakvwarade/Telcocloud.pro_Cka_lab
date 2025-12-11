# Node Preparation and OS Configuration

## Table of Contents
1. [Operating System Selection](#operating-system-selection)
2. [BIOS Configuration](#bios-configuration)
3. [Operating System Installation](#operating-system-installation)
4. [Kernel Configuration](#kernel-configuration)
5. [Huge Pages Setup](#huge-pages-setup)
6. [CPU Isolation and Pinning](#cpu-isolation-and-pinning)
7. [System Tuning](#system-tuning)

## Operating System Selection

### Recommended Linux Distributions

| Distribution | Version | Kernel | Use Case |
|-------------|---------|--------|----------|
| **Ubuntu Server** | 22.04 LTS | 5.15+ | General purpose, good hardware support |
| **Red Hat Enterprise Linux** | 8.6+ / 9.x | 4.18+ / 5.14+ | Enterprise support, certified for NFV |
| **CentOS Stream** | 9 | 5.14+ | RHEL upstream, free alternative |
| **Rocky Linux** | 9.x | 5.14+ | RHEL compatible, community-driven |

### Real-Time Kernel Option

For ultra-low latency workloads (e.g., 5G RAN, IMS):
- **Ubuntu RT**: `linux-image-realtime` package
- **RHEL RT**: Red Hat Real-Time Kernel
- **Target Latency**: < 100 microseconds (99.99th percentile)

## BIOS Configuration

### Essential BIOS Settings

Access BIOS/UEFI setup (typically F2, F10, or DEL during boot) and configure:

#### Processor Settings
```
Intel Hyper-Threading Technology: Enabled
Intel Turbo Boost Technology: Enabled (or Disabled for deterministic performance)
Intel VT-x (Virtualization Technology): Enabled
Intel VT-d (Virtualization for Directed I/O): Enabled
C-States: Disabled (for low latency)
P-States: Disabled (for deterministic performance)
```

#### Memory Settings
```
Memory Operating Mode: Optimizer Mode
Node Interleaving: Disabled (for NUMA awareness)
Memory Prefetching: Enabled
```

#### Power Management
```
Power Profile: Maximum Performance
CPU Power Management: Disabled
Package C-State: C0/C1 state
Processor C-State: Disabled
```

#### I/O Settings
```
SR-IOV Support: Enabled
VT-d/IOMMU: Enabled
ACS (Access Control Services): Enabled
Max Payload Size: 256 bytes (or higher)
Max Read Request: 4096 bytes
```

### BIOS Configuration Script (Dell iDRAC Example)

```bash
#!/bin/bash
# Configure Dell server BIOS via RACADM

IDRAC_IP="192.168.1.100"
IDRAC_USER="root"
IDRAC_PASS="calvin"

# Enable virtualization features
racadm -r $IDRAC_IP -u $IDRAC_USER -p $IDRAC_PASS set BIOS.ProcSettings.ProcVirtualization Enabled
racadm -r $IDRAC_IP -u $IDRAC_USER -p $IDRAC_PASS set BIOS.IntegratedDevices.SriovGlobalEnable Enabled

# Disable power management for performance
racadm -r $IDRAC_IP -u $IDRAC_USER -p $IDRAC_PASS set BIOS.SysProfileSettings.SysProfile PerfOptimized
racadm -r $IDRAC_IP -u $IDRAC_USER -p $IDRAC_PASS set BIOS.ProcSettings.ProcC1E Disabled
racadm -r $IDRAC_IP -u $IDRAC_USER -p $IDRAC_PASS set BIOS.ProcSettings.ProcCStates Disabled

# Apply settings and reboot
racadm -r $IDRAC_IP -u $IDRAC_USER -p $IDRAC_PASS jobqueue create BIOS.Setup.1-1
```

## Operating System Installation

### Partitioning Scheme

```
/boot/efi    512 MB    (EFI System Partition)
/boot        1 GB      (ext4)
/            50 GB     (ext4 or xfs)
/var         100 GB    (ext4 or xfs) - for container images and logs
/var/lib     200 GB    (ext4 or xfs) - for kubelet data
swap         0 GB      (Swap must be disabled for Kubernetes)
/data        Remaining (xfs) - for CNF persistent data
```

### Installation Steps (Ubuntu 22.04 Example)

```bash
# 1. Download Ubuntu 22.04 Server ISO
wget https://releases.ubuntu.com/22.04/ubuntu-22.04.3-live-server-amd64.iso

# 2. Create bootable USB or mount ISO for PXE boot

# 3. During installation:
#    - Select "Manual partitioning" for custom layout
#    - DO NOT enable swap
#    - Install OpenSSH server
#    - Disable automatic updates (use manual updates in production)

# 4. Post-installation: Update system
sudo apt update && sudo apt upgrade -y
```

## Kernel Configuration

### Install Required Packages

```bash
# Ubuntu/Debian
sudo apt install -y \
    linux-headers-$(uname -r) \
    build-essential \
    dkms \
    git \
    wget \
    curl \
    pciutils \
    ethtool \
    net-tools \
    iperf3 \
    sysstat \
    numactl \
    cpufrequtils

# RHEL/Rocky/CentOS
sudo dnf install -y \
    kernel-devel \
    kernel-headers \
    gcc \
    make \
    git \
    wget \
    pciutils \
    ethtool \
    net-tools \
    iperf3 \
    sysstat \
    numactl \
    kernel-tools
```

### Kernel Parameters (GRUB Configuration)

Edit `/etc/default/grub` and modify `GRUB_CMDLINE_LINUX`:

```bash
GRUB_CMDLINE_LINUX="console=tty0 console=ttyS0,115200n8 \
    intel_iommu=on iommu=pt \
    default_hugepagesz=1G hugepagesz=1G hugepages=64 \
    hugepagesz=2M hugepages=0 \
    isolcpus=2-31 nohz_full=2-31 rcu_nocbs=2-31 \
    processor.max_cstate=1 intel_idle.max_cstate=0 \
    intel_pstate=disable nosoftlockup \
    audit=0 \
    nmi_watchdog=0 \
    mce=off \
    kthread_cpus=0-1 \
    irqaffinity=0-1 \
    transparent_hugepage=never \
    numa_balancing=disable"
```

#### Parameter Explanation

| Parameter | Purpose |
|-----------|---------|
| `intel_iommu=on iommu=pt` | Enable IOMMU for SR-IOV (use `amd_iommu=on` for AMD) |
| `default_hugepagesz=1G hugepages=64` | Allocate 64x 1GB huge pages (64GB total) |
| `isolcpus=2-31` | Isolate CPUs 2-31 for CNF workloads |
| `nohz_full=2-31` | Disable timer ticks on isolated CPUs |
| `rcu_nocbs=2-31` | Move RCU callbacks off isolated CPUs |
| `processor.max_cstate=1` | Limit CPU sleep states for low latency |
| `intel_pstate=disable` | Use legacy frequency scaling |
| `transparent_hugepage=never` | Disable THP (can cause latency spikes) |
| `numa_balancing=disable` | Disable automatic NUMA balancing |

### Update GRUB and Reboot

```bash
# Ubuntu/Debian
sudo update-grub
sudo reboot

# RHEL/Rocky/CentOS
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo reboot
```

### Verify Kernel Parameters After Reboot

```bash
# Check kernel command line
cat /proc/cmdline

# Verify IOMMU is enabled
dmesg | grep -i iommu

# Check huge pages
cat /proc/meminfo | grep Huge
```

## Huge Pages Setup

### Huge Pages Overview

| Page Size | Use Case | Allocation |
|-----------|----------|------------|
| **4 KB** | Default system pages | Automatic |
| **2 MB** | Medium workloads, flexible | Dynamic/Static |
| **1 GB** | High-performance CNFs, DPDK | Static only (boot time) |

### Configure Huge Pages at Runtime (2MB pages)

```bash
# Allocate 1024 x 2MB huge pages (2GB total)
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Make persistent across reboots
echo "vm.nr_hugepages=1024" | sudo tee -a /etc/sysctl.conf
```

### Mount Huge Pages Filesystem

```bash
# Create mount point
sudo mkdir -p /mnt/huge

# Add to /etc/fstab
echo "nodev /mnt/huge hugetlbfs pagesize=1GB 0 0" | sudo tee -a /etc/fstab
echo "nodev /mnt/huge_2mb hugetlbfs pagesize=2MB 0 0" | sudo tee -a /etc/fstab

# Mount
sudo mount -a

# Verify
mount | grep huge
df -h | grep huge
```

### Verify Huge Pages Configuration

```bash
# Check huge pages status
cat /proc/meminfo | grep -i huge

# Expected output:
# AnonHugePages:         0 kB
# ShmemHugePages:        0 kB
# HugePages_Total:      64        (1GB pages)
# HugePages_Free:       64
# HugePages_Rsvd:        0
# HugePages_Surp:        0
# Hugepagesize:    1048576 kB

# Check per-NUMA node allocation
cat /sys/devices/system/node/node*/hugepages/hugepages-1048576kB/nr_hugepages
```

## CPU Isolation and Pinning

### Identify CPU Topology

```bash
# View CPU topology
lscpu

# View NUMA topology
numactl --hardware

# Detailed CPU info with NUMA mapping
lscpu --extended

# Example output interpretation:
# NUMA node0 CPU(s): 0-15,32-47   (Physical cores + HT siblings)
# NUMA node1 CPU(s): 16-31,48-63
```

### CPU Allocation Strategy

```
NUMA Node 0:
  CPUs 0-1:     System/Kubernetes management (not isolated)
  CPUs 2-15:    CNF workloads (isolated)
  CPUs 32-33:   System (HT siblings of 0-1)
  CPUs 34-47:   CNF workloads (isolated, HT siblings)

NUMA Node 1:
  CPUs 16-17:   System/Kubernetes management (not isolated)
  CPUs 18-31:   CNF workloads (isolated)
  CPUs 48-49:   System (HT siblings of 16-17)
  CPUs 50-63:   CNF workloads (isolated, HT siblings)
```

### Configure CPU Affinity for Services

```bash
# Create systemd override for kubelet
sudo mkdir -p /etc/systemd/system/kubelet.service.d
cat <<EOF | sudo tee /etc/systemd/system/kubelet.service.d/cpu-affinity.conf
[Service]
CPUAffinity=0 1 32 33
EOF

# Apply changes
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

### IRQ Affinity Tuning

```bash
#!/bin/bash
# Bind all IRQs to system CPUs (0,1)

# Get all IRQ numbers
for irq in $(cat /proc/interrupts | grep -v "CPU" | awk '{print $1}' | sed 's/://g'); do
    # Set IRQ affinity to CPU 0,1 (bitmask: 0x3)
    echo 3 > /proc/irq/$irq/smp_affinity
done

# Verify
cat /proc/interrupts
```

## System Tuning

### Sysctl Configuration

Create `/etc/sysctl.d/99-kubernetes-telco.conf`:

```ini
# Network performance tuning
net.core.rmem_max = 536870912
net.core.wmem_max = 536870912
net.core.rmem_default = 16777216
net.core.wmem_default = 16777216
net.core.netdev_max_backlog = 250000
net.core.somaxconn = 4096
net.ipv4.tcp_rmem = 4096 87380 536870912
net.ipv4.tcp_wmem = 4096 65536 536870912
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_max_syn_backlog = 8096
net.ipv4.ip_local_port_range = 1024 65535

# Disable IPv6 if not needed
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1

# Kernel tuning for low latency
kernel.sched_migration_cost_ns = 5000000
kernel.sched_autogroup_enabled = 0
kernel.numa_balancing = 0

# Memory management
vm.swappiness = 0
vm.overcommit_memory = 1
vm.panic_on_oom = 0
vm.dirty_ratio = 10
vm.dirty_background_ratio = 5

# File descriptors
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 512
```

Apply sysctl settings:

```bash
sudo sysctl -p /etc/sysctl.d/99-kubernetes-telco.conf
```

### Disable Unnecessary Services

```bash
# SECURITY NOTE: Only disable services that conflict with performance requirements
# For production, implement alternative security controls

# Disable irqbalance (conflicts with manual IRQ affinity)
sudo systemctl disable --now irqbalance
sudo systemctl mask irqbalance

# Disable unattended-upgrades (use controlled update windows)
sudo systemctl disable --now unattended-upgrades

# FIREWALL: Instead of disabling, configure firewall rules for required ports
# See cluster installation documentation for required ports
# For UFW:
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 6443/tcp  # K8s API
sudo ufw allow 10250/tcp # Kubelet
sudo ufw allow 2379:2380/tcp  # etcd
# Enable UFW after configuring all required ports:
# sudo ufw enable

# APPARMOR: Keep AppArmor enabled and use profiles for containers
# Instead of disabling, create custom profiles for CNF workloads
# See Security Hardening documentation (09-security.md)
sudo systemctl enable apparmor
sudo aa-enforce /etc/apparmor.d/*

# SELINUX (on RHEL-based systems): Use enforcing mode with custom policies
# setenforce 1
# Configure custom SELinux policies for CNF workloads
```

### Configure NTP for Time Synchronization

```bash
# Install chrony (more accurate than ntpd)
sudo apt install -y chrony

# Configure /etc/chrony/chrony.conf
sudo tee /etc/chrony/chrony.conf > /dev/null <<EOF
# Use GPS or PTP time source for telco environments
server ntp.telco.local iburst prefer
server 0.pool.ntp.org iburst
server 1.pool.ntp.org iburst

driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync

# Allow NTP client access from local network
allow 10.0.0.0/8
EOF

sudo systemctl enable --now chrony
sudo chronyc tracking
```

### Configure Limits

Edit `/etc/security/limits.conf`:

```bash
*               soft    nofile          1048576
*               hard    nofile          1048576
*               soft    nproc           unlimited
*               hard    nproc           unlimited
*               soft    core            unlimited
*               hard    core            unlimited
*               soft    memlock         unlimited
*               hard    memlock         unlimited
```

### Validation Checklist

```bash
#!/bin/bash
echo "=== System Validation ==="

# 1. Check IOMMU
echo -n "IOMMU: "
if dmesg | grep -q "IOMMU enabled"; then
    echo "✓ Enabled"
else
    echo "✗ Not enabled"
fi

# 2. Check Huge Pages
echo -n "Huge Pages (1GB): "
HUGEPAGES=$(cat /proc/meminfo | grep "HugePages_Total" | awk '{print $2}')
if [ "$HUGEPAGES" -gt 0 ]; then
    echo "✓ $HUGEPAGES pages allocated"
else
    echo "✗ Not configured"
fi

# 3. Check CPU Isolation
echo -n "CPU Isolation: "
if cat /proc/cmdline | grep -q "isolcpus"; then
    echo "✓ Configured"
else
    echo "✗ Not configured"
fi

# 4. Check Swap
echo -n "Swap: "
if [ $(cat /proc/swaps | wc -l) -eq 1 ]; then
    echo "✓ Disabled"
else
    echo "✗ Still enabled (must be disabled for Kubernetes)"
fi

# 5. Check required kernel modules
echo "Required Kernel Modules:"
for module in vfio vfio_pci uio igb_uio; do
    echo -n "  $module: "
    if lsmod | grep -q "^$module"; then
        echo "✓ Loaded"
    else
        echo "○ Not loaded (will be loaded when needed)"
    fi
done

echo ""
echo "Node preparation validation complete!"
```

## Next Steps

1. [SR-IOV Configuration](03-sriov-configuration.md)
2. [DPDK Setup](04-dpdk-setup.md)
3. [Cluster Installation](05-cluster-installation.md)
