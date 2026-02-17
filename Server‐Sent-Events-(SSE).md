# Server-Sent Events (SSE)

Real-time configuration change notifications using Server-Sent Events.

## Overview

OpenSecureConf provides real-time notifications of configuration changes through SSE (Server-Sent Events), allowing clients to react immediately to configuration updates without polling.

### Features

- **Real-time Updates**: Instant notifications of create/update/delete operations
- **Flexible Filtering**: Subscribe by key, environment, category, or combinations
- **Automatic Reconnection**: Clients auto-reconnect on connection loss
- **Keep-alive Messages**: Prevent connection timeouts
- **Efficient**: Single persistent connection, no polling overhead
- **Standard Protocol**: Works with EventSource API in browsers

## Quick Start

### Basic Subscription (JavaScript)

```javascript
// Subscribe to all configuration changes
const eventSource = new EventSource('http://localhost:9000/sse/subscribe');

eventSource.addEventListener('created', (event) => {
  const data = JSON.parse(event.data);
  console.log('New config created:', data.key, data.value);
});

eventSource.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Config updated:', data.key);
  // Reload configuration in your app
  reloadConfig(data.key, data.environment);
});

eventSource.addEventListener('deleted', (event) => {
  const data = JSON.parse(event.data);
  console.log('Config deleted:', data.key);
});
```

### Filtered Subscription

```javascript
// Subscribe only to production database changes
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?environment=production&category=database'
);

eventSource.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Production database config changed:', data.key);
  reloadDatabaseConnection();
});
```

## Event Types

### connected

Initial connection confirmation with subscription details.

```json
{
  "subscription_id": "123e4567-e89b-12d3-a456-426614174000",
  "filters": {
    "key": null,
    "environment": "production",
    "category": "database"
  },
  "server_time": "2026-02-17T10:30:00.000Z"
}
```

### created

New configuration created.

```json
{
  "key": "new_feature_flag",
  "environment": "production",
  "category": "features",
  "timestamp": "2026-02-17T10:30:15.000Z",
  "node_id": "node-9000",
  "data": {
    "enabled": true,
    "rollout_percentage": 10
  }
}
```

### updated

Existing configuration updated.

```json
{
  "key": "database_url",
  "environment": "production",
  "category": "database",
  "timestamp": "2026-02-17T10:35:22.000Z",
  "node_id": "node-9000",
  "data": {
    "host": "new-db-server.example.com",
    "port": 5432
  }
}
```

### deleted

Configuration deleted.

```json
{
  "key": "old_api_key",
  "environment": "staging",
  "category": "api",
  "timestamp": "2026-02-17T10:40:00.000Z",
  "node_id": "node-9000",
  "data": null
}
```

### sync

Cluster synchronization event (cluster mode only).

```json
{
  "key": "synced_config",
  "environment": "production",
  "category": "api",
  "timestamp": "2026-02-17T10:45:00.000Z",
  "node_id": "node-9001",
  "data": {...}
}
```

## Filtering

### Filter by Key

Subscribe to changes for a specific configuration key:

```javascript
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?key=database_url'
);
```

**Use Case:** Monitor critical single configuration.

### Filter by Environment

Subscribe to all changes in an environment:

```javascript
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?environment=production'
);
```

**Use Case:** Separate production monitoring from staging/dev.

### Filter by Category

Subscribe to changes in a category:

```javascript
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?category=database'
);
```

**Use Case:** Monitor all database-related configurations.

### Combined Filters

Combine multiple filters for precise subscriptions:

```javascript
// Production database changes only
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?environment=production&category=database'
);

// Specific key in specific environment
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?key=api_key&environment=production'
);
```

### Wildcard Subscription

Subscribe to all events (no filters):

```javascript
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe'
);
```

**Warning:** High traffic on busy systems.

## Client Implementations

### JavaScript/Browser

```javascript
const eventSource = new EventSource('http://localhost:9000/sse/subscribe');

// Handle all event types
eventSource.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Event received:', data);
};

// Handle specific event types
eventSource.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  handleConfigUpdate(data);
});

// Handle connection events
eventSource.onopen = () => {
  console.log('SSE connection opened');
};

eventSource.onerror = (error) => {
  console.error('SSE error:', error);
  // Browser automatically reconnects
};

// Close connection when done
eventSource.close();
```

### Python

```python
import sseclient
import requests
import json

url = 'http://localhost:9000/sse/subscribe?environment=production'
headers = {'X-API-Key': 'your-api-key'}

response = requests.get(url, headers=headers, stream=True)
client = sseclient.SSEClient(response)

for event in client.events():
    if event.event == 'updated':
        data = json.loads(event.data)
        print(f"Config updated: {data['key']}")
        reload_config(data['key'])
```

### Node.js

```javascript
const EventSource = require('eventsource');

const es = new EventSource('http://localhost:9000/sse/subscribe');

es.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Config updated:', data.key);
});

es.addEventListener('error', (error) => {
  console.error('SSE error:', error);
});
```

### curl

```bash
# Stream events to terminal
curl -N http://localhost:9000/sse/subscribe?environment=production \
  -H "X-API-Key: your-api-key"

# Output:
# event: connected
# data: {"subscription_id":"..."}
#
# event: updated
# data: {"key":"database_url",...}
```

## Connection Management

### Keep-alive

Server sends keep-alive messages every 30 seconds to prevent timeouts:

```
: keep-alive 2026-02-17T10:30:00.000Z
```

(SSE comments, ignored by clients)

### Automatic Reconnection

Most SSE clients automatically reconnect on connection loss:

