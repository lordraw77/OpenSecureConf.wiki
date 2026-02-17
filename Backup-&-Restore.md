# Backup & Restore

Complete guide for creating encrypted backups and restoring OpenSecureConf data.

## Overview

OpenSecureConf provides built-in backup and restore functionality with:

- **Encrypted Backups**: Backups encrypted with separate password
- **Selective Backup**: Backup by environment or category
- **Portable**: Backups can be restored on any instance
- **Metadata Included**: Timestamps, categories, environments preserved
- **Overwrite Option**: Choose to skip or overwrite existing configs on restore

## Encryption

### Backup Encryption Algorithm

- **Algorithm**: Fernet (AES-128-CBC + HMAC-SHA256)
- **Key Derivation**: PBKDF2-HMAC-SHA256
- **Iterations**: 480,000 (OWASP 2023 recommendation)
- **Salt**: 32-byte random salt per backup
- **Authentication**: HMAC ensures integrity

### Security Features

- ✅ **Separate Password**: Independent from user encryption keys
- ✅ **Random Salt**: Each backup has unique salt
- ✅ **Authenticated Encryption**: Tampering detection
- ✅ **Portable**: Can be restored on any OpenSecureConf instance
- ✅ **Base64 Encoded**: Safe for JSON transport

---

## Creating Backups

### Basic Backup (All Configurations)

```bash
curl -X POST "http://localhost:9000/backup" \
  -H "X-API-Key: your-api-key" \
  -H "X-User-Key: your-user-key" \
  -H "X-Backup-Password: SecureBackupPassword123!" \
  -o backup-full.json
```

**Response:**
```json
{
  "backup_data": "Z0FBQUFBQm5...[base64-encoded-encrypted-backup]",
  "total_keys": 150,
  "backup_timestamp": "2026-02-17T09:30:00.000000Z",
  "backup_id": "backup-1708167000"
}
```

### Selective Backups

#### Backup by Environment

```bash
# Production only
curl -X POST "http://localhost:9000/backup?environment=production" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd" \
  -o backup-production.json

# Staging only
curl -X POST "http://localhost:9000/backup?environment=staging" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd" \
  -o backup-staging.json
```

#### Backup by Category

```bash
# Database configs only
curl -X POST "http://localhost:9000/backup?category=database" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd" \
  -o backup-database.json

# API configs only
curl -X POST "http://localhost:9000/backup?category=api" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd" \
  -o backup-api.json
```

#### Combined Filters

```bash
# Production database configs
curl -X POST "http://localhost:9000/backup?environment=production&category=database" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd" \
  -o backup-prod-db.json
```

### Backup Response Fields

| Field | Description |
|-------|-------------|
| `backup_data` | Base64-encoded encrypted backup (contains salt + encrypted data) |
| `total_keys` | Number of configurations in backup |
| `backup_timestamp` | ISO 8601 timestamp of backup creation |
| `backup_id` | Unique backup identifier |

---

## Restoring Backups

### Basic Restore

```bash
# Extract backup data from JSON
BACKUP_DATA=$(cat backup-full.json | jq -r '.backup_data')

# Restore (skip existing configs)
curl -X POST "http://localhost:9000/import?backup_data=$BACKUP_DATA" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: SecureBackupPassword123!"
```

**Response:**
```json
{
  "message": "Import completed",
  "backup_id": "backup-1708167000",
  "backup_timestamp": "2026-02-17T09:30:00.000000Z",
  "total_in_backup": 150,
  "imported": 145,
  "skipped": 5,
  "failed": 0,
  "failed_keys": []
}
```

### Restore with Overwrite

```bash
# Overwrite existing configurations
curl -X POST "http://localhost:9000/import?backup_data=$BACKUP_DATA&overwrite=true" \
  -H "X-API-Key: api-key" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd"
```

**Behavior:**
- `overwrite=false` (default): Skip existing keys, only import new ones
- `overwrite=true`: Update existing keys with backup values

### Restore Response Fields

