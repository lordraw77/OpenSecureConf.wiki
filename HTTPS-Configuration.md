# HTTPS Configuration

Complete guide for setting up HTTPS/SSL with OpenSecureConf.

## Overview

HTTPS is **essential** for production deployments to:
- Encrypt data in transit (API keys, configurations)
- Prevent man-in-the-middle attacks
- Comply with security standards
- Enable secure SSE connections

## Quick Start

### Self-Signed Certificate (Development/Testing)

**Generate Certificate**:
```bash
# Generate private key and certificate
openssl req -x509 -newkey rsa:4096 \
  -keyout key.pem \
  -out cert.pem \
  -days 365 \
  -nodes \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"

# Verify certificate
openssl x509 -in cert.pem -text -noout
```

**Run with HTTPS**:
```bash
docker run -d -p 9443:9000 \
  -e OSC_HTTPS_ENABLED=true \
  -e OSC_SSL_CERTFILE=/app/certs/cert.pem \
  -e OSC_SSL_KEYFILE=/app/certs/key.pem \
  -v $(pwd)/cert.pem:/app/certs/cert.pem:ro \
  -v $(pwd)/key.pem:/app/certs/key.pem:ro \
  lordraw/open-secureconfiguration:latest
```

**Test**:
```bash
# Accept self-signed certificate
curl -k https://localhost:9443/health

# Or with certificate validation disabled
curl --insecure https://localhost:9443/health
```

**Warning**: Self-signed certificates should **never** be used in production.

---

## Production Setup with Let's Encrypt

### Using Certbot (Recommended)

**Install Certbot**:
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install certbot

# CentOS/RHEL
sudo yum install certbot

# macOS
brew install certbot
```

**Obtain Certificate** (Standalone mode):
```bash
# Stop any service on port 80
sudo systemctl stop nginx

# Obtain certificate
sudo certbot certonly --standalone \
  -d config.example.com \
  --email admin@example.com \
  --agree-tos \
  --no-eff-email

# Certificates will be in:
# /etc/letsencrypt/live/config.example.com/fullchain.pem
# /etc/letsencrypt/live/config.example.com/privkey.pem
```

**Run OpenSecureConf with Let's Encrypt**:
```bash
docker run -d -p 443:9000 \
  -e OSC_HTTPS_ENABLED=true \
  -e OSC_SSL_CERTFILE=/app/certs/fullchain.pem \
  -e OSC_SSL_KEYFILE=/app/certs/privkey.pem \
  -v /etc/letsencrypt/live/config.example.com:/app/certs:ro \
  -v opensecureconf-data:/app/data \
  --restart=unless-stopped \
  lordraw/open-secureconfiguration:latest
```

**Auto-Renewal**:
```bash
# Test renewal
sudo certbot renew --dry-run

# Add cron job for auto-renewal
sudo crontab -e

# Renew daily at 2 AM
0 2 * * * /usr/bin/certbot renew --quiet --deploy-hook "docker restart opensecureconf"
```

### Using DNS Challenge (Wildcard Certificates)

```bash
# Install DNS plugin (example: Cloudflare)
sudo apt-get install python3-certbot-dns-cloudflare

# Create Cloudflare credentials file
cat > ~/.secrets/cloudflare.ini << EOF
dns_cloudflare_api_token = YOUR_API_TOKEN
EOF

chmod 600 ~/.secrets/cloudflare.ini

# Obtain wildcard certificate
sudo certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
  -d config.example.com \
  -d *.config.example.com
```

---

## Reverse Proxy Setup (Recommended for Production)

### Why Use a Reverse Proxy?

- **SSL Termination**: Handle HTTPS at proxy level
- **Load Balancing**: Distribute traffic across nodes
- **Rate Limiting**: Protect against abuse
- **Caching**: Reduce load on backend
- **DDoS Protection**: Additional security layer
- **Easier Certificate Management**: Centralized SSL management

### Nginx Configuration

**Full Production Setup**:

```nginx
# /etc/nginx/sites-available/opensecureconf

upstream opensecureconf_backend {
    least_conn;
    server 10.0.1.1:9000 max_fails=3 fail_timeout=30s;
    server 10.0.1.2:9000 max_fails=3 fail_timeout=30s;
    server 10.0.1.3:9000 max_fails=3 fail_timeout=30s;
}

# Rate limiting zones
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/s;
limit_req_zone $binary_remote_addr zone=sse_limit:10m rate=10r/s;

