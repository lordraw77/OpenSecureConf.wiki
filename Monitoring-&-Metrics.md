# Monitoring & Metrics

Comprehensive monitoring and observability for OpenSecureConf using Prometheus, Grafana, and structured logging.

## Overview

OpenSecureConf provides extensive monitoring capabilities:

- **Prometheus Metrics**: 20+ metrics for requests, operations, cluster health
- **Statistics API**: JSON endpoints for custom dashboards
- **Structured Logging**: JSON logs with full context
- **Health Endpoints**: Multiple health check endpoints
- **SSE Monitoring**: Real-time subscription statistics

## Prometheus Integration

### Metrics Endpoint

**URL**: `GET /metrics`

**Authentication**: Not required (configure firewall/proxy for security)

**Content-Type**: `text/plain; version=0.0.4; charset=utf-8`

**Example:**
```bash
curl http://localhost:9000/metrics
```

### Available Metrics

#### HTTP Request Metrics

```prometheus
# Total HTTP requests by method, endpoint, and status code
osc_http_requests_total{method="GET", endpoint="/configs", status_code="200"} 1523

# HTTP request duration histogram (in seconds)
osc_http_request_duration_seconds_bucket{method="GET", endpoint="/configs", le="0.1"} 1200
osc_http_request_duration_seconds_bucket{method="GET", endpoint="/configs", le="0.5"} 1500
osc_http_request_duration_seconds_sum{method="GET", endpoint="/configs"} 125.4
osc_http_request_duration_seconds_count{method="GET", endpoint="/configs"} 1523
```

**Labels:**
- `method`: HTTP method (GET, POST, PUT, DELETE)
- `endpoint`: API endpoint path
- `status_code`: HTTP response code

#### Configuration Operation Metrics

```prometheus
# Total configuration operations (create/update/delete)
osc_config_operations_total{operation="create", status="success"} 150
osc_config_operations_total{operation="update", status="success"} 80
osc_config_operations_total{operation="delete", status="success"} 20

# Read operations
osc_config_read_operations_total{status="success"} 1000
osc_config_read_operations_total{status="not_found"} 25
osc_config_read_operations_total{status="error"} 5

# Write operations (detailed)
osc_config_write_operations_total{operation="create", status="success"} 150
osc_config_write_operations_total{operation="update", status="success"} 80
osc_config_write_operations_total{operation="delete", status="success"} 20

# Current total number of configurations
osc_config_entries_total 150
```

**Labels:**
- `operation`: Operation type (create, update, delete)
- `status`: Operation status (success, error, not_found)

#### Cluster Metrics

```prometheus
# Total cluster nodes configured
osc_cluster_nodes_total 3

# Number of healthy (reachable) nodes
osc_cluster_nodes_healthy 3

# Cluster synchronization duration histogram (seconds)
osc_cluster_sync_duration_seconds_bucket{le="1.0"} 45
osc_cluster_sync_duration_seconds_bucket{le="5.0"} 50
osc_cluster_sync_duration_seconds_sum 125.5
osc_cluster_sync_duration_seconds_count 50
```

#### Encryption Metrics

```prometheus
# Encryption and decryption operations
osc_encryption_operations_total{operation="encrypt"} 230
osc_encryption_operations_total{operation="decrypt"} 1025
```

**Labels:**
- `operation`: encrypt or decrypt

#### Error Metrics

```prometheus
# API errors by endpoint and error type
osc_api_errors_total{endpoint="/configs", error_type="validation_error"} 5
osc_api_errors_total{endpoint="/configs", error_type="auth_error"} 2
osc_api_errors_total{endpoint="/configs", error_type="internal_error"} 1
```

**Labels:**
- `endpoint`: API endpoint where error occurred
- `error_type`: validation_error, auth_error, internal_error, not_found

### Prometheus Configuration

**prometheus.yml**:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'opensecureconf'
    static_configs:
      - targets: ['localhost:9000']
    metrics_path: '/metrics'
    scrape_interval: 15s
    scrape_timeout: 10s

  # Cluster setup - scrape all nodes
  - job_name: 'opensecureconf-cluster'
    static_configs:
      - targets: 
        - 'node1:9000'
        - 'node2:9000'
        - 'node3:9000'
    metrics_path: '/metrics'
    scrape_interval: 15s
```

### Multiprocess Mode (Multiple Workers)

When running with multiple Uvicorn workers (`OSC_WORKERS > 1`), enable multiprocess mode:

```bash
# Set multiprocess directory (use tmpfs for performance)
export prometheus_multiproc_dir="/dev/shm/prometheus_multiproc"

