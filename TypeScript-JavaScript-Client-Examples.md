# TypeScript/JavaScript Client Examples

Complete examples for using the OpenSecureConf TypeScript/JavaScript client in various scenarios.

## Installation

### Node.js

```bash
npm install opensecureconf-client
# or
yarn add opensecureconf-client
# or
pnpm add opensecureconf-client
```

### Browser (ES Modules)

```html
<script type="module">
  import { OpenSecureConfClient } from './dist/index.js';

  const client = new OpenSecureConfClient({
    baseUrl: 'https://config.example.com',
    userKey: 'your-secret-key'
  });
</script>
```

### SSE Support (Node.js only)

```bash
# For SSE in Node.js, install eventsource
npm install eventsource
```

---

## Basic Setup

### HTTP Connection

```typescript
import { OpenSecureConfClient } from 'opensecureconf-client';

const client = new OpenSecureConfClient({
  baseUrl: 'http://localhost:9000',
  userKey: 'my-secret-encryption-key-12345',
  timeout: 30000  // 30 seconds
});
```

### HTTPS with Valid Certificate

```typescript
const client = new OpenSecureConfClient({
  baseUrl: 'https://config.example.com',
  userKey: 'my-secret-key',
  apiKey: 'optional-api-key-for-auth'
});
```

### HTTPS with Self-Signed Certificate (Node.js)

```typescript
const client = new OpenSecureConfClient({
  baseUrl: 'https://localhost:9443',
  userKey: 'my-secret-key',
  rejectUnauthorized: false  // Only for development!
});
```

---

## Basic CRUD Operations

### Create Configuration

```typescript
// Object value
const dbConfig = await client.create(
  'database',
  {
    host: 'localhost',
    port: 5432,
    username: 'admin',
    password: 'secret123'
  },
  'production',
  'config'
);

console.log(dbConfig);
// {
//   id: 1,
//   key: 'database',
//   value: { host: 'localhost', port: 5432, ... },
//   environment: 'production',
//   category: 'config'
// }

// String value
await client.create('api_token', 'secret-token-123', 'staging', 'auth');

// Number value
await client.create('max_retries', 3, 'production', 'settings');

// Boolean value
await client.create('debug_mode', false, 'production');

// Array value
await client.create('allowed_ips', ['192.168.1.1', '10.0.0.1'], 'production', 'security');
```

### Read Configuration

```typescript
const config = await client.read('database', 'production');

console.log(config.value.host);  // 'localhost'
console.log(config.value.port);  // 5432
console.log(config.environment); // 'production'
```

### Update Configuration

```typescript
// Update value only
await client.update(
  'database',
  'production',
  {
    host: 'db.prod.com',
    port: 5432,
    username: 'admin',
    password: 'new-password'
  }
);

// Update value and category
await client.update(
  'api_token',
  'staging',
  'new-token-456',
  'authentication'
);
```

### Delete Configuration

```typescript
await client.delete('temp_config', 'development');
console.log('Configuration deleted');
```

### List Configurations

```typescript
// List all
const allConfigs = await client.list();
console.log(`Total configs: ${allConfigs.length}`);

// Filter by environment
const prodConfigs = await client.list({ environment: 'production' });

// Filter by category
const dbConfigs = await client.list({ category: 'database' });

// Filter by both
const configs = await client.list({
  category: 'database',
  environment: 'production'
});

// Iterate through results
for (const config of configs) {
  console.log(`${config.key}: ${JSON.stringify(config.value)}`);
}
```

---

## Multi-Environment Usage

### Same Key, Different Environments

```typescript
// Create database config for each environment
await client.create('database', {
  host: 'db.prod.com',
  port: 5432
}, 'production', 'config');

await client.create('database', {
  host: 'db.staging.com',
  port: 5432
}, 'staging', 'config');

await client.create('database', {
  host: 'localhost',
  port: 5432
}, 'development', 'config');

// Read from specific environment
const prodDb = await client.read('database', 'production');
const stagingDb = await client.read('database', 'staging');
const devDb = await client.read('database', 'development');

console.log('Production DB:', prodDb.value.host);  // db.prod.com
console.log('Staging DB:', stagingDb.value.host);  // db.staging.com
console.log('Development DB:', devDb.value.host);  // localhost
```

