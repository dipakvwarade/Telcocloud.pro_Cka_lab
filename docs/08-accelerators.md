# Hardware Accelerators Configuration

## Table of Contents
1. [Accelerators Overview](#accelerators-overview)
2. [Intel QAT Setup](#intel-qat-setup)
3. [GPU Configuration](#gpu-configuration)
4. [SmartNIC Integration](#smartnic-integration)
5. [FPGA Configuration](#fpga-configuration)
6. [Accelerator Device Plugins](#accelerator-device-plugins)

## Accelerators Overview

### Hardware Accelerators for Telco Workloads

| Accelerator | Use Case | Performance Benefit |
|-------------|----------|---------------------|
| **Intel QAT** | Crypto, Compression | 10-50x speedup for IPsec |
| **NVIDIA GPU** | AI/ML inference, Video transcoding | 100x for ML workloads |
| **SmartNIC** | OVS offload, Crypto | Line-rate packet processing |
| **FPGA** | Custom packet processing | Ultra-low latency |
| **Intel DLB** | Load balancing | Event distribution |

### Telco Workloads by Accelerator

```
┌─────────────────────────────────────────────────────────┐
│                  Telco Workloads                         │
├─────────────────┬───────────────┬───────────────────────┤
│  5G Security    │  CDN/Video    │   AI/ML               │
│  (IPsec, TLS)   │  Transcoding  │   Inference           │
│                 │               │                       │
│  ┌───────┐      │  ┌──────┐     │   ┌──────┐           │
│  │  QAT  │      │  │ GPU  │     │   │ GPU  │           │
│  └───────┘      │  └──────┘     │   └──────┘           │
├─────────────────┼───────────────┼───────────────────────┤
│  vFW/vRouter    │  DPI          │   5G RAN              │
│  Packet Proc.   │  Deep Packet  │   Beamforming         │
│                 │  Inspection   │                       │
│  ┌──────────┐   │  ┌───────┐    │   ┌──────┐           │
│  │SmartNIC  │   │  │ FPGA  │    │   │ FPGA │           │
│  └──────────┘   │  └───────┘    │   └──────┘           │
└─────────────────┴───────────────┴───────────────────────┘
```

## Intel QAT Setup

### Check QAT Hardware

```bash
# Check for QAT devices
lspci | grep -i "Co-processor"

# Example output:
# 6b:00.0 Co-processor: Intel Corporation Device 4940 (rev 40)
# 6f:00.0 Co-processor: Intel Corporation Device 4941 (rev 40)

# Get detailed info
lspci -vvv -s 6b:00.0
```

### Install QAT Driver

```bash
# Download QAT driver
QAT_VERSION="QAT20.L.1.0.50-00003"
wget https://downloadmirror.intel.com/783270/${QAT_VERSION}.tar.gz
wget https://downloadmirror.intel.com/783270/${QAT_VERSION}.tar.gz.sha256

# Verify integrity before extracting
sha256sum -c ${QAT_VERSION}.tar.gz.sha256 || { echo "Checksum verification failed!"; exit 1; }

tar -xzf ${QAT_VERSION}.tar.gz
cd ${QAT_VERSION}

# Install dependencies
sudo apt install -y \
    build-essential \
    pciutils \
    pkg-config \
    libudev-dev \
    libssl-dev \
    zlib1g-dev

# Configure and build
./configure --enable-icp-sriov=host
make -j$(nproc)
sudo make install

# Load QAT modules
sudo modprobe qat_4xxx

# Verify
lsmod | grep qat
sudo adf_ctl status
```

### Configure QAT for SR-IOV

```bash
# Enable VFs on QAT device
echo 16 | sudo tee /sys/bus/pci/devices/0000:6b:00.0/sriov_numvfs

# Check VFs created
lspci | grep "Virtual Function" | grep "Co-processor"

# Configure QAT service
sudo systemctl enable qat
sudo systemctl start qat

# Verify QAT status
sudo adf_ctl restart
sudo adf_ctl status
```

### QAT Configuration File

Edit `/etc/4xxx_dev0.conf`:

```ini
[GENERAL]
ServicesEnabled = cy

# Crypto configuration
[KERNEL]
NumberCyInstances = 1
NumberDcInstances = 0

# Crypto instance
Cy0Name = "IPsec"
Cy0IsPolled = 1
Cy0CoreAffinity = 0

# VF configuration
[VF_GENERAL]
NumberOfVirtualFunctions = 16
```

### Deploy QAT Device Plugin

```bash
# Deploy QAT device plugin
kubectl apply -f https://raw.githubusercontent.com/intel/intel-device-plugins-for-kubernetes/main/deployments/qat_plugin/qat_plugin.yaml

# Verify plugin is running
kubectl get pods -n kube-system | grep qat

# Check node resources
kubectl describe node worker-1 | grep qat.intel.com
# Should show: qat.intel.com/generic: 16
```

### Use QAT in Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qat-test-pod
spec:
  containers:
  - name: crypto-app
    image: crypto-app:latest
    resources:
      requests:
        qat.intel.com/generic: "1"
      limits:
        qat.intel.com/generic: "1"
    volumeMounts:
    - name: qat-config
      mountPath: /etc/qat
  volumes:
  - name: qat-config
    hostPath:
      path: /etc/qat
      type: Directory
```

### QAT Performance Test

```bash
# Run cpa_sample_code benchmark
kubectl exec -it qat-test-pod -- cpa_sample_code signOfLife=1

# Expected output showing QAT acceleration
# Crypto operations: 100000 ops/sec
```

## GPU Configuration

### Install NVIDIA GPU Drivers

```bash
# Add NVIDIA repository
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Install GPU drivers
sudo apt update
sudo apt install -y nvidia-driver-535 nvidia-dkms-535

# Install NVIDIA container toolkit
sudo apt install -y nvidia-container-toolkit

# Configure containerd
sudo nvidia-ctk runtime configure --runtime=containerd
sudo systemctl restart containerd

# Verify installation
nvidia-smi
```

### Configure GPU for SR-IOV (A100/A30)

```bash
# Enable MIG (Multi-Instance GPU) on A100
sudo nvidia-smi -mig 1

# Create GPU instances
sudo nvidia-smi mig -cgi 1g.5gb -C

# List MIG devices
nvidia-smi -L
```

### Deploy NVIDIA Device Plugin

```bash
# Deploy GPU device plugin
kubectl create -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.14.3/nvidia-device-plugin.yml

# Verify
kubectl get pods -n kube-system | grep nvidia-device-plugin

# Check node GPU resources
kubectl describe node worker-1 | grep nvidia.com/gpu
# Should show: nvidia.com/gpu: 1 (or number of GPUs)
```

### GPU Time-Slicing Configuration

```yaml
# ConfigMap for GPU time-slicing (share GPU among multiple pods)
apiVersion: v1
kind: ConfigMap
metadata:
  name: nvidia-device-plugin-config
  namespace: kube-system
data:
  config.yaml: |
    version: v1
    sharing:
      timeSlicing:
        replicas: 4  # Share each GPU among 4 pods
        resources:
        - name: nvidia.com/gpu
          replicas: 4
```

### Use GPU in Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-inference-pod
spec:
  containers:
  - name: ai-inference
    image: nvcr.io/nvidia/tensorflow:23.11-tf2-py3
    command: ["python", "/app/inference.py"]
    resources:
      requests:
        nvidia.com/gpu: "1"
        memory: "8Gi"
        cpu: "4"
      limits:
        nvidia.com/gpu: "1"
        memory: "8Gi"
        cpu: "4"
```

## SmartNIC Integration

### Supported SmartNICs

| Vendor | Model | Features | Use Case |
|--------|-------|----------|----------|
| NVIDIA | BlueField-2 | Arm cores, DPDK, OVS offload | vSwitch acceleration |
| Intel | IPU E2100 | FPGA, IPsec offload | Security offload |
| Broadcom | Stingray | Crypto, compression | CDN acceleration |

### NVIDIA BlueField-2 Setup

```bash
# Check BlueField device
lspci | grep Mellanox

# Install BlueField software
wget https://content.mellanox.com/BlueField/BFBs/Ubuntu22.04/DOCA_2.2.0_BSP_4.2.1_Ubuntu_22.04-8.23-09.signed
sudo bfb-install --bfb DOCA_2.2.0_BSP_4.2.1_Ubuntu_22.04-8.23-09.signed

# Access BlueField DPU
sudo minicom -D /dev/rshim0/console

# On DPU, configure OVS offload
ovs-vsctl set Open_vSwitch . other_config:hw-offload=true
systemctl restart openvswitch-switch
```

### Deploy OVS-DPDK with SmartNIC Offload

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ovs-offload
spec:
  hostNetwork: true
  containers:
  - name: ovs-dpdk
    image: ovs-dpdk:latest
    securityContext:
      privileged: true
    env:
    - name: OVS_HW_OFFLOAD
      value: "true"
    volumeMounts:
    - name: dpu-socket
      mountPath: /var/run/openvswitch
  volumes:
  - name: dpu-socket
    hostPath:
      path: /var/run/openvswitch
```

## FPGA Configuration

### Intel FPGA Setup

```bash
# Install OPAE (Open Programmable Acceleration Engine)
sudo apt install -y cmake libjson-c-dev uuid-dev

git clone https://github.com/OPAE/opae-sdk.git
cd opae-sdk
mkdir build && cd build
cmake .. -DOPAE_BUILD_LIBOPAE_PY=ON
make -j$(nproc)
sudo make install

# Load FPGA driver
sudo modprobe intel-fpga-pci

# Verify FPGA
fpgainfo fme
fpgainfo port
```

### Deploy FPGA Device Plugin

```bash
# Deploy Intel FPGA device plugin
kubectl apply -k 'https://github.com/intel/intel-device-plugins-for-kubernetes/deployments/fpga_plugin?ref=main'

# Verify
kubectl get pods -n kube-system | grep fpga

# Check FPGA resources
kubectl describe node worker-1 | grep fpga.intel.com
```

### FPGA Bitstream Management

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fpga-programming
  namespace: kube-system
data:
  bitstream.afu: |
    # FPGA bitstream configuration
    # AFU (Accelerator Functional Unit) ID
    afu-id: 1234-5678-9abc-def0
    # Bitstream file location
    bitstream: /opt/fpga/bitstreams/packet_proc.afu
```

## Accelerator Device Plugins

### Generic Device Plugin Framework

```yaml
# Custom device plugin DaemonSet
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: custom-device-plugin
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: custom-device-plugin
  template:
    metadata:
      labels:
        name: custom-device-plugin
    spec:
      hostNetwork: true
      containers:
      - name: device-plugin
        image: custom-device-plugin:latest
        securityContext:
          privileged: true
        volumeMounts:
        - name: device-plugin
          mountPath: /var/lib/kubelet/device-plugins
        - name: dev
          mountPath: /dev
        - name: sys
          mountPath: /sys
      volumes:
      - name: device-plugin
        hostPath:
          path: /var/lib/kubelet/device-plugins
      - name: dev
        hostPath:
          path: /dev
      - name: sys
        hostPath:
          path: /sys
```

### Multi-Accelerator Pod Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-accel-cnf
  annotations:
    k8s.v1.cni.cncf.io/networks: sriov-net1, sriov-net2
spec:
  containers:
  - name: cnf
    image: advanced-cnf:latest
    resources:
      requests:
        cpu: "8"
        memory: "16Gi"
        hugepages-1Gi: "8Gi"
        intel.com/intelx710: "2"        # SR-IOV NICs
        qat.intel.com/generic: "2"       # QAT devices
        nvidia.com/gpu: "1"              # GPU
      limits:
        cpu: "8"
        memory: "16Gi"
        hugepages-1Gi: "8Gi"
        intel.com/intelx710: "2"
        qat.intel.com/generic: "2"
        nvidia.com/gpu: "1"
    securityContext:
      privileged: true
      capabilities:
        add:
        - IPC_LOCK
        - SYS_NICE
  nodeSelector:
    accelerators: "all"
```

### Accelerator Monitoring

```python
# Accelerator metrics exporter
from prometheus_client import Gauge, start_http_server
import subprocess
import time

# Define metrics
qat_utilization = Gauge('qat_utilization_percent', 'QAT device utilization', ['device'])
gpu_utilization = Gauge('gpu_utilization_percent', 'GPU utilization', ['gpu_id'])
gpu_memory_used = Gauge('gpu_memory_used_bytes', 'GPU memory used', ['gpu_id'])

def collect_qat_metrics():
    # Parse adf_ctl output
    output = subprocess.check_output(['adf_ctl', 'status']).decode()
    # Extract utilization
    pass

def collect_gpu_metrics():
    # Parse nvidia-smi output
    output = subprocess.check_output([
        'nvidia-smi',
        '--query-gpu=index,utilization.gpu,memory.used',
        '--format=csv,noheader,nounits'
    ]).decode()
    
    for line in output.strip().split('\n'):
        gpu_id, util, mem = line.split(',')
        gpu_utilization.labels(gpu_id=gpu_id.strip()).set(float(util))
        gpu_memory_used.labels(gpu_id=gpu_id.strip()).set(float(mem) * 1024 * 1024)

if __name__ == '__main__':
    start_http_server(9103)
    while True:
        collect_qat_metrics()
        collect_gpu_metrics()
        time.sleep(15)
```

### Validation Script

```bash
#!/bin/bash
echo "=== Hardware Accelerator Validation ==="

# Check QAT
echo "QAT Devices:"
lspci | grep "Co-processor"
adf_ctl status 2>/dev/null || echo "QAT not configured"

# Check GPU
echo -e "\nGPU Devices:"
nvidia-smi -L 2>/dev/null || echo "No NVIDIA GPUs found"

# Check SR-IOV NICs
echo -e "\nSR-IOV VFs:"
lspci | grep "Virtual Function" | wc -l

# Check FPGA
echo -e "\nFPGA Devices:"
fpgainfo fme 2>/dev/null || echo "No FPGAs found"

# Check Kubernetes resources
echo -e "\nKubernetes Accelerator Resources:"
kubectl get nodes -o json | jq -r '.items[] | 
  {
    node: .metadata.name, 
    qat: .status.allocatable["qat.intel.com/generic"],
    gpu: .status.allocatable["nvidia.com/gpu"],
    sriov: .status.allocatable["intel.com/intelx710"]
  }'

echo -e "\n=== Validation Complete ==="
```

## Next Steps

1. [Security Hardening](09-security.md)
2. [Troubleshooting Guide](10-troubleshooting.md)
