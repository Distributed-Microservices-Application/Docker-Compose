# Docker-Compose

Runs the full stack: Service-A (gRPC) + outbox DB + Kafka + Service-B (HTTP) + DB + Prometheus + Grafana.

## Run

```bash
docker compose up --build -d
```

## Use

```bash
# Send two numbers to Service-A
docker compose run --rm client 5 7        # 5 + 7 = 12

# Read running total from Service-B (wait a few seconds for outbox worker + Kafka)
curl http://localhost:3000/sum             # {"total":12}
```

```bash
docker compose down      # stop (keep volumes)
docker compose down -v   # stop and delete data
```

## Ports

| Service | Host port |
|---|---:|
| Service-A gRPC | `50051` |
| Service-A metrics | `9101` |
| Service-B API | `3000` |
| Prometheus | `9090` |
| Grafana | `3001` (admin/admin) |
