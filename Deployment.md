The deployment is done using Docker. The easiest way is to use the latest docker image provided in the container registry here on github. The following `docker-compose.yml` file can be used to deploy the whole stack with the TH1 backend, a dedicated database and metabase for visualization. Building on top of the quickstart tips in the [README.md](../blob/main/README.md) this page will describe how to set up the TH1 Application using docker.

## Prerequisites
Before starting, ensure the following requirements are met:
* Cloned TH1 repository
* Docker installed (tested with v27.5.1)
* Docker Compose installed (tested with v2.32.4)
* Free ports available: 8080, 5432, and 8085

## Overview
The docker/docker-compose.yaml file includes all necessary settings to spin up the entire stack for local development or testing.
The stack consists of:

* TH1 Backend
* PostgreSQL Database
* Metabase (with its own database)

> [!NOTE]
> It is strongly recommended to **not** use the default values!

## Starting and Stopping the Stack

### Start the stack

Run the following command from the repository root:

```bash
docker compose -f docker/docker-compose.yaml up -d && docker compose -f docker/docker-compose.yaml logs -f
```
* The first run will build the application image.
* Subsequent runs will reuse the cached image.
* Pressing `CTRL+C` stops only the log output, not the containers.

### Stop the stack
To stop and remove the containers:
docker compose -f docker/docker-compose.yaml down

### Rebuilding the app image

As stated above, the build will be performed once and then be cached. If you are working on the code and need to rebuild the image based on your changes, you need to pass the `--build` flag to the starting command:

```bash
docker compose -f docker/docker-compose.yaml up -d --build && docker compose -f docker/docker-compose.yaml logs -f
```

### Running selected services

In case you only need selected services, for example the database for local testing, you can run the following command:

```bash
docker compose -f docker/docker-compose.yaml up -d db && docker compose -f docker/docker-compose.yaml logs -f
```

Note the **db** after the `-d` flag selecting only the db service.

### Tips and tricks

Here are some tips and tricks you can keep in mind when developing or deploying the application.

- The default db config is to expose the port to localhost. This is useful during testing. However, when deployed, you might want to remove the port publishing from the db config in the `docker-compose.yaml` file so only services in the same docker network can access the database. This will increase the security.

## Docker-Compose

```yaml
name: Th1nk

services:

  th1nk-backend:
    image: ghcr.io/uol-esis/th1:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      TZ: Europe/Berlin
      # disable security for easier demonstration
      SPRING_PROFILES_ACTIVE: noSecurity
      LOGGING_LEVEL_DE_UOL_PGDOENER_TH1: DEBUG
      SERVER_FORWARD-HEADERS-STRATEGY: framework
      SPRING_DATASOURCE_USERNAME: th1nk
      SPRING_DATASOURCE_PASSWORD: p4ssw0rd
      SPRING_DATASOURCE_URL: "jdbc:postgresql://th1nk-db:5432/th1nk"
      TH1_SECURITY_ALLOWEDORIGINS: https://th1nk.example.com
      TH1_MB_API_KEY: <key>
      TH1_MB_API_GENERAL_KEY: <API_KEY_GENERATED_IN_METABASE>
      TH1_MB_BASEPATH: http://metabase:3000/api
    depends_on:
      th1nk-db:
        condition: service_healthy
    networks:
      - th1nk-network

  th1nk-db:
    image: postgres:17.4-alpine
    container_name: th1nk-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: th1nk
      POSTGRES_USER: th1nk
      POSTGRES_PASSWORD: p4ssw0rd
      PGUSER: th1nk
    volumes:
      - th1nk-data:/var/lib/postgresql/data
    networks:
      - th1nk-network
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready" ]
      interval: 5s
      timeout: 5s
      retries: 10

  metabase-db:
    image: postgres:17.4-alpine
    container_name: metabase-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: bi
      POSTGRES_USER: bi
      POSTGRES_PASSWORD: bi
      PGUSER: bi
    volumes:
      - metabase-data:/var/lib/postgresql/data
    networks:
      - metabase-network
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready" ]
      interval: 5s
      timeout: 5s
      retries: 10

  metabase:
    image: metabase/metabase
    container_name: metabase
    restart: unless-stopped
    environment:
      MB_DB_TYPE: postgres
      MB_DB_DBNAME: bi
      MB_DB_PORT: 5432
      MB_DB_USER: bi
      MB_DB_PASS: bi
      MB_DB_HOST: metabase-db
      MB_API_KEY: <key>
    ports:
      - "3000:3000"
    depends_on:
      metabase-db:
        condition: service_healthy
      th1nk-db:
        condition: service_healthy
    networks:
      - metabase-network 
      - th1nk-network

networks:
  metabase-network:
    name: metabase-network
  th1nk-network:
    name: th1nk-network

volumes:
  th1nk-data:
  metabase-data:  
```

## Metabase Configuration

The communication between the `th1nk-backend` and `metabase` relies on two distinct keys:

1. **`MB_API_KEY` (Internal Key):** A self-chosen key used by both containers to identify internal communication. **The
   value must be the same in both services.**
2. **`TH1_MB_API_GENERAL_KEY` (Admin Key):** The **Master API Key** generated manually by an administrator inside the
   running Metabase application. This key grants the TH1 backend administrative access to Metabase.

## Managing Secrets with `.env`

For all Docker deployments, use a `.env` file (placed next to your `docker-compose.yml`) to manage sensitive environment
variables.

**Example `.env` File Content:**

```dotenv
# .env file content (Do not commit to version control!)

# Database Credentials
SPRING_DATASOURCE_USERNAME=th1nk
SPRING_DATASOURCE_PASSWORD=p4ssw0rd

# Metabase Keys: MUST BE IDENTICAL for internal container communication
MB_API_KEY=key

# Metabase Master Key: Key generated by Metabase Admin
TH1_MB_API_GENERAL_KEY=key
```

## Summary

* Use the provided docker-compose.yaml to quickly start the full stack.
* Store sensitive credentials in a .env file (never commit it).
* Ensure MB_API_KEY is identical in both the backend and Metabase containers.

