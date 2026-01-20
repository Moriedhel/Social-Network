# Copilot Instructions for Social Network Project

Welcome to the Social Network project! This document provides essential guidelines for AI coding agents to be productive in this codebase. It covers the architecture, workflows, conventions, and integration points specific to this project.

## Project Overview

This project is a Facebook-like social network built with a hybrid microservices architecture. It includes features such as authentication, profiles, posts, groups, real-time chat, and notifications. The system is containerized using Docker.

### Tech Stack

- **Frontend**: Vue.js 3 (Composition API), Vite, WebSocket
- **Backend**: Go microservices (Auth, Users, Posts, Groups, Chat, Notifications)
- **Database**: SQLite
- **Containerization**: Docker

### Major Components

1. **Frontend**:
   - Located in `frontend/`
   - Built with Vue.js 3 and Vite
   - Entry point: `frontend/src/main.js`

2. **Backend Services**:
   - Each service (e.g., `auth`, `chat`, `groups`) is in `services/`
   - Each service has its own `main.go` file and Dockerfile
   - Common utilities are in `services/common/`

3. **Database**:
   - Migrations are in `db/migrations/`
   - Migration scripts: `db/migrate.ps1` (Windows) and `db/migrate.sh` (Linux/Mac)

4. **Docker**:
   - `docker-compose.yml` orchestrates the services

## Developer Workflows

### Running the Project

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd social-network
   ```

2. Run database migrations:
   - **Windows**:
     ```powershell
     cd db
     .\migrate.ps1
     ```
   - **Linux/Mac**:
     ```bash
     cd db
     ./migrate.sh
     ```

3. Start the services:
   ```bash
   docker-compose up --build
   ```

### Testing

- Unit tests for Go services are located in their respective `*_test.go` files.
- Run tests using:
  ```bash
  go test ./...
  ```

### Debugging

- Use `docker-compose logs <service>` to view logs for a specific service.
- For frontend debugging, use Vue DevTools.

## Project-Specific Conventions

1. **Microservices**:
   - Each service is self-contained with its own database models, handlers, and utilities.
   - Shared functionality is in `services/common/`.

2. **Database Migrations**:
   - Follow the naming convention: `<version>_<description>.<up|down>.sql`
   - Use `golang-migrate` for managing migrations.

3. **Frontend**:
   - Use the Composition API for Vue components.
   - Organize code into `components/`, `pages/`, `services/`, etc.

4. **Docker**:
   - Each service has its own Dockerfile.
   - Use `docker-compose.yml` for orchestration.

## Integration Points

- **WebSocket**: Used for real-time chat and notifications.
- **SQLite**: Lightweight database for all services.
- **Docker**: Ensures consistent environments across development and production.

## Key Files and Directories

- `frontend/`: Frontend codebase
- `services/`: Backend microservices
- `db/migrations/`: Database migration scripts
- `docker-compose.yml`: Docker orchestration

## Examples

### Adding a New Microservice
1. Create a new directory under `services/`.
2. Add `main.go`, `Dockerfile`, and subdirectories (`db/`, `handlers/`, etc.).
3. Update `docker-compose.yml` to include the new service.

### Writing a Migration
1. Create `db/migrations/<version>_<description>.up.sql` and `.down.sql`.
2. Use `golang-migrate` to apply the migration.

---

For further details, refer to the [README.md](../README.md) files in the root and `db/` directories.