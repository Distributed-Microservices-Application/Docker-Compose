# Docker-Compose

Runs the whole distributed stack:

```
client ──gRPC──▶ Service-A ──Kafka(topic: service-a.sums)──▶ Service-B ──▶ PostgreSQL
```

- **Service-A** (Go, gRPC, port `50051`) receives two numbers, computes their
  sum, and publishes the result to Kafka.
- **Kafka** (Apache Kafka, KRaft mode) transports sum events from Service-A to
  Service-B.
- **Service-B** (Node.js, HTTP, port `3000`) consumes sum events and adds them
  to a running total stored in PostgreSQL.
- **db** (PostgreSQL 17, port `5432`, internal only) stores the running total.

## Requirements

- Docker Engine + Docker Compose v2+

## Start the stack

From this directory:

```bash
docker compose up --build -d
```

Compose builds the services and starts them in dependency order. Kafka and
PostgreSQL start first; Service-B waits for both and consumes Kafka messages;
Service-A waits for Kafka and Service-B.

## Send two numbers to Service-A

The stack includes a one-shot `client` helper (in the `tools` profile). It
connects to Service-A inside the Compose network:

```bash
docker compose run --rm client 5 7
# 5 + 7 = 12
```

Negative numbers need a `--` so Go's flag parser does not treat them as flags:

```bash
docker compose run --rm client -- -3 10
# -3 + 10 = 7
```

If the `client` image has not been built yet, the first `run` builds it
automatically. Use `docker compose run --rm --build client 5 7` to force a
rebuild after changing Service-A's client code.

## Check the running total in Service-B

Every successful Service-A call adds its sum to Service-B's total:

```bash
curl localhost:3000/sum
# {"total":19}
```

Service-B records the sum as a 64-bit integer, so values beyond JavaScript's
safe integer range come back as a JSON string:

```bash
docker compose run --rm client 9007199254740993 1
# 9007199254740993 + 1 = 9007199254740994

curl localhost:3000/sum
# {"total":"9007199254741013"}   (previous total + 9007199254740994)
```

Useful Service-B endpoints:

| Method | Path      | Description                |
| ------ | --------- | -------------------------- |
| `GET`  | `/sum`    | Current running total      |
| `POST` | `/add`    | Add `{"number": N}`        |
| `GET`  | `/health` | Database health check      |

## Logs and status

```bash
docker compose ps
docker compose logs -f service-a service-b
```

## Stop the stack

```bash
docker compose down        # stop containers, keep the database volume
docker compose down -v     # stop containers and delete the stored total
```

## Ports

| Service        | Host port | Container port |
| -------------- | --------- | -------------- |
| Service-A gRPC | `50051`   | `50051`        |
| Service-B HTTP | `3000`    | `3000`         |
| PostgreSQL     | –         | `5432`         |

## Configuration

| Service   | Variable         | Default                     | Purpose                          |
| --------- | ---------------- | --------------------------- | -------------------------------- |
| Service-A | `SERVICE_B_URL`  | `http://localhost:3000`     | Where to forward computed sums   |
| Service-A | `LISTEN_ADDR`    | `:50051`                    | gRPC listen address              |
| Service-B | `DATABASE_URL`   | local Postgres connection   | PostgreSQL connection string     |
| Service-B | `PORT`           | `3000`                      | HTTP listen port                 |

The values in `docker-compose.yml` are set so the containers reach each other
by service name (`service-b`, `db`).
