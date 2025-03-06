# Get Started with Errsole Storage API

## Overview
Errsole expects each storage module to be implemented as a **class**, with a set of predefined functions that handle different scenarios. These functions ensure that logs, users, configurations, and notifications are stored and retrieved consistently across different storage backends.

Each storage module must implement:
1. **[[ensureTables()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#ensuretables--ensuring-required-tables-exist)](#ensuretables--ensuring-required-tables-exist)** - Ensures required tables/collections exist.
2. **[[postLogs()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#postlogs--storing-logs)](#postlogs--storing-logs)** – Stores logs.
3. **[[flushLogs()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#flushlogs--writing-logs-to-database)](#flushlogs--writing-logs-to-database)** – Flushes logs to the database.
4. **[[getLogs()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#getlogs--retrieving-logs)](#getlogs--retrieving-logs)** – Retrieves logs based on filters.
5. **[[searchLogs()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#searchlogs--searching-logs-by-text)](#searchlogs--searching-logs-by-text)** – Searches logs by text.
6. **[[insertNotificationItem()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#insertnotificationitem--managing-notifications)](#insertnotificationitem--managing-notifications)** – Manages notifications.
7. **[[getMeta()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#getmeta--retrieving-log-metadata)](#getmeta--retrieving-log-metadata)** – Retrieves metadata of logs.
8. **[[createUser(), verifyUser(), getAllUsers()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#user-management-functions)](#user-management-functions)** – User management.
9. **[[getConfig(), setConfig(), deleteConfig()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#configuration-management-functions)](#configuration-management-functions)** – Configuration management.

We'll add these functions step by step. Let's start with `ensureTables()`.

---

## 1. ensureTables() – Ensuring Required Tables Exist
...

---

## 2. postLogs() – Storing Logs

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
- If logs are not flushed immediately, they remain in memory until `flushLogs()` is triggered.

---

## 3. flushLogs() – Writing Logs to Database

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
      connection.query(`INSERT IGNORE INTO ${this.logsTable} (timestamp, hostname, pid, source, level, message, meta, errsole_id) VALUES ?`, [values], () => {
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

## Next Steps
Next, we will document `getLogs()` and `searchLogs()` for retrieving and filtering stored logs. Stay tuned!