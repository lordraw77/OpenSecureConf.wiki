# Encryption & Security

OpenSecureConf implements multiple layers of security to protect your configuration data.

## Encryption Overview

### Multi-Layer Encryption

1. **User-Level Encryption** (X-User-Key)
   - Each user can have their own encryption key
   - AES-256-GCM encryption
   - PBKDF2 key derivation (480,000 iterations)
   - Configuration values encrypted at rest

2. **Backup Encryption** (X-Backup-Password)
   - Separate password for backup files
   - PBKDF2 with 480,000 iterations
   - Fernet encryption (AES-128-CBC + HMAC)

3. **Optional API Key** (X-API-Key)
   - Server-level authentication
   - Protects API endpoints
   - Configurable per environment

## Encryption Implementation

### User Configuration Encryption

**Algorithm:** AES-256-GCM with PBKDF2 key derivation

**Key Derivation:**
```
User Key (password) → PBKDF2-HMAC-SHA256 (480,000 iterations) → Encryption Key
```

**Features:**
- **GCM Mode**: Authenticated encryption (prevents tampering)
- **Unique Salt**: 64-byte salt stored in `encryption.salt`
- **Random Nonce**: Per-encryption nonce (prevents replay attacks)
- **HMAC Authentication**: Integrity verification

**Example:**
```python
# Simplified encryption flow
user_key = "my-encryption-password"
salt = load_salt_from_file()  # 64 bytes
derived_key = PBKDF2(user_key, salt, iterations=480000)
cipher = AES_GCM(derived_key)
encrypted_data = cipher.encrypt(json_value)
```

### Backup Encryption

**Algorithm:** Fernet (AES-128-CBC + HMAC-SHA256)

**Key Derivation:**
```
Backup Password → PBKDF2-HMAC-SHA256 (480,000 iterations) → Fernet Key
```

**Features:**
- **Separate Salt**: Each backup has unique 32-byte salt
- **Time-stamped**: Fernet includes timestamp
- **Portable**: Backups can be restored on any instance

**Backup Structure:**
```
[32-byte salt][Fernet-encrypted backup data]
```

## Security Features

### 1. Encryption at Rest

All configuration values are encrypted in the SQLite database:

```sql
-- Database schema
CREATE TABLE configurations (
    id INTEGER PRIMARY KEY,
    key TEXT NOT NULL,
    encrypted_value BLOB NOT NULL,  -- AES-256-GCM encrypted
    category TEXT,
    environment TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### 2. Authentication Layers

#### API Key Authentication (Optional)

Server-level authentication protecting all endpoints:

```bash
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="your-secret-api-key"
```

**Recommended:** Use 32+ character random keys:
```bash
export OSC_API_KEY="$(openssl rand -base64 32)"
```

#### User Key Authentication (Always Required)

User-level encryption key for configuration operations:

```bash
curl -H "X-User-Key: my-encryption-password" \
     http://localhost:9000/configs/database_url
```

**Key Requirements:**
- Minimum length: 8 characters (configurable with `OSC_MIN_USER_KEY_LENGTH`)
- Recommended: 16+ characters
- Strong passwords: Mix of letters, numbers, symbols

### 3. Multi-Tenant Support

Different users can use different encryption keys:

```bash
# User A (development team)
curl -H "X-User-Key: dev-team-key-2024" ...

# User B (operations team)
curl -H "X-User-Key: ops-team-key-2024" ...
```

**Note:** Users with different keys cannot decrypt each other's data.

### 4. Cluster Security

#### Salt Synchronization

In cluster mode, encryption salt is automatically synchronized:

```
Node 1 generates salt → Distributes to Node 2 & Node 3
```

**Critical:** All cluster nodes must use the same encryption salt.

#### Secure Inter-Node Communication

```bash
export OSC_API_KEY="cluster-shared-secret"
export OSC_API_KEY_REQUIRED="true"
```

All cluster sync operations use API key authentication.

## Security Best Practices

### Production Deployment

1. **Always Enable API Key Authentication**
```bash
export OSC_API_KEY_REQUIRED="true"
export OSC_API_KEY="$(openssl rand -base64 32)"
```

2. **Use HTTPS in Production**
```bash
export OSC_HTTPS_ENABLED="true"
export OSC_SSL_CERTFILE="/path/to/cert.pem"
export OSC_SSL_KEYFILE="/path/to/key.pem"
```

3. **Strong User Keys**
```bash
export OSC_MIN_USER_KEY_LENGTH="16"
```

4. **Restrict Network Access**
```bash
# Bind to specific interface
export OSC_HOST="10.0.1.5"  # Not 0.0.0.0

