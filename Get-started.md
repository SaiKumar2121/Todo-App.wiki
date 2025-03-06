# Get Started with Errsole Storage API

## Overview
Errsole expects each storage module to be implemented as a **class**, with a set of predefined functions that handle different scenarios. These functions ensure that logs, users, configurations, and notifications are stored and retrieved consistently across different storage backends.

Each storage module must implement:
1. **<a href="# ensureTables() – Ensuring Required Tables Exist">ensuretables()</a>** - Ensures required tables/collections exist.
2. **[postLogs()](#postlogs--storing-logs-in-the-database)](#postlogs--storing-logs-in-the-database)** – Stores logs.
3. **[getLogs()](#getlogs--retrieving-logs)](#getlogs--retrieving-logs)** – Retrieves logs based on filters.
4. **[[searchLogs()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#searchlogs--searching-logs-by-text)](#searchlogs--searching-logs-by-text)** – Searches logs by text.
5. **[[insertNotificationItem()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#insertnotificationitem--managing-notifications)](#insertnotificationitem--managing-notifications)** – Manages notifications.
6. **[[getMeta()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#getmeta--retrieving-log-metadata)](#getmeta--retrieving-log-metadata)** – Retrieves metadata of logs.
7. **[[createUser(), verifyUser(), getAllUsers()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#user-management-functions)](#user-management-functions)** – User management.
8. **[[getConfig(), setConfig(), deleteConfig()](https://chatgpt.com/c/67c93889-e660-800f-b456-f96c6017ad9b#configuration-management-functions)](#configuration-management-functions)** – Configuration management.

We'll add these functions step by step. Let's start with `ensureTables()`.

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

## Next Steps
Next, we will implement the function for inserting and retrieving logs (`postLogs` and `getLogs`). Stay tuned!