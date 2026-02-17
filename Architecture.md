# Architecture

Internal architecture and design decisions of OpenSecureConf.

## System Overview

OpenSecureConf is a production-ready encrypted configuration management system built with:

- **FastAPI**: Modern async web framework
- **Uvicorn**: ASGI server with worker support
- **SQLAlchemy**: Database ORM with async support
- **Cryptography**: AES-256-GCM encryption
- **Prometheus**: Metrics collection
- **structlog**: Structured async logging
- **sse-starlette**: Server-Sent Events implementation

### High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Client Layer                      │
│  (HTTP/HTTPS Clients, Browser EventSource, Python) │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                  API Layer (FastAPI)                │
│  ┌────────────┬────────────┬─────────┬───────────┐ │
│  │ Config API │ Cluster API│ SSE API │Backup API │ │
│  └────────────┴────────────┴─────────┴───────────┘ │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                Business Logic Layer                 │
│  ┌──────────────┬──────────────┬────────────────┐  │
│  │ConfigManager │ClusterManager│  SSE Manager   │  │
│  └──────────────┴──────────────┴────────────────┘  │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              Encryption & Storage Layer             │
│  ┌────────────┬─────────────┬──────────────────┐   │
│  │  AES-GCM   │   PBKDF2    │  SQLite + Salt   │   │
│  └────────────┴─────────────┴──────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. main.py - Application Entry Point

**Purpose**: Initialize and start the FastAPI application.

**Key Functions**:
- Parse environment variables
- Initialize database
- Set up encryption
- Mount API routers
- Configure middleware (CORS, logging, metrics)
- Start Uvicorn server with workers

### 2. config_manager.py - Configuration Storage

**Purpose**: Manage configuration CRUD operations with encryption.

**Class**: `ConfigurationManager`

**Key Methods**:
- `create(key, value, category, environment)` - Encrypt + INSERT
- `read(key, environment)` - SELECT + Decrypt
- `update(key, value, category, environment)` - Encrypt + UPDATE
- `delete(key, environment)` - DELETE
- `list_all(category, environment, skip, limit)` - SELECT with filters

**Database Schema**:
```sql
CREATE TABLE configurations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    key TEXT NOT NULL,
    encrypted_value BLOB NOT NULL,
    category TEXT,
    environment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(key, environment)
);

CREATE INDEX idx_key ON configurations(key);
CREATE INDEX idx_environment ON configurations(environment);
CREATE INDEX idx_category ON configurations(category);
```

### 3. cluster_manager.py - Distributed Coordination

**Purpose**: Manage cluster synchronization and health monitoring.

**Class**: `ClusterManager`

**Cluster Modes**:
- **REPLICA**: Active-active replication (production)
- **FEDERATED**: Sharded storage (alpha)

**Background Tasks**:
- Sync task (every 30s)
- Health check task (every 10s)

### 4. sse_manager.py - Real-time Events

**Purpose**: Manage Server-Sent Events subscriptions and event distribution.

**Key Features**:
- Subscription management
- Event filtering
- Queue management (max 100 events)
- Statistics tracking

### 5. async_logger.py - Structured Logging

**Purpose**: Non-blocking structured logging with contextual information.

**Output Format**: JSON with timestamp, level, event, context

### 6. metrics.py - Prometheus Metrics

**Purpose**: Define and expose Prometheus metrics.

**Metrics Categories**:
- HTTP requests (counter, histogram)
- Config operations (counter)
- Cluster health (gauge)
- Encryption operations (counter)

---

## Data Flow

### Create Configuration

```
Client → POST /configs → Validate Auth → Encrypt Value → Store in DB → Broadcast to Cluster → SSE Event
```

### Read Configuration

```
Client → GET /configs/{key} → Validate Auth → Query DB → Decrypt Value → Return to Client
```

### Cluster Sync

```
Every 30s → Query Remote Nodes → Compare Keys → Fetch Missing → Store Locally
```

---

## Encryption Details

### User Configuration Encryption

**Algorithm**: AES-256-GCM (Galois/Counter Mode)

**Key Derivation**: PBKDF2-HMAC-SHA256 with 480,000 iterations

**Properties**:
- Authenticated encryption (prevents tampering)
- Random nonce per encryption (prevents replay)
- High iteration count (prevents brute force)
- 256-bit key (future-proof)

### Backup Encryption

**Algorithm**: Fernet (AES-128-CBC + HMAC-SHA256)

**Features**:
- Separate password (not user key)
- Unique salt per backup
- Portable (backup includes salt)

---

## Performance Considerations

### Async Operations

FastAPI provides high concurrency with low resource usage through async/await.

### Database Performance

**SQLite Optimizations**:
- WAL mode enabled
- Indexes on frequently queried columns
- Periodic VACUUM for maintenance

**Limitations**:
- Single-writer (writes serialized)
- File-based (disk I/O bound)
- No connection pooling

### Cluster Sync Performance

**Network Overhead**:
- HTTP requests to each node
- JSON serialization/deserialization
- Configurable sync interval

---

## Security Architecture

### Defense in Depth

1. **Network Layer**: Firewall, VPC
2. **Transport Layer**: TLS/HTTPS
3. **Application Layer**: API Key Auth
4. **Data Layer**: User Key Auth
5. **Storage Layer**: AES-256-GCM encryption
6. **OS Layer**: File permissions

### Attack Surface

**Exposed Endpoints**:
- `/health`, `/ready` - No auth (by design)
- All other endpoints - Require authentication

**Protected Resources**:
- Database file - OS permissions
- Encryption salt - OS permissions
- Config values - Encrypted at rest

---

## Scalability

### Horizontal Scaling

**Cluster Mode**:
- Add nodes to distribute load
- Active-active architecture
- Linear read scalability

**Limitations**:
- Eventual consistency model
- Sync overhead increases with nodes

### Vertical Scaling

**Resource Usage**:
- CPU: Low (I/O bound)
- Memory: Moderate
- Disk: I/O intensive
- Network: Moderate

---

## Future Enhancements

1. **PostgreSQL Support** - Shared database for better write performance
2. **Incremental Sync** - Only fetch changed keys
3. **Read Replicas** - Scale reads independently
4. **Caching Layer** - Redis for frequently accessed configs
5. **Audit Trail** - Track all changes with author
6. **RBAC** - Role-based access control

---

## References

- [Configuration Guide](Configuration)
- [API Reference](API-Reference)
- [Cluster Mode](Cluster-Mode)
- [Security Guide](Encryption-and-Security)
