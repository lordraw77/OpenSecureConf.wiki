# Logging

Comprehensive logging configuration and best practices for OpenSecureConf.

## Overview

OpenSecureConf uses **structlog** for structured, async logging with:

- **JSON Format**: Machine-readable structured logs
- **Console Format**: Human-readable for development
- **Async Logging**: Non-blocking log operations
- **Contextual Information**: Automatic inclusion of metadata
- **Multiple Outputs**: File, stdout, syslog, etc.

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `OSC_LOG_LEVEL` | Log level (DEBUG, INFO, WARNING, ERROR, CRITICAL) | `INFO` |
| `OSC_LOG_FORMAT` | Output format (`json` or `console`) | `json` |
| `OSC_LOG_FILE` | Log file path (stdout if not set) | `None` |

### Log Levels

- **DEBUG**: Detailed diagnostic information (development only)
- **INFO**: General informational messages (recommended for production)
- **WARNING**: Warning messages for unusual conditions
- **ERROR**: Error messages for failures
- **CRITICAL**: Critical errors requiring immediate attention

### Examples

#### JSON Logging (Production)

```bash
export OSC_LOG_LEVEL="INFO"
export OSC_LOG_FORMAT="json"
export OSC_LOG_FILE="/var/log/opensecureconf/app.log"

python main.py
```

#### Console Logging (Development)

```bash
export OSC_LOG_LEVEL="DEBUG"
export OSC_LOG_FORMAT="console"

python main.py
```

#### Docker Configuration

```bash
docker run -d \
  -e OSC_LOG_LEVEL=INFO \
  -e OSC_LOG_FORMAT=json \
  -e OSC_LOG_FILE=/app/logs/opensecureconf.log \
  -v opensecureconf-logs:/app/logs \
  lordraw/open-secureconfiguration:latest
```

---

## Log Formats

### JSON Format (Production)