```javascript
// Browser EventSource automatically reconnects
const es = new EventSource('http://localhost:9000/sse/subscribe');

// Manual reconnection logic
es.onerror = (error) => {
  console.log('Connection lost, reconnecting...');
  // Browser handles reconnection automatically
};
```

### Manual Close

```javascript
// Close connection when no longer needed
eventSource.close();
```

## Use Cases

### 1. Dynamic Feature Flags

```javascript
// Subscribe to feature flag changes
const es = new EventSource(
  'http://localhost:9000/sse/subscribe?category=features&environment=production'
);

es.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  if (data.key === 'new_ui_enabled') {
    if (data.data.enabled) {
      enableNewUI();
    } else {
      disableNewUI();
    }
  }
});
```

### 2. Database Connection Pool Updates

```javascript
// Monitor database configuration
const es = new EventSource(
  'http://localhost:9000/sse/subscribe?key=database_url&environment=production'
);

es.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Database config changed, reconnecting pool...');
  reconnectDatabasePool(data.data);
});
```

### 3. Real-time Configuration Dashboard

```javascript
// Build live dashboard of all configuration changes
const es = new EventSource('http://localhost:9000/sse/subscribe');

es.addEventListener('created', (event) => {
  const data = JSON.parse(event.data);
  addToActivityLog('Created', data);
  updateStats();
});

es.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  addToActivityLog('Updated', data);
  highlightChangedConfig(data.key);
});

es.addEventListener('deleted', (event) => {
  const data = JSON.parse(event.data);
  addToActivityLog('Deleted', data);
  removeFromUI(data.key);
});
```

### 4. Microservice Configuration Sync

```python
# Python microservice subscribing to config changes
import sseclient
import requests
import json

class ConfigWatcher:
    def __init__(self, service_name):
        self.service_name = service_name
        self.config = {}

    def watch(self):
        url = f'http://config-server:9000/sse/subscribe?category={self.service_name}'
        response = requests.get(url, stream=True)
        client = sseclient.SSEClient(response)

        for event in client.events():
            if event.event in ['created', 'updated']:
                data = json.loads(event.data)
                print(f"Config changed: {data['key']}")
                self.reload_config(data['key'], data['data'])

    def reload_config(self, key, value):
        self.config[key] = value
        # Apply new configuration
        apply_config(key, value)

# Usage
watcher = ConfigWatcher('payment-service')
watcher.watch()
```

## Monitoring SSE

### Get SSE Statistics

```bash
curl http://localhost:9000/sse/stats \
  -H "X-API-Key: your-api-key"
```

**Response:**
```json
{
  "subscriptions": {
    "total_created": 150,
    "active": 12,
    "closed": 138,
    "wildcard": 3,
    "by_key": {"database_url": 5, "api_key": 2},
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

### Get Active Subscriptions

```bash
curl http://localhost:9000/sse/subscriptions \
  -H "X-API-Key: your-api-key"
```

**Response:**
```json
[
  {
    "subscription_id": "123e4567-...",
    "filters": {
      "key": "database_url",
      "environment": "production",
      "category": null
    },
    "created_at": "2026-02-17T10:30:00Z",
    "duration_seconds": 125.45,
    "queue_size": 0,
    "queue_max_size": 100
  }
]
```

## Performance & Limits

### Connection Limits

- **Max Queue Size**: 100 events per subscription
- **Queue Overflow**: Oldest events dropped if queue full
- **Keep-alive Interval**: 30 seconds

### Scaling Considerations

**Per-Node Limits:**
- Recommended: < 1000 concurrent SSE connections per node
- Memory: ~1-2 MB per active connection
- CPU: Minimal (async I/O)

**Load Balancing:**
- SSE connections are sticky (persistent)
- Use IP hash or session affinity in load balancer
- Don't use round-robin (breaks persistent connections)

### Network Requirements

- **Bandwidth**: ~100 bytes per event
- **Latency**: Event delivery < 100ms typically
- **Firewall**: Allow long-lived HTTP connections

## Troubleshooting

### Connection Immediately Closes

**Cause:** Proxy/load balancer closing connection

**Fix:** Configure proxy timeouts
```nginx
# Nginx
proxy_read_timeout 3600s;
proxy_buffering off;
```

### Missing Events

**Cause:** Queue overflow

**Check:** 
```bash
curl http://localhost:9000/sse/stats | jq '.events.dropped_queue_full'
```

**Fix:**
- Use more specific filters (reduce event volume)
- Process events faster on client
- Increase queue size (code modification required)

### High Memory Usage

**Cause:** Too many active subscriptions

**Check:**
```bash
curl http://localhost:9000/sse/stats | jq '.subscriptions.active'
```

**Fix:**
- Close unused connections
- Use shared subscriptions (one per service, not per instance)
- Scale horizontally (add nodes)

## Best Practices

1. **Use Specific Filters**: Reduce unnecessary events
2. **Handle Reconnection**: Implement exponential backoff
3. **Process Events Quickly**: Don't block event handler
4. **Close Unused Connections**: Clean up on app shutdown
5. **Monitor Queue Depth**: Alert on dropped events
6. **Use Connection Pooling**: Reuse connections when possible

## Security

- **Authentication**: SSE endpoint respects `X-API-Key` header
- **No User Key Required**: SSE doesn't expose config values
- **Events Include Data**: Config values sent in events (plan accordingly)
- **HTTPS Recommended**: Encrypt SSE traffic in production

## References

- [MDN: Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [HTML5 SSE Specification](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [API Reference: SSE Endpoints](API-Reference#server-sent-events-sse)
