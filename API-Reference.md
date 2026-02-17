# API Reference

Complete reference for all OpenSecureConf REST API endpoints.

## Base URL

```
http://localhost:9000
```

## Authentication

### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-API-Key` | Conditional | Server API key (if `OSC_API_KEY_REQUIRED=true`) |
| `X-User-Key` | Yes (for config ops) | User encryption key |

**Example:**
```bash
curl -H "X-API-Key: server-api-key" \
     -H "X-User-Key: user-encryption-key" \
     http://localhost:9000/configs
```

---

## Configuration Management

### Create Configuration

**POST** `/configs`

Create a new configuration entry.

**Request:**
```json
{
  "key": "database_url",
  "value": {
    "host": "localhost",
    "port": 5432,
    "database": "myapp"
  },
  "category": "database",
  "environment": "production"
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "key": "database_url",
  "category": "database",
  "environment": "production",
  "value": {
    "host": "localhost",
    "port": 5432,
    "database": "myapp"
  },
  "created_at": "2026-02-17T10:30:00.000000Z",
  "updated_at": "2026-02-17T10:30:00.000000Z"
}
```

**Status Codes:**
- `201` - Configuration created successfully
- `400` - Invalid request body
- `401` - Authentication failed
- `409` - Configuration key already exists
- `422` - Validation error

---

### Get Configuration

**GET** `/configs/{key}`

Retrieve a specific configuration by key.

**Query Parameters:**
- `environment` (optional) - Filter by environment
- `category` (optional) - Filter by category

**Example:**
```bash
GET /configs/database_url?environment=production
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "key": "database_url",
  "category": "database",
  "environment": "production",
  "value": {
    "host": "localhost",
    "port": 5432,
    "database": "myapp"
  },
  "created_at": "2026-02-17T10:30:00.000000Z",
  "updated_at": "2026-02-17T10:30:00.000000Z"
}
```

**Status Codes:**
- `200` - Configuration found
- `401` - Authentication failed
- `404` - Configuration not found

---

### List Configurations

**GET** `/configs`

List all configurations with optional filtering.

**Query Parameters:**
- `environment` (optional) - Filter by environment
- `category` (optional) - Filter by category
- `skip` (optional, default: 0) - Pagination offset
- `limit` (optional, default: 100) - Maximum results

**Example:**
```bash
GET /configs?environment=production&category=database&limit=50
```

**Response:** `200 OK`
```json
{
  "items": [
    {
      "id": 1,
      "key": "database_url",
      "category": "database",
      "environment": "production",
      "value": {...},
      "created_at": "...",
      "updated_at": "..."
    }
  ],
  "total": 1,
  "skip": 0,
  "limit": 100
}
```

---

### Update Configuration

**PUT** `/configs/{key}`

Update an existing configuration.

**Query Parameters:**
- `environment` (optional) - Environment to update

**Request:**
```json
{
  "value": {
    "host": "db.example.com",
    "port": 5432,
    "database": "myapp"
  },
  "category": "database"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "key": "database_url",
  "category": "database",
  "environment": "production",
  "value": {
    "host": "db.example.com",
    "port": 5432,
    "database": "myapp"
  },
  "created_at": "2026-02-17T10:30:00.000000Z",
  "updated_at": "2026-02-17T11:45:00.000000Z"
}
```

**Status Codes:**
- `200` - Configuration updated successfully
- `401` - Authentication failed
- `404` - Configuration not found
- `422` - Validation error

---

### Delete Configuration

**DELETE** `/configs/{key}`

Delete a configuration entry.

**Query Parameters:**
- `environment` (optional) - Environment to delete from

**Example:**
```bash
DELETE /configs/database_url?environment=production
```

**Response:** `200 OK`
```json
{
  "message": "Configuration deleted successfully",
  "key": "database_url",
  "environment": "production"
}
```

**Status Codes:**
- `200` - Configuration deleted successfully
- `401` - Authentication failed
- `404` - Configuration not found

---

## Statistics & Monitoring

### Get Statistics

**GET** `/stats`

Get configuration database statistics.

**Response:** `200 OK`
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

---

### Get Operations Statistics

**GET** `/stats/operations`

Get Prometheus metrics in JSON format.

**Response:** `200 OK`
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
    "GET_/configs/{key}_200": 475
  }
}
```

---

### Prometheus Metrics

**GET** `/metrics`

Get Prometheus metrics in standard format.

**Response:** `200 OK` (Content-Type: `text/plain; version=0.0.4`)
```
# HELP osc_http_requests_total Total HTTP requests
# TYPE osc_http_requests_total counter
osc_http_requests_total{method="GET",endpoint="/configs",status_code="200"} 150.0

# HELP osc_config_operations_total Configuration operations
# TYPE osc_config_operations_total counter
osc_config_operations_total{operation="create",status="success"} 50.0
```

---

## Cluster Operations

### Get Cluster Status

**GET** `/cluster/status`

Get cluster health and configuration.

**Response:** `200 OK`
```json
{
  "enabled": true,
  "mode": "replica",
  "node_id": "node-9000",
  "total_nodes": 3,
  "healthy_nodes": 3
}
```

---

### Get Cluster Distribution

**GET** `/cluster/distribution`

Get data distribution across cluster nodes.

**Response:** `200 OK`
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

---

### Cluster Health Check

**GET** `/cluster/health`

Lightweight health check for cluster nodes (no authentication required).

**Response:** `200 OK`
```json
{
  "status": "healthy",
  "node_id": "node-9000"
}
```

---

## Backup & Restore

### Create Backup

**POST** `/backup`

Create an encrypted backup of configurations.

**Headers:**
- `X-Backup-Password` - Password for backup encryption

**Query Parameters:**
- `category` (optional) - Backup specific category
- `environment` (optional) - Backup specific environment

**Response:** `200 OK`
```json
{
  "backup_data": "gAAAAA...base64-encoded-backup...",
  "total_keys": 150,
  "backup_timestamp": "2026-02-17T10:30:00.000000Z",
  "backup_id": "backup-1708167000"
}
```

**Save backup to file:**
```bash
curl -X POST "http://localhost:9000/backup?environment=production" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd-123" \
  | jq -r '.backup_data' > backup.txt