**Output**:
```json
{
  "timestamp": "2026-02-17T10:30:00.123456Z",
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

**Benefits**:
- Machine-readable
- Easy to parse and analyze
- Structured data
- Integrates with log aggregation tools

### Console Format (Development)

**Output**:
```
2026-02-17 10:30:00 [INFO] config_created key=database_url environment=production category=database node_id=node-9000
```

**Benefits**:
- Human-readable
- Color-coded (if terminal supports)
- Easy to scan
- Development-friendly

---

## Log Events

OpenSecureConf logs various events with contextual information:

### Configuration Operations

**Created**:
```json
{
  "event": "config_created",
  "key": "database_url",
  "environment": "production",
  "category": "database",
  "timestamp": "2026-02-17T10:30:00Z"
}
```

**Read**:
```json
{
  "event": "config_read",
  "key": "database_url",
  "environment": "production",
  "status": "success"
}
```

**Updated**:
```json
{
  "event": "config_updated",
  "key": "database_url",
  "environment": "production",
  "category": "database",
  "changes": "value_modified"
}
```

**Deleted**:
```json
{
  "event": "config_deleted",
  "key": "old_config",
  "environment": "staging"
}
```

**List**:
```json
{
  "event": "config_list",
  "environment": "production",
  "category": "database",
  "count": 25
}
```

### Authentication Events

**Success**:
```json
{
  "event": "auth_success",
  "api_key_used": true,
  "user_key_length": 24
}
```

**Failure**:
```json
{
  "event": "auth_error",
  "error_type": "invalid_api_key",
  "remote_addr": "192.168.1.100"
}
```

### Cluster Operations

**Sync Started**:
```json
{
  "event": "cluster_sync_started",
  "node_id": "node-9000",
  "remote_nodes": ["node-9001", "node-9002"]
}
```

**Sync Completed**:
```json
{
  "event": "cluster_sync_completed",
  "node_id": "node-9000",
  "duration_seconds": 2.5,
  "keys_synced": 15
}
```

**Node Health Check**:
```json
{
  "event": "cluster_health_check",
  "node_id": "node-9001",
  "status": "healthy",
  "response_time_ms": 25
}
```

**Node Unhealthy**:
```json
{
  "event": "cluster_node_unhealthy",
  "node_id": "node-9002",
  "error": "Connection timeout"
}
```

### Error Events

**Validation Error**:
```json
{
  "event": "validation_error",
  "endpoint": "/configs",
  "error": "environment is required",
  "request_data": {...}
}
```

**Internal Error**:
```json
{
  "event": "internal_error",
  "endpoint": "/configs",
  "error": "Database connection failed",
  "traceback": "..."
}
```

**Encryption Error**:
```json
{
  "event": "encryption_error",
  "operation": "decrypt",
  "error": "Invalid user key or corrupted data"
}
```

---

## Log Aggregation

### ELK Stack (Elasticsearch, Logstash, Kibana)

#### Filebeat Configuration

**filebeat.yml**:
```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/opensecureconf/*.log
    json.keys_under_root: true
    json.add_error_key: true
    json.message_key: event

output.elasticsearch:
  hosts: ["localhost:9200"]
  index: "opensecureconf-%{+yyyy.MM.dd}"

setup.kibana:
  host: "localhost:5601"

setup.template.name: "opensecureconf"
setup.template.pattern: "opensecureconf-*"
```

**Start Filebeat**:
```bash
# Install
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.11.0-amd64.deb
sudo dpkg -i filebeat-8.11.0-amd64.deb

# Configure
sudo nano /etc/filebeat/filebeat.yml

# Start
sudo systemctl start filebeat
sudo systemctl enable filebeat
```

#### Kibana Queries

**All Errors (Last 24h)**:
```
level:ERROR AND @timestamp:[now-24h TO now]
```

**Configuration Changes in Production**:
```
event:(config_created OR config_updated OR config_deleted) AND environment:production
```

**Authentication Failures**:
```
event:auth_error
```

**Slow Cluster Syncs**:
```
event:cluster_sync_completed AND duration_seconds:>5
```

**Top 10 Most Read Configs**:
```
event:config_read | stats count by key
```

### Grafana Loki

#### Promtail Configuration

**promtail-config.yml**:
```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: opensecureconf
    static_configs:
      - targets:
          - localhost
        labels:
          job: opensecureconf
          __path__: /var/log/opensecureconf/*.log
    pipeline_stages:
      - json:
          expressions:
            timestamp: timestamp
            level: level
            event: event
      - timestamp:
          source: timestamp
          format: RFC3339
      - labels:
          level:
          event:
```

#### Docker Compose with Loki

```yaml
version: '3.8'

services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    environment:
      - OSC_LOG_FORMAT=json
      - OSC_LOG_FILE=/app/logs/opensecureconf.log
    volumes:
      - opensecureconf-logs:/app/logs

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - loki-data:/loki

  promtail:
    image: grafana/promtail:latest
    volumes:
      - opensecureconf-logs:/var/log/opensecureconf:ro
      - ./promtail-config.yml:/etc/promtail/config.yml:ro
    command: -config.file=/etc/promtail/config.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  opensecureconf-logs:
  loki-data:
  grafana-data:
```

**Grafana LogQL Queries**:

```logql
# All logs from OpenSecureConf
{job="opensecureconf"}

# Only errors
{job="opensecureconf"} |= "ERROR"

# Config operations
{job="opensecureconf", event=~"config_.*"}

# Rate of errors (per minute)
rate({job="opensecureconf", level="ERROR"}[1m])

# Count by event type
sum by (event) (rate({job="opensecureconf"}[5m]))
```

### Splunk

**inputs.conf**:
```ini
[monitor:///var/log/opensecureconf/*.log]
disabled = false
sourcetype = _json
index = opensecureconf
```

**Splunk Queries**:

```spl
# All errors in last 24 hours
index=opensecureconf level=ERROR earliest=-24h

# Config changes by environment
index=opensecureconf event IN (config_created, config_updated, config_deleted) 
| stats count by environment, event

# Average sync duration
index=opensecureconf event=cluster_sync_completed 
| stats avg(duration_seconds) as avg_duration by node_id

# Authentication failures by IP
index=opensecureconf event=auth_error 
| stats count by remote_addr 
| sort -count
```

---

## Log Rotation

### Logrotate Configuration

**/etc/logrotate.d/opensecureconf**:
```
/var/log/opensecureconf/*.log {
    daily
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 opensecureconf opensecureconf
    sharedscripts
    postrotate
        docker kill -s USR1 opensecureconf
    endscript
}
```

