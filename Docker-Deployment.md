# Docker Deployment

Complete guide for deploying OpenSecureConf with Docker and Docker Compose.

## Overview

OpenSecureConf provides official Docker images for easy deployment:

- **Image**: `lordraw/open-secureconfiguration`
- **Tags**: `latest`, `3.1.0`, `3.0.0`, `2.2.0`, `2.1.0`
- **Base**: `python:3.11-slim`
- **Size**: ~150MB compressed
- **Architectures**: `amd64`, `arm64`

## Quick Start

### Single Container

```bash
docker run -d \
  --name opensecureconf \
  -p 9000:9000 \
  -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

**Access**: `http://localhost:9000`

### With Environment Variables

```bash
docker run -d \
  --name opensecureconf \
  -p 9000:9000 \
  -e OSC_API_KEY_REQUIRED=true \
  -e OSC_API_KEY=your-secret-api-key \
  -e OSC_WORKERS=4 \
  -e OSC_LOG_LEVEL=INFO \
  -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

### With HTTPS

```bash
docker run -d \
  --name opensecureconf \
  -p 9443:9000 \
  -e OSC_HTTPS_ENABLED=true \
  -e OSC_SSL_CERTFILE=/app/certs/cert.pem \
  -e OSC_SSL_KEYFILE=/app/certs/key.pem \
  -v $(pwd)/cert.pem:/app/certs/cert.pem:ro \
  -v $(pwd)/key.pem:/app/certs/key.pem:ro \
  -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

---

## Docker Compose

### Basic Setup

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    container_name: opensecureconf
    restart: unless-stopped

    ports:
      - "9000:9000"

    environment:
      - OSC_HOST=0.0.0.0
      - OSC_HOST_PORT=9000
      - OSC_WORKERS=4
      - OSC_API_KEY_REQUIRED=true
      - OSC_API_KEY=${OSC_API_KEY}
      - OSC_LOG_LEVEL=INFO
      - OSC_LOG_FORMAT=json

    volumes:
      - opensecureconf-data:/app/data
      - opensecureconf-logs:/app/logs

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

volumes:
  opensecureconf-data:
  opensecureconf-logs:
```

**Start**:
```bash
# Create .env file
echo "OSC_API_KEY=$(openssl rand -hex 32)" > .env

# Start
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

### Production Setup

**docker-compose.production.yml**:
```yaml
version: '3.8'

services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:3.0.0  # Pin version
    container_name: opensecureconf-prod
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
      - OSC_API_KEY_FILE=/run/secrets/osc_api_key
      - OSC_MIN_USER_KEY_LENGTH=16

      # Cluster
      - OSC_CLUSTER_ENABLED=false

      # Logging
      - OSC_LOG_LEVEL=INFO
      - OSC_LOG_FORMAT=json
      - OSC_LOG_FILE=/app/logs/opensecureconf.log

      # Monitoring
      - prometheus_multiproc_dir=/dev/shm/prometheus_multiproc

      # CORS
      - CORS_ORIGINS=https://app.example.com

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
  opensecureconf-logs:
    driver: local

secrets:
  osc_api_key:
    file: ./secrets/osc_api_key.txt
```

### 3-Node Cluster

**docker-compose.cluster.yml**:
```yaml
version: '3.8'

services:
  node1:
    image: lordraw/open-secureconfiguration:latest
    container_name: opensecureconf-node1
    restart: unless-stopped

    ports:
      - "9001:9000"

    environment:
      - OSC_HOST=0.0.0.0
      - OSC_HOST_PORT=9000
      - OSC_WORKERS=4
      - OSC_API_KEY=${OSC_API_KEY}
      - OSC_API_KEY_REQUIRED=true

      # Cluster configuration
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_MODE=replica
      - OSC_CLUSTER_NODE_ID=node-9001
      - OSC_CLUSTER_NODES=node-9002:node2:9000,node-9003:node3:9000
      - OSC_CLUSTER_SYNC_INTERVAL=30

    volumes:
      - node1-data:/app/data

    networks:
      - opensecureconf-cluster

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  node2:
    image: lordraw/open-secureconfiguration:latest
    container_name: opensecureconf-node2
    restart: unless-stopped

    ports:
      - "9002:9000"

    environment:
      - OSC_HOST=0.0.0.0
      - OSC_HOST_PORT=9000
      - OSC_WORKERS=4
      - OSC_API_KEY=${OSC_API_KEY}
      - OSC_API_KEY_REQUIRED=true

      # Cluster configuration
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_MODE=replica
      - OSC_CLUSTER_NODE_ID=node-9002
      - OSC_CLUSTER_NODES=node-9001:node1:9000,node-9003:node3:9000
      - OSC_CLUSTER_SYNC_INTERVAL=30

    volumes:
      - node2-data:/app/data

    networks:
      - opensecureconf-cluster

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  node3:
    image: lordraw/open-secureconfiguration:latest
    container_name: opensecureconf-node3
    restart: unless-stopped

    ports:
      - "9003:9000"

    environment:
      - OSC_HOST=0.0.0.0
      - OSC_HOST_PORT=9000
      - OSC_WORKERS=4
      - OSC_API_KEY=${OSC_API_KEY}
      - OSC_API_KEY_REQUIRED=true

      # Cluster configuration
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_MODE=replica
      - OSC_CLUSTER_NODE_ID=node-9003
      - OSC_CLUSTER_NODES=node-9001:node1:9000,node-9002:node2:9000
      - OSC_CLUSTER_SYNC_INTERVAL=30

    volumes:
      - node3-data:/app/data

    networks:
      - opensecureconf-cluster

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Load balancer
  nginx:
    image: nginx:alpine
    container_name: opensecureconf-lb
    restart: unless-stopped

    ports:
      - "9000:80"

    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro

    networks:
      - opensecureconf-cluster

    depends_on:
      - node1
      - node2
      - node3

volumes:
  node1-data:
  node2-data:
  node3-data:

networks:
  opensecureconf-cluster:
    driver: bridge
```