### Environment-Based Configuration Loading

```typescript
class ConfigManager {
  private client: OpenSecureConfClient;
  private environment: string;

  constructor(environment: string) {
    this.environment = environment;
    this.client = new OpenSecureConfClient({
      baseUrl: process.env.OSC_URL || 'http://localhost:9000',
      userKey: process.env.OSC_USER_KEY!,
      apiKey: process.env.OSC_API_KEY
    });
  }

  async getConfig(key: string) {
    return await this.client.read(key, this.environment);
  }

  async getDatabaseConfig() {
    const config = await this.getConfig('database');
    return config.value;
  }

  async getApiConfig() {
    const config = await this.getConfig('api_settings');
    return config.value;
  }
}

// Usage
const configManager = new ConfigManager('production');
const dbConfig = await configManager.getDatabaseConfig();

console.log(`Connecting to ${dbConfig.host}:${dbConfig.port}`);
```

---

## Utility Methods

### Check if Configuration Exists

```typescript
const exists = await client.exists('database', 'production');

if (exists) {
  console.log('Configuration exists');
} else {
  console.log('Configuration not found');
}
```

### Count Configurations

```typescript
// Total count
const total = await client.count();
console.log(`Total configurations: ${total}`);

// Count by environment
const prodCount = await client.count({ environment: 'production' });
console.log(`Production configs: ${prodCount}`);

// Count by category and environment
const dbProdCount = await client.count({
  category: 'database',
  environment: 'production'
});
console.log(`Database configs in production: ${dbProdCount}`);
```

### List Categories and Environments

```typescript
// Get all categories
const categories = await client.listCategories();
console.log('Categories:', categories);
// ['database', 'api', 'settings', 'auth']

// Get all environments
const environments = await client.listEnvironments();
console.log('Environments:', environments);
// ['development', 'production', 'staging']
```

---

## Bulk Operations

### Bulk Create

```typescript
const configs = [
  {
    key: 'db_host',
    value: 'localhost',
    environment: 'production',
    category: 'database'
  },
  {
    key: 'db_port',
    value: 5432,
    environment: 'production',
    category: 'database'
  },
  {
    key: 'api_url',
    value: 'https://api.example.com',
    environment: 'production',
    category: 'api'
  }
];

const results = await client.bulkCreate(configs);
console.log(`Created ${results.length} configurations`);

// With error handling
const resultsWithErrors = await client.bulkCreate(configs, true); // ignoreErrors = true
```

### Bulk Read

```typescript
const items = [
  { key: 'database', environment: 'production' },
  { key: 'api_url', environment: 'production' },
  { key: 'cache_ttl', environment: 'production' }
];

const configs = await client.bulkRead(items);

for (const config of configs) {
  console.log(`${config.key}: ${JSON.stringify(config.value)}`);
}

// Ignore missing keys
const configsIgnoreErrors = await client.bulkRead(items, true);
```

### Bulk Delete

```typescript
const itemsToDelete = [
  { key: 'temp1', environment: 'development' },
  { key: 'temp2', environment: 'development' },
  { key: 'temp3', environment: 'staging' }
];

const result = await client.bulkDelete(itemsToDelete);

console.log(`Deleted: ${result.deleted.length}`);
console.log(`Failed: ${result.failed.length}`);

// Check failures
for (const failed of result.failed) {
  console.error(`Failed to delete ${failed.key}: ${failed.error}`);
}
```

---

## Real-Time Events (SSE)

### Basic SSE Subscription

```typescript
// Create SSE client
const sse = client.createSSEClient({
  environment: 'production',
  onEvent: (event) => {
    console.log(`Event: ${event.event_type}`);
    console.log(`Key: ${event.key}@${event.environment}`);
  },
  onError: (error) => {
    console.error('SSE Error:', error);
  },
  onConnected: (subscriptionId) => {
    console.log('Connected! Subscription ID:', subscriptionId);
  }
});

// Connect
sse.connect();

// Later: disconnect
sse.disconnect();
```

