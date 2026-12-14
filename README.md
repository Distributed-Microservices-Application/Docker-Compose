# Docker-Compose

Runs the full distributed stack locally.

## Stack

```mermaid
flowchart LR
    Client[Client / k6] -->|gRPC Add(a,b)| A[Service-A :50051]
    A -->|INSERT pending sum| ADB[(service-a-db\nPostgres)]
    W[Outbox Worker\nevery 3s] -->|claim pending| ADB
    W -->|publish sum event| K[(Kafka\nservice-a.sums)]
    K -->|consume| B[Service-B :3000]
    B -->|UPDATE running total| BDB[(db\nPostgres)]
    User[User] -->|GET /sum| B

    P[Prometheus :9090] -->|scrape /metrics| A
    P -->|scrape /metrics| B
    G[Grafana :3001] -->|query| P
```

- **Service-A** (Go, gRPC, `:50051`) receives two numbers, returns the sum, and writes it to a PostgreSQL outbox. Exposes Prometheus metrics on `:9101/metrics`.
- **Outbox worker** (inside Service-A) polls pending outbox rows every **3 seconds** and publishes them to Kafka.
- **Kafka** (Apache Kafka, KRaft, no Zookeeper) transports sum events.
- **Service-B** (Node.js, HTTP, `:3000`) consumes sum events and adds them to a running total in PostgreSQL. Exposes `/metrics`.
- **db** (PostgreSQL 17) stores Service-B's running total.
- **service-a-db** (PostgreSQL 17) stores Service-A's outbox messages.
- **Prometheus** scrapes metrics.
- **Grafana** visualizes metrics (pre-provisioned datasource + dashboard).

## Requirements

- Docker Engine + Docker Compose v2+

## Start

```bash
docker compose up --build -d
```

Compose starts dependencies in order (Postgres/Kafka healthy before services that depend on them).

## Send two numbers and read the result

Send numbers via the one-shot gRPC client (profile `tools`):

```bash
docker compose run --rm client 5 7
# 5 + 7 = 12
```

Negative numbers need `--` so Go's flag parser doesn't treat them as flags:

```bash
docker compose run --rm client -- -3 10
# -3 + 10 = 7
```

Read the running total from Service-B (wait a few seconds for the 3s outbox poll + consumer):

```bash
curl http://localhost:3000/sum
# {"total":19}
```

## Useful commands

```bash
docker compose ps
docker compose logs -f service-a service-b
docker compose down        # stop, keep volumes
docker compose down -v     # stop and delete DB/outbox/Kafka volumes
```

## Endpoints / Ports

| Service | Host port | Container port | Notes |
|---|---:|---:|---|
| Service-A gRPC | `50051` | `50051` | `Calculator.Add` |
| Service-A metrics | `9101` | `9101` | `/metrics`, `/healthz` |
| Service-B HTTP | `3000` | `3000` | `/sum`, `/add`, `/health`, `/metrics` |
| Prometheus | `9090` | `9090` | UI / PromQL |
| Grafana | `3001` | `3000` | admin / admin |
| PostgreSQL (Service-B) | internal | `5432` | volume `pgdata` |
| PostgreSQL (Service-A) | internal | `5432` | volume `service_a_pgdata` |
| Kafka | internal | `9092` | volume `kafkadata` |

## Configuration

| Service | Variable | Default (compose) | Purpose |
|---|---|---|---|
| Service-A | `DATABASE_URL` | `postgres://...@service-a-db:5432/service_a` | Outbox PostgreSQL connection |
| Service-A | `KAFKA_BROKERS` | `kafka:9092` | Kafka brokers |
| Service-A | `KAFKA_TOPIC` | `service-a.sums` | Kafka topic for sum events |
| Service-A | `LISTEN_ADDR` | `:50051` | gRPC listen address |
| Service-A | `METRICS_ADDR` | `:9101` | Metrics/health HTTP server |
| Service-B | `DATABASE_URL` | `postgres://...@db:5432/sums` | PostgreSQL connection string |
| Service-B | `KAFKA_BROKERS` | `kafka:9092` | Kafka brokers |
| Service-B | `KAFKA_TOPIC` | `service-a.sums` | Kafka topic to consume |
| Service-B | `KAFKA_GROUP_ID` | `service-b-sum-consumer` | Kafka consumer group |
| Service-B | `PORT` | `3000` | HTTP listen port |

## Monitoring

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (`admin` / `admin`, dashboard: "Distributed Sum Overview")
- Service-A metrics: http://localhost:9101/metrics
- Service-B metrics: http://localhost:3000/metrics

See also: [`../prometheus/README.md`](../prometheus/README.md), [`../grafana/README.md`](../grafana/README.md).