# Use firewall rules
iptables -A INPUT -p tcp --dport 9000 -s 10.0.0.0/8 -j ACCEPT
iptables -A INPUT -p tcp --dport 9000 -j DROP
```

5. **File Permissions**
```bash
# Protect database and salt files
chmod 600 /var/lib/opensecureconf/configurations.db
chmod 600 /var/lib/opensecureconf/encryption.salt
chown opensecureconf:opensecureconf /var/lib/opensecureconf/*
```

6. **Regular Backups**
```bash
# Automated backup with strong password
BACKUP_PASSWORD="$(openssl rand -base64 32)"
curl -X POST http://localhost:9000/backup \
  -H "X-Backup-Password: $BACKUP_PASSWORD" \
  > backup-$(date +%Y%m%d).json

# Store backup password in secure vault (Vault, AWS Secrets Manager)
```

### Key Rotation

#### User Key Rotation

To rotate user encryption keys:

1. Create backup with old key:
```bash
curl -X POST /backup \
  -H "X-User-Key: old-key" \
  -H "X-Backup-Password: backup-pwd" \
  > backup.json
```

2. Delete all configurations:
```bash
curl -X DELETE /configs/{key} -H "X-User-Key: old-key"
```

3. Import with new key:
```bash
curl -X POST "/import?backup_data=..." \
  -H "X-User-Key: new-key" \
  -H "X-Backup-Password: backup-pwd"
```

#### API Key Rotation

1. Update `OSC_API_KEY` environment variable
2. Restart application
3. Update all clients with new API key

**Note:** Plan for coordinated update to minimize downtime.

## Security Considerations

### SQLite Database

- **Not Encrypted**: Only configuration *values* are encrypted
- **Metadata Visible**: Keys, categories, environments visible in database
- **File System Security**: Protect database file with OS permissions

### Cluster Salt Exposure

- **Critical File**: `encryption.salt` must be protected
- **Cluster Sync**: Salt transmitted over network during cluster sync
- **Recommendation**: Use HTTPS and private network for clusters

### User Key Management

- **Key Storage**: Never store user keys in application
- **Client Responsibility**: Clients must securely store user keys
- **Key Loss**: Lost user keys = unrecoverable data

### Backup Security

- **Encryption**: Backups are encrypted with separate password
- **Storage**: Store backups in secure location (S3, Vault)
- **Password Management**: Use strong, unique backup passwords

## Compliance & Standards

### OWASP Recommendations (2023)

- ✅ **PBKDF2 Iterations**: 480,000 (exceeds 600,000 recommended)
- ✅ **Key Length**: 256-bit (AES-256)
- ✅ **Salt Length**: 64 bytes (exceeds 32-byte minimum)
- ✅ **Random Salt**: Cryptographically secure random
- ✅ **Authenticated Encryption**: GCM mode

### NIST Standards

- ✅ **AES-256**: FIPS 197 approved
- ✅ **SHA-256**: FIPS 180-4 approved
- ✅ **PBKDF2**: NIST SP 800-132 compliant

## Threat Model

### Protected Against

- ✅ Database file theft (values encrypted)
- ✅ Man-in-the-middle (with HTTPS)
- ✅ Replay attacks (random nonces)
- ✅ Rainbow tables (high-iteration PBKDF2)
- ✅ Tampering (authenticated encryption)

### Not Protected Against

- ❌ Weak user passwords
- ❌ Compromised API keys
- ❌ Memory dumps (keys in memory during operation)
- ❌ Side-channel attacks (timing attacks)
- ❌ Malicious insiders with valid keys

## Security Auditing

### Log Security Events

```bash
export OSC_LOG_LEVEL="INFO"
export OSC_LOG_FORMAT="json"
```

**Events Logged:**
- Authentication failures
- Configuration access (read/write/delete)
- Cluster synchronization
- Backup creation/restoration

**Example Log Entry:**
```json
{
  "timestamp": "2026-02-17T10:30:00.000Z",
  "level": "INFO",
  "event": "config_read",
  "key": "database_url",
  "environment": "production",
  "status": "success",
  "node_id": "node-9000"
}
```

### Metrics for Security Monitoring

Monitor these Prometheus metrics:

```promql
# Failed authentications
rate(osc_api_errors_total{error_type="auth_error"}[5m])

# Unusual read patterns
rate(osc_config_read_operations_total{status="error"}[5m])

# Failed decryption attempts
rate(osc_encryption_operations_total{operation="decrypt",status="error"}[5m])
```

## Vulnerability Reporting

Security issues? Please report to: `security@example.com`

**Do NOT** create public GitHub issues for security vulnerabilities.

## Security Checklist

- [ ] API key authentication enabled (`OSC_API_KEY_REQUIRED=true`)
- [ ] HTTPS enabled (`OSC_HTTPS_ENABLED=true`)
- [ ] Strong API key (32+ characters)
- [ ] Minimum user key length enforced (`OSC_MIN_USER_KEY_LENGTH >= 16`)
- [ ] Database file permissions restricted (chmod 600)
- [ ] Salt file permissions restricted (chmod 600)
- [ ] Network access restricted (firewall rules)
- [ ] Regular backups configured
- [ ] Backup passwords stored securely
- [ ] Logging enabled for audit trail
- [ ] Prometheus metrics monitored
- [ ] Security updates applied

## References

- [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [NIST SP 800-132](https://csrc.nist.gov/publications/detail/sp/800-132/final)
- [AES-GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode)
- [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2)
