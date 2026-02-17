# Python Client Examples

Complete examples for using the OpenSecureConf Python client in various scenarios.

## Installation

```bash
# Install from PyPI
pip install opensecureconf-client

# Install with SSE support (requires httpx)
pip install opensecureconf-client[sse]

# Or install dependencies separately
pip install opensecureconf-client httpx
```

---

## Basic Setup

### HTTP Connection

```python
from opensecureconf_client import OpenSecureConfClient

client = OpenSecureConfClient(
    base_url='http://localhost:9000',
    user_key='my-secret-encryption-key-12345',
    timeout=30
)
```

### HTTPS with Valid Certificate

```python
client = OpenSecureConfClient(
    base_url='https://config.example.com',
    user_key='my-secret-key',
    api_key='optional-api-key-for-auth',
    verify_ssl=True
)
```

### HTTPS with Self-Signed Certificate

```python
client = OpenSecureConfClient(
    base_url='https://localhost:9443',
    user_key='my-secret-key',
    verify_ssl=False  # Only for development!
)
```

### Enhanced Client with Retry Logic

```python
client = OpenSecureConfClient(
    base_url='http://localhost:9000',
    user_key='my-secret-key',
    enable_retry=True,
    max_retries=3,
    backoff_factor=1.0,
    pool_connections=10,
    pool_maxsize=20,
    log_level='INFO'
)
```

---

## Basic CRUD Operations

### Create Configuration

```python
# Object/dict value
db_config = client.create(
    key='database',
    value={
        'host': 'localhost',
        'port': 5432,
        'username': 'admin',
        'password': 'secret123'
    },
    environment='production',
    category='config'
)

print(db_config)
# {
#     'id': 1,
#     'key': 'database',
#     'value': {'host': 'localhost', 'port': 5432, ...},
#     'environment': 'production',
#     'category': 'config'
# }

# String value
client.create('api_token', 'secret-token-123', 'staging', 'auth')

# Integer value
client.create('max_retries', 3, 'production', 'settings')

# Boolean value
client.create('debug_mode', False, 'production')

# List value
client.create('allowed_ips', ['192.168.1.1', '10.0.0.1'], 'production', 'security')
```

### Read Configuration

```python
config = client.read('database', 'production')

print(config['value']['host'])  # 'localhost'
print(config['value']['port'])  # 5432
print(config['environment'])    # 'production'
```

### Update Configuration

```python
# Update value only
client.update(
    key='database',
    environment='production',
    value={
        'host': 'db.prod.com',
        'port': 5432,
        'username': 'admin',
        'password': 'new-password'
    }
)

# Update value and category
client.update(
    key='api_token',
    environment='staging',
    value='new-token-456',
    category='authentication'
)
```

### Delete Configuration

```python
result = client.delete('temp_config', 'development')
print(result['message'])  # 'Configuration deleted successfully'
```

### List Configurations

```python
# List all
all_configs = client.list_all()
print(f"Total configs: {len(all_configs)}")

# Filter by environment
prod_configs = client.list_all(environment='production')

# Filter by category
db_configs = client.list_all(category='database')

# Filter by both
configs = client.list_all(category='database', environment='production')

# Iterate through results
for config in configs:
    print(f"{config['key']}: {config['value']}")
```

---

## Multi-Environment Usage

### Same Key, Different Environments

```python
# Create database config for each environment
client.create('database', {
    'host': 'db.prod.com',
    'port': 5432
}, 'production', 'config')

client.create('database', {
    'host': 'db.staging.com',
    'port': 5432
}, 'staging', 'config')

client.create('database', {
    'host': 'localhost',
    'port': 5432
}, 'development', 'config')

# Read from specific environment
prod_db = client.read('database', 'production')
staging_db = client.read('database', 'staging')
dev_db = client.read('database', 'development')

print('Production DB:', prod_db['value']['host'])    # db.prod.com
print('Staging DB:', staging_db['value']['host'])    # db.staging.com
print('Development DB:', dev_db['value']['host'])    # localhost
```

### Environment-Based Configuration Loading

