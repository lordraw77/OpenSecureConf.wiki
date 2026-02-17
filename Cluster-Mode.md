# Cluster Mode

Deploy OpenSecureConf in a clustered configuration for high availability and load distribution.

## Overview

Cluster mode enables multiple OpenSecureConf nodes to work together as a single distributed system.

### Features

- **Active-Active Replication**: All nodes store all configurations
- **Automatic Synchronization**: Background sync every 30 seconds (configurable)
- **Health Monitoring**: Automatic detection of unhealthy nodes
- **Encryption Salt Sync**: Automatic salt distribution on startup
- **Load Distribution**: Distribute read/write operations across nodes
- **High Availability**: Service continues if nodes fail

### Cluster Mode: REPLICA

Currently, only **REPLICA** mode is supported:

- All nodes store complete copies of all configurations
- Write operations broadcast to all healthy nodes
- Background sync ensures eventual consistency
- Best for high availability and read scalability

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Node 1    │────▶│   Node 2    │────▶│   Node 3    │
│  (9000)     │◀────│  (9001)     │◀────│  (9002)     │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       └───────────────────┴───────────────────┘
              Shared Encryption Salt
           (synchronized on startup)
```

### Data Flow

1. **Write Operation (Create/Update/Delete)**
   ```
   Client → Node 1 → Broadcasts to Node 2 & Node 3
   ```

2. **Background Sync**
   ```
   Every 30s: Each node pulls data from all other nodes
   ```

3. **Read Operation**
   ```
   Client → Any Node (local read, no cross-node communication)
   ```

## Configuration

### Node 1 Configuration

```bash
# Enable cluster
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"

# Unique node identifier
export OSC_CLUSTER_NODE_ID="node-9000"

# List of OTHER nodes (comma-separated)
export OSC_CLUSTER_NODES="node-9001:localhost:9001,node-9002:localhost:9002"

# Sync intervals (seconds)
export OSC_CLUSTER_SYNC_INTERVAL="30"
export OSC_CLUSTER_HEALTH_CHECK_INTERVAL="10"

# Server configuration
export OSC_HOST="0.0.0.0"
export OSC_HOST_PORT="9000"

# Shared API key for inter-node communication
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="shared-cluster-secret"

# Start node
python main.py
```

### Node 2 Configuration

```bash
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"
export OSC_CLUSTER_NODE_ID="node-9001"
export OSC_CLUSTER_NODES="node-9000:localhost:9000,node-9002:localhost:9002"
export OSC_CLUSTER_SYNC_INTERVAL="30"
export OSC_HOST_PORT="9001"
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="shared-cluster-secret"

python main.py
```

### Node 3 Configuration

```bash
export OSC_CLUSTER_ENABLED="true"
export OSC_CLUSTER_MODE="replica"
export OSC_CLUSTER_NODE_ID="node-9002"
export OSC_CLUSTER_NODES="node-9000:localhost:9000,node-9001:localhost:9001"
export OSC_CLUSTER_SYNC_INTERVAL="30"
export OSC_HOST_PORT="9002"
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="shared-cluster-secret"

python main.py
```

## Encryption Salt Synchronization

### Automatic Salt Bootstrap

On cluster startup, nodes automatically synchronize encryption salt:

**Logic:**
1. **If this node has salt** → Distribute to other nodes
2. **If no node has salt** → First node (alphabetically) generates it
3. **If other nodes have salt** → Download from them

**Startup Output:**
```
🔐 Synchronizing encryption salt...
 ✅ Salt synchronized across cluster
```

### Manual Salt Distribution

If automatic sync fails, manually copy salt file:

```bash
# From Node 1 to Node 2
scp /var/lib/opensecureconf/encryption.salt \
    node2:/var/lib/opensecureconf/encryption.salt
```

**Critical:** All nodes MUST use the same encryption salt.

## Cluster Operations

### Check Cluster Status

```bash
curl http://localhost:9000/cluster/status \
  -H "X-API-Key: shared-cluster-secret"
```

**Response:**
```json
{
  "enabled": true,
  "mode": "replica",
  "node_id": "node-9000",
  "total_nodes": 3,
  "healthy_nodes": 3
}
```

### Check Data Distribution

```bash
curl http://localhost:9000/cluster/distribution \
  -H "X-API-Key: shared-cluster-secret"
