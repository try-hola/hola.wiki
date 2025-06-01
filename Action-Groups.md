Each Action Group represents a collection of related operations that can be performed through both the CLI and API:

- **CLI Commands**: Use singular form (e.g., `app`)
- **API Endpoints**: Use plural form (e.g., `/apps`)

### App Action Group

| Action | CLI Command | API Endpoint | Description |
|--------|------------|-------------|-------------|
| Deploy | `hola app deploy <name>` | `POST /apps/{name}/deploy` | Deploy an application |
| List | `hola app list` | `GET /apps` | List all applications |
| Delete | `hola app delete <name>` | `DELETE /apps/{name}` | Remove an application |