```python
import os

class ConfigManager:
    def __init__(self, environment: str):
        self.environment = environment
        self.client = OpenSecureConfClient(
            base_url=os.getenv('OSC_URL', 'http://localhost:9000'),
            user_key=os.getenv('OSC_USER_KEY'),
            api_key=os.getenv('OSC_API_KEY')
        )

    def get_config(self, key: str):
        return self.client.read(key, self.environment)

    def get_database_config(self):
        config = self.get_config('database')
        return config['value']

    def get_api_config(self):
        config = self.get_config('api_settings')
        return config['value']

# Usage
config_manager = ConfigManager('production')
db_config = config_manager.get_database_config()

print(f"Connecting to {db_config['host']}:{db_config['port']}")
```

---

## Utility Methods

### Check if Configuration Exists

```python
exists = client.exists('database', 'production')

if exists:
    print('Configuration exists')
else:
    print('Configuration not found')
```

### Get or Default

```python
# Dict default
config = client.get_or_default(
    'database',
    'production',
    {'host': 'localhost', 'port': 5432}
)

# String default
config = client.get_or_default('token', 'staging', 'default-token')

print(config['value'])
```

### Count Configurations

```python
# Total count
total = client.count()
print(f"Total configurations: {total}")

# Count by environment
prod_count = client.count(environment='production')
print(f"Production configs: {prod_count}")

# Count by category and environment
db_prod_count = client.count(category='database', environment='production')
print(f"Database configs in production: {db_prod_count}")
```

### List Categories and Environments

```python
# Get all categories
categories = client.list_categories()
print('Categories:', categories)
# ['api', 'auth', 'database', 'settings']

# Get all environments
environments = client.list_environments()
print('Environments:', environments)
# ['development', 'production', 'staging']
```

---

## Bulk Operations

### Bulk Create

```python
configs = [
    {
        'key': 'db_host',
        'value': 'localhost',
        'environment': 'production',
        'category': 'database'
    },
    {
        'key': 'db_port',
        'value': 5432,
        'environment': 'production',
        'category': 'database'
    },
    {
        'key': 'api_url',
        'value': 'https://api.example.com',
        'environment': 'production',
        'category': 'api'
    }
]

results = client.bulk_create(configs)
print(f"Created {len(results)} configurations")

# With error handling
results_with_errors = client.bulk_create(configs, ignore_errors=True)
```

### Bulk Read

```python
items = [
    {'key': 'database', 'environment': 'production'},
    {'key': 'api_url', 'environment': 'production'},
    {'key': 'cache_ttl', 'environment': 'production'}
]

configs = client.bulk_read(items)

for config in configs:
    print(f"{config['key']}: {config['value']}")

# Ignore missing keys
configs_ignore_errors = client.bulk_read(items, ignore_errors=True)
```

### Bulk Delete

```python
items_to_delete = [
    {'key': 'temp1', 'environment': 'development'},
    {'key': 'temp2', 'environment': 'development'},
    {'key': 'temp3', 'environment': 'staging'}
]

result = client.bulk_delete(items_to_delete)

print(f"Deleted: {len(result['deleted'])}")
print(f"Failed: {len(result['failed'])}")

# Check failures
for failed in result['failed']:
    print(f"Failed to delete {failed['key']}: {failed['error']}")
```

---

## Real-Time Events (SSE)

### Basic SSE Subscription

```python
import asyncio
from opensecureconf_client import SSEClient, SSEEventData

async def on_event(event: SSEEventData):
    print(f"Event: {event.event_type}")
    print(f"Key: {event.key}@{event.environment}")

async def main():
    # Create SSE client
    sse = SSEClient(
        base_url='http://localhost:9000',
        api_key='your-api-key',
        environment='production',
        on_event=on_event
    )

    # Connect and listen
    async with sse:
        await sse.connect()

        # Keep running to receive events
        await asyncio.sleep(3600)

asyncio.run(main())
```

### SSE with Specific Filters

```python
import asyncio

async def main():
    # Subscribe to specific key
    sse1 = SSEClient(
        base_url='http://localhost:9000',
        key='database',
        environment='production',
        on_event=lambda e: print(f"Database config {e.event_type}")
    )

    # Subscribe to category
    sse2 = SSEClient(
        base_url='http://localhost:9000',
        category='database',
        environment='production',
        on_event=lambda e: print(f"Database category event: {e.key}")
    )

    async with sse1, sse2:
        await sse1.connect()
        await sse2.connect()

        await asyncio.sleep(3600)

asyncio.run(main())
```