| Field | Description |
|-------|-------------|
| `message` | Operation result message |
| `backup_id` | Backup identifier from backup file |
| `backup_timestamp` | Original backup creation time |
| `total_in_backup` | Total configs in backup file |
| `imported` | Successfully imported configs |
| `skipped` | Skipped (already exist, overwrite=false) |
| `failed` | Failed imports |
| `failed_keys` | Array of failed keys with error details |

---

## Automation

### Daily Backup Script

```bash
#!/bin/bash
# /usr/local/bin/opensecureconf-backup.sh

# Configuration
API_URL="http://localhost:9000"
API_KEY="your-api-key"
USER_KEY="your-user-key"
BACKUP_PASSWORD=$(cat /secure/backup-password.txt)
BACKUP_DIR="/backups/opensecureconf"
RETENTION_DAYS=30

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Date stamp
DATE=$(date +%Y%m%d-%H%M%S)

# Full backup
echo "Creating full backup..."
curl -X POST "$API_URL/backup" \
  -H "X-API-Key: $API_KEY" \
  -H "X-User-Key: $USER_KEY" \
  -H "X-Backup-Password: $BACKUP_PASSWORD" \
  -o "$BACKUP_DIR/full-backup-$DATE.json"

if [ $? -eq 0 ]; then
  echo "✅ Full backup created: full-backup-$DATE.json"
else
  echo "❌ Full backup failed"
  exit 1
fi

# Production backup
echo "Creating production backup..."
curl -X POST "$API_URL/backup?environment=production" \
  -H "X-API-Key: $API_KEY" \
  -H "X-User-Key: $USER_KEY" \
  -H "X-Backup-Password: $BACKUP_PASSWORD" \
  -o "$BACKUP_DIR/prod-backup-$DATE.json"

if [ $? -eq 0 ]; then
  echo "✅ Production backup created: prod-backup-$DATE.json"
else
  echo "❌ Production backup failed"
fi

# Clean up old backups
echo "Cleaning up backups older than $RETENTION_DAYS days..."
find "$BACKUP_DIR" -name "*.json" -mtime +$RETENTION_DAYS -delete

# Upload to S3 (optional)
if command -v aws &> /dev/null; then
  echo "Uploading to S3..."
  aws s3 cp "$BACKUP_DIR/full-backup-$DATE.json" \
    s3://my-backups/opensecureconf/
  aws s3 cp "$BACKUP_DIR/prod-backup-$DATE.json" \
    s3://my-backups/opensecureconf/
fi

echo "Backup completed successfully"
```

### Cron Schedule

```bash
# Edit crontab
crontab -e

# Daily backup at 2 AM
0 2 * * * /usr/local/bin/opensecureconf-backup.sh >> /var/log/opensecureconf-backup.log 2>&1

# Hourly production backup (business hours)
0 9-17 * * 1-5 /usr/local/bin/opensecureconf-backup-prod.sh >> /var/log/opensecureconf-backup.log 2>&1
```

### Systemd Timer

**backup.service**:
```ini
[Unit]
Description=OpenSecureConf Daily Backup
After=network.target

[Service]
Type=oneshot
User=opensecureconf
ExecStart=/usr/local/bin/opensecureconf-backup.sh
```

**backup.timer**:
```ini
[Unit]
Description=OpenSecureConf Backup Timer
Requires=backup.service

[Timer]
OnCalendar=daily
OnCalendar=02:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable:
```bash
systemctl enable backup.timer
systemctl start backup.timer
systemctl list-timers
```

---

## Disaster Recovery

### Complete Data Loss Scenario

**Situation**: Server crashed, database lost, need to restore from backup.

**Recovery Steps:**

1. **Deploy fresh OpenSecureConf instance:**
```bash
docker run -d -p 9000:9000 \
  -e OSC_API_KEY="recovery-api-key" \
  -e OSC_API_KEY_REQUIRED=true \
  -v opensecureconf-data:/app/data \
  lordraw/open-secureconfiguration:latest
```

2. **Restore from most recent backup:**
```bash
# Find latest backup
LATEST_BACKUP=$(ls -t /backups/opensecureconf/full-backup-*.json | head -1)

