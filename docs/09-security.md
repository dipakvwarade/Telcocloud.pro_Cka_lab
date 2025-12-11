# Security Hardening for Telco Kubernetes

## Table of Contents
1. [Security Overview](#security-overview)
2. [Network Policies](#network-policies)
3. [Pod Security](#pod-security)
4. [RBAC Configuration](#rbac-configuration)
5. [Secrets Management](#secrets-management)
6. [Security Scanning](#security-scanning)
7. [Compliance and Auditing](#compliance-and-auditing)

## Security Overview

### Telco Security Requirements

| Area | Requirement | Implementation |
|------|-------------|----------------|
| **Network Isolation** | Multi-tenancy, traffic segregation | Network Policies, VLANs |
| **Data Encryption** | At-rest and in-transit | TLS, IPsec, encrypted storage |
| **Access Control** | Role-based, least privilege | RBAC, Pod Security |
| **Compliance** | PCI-DSS, SOC2, GDPR | Auditing, logging |
| **Vulnerability Management** | CVE scanning, patching | Container scanning, updates |

### Defense in Depth

```
┌─────────────────────────────────────────────────────────┐
│  Layer 7: Application Security                          │
│  (Input validation, secure coding, WAF)                 │
├─────────────────────────────────────────────────────────┤
│  Layer 6: Pod Security                                  │
│  (SecurityContext, PodSecurityPolicy, AppArmor)         │
├─────────────────────────────────────────────────────────┤
│  Layer 5: Network Segmentation                          │
│  (NetworkPolicy, mTLS, Service Mesh)                    │
├─────────────────────────────────────────────────────────┤
│  Layer 4: RBAC & Secrets                                │
│  (Role-based access, Vault, encryption)                 │
├─────────────────────────────────────────────────────────┤
│  Layer 3: Container Security                            │
│  (Image scanning, trusted registries, signing)          │
├─────────────────────────────────────────────────────────┤
│  Layer 2: Node Security                                 │
│  (OS hardening, kernel security, SELinux)               │
├─────────────────────────────────────────────────────────┤
│  Layer 1: Physical Security                             │
│  (Secure boot, TPM, encrypted disks)                    │
└─────────────────────────────────────────────────────────┘
```

## Network Policies

### Default Deny All Traffic

```yaml
# Deny all ingress and egress by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### Allow Specific Traffic

```yaml
# Allow traffic to CNF pods only from specific sources
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cnf-network-policy
  namespace: telco
spec:
  podSelector:
    matchLabels:
      app: cnf
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # Allow from management network
  - from:
    - namespaceSelector:
        matchLabels:
          name: management
    ports:
    - protocol: TCP
      port: 8080
  # Allow from other CNF pods
  - from:
    - podSelector:
        matchLabels:
          app: cnf
    ports:
    - protocol: TCP
      port: 9090
  egress:
  # Allow DNS
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
  # Allow to external services
  - to:
    - ipBlock:
        cidr: 10.0.0.0/8
    ports:
    - protocol: TCP
      port: 443
```

### Microsegmentation for 5G Core

```yaml
# 5G Core network segmentation
---
# AMF (Access and Mobility Function)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: amf-policy
  namespace: 5g-core
spec:
  podSelector:
    matchLabels:
      nf: amf
  ingress:
  - from:
    - podSelector:
        matchLabels:
          nf: ran  # From RAN
    ports:
    - protocol: SCTP
      port: 38412
  egress:
  - to:
    - podSelector:
        matchLabels:
          nf: smf  # To SMF
    ports:
    - protocol: TCP
      port: 8080
---
# UPF (User Plane Function)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: upf-policy
  namespace: 5g-core
spec:
  podSelector:
    matchLabels:
      nf: upf
  ingress:
  - from:
    - podSelector:
        matchLabels:
          nf: smf
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0  # Data plane to internet
```

## Pod Security

### Pod Security Standards

```yaml
# Enforce baseline pod security
apiVersion: v1
kind: Namespace
metadata:
  name: telco-workloads
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### Secure Pod Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-cnf
  namespace: telco-workloads
spec:
  securityContext:
    # Pod-level security
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: cnf
    image: secure-cnf:latest
    securityContext:
      # Container-level security
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      runAsNonRoot: true
      runAsUser: 1000
      capabilities:
        drop:
        - ALL
        add:
        - NET_BIND_SERVICE  # Only if needed
    resources:
      limits:
        cpu: "2"
        memory: "4Gi"
      requests:
        cpu: "2"
        memory: "4Gi"
    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: cache
      mountPath: /app/cache
  volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
```

### AppArmor Profile

```bash
# Create AppArmor profile
cat <<EOF | sudo tee /etc/apparmor.d/cnf-profile
#include <tunables/global>

profile cnf-profile flags=(attach_disconnected,mediate_deleted) {
  #include <abstractions/base>
  
  # Allow network access
  network inet stream,
  network inet dgram,
  
  # Allow file access
  /app/** r,
  /tmp/** rw,
  /var/log/** w,
  
  # Deny dangerous capabilities
  deny capability sys_admin,
  deny capability sys_module,
  deny capability sys_rawio,
  
  # Allow necessary capabilities
  capability net_bind_service,
  capability net_admin,
}
EOF

# Load profile
sudo apparmor_parser -r /etc/apparmor.d/cnf-profile
```

Use in pod:

```yaml
metadata:
  annotations:
    container.apparmor.security.beta.kubernetes.io/cnf: localhost/cnf-profile
```

## RBAC Configuration

### Service Account for CNF

```yaml
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cnf-sa
  namespace: telco-workloads
---
# Role with minimal permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cnf-role
  namespace: telco-workloads
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["cnf-credentials"]  # Specific secret only
  verbs: ["get"]
---
# Bind role to service account
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: cnf-rolebinding
  namespace: telco-workloads
subjects:
- kind: ServiceAccount
  name: cnf-sa
  namespace: telco-workloads
roleRef:
  kind: Role
  name: cnf-role
  apiGroup: rbac.authorization.k8s.io
```

### Cluster-Wide Admin Roles

```yaml
# Telco operator role (cluster-wide)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: telco-operator
rules:
# Node management
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch", "patch"]
# CNF management
- apiGroups: ["apps"]
  resources: ["deployments", "statefulsets", "daemonsets"]
  verbs: ["*"]
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["*"]
# Network management
- apiGroups: ["k8s.cni.cncf.io"]
  resources: ["network-attachment-definitions"]
  verbs: ["*"]
# Device management
- apiGroups: [""]
  resources: ["nodes/proxy"]
  verbs: ["get"]
```

## Secrets Management

### Encrypt Secrets at Rest

```bash
# Generate encryption key and store securely
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)

# IMPORTANT: Store this key in a secure location (e.g., Vault, encrypted storage)
# For production: Use key management service (KMS) or Hardware Security Module (HSM)
echo "$ENCRYPTION_KEY" | sudo tee /etc/kubernetes/encryption-key.txt > /dev/null
sudo chmod 600 /etc/kubernetes/encryption-key.txt

# Create encryption config
cat <<EOF | sudo tee /etc/kubernetes/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
    - secrets
    providers:
    - aescbc:
        keys:
        - name: key1
          secret: $ENCRYPTION_KEY
    - identity: {}
EOF

# Secure the encryption config file
sudo chmod 600 /etc/kubernetes/encryption-config.yaml

# Key Rotation: Plan to rotate encryption keys every 90 days
# 1. Add new key to the configuration (as first key)
# 2. Restart API server
# 3. Re-encrypt all secrets: kubectl get secrets --all-namespaces -o json | kubectl replace -f -
# 4. Remove old key after verification

# Update kube-apiserver manifest
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add:
# --encryption-provider-config=/etc/kubernetes/encryption-config.yaml

# Restart API server (it will restart automatically)
```

### External Secrets with Vault

```bash
# Install Vault
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  --set "server.ha.enabled=true" \
  --set "server.ha.replicas=3"

# Initialize Vault
kubectl exec -it vault-0 -n vault -- vault operator init

# Configure Kubernetes auth
kubectl exec -it vault-0 -n vault -- sh
vault auth enable kubernetes
vault write auth/kubernetes/config \
  kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
  token_reviewer_jwt="$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" \
  kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
```

### External Secrets Operator

```yaml
# Install External Secrets Operator
apiVersion: v1
kind: Namespace
metadata:
  name: external-secrets
---
# Use helm or kubectl
# helm install external-secrets external-secrets/external-secrets -n external-secrets

# Define SecretStore
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: telco-workloads
spec:
  provider:
    vault:
      server: "http://vault.vault.svc.cluster.local:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "cnf-role"
---
# Create ExternalSecret
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: cnf-credentials
  namespace: telco-workloads
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: cnf-credentials
    creationPolicy: Owner
  data:
  - secretKey: username
    remoteRef:
      key: cnf/credentials
      property: username
  - secretKey: password
    remoteRef:
      key: cnf/credentials
      property: password
```

## Security Scanning

### Container Image Scanning

```bash
# Install Trivy
sudo apt-get install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy

# Scan image
trivy image --severity HIGH,CRITICAL my-cnf:latest

# Scan in CI/CD
trivy image --exit-code 1 --severity CRITICAL my-cnf:latest
```

### Admission Controller for Image Scanning

```yaml
# OPA Gatekeeper constraint for image scanning
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8strustedimages
spec:
  crd:
    spec:
      names:
        kind: K8sTrustedImages
      validation:
        openAPIV3Schema:
          properties:
            registries:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8strustedimages
        
        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not startswith(container.image, input.parameters.registries[_])
          msg := sprintf("Image '%v' from untrusted registry", [container.image])
        }
---
# Use the constraint
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sTrustedImages
metadata:
  name: trusted-images-only
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  parameters:
    registries:
      - "registry.telco.local/"
      - "docker.io/library/"
```

### Runtime Security with Falco

```bash
# Install Falco
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm install falco falcosecurity/falco \
  --namespace falco \
  --create-namespace \
  --set falco.grpc.enabled=true \
  --set falco.grpcOutput.enabled=true

# Custom Falco rules for telco
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: falco-custom-rules
  namespace: falco
data:
  custom-rules.yaml: |
    - rule: Unexpected Network Connection from CNF
      desc: Detect unexpected network connections from CNF pods
      condition: >
        evt.type=connect and
        container and
        k8s.ns.name=telco-workloads and
        not fd.sip in (allowed_ips)
      output: >
        Unexpected connection from CNF
        (user=%user.name command=%proc.cmdline
         connection=%fd.name container=%container.name)
      priority: WARNING
      
    - rule: Privilege Escalation Attempt
      desc: Detect privilege escalation in CNF
      condition: >
        evt.type=setuid and
        container and
        k8s.ns.name=telco-workloads
      output: >
        Privilege escalation attempt
        (user=%user.name container=%container.name)
      priority: CRITICAL
EOF
```

## Compliance and Auditing

### Enable Kubernetes Audit Logging

```yaml
# Audit policy
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Log all requests at Metadata level
- level: Metadata
  omitStages:
  - RequestReceived
# Log pod changes at Request level
- level: Request
  resources:
  - group: ""
    resources: ["pods"]
  verbs: ["create", "update", "patch", "delete"]
# Log secrets access
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets", "configmaps"]
  verbs: ["get", "list"]
# Don't log certain requests
- level: None
  users: ["system:kube-proxy"]
  verbs: ["watch"]
  resources:
  - group: ""
    resources: ["endpoints", "services"]
```

### CIS Kubernetes Benchmark

```bash
# Install kube-bench
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml

# Check results
kubectl logs -f job/kube-bench

# Fix critical issues
# Example: Enable audit logging, RBAC, PSP, etc.
```

### Compliance Reporting

```bash
# Generate compliance report
kubectl run compliance-report --rm -it --restart=Never \
  --image=aquasec/kube-bench:latest -- \
  --json > compliance-report.json

# Parse and summarize
jq '.Controls[] | select(.tests[].fail > 0) | 
  {section: .section, failures: .tests[].fail}' \
  compliance-report.json
```

## Security Checklist

```bash
#!/bin/bash
echo "=== Security Validation Checklist ==="

# 1. RBAC enabled
echo "✓ RBAC enabled:"
kubectl api-versions | grep rbac

# 2. Pod Security Standards
echo "✓ Pod Security Standards:"
kubectl get ns -o json | jq -r '.items[] | 
  select(.metadata.labels["pod-security.kubernetes.io/enforce"]) | 
  .metadata.name'

# 3. Network Policies
echo "✓ Network Policies:"
kubectl get networkpolicies --all-namespaces

# 4. Secrets encryption
echo "✓ Secrets encryption:"
kubectl get secret -n kube-system | wc -l

# 5. Audit logging
echo "✓ Audit logging:"
sudo test -f /var/log/kubernetes/audit.log && echo "Enabled" || echo "Disabled"

# 6. Image scanning
echo "✓ Image scanning:"
which trivy && echo "Installed" || echo "Not installed"

# 7. Runtime security
echo "✓ Runtime security (Falco):"
kubectl get pods -n falco

echo "=== Security Validation Complete ==="
```

## Next Steps

1. [Troubleshooting Guide](10-troubleshooting.md)
2. [Best Practices](11-best-practices.md)