### SSE with Client Integration

```python
import asyncio
from opensecureconf_client import OpenSecureConfClient

async def on_update(event):
    if event.event_type == 'updated':
        # Reload configuration
        config = client.read(event.key, event.environment)
        print(f"Reloaded {event.key}:", config['value'])

async def main():
    global client
    client = OpenSecureConfClient(
        base_url='http://localhost:9000',
        user_key='my-secret-key'
    )

    # Create SSE client using the main client
    sse = client.create_sse_client(
        environment='production',
        on_event=on_update
    )

    async with sse:
        await sse.connect()
        await asyncio.sleep(3600)

asyncio.run(main())
```

### SSE Auto-Reconnection

```python
import asyncio

async def main():
    sse = SSEClient(
        base_url='http://localhost:9000',
        environment='production',
        on_event=lambda e: print(e),
        auto_reconnect=True,
        max_reconnect_attempts=-1,  # Infinite reconnection
        reconnect_delay=5.0,         # 5 seconds
        reconnect_backoff=2.0,       # Exponential backoff
        max_reconnect_delay=60.0     # Max 60 seconds
    )

    async with sse:
        await sse.connect()
        await asyncio.sleep(3600)

asyncio.run(main())
```

### SSE Statistics

```python
import asyncio

async def main():
    sse = SSEClient(
        base_url='http://localhost:9000',
        environment='production',
        on_event=lambda e: print(e)
    )

    async with sse:
        await sse.connect()

        # Check statistics periodically
        while True:
            await asyncio.sleep(60)

            stats = sse.get_statistics()

            print('=== SSE Statistics ===')
            print(f"Events received: {stats['events_received']}")
            print(f"Events by type: {stats['events_by_type']}")
            print(f"Reconnections: {stats['reconnections']}")
            print(f"Uptime: {stats['uptime_seconds']} seconds")
            print(f"Errors: {stats['errors']}")

asyncio.run(main())
```

### SSE with Connection Monitoring

```python
import asyncio
from datetime import datetime

async def on_event(event):
    timestamp = datetime.now().isoformat()
    print(f"[{timestamp}] {event.event_type}: {event.key}")

async def main():
    sse = SSEClient(
        base_url='http://localhost:9000',
        environment='production',
        on_event=on_event,
        log_level='INFO'
    )

    async with sse:
        await sse.connect()

        # Monitor connection status
        while True:
            await asyncio.sleep(30)

            if sse.is_connected():
                print('✅ SSE connection active')
            else:
                print('❌ SSE connection lost')

asyncio.run(main())
```

---

## Error Handling

### Try-Except Pattern

```python
from opensecureconf_client import (
    OpenSecureConfError,
    ConfigurationNotFoundError,
    ConfigurationExistsError,
    AuthenticationError
)

try:
    config = client.read('nonexistent', 'production')
except ConfigurationNotFoundError as e:
    print('Configuration not found, using default')
    # Use default configuration
except AuthenticationError as e:
    print('Authentication failed:', e)
except OpenSecureConfError as e:
    print('API Error:', e)
except Exception as e:
    print('Unexpected error:', e)
```

### Validation Errors

```python
try:
    # Missing environment
    client.create('key', 'value', '', 'category')
except ValueError as e:
    print('Validation failed:', e)
    # Error: Environment is required and must be a non-empty string

try:
    # Invalid user key
    client = OpenSecureConfClient(
        base_url='http://localhost:9000',
        user_key='short'  # Too short
    )
except ValueError as e:
    print('Client creation failed:', e)
    # Error: User key must be at least 8 characters long
```

### Network Errors

```python
import requests

try:
    client = OpenSecureConfClient(
        base_url='http://unreachable-server:9000',
        user_key='my-key',
        timeout=5
    )

    client.get_service_info()
except ConnectionError as e:
    print('Connection error:', e)
except requests.exceptions.Timeout as e:
    print('Request timeout:', e)
except OpenSecureConfError as e:
    print('API error:', e)
```

### Context Manager for Auto-Cleanup

```python
with OpenSecureConfClient(
    base_url='http://localhost:9000',
    user_key='my-key'
) as client:
    config = client.read('database', 'production')
    print(config)
# Session automatically closed
```