# Extract backup data
BACKUP_DATA=$(cat "$LATEST_BACKUP" | jq -r '.backup_data')

# Restore with same user key used for original encryption
curl -X POST "http://localhost:9000/import?backup_data=$BACKUP_DATA&overwrite=true" \
  -H "X-API-Key: recovery-api-key" \
  -H "X-User-Key: original-user-key" \
  -H "X-Backup-Password: backup-password"
```

3. **Verify restoration:**
```bash
# Check total configs
curl -X GET "http://localhost:9000/stats" \
  -H "X-API-Key: recovery-api-key" \
  -H "X-User-Key: original-user-key"

# Test reading a config
curl -X GET "http://localhost:9000/configs/database_url?environment=production" \
  -H "X-API-Key: recovery-api-key" \
  -H "X-User-Key: original-user-key"
```

4. **Resume operations**

### Cluster Recovery

**Situation**: Entire cluster lost, need to rebuild.

**Recovery Steps:**

1. **Restore one node from backup** (as above)

2. **Start other cluster nodes:**
```bash
# Node 2
docker run -d -p 9001:9000 \
  -e OSC_CLUSTER_ENABLED=true \
  -e OSC_CLUSTER_NODE_ID=node-9001 \
  -e OSC_CLUSTER_NODES=node-9000:node1:9000,node-9002:node3:9000 \
  -e OSC_API_KEY=cluster-secret \
  lordraw/open-secureconfiguration:latest

# Node 3
docker run -d -p 9002:9000 \
  -e OSC_CLUSTER_ENABLED=true \
  -e OSC_CLUSTER_NODE_ID=node-9002 \
  -e OSC_CLUSTER_NODES=node-9000:node1:9000,node-9001:node2:9000 \
  -e OSC_API_KEY=cluster-secret \
  lordraw/open-secureconfiguration:latest
```

3. **Wait for automatic synchronization** (30-60 seconds)

4. **Verify all nodes synchronized:**
```bash
curl http://node1:9000/cluster/distribution -H "X-API-Key: cluster-secret"
```

---

## Backup Strategies

### 3-2-1 Backup Rule

**3** copies of data:
- 1 live database
- 1 local backup
- 1 offsite backup

**2** different media types:
- Local disk
- Cloud storage (S3, Azure Blob)

**1** offsite copy:
- AWS S3
- Azure Blob Storage
- Google Cloud Storage

### Implementation

```bash
#!/bin/bash
# 3-2-1 backup strategy

# 1. Create backup (first copy)
curl -X POST "http://localhost:9000/backup" ... -o /tmp/backup.json

# 2. Local disk copy (second copy, different media)
cp /tmp/backup.json /backups/local/backup-$(date +%Y%m%d).json

# 3. Cloud storage (third copy, offsite)
aws s3 cp /tmp/backup.json s3://backups/opensecureconf/backup-$(date +%Y%m%d).json

# 4. Optional: Encrypted cloud storage
gpg --encrypt --recipient backup@example.com /tmp/backup.json
aws s3 cp /tmp/backup.json.gpg s3://backups/opensecureconf/
```

### Backup Types

#### Full Backup (Daily)
```bash
# Complete backup of all data
curl -X POST "$API/backup" -o full-$(date +%Y%m%d).json
```

#### Differential Backup (Hourly)
```bash
# Backup only production (changes frequently)
curl -X POST "$API/backup?environment=production" -o prod-$(date +%Y%m%d-%H).json
```

#### Incremental Strategy
Since OpenSecureConf doesn't track changes, use:
- Daily full backups
- Hourly production backups
- Keep last 7 full backups
- Keep last 24 hourly backups

---

## Backup Storage

### Local Storage

```bash
# Create backup directory with proper permissions
sudo mkdir -p /var/backups/opensecureconf
sudo chown opensecureconf:opensecureconf /var/backups/opensecureconf
sudo chmod 700 /var/backups/opensecureconf

# Backup
curl -X POST ... -o /var/backups/opensecureconf/backup-$(date +%Y%m%d).json
```

### AWS S3

```bash
# Install AWS CLI
pip install awscli

