# Get Started with Errsole Storage API

## Overview
This guide provides details on each storage API endpoint in Errsole, including request parameters, expected JSON responses, and possible error codes. The API works consistently across all supported storage modules: **MySQL, SQLite, MongoDB, and PostgreSQL**.

## 1. Post Logs
**Endpoint:**
```http
POST /api/logs
```
**Description:**
Stores log entries in the database.

### Request Parameters
```json
{
  "logs": [
    {
      "timestamp": "2024-03-06T12:30:00Z",
      "hostname": "server-1",
      "source": "auth-service",
      "level": "error",
      "message": "Login failed due to invalid credentials",
      "meta": "{\"user_id\": 12345}"
    }
  ]
}
```

### Success Response
```json
{
  "status": "success",
  "message": "Logs stored successfully"
}
```

### Error Responses
- **400 Bad Request:** Missing or invalid parameters
- **500 Internal Server Error:** Database failure

---

## 2. Get Logs
**Endpoint:**
```http
GET /api/logs
```
**Description:**
Retrieves log entries based on filters.

### Query Parameters
- `lt_id` (number, optional) - Fetch logs with ID less than this
- `gt_id` (number, optional) - Fetch logs with ID greater than this
- `errsole_id` (number, optional) - Filter logs by Errsole ID
- `lte_timestamp` (date, optional) - Get logs before this timestamp
- `gte_timestamp` (date, optional) - Get logs after this timestamp
- `hostnames` (array, optional) - List of hostnames to filter logs
- `limit` (number, default: 100) - Maximum logs to retrieve

### Example Request
```http
GET /api/logs?gte_timestamp=2024-03-06T00:00:00Z&limit=50
```

### Success Response
```json
{
  "items": [
    {
      "id": 1,
      "timestamp": "2024-03-06T12:30:00Z",
      "hostname": "server-1",
      "source": "auth-service",
      "level": "error",
      "message": "Login failed due to invalid credentials",
      "meta": "{\"user_id\": 12345}"
    }
  ]
}
```

### Error Responses
- **400 Bad Request:** Invalid filter parameters
- **500 Internal Server Error:** Database failure

---

## 3. Search Logs
**Endpoint:**
```http
GET /api/logs/search
```
**Description:**
Search for log entries based on text queries.

### Query Parameters
- `search_terms` (string[], required) - List of search terms
- `filters` (object, optional) - Filters similar to Get Logs

### Example Request
```http
GET /api/logs/search?search_terms=["Login", "error"]&gte_timestamp=2024-03-06T00:00:00Z
```

### Success Response
```json
{
  "items": [
    {
      "id": 1,
      "timestamp": "2024-03-06T12:30:00Z",
      "hostname": "server-1",
      "source": "auth-service",
      "level": "error",
      "message": "Login failed due to invalid credentials",
      "meta": "{\"user_id\": 12345}"
    }
  ],
  "filters": {
    "search_terms": ["Login", "error"],
    "gte_timestamp": "2024-03-06T00:00:00Z"
  }
}
```

### Error Responses
- **400 Bad Request:** Invalid search query
- **500 Internal Server Error:** Database failure

---

## 4. Delete Expired Logs
**Endpoint:**
```http
DELETE /api/logs/expired
```
**Description:**
Deletes logs older than the configured TTL.

### Success Response
```json
{
  "status": "success",
  "message": "Expired logs deleted"
}
```

### Error Responses
- **500 Internal Server Error:** Database failure

---

## 5. Insert Notification Item
**Endpoint:**
```http
POST /api/notifications
```
**Description:**
Inserts a notification and returns count information.

### Request Parameters
```json
{
  "errsole_id": 1,
  "hostname": "server-1",
  "hashed_message": "5f4dcc3b5aa765d61d8327deb882cf99"
}
```

### Success Response
```json
{
  "previousNotificationItem": {
    "id": 12,
    "hostname": "server-1",
    "hashed_message": "5f4dcc3b5aa765d61d8327deb882cf99",
    "created_at": "2024-03-05T15:00:00Z"
  },
  "todayNotificationCount": 3
}
```

### Error Responses
- **500 Internal Server Error:** Database failure

---

## 6. Delete Expired Notifications
**Endpoint:**
```http
DELETE /api/notifications/expired
```
**Description:**
Deletes notifications older than the configured TTL.

### Success Response
```json
{
  "status": "success",
  "message": "Expired notifications deleted"
}
```

### Error Responses
- **500 Internal Server Error:** Database failure

---

## Next Steps
- Make sure you are using the correct storage module configuration for your database.
- Refer to the **Errsole Storage API Guidelines** for contributing new storage backends.
- Reach out to the Errsole development team if you need further assistance.

By following this guide, developers can integrate and use Errsole's storage APIs efficiently. 🚀

