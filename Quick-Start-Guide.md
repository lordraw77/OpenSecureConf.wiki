# Quick Start Guide

This guide will help you get started with OpenSecureConf in 5 minutes.

## Step 1: Start the Server

```bash
# Set environment variables
export OSC_API_KEY="my-secret-api-key"
export OSC_API_KEY_REQUIRED="true"

# Start the server
python main.py
```

The server will start on `http://localhost:9000` by default.

## Step 2: Create Your First Configuration

```bash
curl -X POST http://localhost:9000/configs \
  -H "Content-Type: application/json" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password" \
  -d '{
    "key": "database_url",
    "value": {
      "host": "localhost",
      "port": 5432,
      "database": "myapp",
      "username": "admin"
    },
    "category": "database",
    "environment": "production"
  }'
```

**Response:**
```json
{
  "id": 1,
  "key": "database_url",
  "category": "database",
  "environment": "production",
  "value": {
    "host": "localhost",
    "port": 5432,
    "database": "myapp",
    "username": "admin"
  },
  "created_at": "2026-02-17T10:30:00.000000Z",
  "updated_at": "2026-02-17T10:30:00.000000Z"
}
```

## Step 3: Retrieve a Configuration

```bash
curl -X GET "http://localhost:9000/configs/database_url?environment=production" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password"
```

## Step 4: Update a Configuration

```bash
curl -X PUT "http://localhost:9000/configs/database_url?environment=production" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password" \
  -d '{
    "value": {
      "host": "db.example.com",
      "port": 5432,
      "database": "myapp",
      "username": "admin"
    },
    "category": "database"
  }'
```

## Step 5: List All Configurations

```bash
# List all configurations
curl -X GET "http://localhost:9000/configs" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password"

# Filter by environment
curl -X GET "http://localhost:9000/configs?environment=production" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password"

# Filter by category
curl -X GET "http://localhost:9000/configs?category=database" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password"
```

## Step 6: Subscribe to Real-time Updates (SSE)

```bash
# Subscribe to all production changes
curl -N "http://localhost:9000/sse/subscribe?environment=production" \
  -H "X-API-Key: my-secret-api-key"

# Output (streaming):
event: connected
data: {"subscription_id":"abc-123","filters":{...}}

event: updated
data: {"key":"database_url","environment":"production",...}
```

## Step 7: Create a Backup

```bash
curl -X POST "http://localhost:9000/backup?environment=production" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password" \
  -H "X-Backup-Password: backup-password-123" \
  > backup.json
```

## Step 8: View Statistics

```bash
# Configuration statistics
curl -X GET "http://localhost:9000/stats" \
  -H "X-API-Key: my-secret-api-key" \
  -H "X-User-Key: my-encryption-password"

# Operations statistics
curl -X GET "http://localhost:9000/stats/operations" \
  -H "X-API-Key: my-secret-api-key"
```

## Step 9: Check Prometheus Metrics

```bash
curl http://localhost:9000/metrics
```

## Authentication Headers

OpenSecureConf uses two types of authentication:

### 1. X-API-Key (Optional)
Server-level authentication. Required if `OSC_API_KEY_REQUIRED=true`.

```bash
-H "X-API-Key: your-server-api-key"
```

### 2. X-User-Key (Always Required for Config Operations)
User-level encryption key. Used to encrypt/decrypt configuration values.

```bash
-H "X-User-Key: your-encryption-password"
```

**Important:** Different users can use different encryption keys for multi-tenant scenarios.

## Common Patterns

### Create Multiple Environments

```bash
# Production
curl -X POST http://localhost:9000/configs \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -d '{"key":"api_url","value":"https://api.prod.com","environment":"production"}'

# Staging
curl -X POST http://localhost:9000/configs \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -d '{"key":"api_url","value":"https://api.staging.com","environment":"staging"}'

# Development
curl -X POST http://localhost:9000/configs \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -d '{"key":"api_url","value":"http://localhost:8000","environment":"development"}'
```

### Organize by Category

```bash
# Database configs
curl -X POST ... -d '{"key":"db_host","value":"...","category":"database","environment":"production"}'

# API configs
curl -X POST ... -d '{"key":"api_key","value":"...","category":"api","environment":"production"}'

# Feature flags
curl -X POST ... -d '{"key":"new_feature","value":true,"category":"features","environment":"production"}'
```

## Next Steps

- [API Reference](API-Reference) - Complete API documentation
- [Configuration](Configuration) - Environment variables
- [Cluster Mode](Cluster-Mode) - High availability setup
- [Monitoring & Metrics](Monitoring-and-Metrics) - Prometheus integration