# Configure credentials
aws configure

# Upload backup
aws s3 cp backup.json s3://my-backups/opensecureconf/backup-$(date +%Y%m%d).json

# Lifecycle policy (auto-delete after 90 days)
aws s3api put-bucket-lifecycle-configuration --bucket my-backups --lifecycle-configuration file://lifecycle.json
```

**lifecycle.json**:
```json
{
  "Rules": [
    {
      "Id": "DeleteOldBackups",
      "Status": "Enabled",
      "Prefix": "opensecureconf/",
      "Expiration": {
        "Days": 90
      }
    }
  ]
}
```

### Azure Blob Storage

```bash
# Install Azure CLI
pip install azure-cli

# Login
az login

# Upload backup
az storage blob upload \
  --account-name mystorageaccount \
  --container-name backups \
  --name opensecureconf/backup-$(date +%Y%m%d).json \
  --file backup.json
```

### Google Cloud Storage

```bash
# Install gcloud
# https://cloud.google.com/sdk/docs/install

# Authenticate
gcloud auth login

# Upload backup
gsutil cp backup.json gs://my-backups/opensecureconf/backup-$(date +%Y%m%d).json
```

---

## Testing Backups

### Regular Backup Testing

**Monthly Test**: Restore backup to test instance.

```bash
# 1. Create test instance
docker run -d -p 9999:9000 --name osc-test \
  lordraw/open-secureconfiguration:latest

# 2. Restore latest backup
BACKUP_DATA=$(cat latest-backup.json | jq -r '.backup_data')
curl -X POST "http://localhost:9999/import?backup_data=$BACKUP_DATA" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: backup-pwd"

# 3. Verify data
curl "http://localhost:9999/stats" -H "X-User-Key: user-key"

# 4. Test reading configs
curl "http://localhost:9999/configs/database_url?environment=production" \
  -H "X-User-Key: user-key"

# 5. Clean up
docker rm -f osc-test
```

### Automated Test Script

```bash
#!/bin/bash
# test-backup.sh

