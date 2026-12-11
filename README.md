# Docker-Compose

Runs the whole distributed stack:

```
client ──gRPC──▶ Service-A ──(DB outbox)──▶ Service-A worker ──Kafka(topic: service-a.sums)──▶ Service-B ──▶ PostgreSQL
                                                                                                      │
                                                                                                      ├── /metrics
Prometheus ──scrapes──▶ Service-A :9101/metrics ───────────────────────────────────────────────────────┘
      │
      └──scrapes──▶ Service-B :3000/metrics
Grafana ──queries──▶ Prometheus
```

- **Service-A** (Go, gRPC, port `50051`) receives two numbers, computes their
  sum, and writes it to a PostgreSQL **outbox table**. It also exposes
  Prometheus metrics on `:9101/metrics`.
- **Service-A outbox worker** (runs inside Service-A) polls pending outbox rows
  every **3 seconds** and publishes them to Kafka.
- **Kafka** (Apache Kafka, KRaft mode) transports sum events from Service-A to
  Service-B.
- **Service-B** (Node.js, HTTP, port `3000`) consumes sum events and adds them
  to a running total stored in PostgreSQL. It also exposes `/metrics`.
- **db** (PostgreSQL 17) stores Service-B's running total.
- **service-a-db** (PostgreSQL 17) stores Service-A's outbox messages.
- **Prometheus** scrapes Service-A/Service-B metrics.
- **Grafana** visualizes the metrics (pre-provisioned datasource + dashboard).

## Requirements

- Docker Engine + Docker Compose v2+

## Start the stack

From this directory:

```bash
docker compose up --build -d
```

Compose builds the services and starts them in dependency order. PostgreSQL
instances and Kafka start first; Service-B waits for its DB and Kafka; Service-A
waits for its outbox DB, Kafka, and Service-B.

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

## Check the running total in Service-B

Every successful Service-A call is first stored in Service-A's outbox DB, then
published to Kafka by the worker (every 3s), then consumed by Service-B:

```bash
curl localhost:3000/sum
# {"total":19}
```

If you check immediately after the gRPC call, wait a few seconds for the outbox
worker + Kafka consumer to process the message.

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
docker compose down        # stop containers, keep the database volumes
docker compose down -v     # stop containers and delete stored totals/outbox data
```

## Monitoring (Prometheus + Grafana)

The compose stack includes monitoring out of the box:

- Prometheus UI: http://localhost:9090
- Grafana UI: http://localhost:3001 (admin / admin)
- Service-A metrics: http://localhost:9101/metrics
- Service-B metrics: http://localhost:3000/metrics

Grafana is auto-provisioned with a Prometheus datasource and a dashboard named
**"Distributed Sum Overview"**.

## Ports

| Service          | Host port | Container port |
| ---------------- | --------- | -------------- |
| Service-A gRPC   | `50051`   | `50051`        |
| Service-A metrics| `9101`    | `9101`         |
| Service-B HTTP   | `3000`    | `3000`         |
| Prometheus       | `9090`    | `9090`         |
| Grafana          | `3001`    | `3000`         |
| PostgreSQL (B)   | –         | `5432`         |
| PostgreSQL (A)   | –         | `5432`         |
| Kafka            | –         | `9092`         |

## Configuration

| Service   | Variable         | Default (compose)                           | Purpose                          |
| --------- | ---------------- | ------------------------------------------- | -------------------------------- |
| Service-A | `DATABASE_URL`   | `postgres://...@service-a-db:5432/service_a`| Outbox PostgreSQL connection     |
| Service-A | `KAFKA_BROKERS`  | `kafka:9092`                                | Kafka brokers                    |
| Service-A | `KAFKA_TOPIC`    | `service-a.sums`                            | Kafka topic for sum events       |
| Service-A | `LISTEN_ADDR`    | `:50051`                                    | gRPC listen address              |
| Service-A | `METRICS_ADDR`   | `:9101`                                     | Prometheus metrics/health HTTP server |
| Service-B | `DATABASE_URL`   | `postgres://...@db:5432/sums`               | PostgreSQL connection string     |
| Service-B | `KAFKA_BROKERS`  | `kafka:9092`                                | Kafka brokers                    |
| Service-B | `KAFKA_TOPIC`    | `service-a.sums`                            | Kafka topic to consume           |
| Service-B | `KAFKA_GROUP_ID` | `service-b-sum-consumer`                    | Kafka consumer group             |
| Service-B | `PORT`           | `3000`                                      | HTTP listen port                 |