### SSE with Specific Filters

```typescript
// Subscribe to specific key
const sse = client.createSSEClient({
  key: 'database',
  environment: 'production',
  onEvent: (event) => {
    console.log(`Database config ${event.event_type}`);
  }
});

// Subscribe to category
const sse2 = client.createSSEClient({
  category: 'database',
  environment: 'production',
  onEvent: (event) => {
    console.log(`Database category event: ${event.key}`);
  }
});

sse.connect();
sse2.connect();
```

### SSE with Async Event Handler

```typescript
const sse = client.createSSEClient({
  environment: 'production',
  onEvent: async (event) => {
    if (event.event_type === 'updated') {
      // Reload configuration
      const config = await client.read(event.key!, event.environment!);
      console.log(`Reloaded ${event.key}:`, config.value);

      // Apply new configuration to application
      await applyConfiguration(config);
    }
  }
});

async function applyConfiguration(config: any) {
  // Your application logic
  console.log('Applying new configuration...');
}

sse.connect();
```

### SSE Auto-Reconnection

```typescript
const sse = client.createSSEClient({
  environment: 'production',
  onEvent: (event) => console.log(event),
  autoReconnect: true,
  maxReconnectAttempts: -1,  // Infinite reconnection
  reconnectDelay: 5000,       // 5 seconds
  reconnectBackoff: 2.0,      // Exponential backoff
  maxReconnectDelay: 60000    // Max 60 seconds
});

sse.connect();
```

### SSE Statistics

```typescript
const sse = client.createSSEClient({
  environment: 'production',
  onEvent: (event) => console.log(event)
});

sse.connect();

// Check statistics periodically
setInterval(() => {
  const stats = sse.getStatistics();

  console.log('=== SSE Statistics ===');
  console.log(`Events received: ${stats.eventsReceived}`);
  console.log(`Events by type:`, stats.eventsByType);
  console.log(`Reconnections: ${stats.reconnections}`);
  console.log(`Uptime: ${stats.uptimeSeconds} seconds`);
  console.log(`Errors: ${stats.errors}`);
}, 60000);
```

### SSE with Connection Monitoring

```typescript
const sse = client.createSSEClient({
  environment: 'production',
  onEvent: (event) => {
    console.log(`[${new Date().toISOString()}] ${event.event_type}: ${event.key}`);
  },
  onConnected: (subscriptionId) => {
    console.log('✅ Connected to SSE stream');
    console.log('Subscription ID:', subscriptionId);
  },
  onError: (error) => {
    console.error('❌ SSE connection error:', error.message);
  }
});

sse.connect();

// Monitor connection status
setInterval(() => {
  if (sse.getConnectionStatus()) {
    console.log('✅ SSE connection active');
  } else {
    console.log('❌ SSE connection lost');
  }
}, 30000);
```

---

## Backup & Restore

### Create Backup

```typescript
// Full backup
const backup = await client.createBackup('my-secure-backup-password-123');

console.log('Backup ID:', backup.backup_id);
console.log('Total configs:', backup.total_configs);
console.log('Timestamp:', backup.backup_timestamp);
console.log('Encrypted data:', backup.backup_data);

// Save to file (Node.js only)
import * as fs from 'fs';
fs.writeFileSync(
  `backup-${Date.now()}.json`,
  JSON.stringify(backup, null, 2)
);
```

### Backup Specific Environment

```typescript
// Backup only production
const prodBackup = await client.createBackup('password123', {
  environment: 'production'
});

// Backup specific category
const dbBackup = await client.createBackup('password123', {
  category: 'database'
});

// Backup both filters
const backup = await client.createBackup('password123', {
  category: 'database',
  environment: 'production'
});
```

### Import Backup

