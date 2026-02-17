# Production Best Practices

Essential guidelines for deploying and operating OpenSecureConf in production environments.

## Pre-Deployment Checklist

### Security

- [ ] Enable API key authentication (`OSC_API_KEY_REQUIRED=true`)
- [ ] Use strong API key (32+ characters, `openssl rand -hex 32`)
- [ ] Enable HTTPS (`OSC_HTTPS_ENABLED=true`)
- [ ] Use valid SSL certificates (Let's Encrypt recommended)
- [ ] Set minimum user key length ≥16 chars (`OSC_MIN_USER_KEY_LENGTH=16`)
- [ ] Configure CORS for specific origins (not `*`)
- [ ] Protect database file with filesystem permissions (chmod 600)
- [ ] Protect encryption salt file (chmod 600)
- [ ] Secure backup passwords in vault
- [ ] Enable structured JSON logging
- [ ] Review and restrict network access
- [ ] Disable debug logging (`OSC_LOG_LEVEL=INFO`)

### High Availability

- [ ] Deploy cluster mode (minimum 3 nodes)
- [ ] Use REPLICA mode (not FEDERATED)
- [ ] Configure load balancer with health checks
- [ ] Set up monitoring (Prometheus + Grafana)
- [ ] Configure alerting (Alertmanager)
- [ ] Test failover scenarios
- [ ] Document recovery procedures

### Data Protection

- [ ] Set up automated daily backups
- [ ] Test backup restoration monthly
- [ ] Implement 3-2-1 backup strategy
- [ ] Store backups offsite (S3, Azure, GCS)
- [ ] Encrypt backup files at rest
- [ ] Set backup retention policy
- [ ] Document disaster recovery plan

### Performance

- [ ] Use SSD storage for database
- [ ] Configure multiple workers (`OSC_WORKERS=4`)
- [ ] Enable prometheus multiprocess mode
- [ ] Use tmpfs for multiprocess directory
- [ ] Configure connection pooling (load balancer)
- [ ] Set up CDN/caching if applicable
- [ ] Monitor resource usage (CPU, memory, disk)

### Monitoring

- [ ] Deploy Prometheus scraper
- [ ] Create Grafana dashboards
- [ ] Set up alert rules
- [ ] Configure notification channels (Slack, PagerDuty)
- [ ] Enable log aggregation (ELK, Loki)
- [ ] Document runbooks for common issues
- [ ] Set up on-call rotation

---

## Infrastructure

### Deployment Architecture

#### Single Node (Development/Staging)

```
┌─────────────────┐
│   NGINX/Traefik │  (HTTPS termination, rate limiting)
│   LoadBalancer  │
└────────┬────────┘
         │
┌────────▼────────┐
│ OpenSecureConf  │  (4 workers)
│   Port 9000     │
└────────┬────────┘
         │
┌────────▼────────┐
│  SQLite DB      │  (SSD storage)
│  /app/data      │
└─────────────────┘
```

#### Production Cluster (3 Nodes)

```
                    ┌─────────────────┐
                    │  Load Balancer  │  (HAProxy/Nginx)
                    │   HTTPS:443     │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼─────┐      ┌───────▼─────┐      ┌──────▼──────┐
│   Node 1    │◄────►│   Node 2    │◄────►│   Node 3    │
│  Port 9000  │      │  Port 9000  │      │  Port 9000  │
│  4 workers  │      │  4 workers  │      │  4 workers  │
└─────────────┘      └─────────────┘      └─────────────┘
       │                    │                     │
  ┌────▼────┐          ┌────▼────┐          ┌────▼────┐
  │SQLite DB│          │SQLite DB│          │SQLite DB│
  │(replica)│          │(replica)│          │(replica)│
  └─────────┘          └─────────┘          └─────────┘
```

### Resource Requirements

#### Minimum (Single Node)

- **CPU**: 2 cores
- **RAM**: 2 GB
- **Disk**: 10 GB SSD
- **Network**: 100 Mbps

**Capacity**: ~100 req/s, 10k configurations

#### Recommended (Production)

- **CPU**: 4 cores
- **RAM**: 8 GB
- **Disk**: 50 GB SSD
- **Network**: 1 Gbps

**Capacity**: ~500 req/s per node, 100k configurations

#### High Performance (Enterprise)

- **CPU**: 8 cores
- **RAM**: 16 GB
- **Disk**: 100 GB NVMe SSD
- **Network**: 10 Gbps

**Capacity**: ~1000 req/s per node, 1M configurations

### Docker Production Setup

```yaml
# docker-compose.production.yml
version: '3.8'

services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:3.0.0  # Pin version
    container_name: opensecureconf
    restart: unless-stopped

    ports:
      - "127.0.0.1:9000:9000"  # Bind to localhost only

    environment:
      # Server
      - OSC_HOST=0.0.0.0
      - OSC_HOST_PORT=9000
      - OSC_WORKERS=4

      # Security
      - OSC_API_KEY_REQUIRED=true
      - OSC_API_KEY_FILE=/run/secrets/osc_api_key  # Docker secret
      - OSC_MIN_USER_KEY_LENGTH=16

      # HTTPS (if not using reverse proxy)
      - OSC_HTTPS_ENABLED=false  # Proxy handles SSL

      # Cluster
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_MODE=replica
      - OSC_CLUSTER_NODE_ID=node-prod-01
      - OSC_CLUSTER_NODES=node-prod-02:10.0.1.2:9000,node-prod-03:10.0.1.3:9000
      - OSC_CLUSTER_SYNC_INTERVAL=30

      # Logging
      - OSC_LOG_LEVEL=INFO
      - OSC_LOG_FORMAT=json
      - OSC_LOG_FILE=/app/logs/opensecureconf.log

      # Monitoring
      - prometheus_multiproc_dir=/dev/shm/prometheus_multiproc

      # CORS
      - CORS_ORIGINS=https://app.example.com,https://admin.example.com

    volumes:
      - opensecureconf-data:/app/data
      - opensecureconf-logs:/app/logs
      - /dev/shm:/dev/shm  # tmpfs for prometheus

    secrets:
      - osc_api_key

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

    networks:
      - opensecureconf-network

    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
        reservations:
          cpus: '2'
          memory: 4G

volumes:
  opensecureconf-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /var/lib/opensecureconf/data

  opensecureconf-logs:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /var/log/opensecureconf

secrets:
  osc_api_key:
    file: /secure/osc_api_key.txt

networks:
  opensecureconf-network:
    driver: bridge
```

### Kubernetes Production Deployment

```yaml
# opensecureconf-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: opensecureconf
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: opensecureconf
  template:
    metadata:
      labels:
        app: opensecureconf
    spec:
      containers:
      - name: opensecureconf
        image: lordraw/open-secureconfiguration:3.0.0
        ports:
        - containerPort: 9000
          name: http

        env:
        - name: OSC_HOST_PORT
          value: "9000"
        - name: OSC_WORKERS
          value: "4"
        - name: OSC_API_KEY_REQUIRED
          value: "true"
        - name: OSC_API_KEY
          valueFrom:
            secretKeyRef:
              name: opensecureconf-secret
              key: api-key
        - name: OSC_CLUSTER_ENABLED
          value: "true"
        - name: OSC_CLUSTER_MODE
          value: "replica"
        - name: OSC_CLUSTER_NODE_ID
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: OSC_LOG_LEVEL
          value: "INFO"
        - name: OSC_LOG_FORMAT
          value: "json"

        volumeMounts:
        - name: data
          mountPath: /app/data
        - name: shm
          mountPath: /dev/shm

        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"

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

      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: opensecureconf-pvc
      - name: shm
        emptyDir:
          medium: Memory
          sizeLimit: 1Gi

---
apiVersion: v1
kind: Service
metadata:
  name: opensecureconf
  namespace: production
spec:
  selector:
    app: opensecureconf
  ports:
  - port: 9000
    targetPort: 9000
    name: http
  type: ClusterIP

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: opensecureconf-pvc
  namespace: production
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi
```

---

## Security Hardening

### Network Security

#### Firewall Rules

```bash
# UFW (Ubuntu)
# Allow HTTPS only
sudo ufw allow 443/tcp
sudo ufw deny 9000/tcp  # Block direct access

# Allow cluster communication (private network only)
sudo ufw allow from 10.0.0.0/8 to any port 9000

# Enable firewall
sudo ufw enable
```

#### iptables

```bash
# Allow HTTPS
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Block direct access to 9000 from public
iptables -A INPUT -p tcp --dport 9000 -s 0.0.0.0/0 -j DROP

# Allow from private network
iptables -A INPUT -p tcp --dport 9000 -s 10.0.0.0/8 -j ACCEPT
```

### Reverse Proxy Configuration

#### Nginx

```nginx
# /etc/nginx/sites-available/opensecureconf
upstream opensecureconf_backend {
    least_conn;
    server 10.0.1.1:9000 max_fails=3 fail_timeout=30s;
    server 10.0.1.2:9000 max_fails=3 fail_timeout=30s;
    server 10.0.1.3:9000 max_fails=3 fail_timeout=30s;

    # Health check (Nginx Plus)
    # health_check interval=10s fails=3 passes=2;
}

# Rate limiting
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/s;
limit_req_status 429;

server {
    listen 443 ssl http2;
    server_name config.example.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/config.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/config.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Rate limiting
    limit_req zone=api_limit burst=20 nodelay;

    # Logging
    access_log /var/log/nginx/opensecureconf-access.log;
    error_log /var/log/nginx/opensecureconf-error.log;

    location / {
        proxy_pass http://opensecureconf_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # SSE endpoints need special handling
    location /sse/ {
        proxy_pass http://opensecureconf_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        chunked_transfer_encoding off;
        proxy_cache off;
        proxy_read_timeout 3600s;  # 1 hour for long-lived connections
    }

    # Prometheus metrics (restrict access)
    location /metrics {
        allow 10.0.0.0/8;  # Private network only
        deny all;
        proxy_pass http://opensecureconf_backend;
    }

    # Health checks (no auth required)
    location /health {
        proxy_pass http://opensecureconf_backend;
        access_log off;
    }
}

# HTTP to HTTPS redirect
server {
    listen 80;
    server_name config.example.com;
    return 301 https://$server_name$request_uri;
}
```

#### HAProxy

```
# /etc/haproxy/haproxy.cfg
global
    maxconn 4096
    log /dev/log local0

defaults
    mode http
    log global
    option httplog
    option dontlognull
    timeout connect 5s
    timeout client 50s
    timeout server 50s

frontend opensecureconf_frontend
    bind *:443 ssl crt /etc/haproxy/certs/config.example.com.pem

    # Security headers
    http-response set-header Strict-Transport-Security "max-age=31536000; includeSubDomains"
    http-response set-header X-Frame-Options "DENY"
    http-response set-header X-Content-Type-Options "nosniff"

    # Rate limiting (10 req/s per IP)
    stick-table type ip size 100k expire 30s store http_req_rate(10s)
    http-request track-sc0 src
    http-request deny if { sc_http_req_rate(0) gt 100 }

    default_backend opensecureconf_backend

backend opensecureconf_backend
    balance leastconn
    option httpchk GET /health
    http-check expect status 200

    server node1 10.0.1.1:9000 check inter 10s fall 3 rise 2
    server node2 10.0.1.2:9000 check inter 10s fall 3 rise 2
    server node3 10.0.1.3:9000 check inter 10s fall 3 rise 2
```

### File Permissions

```bash
# Data directory
chown -R opensecureconf:opensecureconf /var/lib/opensecureconf
chmod 700 /var/lib/opensecureconf
chmod 600 /var/lib/opensecureconf/configurations.db
chmod 600 /var/lib/opensecureconf/encryption.salt

# Log directory
chown -R opensecureconf:opensecureconf /var/log/opensecureconf
chmod 750 /var/log/opensecureconf
chmod 640 /var/log/opensecureconf/*.log

# Backup directory
chown -R opensecureconf:opensecureconf /var/backups/opensecureconf
chmod 700 /var/backups/opensecureconf
chmod 600 /var/backups/opensecureconf/*.json

# SSL certificates
chown root:root /etc/ssl/opensecureconf/*.pem
chmod 644 /etc/ssl/opensecureconf/cert.pem
chmod 600 /etc/ssl/opensecureconf/key.pem
```

---

## Monitoring & Alerting

### Essential Metrics to Monitor

| Metric | Alert Threshold | Action |
|--------|-----------------|--------|
| Error rate | > 1% | Investigate logs |
| P95 latency | > 500ms | Check resources |
| CPU usage | > 80% | Scale up |
| Memory usage | > 85% | Investigate leaks |
| Disk usage | > 80% | Clean old data |
| Cluster health | < 100% | Check node health |
| Failed backups | > 0 | Check backup logs |

### Critical Alerts (PagerDuty)

- API completely down
- Cluster majority down
- Disk space > 90%
- Error rate > 5%

### Warning Alerts (Slack)

- Single node down
- Error rate > 1%
- High latency
- Failed backup

### Grafana Dashboard Panels

1. **Request Rate** (last 1h)
2. **Error Rate** (last 1h)
3. **P95 Latency** (last 1h)
4. **Cluster Health** (current)
5. **Active SSE Connections** (current)
6. **Total Configurations** (current)
7. **CPU Usage** (last 1h)
8. **Memory Usage** (last 1h)
9. **Disk Usage** (current)

---

## Backup Strategy

### Production Backup Schedule

```
02:00 daily - Full backup (all environments)
*/4 * * * * - Production backup (every 4 hours)
0 */1 * * * - Database backup (hourly)
```

### Retention Policy

- **Full backups**: Keep 30 days
- **Production backups**: Keep 7 days
- **Hourly backups**: Keep 48 hours

### Offsite Backup

```bash
# After each backup, upload to S3
aws s3 sync /var/backups/opensecureconf/ \
  s3://company-backups/opensecureconf/ \
  --exclude "*" \
  --include "full-backup-*.json"
```

---

## Disaster Recovery

### Recovery Time Objective (RTO)

**Target**: < 30 minutes

### Recovery Point Objective (RPO)

**Target**: < 4 hours (production backup frequency)

### Recovery Procedures

**Complete Loss Scenario**: [Backup & Restore - Disaster Recovery](Backup-and-Restore#disaster-recovery)

**Single Node Failure**: Automatic failover (cluster mode)

**Database Corruption**: Restore from most recent backup

---

## Performance Tuning

### Database Optimization

```bash
# Use SSD/NVMe storage
# Mount options for data directory
/dev/nvme0n1 /var/lib/opensecureconf ext4 noatime,nodiratime 0 2

# For high write workloads, consider periodic VACUUM
sqlite3 /var/lib/opensecureconf/configurations.db "VACUUM;"
```

### Worker Configuration

```bash
# Calculate optimal workers
# Formula: (2 x CPU cores) + 1
# Example: 4 cores = 9 workers
export OSC_WORKERS=9
```

### Connection Pooling

Load balancer should use connection pooling to reuse connections.

### Prometheus Multiprocess

```bash
# Use tmpfs (RAM) for multiprocess directory
mount -t tmpfs -o size=512M tmpfs /dev/shm/prometheus_multiproc
export prometheus_multiproc_dir=/dev/shm/prometheus_multiproc
```

---

## Operational Procedures

### Routine Maintenance

#### Weekly

- Review Grafana dashboards
- Check error logs for anomalies
- Verify backup success
- Review resource usage trends

#### Monthly

- Test backup restoration
- Review and update documentation
- Security audit (logs, access)
- Capacity planning review

#### Quarterly

- Update to latest stable version
- Rotate API keys
- Review and update SSL certificates
- Disaster recovery drill

### Incident Response

1. **Identify**: Alert triggered
2. **Assess**: Check dashboards, logs
3. **Mitigate**: Immediate action (restart, failover)
4. **Investigate**: Root cause analysis
5. **Resolve**: Permanent fix
6. **Document**: Post-mortem report
7. **Improve**: Update runbooks, alerts

### Runbooks

Create runbooks for common scenarios:
- High error rate
- Node failure
- Database corruption
- Certificate expiration
- Disk space exhaustion

---

## Compliance & Auditing

### GDPR Considerations

- Configuration keys/values may contain personal data
- Implement data retention policies
- Provide data export capabilities (backup)
- Maintain audit logs of access

### SOC 2 Compliance

- Enable comprehensive logging
- Implement access controls (API keys)
- Encryption at rest (AES-256)
- Encryption in transit (HTTPS/TLS)
- Regular security audits
- Incident response procedures

### Audit Logging

```bash
# Enable detailed JSON logging
export OSC_LOG_LEVEL=INFO
export OSC_LOG_FORMAT=json
export OSC_LOG_FILE=/var/log/opensecureconf/audit.log

# Events logged:
# - config_created, config_updated, config_deleted
# - config_read (with key, environment)
# - auth_error (failed authentication)
# - backup_created, backup_restored
```

---

## Update & Upgrade

### Update Strategy

1. **Test in staging first**
2. **Review changelog**
3. **Backup before upgrade**
4. **Rolling update** (zero downtime)

### Rolling Update Procedure

```bash
# 3-node cluster
# Update one node at a time

# Node 1
docker pull lordraw/open-secureconfiguration:3.1.0
docker stop opensecureconf-node1
docker rm opensecureconf-node1
docker run -d ... lordraw/open-secureconfiguration:3.1.0
# Wait 2 minutes for sync

# Node 2
docker stop opensecureconf-node2
...

# Node 3
docker stop opensecureconf-node3
...
```

### Version Pinning

```yaml
# Always pin to specific version in production
image: lordraw/open-secureconfiguration:3.0.0

# NOT recommended:
# image: lordraw/open-secureconfiguration:latest
```

---

## Cost Optimization

### Infrastructure Costs

- **Compute**: Use auto-scaling for variable workloads
- **Storage**: Use object storage (S3) for backups (cheaper than EBS)
- **Monitoring**: Use open-source (Prometheus/Grafana) vs commercial solutions

### Resource Optimization

- Right-size instances based on actual usage
- Use spot/preemptible instances for non-critical environments
- Implement caching at load balancer
- Archive old backups to glacier storage

---

## Documentation

### Required Documentation

- [ ] Network diagram
- [ ] Disaster recovery plan
- [ ] Incident response runbooks
- [ ] Backup/restore procedures
- [ ] On-call rotation schedule
- [ ] Access control list
- [ ] Change management process

### Keep Updated

- API endpoint inventory
- Configuration examples
- Troubleshooting guide
- Post-mortem reports

---

## Support & Escalation

### Support Tiers

**Tier 1**: First responder (on-call)
- Respond to alerts
- Follow runbooks
- Escalate if needed

**Tier 2**: Engineering team
- Root cause analysis
- Code fixes
- Infrastructure changes

**Tier 3**: Vendor support
- Bug reports to GitHub
- Feature requests

### Escalation Paths

```
Alert → On-call (5 min) → Team Lead (15 min) → Director (30 min)
```

---

## References

- [Configuration Guide](Configuration)
- [Security Guide](Encryption-and-Security)
- [Cluster Mode](Cluster-Mode)
- [Monitoring & Metrics](Monitoring-and-Metrics)
- [Backup & Restore](Backup-and-Restore)
- [HTTPS Configuration](HTTPS-Configuration)
