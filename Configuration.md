# Configuration Guide

OpenSecureConf is configured via environment variables. This guide covers all available configuration options.

## Core Configuration

### Server Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_HOST` | `0.0.0.0` | Server bind address |
| `OSC_HOST_PORT` | `9000` | Server port |
| `OSC_WORKERS` | `1` | Number of Uvicorn workers |

**Example:**
```bash
export OSC_HOST="0.0.0.0"
export OSC_HOST_PORT="9000"
export OSC_WORKERS="4"
```

### API Authentication

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_API_KEY_REQUIRED` | `false` | Enable API key authentication |
| `OSC_API_KEY` | `""` | Server API key |
| `OSC_MIN_USER_KEY_LENGTH` | `8` | Minimum user encryption key length |

**Example:**
```bash
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="super-secret-api-key-2024"
export OSC_MIN_USER_KEY_LENGTH="16"
```

**Security Note:** Always use `OSC_API_KEY_REQUIRED=true` in production.

### Database Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_DATABASE_PATH` | `./data/configurations.db` | SQLite database file path |
| `OSC_SALT_FILE_PATH` | `./data/encryption.salt` | Encryption salt file path |

**Example:**
```bash
export OSC_DATABASE_PATH="/var/lib/opensecureconf/configs.db"
export OSC_SALT_FILE_PATH="/var/lib/opensecureconf/encryption.salt"
```

### Encryption Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_PBKDF2_ITERATIONS` | `480000` | PBKDF2 iterations (OWASP 2023) |
| `OSC_ENCRYPTION_ALGORITHM` | `AES-256-GCM` | Encryption algorithm |

**Example:**
```bash
export OSC_PBKDF2_ITERATIONS="600000"  # Increase for more security
```

**Warning:** Changing iterations after data is encrypted will make data unreadable.

## Cluster Configuration

Enable clustering for high availability and load distribution.

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_CLUSTER_ENABLED` | `false` | Enable cluster mode |
| `OSC_CLUSTER_MODE` | `replica` | Cluster mode (only `replica` supported) |
| `OSC_CLUSTER_NODE_ID` | `node-{port}` | Unique node identifier |
| `OSC_CLUSTER_NODES` | `""` | Comma-separated list of cluster nodes |
| `OSC_CLUSTER_SYNC_INTERVAL` | `30` | Sync interval in seconds |
| `OSC_CLUSTER_HEALTH_CHECK_INTERVAL` | `10` | Health check interval in seconds |

### Cluster Example

**Node 1:**
```bash
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"
export OSC_CLUSTER_NODE_ID="node-9000"
export OSC_CLUSTER_NODES="node-9001:localhost:9001,node-9002:localhost:9002"
export OSC_CLUSTER_SYNC_INTERVAL="30"
export OSC_HOST_PORT="9000"
```

**Node 2:**
```bash
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"
export OSC_CLUSTER_NODE_ID="node-9001"
export OSC_CLUSTER_NODES="node-9000:localhost:9000,node-9002:localhost:9002"
export OSC_CLUSTER_SYNC_INTERVAL="30"
export OSC_HOST_PORT="9001"
```

**Node 3:**
```bash
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"
export OSC_CLUSTER_NODE_ID="node-9002"
export OSC_CLUSTER_NODES="node-9000:localhost:9000,node-9001:localhost:9001"
export OSC_CLUSTER_SYNC_INTERVAL="30"
export OSC_HOST_PORT="9002"
```

## Logging Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_LOG_LEVEL` | `INFO` | Log level (DEBUG, INFO, WARNING, ERROR, CRITICAL) |
| `OSC_LOG_FORMAT` | `json` | Log format (`json` or `console`) |
| `OSC_LOG_FILE` | `None` | Log file path (stdout if not set) |

**Example:**
```bash
export OSC_LOG_LEVEL="DEBUG"
export OSC_LOG_FORMAT="json"
export OSC_LOG_FILE="/var/log/opensecureconf/app.log"
```

### Log Levels

- **DEBUG**: Detailed diagnostic information
- **INFO**: General informational messages (recommended)
- **WARNING**: Warning messages for unusual conditions
- **ERROR**: Error messages for failures
- **CRITICAL**: Critical errors requiring immediate attention

## HTTPS Configuration

Enable HTTPS for secure communication.