LATEST_BACKUP=$(ls -t /backups/*.json | head -1)
echo "Testing backup: $LATEST_BACKUP"

# Start test container
docker run -d -p 9999:9000 --name osc-test \
  lordraw/open-secureconfiguration:latest

sleep 5

# Restore
BACKUP_DATA=$(cat "$LATEST_BACKUP" | jq -r '.backup_data')
RESULT=$(curl -s -X POST "http://localhost:9999/import?backup_data=$BACKUP_DATA" \
  -H "X-User-Key: $USER_KEY" \
  -H "X-Backup-Password: $BACKUP_PASSWORD")

IMPORTED=$(echo "$RESULT" | jq -r '.imported')
FAILED=$(echo "$RESULT" | jq -r '.failed')

if [ "$FAILED" -eq 0 ]; then
  echo "✅ Backup test passed: $IMPORTED configs restored"
  docker rm -f osc-test
  exit 0
else
  echo "❌ Backup test failed: $FAILED configs failed"
  echo "$RESULT" | jq '.failed_keys'
  docker rm -f osc-test
  exit 1
fi
```

---

## Migration & Data Transfer

### Environment Migration

**Scenario**: Copy production configs to staging.

```bash
# 1. Backup production
curl -X POST "http://prod:9000/backup?environment=production" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: migration-pwd" \
  -o prod-export.json

# 2. Modify backup (change environment)
cat prod-export.json | jq '.configurations[].environment = "staging"' > staging-import.json

# 3. Restore to staging
BACKUP_DATA=$(cat staging-import.json | jq -r '.backup_data')
curl -X POST "http://staging:9000/import?backup_data=$BACKUP_DATA" \
  -H "X-User-Key: user-key" \
  -H "X-Backup-Password: migration-pwd"
```

### Cross-Instance Transfer

**Scenario**: Move data between two OpenSecureConf instances.

```bash
# Instance A (source)
curl -X POST "http://instanceA:9000/backup" \
  -H "X-User-Key: userA-key" \
  -H "X-Backup-Password: transfer-pwd" \
  -o transfer.json

# Instance B (destination)
BACKUP_DATA=$(cat transfer.json | jq -r '.backup_data')
curl -X POST "http://instanceB:9000/import?backup_data=$BACKUP_DATA&overwrite=true" \
  -H "X-User-Key: userB-key" \
  -H "X-Backup-Password: transfer-pwd"
```

**Note**: User keys can be different. Backup password must match.

---

## Security Best Practices

### Backup Password Management

1. **Use Strong Passwords**
```bash
# Generate strong password
BACKUP_PASSWORD=$(openssl rand -base64 32)
echo "$BACKUP_PASSWORD" > /secure/backup-password.txt
chmod 600 /secure/backup-password.txt
```

2. **Store in Secure Vault**
   - HashiCorp Vault
   - AWS Secrets Manager
   - Azure Key Vault
   - 1Password / LastPass

3. **Rotate Regularly**
   - Change backup password every 90 days
   - Old backups remain accessible with old password
   - New backups use new password

### Backup File Security

```bash
# Encrypt backup files at rest
gpg --encrypt --recipient backup@example.com backup.json

# Set restrictive permissions
chmod 600 /backups/*.json

# Use encrypted storage
# - LUKS encrypted volumes
# - AWS S3 with SSE-KMS
# - Azure Storage with encryption
```

### Access Control

```bash
# Dedicated backup user
useradd -r -s /bin/bash opensecureconf-backup

# Restricted API key for backups
OSC_BACKUP_API_KEY=$(openssl rand -hex 32)

# Read-only user key (future feature)
# For now, backups require full user key
```

---

## Troubleshooting

### Backup Creation Fails

**Error**: `500 Internal Server Error`

**Causes:**
- Disk full
- Permission denied
- Memory exhausted (large database)

**Solutions:**
```bash
# Check disk space
df -h /app/data

# Check logs
docker logs opensecureconf | grep backup

# Try smaller backup
curl -X POST "$API/backup?environment=production" ...
```

### Restore Fails - Decryption Error

**Error**: `Decryption failed: invalid password or corrupted backup`

**Causes:**
- Wrong backup password
- Corrupted backup file
- Incomplete download

**Solutions:**
```bash
# Verify backup file integrity
jq '.' backup.json > /dev/null && echo "Valid JSON" || echo "Corrupted"

# Check backup password
echo $BACKUP_PASSWORD

# Try different backup file
curl -X POST "$API/import?backup_data=$(cat backup-previous.json | jq -r '.backup_data')" ...
```

### Restore Fails - Encryption Error

**Error**: `Failed to decrypt config value`

**Cause**: Different user key used for restore than original.

**Solution**: Use same user key:
```bash
# Original encryption key
curl -X POST ... -H "X-User-Key: original-user-key" ...
```

### Partial Import

**Situation**: Some configs imported, some failed.

**Check failed keys:**
```json
{
  "imported": 145,
  "failed": 5,
  "failed_keys": [
    {"key": "invalid_config", "error": "Validation error"},
    {"key": "corrupt_data", "error": "Decryption failed"}
  ]
}
```

**Solution**: Review and manually fix failed keys.

---

## API Reference

### Backup Endpoint

**POST** `/backup`

**Query Parameters:**
- `environment` (optional) - Filter by environment
- `category` (optional) - Filter by category

**Headers:**
- `X-API-Key` - API key (if required)
- `X-User-Key` - User encryption key
- `X-Backup-Password` - Backup encryption password

**Response:** `200 OK`

### Import Endpoint

**POST** `/import`

**Query Parameters:**
- `backup_data` (required) - Base64 backup data
- `overwrite` (optional, default: false) - Overwrite existing configs

**Headers:**
- `X-API-Key` - API key (if required)
- `X-User-Key` - User encryption key
- `X-Backup-Password` - Backup password

**Response:** `200 OK`

---

## References

- [API Reference](API-Reference#backup--restore)
- [Security Guide](Encryption-and-Security)
- [Production Best Practices](Production-Best-Practices)