---

## Production Usage

### Flask Integration

```python
from flask import Flask, jsonify
from opensecureconf_client import OpenSecureConfClient
import os

app = Flask(__name__)
client = OpenSecureConfClient(
    base_url=os.getenv('OSC_URL'),
    user_key=os.getenv('OSC_USER_KEY'),
    api_key=os.getenv('OSC_API_KEY')
)

# Load configuration on startup
app_config = {}

def load_config():
    global app_config
    try:
        config = client.read('app_settings', 'production')
        app_config = config['value']
        print('Configuration loaded')
    except Exception as e:
        print(f'Failed to load config: {e}')
        exit(1)

@app.route('/config')
def get_config():
    return jsonify(app_config)

@app.route('/config/reload', methods=['POST'])
def reload_config():
    try:
        load_config()
        return jsonify({'message': 'Configuration reloaded'})
    except Exception as e:
        return jsonify({'error': str(e)}), 500

if __name__ == '__main__':
    load_config()
    app.run(port=3000)
```

### Real-Time Config Updates with Flask

```python
from flask import Flask
from opensecureconf_client import OpenSecureConfClient, SSEClient
import asyncio
import threading

app = Flask(__name__)
app_config = {}

class ConfigService:
    def __init__(self):
        self.client = OpenSecureConfClient(
            base_url=os.getenv('OSC_URL'),
            user_key=os.getenv('OSC_USER_KEY')
        )
        self.sse = None

    def load_config(self):
        global app_config
        configs = self.client.list_all(environment='production')
        for config in configs:
            app_config[config['key']] = config['value']
        print(f"Loaded {len(configs)} configurations")

    async def reload_key(self, key: str):
        global app_config
        config = self.client.read(key, 'production')
        app_config[key] = config['value']
        print(f"Reloaded {key}")

    async def start_sse(self):
        async def on_event(event):
            if event.event_type in ['updated', 'created']:
                print(f"Config {event.key} {event.event_type}")
                await self.reload_key(event.key)

        self.sse = SSEClient(
            base_url=os.getenv('OSC_URL'),
            environment='production',
            on_event=on_event
        )

        async with self.sse:
            await self.sse.connect()
            while True:
                await asyncio.sleep(1)

    def run_sse_thread(self):
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        loop.run_until_complete(self.start_sse())

# Initialize service
config_service = ConfigService()
config_service.load_config()

# Start SSE in background thread
sse_thread = threading.Thread(target=config_service.run_sse_thread, daemon=True)
sse_thread.start()

@app.route('/config/<key>')
def get_config_key(key):
    if key in app_config:
        return {'key': key, 'value': app_config[key]}
    return {'error': 'Configuration not found'}, 404

if __name__ == '__main__':
    app.run(port=3000)
```

### Django Integration

```python
# settings.py
from opensecureconf_client import OpenSecureConfClient
import os

OSC_CLIENT = OpenSecureConfClient(
    base_url=os.getenv('OSC_URL'),
    user_key=os.getenv('OSC_USER_KEY'),
    api_key=os.getenv('OSC_API_KEY')
)

def load_config_from_osc(key: str, environment: str = 'production'):
    """Helper to load config from OpenSecureConf"""
    try:
        config = OSC_CLIENT.read(key, environment)
        return config['value']
    except Exception as e:
        print(f"Failed to load {key}: {e}")
        return None

# Load database config
db_config = load_config_from_osc('database', 'production')
if db_config:
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': db_config['name'],
            'USER': db_config['username'],
            'PASSWORD': db_config['password'],
            'HOST': db_config['host'],
            'PORT': db_config['port'],
        }
    }

# views.py
from django.http import JsonResponse
from django.conf import settings

def reload_config(request):
    try:
        # Reload specific config
        db_config = settings.OSC_CLIENT.read('database', 'production')
        return JsonResponse({'message': 'Config reloaded', 'config': db_config})
    except Exception as e:
        return JsonResponse({'error': str(e)}, status=500)
```

### Health Checks

