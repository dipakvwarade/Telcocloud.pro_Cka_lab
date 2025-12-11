# Monitoring and Observability for Telco Kubernetes

## Table of Contents
1. [Monitoring Overview](#monitoring-overview)
2. [Prometheus Stack Installation](#prometheus-stack-installation)
3. [Telco-Specific Metrics](#telco-specific-metrics)
4. [Alerting Configuration](#alerting-configuration)
5. [Log Aggregation](#log-aggregation)
6. [Distributed Tracing](#distributed-tracing)
7. [Performance Dashboards](#performance-dashboards)

## Monitoring Overview

### Observability Pillars for Telco

| Pillar | Tools | Purpose |
|--------|-------|---------|
| **Metrics** | Prometheus, Grafana | Time-series performance data |
| **Logs** | ELK Stack, Loki | Event tracking and debugging |
| **Traces** | Jaeger, Tempo | Request flow analysis |
| **Events** | Kubernetes Events | Cluster state changes |

### Critical Metrics for Telco

- **Latency**: P50, P95, P99, P99.9
- **Throughput**: Packets per second, bits per second
- **Packet Loss**: Drop rate, error rate
- **Resource Utilization**: CPU, memory, network, SR-IOV VFs
- **Availability**: Uptime, SLA compliance
- **Hardware Health**: Temperature, power, NIC errors

## Prometheus Stack Installation

### Install Prometheus Operator

```bash
# Add Prometheus community helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Create namespace
kubectl create namespace monitoring

# Create Grafana admin password secret
kubectl create secret generic grafana-admin-credentials \
  --from-literal=admin-user=admin \
  --from-literal=admin-password=$(openssl rand -base64 20) \
  --namespace monitoring

# Display password for initial login (store this securely!)
kubectl get secret grafana-admin-credentials -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d
echo ""

# Install kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  --set grafana.admin.existingSecret=grafana-admin-credentials \
  --set grafana.admin.userKey=admin-user \
  --set grafana.admin.passwordKey=admin-password \
  --set prometheus.prometheusSpec.resources.requests.memory=4Gi \
  --set prometheus.prometheusSpec.resources.requests.cpu=2 \
  --set alertmanager.enabled=true

# Wait for all pods to be ready
kubectl wait --for=condition=ready pod -l release=prometheus -n monitoring --timeout=300s
```

### Configure ServiceMonitors for Telco Components

```yaml
# SR-IOV Device Plugin Monitor
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: sriov-device-plugin
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: sriov-device-plugin
  endpoints:
  - port: metrics
    interval: 30s
---
# Multus CNI Monitor
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: multus-metrics
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: multus
  endpoints:
  - port: metrics
    interval: 30s
---
# DPDK Application Monitor
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dpdk-app-metrics
  namespace: default
spec:
  selector:
    matchLabels:
      app: dpdk-app
  endpoints:
  - port: metrics
    path: /metrics
    interval: 10s  # High-frequency for telco apps
```

### Custom Metrics for CNFs

```python
# Example: Python application with Prometheus metrics
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Define metrics
packets_processed = Counter('cnf_packets_processed_total', 'Total packets processed')
packet_processing_latency = Histogram('cnf_packet_latency_seconds', 'Packet processing latency')
active_sessions = Gauge('cnf_active_sessions', 'Number of active sessions')
dropped_packets = Counter('cnf_packets_dropped_total', 'Total packets dropped')

# Start metrics server
start_http_server(8000)

# Application logic with metrics
def process_packet(packet):
    with packet_processing_latency.time():
        # Process packet
        time.sleep(0.001)  # Simulated processing
        packets_processed.inc()
        
def handle_session():
    active_sessions.inc()
    try:
        # Session logic
        pass
    finally:
        active_sessions.dec()
```

## Telco-Specific Metrics

### Node Exporter Configuration

```yaml
# Custom node exporter for telco metrics
apiVersion: v1
kind: ConfigMap
metadata:
  name: node-exporter-config
  namespace: monitoring
data:
  node-exporter.yaml: |
    collectors:
      # Standard collectors
      - cpu
      - meminfo
      - netdev
      - diskstats
      - filesystem
      # Telco-specific collectors
      - hwmon        # Hardware sensors (temperature, power)
      - interrupts   # IRQ statistics
      - ksmd         # Kernel samepage merging
      - numa         # NUMA statistics
      - schedstat    # Scheduler statistics
      - softnet      # Software network statistics
      - thermal      # Thermal zone data
```

### SR-IOV Metrics Exporter

```python
#!/usr/bin/env python3
# sriov-exporter.py
from prometheus_client import Gauge, start_http_server
import subprocess
import re
import time

# Define metrics
vf_allocated = Gauge('sriov_vfs_allocated', 'Number of allocated VFs', ['pf'])
vf_total = Gauge('sriov_vfs_total', 'Total number of VFs', ['pf'])
vf_rx_packets = Gauge('sriov_vf_rx_packets', 'VF RX packets', ['pf', 'vf'])
vf_tx_packets = Gauge('sriov_vf_tx_packets', 'VF TX packets', ['pf', 'vf'])

def collect_sriov_metrics():
    # Get PF list
    output = subprocess.check_output(['ip', 'link', 'show']).decode()
    
    for line in output.split('\n'):
        # Parse PF and VF info
        if 'vf ' in line:
            # Extract VF metrics
            pass
    
    # Get VF allocation from device plugin
    # (This would query the actual device plugin API)
    pass

if __name__ == '__main__':
    start_http_server(9101)
    while True:
        collect_sriov_metrics()
        time.sleep(15)
```

### DPDK Metrics

```yaml
# DPDK Telemetry ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: dpdk-telemetry-exporter
  namespace: monitoring
data:
  exporter.py: |
    #!/usr/bin/env python3
    from prometheus_client import Gauge, start_http_server
    import socket
    import json
    
    # DPDK telemetry metrics
    dpdk_port_stats = Gauge('dpdk_port_stats', 'DPDK port statistics',
                            ['port', 'metric'])
    
    def get_dpdk_stats():
        # Connect to DPDK telemetry socket
        sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
        sock.connect('/var/run/dpdk/rte/dpdk_telemetry.v2')
        
        # Query ethdev stats
        sock.send(b'/ethdev/stats,0\n')
        data = sock.recv(4096)
        stats = json.loads(data)
        
        # Update metrics
        for port, metrics in stats.items():
            for metric, value in metrics.items():
                dpdk_port_stats.labels(port=port, metric=metric).set(value)
        
        sock.close()
    
    if __name__ == '__main__':
        start_http_server(9102)
        while True:
            get_dpdk_stats()
            time.sleep(10)
```

## Alerting Configuration

### Critical Alerts for Telco

```yaml
# prometheus-alerts.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: telco-alerts
  namespace: monitoring
spec:
  groups:
  - name: telco.critical
    interval: 30s
    rules:
    # High packet loss
    - alert: HighPacketLoss
      expr: |
        (rate(node_network_transmit_drop_total[5m]) +
         rate(node_network_receive_drop_total[5m])) > 100
      for: 2m
      labels:
        severity: critical
      annotations:
        summary: "High packet loss on {{ $labels.instance }}"
        description: "Packet loss rate: {{ $value }} pps"
    
    # High latency
    - alert: HighPacketLatency
      expr: |
        histogram_quantile(0.99,
          rate(cnf_packet_latency_seconds_bucket[5m])
        ) > 0.001  # 1ms
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "High packet processing latency"
        description: "P99 latency: {{ $value }}s"
    
    # SR-IOV VF exhaustion
    - alert: SRIOVVFExhaustion
      expr: |
        (sriov_vfs_allocated / sriov_vfs_total) > 0.9
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "SR-IOV VF pool nearly exhausted"
        description: "{{ $value }}% of VFs allocated"
    
    # Huge pages exhaustion
    - alert: HugePagesExhaustion
      expr: |
        (node_memory_HugePages_Total - node_memory_HugePages_Free)
        / node_memory_HugePages_Total > 0.95
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Huge pages nearly exhausted"
        description: "{{ $value }}% huge pages used"
    
    # CPU pinning violation
    - alert: CPUPinningViolation
      expr: |
        sum by (pod) (rate(container_cpu_usage_seconds_total[5m]))
        > on(pod) group_left()
        kube_pod_container_resource_limits_cpu_cores
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod exceeding CPU limits"
        description: "Pod {{ $labels.pod }} violating CPU pinning"
    
    # Node not ready
    - alert: NodeNotReady
      expr: kube_node_status_condition{condition="Ready",status="true"} == 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Node {{ $labels.node }} not ready"
        description: "Node has been not ready for 5 minutes"
    
    # High temperature
    - alert: HighNodeTemperature
      expr: |
        max by (instance) (node_hwmon_temp_celsius) > 80
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "High temperature on {{ $labels.instance }}"
        description: "Temperature: {{ $value }}°C"
```

### AlertManager Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
  namespace: monitoring
data:
  alertmanager.yml: |
    global:
      resolve_timeout: 5m
      
    route:
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 12h
      receiver: 'telco-ops'
      
      routes:
      # Critical alerts to PagerDuty
      - match:
          severity: critical
        receiver: pagerduty
        continue: true
      
      # Warnings to Slack
      - match:
          severity: warning
        receiver: slack
    
    receivers:
    - name: 'telco-ops'
      email_configs:
      - to: 'telco-ops@example.com'
        from: 'alertmanager@telco.local'
        smarthost: 'smtp.telco.local:587'
        auth_username: 'alertmanager'
        auth_password: 'password'
    
    - name: 'pagerduty'
      pagerduty_configs:
      - service_key: '<pagerduty-service-key>'
        description: '{{ .CommonAnnotations.summary }}'
    
    - name: 'slack'
      slack_configs:
      - api_url: 'https://hooks.slack.com/services/XXX/YYY/ZZZ'
        channel: '#telco-alerts'
        title: '{{ .CommonAnnotations.summary }}'
        text: '{{ .CommonAnnotations.description }}'
```

## Log Aggregation

### Install ELK Stack

```bash
# Add Elastic helm repo
helm repo add elastic https://helm.elastic.co
helm repo update

# Install Elasticsearch
helm install elasticsearch elastic/elasticsearch \
  --namespace logging \
  --create-namespace \
  --set replicas=3 \
  --set minimumMasterNodes=2 \
  --set resources.requests.memory=4Gi \
  --set volumeClaimTemplate.resources.requests.storage=100Gi

# Install Kibana
helm install kibana elastic/kibana \
  --namespace logging \
  --set elasticsearchHosts="http://elasticsearch-master:9200"

# Install Filebeat (log shipper)
helm install filebeat elastic/filebeat \
  --namespace logging \
  --set daemonset.enabled=true \
  --set filebeatConfig.filebeat\\.yml="
    filebeat.inputs:
    - type: container
      paths:
        - /var/log/containers/*.log
      processors:
      - add_kubernetes_metadata:
          host: \${NODE_NAME}
          matchers:
          - logs_path:
              logs_path: '/var/log/containers/'
    output.elasticsearch:
      hosts: ['elasticsearch-master:9200']
      index: 'k8s-logs-%{+yyyy.MM.dd}'
    "
```

### Alternative: Loki Stack

```bash
# Install Loki stack (lighter than ELK)
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana/loki-stack \
  --namespace logging \
  --create-namespace \
  --set grafana.enabled=true \
  --set prometheus.enabled=false \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=100Gi
```

### Structured Logging for CNFs

```python
# Example: Structured logging in Python
import logging
import json
import sys

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': self.formatTime(record),
            'level': record.levelname,
            'logger': record.name,
            'message': record.getMessage(),
            'pod_name': os.getenv('POD_NAME'),
            'namespace': os.getenv('POD_NAMESPACE'),
            'node_name': os.getenv('NODE_NAME'),
        }
        if record.exc_info:
            log_data['exception'] = self.formatException(record.exc_info)
        return json.dumps(log_data)

# Configure logger
handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JSONFormatter())
logger = logging.getLogger('cnf')
logger.addHandler(handler)
logger.setLevel(logging.INFO)

# Usage
logger.info('Packet processed', extra={
    'packet_id': '12345',
    'latency_ms': 0.5,
    'source_ip': '192.168.1.1'
})
```

## Distributed Tracing

### Install Jaeger

```bash
# Install Jaeger Operator
kubectl create namespace observability
kubectl create -f https://github.com/jaegertracing/jaeger-operator/releases/download/v1.51.0/jaeger-operator.yaml -n observability

# Deploy Jaeger instance
kubectl apply -f - <<EOF
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: telco-jaeger
  namespace: observability
spec:
  strategy: production
  storage:
    type: elasticsearch
    elasticsearch:
      nodeCount: 3
      resources:
        requests:
          memory: 4Gi
          cpu: 1
        limits:
          memory: 4Gi
          cpu: 2
  collector:
    maxReplicas: 5
    resources:
      requests:
        memory: 1Gi
        cpu: 500m
EOF
```

### Instrument CNF with OpenTelemetry

```python
# Example: Python CNF with OpenTelemetry tracing
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Setup tracer
trace.set_tracer_provider(TracerProvider())
jaeger_exporter = JaegerExporter(
    agent_host_name="telco-jaeger-agent.observability.svc.cluster.local",
    agent_port=6831,
)
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(jaeger_exporter)
)

tracer = trace.get_tracer(__name__)

# Instrument functions
@tracer.start_as_current_span("process_packet")
def process_packet(packet):
    span = trace.get_current_span()
    span.set_attribute("packet.size", len(packet))
    span.set_attribute("packet.protocol", packet.protocol)
    
    # Processing logic
    result = do_processing(packet)
    
    span.set_attribute("processing.latency_ms", result.latency)
    return result
```

## Performance Dashboards

### Grafana Telco Dashboard

```json
{
  "dashboard": {
    "title": "Telco NFVI Performance",
    "panels": [
      {
        "title": "Packet Processing Rate",
        "targets": [
          {
            "expr": "rate(cnf_packets_processed_total[1m])"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Packet Latency (P99)",
        "targets": [
          {
            "expr": "histogram_quantile(0.99, rate(cnf_packet_latency_seconds_bucket[5m]))"
          }
        ],
        "type": "graph"
      },
      {
        "title": "SR-IOV VF Utilization",
        "targets": [
          {
            "expr": "(sriov_vfs_allocated / sriov_vfs_total) * 100"
          }
        ],
        "type": "gauge"
      },
      {
        "title": "Huge Pages Usage",
        "targets": [
          {
            "expr": "((node_memory_HugePages_Total - node_memory_HugePages_Free) / node_memory_HugePages_Total) * 100"
          }
        ],
        "type": "gauge"
      },
      {
        "title": "CPU Utilization by Core",
        "targets": [
          {
            "expr": "rate(node_cpu_seconds_total{mode!='idle'}[5m])"
          }
        ],
        "type": "heatmap"
      },
      {
        "title": "Network Throughput",
        "targets": [
          {
            "expr": "rate(node_network_transmit_bytes_total[5m]) * 8"
          }
        ],
        "type": "graph"
      }
    ]
  }
}
```

### Import Grafana Dashboard

```bash
# Create dashboard ConfigMap
kubectl create configmap telco-dashboard \
  --from-file=telco-dashboard.json \
  --namespace monitoring

# Label for Grafana sidecar to pick up
kubectl label configmap telco-dashboard \
  grafana_dashboard=1 \
  --namespace monitoring
```

## Next Steps

1. [Hardware Accelerators](08-accelerators.md)
2. [Security Hardening](09-security.md)
3. [Troubleshooting Guide](10-troubleshooting.md)
