Building on top of the quickstart tips in the [README.md](../blob/main/README.md) this page will describe how to set up the TH1 Application using docker.

**Prerequisites:**
- cloned Repository of TH1
- Docker and Docker Compose (tested with v27.5.1 and v2.32.4 respectively)
- free ports 5432 and 8080

### Setup

In order to spin up the containers, some environment variables need to be set up. The `docker` folder in the root directory of the repository contains sample files with all required env variables.

To make the samples usable for docker compose, you might simply **duplicate** the sample files and **remove** the `.sample` ending. When done you should have files called like `db.env` with lines like `POSTGRES_USER=example`.

Each service will have its own `[service].env` file. However, the TH1 Application will have a env file called simply `.env`.

The sample env files are set up to be ready to use in the duplicated state. However, it is strongly recommend to change the values when using the application.

> [!NOTE]
> It is strongly recommended to **not** use the default values!

With this done, we can proceed to start the application.

### Running the application

To run the whole stack you can use the following command in the root of the repository:

```bash
docker compose -f docker/docker-compose.yml up -d && docker compose logs -f
```

On the very first run of this command, the application will be build. Further runs will use the cached image. Both the application and the database will run in the background so performing `CTRL+C` will not stop the containers from running but only stop the logs from showing. To stop the stack run the following command again in the root of the repository:

```bash
docker compose -f docker/docker-compose.yml down
```

#### Rebuilding the app image

As stated above, the build will be performed once and then be cached. If you are working on the code and need to rebuild the image based on your changes, you need to pass the `--build` flag to the starting command:

```bash
docker compose -f docker/docker-compose.yml up -d --build && docker compose logs -f
```

#### Running selected services

In case you only need selected services, for example the database for local testing, you can run the following command:

```bash
docker compose -f docker/docker-compose.yml up -d db && docker compose logs -f
```

Note the **db** after the `-d` flag selecting only the db service.

### Tips and tricks

Here are some tips and tricks you can keep in mind when developing or deploying the application.

- The default db config is to expose the port to localhost. This is useful during testing. However, when deployed, you might want to remove the port publishing from the db config in the `docker-compose.yml` file so only services in the same docker network can access the database. This will increase the security.