```python
def health_check():
    """Comprehensive health check"""
    try:
        # Check if server is reachable
        if not client.ping():
            return False, "Server unreachable"

        # Check service info
        info = client.get_service_info()
        print(f"Service version: {info.get('version')}")

        # Check cluster status
        cluster_status = client.get_cluster_status()
        print(f"Cluster mode: {cluster_status.get('mode')}")
        print(f"Healthy nodes: {cluster_status['healthy_nodes']}/{cluster_status['total_nodes']}")

        return True, "All checks passed"
    except Exception as e:
        return False, str(e)

# Run health check
healthy, message = health_check()
print(f"Health: {'✅' if healthy else '❌'} {message}")

# Periodic health checks
import time
import threading

def periodic_health_check(interval=60):
    while True:
        healthy, message = health_check()
        if not healthy:
            print(f"⚠️ Health check failed: {message}")
        time.sleep(interval)

# Start in background
health_thread = threading.Thread(target=periodic_health_check, daemon=True)
health_thread.start()
```

---

## Advanced Patterns

### Configuration Factory with Type Hints

```python
from typing import TypedDict
from opensecureconf_client import OpenSecureConfClient

class DatabaseConfig(TypedDict):
    host: str
    port: int
    username: str
    password: str

class ApiConfig(TypedDict):
    url: str
    timeout: int
    retries: int

class ConfigFactory:
    def __init__(self, client: OpenSecureConfClient):
        self.client = client

    def get_database_config(self, env: str) -> DatabaseConfig:
        config = self.client.read('database', env)
        return config['value']

    def get_api_config(self, env: str) -> ApiConfig:
        config = self.client.read('api_settings', env)
        return config['value']

factory = ConfigFactory(client)
db_config = factory.get_database_config('production')
print(f"Database: {db_config['host']}:{db_config['port']}")
```

### Configuration Cache

```python
import time
from typing import Dict, Any, Optional

class CachedConfigClient:
    def __init__(self, client: OpenSecureConfClient, cache_ttl: int = 60):
        self.client = client
        self.cache: Dict[str, Dict[str, Any]] = {}
        self.cache_ttl = cache_ttl

    def read(self, key: str, environment: str):
        cache_key = f"{key}@{environment}"
        cached = self.cache.get(cache_key)

        if cached and cached['expiry'] > time.time():
            print(f"Cache hit: {cache_key}")
            return cached['value']

        print(f"Cache miss: {cache_key}")
        config = self.client.read(key, environment)

        self.cache[cache_key] = {
            'value': config,
            'expiry': time.time() + self.cache_ttl
        }

        return config

    def invalidate(self, key: str, environment: str):
        cache_key = f"{key}@{environment}"
        if cache_key in self.cache:
            del self.cache[cache_key]

    def clear(self):
        self.cache.clear()

# Usage
cached_client = CachedConfigClient(client, cache_ttl=60)
config = cached_client.read('database', 'production')  # Cache miss
config = cached_client.read('database', 'production')  # Cache hit
```

### Retry Decorator

```python
import time
from functools import wraps

def retry(max_attempts=3, delay=1, backoff=2):
    """Retry decorator with exponential backoff"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            attempt = 1
            current_delay = delay

            while attempt <= max_attempts:
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"Attempt {attempt} failed: {e}")
                    print(f"Retrying in {current_delay}s...")
                    time.sleep(current_delay)
                    current_delay *= backoff
                    attempt += 1
        return wrapper
    return decorator

# Usage
@retry(max_attempts=3, delay=1, backoff=2)
def get_config(key: str, env: str):
    return client.read(key, env)

config = get_config('database', 'production')
```

### Configuration Watcher (SSE Integration)

```python
import asyncio
from typing import Callable, Dict, Any
from opensecureconf_client import SSEClient, SSEEventData

class ConfigWatcher:
    def __init__(self, base_url: str, environment: str):
        self.base_url = base_url
        self.environment = environment
        self.callbacks: Dict[str, Callable] = {}
        self.sse: SSEClient = None

    def watch(self, key: str, callback: Callable[[Any], None]):
        """Register callback for specific key"""
        self.callbacks[key] = callback

    async def on_event(self, event: SSEEventData):
        if event.key and event.key in self.callbacks:
            self.callbacks[event.key](event)

    async def start(self):
        """Start watching for changes"""
        self.sse = SSEClient(
            base_url=self.base_url,
            environment=self.environment,
            on_event=self.on_event
        )

        async with self.sse:
            await self.sse.connect()
            while True:
                await asyncio.sleep(1)

# Usage
async def main():
    watcher = ConfigWatcher('http://localhost:9000', 'production')

    # Register callbacks
    watcher.watch('database', lambda e: print(f"Database changed: {e.event_type}"))
    watcher.watch('api_url', lambda e: print(f"API URL changed: {e.event_type}"))

    await watcher.start()

asyncio.run(main())
```