**nginx.conf** (for load balancer):
```nginx
events {
    worker_connections 1024;
}

http {
    upstream opensecureconf_cluster {
        least_conn;
        server node1:9000 max_fails=3 fail_timeout=30s;
        server node2:9000 max_fails=3 fail_timeout=30s;
        server node3:9000 max_fails=3 fail_timeout=30s;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://opensecureconf_cluster;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        location /sse/ {
            proxy_pass http://opensecureconf_cluster;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_buffering off;
            chunked_transfer_encoding off;
            proxy_read_timeout 3600s;
        }
    }
}
```

**Start cluster**:
```bash
# Generate shared API key
echo "OSC_API_KEY=$(openssl rand -hex 32)" > .env

# Start cluster
docker-compose -f docker-compose.cluster.yml up -d

# Check cluster health
curl http://localhost:9000/cluster/status

# View all logs
docker-compose -f docker-compose.cluster.yml logs -f
```

---

## Complete Stack (Monitoring Included)

**docker-compose.full.yml**:
```yaml
version: '3.8'

services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    container_name: opensecureconf
    restart: unless-stopped
    ports:
      - "9000:9000"
    environment:
      - OSC_API_KEY=${OSC_API_KEY}
      - OSC_WORKERS=4
    volumes:
      - opensecureconf-data:/app/data
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD:-admin}
      - GF_INSTALL_PLUGINS=grafana-piechart-panel
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - monitoring
    depends_on:
      - prometheus

  # Optional: Log aggregation
  loki:
    image: grafana/loki:latest
    container_name: loki
    restart: unless-stopped
    ports:
      - "3100:3100"
    volumes:
      - loki-data:/loki
    networks:
      - monitoring

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    restart: unless-stopped
    volumes:
      - /var/log:/var/log:ro
      - ./promtail-config.yml:/etc/promtail/config.yml:ro
    command: -config.file=/etc/promtail/config.yml
    networks:
      - monitoring
    depends_on:
      - loki

volumes:
  opensecureconf-data:
  prometheus-data:
  grafana-data:
  loki-data:

networks:
  monitoring:
    driver: bridge
```

**prometheus.yml**:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'opensecureconf'
    static_configs:
      - targets: ['opensecureconf:9000']
    metrics_path: '/metrics'
```

**Start full stack**:
```bash
docker-compose -f docker-compose.full.yml up -d
```

**Access**:
- OpenSecureConf: `http://localhost:9000`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000` (admin/admin)

---

## Volume Management

### Data Persistence

**Named volumes** (recommended):
```yaml
volumes:
  opensecureconf-data:  # Docker manages location
```

**Bind mounts** (full control):
```yaml
volumes:
  - /var/lib/opensecureconf:/app/data
  - /var/log/opensecureconf:/app/logs
```

### Backup Volumes

```bash
# Backup volume
docker run --rm \
  -v opensecureconf-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/opensecureconf-backup.tar.gz /data

# Restore volume
docker run --rm \
  -v opensecureconf-data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/opensecureconf-backup.tar.gz -C /
```

### Inspect Volumes

```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect opensecureconf-data

# Show volume location
docker volume inspect opensecureconf-data --format '{{ .Mountpoint }}'
```

---

## Networking

### Default Bridge Network

```bash
docker run -d \
  --name opensecureconf \
  -p 9000:9000 \
  lordraw/open-secureconfiguration:latest
```

### Custom Network

```bash
# Create network
docker network create opensecureconf-net

# Run container on custom network
docker run -d \
  --name opensecureconf \
  --network opensecureconf-net \
  -p 9000:9000 \
  lordraw/open-secureconfiguration:latest
```

### Host Network (Performance)