# Start with multiple workers
export OSC_WORKERS=4
python main.py
```

**Docker:**
```bash
docker run -d   -e OSC_WORKERS=4   -e prometheus_multiproc_dir=/dev/shm/prometheus_multiproc   -v /dev/shm:/dev/shm   lordraw/open-secureconfiguration:latest
```

**How it works:**
- Each worker writes metrics to shared directory
- `/metrics` endpoint aggregates from all workers
- Provides accurate total counts across all processes

---

## Grafana Dashboards

### Installation

```bash
# Docker Compose with Prometheus + Grafana
version: '3.8'
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    ports: ["9000:9000"]

  prometheus:
    image: prom/prometheus:latest
    ports: ["9090:9090"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'

  grafana:
    image: grafana/grafana:latest
    ports: ["3000:3000"]
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus

volumes:
  prometheus-data:
  grafana-data:
```

### Sample Dashboard Queries

#### Request Rate

```promql
# Total requests per second
rate(osc_http_requests_total[5m])

# Requests per second by endpoint
sum(rate(osc_http_requests_total[5m])) by (endpoint)

# Requests per second by status code
sum(rate(osc_http_requests_total[5m])) by (status_code)
```

#### Error Rate

```promql
# Total errors per second
rate(osc_api_errors_total[5m])

# Error rate by type
sum(rate(osc_api_errors_total[5m])) by (error_type)

# 5xx error rate
sum(rate(osc_http_requests_total{status_code=~"5.."}[5m]))
```

#### Latency (P50, P95, P99)

```promql
# P50 (median) latency
histogram_quantile(0.50, rate(osc_http_request_duration_seconds_bucket[5m]))

# P95 latency
histogram_quantile(0.95, rate(osc_http_request_duration_seconds_bucket[5m]))

# P99 latency
histogram_quantile(0.99, rate(osc_http_request_duration_seconds_bucket[5m]))

# Average latency
rate(osc_http_request_duration_seconds_sum[5m]) / rate(osc_http_request_duration_seconds_count[5m])
```

#### Configuration Operations

```promql
# Write operations per second
sum(rate(osc_config_write_operations_total[5m])) by (operation)

# Read operations per second
sum(rate(osc_config_read_operations_total[5m])) by (status)

# Total active configurations
osc_config_entries_total
```

#### Cluster Health

```promql
# Cluster health percentage
(osc_cluster_nodes_healthy / osc_cluster_nodes_total) * 100

# Number of unhealthy nodes
osc_cluster_nodes_total - osc_cluster_nodes_healthy

# Cluster sync duration P95
histogram_quantile(0.95, rate(osc_cluster_sync_duration_seconds_bucket[5m]))
```

### Grafana Dashboard JSON

Create a dashboard with these panels:

1. **Request Rate** (Graph)
   - Query: `rate(osc_http_requests_total[5m])`
   - Legend: `{{method}} {{endpoint}}`

2. **Error Rate** (Graph)
   - Query: `rate(osc_api_errors_total[5m])`
   - Legend: `{{error_type}}`

3. **P95 Latency** (Graph)
   - Query: `histogram_quantile(0.95, rate(osc_http_request_duration_seconds_bucket[5m]))`

4. **Total Configurations** (Stat)
   - Query: `osc_config_entries_total`

5. **Cluster Health** (Gauge)
   - Query: `(osc_cluster_nodes_healthy / osc_cluster_nodes_total) * 100`
   - Thresholds: 100 (green), 66 (yellow), 0 (red)

---

## Statistics API

Alternative to Prometheus for custom dashboards.

### Configuration Statistics

**Endpoint**: `GET /stats`

**Authentication**: Requires API key + User key

**Response:**
```json
{
  "total_keys": 150,
  "total_categories": 5,
  "total_environments": 3,
  "keys_by_category": {
    "database": 25,
    "api": 40,
    "features": 30,
    "cache": 20,
    "monitoring": 25,
    "null": 10
  },
  "keys_by_environment": {
    "production": 50,
    "staging": 45,
    "development": 40,
    "null": 15
  }
}
```

**Example:**
```bash
curl http://localhost:9000/stats   -H "X-API-Key: api-key"   -H "X-User-Key: user-key"
```

### Operations Statistics

**Endpoint**: `GET /stats/operations`

**Authentication**: Requires API key only

**Response:**
```json
{
  "read_operations": {
    "success": 1000,
    "not_found": 25,
    "error": 5
  },
  "write_operations": {
    "create_success": 150,
    "create_error": 2,
    "update_success": 80,
    "update_not_found": 5,
    "delete_success": 20
  },
  "encryption_operations": {
    "encrypt": 230,
    "decrypt": 1025
  },
  "total_http_requests": {
    "GET_/configs_200": 500,
    "POST_/configs_201": 150,
    "GET_/configs/{key}_200": 475,
    "GET_/configs/{key}_404": 25
  }
}
```

**Example:**
```bash
curl http://localhost:9000/stats/operations   -H "X-API-Key: api-key"
```

### SSE Statistics

**Endpoint**: `GET /sse/stats`

**Response:**
```json
{
  "subscriptions": {
    "total_created": 150,
    "active": 12,
    "closed": 138,
    "wildcard": 3,
    "by_key": {"database_url": 5},
    "by_environment": {"production": 8, "staging": 4},
    "by_category": {"database": 5, "api": 7}
  },
  "events": {
    "total_sent": 1523,
    "by_type": {
      "created": 234,
      "updated": 982,
      "deleted": 156,
      "sync": 151
    },
    "dropped_queue_full": 3
  },
  "connection_health": {
    "keepalive_sent": 3421,
    "disconnections_detected": 138
  }
}
```

---

## Alert Rules

### Prometheus Alerting

**alerts.yml**:
```yaml
groups:
  - name: opensecureconf
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: rate(osc_api_errors_total[5m]) > 1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} errors/sec for {{ $labels.endpoint }}"

      # High latency
      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(osc_http_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High P95 latency"
          description: "P95 latency is {{ $value }}s"

      # Cluster node down
      - alert: ClusterNodeDown
        expr: osc_cluster_nodes_healthy < osc_cluster_nodes_total
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Cluster node unavailable"
          description: "{{ $value }} nodes healthy out of {{ osc_cluster_nodes_total }}"

      # Cluster majority down
      - alert: ClusterMajorityDown
        expr: osc_cluster_nodes_healthy < (osc_cluster_nodes_total / 2)
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Cluster majority unavailable"
          description: "Less than half of cluster nodes are healthy"

      # High 5xx error rate
      - alert: High5xxRate
        expr: sum(rate(osc_http_requests_total{status_code=~"5.."}[5m])) > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High 5xx error rate"
          description: "5xx error rate is {{ $value }} req/sec"

      # API down
      - alert: APIDown
        expr: up{job="opensecureconf"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "OpenSecureConf API is down"
          description: "API instance {{ $labels.instance }} is unreachable"

      # Encryption errors
      - alert: EncryptionErrors
        expr: rate(osc_api_errors_total{error_type="auth_error"}[5m]) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High authentication/encryption error rate"
          description: "Auth error rate is {{ $value }}/sec - possible wrong keys"

      # SSE queue overflow
      - alert: SSEQueueOverflow
        expr: rate(osc_sse_events_dropped_total[5m]) > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "SSE events being dropped"
          description: "SSE queue overflow - events dropped at {{ $value }}/sec"
```

### Alertmanager Configuration

**alertmanager.yml**:
```yaml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'

route:
  group_by: ['alertname', 'severity']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 12h
  receiver: 'slack-notifications'

  routes:
    - match:
        severity: critical
      receiver: 'pagerduty'
      continue: true

    - match:
        severity: warning
      receiver: 'slack-notifications'

receivers:
  - name: 'slack-notifications'
    slack_configs:
      - channel: '#opensecureconf-alerts'
        title: 'OpenSecureConf Alert'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}
{{ .Annotations.description }}
{{ end }}'

  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'
```

---

## Structured Logging

### Configuration

```bash
# JSON logs (production)
export OSC_LOG_LEVEL="INFO"
export OSC_LOG_FORMAT="json"
export OSC_LOG_FILE="/var/log/opensecureconf/app.log"

# Console logs (development)
export OSC_LOG_LEVEL="DEBUG"
export OSC_LOG_FORMAT="console"
```

### Log Levels

- **DEBUG**: Detailed diagnostic information (development only)
- **INFO**: General informational messages (recommended for production)
- **WARNING**: Warning messages for unusual conditions
- **ERROR**: Error messages for failures
- **CRITICAL**: Critical errors requiring immediate attention

### JSON Log Format

```json
{
  "timestamp": "2026-02-17T09:30:00.000Z",
  "level": "INFO",
  "event": "config_created",
  "key": "database_url",
  "environment": "production",
  "category": "database",
  "node_id": "node-9000",
  "file": "config_routes.py",
  "line": 125,
  "function": "create_config"
}
```

### Log Events

**Configuration Operations:**
- `config_created` - Configuration created
- `config_read` - Configuration read
- `config_updated` - Configuration updated
- `config_deleted` - Configuration deleted
- `config_list` - Configuration listing

**Cluster Operations:**
- `cluster_sync_started` - Sync started
- `cluster_sync_completed` - Sync completed
- `cluster_node_health_check` - Health check performed
- `cluster_node_unhealthy` - Node marked unhealthy

**Errors:**
- `auth_error` - Authentication failed
- `validation_error` - Request validation failed
- `internal_error` - Internal server error

### ELK Stack Integration

**Filebeat configuration** (filebeat.yml):
```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/opensecureconf/*.log
    json.keys_under_root: true
    json.add_error_key: true

output.elasticsearch:
  hosts: ["localhost:9200"]
  index: "opensecureconf-%{+yyyy.MM.dd}"

setup.kibana:
  host: "localhost:5601"
```

**Kibana Dashboard Queries:**

```
# All errors in last 24h
level:ERROR AND @timestamp:[now-24h TO now]

# Configuration changes in production
event:(config_created OR config_updated OR config_deleted) AND environment:production

# Authentication failures
event:auth_error

# Cluster sync issues
event:cluster_sync_completed AND duration_seconds:>5
```

---

## Performance Monitoring

### Key Performance Indicators (KPIs)

| Metric | Good | Warning | Critical |
|--------|------|---------|----------|
| P95 Latency | < 100ms | < 500ms | > 1s |
| Error Rate | < 0.1% | < 1% | > 5% |
| Request Rate | N/A | N/A | > capacity |
| Cluster Health | 100% | ≥ 66% | < 50% |
| Disk Usage | < 70% | < 85% | > 90% |

### Capacity Planning

**Estimated Performance:**
- **Requests/sec**: 200+ (single worker), 800+ (4 workers)
- **Concurrent SSE**: 1000+ connections per node
- **Database size**: 10MB per 1000 configurations
- **Memory**: 200MB base + 1-2MB per SSE connection
- **CPU**: Minimal (async I/O bound)

**Scaling Recommendations:**
```
< 100 req/s: Single node, 1-2 workers
100-500 req/s: Single node, 4 workers
500-2000 req/s: 3-node cluster, 4 workers each
> 2000 req/s: 5+ node cluster, load balancer
```

---

## Health Checks

### Available Endpoints

#### General Health
```bash
curl http://localhost:9000/health
# Response: {"status": "healthy"}
```

#### Readiness Probe (Kubernetes)
```bash
curl http://localhost:9000/ready
# Response: {"ready": true}
```

#### Cluster Health (No Auth)
```bash
curl http://localhost:9000/cluster/health
# Response: {"status": "healthy", "node_id": "node-9000"}
```

#### SSE Health
```bash
curl http://localhost:9000/sse/health
# Response: {"status": "healthy", "active_subscriptions": 12, "total_events_sent": 1523}
```

### Kubernetes Probes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: opensecureconf
spec:
  containers:
  - name: opensecureconf
    image: lordraw/open-secureconfiguration:latest
    ports:
    - containerPort: 9000
    livenessProbe:
      httpGet:
        path: /health
        port: 9000
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /ready
        port: 9000
      initialDelaySeconds: 10
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
```

---

## Troubleshooting

### High Memory Usage

**Check:**
```bash
# SSE subscriptions
curl http://localhost:9000/sse/stats | jq '.subscriptions.active'

# Prometheus metrics
curl http://localhost:9000/metrics | grep process_resident_memory_bytes
```

**Solutions:**
- Close unused SSE connections
- Increase workers (distribute load)
- Add more nodes (horizontal scaling)

### High Latency

**Check:**
```promql
histogram_quantile(0.95, rate(osc_http_request_duration_seconds_bucket[5m]))
```

**Common Causes:**
- Database size too large (> 100k configs)
- Slow disk I/O
- High CPU usage
- Network latency (cluster mode)

**Solutions:**
- Use SSD storage
- Increase CPU resources
- Reduce cluster sync frequency
- Add database indexes (future feature)

### Metrics Not Showing

**Check multiprocess mode:**
```bash
# Check if directory exists and has files
ls -la $prometheus_multiproc_dir

# Should see .db files like:
# counter_0.db
# histogram_0.db
# gauge_livesum_0.db
```

**Solution:**
```bash
# Clean up and restart
rm -rf $prometheus_multiproc_dir/*.db
docker restart opensecureconf
```

---

## Best Practices

1. **Enable JSON Logging**: Better for log aggregation
2. **Use Prometheus**: Industry standard, excellent tooling
3. **Set Up Alerts**: Don't wait for users to report issues
4. **Monitor Cluster Health**: Critical for HA deployments
5. **Track Error Rates**: Early warning system
6. **Monitor SSE Queues**: Prevent event loss
7. **Capacity Planning**: Monitor trends, scale proactively
8. **Regular Reviews**: Weekly review of dashboards
9. **Log Retention**: Keep logs 30+ days for analysis
10. **Test Alerts**: Verify alerting works before incidents

---

## References

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Tutorials](https://grafana.com/tutorials/)
- [ELK Stack Guide](https://www.elastic.co/guide/)
- [API Reference](API-Reference)
- [Cluster Mode](Cluster-Mode)
- [Production Best Practices](Production-Best-Practices)