---

## Testing

### Mock Client for Unit Tests

```python
from typing import Dict, Any, Optional

class MockOpenSecureConfClient:
    def __init__(self):
        self.configs: Dict[str, Any] = {}

    def create(self, key: str, value: Any, environment: str, category: Optional[str] = None):
        full_key = f"{key}@{environment}"
        self.configs[full_key] = {
            'key': key,
            'value': value,
            'environment': environment,
            'category': category
        }
        return self.configs[full_key]

    def read(self, key: str, environment: str):
        full_key = f"{key}@{environment}"
        if full_key not in self.configs:
            raise Exception('Configuration not found')
        return self.configs[full_key]

    def update(self, key: str, environment: str, value: Any, category: Optional[str] = None):
        full_key = f"{key}@{environment}"
        if full_key not in self.configs:
            raise Exception('Configuration not found')
        self.configs[full_key]['value'] = value
        if category:
            self.configs[full_key]['category'] = category
        return self.configs[full_key]

    def delete(self, key: str, environment: str):
        full_key = f"{key}@{environment}"
        if full_key in self.configs:
            del self.configs[full_key]
        return {'message': 'Deleted'}

    def list_all(self, category: Optional[str] = None, environment: Optional[str] = None):
        results = []
        for config in self.configs.values():
            if category and config.get('category') != category:
                continue
            if environment and config.get('environment') != environment:
                continue
            results.append(config)
        return results

# Usage in tests
def test_config_operations():
    mock_client = MockOpenSecureConfClient()

    # Test create
    config = mock_client.create('test', {'foo': 'bar'}, 'test')
    assert config['key'] == 'test'
    assert config['value'] == {'foo': 'bar'}

    # Test read
    config = mock_client.read('test', 'test')
    assert config['value'] == {'foo': 'bar'}

    # Test update
    config = mock_client.update('test', 'test', {'foo': 'baz'})
    assert config['value'] == {'foo': 'baz'}

    # Test delete
    mock_client.delete('test', 'test')
    try:
        mock_client.read('test', 'test')
        assert False, "Should have raised exception"
    except:
        pass

test_config_operations()
print("All tests passed!")
```

### Pytest Integration

```python
import pytest
from opensecureconf_client import OpenSecureConfClient

@pytest.fixture
def mock_client():
    return MockOpenSecureConfClient()

@pytest.fixture
def real_client():
    return OpenSecureConfClient(
        base_url='http://localhost:9000',
        user_key='test-key-for-testing-12345'
    )

def test_create_config(mock_client):
    config = mock_client.create('test', 'value', 'test')
    assert config['key'] == 'test'
    assert config['value'] == 'value'

def test_read_config(mock_client):
    mock_client.create('test', 'value', 'test')
    config = mock_client.read('test', 'test')
    assert config['value'] == 'value'

@pytest.mark.integration
def test_real_client_connection(real_client):
    # This requires running OpenSecureConf server
    info = real_client.get_service_info()
    assert 'version' in info
```

---

## Complete Application Example

