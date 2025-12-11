# Telco-Grade NFVI Kubernetes Architecture

## Table of Contents
1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [Hardware Requirements](#hardware-requirements)
4. [Network Topology](#network-topology)
5. [Storage Architecture](#storage-architecture)

## Introduction

This documentation provides a comprehensive guide for building a production-ready, telco-grade Network Functions Virtualization Infrastructure (NFVI) powered by Kubernetes. The platform is designed to host Cloud Native Network Functions (CNFs) with stringent performance, reliability, and latency requirements.

### Key Features
- **SR-IOV (Single Root I/O Virtualization)** for high-performance network interfaces
- **DPDK (Data Plane Development Kit)** for accelerated packet processing
- **Huge Pages** for memory optimization and reduced TLB misses
- **CPU Pinning & Isolation** for deterministic performance
- **NUMA Awareness** for optimal memory access patterns
- **Real-time Kernel** support for low-latency workloads
- **Hardware Accelerators** (GPU, QAT, SmartNIC) integration

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Management Layer                              │
│  (Kubernetes Control Plane, Monitoring, Logging, CI/CD)         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Orchestration Layer                           │
│  (K8s API Server, Scheduler, Controllers, CNI Plugins)          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    CNF Layer                                     │
│  (5G Core, RAN, IMS, CDN, Security Functions)                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                          │
│  (Compute, Network, Storage with Hardware Acceleration)         │
└─────────────────────────────────────────────────────────────────┘
```

### Component Stack

| Layer | Components | Purpose |
|-------|-----------|---------|
| **Management** | kubectl, Helm, Prometheus, Grafana, ELK | Cluster management and observability |
| **Control Plane** | API Server, etcd, Scheduler, Controller Manager | Kubernetes orchestration |
| **Data Plane** | Kubelet, Container Runtime, CNI Plugins | Pod lifecycle and networking |
| **Acceleration** | SR-IOV, DPDK, GPU Drivers, QAT | Hardware-accelerated workloads |
| **Infrastructure** | Compute Nodes, Network Fabric, Storage | Physical resources |

## Hardware Requirements

### Control Plane Nodes (Minimum 3 for HA)

| Component | Specification | Notes |
|-----------|--------------|-------|
| **CPU** | 8 cores (Intel Xeon or AMD EPYC) | Hyperthreading enabled |
| **Memory** | 32 GB RAM | ECC recommended |
| **Storage** | 500 GB SSD (NVMe preferred) | For etcd and system logs |
| **Network** | 2x 10 GbE NICs | Management and cluster networks |
| **BIOS Settings** | VT-x/AMD-V enabled | For nested virtualization support |

### Worker Nodes (Telco Grade)

| Component | Specification | Notes |
|-----------|--------------|-------|
| **CPU** | 32+ cores (Intel Xeon Gold/Platinum) | Latest generation with AVX-512 |
| **Memory** | 128 GB+ RAM (DDR4-3200 or faster) | ECC mandatory |
| **Huge Pages** | 64 GB allocated for 1G pages | Configured at boot time |
| **Storage** | 1 TB NVMe SSD | Local storage for CNF data |
| **SR-IOV NICs** | 2x 25/100 GbE with SR-IOV support | Intel X710, Mellanox ConnectX-5/6 |
| **Management NIC** | 1x 10 GbE | Out-of-band management |
| **Accelerators** | GPU, Intel QAT, or SmartNIC | Optional based on workload |

### Recommended Hardware Platforms

#### Intel-based Servers
- **Dell PowerEdge R750** with Intel Xeon Gold 6338
- **HPE ProLiant DL380 Gen10 Plus** with Intel Xeon Platinum 8380
- **Cisco UCS C240 M6** with Intel Xeon Gold 6348

#### AMD-based Servers
- **Dell PowerEdge R7525** with AMD EPYC 7763
- **HPE ProLiant DL385 Gen10 Plus** with AMD EPYC 7763

### Network Interface Cards (NICs)

| Vendor | Model | Features | Use Case |
|--------|-------|----------|----------|
| Intel | X710 (10/25G) | SR-IOV, DPDK, DCB | Data plane networking |
| Intel | E810 (100G) | SR-IOV, DPDK, ADQ | High-throughput workloads |
| Mellanox | ConnectX-5 (100G) | SR-IOV, DPDK, RoCE | RDMA-enabled storage |
| Mellanox | ConnectX-6 Dx (100G) | SR-IOV, DPDK, IPsec offload | Security functions |
| Broadcom | P2100G (100G) | SR-IOV, DPDK | Cloud-native workloads |

## Network Topology

### Multi-Network Architecture

```
                    ┌─────────────────┐
                    │  Internet/WAN   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Edge Router   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   ┌────▼─────┐       ┌─────▼──────┐      ┌─────▼──────┐
   │ Firewall │       │   L3/L4    │      │  Out-of-   │
   │          │       │   Switch   │      │  Band Mgmt │
   └────┬─────┘       └─────┬──────┘      └─────┬──────┘
        │                   │                    │
        │            ┌──────┴──────┐             │
        │            │             │             │
   ┌────▼─────┐  ┌──▼───┐    ┌───▼──┐    ┌─────▼──────┐
   │ Control  │  │Worker│    │Worker│    │  Management│
   │  Plane   │  │Node 1│    │Node 2│    │   Network  │
   └──────────┘  └──────┘    └──────┘    └────────────┘
```

### Network Segmentation

| Network | VLAN | Subnet | Purpose | MTU |
|---------|------|--------|---------|-----|
| **Management** | 10 | 10.0.10.0/24 | SSH, IPMI, BMC access | 1500 |
| **Cluster** | 20 | 10.0.20.0/24 | K8s API, etcd, kubelet | 1500 |
| **Storage** | 30 | 10.0.30.0/24 | Ceph, NFS, iSCSI | 9000 |
| **Provider** | 40 | 10.0.40.0/24 | External connectivity | 9000 |
| **Data Plane** | 50-60 | 192.168.50.0/24+ | CNF user traffic (SR-IOV) | 9000 |
| **Signaling** | 70 | 172.16.70.0/24 | 5G signaling (SCTP, Diameter) | 1500 |

### SR-IOV Network Topology

```
┌────────────────────────────────────────────────────────────┐
│                       Kubernetes Pod                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                │
│  │  eth0    │  │  net1    │  │  net2    │                │
│  │(Default) │  │(SR-IOV)  │  │(SR-IOV)  │                │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                │
└───────┼─────────────┼─────────────┼────────────────────────┘
        │             │             │
        │             │             │
   ┌────▼─────┐  ┌───▼────┐   ┌───▼────┐
   │  Bridge  │  │   VF1  │   │   VF2  │  (Virtual Functions)
   │  (CNI)   │  │        │   │        │
   └────┬─────┘  └───┬────┘   └───┬────┘
        │            └──────┬──────┘
        │                   │
   ┌────▼───────────────────▼──────┐
   │      Physical NIC (PF)         │
   │    (SR-IOV Capable)            │
   └───────────────┬────────────────┘
                   │
          ┌────────▼────────┐
          │   TOR Switch    │
          └─────────────────┘
```

## Storage Architecture

### Storage Options for Telco NFV

| Storage Type | Use Case | Performance | Redundancy |
|-------------|----------|-------------|------------|
| **Local NVMe** | Low-latency CNF data | 500K+ IOPS | Node-level |
| **Ceph RBD** | Persistent volumes | 100K IOPS | Distributed replication |
| **NFS** | Shared configuration | 10K IOPS | HA NFS servers |
| **Object Storage** | Logs, backups | High throughput | Geo-replication |

### Storage Class Configuration

```yaml
# High-performance local storage for CNFs
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-nvme
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer

---
# Ceph RBD for persistent data
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ceph-rbd-ssd
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  clusterID: rook-ceph
  pool: ssd-pool
  imageFeatures: layering
  fsType: ext4
reclaimPolicy: Retain
```

### Backup and Disaster Recovery

- **etcd Backup**: Automated snapshots every 6 hours
- **Persistent Volume Backup**: Velero with restic integration
- **Configuration Backup**: Git-based GitOps approach
- **RPO**: 15 minutes for critical data
- **RTO**: 1 hour for full cluster recovery

## Next Steps

1. [Node Preparation and OS Configuration](02-node-preparation.md)
2. [SR-IOV Configuration](03-sriov-configuration.md)
3. [DPDK Setup](04-dpdk-setup.md)
4. [Cluster Installation](05-cluster-installation.md)
