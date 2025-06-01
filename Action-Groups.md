Each Action Group represents a collection of related operations that can be performed through both the CLI and API:

- **CLI Commands**: Use singular form (e.g., `app`)
- **API Endpoints**: Use plural form (e.g., `/apps`)

### App Action Group

The App action group manages the complete lifecycle of applications, from creation and deployment through runtime operations like starting, stopping, and upgrading. These operations form the core functionality of the Hola platform.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| [Create](App-Action:-Create) | | `POST /api/apps` | Create a new application without deploying |
| Deploy | | `POST /api/apps/deploy` | Deploy an application |
| List | | `GET /api/apps` | List all applications |
| Get | | `GET /api/apps/{name}` | Get details about a specific application |
| Upgrade | | `POST /api/apps/{name}/upgrade` | Upgrade an application |
| Delete | | `DELETE /api/apps/{name}` | Remove an application |
| Start | | `POST /api/apps/{name}/start` | Start an application |
| Stop | | `POST /api/apps/{name}/stop` | Stop an application |

### File Action Group

The File action group handles file management operations for applications, allowing users to upload, download, list, and delete files associated with their applications.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| List | | `GET /api/apps/{app_name}/files` | List files for an application |
| Upload | | `POST /api/apps/{app_name}/files` | Upload a file for an application |
| Get | | `GET /api/apps/{app_name}/files/{file_path}` | Retrieve a specific file |
| Delete | | `DELETE /api/apps/{app_name}/files/{file_path}` | Delete a specific file |

### Config Action Group

The Config action group provides comprehensive configuration management for applications, enabling users to create, read, update, and delete configuration entries at both the application level and individual key level.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| Get App Config | | `GET /api/config/{app_name}` | Retrieve all configuration for an application |
| List Entries | | `GET /api/config/{app_name}/entries` | List all configuration entries for an application |
| Get Entry | | `GET /api/config/{app_name}/entries/{key}` | Retrieve a specific configuration entry |
| Create Entry | | `POST /api/config/{app_name}/entries` | Create a new configuration entry |
| Update Entry | | `PUT /api/config/{app_name}/entries/{key}` | Update an existing configuration entry |
| Delete Entry | | `DELETE /api/config/{app_name}/entries/{key}` | Delete a specific configuration entry |
| Delete App Config | | `DELETE /api/config/{app_name}` | Delete all configuration for an application |

### Backup Action Group

The Backup action group manages data backup and restoration operations for applications, providing essential data protection capabilities including creating backups, tracking backup history, and restoring applications to previous states.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| Create | | `POST /api/apps/{app_name}/backups` | Create a backup for an application |
| List | | `GET /api/apps/{app_name}/backups` | List all backups for an application |
| Get | | `GET /api/apps/{app_name}/backups/{backup_id}` | Get backup information by ID |
| Delete | | `DELETE /api/apps/{app_name}/backups/{backup_id}` | Delete a backup |
| Restore | | `POST /api/apps/{app_name}/backups/{backup_id}/restore` | Restore an application from a backup |

### Log Action Group

The Log action group provides comprehensive logging capabilities for applications, including real-time log streaming, log management operations, and analytical features to help monitor application behavior and troubleshoot issues.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| Get | | `GET /api/apps/{app_name}/logs` | Retrieve logs for an application |
| Stream | | `GET /api/apps/{app_name}/logs/stream` | Stream real-time logs for an application |
| Add | | `POST /api/apps/{app_name}/logs` | Add a log entry for an application |
| Clear | | `DELETE /api/apps/{app_name}/logs` | Clear logs for an application |
| Summary | | `GET /api/apps/{app_name}/logs/summary` | Get log summary statistics for an application |

### Metric Action Group

The Metric action group enables comprehensive application monitoring and performance tracking through metric collection, storage, and analysis. It supports both general metrics recording and named metric management for detailed performance insights.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| Record | | `POST /api/apps/{app_name}/metrics` | Record a metric point for an application |
| Get | | `GET /api/apps/{app_name}/metrics` | Get metrics for an application |
| Get Summary | | `GET /api/apps/{app_name}/metrics/summary` | Get metrics summary statistics for an application |
| Clear | | `DELETE /api/apps/{app_name}/metrics` | Clear metrics for an application |
| Get Names | | `GET /api/apps/{app_name}/metrics/names` | Get all available metric names for an application |
| Get Specific | | `GET /api/apps/{app_name}/metrics/{metric_name}` | Get a specific metric for an application |
| Record by Name | | `POST /api/apps/{app_name}/metrics/{metric_name}` | Record a metric point for a specific metric |

### Server Action Group

The Server action group provides essential server management and monitoring capabilities, offering insights into server health, version information, and resource utilization to ensure optimal platform operation.

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| Status | | `GET /api/server/status` | Get complete server status information |
| Health | | `GET /api/server/health` | Run server health checks |
| Version | | `GET /api/server/version` | Get server version information |
| Resources | | `GET /api/server/resources` | Get server resource usage metrics |