```typescript
// Import without overwriting
const result = await client.importBackup(
  backup.backup_data,
  'my-secure-backup-password-123',
  false  // overwrite = false
);

console.log(`Imported: ${result.imported_count}`);
console.log(`Skipped: ${result.skipped_count}`);

if (result.errors && result.errors.length > 0) {
  console.log('Errors:', result.errors);
}

// Import with overwrite
const resultOverwrite = await client.importBackup(
  backup.backup_data,
  'my-secure-backup-password-123',
  true  // overwrite = true
);
```

### Backup/Restore with File (Node.js)

```typescript
import * as fs from 'fs';

// Backup to file
const backup = await client.backupToFile(
  'password123',
  './backups/full-backup.json'
);
console.log('Backup saved to file');

// Restore from file
const result = await client.importFromFile(
  'password123',
  './backups/full-backup.json',
  false  // overwrite
);
console.log(`Restored ${result.imported_count} configurations`);
```

---

## Error Handling

### Try-Catch Pattern

```typescript
import { 
  OpenSecureConfError, 
  ConfigurationNotFoundError 
} from 'opensecureconf-client';

try {
  const config = await client.read('nonexistent', 'production');
} catch (error) {
  if (error instanceof ConfigurationNotFoundError) {
    console.log('Configuration not found, using default');
    // Use default configuration
  } else if (error instanceof OpenSecureConfError) {
    console.error('API Error:', error.statusCode, error.message);
    console.error('Details:', error.detail);
  } else {
    console.error('Unexpected error:', error);
  }
}
```

### Validation Errors

```typescript
try {
  // Missing environment
  await client.create('key', 'value', '', 'category');
} catch (error) {
  console.error('Validation failed:', error.message);
  // Error: environment is required
}

try {
  // Invalid user key
  const client = new OpenSecureConfClient({
    baseUrl: 'http://localhost:9000',
    userKey: 'short'  // Too short
  });
} catch (error) {
  console.error('Client creation failed:', error.message);
  // Error: userKey must be at least 8 characters long
}
```

### Network Errors

```typescript
try {
  const client = new OpenSecureConfClient({
    baseUrl: 'http://unreachable-server:9000',
    userKey: 'my-key',
    timeout: 5000
  });

  await client.getInfo();
} catch (error) {
  if (error instanceof OpenSecureConfError) {
    if (error.statusCode === 408) {
      console.error('Request timeout');
    } else if (error.statusCode === 0) {
      console.error('Network error:', error.detail);
    }
  }
}
```

### SSL/TLS Errors

```typescript
try {
  const client = new OpenSecureConfClient({
    baseUrl: 'https://self-signed.example.com',
    userKey: 'my-key'
  });

  await client.getInfo();
} catch (error) {
  if (error instanceof OpenSecureConfError && 
      error.message.includes('SSL')) {
    console.error('SSL Error:', error.message);
    console.log('Hint:', error.detail);
    // For development, use: rejectUnauthorized: false
  }
}
```

---

## Production Usage

### Express.js Integration

```typescript
import express from 'express';
import { OpenSecureConfClient } from 'opensecureconf-client';

const app = express();
const client = new OpenSecureConfClient({
  baseUrl: process.env.OSC_URL!,
  userKey: process.env.OSC_USER_KEY!,
  apiKey: process.env.OSC_API_KEY
});

// Load configuration on startup
let appConfig: any;

async function loadConfig() {
  try {
    const config = await client.read('app_settings', 'production');
    appConfig = config.value;
    console.log('Configuration loaded');
  } catch (error) {
    console.error('Failed to load config:', error);
    process.exit(1);
  }
}

// Endpoint to get current config
app.get('/config', (req, res) => {
  res.json(appConfig);
});

// Endpoint to reload config
app.post('/config/reload', async (req, res) => {
  try {
    await loadConfig();
    res.json({ message: 'Configuration reloaded' });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Start server
loadConfig().then(() => {
  app.listen(3000, () => {
    console.log('Server running on port 3000');
  });
});
```

### Real-Time Config Updates

