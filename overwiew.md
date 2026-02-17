# OpenSecureConf 🔐

**Encrypted Configuration Manager with Multi-Environment Support, Clustering, HTTPS & Real-time Events**

Production-ready encrypted configuration management with multi-environment support, distributed clustering, HTTPS/SSL, Server-Sent Events, and Prometheus metrics.

[
[
[

***

## 🚀 Quick Start

### Standalone (HTTP)

```bash
docker run -d -p 9000:9000 -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

### With HTTPS

```bash
docker run -d -p 9443:9000 \
  -e OSC_HTTPS_ENABLED=true \
  -e OSC_SSL_CERTFILE=/app/certs/cert.pem \
  -e OSC_SSL_KEYFILE=/app/certs/key.pem \
  -v $(pwd)/cert.pem:/app/certs/cert.pem:ro \
  -v $(pwd)/key.pem:/app/certs/key.pem:ro \
  -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

### 3-Node Cluster (Production Ready)

```yaml
version: '3.8'
services:
  node1:
    image: lordraw/open-secureconfiguration:latest
    ports: ["9001:9000"]
    environment:
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_MODE=replica
      - OSC_CLUSTER_NODE_ID=node1:9000
      - OSC_CLUSTER_NODES=node2:9000,node3:9000
      - OSC_API_KEY=your-secret-key
    volumes: [node1-data:/app/data]
    networks: [osc-network]
  # ... repeat for node2, node3
```

***

## 🔑 Features

### Core Security
- 🔐 **Military-Grade Encryption**: AES-256-GCM + PBKDF2-HMAC-SHA256 (480k iterations)
- 🔒 **HTTPS/SSL**: Let's Encrypt or self-signed certificates
- 🔑 **API Key Auth**: Optional endpoint authentication with configurable requirements
- 🔐 **Multi-Tenant**: Different encryption keys per user/team

### Configuration Management
- 🌍 **Multi-Environment**: Isolated configs for production/staging/development
- 📁 **Category Support**: Organize by database, api, features, etc.
- 🔍 **Advanced Filtering**: Filter by key, environment, category, or combinations
- 📊 **Pagination**: Efficient listing with skip/limit parameters

### High Availability & Performance
- 🌐 **Clustering**: REPLICA mode with active-active replication
- 🔄 **Auto-Sync**: Background synchronization every 30s (configurable)
- 🏥 **Health Checks**: Multiple endpoints (/health, /ready, /cluster/health)
- ⚡ **High Performance**: 200+ req/s with multi-worker support (Uvicorn)
- 🧩 **Load Balancing**: Works with Nginx, HAProxy, Traefik

### Real-time & Monitoring
- ⚡ **Server-Sent Events (SSE)**: Real-time configuration change notifications
- 🎯 **Event Filtering**: Subscribe to specific keys, environments, or categories
- 🔄 **Auto-Reconnection**: Client-side automatic reconnection with keep-alive
- 📊 **Prometheus Metrics**: Full observability with multiprocess support
- 📈 **Statistics API**: Detailed operation and cluster metrics

### Backup & Recovery
- 💾 **Encrypted Backups**: Password-protected backup files
- 🔄 **Import/Restore**: Restore with overwrite option
- 🎯 **Selective Backup**: Backup by environment or category
- 🔐 **Separate Encryption**: Backup password independent from user keys

### Developer Experience
- 📝 **Structured Logging**: JSON logs with structlog (async non-blocking)
- 🔍 **Detailed Error Messages**: Comprehensive error responses with validation details
- 🌐 **CORS Support**: Configurable origins for web clients
- 📚 **OpenAPI/Swagger**: Auto-generated API documentation at /docs
- 🐍 **Python Client**: Official client library available

***

## 📊 API Usage

### Create Configuration (Environment Required)

```bash
curl -X POST "http://localhost:9000/configs" \
  -H "X-User-Key: MyEncryptionKey123" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "database",
    "value": {"host": "db.example.com", "port": 5432},
    "environment": "production",
    "category": "database"
  }'
```

### Read Configuration

```bash
curl "http://localhost:9000/configs/database?environment=production" \
  -H "X-User-Key: MyEncryptionKey123"
```

### Multi-Environment Example

```bash
# Same key, different environments
curl -X POST "http://localhost:9000/configs" \
  -H "X-User-Key: MyKey123" \
  -d '{"key": "api_url", "value": "https://api.prod.com", "environment": "production"}'

curl -X POST "http://localhost:9000/configs" \
  -H "X-User-Key: MyKey123" \
  -d '{"key": "api_url", "value": "https://api.staging.com", "environment": "staging"}'
```

### Real-time Events (SSE)

```javascript
// Subscribe to production config changes
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?environment=production'
);

eventSource.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Config updated:', data.key, data.value);
  reloadConfig(data.key);
});

eventSource.addEventListener('created', (event) => {
  const data = JSON.parse(event.data);
  console.log('New config:', data.key);
});
```

### Backup & Restore

```bash
# Create encrypted backup
curl -X POST "http://localhost:9000/backup?environment=production" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: BackupPwd456" \
  > backup.json

# Restore from backup
curl -X POST "http://localhost:9000/import?backup_data=$(cat backup.json | jq -r .backup_data)&overwrite=true" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: BackupPwd456"
```

***

## ⚙️ Key Environment Variables

### Server & Security
| Variable | Description | Default |
|----------|-------------|---------|
| `OSC_HOST` | Server bind address | `0.0.0.0` |
| `OSC_HOST_PORT` | Server port | `9000` |
| `OSC_WORKERS` | Number of Uvicorn workers | `1` |
| `OSC_HTTPS_ENABLED` | Enable HTTPS | `false` |
| `OSC_SSL_CERTFILE` | Certificate path | `./cert.pem` |
| `OSC_SSL_KEYFILE` | Private key path | `./key.pem` |
| `OSC_SSL_KEYFILE_PASSWORD` | Key password (optional) | - |
| `OSC_API_KEY` | API authentication key | - |
| `OSC_API_KEY_REQUIRED` | Require API key | `false` |
| `OSC_MIN_USER_KEY_LENGTH` | Minimum user key length | `8` |

### Clustering
| Variable | Description | Default |
|----------|-------------|---------|
| `OSC_CLUSTER_ENABLED` | Enable clustering | `false` |
| `OSC_CLUSTER_MODE` | `replica` (active-active) | `replica` |
| `OSC_CLUSTER_NODE_ID` | Unique node identifier | `node-{port}` |
| `OSC_CLUSTER_NODES` | Other nodes (host:port,host:port) | `""` |
| `OSC_CLUSTER_SYNC_INTERVAL` | Sync interval (seconds) | `30` |
| `OSC_CLUSTER_HEALTH_CHECK_INTERVAL` | Health check interval (seconds) | `10` |

### Logging & Monitoring
| Variable | Description | Default |
|----------|-------------|---------|
| `OSC_LOG_LEVEL` | DEBUG, INFO, WARNING, ERROR, CRITICAL | `INFO` |
| `OSC_LOG_FORMAT` | `json` or `console` | `json` |
| `OSC_LOG_FILE` | Log file path (stdout if not set) | - |
| `CORS_ORIGINS` | Allowed CORS origins (comma-separated) | `*` |
| `prometheus_multiproc_dir` | Prometheus multiprocess directory | `/tmp/prometheus_multiproc` |

### Database
| Variable | Description | Default |
|----------|-------------|---------|
| `OSC_DATABASE_PATH` | SQLite database file path | `./data/configurations.db` |
| `OSC_SALT_FILE_PATH` | Encryption salt file path | `./data/encryption.salt` |
 
***

## 🔒 Production Setup

```bash
docker run -d -p 443:9000 \
  -e OSC_HTTPS_ENABLED=true \
  -e OSC_SSL_CERTFILE=/app/certs/fullchain.pem \
  -e OSC_SSL_KEYFILE=/app/certs/privkey.pem \
  -e OSC_API_KEY_REQUIRED=true \
  -e OSC_API_KEY=$(openssl rand -hex 32) \
  -e OSC_MIN_USER_KEY_LENGTH=16 \
  -e OSC_WORKERS=4 \
  -e OSC_LOG_LEVEL=INFO \
  -e OSC_LOG_FORMAT=json \
  -e CORS_ORIGINS=https://app.example.com \
  -v /etc/letsencrypt/live/yourdomain.com:/app/certs:ro \
  -v opensecureconf-data:/app/data \
  -v opensecureconf-logs:/app/logs \
  --restart=unless-stopped \
  lordraw/open-secureconfiguration:latest
```

### Security Checklist

✅ Enable HTTPS (`OSC_HTTPS_ENABLED=true`)  
✅ Use valid certificates (Let's Encrypt)  
✅ Enable API auth (`OSC_API_KEY_REQUIRED=true`)  
✅ Strong API keys (`openssl rand -hex 32`)  
✅ Min user key ≥16 chars (`OSC_MIN_USER_KEY_LENGTH=16`)  
✅ Use REPLICA mode for clustering  
✅ Always specify environment in API calls  
✅ Configure CORS origins in production  
✅ Use JSON logging for production  
✅ Regular automated backups  
✅ Monitor Prometheus metrics  

***

## 🐍 Python Client

```bash
pip install opensecureconf-client
```

```python
from opensecureconf_client import OpenSecureConfClient

client = OpenSecureConfClient(
    base_url="https://localhost:9443",
    user_key="MyEncryptionKey123",
    api_key="your-api-key"
)

# Environment is REQUIRED (v3.0+)
client.create("database", {"host": "localhost"}, "production", category="database")
config = client.read("database", "production")
client.update("database", "production", {"host": "db-new.com"})
client.delete("database", "production")

# List by environment and category
prod_configs = client.list(environment="production", category="database")

# Subscribe to real-time events
for event in client.subscribe(environment="production"):
    if event.type == "updated":
        print(f"Config updated: {event.key}")
        reload_config(event.key, event.data)
```

***

## 🌐 Cluster Modes

### REPLICA (Production Ready) ✅
Active-active replication. All nodes store all data. Best for high availability and read scalability.

**Features:**
- ✅ All nodes have complete data copy
- ✅ Write operations broadcast to all healthy nodes
- ✅ Background sync every 30s (configurable)
- ✅ Automatic salt synchronization on startup
- ✅ Health monitoring with automatic failover
- ✅ No single point of failure

```bash
# 3-node REPLICA cluster
docker run -d \
  -e OSC_CLUSTER_MODE=replica \
  -e OSC_CLUSTER_ENABLED=true \
  -e OSC_CLUSTER_NODE_ID=node1:9000 \
  -e OSC_CLUSTER_NODES=node2:9000,node3:9000 \
  -e OSC_CLUSTER_SYNC_INTERVAL=30 \
  lordraw/open-secureconfiguration:latest
```

***

## 📈 Monitoring & Observability

### Prometheus Metrics

**Endpoint**: `GET /metrics`

**Available Metrics:**
```
# HTTP Requests
osc_http_requests_total{method, endpoint, status_code}
osc_http_request_duration_seconds{method, endpoint}

# Configuration Operations
osc_config_operations_total{operation, status}
osc_config_read_operations_total{status}
osc_config_write_operations_total{operation, status}
osc_config_entries_total

# Cluster Health
osc_cluster_nodes_total
osc_cluster_nodes_healthy
osc_cluster_sync_duration_seconds

# Encryption Operations
osc_encryption_operations_total{operation}

# API Errors
osc_api_errors_total{endpoint, error_type}
```

### Statistics API

```bash
# Configuration statistics
curl http://localhost:9000/stats \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key"

# Response:
{
  "total_keys": 150,
  "total_categories": 5,
  "total_environments": 3,
  "keys_by_category": {"database": 25, "api": 40, ...},
  "keys_by_environment": {"production": 50, "staging": 45, ...}
}

# Operations statistics (Prometheus metrics in JSON)
curl http://localhost:9000/stats/operations \
  -H "X-API-Key: api-key"

# SSE statistics
curl http://localhost:9000/sse/stats \
  -H "X-API-Key: api-key"
```

### Health Checks

```bash
# General health
curl http://localhost:9000/health
# Response: {"status": "healthy"}

# Kubernetes readiness probe
curl http://localhost:9000/ready
# Response: {"ready": true}

# Cluster health (no auth required)
curl http://localhost:9000/cluster/health
# Response: {"status": "healthy", "node_id": "node-9000"}
```

### Grafana Dashboard Example

```promql
# Request rate
rate(osc_http_requests_total[5m])

# Error rate
rate(osc_api_errors_total[5m])

# P95 latency
histogram_quantile(0.95, rate(osc_http_request_duration_seconds_bucket[5m]))

# Active configurations
osc_config_entries_total

# Cluster health percentage
(osc_cluster_nodes_healthy / osc_cluster_nodes_total) * 100
```

***

## 🎯 Use Cases

- **Multi-environment configuration**: Separate configs for dev/staging/production
- **Credential vaulting**: Secure storage with environment isolation
- **Microservices config distribution**: Encrypted configuration service
- **Feature flags**: Real-time feature toggles with SSE notifications
- **Multi-tenant applications**: Different encryption keys per tenant
- **CI/CD pipeline**: Configuration injection during deployment
- **High-availability deployments**: REPLICA cluster mode
- **Real-time configuration updates**: SSE for instant config reloads
- **Configuration audit trail**: Comprehensive logging and metrics
- **Disaster recovery**: Encrypted backups with restore capability

***

## 🔄 Server-Sent Events (SSE)

### Subscribe to Configuration Changes

```bash
# All changes
curl -N http://localhost:9000/sse/subscribe

# Production only
curl -N http://localhost:9000/sse/subscribe?environment=production

# Specific category
curl -N http://localhost:9000/sse/subscribe?category=database&environment=production

# Specific key
curl -N http://localhost:9000/sse/subscribe?key=database_url&environment=production
```

### Event Types
- `connected` - Initial connection confirmation
- `created` - New configuration created
- `updated` - Configuration updated
- `deleted` - Configuration deleted
- `sync` - Cluster synchronization event

### JavaScript Example

```javascript
const es = new EventSource('http://localhost:9000/sse/subscribe?environment=production');

es.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Updated:', data.key, 'in', data.environment);
  
  // Reload configuration in your app
  if (data.key === 'database_url') {
    reconnectDatabase(data.data);
  }
});

es.addEventListener('created', (event) => {
  const data = JSON.parse(event.data);
  console.log('New config:', data.key);
});

// Automatic reconnection on connection loss
es.onerror = (error) => {
  console.log('Connection lost, reconnecting...');
  // Browser automatically reconnects
};
```

***

## 💾 Backup & Restore

### Create Encrypted Backup

```bash
# Full backup
curl -X POST "http://localhost:9000/backup" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: SecureBackupPwd!" \
  -H "X-API-Key: api-key" \
  > full-backup.json

# Production only
curl -X POST "http://localhost:9000/backup?environment=production" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: SecureBackupPwd!" \
  > prod-backup.json

# Database category only
curl -X POST "http://localhost:9000/backup?category=database" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: SecureBackupPwd!" \
  > db-backup.json
```

### Restore from Backup

```bash
# Extract backup data
BACKUP_DATA=$(cat backup.json | jq -r '.backup_data')

# Restore (skip existing configs)
curl -X POST "http://localhost:9000/import?backup_data=$BACKUP_DATA" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: SecureBackupPwd!" \
  -H "X-API-Key: api-key"

# Restore and overwrite existing
curl -X POST "http://localhost:9000/import?backup_data=$BACKUP_DATA&overwrite=true" \
  -H "X-User-Key: MyKey123" \
  -H "X-Backup-Password: SecureBackupPwd!"
```

### Automated Backup Script

```bash
#!/bin/bash
# backup.sh - Daily automated backup

DATE=$(date +%Y%m%d)
BACKUP_DIR="/backups/opensecureconf"
BACKUP_PASSWORD=$(cat /secure/backup-password.txt)

mkdir -p $BACKUP_DIR

curl -X POST "http://localhost:9000/backup?environment=production" \
  -H "X-User-Key: $USER_KEY" \
  -H "X-Backup-Password: $BACKUP_PASSWORD" \
  -H "X-API-Key: $API_KEY" \
  > "$BACKUP_DIR/backup-$DATE.json"

# Keep last 30 days
find $BACKUP_DIR -name "backup-*.json" -mtime +30 -delete

# Upload to S3
aws s3 cp "$BACKUP_DIR/backup-$DATE.json" s3://my-backups/opensecureconf/
```

***

## 📊 Image Info

- **Base**: `python:3.11-slim`
- **Port**: `9000`
- **Volumes**: 
  - `/app/data` - Database and encryption salt
  - `/app/certs` - SSL certificates (if HTTPS enabled)
  - `/app/logs` - Log files (if OSC_LOG_FILE set)
- **Size**: ~150MB compressed
- **Architectures**: `amd64`, `arm64`

### Tags
- `latest` - Latest stable release
- `3.1.0` -  SSE
- `3.0.0` - Multi-environment support (breaking changes)
- `3.1.0` - HTTPS/SSL support   
- `2.1.0` - Clustering support
- `2.0.0` - Initial stable release

***


5. **Import updated backup**

***

## 📚 Documentation

### Complete Documentation
- 📖 **[GitHub Wiki](https://github.com/lordraw77/OpenSecureConf/wiki)** - Complete documentation
- 🚀 **[Quick Start Guide](https://github.com/lordraw77/OpenSecureConf/wiki/Quick-Start-Guide)** - Get started in 5 minutes
- 🔐 **[Security Guide](https://github.com/lordraw77/OpenSecureConf/wiki/Encryption-and-Security)** - Encryption details & best practices
- 🌐 **[Cluster Setup](https://github.com/lordraw77/OpenSecureConf/wiki/Cluster-Mode)** - High availability configuration
- 📊 **[API Reference](https://github.com/lordraw77/OpenSecureConf/wiki/API-Reference)** - Complete endpoint documentation
- ⚡ **[SSE Guide](https://github.com/lordraw77/OpenSecureConf/wiki/Server-Sent-Events)** - Real-time events
- 💾 **[Backup & Restore](https://github.com/lordraw77/OpenSecureConf/wiki/Backup-and-Restore)** - Data protection
- 📈 **[Monitoring](https://github.com/lordraw77/OpenSecureConf/wiki/Monitoring-and-Metrics)** - Prometheus & Grafana

### Interactive API Docs
- **Swagger UI**: `http://localhost:9000/docs`
- **ReDoc**: `http://localhost:9000/redoc`

***

## 🔗 Links

- **GitHub**: [lordraw77/OpenSecureConf](https://github.com/lordraw77/OpenSecureConf)
- **Docker Hub**: [lordraw/open-secureconfiguration](https://hub.docker.com/r/lordraw/open-secureconfiguration)
- **PyPI Client**: [opensecureconf-client](https://pypi.org/project/opensecureconf-client/)
- **Documentation**: [GitHub Wiki](https://github.com/lordraw77/OpenSecureConf/wiki)
- **Issues**: [Report Issues](https://github.com/lordraw77/OpenSecureConf/issues)

***

## 🤝 Contributing

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Setup

```bash
git clone https://github.com/lordraw77/OpenSecureConf.git
cd OpenSecureConf
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Run tests
pytest

# Run with hot reload
uvicorn main:app --reload --port 9000
```

***

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details

**Built with**: FastAPI, Uvicorn, Cryptography, SQLAlchemy, Prometheus Client, structlog, sse-starlette

**Version 3.0.0** | **Maintainer**: [lordraw77](https://github.com/lordraw77)

***

⭐ **Star this repo if you find it useful!** ⭐