```

**Response:**
```json
{
  "cluster_mode": "replica",
  "is_replica": true,
  "all_nodes_synced": true,
  "nodes_distribution": [
    {
      "node_id": "node-9000",
      "is_local": true,
      "is_healthy": true,
      "keys_count": 150
    },
    {
      "node_id": "node-9001",
      "is_local": false,
      "is_healthy": true,
      "keys_count": 150
    },
    {
      "node_id": "node-9002",
      "is_local": false,
      "is_healthy": true,
      "keys_count": 150
    }
  ]
}
```

**all_nodes_synced: true** = All nodes have same number of configurations.

## Load Balancing

Use a load balancer to distribute requests across cluster nodes:

### Nginx Configuration

```nginx
upstream opensecureconf_cluster {
    least_conn;  # Use least connections algorithm

    server localhost:9000 max_fails=3 fail_timeout=30s;
    server localhost:9001 max_fails=3 fail_timeout=30s;
    server localhost:9002 max_fails=3 fail_timeout=30s;
}

server {
    listen 80;
    server_name config.example.com;

    location / {
        proxy_pass http://opensecureconf_cluster;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /sse/ {
        proxy_pass http://opensecureconf_cluster;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;  # Important for SSE
        chunked_transfer_encoding off;
    }
}
```

### HAProxy Configuration

```haproxy
frontend opensecureconf_frontend
    bind *:80
    default_backend opensecureconf_nodes

backend opensecureconf_nodes
    balance leastconn
    option httpchk GET /health
    server node1 localhost:9000 check inter 10s fall 3 rise 2
    server node2 localhost:9001 check inter 10s fall 3 rise 2
    server node3 localhost:9002 check inter 10s fall 3 rise 2
```

## Monitoring Cluster Health

### Prometheus Metrics

```promql
# Cluster size
osc_cluster_nodes_total

# Healthy nodes
osc_cluster_nodes_healthy

# Cluster health percentage
(osc_cluster_nodes_healthy / osc_cluster_nodes_total) * 100

# Sync duration
osc_cluster_sync_duration_seconds
```

### Alert Rules

```yaml
groups:
  - name: opensecureconf_cluster
    rules:
      - alert: ClusterNodeDown
        expr: osc_cluster_nodes_healthy < osc_cluster_nodes_total
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Cluster node unavailable"
          description: "{{ $value }} nodes healthy out of {{ $labels.total }}"

      - alert: ClusterMajorityDown
        expr: osc_cluster_nodes_healthy < (osc_cluster_nodes_total / 2)
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Cluster majority unavailable"
          description: "Less than half of cluster nodes are healthy"
```

## Failure Scenarios

### Single Node Failure

**Impact:** Minimal
- Remaining nodes continue serving requests
- Load balancer redirects traffic to healthy nodes
- Write operations continue (broadcast to healthy nodes only)
- Background sync continues when node recovers

**Recovery:**
1. Fix failed node
2. Restart node
3. Automatic sync catches up data
4. Node rejoins cluster

### Multiple Node Failure

**Impact:** Depends on quorum
- If majority healthy: Service continues
- If majority down: Service degraded but functional
- Last node standing: Still serves requests (no quorum requirement)

**REPLICA Mode:** No quorum requirement. Even single node can operate.

### Network Partition (Split Brain)

**Scenario:** Cluster splits into isolated groups

**Impact:**
- Each partition continues accepting writes
- Data divergence occurs
- Manual intervention required after network heals

**Mitigation:**
- Monitor `all_nodes_synced` metric
- Alert on synchronization failures
- Use dedicated cluster network (not public internet)

**Recovery:**
1. Identify canonical source node
2. Take backup from canonical node
3. Restore to other nodes
4. Restart cluster

### Complete Cluster Failure

**Recovery:**
1. Restore one node from backup
2. Start first node
3. Start other nodes (they will sync from first)

## Best Practices

### Cluster Size

**Recommended:** 3 or 5 nodes
- **3 nodes**: Good balance (survives 1 failure)
- **5 nodes**: Higher availability (survives 2 failures)
- **Odd numbers**: Easier quorum decisions (if implementing quorum in future)

### Network Design

1. **Private Network**: Use private network for inter-node communication
2. **Low Latency**: Keep latency < 10ms between nodes
3. **Reliable Network**: Use redundant network paths
4. **Firewall Rules**: Restrict inter-node ports

### Deployment Strategy

**Rolling Updates:**
```bash
# Update Node 1
systemctl stop opensecureconf-node1
# Deploy new version
systemctl start opensecureconf-node1
# Wait for sync
sleep 60

