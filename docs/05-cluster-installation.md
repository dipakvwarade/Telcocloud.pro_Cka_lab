# Kubernetes Cluster Installation

## Table of Contents
1. [Installation Overview](#installation-overview)
2. [Container Runtime Setup](#container-runtime-setup)
3. [Kubernetes Installation](#kubernetes-installation)
4. [Control Plane Initialization](#control-plane-initialization)
5. [Worker Node Join](#worker-node-join)
6. [CNI Plugin Installation](#cni-plugin-installation)
7. [Verification and Testing](#verification-and-testing)

## Installation Overview

### Deployment Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     Load Balancer                         │
│              (HAProxy / Nginx / Cloud LB)                │
│                  VIP: 10.0.20.100                        │
└────────────┬────────────────┬────────────────┬───────────┘
             │                │                │
    ┌────────▼───────┐  ┌────▼────────┐  ┌───▼─────────┐
    │ Control Plane  │  │Control Plane│  │Control Plane│
    │   Master-1     │  │  Master-2   │  │  Master-3   │
    │  10.0.20.11    │  │ 10.0.20.12  │  │ 10.0.20.13  │
    └────────┬───────┘  └────┬────────┘  └───┬─────────┘
             │               │                │
             └───────────────┼────────────────┘
                             │
         ┌───────────────────┼────────────────────┐
         │                   │                    │
    ┌────▼────────┐    ┌────▼────────┐    ┌─────▼────────┐
    │  Worker-1   │    │  Worker-2   │    │   Worker-N   │
    │ 10.0.20.21  │    │ 10.0.20.22  │    │ 10.0.20.2N   │
    └─────────────┘    └─────────────┘    └──────────────┘
```

### Prerequisites Checklist

- [ ] All nodes have static IP addresses
- [ ] All nodes can communicate with each other
- [ ] DNS resolution is working
- [ ] NTP synchronization is configured
- [ ] Swap is disabled on all nodes
- [ ] Required ports are open
- [ ] Huge pages are configured (for DPDK nodes)
- [ ] SR-IOV is enabled (for DPDK nodes)

### Required Ports

**Control Plane Nodes:**

| Protocol | Port | Purpose |
|----------|------|---------|
| TCP | 6443 | Kubernetes API server |
| TCP | 2379-2380 | etcd server client API |
| TCP | 10250 | Kubelet API |
| TCP | 10259 | kube-scheduler |
| TCP | 10257 | kube-controller-manager |

**Worker Nodes:**

| Protocol | Port | Purpose |
|----------|------|---------|
| TCP | 10250 | Kubelet API |
| TCP | 30000-32767 | NodePort Services |

## Container Runtime Setup

### Install containerd

Containerd is the recommended container runtime for production Kubernetes clusters.

```bash
# Install containerd
sudo apt update
sudo apt install -y containerd

# Or install from Docker repository for latest version
sudo apt install -y ca-certificates curl gnupg lsb-release

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y containerd.io
```

### Configure containerd

```bash
# Create default configuration
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Enable systemd cgroup driver (required for Kubernetes)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd

# Verify containerd is running
sudo systemctl status containerd
```

### Configure containerd for DPDK (Optional)

For DPDK workloads, additional configuration is needed:

```bash
# Edit /etc/containerd/config.toml
sudo tee -a /etc/containerd/config.toml > /dev/null <<EOF

# DPDK-specific configuration
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
  
[plugins."io.containerd.grpc.v1.cri".cni]
  conf_dir = "/etc/cni/net.d"
  bin_dir = "/opt/cni/bin"

[plugins."io.containerd.grpc.v1.cri"]
  # Enable huge pages support
  [plugins."io.containerd.grpc.v1.cri".containerd]
    no_pivot = false
    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
      SystemdCgroup = true
EOF

sudo systemctl restart containerd
```

### Load Required Kernel Modules

```bash
# Load necessary modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Configure sysctl for Kubernetes
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

## Kubernetes Installation

### Install kubeadm, kubelet, and kubectl

```bash
# Add Kubernetes apt repository
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

# Install Kubernetes components
sudo apt-get update
sudo apt-get install -y kubelet=1.29.0-1.1 kubeadm=1.29.0-1.1 kubectl=1.29.0-1.1

# Hold packages at current version
sudo apt-mark hold kubelet kubeadm kubectl

# IMPORTANT: Version Management
# - Holding packages prevents automatic updates but requires manual upgrade planning
# - Schedule quarterly reviews for security patches and Kubernetes version updates
# - Before upgrading:
#   1. Review release notes and CVEs
#   2. Test in non-production environment
#   3. Backup etcd and cluster configuration
#   4. Follow controlled upgrade process (control plane first, then workers)
# - To upgrade: sudo apt-mark unhold kubeadm kubectl kubelet

# Enable kubelet
sudo systemctl enable --now kubelet
```

### Configure Kubelet for Telco Workloads

Edit `/var/lib/kubelet/config.yaml` or create if not exists:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
# CPU Manager - Static policy for guaranteed CPUs
cpuManagerPolicy: static
cpuManagerReconcilePeriod: 10s
# Topology Manager - Ensure NUMA alignment
topologyManagerPolicy: single-numa-node
topologyManagerScope: pod
# Reserve CPUs for system processes
reservedSystemCPUs: "0-1"
# Memory Manager
memoryManagerPolicy: Static
reservedMemory:
  - numaNode: 0
    limits:
      memory: "2Gi"
  - numaNode: 1
    limits:
      memory: "2Gi"
# Feature gates
featureGates:
  CPUManager: true
  MemoryManager: true
  TopologyManager: true
# Other settings
maxPods: 110
podPidsLimit: 4096
```

Or add as kubelet flags:

```bash
sudo mkdir -p /etc/systemd/system/kubelet.service.d
cat <<EOF | sudo tee /etc/systemd/system/kubelet.service.d/20-telco.conf
[Service]
Environment="KUBELET_EXTRA_ARGS=--cpu-manager-policy=static --topology-manager-policy=single-numa-node --reserved-cpus=0-1"
EOF

sudo systemctl daemon-reload
```

## Control Plane Initialization

### Create kubeadm Configuration

Create `kubeadm-config.yaml`:

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.0
controlPlaneEndpoint: "10.0.20.100:6443"  # Load balancer VIP
networking:
  podSubnet: "192.168.0.0/16"  # Calico default
  serviceSubnet: "10.96.0.0/12"
apiServer:
  certSANs:
  - "10.0.20.100"
  - "control-plane.telco.local"
  extraArgs:
    enable-admission-plugins: NodeRestriction,PodSecurityPolicy
    audit-log-path: /var/log/kubernetes/audit.log
    audit-log-maxage: "30"
    audit-log-maxbackup: "10"
    audit-log-maxsize: "100"
etcd:
  local:
    dataDir: /var/lib/etcd
    extraArgs:
      quota-backend-bytes: "8589934592"  # 8GB
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd.sock
  kubeletExtraArgs:
    node-labels: "node-role.kubernetes.io/control-plane="
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
```

### Initialize First Control Plane Node

```bash
# Initialize the cluster
sudo kubeadm init --config=kubeadm-config.yaml --upload-certs

# Save the output! It contains join commands for:
# - Additional control plane nodes
# - Worker nodes

# Configure kubectl for current user
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify
kubectl get nodes
kubectl get pods -n kube-system
```

### Join Additional Control Plane Nodes

On each additional control plane node:

```bash
# Use the join command from kubeadm init output
sudo kubeadm join 10.0.20.100:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane --certificate-key <cert-key>

# Configure kubectl
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Setup Load Balancer (HAProxy Example)

On a separate node or use a cloud load balancer:

```bash
# Install HAProxy
sudo apt install -y haproxy

# Configure HAProxy
cat <<EOF | sudo tee /etc/haproxy/haproxy.cfg
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon

defaults
    log     global
    mode    tcp
    option  tcplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000

frontend k8s-api
    bind *:6443
    mode tcp
    option tcplog
    default_backend k8s-api-backend

backend k8s-api-backend
    mode tcp
    option tcp-check
    balance roundrobin
    server master-1 10.0.20.11:6443 check fall 3 rise 2
    server master-2 10.0.20.12:6443 check fall 3 rise 2
    server master-3 10.0.20.13:6443 check fall 3 rise 2
EOF

sudo systemctl restart haproxy
sudo systemctl enable haproxy
```

## Worker Node Join

### Label and Taint Nodes

```bash
# Join worker nodes using the token from kubeadm init
sudo kubeadm join 10.0.20.100:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# On control plane, label worker nodes
kubectl label node worker-1 node-role.kubernetes.io/worker=worker
kubectl label node worker-1 dpdk=enabled
kubectl label node worker-1 sriov=enabled

# For nodes with specific hardware
kubectl label node worker-1 feature.node.kubernetes.io/network-sriov.capable=true
kubectl label node worker-1 feature.node.kubernetes.io/cpu-hardware_multithreading=true
```

### Regenerate Join Token (if expired)

```bash
# Tokens expire after 24 hours
# Generate new token
kubeadm token create --print-join-command

# Or create token with custom TTL
kubeadm token create --ttl 24h --print-join-command
```

## CNI Plugin Installation

### Install Calico

Calico is recommended for telco environments due to its performance and BGP support.

```bash
# Install Calico operator
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml

# Download and customize Calico resources
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/custom-resources.yaml

# Edit custom-resources.yaml for telco optimization
cat <<EOF | kubectl apply -f -
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - blockSize: 26
      cidr: 192.168.0.0/16
      encapsulation: None  # Use BGP for better performance
      natOutgoing: true
      nodeSelector: all()
  # Performance tuning
  calicoNetwork:
    nodeAddressAutodetectionV4:
      interface: "ens.*"  # Adjust to your interface naming
  # Enable eBPF dataplane for better performance
  calicoNetwork:
    linuxDataplane: BPF
---
apiVersion: operator.tigera.io/v1
kind: APIServer
metadata:
  name: default
spec: {}
EOF

# Wait for Calico pods to be ready
kubectl wait --for=condition=ready pod -l k8s-app=calico-node -n calico-system --timeout=300s
```

### Alternative: Install Cilium (eBPF-based)

```bash
# Install Cilium CLI
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/master/stable.txt)
curl -L --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-amd64.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-amd64.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin
rm cilium-linux-amd64.tar.gz{,.sha256sum}

# Install Cilium with telco-optimized settings
cilium install \
  --version 1.14.5 \
  --set ipam.mode=kubernetes \
  --set kubeProxyReplacement=strict \
  --set bpf.masquerade=true \
  --set loadBalancer.acceleration=native

# Enable Hubble for observability
cilium hubble enable --ui

# Verify installation
cilium status --wait
```

## Verification and Testing

### Cluster Health Checks

```bash
# Check all nodes are Ready
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Verify component status
kubectl get cs

# Check cluster info
kubectl cluster-info

# Verify CNI is working
kubectl run test-pod --image=nginx --restart=Never
kubectl wait --for=condition=ready pod/test-pod --timeout=60s
kubectl exec test-pod -- curl -I kubernetes.default.svc.cluster.local
kubectl delete pod test-pod
```

### Network Connectivity Test

```bash
# Deploy test pods
kubectl create deployment nginx --image=nginx --replicas=3
kubectl expose deployment nginx --port=80 --type=ClusterIP

# Test service connectivity
kubectl run test-client --image=busybox --rm -it --restart=Never -- \
  wget -O- http://nginx.default.svc.cluster.local

# Test pod-to-pod communication
kubectl get pods -o wide
POD1=$(kubectl get pod -l app=nginx -o jsonpath='{.items[0].metadata.name}')
POD2=$(kubectl get pod -l app=nginx -o jsonpath='{.items[1].metadata.name}')
kubectl exec $POD1 -- ping -c 3 $(kubectl get pod $POD2 -o jsonpath='{.status.podIP}')

# Cleanup
kubectl delete deployment nginx
kubectl delete service nginx
```

### DNS Resolution Test

```bash
# Test DNS
kubectl run test-dns --image=busybox --rm -it --restart=Never -- \
  nslookup kubernetes.default.svc.cluster.local

# Expected output should show the service IP
```

### Performance Baseline Test

```bash
# Deploy iperf3 server
kubectl create deployment iperf3-server --image=networkstatic/iperf3 -- \
  iperf3 -s
kubectl expose deployment iperf3-server --port=5201

# Run iperf3 client
IPERF_SERVER=$(kubectl get svc iperf3-server -o jsonpath='{.spec.clusterIP}')
kubectl run iperf3-client --image=networkstatic/iperf3 --rm -it --restart=Never -- \
  iperf3 -c $IPERF_SERVER -t 30

# Cleanup
kubectl delete deployment iperf3-server
kubectl delete service iperf3-server
```

### Verify Resource Management

```bash
# Check CPU Manager
kubectl describe node worker-1 | grep -A 10 "Allocatable"

# Check huge pages
kubectl describe node worker-1 | grep -i huge

# Verify SR-IOV resources (if configured)
kubectl describe node worker-1 | grep -i "intel.com"
```

### Backup Configuration

```bash
# Backup etcd
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-snapshot-$(date +%Y%m%d-%H%M%S).db

# Backup certificates
sudo tar -czf /backup/k8s-certs-$(date +%Y%m%d).tar.gz /etc/kubernetes/pki/

# Backup kubeadm config
kubectl get cm kubeadm-config -n kube-system -o yaml > kubeadm-config-backup.yaml
```

## Next Steps

1. [Performance Tuning](06-performance-tuning.md)
2. [Monitoring and Observability](07-monitoring.md)
3. [Hardware Accelerators Configuration](08-accelerators.md)
4. [Security Hardening](09-security.md)