```typescript
import { OpenSecureConfClient } from 'opensecureconf-client';

class ConfigService {
  private client: OpenSecureConfClient;
  private config: any = {};
  private sse: any;

  constructor() {
    this.client = new OpenSecureConfClient({
      baseUrl: process.env.OSC_URL!,
      userKey: process.env.OSC_USER_KEY!
    });
  }

  async init() {
    // Load initial configuration
    await this.loadConfig();

    // Subscribe to real-time updates
    this.sse = this.client.createSSEClient({
      environment: 'production',
      onEvent: async (event) => {
        if (event.event_type === 'updated' || event.event_type === 'created') {
          console.log(`Configuration ${event.key} ${event.event_type}`);
          await this.reloadKey(event.key!);
        }
      }
    });

    this.sse.connect();
  }

  async loadConfig() {
    const configs = await this.client.list({ environment: 'production' });
    for (const config of configs) {
      this.config[config.key] = config.value;
    }
    console.log('Configuration loaded:', Object.keys(this.config));
  }

  async reloadKey(key: string) {
    const config = await this.client.read(key, 'production');
    this.config[key] = config.value;
    console.log(`Reloaded ${key}`);
  }

  get(key: string) {
    return this.config[key];
  }

  async close() {
    if (this.sse) {
      this.sse.disconnect();
    }
  }
}

// Usage
const configService = new ConfigService();
await configService.init();

// Access configuration
const dbConfig = configService.get('database');
console.log(`Database: ${dbConfig.host}:${dbConfig.port}`);

// Configuration automatically reloads on changes
```

### Health Checks

```typescript
async function healthCheck() {
  try {
    // Check API health
    const health = await client.healthCheck();
    console.log('API Status:', health.status);

    // Check cluster status
    const clusterStatus = await client.getClusterStatus();
    console.log('Cluster Mode:', clusterStatus.mode);
    console.log('Healthy Nodes:', 
      `${clusterStatus.healthy_nodes}/${clusterStatus.total_nodes}`);

    return true;
  } catch (error) {
    console.error('Health check failed:', error);
    return false;
  }
}

// Run health check periodically
setInterval(healthCheck, 60000);
```

---

## Advanced Patterns

### Configuration Factory

```typescript
interface DatabaseConfig {
  host: string;
  port: number;
  username: string;
  password: string;
}

interface ApiConfig {
  url: string;
  timeout: number;
  retries: number;
}

class ConfigFactory {
  constructor(private client: OpenSecureConfClient) {}

  async getDatabaseConfig(env: string): Promise<DatabaseConfig> {
    const config = await this.client.read('database', env);
    return config.value as DatabaseConfig;
  }

  async getApiConfig(env: string): Promise<ApiConfig> {
    const config = await this.client.read('api_settings', env);
    return config.value as ApiConfig;
  }
}

const factory = new ConfigFactory(client);
const dbConfig = await factory.getDatabaseConfig('production');
```

### Configuration Cache

```typescript
class CachedConfigClient {
  private cache = new Map<string, { value: any, expiry: number }>();
  private cacheTTL = 60000; // 60 seconds

  constructor(private client: OpenSecureConfClient) {}

  async read(key: string, environment: string) {
    const cacheKey = `${key}@${environment}`;
    const cached = this.cache.get(cacheKey);

    if (cached && cached.expiry > Date.now()) {
      console.log(`Cache hit: ${cacheKey}`);
      return cached.value;
    }

    console.log(`Cache miss: ${cacheKey}`);
    const config = await this.client.read(key, environment);

    this.cache.set(cacheKey, {
      value: config,
      expiry: Date.now() + this.cacheTTL
    });

    return config;
  }

  invalidate(key: string, environment: string) {
    const cacheKey = `${key}@${environment}`;
    this.cache.delete(cacheKey);
  }
}

const cachedClient = new CachedConfigClient(client);
const config = await cachedClient.read('database', 'production');
```

### Retry Logic

```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  delay = 1000
): Promise<T> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt === maxRetries) {
        throw error;
      }
      console.log(`Attempt ${attempt} failed, retrying in ${delay}ms...`);
      await new Promise(resolve => setTimeout(resolve, delay));
      delay *= 2; // Exponential backoff
    }
  }
  throw new Error('Max retries exceeded');
}

// Usage
const config = await withRetry(
  () => client.read('database', 'production'),
  3,
  1000
);
```

