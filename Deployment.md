The deployment is done using Docker. The easiest way is to use the latest docker image provided in the container registry here on github. The following `docker-compose.yml` file can be used to deploy the whole stack with the TH1 backend, a dedicated database and metabase for visualization.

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


> [!NOTE] 
> For correct communication of `TH1` with `Metabase` an `API KEY` needs to be generated as an admin in `Metabase`. This variable needs to be provided as `TH1_MB_API_GENERAL_KEY`. Furthermore, the env variable `MB_API_KEY`/`TH1_MB_API_KEY` needs to be set for both the backend and metabase. `MB_API_KEY` needs to be equal for both containers but the value itself can be freely chosen.

### Run it

When everything is in place the whole stack can be started using the following command:

```sh
docker compose up -d
```