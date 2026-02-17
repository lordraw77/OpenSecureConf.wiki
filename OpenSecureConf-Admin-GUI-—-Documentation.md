# OpenSecureConf Admin GUI — Documentation

> **Angular-based web interface for managing OpenSecureConf encrypted configuration entries.**

---

## Table of Contents

1. [[Overview](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#overview)](#overview)
2. [[Getting Started](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#getting-started)](#getting-started)
3. [[Navigation](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#navigation)](#navigation)
4. [[Pages](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#pages)](#pages)
   - [[Dashboard](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#dashboard)](#dashboard)
   - [[Configurations](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#configurations)](#configurations)
   - [[Cluster Status](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#cluster-status)](#cluster-status)
   - [[SSE Stats](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#sse-stats)](#sse-stats)
   - [[Metrics](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#metrics)](#metrics)
   - [[Backup & Restore](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#backup--restore)](#backup--restore)
5. [[UI Features](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#ui-features)](#ui-features)
   - [[Theme Toggle (Dark / Light Mode)](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#theme-toggle-dark--light-mode)](#theme-toggle-dark--light-mode)
   - [[Connection Status Indicator](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#connection-status-indicator)](#connection-status-indicator)
   - [[Hierarchical Categories](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#hierarchical-categories)](#hierarchical-categories)
   - [[Environment Tags](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#environment-tags)](#environment-tags)
6. [[Configuration Form](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#configuration-form)](#configuration-form)

---

## Overview

The **OpenSecureConf Admin GUI** (`gui-ng`) is a single-page application (SPA) built with **Angular** and **PrimeNG** components. It provides a full-featured admin panel to interact with an OpenSecureConf server instance, allowing you to:

- Browse, create, edit, and delete encrypted configuration entries
- Filter configurations by category and environment
- Monitor cluster health in real time
- Inspect SSE subscription statistics
- View Prometheus-compatible metrics
- Export and import encrypted backups

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- Angular CLI

### Running the GUI

```bash
cd gui-ng
npm install
npm start
```

The application will be available at `http://localhost:4200`.

### Connecting to a Server

On first load, the GUI reads the server connection settings (base URL, User Key, and optionally the API Key) from the service configuration. By default it targets `http://localhost:9000`.

The **User Key** (passed as the `X-User-Key` header) is the encryption password used to decrypt configuration values on the server side. **Without a valid User Key, all values will be unreadable.**

---

## Navigation

The top navigation bar is always visible and provides access to all sections:

| Icon | Label | Route | Description |
|------|-------|-------|-------------|
| 🏠 | **Dashboard** | `/` | System overview and statistics |
| ⚙️ | **Configurations** | `/configs` | CRUD management of configuration entries |
| 🖥️ | **Cluster** | `/cluster` | Cluster node health and synchronisation status |
| ⚡ | **SSE Stats** | `/sse-stats` | Real-time Server-Sent Events monitoring |
| 📊 | **Metrics** | `/metrics` | Prometheus metrics grouped by category |
| 💾 | **Backup** | `/backup` | Export / import encrypted backups |

Additional controls in the navbar:
- **Theme toggle** — switches between light and dark mode (see [[Theme Toggle](https://claude.ai/chat/9038e1a1-c4ad-4e69-861c-302ca72ed500#theme-toggle-dark--light-mode)](#theme-toggle-dark--light-mode))
- **Connection badge** — shows whether the GUI is currently connected to the server (`Connected` / `Disconnected`)

---

## Pages

### Dashboard

**Route:** `/`

The Dashboard provides a bird's-eye view of the running OpenSecureConf instance.

#### Summary Cards

| Card | Description |
|------|-------------|
| **Total Configurations** | Total number of configuration entries stored in the database |
| **Categories** | Number of distinct categories in use |
| **Environments** | Number of distinct environments in use |
| **Cluster** | Whether cluster mode is enabled (green = enabled, yellow = disabled) |

#### Tables

- **Configurations by Category** — lists each category with the count of entries belonging to it, sorted by count descending.
- **Configurations by Environment** — lists each environment with the count of associated entries, sorted by count descending.

Data is loaded automatically on page init. The cluster-enabled flag is determined exclusively from the server's `/` endpoint (`cluster_enabled` field).

---

### Configurations

**Route:** `/configs`

The main CRUD page for configuration entries. It presents all stored configurations in a paginated, sortable, and filterable table.

#### Table Columns

| Column | Description |
|--------|-------------|
| **ID** | Auto-incremented database identifier |
| **Key** | Unique configuration key string |
| **Value** | JSON value preview (truncated, monospace) |
| **Category** | Optional hierarchical category tag(s) |
| **Environment** | Environment tag (e.g. `production`, `staging`) |
| **Created At** | Entry creation timestamp |
| **Updated At** | Last modification timestamp |
| **Actions** | View / Edit / Delete buttons |

#### Filtering

Above the table there are two multi-select dropdowns:

- **Category filter** — filter by one or more categories
- **Environment filter** — filter by one or more environments

Filters are applied client-side; the full list is fetched from the server and filtered in the browser.

#### Creating a Configuration

Click the **New Configuration** button (top-right) to open the creation dialog.

| Field | Required | Notes |
|-------|----------|-------|
| **Key** | ✅ | Unique identifier (1–255 characters). Cannot be changed after creation. |
| **Value** | ✅ | Must be valid JSON. Supports objects `{}`, arrays `[]`, strings `""`, numbers, and booleans. |
| **Category** | ❌ | Free-text. Use `/` or `\` as separator to create hierarchies (e.g. `STORAGE/DR`). |
| **Environment** | ✅ | Select from existing environments or type a new one. |

Click **Create** to save. A success or error toast notification appears at the top of the screen.

#### Editing a Configuration

Click the ✏️ (**Edit**) button on any row. The same dialog opens in edit mode. The **Key** field is read-only; all other fields are editable.

#### Viewing a Configuration

Click the 👁️ (**View**) button to open a read-only detail dialog showing all fields in full, including timestamps and the complete JSON value.

#### Deleting a Configuration

Click the 🗑️ (**Delete**) button. A confirmation dialog appears before the entry is permanently removed.

---

### Cluster Status

**Route:** `/cluster`

Displays the health and distribution of all nodes in the OpenSecureConf cluster.

> This page is useful when `OSC_CLUSTER_ENABLED=true`. When clustering is disabled the server returns a 400 error and the page shows a "cluster not available" message.

#### Cluster Info Card

| Field | Description |
|-------|-------------|
| **Cluster Mode** | Current mode — always `REPLICA` in supported versions |
| **Node Type** | Whether this node is the primary (`Master`) or a `Replica` |
| **Synchronisation** | Whether all nodes are currently in sync (`Synced` / `Not Synced`) |

#### Nodes Distribution Table

Lists every known node with:

| Column | Description |
|--------|-------------|
| **Node ID** | Unique identifier (`host:port`) |
| **Local** | Whether this is the node the GUI is connected to |
| **Health** | 🟢 Healthy / 🔴 Unhealthy |
| **Keys Count** | Number of configuration entries on that node |

Click **Refresh** to reload cluster data on demand.

---

### SSE Stats

**Route:** `/sse-stats`

Monitors all **Server-Sent Events (SSE)** connections and the events dispatched through them.

#### Summary Cards

| Card | Description |
|------|-------------|
| **Active Subscriptions** | Number of currently open SSE connections |
| **Total Created** | Total subscriptions opened since server start |
| **Total Events Sent** | All events dispatched across all subscriptions |
| **Events Dropped** | Events dropped due to a full queue |

#### Event Breakdown Table

Shows the event count grouped by type:

| Event Type | Description |
|------------|-------------|
| `created` | A new configuration was created |
| `updated` | An existing configuration was modified |
| `deleted` | A configuration was deleted |
| `sync` | A cluster synchronisation event occurred |

#### Subscription Distribution

Two additional tables show subscription counts grouped by:
- **Environment** (e.g. how many clients are subscribed to `production`)
- **Category** (e.g. how many clients are listening to the `database` category)

#### Performance Metrics

| Metric | Description |
|--------|-------------|
| **Average Subscription Duration** | Mean lifetime of SSE connections |
| **Max Queue Size Reached** | Peak event queue depth recorded |
| **Keepalives Sent** | Total heartbeat messages sent to keep connections alive |
| **Disconnections Detected** | Number of broken connections detected |

**Auto-refresh** is available via the toggle tag in the header. When enabled, stats are reloaded every 5 seconds.

---

### Metrics

**Route:** `/metrics`

Parses and visualises raw **Prometheus metrics** exposed by the server at `/metrics`.

Metrics are grouped into collapsible sections (e.g. *HTTP Requests*, *Configuration Operations*, *Encryption*, *Cluster*, *SSE*). Each group shows:

- **Metric name** and help text
- A table of label combinations and their current numeric values

Click the header of any group to collapse or expand it. Click **Refresh** to pull the latest data. **Auto-refresh** (every 10 seconds) can be toggled with the status tag.

---

### Backup & Restore

**Route:** `/backup`

Provides a simple UI for exporting and importing encrypted configuration backups.

#### Export (Create Backup)

1. Enter a **backup password** (used to AES-encrypt the exported data).
2. Optionally filter by **Category** and/or **Environment** to export a subset.
3. Click **Create Backup**.

The server returns a Base64-encoded encrypted blob. The GUI displays:
- Backup ID
- Backup timestamp
- Total number of keys exported

A **Download** button saves the backup data as a `.json` file. Keep the password safe — it is required for import and cannot be recovered.

#### Import (Restore Backup)

1. Paste or load the previously exported backup data.
2. Enter the **backup password** used during export.
3. Choose whether to **overwrite** existing keys (`overwrite = true`) or skip conflicts (`overwrite = false`, default).
4. Click **Import**.

The GUI shows a summary:
- Number of keys imported
- Number of keys skipped
- Any keys that failed to import with their error messages

---

## UI Features

### Theme Toggle (Dark / Light Mode)

The sun/moon toggle in the top-right of the navbar switches between **light** and **dark** themes. The preference is persisted in `localStorage` and restored on the next visit. If no preference is saved, the theme follows the operating system preference (`prefers-color-scheme`).

---

### Connection Status Indicator

A badge in the navbar shows the live connection state:

| Badge | Meaning |
|-------|---------|
| 🟢 **Connected** | The GUI successfully reached the server |
| 🔴 **Disconnected** | The server is unreachable or returned an error |

The status is polled periodically by calling the server's root endpoint (`GET /`).

---

### Hierarchical Categories

Categories support **slash-separated hierarchies** (e.g. `STORAGE/DR` or `LOGGING/AUDIT/SIEM`). The GUI renders each level as a separate colour-coded tag with a `>` separator arrow between them:

```
STORAGE  >  DR
```

- The first (parent) level uses a bolder tag.
- Child levels use a slightly smaller, slightly transparent tag.
- Colours are deterministically derived from the category string, ensuring the same category always appears in the same colour across the UI.

---

### Environment Tags

Environment values are rendered as coloured pill tags. Like categories, the colour is derived deterministically from the environment string so `production` always appears with the same colour. Text colour automatically adjusts (black or white) based on the background brightness for accessibility.

---

## Configuration Form

The create/edit dialog validates the following rules before submitting:

| Rule | Error message |
|------|---------------|
| Key is empty | "Key is required" |
| Environment is empty | "Environment is required" |
| Value is not valid JSON | "Value is not valid JSON" |

All values must be valid JSON. Examples:

```json
// Object
{"host": "localhost", "port": 5432, "ssl": true}

// String
"https://api.example.com"

// Number
9000

// Boolean
true

// Array
["node1:9000", "node2:9000", "node3:9000"]
```