**Test Configuration**:
```bash
sudo logrotate -d /etc/logrotate.d/opensecureconf
sudo logrotate -f /etc/logrotate.d/opensecureconf
```

### Docker Logging Drivers

#### JSON File (with Rotation)

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

**Result**: Max 30MB logs (3 files × 10MB)

#### Syslog

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    logging:
      driver: "syslog"
      options:
        syslog-address: "tcp://192.168.1.10:514"
        tag: "opensecureconf"
```

#### Fluentd

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    logging:
      driver: "fluentd"
      options:
        fluentd-address: "localhost:24224"
        tag: "opensecureconf.{{.ID}}"
```

---

## Monitoring Logs

### Real-time Monitoring

**Tail Logs**:
```bash
# Docker container
docker logs -f opensecureconf

# Log file
tail -f /var/log/opensecureconf/app.log

# With jq (pretty print JSON)
tail -f /var/log/opensecureconf/app.log | jq '.'
```

**Filter by Event**:
```bash
# Only errors
docker logs opensecureconf 2>&1 | grep ERROR

# Config operations
tail -f /var/log/opensecureconf/app.log | jq 'select(.event | startswith("config_"))'

# Specific environment
tail -f /var/log/opensecureconf/app.log | jq 'select(.environment == "production")'
```

### Alerting on Log Events

#### Prometheus Alert from Logs

Use **promtail** + **Loki** + **Prometheus**:

```yaml
groups:
  - name: opensecureconf_logs
    interval: 30s
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate({job="opensecureconf", level="ERROR"}[5m])) > 1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High error rate in logs"
          description: "Error rate is {{ $value }} errors/sec"

      - alert: AuthenticationFailures
        expr: |
          sum(rate({job="opensecureconf", event="auth_error"}[5m])) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Authentication failures detected"
```

#### Elasticsearch Watcher

```json
{
  "trigger": {
    "schedule": {
      "interval": "5m"
    }
  },
  "input": {
    "search": {
      "request": {
        "indices": ["opensecureconf-*"],
        "body": {
          "query": {
            "bool": {
              "must": [
                {"term": {"level": "ERROR"}},
                {"range": {"@timestamp": {"gte": "now-5m"}}}
              ]
            }
          }
        }
      }
    }
  },
  "condition": {
    "compare": {
      "ctx.payload.hits.total": {
        "gt": 10
      }
    }
  },
  "actions": {
    "send_email": {
      "email": {
        "to": "ops@example.com",
        "subject": "High error rate in OpenSecureConf",
        "body": "{{ ctx.payload.hits.total }} errors in last 5 minutes"
      }
    }
  }
}
```

---

## Performance Considerations

### Async Logging

OpenSecureConf uses **async logging** to avoid blocking operations:

```python
# Non-blocking log operation
logger.info("config_created", key=key, environment=environment)
# Execution continues immediately
```

**Benefits**:
- No impact on request latency
- High throughput
- Thread-safe

### Log Verbosity

**Production**: Use `INFO` level
- Balance between visibility and performance
- Captures important events
- Excludes debug noise

**Development**: Use `DEBUG` level
- Detailed diagnostic information
- SQL queries
- Encryption operations

**Performance Impact**:
```
DEBUG: ~1000 logs/sec (high overhead)
INFO:  ~5000 logs/sec (low overhead)
ERROR: ~10000 logs/sec (minimal overhead)
```

### Sampling (High Volume)

For extremely high-traffic deployments, consider log sampling:

```python
# Sample 10% of INFO logs
if random.random() < 0.1:
    logger.info("config_read", key=key)
```

---

## Best Practices

### Do's ✅