# HTTP to HTTPS redirect
server {
    listen 80;
    server_name config.example.com;

    # ACME challenge for Let's Encrypt
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS server
server {
    listen 443 ssl http2;
    server_name config.example.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/config.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/config.example.com/privkey.pem;

    # SSL Protocols & Ciphers (Mozilla Modern Profile)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers on;

    # SSL Session Cache
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/config.example.com/chain.pem;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;

    # Security Headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Logging
    access_log /var/log/nginx/opensecureconf-access.log;
    error_log /var/log/nginx/opensecureconf-error.log warn;

    # Main API endpoints
    location / {
        limit_req zone=api_limit burst=20 nodelay;

        proxy_pass http://opensecureconf_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        # Buffering
        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;
    }

    # SSE endpoints (special handling)
    location /sse/ {
        limit_req zone=sse_limit burst=5 nodelay;

        proxy_pass http://opensecureconf_backend;
        proxy_http_version 1.1;

        # Disable buffering for SSE
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding off;

        # Keep-alive
        proxy_set_header Connection "";
        proxy_read_timeout 3600s;  # 1 hour
        proxy_send_timeout 3600s;

        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Prometheus metrics (restrict access)
    location /metrics {
        allow 10.0.0.0/8;      # Private network
        allow 172.16.0.0/12;   # Docker network
        deny all;

        proxy_pass http://opensecureconf_backend;
        access_log off;
    }

    # Health checks (no rate limiting)
    location ~ ^/(health|ready)$ {
        proxy_pass http://opensecureconf_backend;
        access_log off;
    }
}
```

**Enable Configuration**:
```bash
sudo ln -s /etc/nginx/sites-available/opensecureconf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Traefik Configuration

**docker-compose.yml with Traefik**:

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v2.10
    ports:
      - "80:80"
      - "443:443"
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
      - "--certificatesresolvers.letsencrypt.acme.email=admin@example.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik-certs:/letsencrypt
    networks:
      - opensecureconf

  opensecureconf:
    image: lordraw/open-secureconfiguration:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.opensecureconf.rule=Host(`config.example.com`)"
      - "traefik.http.routers.opensecureconf.entrypoints=websecure"
      - "traefik.http.routers.opensecureconf.tls.certresolver=letsencrypt"
      - "traefik.http.services.opensecureconf.loadbalancer.server.port=9000"

      # HTTP to HTTPS redirect
      - "traefik.http.routers.opensecureconf-http.rule=Host(`config.example.com`)"
      - "traefik.http.routers.opensecureconf-http.entrypoints=web"
      - "traefik.http.routers.opensecureconf-http.middlewares=redirect-to-https"
      - "traefik.http.middlewares.redirect-to-https.redirectscheme.scheme=https"
    environment:
      - OSC_HTTPS_ENABLED=false  # Traefik handles SSL
    volumes:
      - opensecureconf-data:/app/data
    networks:
      - opensecureconf

volumes:
  traefik-certs:
  opensecureconf-data:

networks:
  opensecureconf:
```

---

## SSL/TLS Best Practices

### Certificate Requirements

✅ **Use Valid Certificates**:
- Let's Encrypt (free)
- DigiCert
- Comodo
- GlobalSign

❌ **Never Use**:
- Self-signed certificates in production
- Expired certificates
- Certificates with weak keys (< 2048-bit RSA)

### SSL Configuration Checklist

- [ ] TLS 1.2+ only (disable TLS 1.0, 1.1)
- [ ] Strong cipher suites only
- [ ] Perfect Forward Secrecy (PFS)
- [ ] OCSP Stapling enabled
- [ ] HTTP Strict Transport Security (HSTS)
- [ ] Certificate chain complete
- [ ] Auto-renewal configured
- [ ] Monitoring for expiration

### Test Your SSL Configuration

**SSL Labs Test**:
```bash
# Visit https://www.ssllabs.com/ssltest/
# Enter your domain: config.example.com
# Target: A+ rating
```

**Command Line Test**:
```bash
# Test TLS version
openssl s_client -connect config.example.com:443 -tls1_2

# Check certificate expiration
echo | openssl s_client -servername config.example.com -connect config.example.com:443 2>/dev/null | openssl x509 -noout -dates

# Test cipher suites
nmap --script ssl-enum-ciphers -p 443 config.example.com
```

---

## Advanced Configurations

### Client Certificate Authentication (mTLS)

**Generate Client Certificate**:
```bash
# Create CA
openssl genrsa -out ca-key.pem 4096
openssl req -new -x509 -days 3650 -key ca-key.pem -out ca-cert.pem

# Generate client key and CSR
openssl genrsa -out client-key.pem 4096
openssl req -new -key client-key.pem -out client-csr.pem

# Sign client cert with CA
openssl x509 -req -days 365 -in client-csr.pem -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out client-cert.pem
```

**OpenSecureConf Configuration**:
```bash
export OSC_HTTPS_ENABLED=true
export OSC_SSL_CERTFILE=/app/certs/server-cert.pem
export OSC_SSL_KEYFILE=/app/certs/server-key.pem
export OSC_SSL_CA_CERTS=/app/certs/ca-cert.pem  # Require client cert
```

**Client Usage**:
```bash
curl --cert client-cert.pem --key client-key.pem https://config.example.com/health
```

### Password-Protected Private Key

**Generate Protected Key**:
```bash
openssl genrsa -aes256 -out key-protected.pem 4096
# Enter password when prompted
```

**Configuration**:
```bash
export OSC_SSL_KEYFILE=/app/certs/key-protected.pem
export OSC_SSL_KEYFILE_PASSWORD=your-key-password
```

### Custom Cipher Suites

```bash
# Environment variable (not currently supported, use reverse proxy)
# Feature request for future version
```

---

## Monitoring & Troubleshooting

### Certificate Expiration Monitoring

**Script**:
```bash
#!/bin/bash
# check-cert-expiry.sh

DOMAIN="config.example.com"
WARN_DAYS=30

EXPIRY_DATE=$(echo | openssl s_client -servername $DOMAIN -connect $DOMAIN:443 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
EXPIRY_EPOCH=$(date -d "$EXPIRY_DATE" +%s)
NOW_EPOCH=$(date +%s)
DAYS_LEFT=$(( ($EXPIRY_EPOCH - $NOW_EPOCH) / 86400 ))

if [ $DAYS_LEFT -lt $WARN_DAYS ]; then
    echo "WARNING: Certificate expires in $DAYS_LEFT days"
    # Send alert
else
    echo "OK: Certificate valid for $DAYS_LEFT days"
fi
```

**Prometheus Exporter**:
```bash
# Use ssl_exporter
docker run -d -p 9219:9219 \
  ribbybibby/ssl-exporter:latest \
  --web.listen-address=:9219

# Scrape metrics
curl http://localhost:9219/probe?target=config.example.com:443
```

### Common Issues

#### "Certificate Verify Failed"

**Cause**: Incomplete certificate chain

**Solution**:
```bash
# Use fullchain.pem instead of cert.pem
export OSC_SSL_CERTFILE=/etc/letsencrypt/live/domain/fullchain.pem
```

#### "SSL Handshake Failed"

**Causes**:
- Mismatched certificate/key
- Wrong certificate path
- Permission denied

**Debug**:
```bash
# Test certificate and key match
openssl x509 -noout -modulus -in cert.pem | openssl md5
openssl rsa -noout -modulus -in key.pem | openssl md5
# Hashes should match

# Check file permissions
ls -la /path/to/certs/
# Should be readable by opensecureconf user
```

#### "Certificate Expired"

**Solution**:
```bash
# Renew certificate
sudo certbot renew

# Restart OpenSecureConf
docker restart opensecureconf
```

---

## Security Considerations

### HTTPS Only Mode

**Enforce HTTPS**:
```bash
# Disable HTTP entirely
# Only bind HTTPS port
docker run -d -p 443:9000 ...  # No port 80
```

**HSTS Header**:
```nginx
# Nginx - already included in config above
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
```

### Certificate Pinning (Advanced)

For extremely sensitive deployments, implement certificate pinning in clients:

```python
import requests
from requests.adapters import HTTPAdapter
from requests.packages.urllib3.poolmanager import PoolManager
import ssl

class PinnedHTTPAdapter(HTTPAdapter):
    def init_poolmanager(self, *args, **kwargs):
        context = ssl.create_default_context()
        context.load_verify_locations('/path/to/pinned-cert.pem')
        kwargs['ssl_context'] = context
        return super().init_poolmanager(*args, **kwargs)

session = requests.Session()
session.mount('https://', PinnedHTTPAdapter())
response = session.get('https://config.example.com/health')
```

---

## References

- [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)
- [SSL Labs Best Practices](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices)
- [Configuration Guide](Configuration)
- [Production Best Practices](Production-Best-Practices)
