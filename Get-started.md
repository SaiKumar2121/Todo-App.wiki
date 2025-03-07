# Get Started with Errsole Storage API

## Overview
Errsole storage module currently supports four storage backends: MySQL, SQLite, PostgreSQL, and MongoDB. If any contributor wants to build a new storage module for Errsole, they must follow the guidelines and ensure that their implementation adheres to the required functions, behaviors, and best practices.

### Must-Have Storage Class Structure
Each storage module **must be implemented as a class** that:
- Initializes the storage connection in the **constructor**.
- Defines the **required tables or collections** in the `ensureTables()` function.
- Implements all **core logging functions** with identical behavior across all storage backends.
- Follows **Errsole’s response structure** to maintain compatibility with the UI and existing integrations.

Each storage module must implement:

1. **[ensureTables()](#ensuretables--ensuring-required-tables-exist)** – Ensuring Required Tables Exist
2. **[postLogs()](#postLogs--storing-logs)** – Stores logs.
3. **[flushLogs()](#flushLogs--writing-logs-to-database)** – Flushes logs to the database.
4. **[getLogs()](#getLogs--retrieving-logs)** – Retrieves logs based on filters.
5. **[searchLogs()](#searchLogs--Searching-logs)** – Searches logs by text.
6. **[getMeta()](#getMeta--Retrieving-log-metadata)** – Retrieves metadata of logs
7. **[ensureLogsTTL()](#ensureLogsTTL--managing-log-retention)** – Manages log retention based on TTL settings.

---

## ensureTables() – Ensuring Required Tables Exist
**Function Purpose:**
The `ensureTables()` function is responsible for checking if the necessary tables exist, and if they don’t, it creates them. The function must ensure that the following tables are present:

- **logs**: Stores log data.
- **users**: Stores user credentials.
- **config**: Stores configuration settings.
- **notifications**: Stores notification data.

### MySQL Example Implementation
```js
async ensureTables() {
  const tableQueries = [
    `CREATE TABLE IF NOT EXISTS errsole_logs (
      id BIGINT PRIMARY KEY AUTO_INCREMENT,
      hostname VARCHAR(63),
      pid INT,
      source VARCHAR(31),
      timestamp TIMESTAMP(3) DEFAULT CURRENT_TIMESTAMP(3),
      level VARCHAR(31) DEFAULT 'info',
      message TEXT,
      meta TEXT,
      errsole_id BIGINT,
      INDEX (hostname, source, level, id),
      INDEX (hostname, id),
      INDEX (source, level, id),
      INDEX (timestamp, id),
      FULLTEXT INDEX (message)
    )`,
    `CREATE TABLE IF NOT EXISTS errsole_users (
      id BIGINT PRIMARY KEY AUTO_INCREMENT,
      name VARCHAR(255),
      email VARCHAR(255) UNIQUE NOT NULL,
      hashed_password VARCHAR(255) NOT NULL,
      role VARCHAR(255) NOT NULL
    )`,
    `CREATE TABLE IF NOT EXISTS errsole_config (
      id BIGINT PRIMARY KEY AUTO_INCREMENT,
      key VARCHAR(255) UNIQUE NOT NULL,
      value TEXT NOT NULL
    )`,
    `CREATE TABLE IF NOT EXISTS errsole_notifications (
      id BIGINT PRIMARY KEY AUTO_INCREMENT,
      errsole_id BIGINT,
      hostname VARCHAR(255),
      hashed_message VARCHAR(255),
      created_at TIMESTAMP(3) DEFAULT CURRENT_TIMESTAMP(3),
      updated_at TIMESTAMP(3) DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
      INDEX (hostname, hashed_message, created_at),
      INDEX (created_at)
    )`
  ];

  for (const query of tableQueries) {
    await this.executeQuery(query);
  }
}
```

### Explanation:
1. **Logs Table:** Indexed on hostname, source, level, timestamp, and message (full-text search enabled).
2. **Users Table:** Stores user credentials, enforcing unique email.
3. **Config Table:** Stores key-value configuration settings.
4. **Notifications Table:** Stores notifications with indexed timestamps for fast retrieval.

This function runs during the initialization phase of the storage module to ensure database readiness.

---

## postLogs() – Storing Logs

### Function Purpose:
The `postLogs()` function is responsible for buffering incoming logs and triggering a batch insert when the buffer reaches the configured batch size.

### Implementation:
```js
postLogs(logEntries) {
  this.pendingLogs.push(...logEntries);
  if (this.pendingLogs.length >= this.batchSize) {
    this.flushLogs();
  }
  return {};
}
```

### How It Works:
1. Adds new log entries to the `pendingLogs` buffer.
2. If the buffer size exceeds `batchSize`, it calls `flushLogs()` to write the logs to the database.
3. Returns an empty object `{}` as an acknowledgment.

### Error Handling:
- Logs are buffered and flushed in batches to improve performance.
- If logs are not flushed immediately, they remain in memory until [flushLogs()](#flushLogs--Writing-logs-to-database) is triggered.

---

## flushLogs() – Writing Logs to Database

### Function Purpose:
The `flushLogs()` function is responsible for writing all buffered logs to the database in a batch operation.

### Implementation:
```js
async flushLogs() {
  while (this.isConnectionInProgress) {
    await new Promise(resolve => setTimeout(resolve, 100));
  }

  const logsToPost = this.pendingLogs.splice(0, this.pendingLogs.length);
  if (logsToPost.length === 0) {
    return {}; // No logs to post
  }

  const values = logsToPost.map(logEntry => [
    new Date(logEntry.timestamp),
    logEntry.hostname,
    logEntry.pid,
    logEntry.source,
    logEntry.level,
    logEntry.message,
    logEntry.meta,
    logEntry.errsole_id
  ]);

  return await new Promise((resolve, reject) => {
    this.pool.getConnection((err, connection) => {
      if (err) return reject(err);
      connection.query(`INSERT IGNORE INTO errsole_logs (timestamp, hostname, pid, source, level, message, meta, errsole_id) VALUES ?`, [values], () => {
        connection.release();
        if (err) return reject(err);
        resolve({});
      });
    });
  });
}
```

### How It Works:
1. **Waits for Active Connections:** Prevents writing logs while a connection is still being established.
2. **Checks Pending Logs:** If there are no logs in the buffer, it returns immediately.
3. **Formats Logs for Batch Insert:** Converts logs into an array of values for batch insertion.
4. **Executes Database Query:** Uses `INSERT IGNORE` to avoid duplicate logs and commits the batch insert.

### Error Handling:
- **Database Connection Errors:** If a connection cannot be established, it retries after a short delay.
- **Query Execution Failures:** Errors encountered during log insertion are rejected with a proper error message.
- **Performance Considerations:** The function minimizes the number of database queries by writing logs in bulk.

---

## getLogs() – Retrieving Logs

### Function Purpose:
The `getLogs()` function is responsible for retrieving logs from the storage module based on various filter criteria. It allows developers to fetch logs within a specified time range, filter by log level, source, hostname, and other parameters.

### Accepted Parameters:
| Parameter       | Type       | Description |
|----------------|-----------|-------------|
| `lt_id`        | `number`  | Fetch logs with ID less than this value (for pagination) |
| `gt_id`        | `number`  | Fetch logs with ID greater than this value (for pagination) |
| `errsole_id`   | `number`  | Filter logs by a specific Errsole instance ID |
| `lte_timestamp`| `Date`    | Fetch logs that were created before this timestamp |
| `gte_timestamp`| `Date`    | Fetch logs that were created after this timestamp |
| `hostnames`    | `string[]`| Filter logs by an array of hostnames |
| `level_json`   | `Array<{source: string, level: string}>` | Filter logs by specific sources and levels |
| `limit`        | `number`  | Number of logs to fetch (default: 100) |

### How It Works:
1. **Default Log Limit:** If no limit is provided, it defaults to 100 logs.
2. **Filtering by Hostname:** Filters logs by specific hostnames if provided.
3. **Filtering by Source and Level:** If a `level_json` object is passed, it filters logs based on the source and level.
4. **Filtering by Errsole ID:** Retrieves logs based on a specific `errsole_id` if provided.
5. **Filtering by Log ID:** Supports pagination using `lt_id` (less than) and `gt_id` (greater than) filters.
6. **Filtering by Timestamp:** Supports retrieving logs within a date range using `lte_timestamp` (less than or equal to) and `gte_timestamp` (greater than or equal to).
7. **Sorting:**
   - Default sort order is `id DESC` (latest logs first).
   - If `gt_id` or `gte_timestamp` is provided, logs are sorted in ascending order (`id ASC`).
   - If `lt_id` or `lte_timestamp` is used, logs are sorted in descending order (`id DESC`).
8. **Database Query Execution:** Constructs an SQL `WHERE` clause dynamically based on provided filters and executes the query.
9. **Response Formatting:** Returns the logs in an array with proper formatting.

### Example Request Format:
```json
{
  "filters": {
    "lt_id": 200,
    "gte_timestamp": "2024-03-06T00:00:00Z",
    "hostnames": ["server-1", "server-2"],
    "level_json": [
      { "source": "auth-service", "level": "error" }
    ],
    "limit": 50
  }
}
```

### Example Response:
```json
{
  "items": [
    {
      "id": 198,
      "timestamp": "2024-03-06T12:30:00Z",
      "hostname": "server-1",
      "source": "auth-service",
      "level": "error",
      "message": "Login failed due to invalid credentials",
      "errsole_id": 10
    },
    {
      "id": 199,
      "timestamp": "2024-03-06T12:32:00Z",
      "hostname": "server-2",
      "source": "payment-service",
      "level": "warning",
      "message": "Payment processing took longer than expected",
      "errsole_id": 15
    }
  ]
}
```

### Error Handling:
- **400 Bad Request:** If invalid parameters are provided.
- **500 Internal Server Error:** If there is an issue executing the query in the database.

---

## searchLogs() – Searching Logs

### Function Purpose:
The `searchLogs()` function is responsible for retrieving logs that match specific search terms. It allows developers to search logs by text while applying additional filters like hostname, log level, source, and timestamps.

### Accepted Parameters:
| Parameter       | Type       | Description |
|----------------|-----------|-------------|
| `searchTerms`  | `string[]`| Array of search terms to match against log messages |
| `lt_id`        | `number`  | Fetch logs with ID less than this value (for pagination) |
| `gt_id`        | `number`  | Fetch logs with ID greater than this value (for pagination) |
| `errsole_id`   | `number`  | Filter logs by a specific Errsole instance ID |
| `lte_timestamp`| `Date`    | Fetch logs that were created before this timestamp |
| `gte_timestamp`| `Date`    | Fetch logs that were created after this timestamp |
| `hostnames`    | `string[]`| Filter logs by an array of hostnames |
| `level_json`   | `Array<{source: string, level: string}>` | Filter logs by specific sources and levels |
| `limit`        | `number`  | Number of logs to fetch (default: 100) |

### How It Works:
1. **Text-Based Search:** Searches logs by checking if any of the provided search terms match the log message field.
2. **Default Log Limit:** Defaults to fetching 100 logs if no limit is provided.
3. **Filtering by Hostname:** Filters logs by specific hostnames if provided.
4. **Filtering by Source and Level:** If `level_json` is passed, it filters logs based on source and level.
5. **Filtering by Errsole ID:** Retrieves logs based on a specific `errsole_id` if provided.
6. **Filtering by Log ID:** Supports pagination using `lt_id` (less than) and `gt_id` (greater than) filters.
7. **Filtering by Timestamp:** Supports retrieving logs within a date range using `lte_timestamp` (less than or equal to) and `gte_timestamp` (greater than or equal to).
8. **Sorting:**
   - Default sort order is `id DESC` (latest logs first).
   - If `gt_id` or `gte_timestamp` is provided, logs are sorted in ascending order (`id ASC`).
   - If `lt_id` or `lte_timestamp` is used, logs are sorted in descending order (`id DESC`).
9. **Database Query Execution:** Uses full-text search or pattern matching depending on the storage backend.
10. **Response Formatting:** Returns the logs in an array with proper formatting.

### Example Request Format:
```json
{
  "searchTerms": ["error", "failed"],
  "filters": {
    "lte_timestamp": "2024-03-06T00:00:00Z",
    "hostnames": ["server-1", "server-2"],
    "level_json": [
      { "source": "auth-service", "level": "error" }
    ],
    "limit": 50
  }
}
```

### Example Response:
```json
{
  "items": [
    {
      "id": 210,
      "timestamp": "2024-03-06T14:00:00Z",
      "hostname": "server-1",
      "source": "auth-service",
      "level": "error",
      "message": "User login failed: incorrect password",
      "errsole_id": 12
    },
    {
      "id": 215,
      "timestamp": "2024-03-06T14:05:00Z",
      "hostname": "server-2",
      "source": "payment-service",
      "level": "error",
      "message": "Payment authorization failed due to invalid card details",
      "errsole_id": 20
    }
  ]
}
```

### Error Handling:
- **400 Bad Request:** If invalid parameters are provided.
- **500 Internal Server Error:** If there is an issue executing the query in the database.

---

## getMeta() – Retrieving Log Metadata

### Function Purpose:
The `getMeta()` function retrieves the metadata associated with a log entry. This metadata can contain additional contextual information about the log, which is useful for debugging and tracing.

### Accepted Parameters:
| Parameter | Type   | Description |
|-----------|--------|-------------|
| `id`      | `number` | The unique ID of the log entry whose metadata is being requested. |

### How It Works:
1. **Takes a Log ID (`id`)** as input.
2. **Queries the database** to fetch the corresponding metadata.
3. **Returns the metadata** if the log entry exists.
4. **Handles errors** if the log entry is not found or if there's a database error.

### Example Request Format:
```json
{
  "id": 198
}
```

### Example Response:
```json
{
  "item": {
    "id": 198,
    "meta": "{ \"user_agent\": \"Mozilla/5.0\", \"ip_address\": \"192.168.1.1\" }"
  }
}
```

### Error Handling:
- **404 Not Found:** If the log entry does not exist.
- **500 Internal Server Error:** If there is an issue executing the query in the database.

---

## ensureLogsTTL() – Managing Log Retention

### Function Purpose:
The `ensureLogsTTL()` function ensures that logs are stored based on a **time-to-live (TTL)** configuration. This function checks if a TTL value exists in the configuration and sets it if it's missing. 

### How It Works:
1. **Defines a default TTL** (30 days) if no value is set.
2. **Fetches the existing TTL configuration** from the database.
3. **If no TTL is set,** it stores the default value.
4. **The TTL configuration is stored in the `errsole_config` table of Errsole**, where key-value pairs manage different system settings.

### Table Reference (`errsole_config`):
| Column Name | Type | Description |
|-------------|------|-------------|
| `id` | `BIGINT` | Unique identifier for the configuration entry |
| `key` | `VARCHAR(255)` | The configuration key (e.g., `logsTTL`) |
| `value` | `TEXT` | The configuration value (e.g., TTL duration in milliseconds) |

### Example Request Format:
No direct request is needed; this function runs automatically during initialization.

### Example Response:
```json
{
  "status": "TTL ensured",
  "logsTTL": "2592000000"  
}
```

(The TTL value is in milliseconds: 30 days = 30 * 24 * 60 * 60 * 1000)

### Error Handling:
- **500 Internal Server Error:** If there is an issue retrieving or setting the TTL configuration in the `errsole_config` table.

---



## Next Steps
Next, we will implement the function for inserting and retrieving logs (`postLogs` and `getLogs`). Stay tuned!