---

## Testing

### Mock Client for Tests

```typescript
interface MockConfig {
  [key: string]: any;
}

class MockOpenSecureConfClient {
  private configs: MockConfig = {};

  async create(key: string, value: any, environment: string, category?: string) {
    const fullKey = `${key}@${environment}`;
    this.configs[fullKey] = { key, value, environment, category };
    return this.configs[fullKey];
  }

  async read(key: string, environment: string) {
    const fullKey = `${key}@${environment}`;
    if (!this.configs[fullKey]) {
      throw new Error('Configuration not found');
    }
    return this.configs[fullKey];
  }

  async update(key: string, environment: string, value: any, category?: string) {
    const fullKey = `${key}@${environment}`;
    if (!this.configs[fullKey]) {
      throw new Error('Configuration not found');
    }
    this.configs[fullKey].value = value;
    if (category) this.configs[fullKey].category = category;
    return this.configs[fullKey];
  }
}

// Usage in tests
const mockClient = new MockOpenSecureConfClient();
await mockClient.create('test', { foo: 'bar' }, 'test');
const config = await mockClient.read('test', 'test');
```

---

## Complete Application Example

```typescript
import { OpenSecureConfClient } from 'opensecureconf-client';
import express from 'express';

class Application {
  private client: OpenSecureConfClient;
  private sse: any;
  private config: any = {};
  private app: express.Application;

  constructor() {
    this.client = new OpenSecureConfClient({
      baseUrl: process.env.OSC_URL || 'http://localhost:9000',
      userKey: process.env.OSC_USER_KEY!,
      apiKey: process.env.OSC_API_KEY
    });

    this.app = express();
  }

  async init() {
    // Load configuration
    await this.loadConfiguration();

    // Setup real-time updates
    this.setupSSE();

    // Setup routes
    this.setupRoutes();

    // Start server
    this.start();
  }

  async loadConfiguration() {
    const environment = process.env.NODE_ENV || 'development';
    const configs = await this.client.list({ environment });

    for (const config of configs) {
      this.config[config.key] = config.value;
    }

    console.log(`Loaded ${configs.length} configurations for ${environment}`);
  }

  setupSSE() {
    const environment = process.env.NODE_ENV || 'development';

    this.sse = this.client.createSSEClient({
      environment,
      onEvent: async (event) => {
        if (event.event_type === 'updated' || event.event_type === 'created') {
          console.log(`Config ${event.key} ${event.event_type}, reloading...`);
          const config = await this.client.read(event.key!, environment);
          this.config[event.key!] = config.value;
          console.log(`Reloaded ${event.key}`);
        } else if (event.event_type === 'deleted') {
          console.log(`Config ${event.key} deleted`);
          delete this.config[event.key!];
        }
      },
      onError: (error) => {
        console.error('SSE Error:', error);
      }
    });

    this.sse.connect();
  }

  setupRoutes() {
    this.app.get('/health', (req, res) => {
      res.json({ status: 'healthy', config_keys: Object.keys(this.config) });
    });

    this.app.get('/config/:key', (req, res) => {
      const value = this.config[req.params.key];
      if (value) {
        res.json({ key: req.params.key, value });
      } else {
        res.status(404).json({ error: 'Configuration not found' });
      }
    });
  }

  start() {
    const port = this.config.server?.port || 3000;
    this.app.listen(port, () => {
      console.log(`Application started on port ${port}`);
    });
  }

  async shutdown() {
    console.log('Shutting down...');
    if (this.sse) {
      this.sse.disconnect();
    }
    process.exit(0);
  }
}

// Start application
const app = new Application();
app.init().catch(error => {
  console.error('Failed to start application:', error);
  process.exit(1);
});

// Graceful shutdown
process.on('SIGTERM', () => app.shutdown());
process.on('SIGINT', () => app.shutdown());
```

---

## References

- [TypeScript Client API Documentation](API-Reference)
- [Configuration Guide](Configuration)
- [Server-Sent Events](Server-Sent-Events)
- [Backup & Restore](Backup-and-Restore)