| Variable | Default | Description |
|----------|---------|-------------|
| `OSC_HTTPS_ENABLED` | `false` | Enable HTTPS |
| `OSC_SSL_CERTFILE` | `None` | Path to SSL certificate file |
| `OSC_SSL_KEYFILE` | `None` | Path to SSL private key file |
| `OSC_SSL_KEYFILE_PASSWORD` | `None` | Password for SSL key (optional) |
| `OSC_SSL_CA_CERTS` | `None` | Path to CA certificates (optional) |

**Example:**
```bash
export OSC_HTTPS_ENABLED="true"
export OSC_SSL_CERTFILE="/etc/ssl/certs/opensecureconf.crt"
export OSC_SSL_KEYFILE="/etc/ssl/private/opensecureconf.key"
export OSC_SSL_KEYFILE_PASSWORD="key-password"
```

## CORS Configuration

Configure Cross-Origin Resource Sharing for web clients.

| Variable | Default | Description |
|----------|---------|-------------|
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |

**Example:**
```bash
# Allow all origins (development only)
export CORS_ORIGINS="*"

# Allow specific origins (production)
export CORS_ORIGINS="https://app.example.com,https://admin.example.com"
```

## Prometheus Metrics

| Variable | Default | Description |
|----------|---------|-------------|
| `prometheus_multiproc_dir` | `/tmp/prometheus_multiproc` | Directory for multiprocess metrics |

**Example:**
```bash
# Use tmpfs for better performance
export prometheus_multiproc_dir="/dev/shm/prometheus_multiproc"
```

**Note:** Required only when running with multiple workers (`OSC_WORKERS > 1`).

## SSE Configuration

Server-Sent Events configuration (hardcoded, no env vars currently).

- **Max Queue Size**: 100 events per subscription
- **Keepalive Interval**: 30 seconds

## Complete Production Example

```bash
#!/bin/bash

# Server Settings
export OSC_HOST="0.0.0.0"
export OSC_HOST_PORT="9000"
export OSC_WORKERS="4"

# API Authentication
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="$(openssl rand -base64 32)"
export OSC_MIN_USER_KEY_LENGTH="16"

# Database
export OSC_DATABASE_PATH="/var/lib/opensecureconf/configs.db"
export OSC_SALT_FILE_PATH="/var/lib/opensecureconf/encryption.salt"

# Logging
export OSC_LOG_LEVEL="INFO"
export OSC_LOG_FORMAT="json"
export OSC_LOG_FILE="/var/log/opensecureconf/app.log"

# HTTPS
export OSC_HTTPS_ENABLED="true"
export OSC_SSL_CERTFILE="/etc/ssl/certs/opensecureconf.crt"
export OSC_SSL_KEYFILE="/etc/ssl/private/opensecureconf.key"

# CORS
export CORS_ORIGINS="https://app.example.com"

# Cluster (3-node setup)
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"
export OSC_CLUSTER_NODE_ID="node-prod-01"
export OSC_CLUSTER_NODES="node-prod-02:10.0.1.2:9000,node-prod-03:10.0.1.3:9000"
export OSC_CLUSTER_SYNC_INTERVAL="30"

# Prometheus
export prometheus_multiproc_dir="/dev/shm/prometheus_multiproc"

# Start server
python main.py
```

## Environment File (.env)

You can use a `.env` file with python-dotenv:

```bash
# .env
OSC_HOST=0.0.0.0
OSC_HOST_PORT=9000
OSC_API_KEY_REQUIRED=true
OSC_API_KEY=your-secret-api-key
OSC_LOG_LEVEL=INFO
OSC_DATABASE_PATH=./data/configurations.db
```

Load with:
```python
from dotenv import load_dotenv
load_dotenv()
```

## Configuration Validation

On startup, OpenSecureConf validates configuration and reports issues:

```
🚀 OpenSecureConf API v3.1.0 Starting...
============================================================

✅ Configuration validated:
   - API Key: Enabled (length: 32)
   - Database: ./data/configurations.db
   - Encryption: PBKDF2 480000 iterations
   - Workers: 4
   - HTTPS: Enabled

🔗 Initializing cluster mode...
✅ Cluster started in REPLICA mode
   Node ID: node-9000
   Cluster nodes: 2

============================================================
✅ OpenSecureConf API Ready
   Host: 0.0.0.0:9000
   API Key Required: True
   Cluster Enabled: True
============================================================
```

## Next Steps

- [Quick Start Guide](Quick-Start-Guide)
- [HTTPS Configuration](HTTPS-Configuration)
- [Cluster Mode](Cluster-Mode)
- [Production Best Practices](Production-Best-Practices)