```bash
# Use host network (no port mapping needed)
docker run -d \
  --name opensecureconf \
  --network host \
  -e OSC_HOST_PORT=9000 \
  lordraw/open-secureconfiguration:latest
```

**Access**: `http://localhost:9000`

---

## Security

### Run as Non-Root User

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    user: "1000:1000"  # UID:GID
    volumes:
      - opensecureconf-data:/app/data
```

### Read-Only Root Filesystem

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    read_only: true
    tmpfs:
      - /tmp
      - /dev/shm
    volumes:
      - opensecureconf-data:/app/data
```

### Docker Secrets

```yaml
version: '3.8'

services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    environment:
      - OSC_API_KEY_FILE=/run/secrets/api_key
    secrets:
      - api_key

secrets:
  api_key:
    file: ./api_key.txt  # File containing the secret
```

### Security Options

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # If binding to ports < 1024
```

---

## Resource Limits

### CPU & Memory Limits

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
        reservations:
          cpus: '2'
          memory: 4G
```

**Docker run**:
```bash
docker run -d \
  --name opensecureconf \
  --cpus="4" \
  --memory="8g" \
  --memory-reservation="4g" \
  lordraw/open-secureconfiguration:latest
```

### Restart Policies

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    restart: unless-stopped  # Options: no, always, on-failure, unless-stopped
```

---

## Logging

### JSON Logging Driver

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

### Syslog Driver

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    logging:
      driver: "syslog"
      options:
        syslog-address: "tcp://192.168.0.42:514"
        tag: "opensecureconf"
```

### Fluentd Driver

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

## Health Checks

### Built-in Health Check

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### Check Health Status

```bash
# Docker inspect
docker inspect --format='{{.State.Health.Status}}' opensecureconf

# Docker ps
docker ps --filter name=opensecureconf --format "table {{.Names}}	{{.Status}}"
```

---

## Troubleshooting

### View Logs

```bash
# Recent logs
docker logs opensecureconf

# Follow logs
docker logs -f opensecureconf

# Last 100 lines
docker logs --tail 100 opensecureconf

# With timestamps
docker logs -t opensecureconf
```

### Access Container Shell

```bash
# Bash shell
docker exec -it opensecureconf bash

# Check running processes
docker exec opensecureconf ps aux

# Check disk usage
docker exec opensecureconf df -h
```

### Debug Startup Issues

```bash
# Run in foreground (see output)
docker run --rm -it \
  -p 9000:9000 \
  lordraw/open-secureconfiguration:latest

# Override entrypoint
docker run --rm -it \
  --entrypoint bash \
  lordraw/open-secureconfiguration:latest
```

### Common Issues

#### Port Already in Use

```bash
# Find process using port 9000
lsof -i :9000
# or
netstat -tuln | grep 9000

# Use different port
docker run -d -p 9001:9000 ...
```

#### Permission Denied (Volumes)

```bash
# Fix volume permissions
docker run --rm \
  -v opensecureconf-data:/data \
  alpine chown -R 1000:1000 /data
```

#### Container Keeps Restarting

```bash
# Check logs
docker logs opensecureconf

# Disable auto-restart
docker update --restart=no opensecureconf

# Remove and recreate
docker rm -f opensecureconf
docker run -d ...
```

---

## Updates & Maintenance

### Update to Latest Version

```bash
# Pull latest image
docker pull lordraw/open-secureconfiguration:latest

# Stop and remove old container
docker stop opensecureconf
docker rm opensecureconf

# Start new container (data persists in volume)
docker run -d \
  --name opensecureconf \
  -p 9000:9000 \
  -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

### Docker Compose Update

```bash
# Pull latest images
docker-compose pull

# Recreate containers
docker-compose up -d
```

### Cleanup

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune -a

# Remove unused volumes (careful!)
docker volume prune

# Complete cleanup
docker system prune -a --volumes
```

---

## Performance Optimization

### Use SSD for Volumes

```yaml
volumes:
  opensecureconf-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /mnt/ssd/opensecureconf
```

### Tmpfs for Prometheus Multiprocess

```yaml
services:
  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    tmpfs:
      - /dev/shm:size=512M
    environment:
      - prometheus_multiproc_dir=/dev/shm/prometheus_multiproc
```

### Optimize Docker Daemon

**/etc/docker/daemon.json**:
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "live-restore": true
}
```

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Deploy OpenSecureConf

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Deploy to production
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /opt/opensecureconf
            docker-compose pull
            docker-compose up -d
            docker-compose logs --tail 50
```

### GitLab CI Example

```yaml
deploy:
  stage: deploy
  script:
    - docker-compose pull
    - docker-compose up -d
    - docker-compose ps
  only:
    - main
```

---

## References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Configuration Guide](Configuration)
- [Production Best Practices](Production-Best-Practices)
- [Monitoring & Metrics](Monitoring-and-Metrics)