```python
from opensecureconf_client import OpenSecureConfClient, SSEClient
from flask import Flask, jsonify
import asyncio
import threading
import signal
import sys

class Application:
    def __init__(self):
        self.client = OpenSecureConfClient(
            base_url=os.getenv('OSC_URL', 'http://localhost:9000'),
            user_key=os.getenv('OSC_USER_KEY'),
            api_key=os.getenv('OSC_API_KEY')
        )

        self.config = {}
        self.app = Flask(__name__)
        self.sse = None
        self.sse_thread = None

    def init(self):
        """Initialize application"""
        # Load configuration
        self.load_configuration()

        # Setup Flask routes
        self.setup_routes()

        # Start SSE in background
        self.start_sse()

        # Setup signal handlers
        signal.signal(signal.SIGTERM, self.shutdown)
        signal.signal(signal.SIGINT, self.shutdown)

    def load_configuration(self):
        """Load all configurations"""
        environment = os.getenv('ENV', 'development')
        configs = self.client.list_all(environment=environment)

        for config in configs:
            self.config[config['key']] = config['value']

        print(f"Loaded {len(configs)} configurations for {environment}")

    def start_sse(self):
        """Start SSE in background thread"""
        def run_sse():
            loop = asyncio.new_event_loop()
            asyncio.set_event_loop(loop)
            loop.run_until_complete(self.sse_loop())

        self.sse_thread = threading.Thread(target=run_sse, daemon=True)
        self.sse_thread.start()

    async def sse_loop(self):
        """SSE event loop"""
        environment = os.getenv('ENV', 'development')

        async def on_event(event):
            if event.event_type in ['updated', 'created']:
                print(f"Config {event.key} {event.event_type}, reloading...")
                config = self.client.read(event.key, environment)
                self.config[event.key] = config['value']
                print(f"Reloaded {event.key}")
            elif event.event_type == 'deleted':
                print(f"Config {event.key} deleted")
                if event.key in self.config:
                    del self.config[event.key]

        self.sse = SSEClient(
            base_url=os.getenv('OSC_URL', 'http://localhost:9000'),
            environment=environment,
            on_event=on_event
        )

        async with self.sse:
            await self.sse.connect()
            while True:
                await asyncio.sleep(1)

    def setup_routes(self):
        """Setup Flask routes"""
        @self.app.route('/health')
        def health():
            return jsonify({
                'status': 'healthy',
                'config_keys': list(self.config.keys())
            })

        @self.app.route('/config/<key>')
        def get_config(key):
            if key in self.config:
                return jsonify({'key': key, 'value': self.config[key]})
            return jsonify({'error': 'Configuration not found'}), 404

        @self.app.route('/config')
        def list_configs():
            return jsonify(self.config)

    def run(self):
        """Start the application"""
        port = self.config.get('server', {}).get('port', 3000)
        self.app.run(host='0.0.0.0', port=port)

    def shutdown(self, signum, frame):
        """Graceful shutdown"""
        print('Shutting down...')
        if self.sse:
            # SSE client will be cleaned up automatically
            pass
        sys.exit(0)

# Start application
if __name__ == '__main__':
    app = Application()
    app.init()
    app.run()
```

---

## Backup & Restore (Advanced)

### Automated Backup Script

```python
from opensecureconf_client import OpenSecureConfClient
from datetime import datetime
import os

def create_backup(client: OpenSecureConfClient, backup_dir: str, password: str):
    """Create timestamped backup"""
    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    filename = f"backup_{timestamp}.json"
    filepath = os.path.join(backup_dir, filename)

    # Create backup
    backup = client.create_backup(password)

    # Save to file
    import json
    with open(filepath, 'w') as f:
        json.dump(backup, f, indent=2)

    print(f"Backup created: {filepath}")
    print(f"Total configs: {backup['total_configs']}")

    return filepath

def restore_backup(client: OpenSecureConfClient, filepath: str, password: str, overwrite: bool = False):
    """Restore from backup file"""
    import json

    with open(filepath, 'r') as f:
        backup = json.load(f)

    result = client.import_backup(
        backup['backup_data'],
        password,
        overwrite
    )

    print(f"Imported: {result['imported_count']}")
    print(f"Skipped: {result.get('skipped_count', 0)}")

    if result.get('errors'):
        print(f"Errors: {len(result['errors'])}")
        for error in result['errors']:
            print(f"  - {error['key']}: {error['error']}")

    return result

# Usage
client = OpenSecureConfClient(
    base_url='http://localhost:9000',
    user_key='my-secret-key'
)

# Create backup
backup_file = create_backup(client, './backups', 'backup-password-123')

# Restore backup
restore_backup(client, backup_file, 'backup-password-123', overwrite=False)
```

---

## References

- [Python Client API Documentation](API-Reference)
- [Configuration Guide](Configuration)
- [Server-Sent Events](Server-Sent-Events)
- [Backup & Restore](Backup-and-Restore)
