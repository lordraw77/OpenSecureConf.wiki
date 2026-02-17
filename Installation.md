# Installation Guide

This guide covers installing OpenSecureConf in various environments.

## Prerequisites

- Python 3.9 or higher
- pip package manager
- SQLite3 (included in Python)
- (Optional) Docker for containerized deployment

## Installation Methods

### Method 1: From Source

```bash
# Clone the repository
git clone https://github.com/lordraw77/OpenSecureConf.git
cd OpenSecureConf

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Method 2: Docker

```bash
# Pull the image
docker pull opensecureconf/api:latest

# Run container
docker run -d \
  -p 9000:9000 \
  -e OSC_API_KEY="your-secret-key" \
  -v $(pwd)/data:/app/data \
  opensecureconf/api:latest
```

### Method 3: Docker Compose

```yaml
version: '3.8'

services:
  opensecureconf:
    image: opensecureconf/api:latest
    ports:
      - "9000:9000"
    environment:
      - OSC_API_KEY_REQUIRED=true
      - OSC_API_KEY=your-super-secret-api-key
      - OSC_MIN_USER_KEY_LENGTH=16
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    restart: unless-stopped
```

## Dependencies

### Core Dependencies
```
fastapi>=0.109.0
uvicorn[standard]>=0.27.0
cryptography>=42.0.0
sqlalchemy>=2.0.25
prometheus-client>=0.19.0
httpx>=0.26.0
sse-starlette>=1.8.2
structlog>=24.1.0
```

### Development Dependencies
```
pytest>=7.4.4
pytest-asyncio>=0.23.3
pytest-cov>=4.1.0
black>=24.1.0
pylint>=3.0.3
```

## Verify Installation

```bash
# Start the server
python main.py

# Check health endpoint
curl http://localhost:9000/health

# Expected response:
# {"status": "healthy"}
```

## Directory Structure

After installation, your directory structure should look like:

```
opensecureconf/
├── main.py                 # Application entry point
├── core/
│   ├── config.py          # Configuration management
│   ├── models.py          # Pydantic models
│   ├── metrics.py         # Prometheus metrics
│   ├── dependencies.py    # FastAPI dependencies
│   └── sse_manager.py     # SSE event manager
├── routes/
│   ├── main_routes.py     # Root and metrics endpoints
│   ├── config_routes.py   # Configuration CRUD
│   ├── cluster_routes.py  # Cluster operations
│   ├── stats_routes.py    # Statistics endpoints
│   ├── backup_routes.py   # Backup/restore
│   └── sse_routes.py      # SSE subscriptions
├── cluster_manager.py     # Cluster coordination
├── config_manager.py      # Configuration storage
├── async_logger.py        # Structured logging
├── utils/
│   ├── backup.py          # Backup utilities
│   └── helpers.py         # Helper functions
├── data/                  # Data directory (created on first run)
│   ├── configurations.db  # SQLite database
│   └── encryption.salt    # Encryption salt
└── logs/                  # Log files (if configured)
```

## Next Steps

- [Quick Start Guide](Quick-Start-Guide) - Get started with basic operations
- [Configuration](Configuration) - Configure environment variables
- [API Reference](API-Reference) - Explore API endpoints