# Update Node 2
systemctl stop opensecureconf-node2
# Deploy new version
systemctl start opensecureconf-node2
sleep 60

# Update Node 3
systemctl stop opensecureconf-node3
# Deploy new version
systemctl start opensecureconf-node3
```

### Data Consistency

- **Eventual Consistency**: Cluster uses eventual consistency model
- **Sync Delay**: Maximum 30 seconds (default `OSC_CLUSTER_SYNC_INTERVAL`)
- **Read-After-Write**: No guarantee of immediate consistency across nodes

**If strict consistency needed:**
- Direct clients to single node for related operations
- Use external coordination (Consul, etcd)

## Troubleshooting

### Nodes Not Synchronizing

**Check:**
1. Network connectivity between nodes
2. API key matches on all nodes
3. Encryption salt matches on all nodes
4. Check `/cluster/distribution` endpoint

**Fix:**
```bash
# Check network
ping node2-hostname

# Check API access
curl http://node2:9001/cluster/health \
  -H "X-API-Key: shared-cluster-secret"

# Check salt files match
md5sum /var/lib/opensecureconf/encryption.salt  # On all nodes
```

### Data Count Mismatch

**Symptoms:** `all_nodes_synced: false`

**Causes:**
- Sync failures
- Network issues
- Different encryption salts

**Fix:**
```bash
# 1. Identify node with most data
curl http://node1:9000/stats | jq '.total_keys'
curl http://node2:9001/stats | jq '.total_keys'
curl http://node3:9002/stats | jq '.total_keys'

# 2. Backup canonical node
curl -X POST http://canonical-node:9000/backup \
  -H "X-Backup-Password: recovery-pwd" > recovery-backup.json

# 3. Restore to other nodes
for port in 9001 9002; do
  curl -X POST "http://localhost:$port/import?backup_data=..." \
    -H "X-Backup-Password: recovery-pwd"
done
```

### High Sync Latency

**Check:**
```bash
# Prometheus metrics
curl http://localhost:9000/metrics | grep osc_cluster_sync_duration
```

**Causes:**
- Large number of configurations
- Slow network
- High node load

**Fix:**
- Increase `OSC_CLUSTER_SYNC_INTERVAL`
- Optimize network
- Add more resources to nodes

## Docker Compose Cluster Example

```yaml
version: '3.8'

services:
  node1:
    image: opensecureconf/api:latest
    ports:
      - "9000:9000"
    environment:
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_NODE_ID=node-9000
      - OSC_CLUSTER_NODES=node-9001:node2:9000,node-9002:node3:9000
      - OSC_API_KEY=shared-secret
      - OSC_HOST_PORT=9000
    volumes:
      - ./data/node1:/app/data

  node2:
    image: opensecureconf/api:latest
    ports:
      - "9001:9000"
    environment:
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_NODE_ID=node-9001
      - OSC_CLUSTER_NODES=node-9000:node1:9000,node-9002:node3:9000
      - OSC_API_KEY=shared-secret
      - OSC_HOST_PORT=9000
    volumes:
      - ./data/node2:/app/data

  node3:
    image: opensecureconf/api:latest
    ports:
      - "9002:9000"
    environment:
      - OSC_CLUSTER_ENABLED=true
      - OSC_CLUSTER_NODE_ID=node-9002
      - OSC_CLUSTER_NODES=node-9000:node1:9000,node-9001:node2:9000
      - OSC_API_KEY=shared-secret
      - OSC_HOST_PORT=9000
    volumes:
      - ./data/node3:/app/data
```

Start cluster:
```bash
docker-compose up -d
```

## References

- [Configuration Guide](Configuration#cluster-configuration)
- [Monitoring & Metrics](Monitoring-and-Metrics)
- [Production Best Practices](Production-Best-Practices)