```

---

### Import Backup

**POST** `/import`

Restore configurations from a backup.

**Headers:**
- `X-Backup-Password` - Password used to create the backup

**Query Parameters:**
- `backup_data` (required) - Base64-encoded backup data
- `overwrite` (optional, default: false) - Overwrite existing configs

**Response:** `200 OK`
```json
{
  "message": "Import completed",
  "backup_id": "backup-1708167000",
  "backup_timestamp": "2026-02-17T10:30:00.000000Z",
  "total_in_backup": 150,
  "imported": 145,
  "skipped": 5,
  "failed": 0,
  "failed_keys": []
}
```

**Example:**
```bash
BACKUP_DATA=$(cat backup.txt)

curl -X POST "http://localhost:9000/import?backup_data=$BACKUP_DATA&overwrite=true" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd-123"
```

---

## Server-Sent Events (SSE)

### Subscribe to Events

**GET** `/sse/subscribe`

Subscribe to real-time configuration change events.

**Query Parameters:**
- `key` (optional) - Filter by specific key
- `environment` (optional) - Filter by environment
- `category` (optional) - Filter by category

**Response:** `200 OK` (Content-Type: `text/event-stream`)

```
event: connected
data: {"subscription_id":"abc-123","filters":{...}}

event: created
data: {"key":"database_url","environment":"production","category":"database",...}

event: updated
data: {"key":"api_key","environment":"staging","category":"api",...}

event: deleted
data: {"key":"old_config","environment":"production",...}
```

**Event Types:**
- `connected` - Initial connection confirmation
- `created` - New configuration created
- `updated` - Configuration updated
- `deleted` - Configuration deleted
- `sync` - Cluster synchronization event

**Example (curl):**
```bash
curl -N "http://localhost:9000/sse/subscribe?environment=production" \
  -H "X-API-Key: api-key"
```

**Example (JavaScript):**
```javascript
const eventSource = new EventSource(
  'http://localhost:9000/sse/subscribe?environment=production'
);

eventSource.addEventListener('updated', (event) => {
  const data = JSON.parse(event.data);
  console.log('Config updated:', data.key);
});
```

---

### Get SSE Statistics

**GET** `/sse/stats`

Get comprehensive SSE statistics.

**Response:** `200 OK`
```json
{
  "subscriptions": {
    "total_created": 150,
    "active": 12,
    "closed": 138,
    "wildcard": 3,
    "by_key": {"database": 5, "api_token": 2},
    "by_environment": {"production": 8, "staging": 4},
    "by_category": {"database": 5, "api": 7},
    "last_created_at": "2026-02-17T10:30:00Z"
  },
  "events": {
    "total_sent": 1523,
    "by_type": {
      "created": 234,
      "updated": 982,
      "deleted": 156,
      "sync": 151
    },
    "dropped_queue_full": 3,
    "last_sent_at": "2026-02-17T10:35:22Z"
  },
  "connection_health": {
    "keepalive_sent": 3421,
    "disconnections_detected": 138
  },
  "performance": {
    "average_subscription_duration_seconds": 245.67,
    "max_queue_size_reached": 100
  }
}
```

---

### Get Active Subscriptions

**GET** `/sse/subscriptions`

List all active SSE subscriptions with details.

**Response:** `200 OK`
```json
[
  {
    "subscription_id": "123e4567-e89b-12d3-a456-426614174000",
    "filters": {
      "key": "database",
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

---

## Health & Status

### Root Endpoint

**GET** `/`

API information and health check.

**Response:** `200 OK`
```json
{
  "name": "OpenSecureConf API",
  "version": "2.2.0",
  "description": "REST API for encrypted configuration management",
  "status": "operational",
  "cluster": {
    "enabled": true,
    "mode": "replica",
    "node_id": "node-9000",
    "healthy_nodes": 3,
    "total_nodes": 3
  }
}
```

---

### Health Check

**GET** `/health`

Simple health check (no authentication).

**Response:** `200 OK`
```json
{
  "status": "healthy"
}
```

---

### Readiness Check

**GET** `/ready`

Kubernetes readiness probe.

**Response:** `200 OK`
```json
{
  "ready": true
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "detail": "Error message describing what went wrong"
}
```

### Common Status Codes

| Code | Meaning |
|------|---------|
| `200` | OK - Request successful |
| `201` | Created - Resource created successfully |
| `400` | Bad Request - Invalid request data |
| `401` | Unauthorized - Authentication failed |
| `403` | Forbidden - Insufficient permissions |
| `404` | Not Found - Resource doesn't exist |
| `409` | Conflict - Resource already exists |
| `422` | Unprocessable Entity - Validation error |
| `500` | Internal Server Error - Server error |

### Example Error Response

```json
{
  "detail": "Configuration with key 'database_url' already exists in environment 'production'"
}
```

---

## Rate Limiting

Currently, OpenSecureConf does not implement rate limiting. Consider using a reverse proxy (Nginx, Traefik) for production rate limiting.

---

## API Versioning

Current version: **v2.2.0**

The API version is included in the root endpoint response. Breaking changes will increment the major version.

---

## Next Steps

- [Quick Start Guide](Quick-Start-Guide) - Try the API
- [Server-Sent Events](Server-Sent-Events) - Real-time notifications
- [Backup & Restore](Backup-and-Restore) - Data management