- **Use JSON format in production** for structured logs
- **Include contextual information** (key, environment, node_id)
- **Set appropriate log level** (INFO for production)
- **Rotate logs** to prevent disk full
- **Centralize logs** with aggregation tools
- **Monitor error rates** with alerts
- **Sanitize sensitive data** (don't log passwords, keys)

### Don'ts ❌

- **Don't log sensitive values** (encryption keys, passwords)
- **Don't use DEBUG in production** (performance impact)
- **Don't ignore disk space** for log files
- **Don't log on every request** without rotation
- **Don't use console format** in production (harder to parse)

---

## Troubleshooting

### No Logs Appearing

**Check log level**:
```bash
# Set to DEBUG temporarily
export OSC_LOG_LEVEL=DEBUG
```

**Check log file permissions**:
```bash
# Ensure directory is writable
ls -la /var/log/opensecureconf/
chmod 755 /var/log/opensecureconf/
```

**Check Docker logs**:
```bash
# If OSC_LOG_FILE not set, logs go to stdout
docker logs opensecureconf
```

### Logs Not in JSON Format

**Verify configuration**:
```bash
# Check environment variable
docker exec opensecureconf env | grep OSC_LOG_FORMAT

# Should be: OSC_LOG_FORMAT=json
```

### Disk Full from Logs

**Immediate fix**:
```bash
# Compress old logs
gzip /var/log/opensecureconf/*.log

# Delete old logs
find /var/log/opensecureconf/ -name "*.log.gz" -mtime +30 -delete
```

**Permanent solution**:
```bash
# Set up logrotate (see above)
sudo nano /etc/logrotate.d/opensecureconf
```

---

## Custom Log Processing

### Parse JSON Logs with jq

**Get all errors**:
```bash
cat /var/log/opensecureconf/app.log | jq 'select(.level == "ERROR")'
```

**Count events by type**:
```bash
cat /var/log/opensecureconf/app.log | jq -r '.event' | sort | uniq -c
```

**Find slow operations**:
```bash
cat /var/log/opensecureconf/app.log | jq 'select(.duration_seconds > 1)'
```

**Export to CSV**:
```bash
cat /var/log/opensecureconf/app.log | jq -r '[.timestamp, .level, .event, .key] | @csv'
```

### Python Log Analysis

```python
import json

# Read and analyze logs
with open('/var/log/opensecureconf/app.log') as f:
    logs = [json.loads(line) for line in f]

# Count by event type
from collections import Counter
events = Counter(log['event'] for log in logs)
print(events.most_common(10))

# Average sync duration
syncs = [log for log in logs if log['event'] == 'cluster_sync_completed']
avg_duration = sum(s['duration_seconds'] for s in syncs) / len(syncs)
print(f"Average sync duration: {avg_duration:.2f}s")
```

---

## Integration Examples

### Datadog

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    environment:
      - OSC_LOG_FORMAT=json
      - OSC_LOG_FILE=/app/logs/opensecureconf.log
    volumes:
      - opensecureconf-logs:/app/logs
    labels:
      com.datadoghq.ad.logs: '[{"source": "opensecureconf", "service": "opensecureconf"}]'
```

### New Relic

```bash
# Install New Relic infrastructure agent
# Add log forwarding
cat > /etc/newrelic-infra/logging.d/opensecureconf.yml << EOF
logs:
  - name: opensecureconf
    file: /var/log/opensecureconf/app.log
    attributes:
      service: opensecureconf
      environment: production
EOF
```

### CloudWatch Logs

```bash
# Install CloudWatch agent
# Configure log group
aws logs create-log-group --log-group-name /opensecureconf/production

# Configure agent
cat > /opt/aws/amazon-cloudwatch-agent/etc/config.json << EOF
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/opensecureconf/*.log",
            "log_group_name": "/opensecureconf/production",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
EOF
```

---

## References

- [structlog Documentation](https://www.structlog.org/)
- [ELK Stack](https://www.elastic.co/elastic-stack)
- [Grafana Loki](https://grafana.com/oss/loki/)
- [Configuration Guide](Configuration)
- [Monitoring & Metrics](Monitoring-and-Metrics)
- [Production Best Practices](Production-Best-Practices)
