# Errsole Storage API Guidelines for Contributors

## What is Errsole?
Errsole is a complete Node.js logger where you can **Collect, Store, and Visualize Logs with a Single Module**. It is **free**, **open-source**, and comes with a **beautiful UI** that simplifies log management and debugging.

## Contributing a New Storage Module
Errsole supports multiple storage backends, including MySQL, SQLite, MongoDB, and PostgreSQL. If you want to contribute a new storage module, follow these guidelines to maintain consistency across all storage implementations.

### Key Guidelines for Writing a Storage Module
1. **Follow the Function Signatures**: Every storage module must implement the same set of functions with identical method names, parameters, and responses.
2. **Database Schema Consistency**: Tables and collections should match the naming and indexing conventions of existing storage modules.
3. **Ensure Performance & Scalability**: Optimize queries and indexing to handle large-scale log storage efficiently.
4. **Follow Best Practices**:
   - Use **connection pooling** for database connections.
   - Implement **batch inserts** for high log throughput.
   - Use **background jobs (cron jobs)** for log retention and cleanup.
5. **Write Unit Tests**: Ensure your module passes test cases for all functions.
6. **Maintain Code Readability**: Use meaningful variable names and keep the code clean.

## Required Functions in Storage Modules
Each storage module must implement the following methods.

### Initialization
```js
async initialize();
```
Initializes the storage module, ensuring database connections, tables, and TTL configurations are set up.

### Logging Functions
```js
async postLogs(logEntries: Log[]): Promise<{}>;
```
Stores log entries in the database.

```js
async getLogs(filters?: LogFilter): Promise<{items: Log[]}>;
```
Retrieves log entries based on filters.

```js
async searchLogs(searchTerms: string[], filters?: LogFilter): Promise<{items: Log[], filters: LogFilter[]}>;
```
Performs a full-text search on log messages.

```js
async getMeta(id: number): Promise<{item: {id: number, meta: string}}>
```
Retrieves metadata for a specific log entry.

```js
async deleteExpiredLogs();
```
Deletes logs older than the configured TTL.

### User Management
```js
async createUser(user: User): Promise<{item: User}>;
```
Creates a new user record.

```js
async verifyUser(email: string, password: string): Promise<{item: User}>;
```
Verifies user credentials.

```js
async getAllUsers(): Promise<{items: User[]}>;
```
Retrieves all user records.

```js
async deleteUser(id: number): Promise<{}>;
```
Deletes a user record.

### Configuration Management
```js
async getConfig(key: string): Promise<{item: Config}>;
```
Retrieves a configuration entry.

```js
async setConfig(key: string, value: string): Promise<{item: Config}>;
```
Updates or adds a configuration entry.

```js
async deleteConfig(key: string): Promise<{}>;
```
Deletes a configuration entry.

### Notifications
```js
async insertNotificationItem(notification: Notification): Promise<{previousNotificationItem: Notification, todayNotificationCount: number}>;
```
Inserts a notification and returns count information.

```js
async deleteExpiredNotificationItems();
```
Deletes notifications older than the configured TTL.

## Naming Conventions
- **Database Tables**: Use the prefix `errsole_` followed by the table name (e.g., `errsole_logs`).
- **Functions**: Use camelCase for function names (e.g., `postLogs`, `getLogs`).
- **Variables**: Use meaningful, descriptive names (e.g., `logEntries`, `filters`, `hostname`).

## Submitting a New Storage Module
1. **Fork the Repository**: Clone the Errsole repo and create a new branch.
2. **Implement the Storage Module**: Follow the function structure and naming conventions outlined above.
3. **Test Your Code**: Ensure all functions work as expected.
4. **Update Documentation**: Add your storage module to this guide.
5. **Submit a Pull Request**: Provide a clear description of your implementation.

## Contact
For any questions regarding contributions, open an issue in the repository or reach out to the Errsole development team.

---
By following these guidelines, contributors can ensure consistency across all storage modules in Errsole while maintaining high-quality logging support.

