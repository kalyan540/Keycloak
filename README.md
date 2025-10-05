# Keycloak Docker Setup

This directory contains a Docker Compose setup for running Keycloak in development mode.

## Quick Start

1. Navigate to this directory:
   ```bash
   cd Dev/Keycloak
   ```

2. Start Keycloak:
   ```bash
   docker compose up -d
   ```

3. Access Keycloak Admin Console:
   - URL: http://localhost:8080
   - Username: `admin`
   - Password: `admin`

## Commands

### Start Keycloak
```bash
docker compose up -d
```

### Stop Keycloak
```bash
docker compose down
```

### View Logs
```bash
docker compose logs -f keycloak
```

### Restart Keycloak
```bash
docker compose restart keycloak
```

### Check Status
```bash
docker compose ps
```

## Configuration

The configuration is managed through the `keycloak.env` file. You can modify the following variables:

- `KC_BOOTSTRAP_ADMIN_USERNAME`: Admin username (default: admin)
- `KC_BOOTSTRAP_ADMIN_PASSWORD`: Admin password (default: admin)
- `KC_DB`: Database type (default: dev-file for development)
- `KC_HOSTNAME`: Hostname (default: localhost)
- `KC_HOSTNAME_PORT`: Port (default: 8080)
- `KC_HTTP_ENABLED`: Enable HTTP (default: true)
- `KC_LOG_LEVEL`: Log level (default: INFO)

## Features

- **Development Mode**: Uses `start-dev` command for faster startup
- **Health Check**: Built-in health monitoring
- **Auto Restart**: Container restarts unless manually stopped
- **Local Binding**: Only accessible from localhost (127.0.0.1:8080)
- **File-based Database**: Uses H2 database for development (no external database required)

## Notes

- This setup is configured for development use only
- Data is stored in a file-based H2 database (not persistent across container recreation)
- For production use, consider using a proper database and HTTPS configuration
- The container will automatically start on system boot due to the `restart: unless-stopped` policy
