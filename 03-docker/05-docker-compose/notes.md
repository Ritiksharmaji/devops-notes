# Docker Compose — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Introduction to Docker Compose](01-introduction-to-docker-compose.md) | One YAML file describes services, networks and volumes; `up` creates them, `down` removes them |
| 2 | [Running a multi-container application](02-multi-container-application.md) | Web + API + Postgres, started in the right order with health checks |
| 3 | [Compose for development and production](03-compose-dev-and-production.md) | A base file plus small override files, with watch, profiles, secrets and scaling |

## Cheat sheet

```bash
# no-run  (templates)
docker compose up -d --build --wait     # build, start, wait until healthy
docker compose ps -a                    # state of every service
docker compose logs -f --tail 50 api    # follow logs
docker compose exec api sh              # shell in a running container
docker compose run --rm api npm test    # one task in a new container
docker compose config                   # final file after variables and merging
docker compose watch                    # sync code changes into containers
docker compose up -d --scale api=3      # three copies of one service
docker compose --profile tools up -d    # include optional services
docker compose -f compose.yaml -f compose.prod.yaml up -d
docker compose down                     # remove containers and networks
docker compose down -v                  # also remove volumes = delete the data
```

## The file in one look

```yaml
name: myapp
services:
  api:
    build: ./api
    ports: ["8080:3000"]                 # host:container
    environment:
      DB_HOST: db                        # service name = host name
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?missing}
    volumes: [db-data:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U postgres"]
      interval: 5s
volumes:
  db-data:
```

## Which one when

| Choice | Use this | When |
|---|---|---|
| `depends_on` condition | `service_started` | Order is enough |
| | `service_healthy` | The other service must be ready (database) |
| | `service_completed_successfully` | A one-time job must finish first (migration) |
| `.env` vs `env_file` | `.env` | Fill `${...}` in the Compose file |
| | `env_file:` | Give variables to the container |
| `exec` vs `run` | `exec` | Look inside a running container |
| | `run --rm` | A one-time task in a new container |
| `stop` vs `down` | `stop` | Pause work, keep the containers |
| | `down` | Remove containers and networks |
| Watch vs bind mount | `watch` | Images with `node_modules`, Mac and Windows |
| | bind mount | Simple cases |
| Compose vs Kubernetes | Compose | Development, CI, one server |
| | Kubernetes or ECS | Many servers, zero downtime, autoscaling |

**Who wins for a variable** (strongest first): `run -e`, then `environment:`, then `env_file:`, then `ENV` in the image. When filling `${...}`, the shell wins over `.env`.

## Traps to remember

- `localhost` inside a container is that container. Use the service name.
- Between containers use the **container** port, not the published one.
- Plain `depends_on` waits for "started", not for "ready".
- `down -v` deletes the database volume.
- `POSTGRES_PASSWORD` works only when the volume is empty.
- `restart` does not read changes in the file. `up -d` does.
- `ports` from several files are added together, not replaced.
- `-f` turns off the automatic `compose.override.yaml`.
- Write `$$VAR` when the container should read the variable.
- No `version:` line, and `docker compose` with a space.

### One line to remember

**Compose = the whole app in one file: services find each other by name, health checks decide the order, volumes keep the data.**

## Practice questions

**1.** Your API gets `ECONNREFUSED 127.0.0.1:5432`, but the database container runs. Why?

<details><summary>Answer</summary>

The API connects to `localhost`, which is its own container. The host must be the service name, for example `db`, with port 5432.
</details>

**2.** `db` has `ports: ["5433:5432"]`. Which address does the API use, and which one do you use from your laptop?

<details><summary>Answer</summary>

The API uses `db:5432`, because the containers share a network. From the laptop it is `localhost:5433`. If only the API needs the database, remove `ports` completely.
</details>

**3.** You have `depends_on: [db]`, but the API still crashes at the first start. How do you fix it?

<details><summary>Answer</summary>

Add a `healthcheck` to `db`, and use the long form with `condition: service_healthy`. Also add connection retries in the API, because the database can restart later.
</details>

**4.** What is the difference between `docker compose down` and `docker compose down -v`?

<details><summary>Answer</summary>

Both remove the containers and networks of the project. `-v` also removes its named volumes, so the data is lost.
</details>

**5.** You changed `POSTGRES_PASSWORD` in `.env`, and now the login fails. Why?

<details><summary>Answer</summary>

The image uses this variable only when it creates a new, empty database. The volume still has the old password. Change it with `ALTER USER`, or delete the volume if the data is not needed.
</details>

**6.** How do you use one app definition for development and production?

<details><summary>Answer</summary>

Keep shared settings in `compose.yaml`. Put development settings in `compose.override.yaml`, which loads by itself. Put production settings in `compose.prod.yaml`, and start with `-f compose.yaml -f compose.prod.yaml`.
</details>

**7.** `docker compose up -d --scale web=3` fails with "port is already allocated". Why?

<details><summary>Answer</summary>

`web` has a fixed host port, and only one container can own it. Remove the port from the scaled service and put a proxy in front.
</details>

**8.** An API container is `unhealthy` for an hour with `restart: always`. Why does Docker not restart it?

<details><summary>Answer</summary>

Restart policies react only when the main process **stops**. Plain Docker only marks the container as unhealthy. Kubernetes liveness probes do restart it. With Compose, make the app exit when it cannot recover.
</details>
