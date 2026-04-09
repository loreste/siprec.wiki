# Deployment

## Docker

### Production Image

```bash
docker build -t siprec .
```

The Dockerfile uses a multi-stage build:
1. **builder** - Go 1.25-alpine with bcg729 for G.729 codec
2. **tester** - Runs test suite with coverage
3. **production** - Minimal alpine:edge runtime, non-root user (`siprec:1000`)
4. **development** - Full dev tools with debug port 2345

### Exposed Ports

| Port | Protocol | Service |
|------|----------|---------|
| 8080 | TCP | HTTP API |
| 5060 | UDP/TCP | SIP signaling |
| 5061 | UDP/TCP | SIP (alternative) |
| 5062 | TCP | SIP TLS |
| 10000-20000 | UDP | RTP audio streams |

### Docker Compose

**Production:**

```bash
docker compose up -d
```

**Development** (includes RabbitMQ, Redis, PostgreSQL):

```bash
docker compose -f docker-compose.dev.yml up -d
```

Development services available via profiles:
- **rabbitmq** - RabbitMQ 3 with management UI (ports 5672, 15672)
- **redis** - Redis instance
- **postgres** / **mysql** - Database options

## Makefile Targets

### Build

```bash
make build           # Main binary (CGO enabled for G.729)
make build-mysql     # With MySQL support
make build-race      # With race detector
make build-all       # All binaries
make cross-build     # Linux, macOS, Windows
```

### Test

```bash
make test            # Unit tests
make test-integration # Integration tests
make test-e2e        # End-to-end tests
make test-all        # Everything
make coverage        # Coverage report
make benchmark       # Performance benchmarks
```

### Docker

```bash
make docker-build     # Production image
make docker-build-dev # Development image
make docker-test      # Run tests in Docker
make docker-push      # Push to registry
```

### Development Environment

```bash
make dev-up          # Start dev environment
make dev-down        # Stop dev environment
make dev-logs        # Show logs
make dev-shell       # Shell into container
make dev-rebuild     # Rebuild
```

### Production

```bash
make prod-up         # Start production
make prod-down       # Stop production
make prod-deploy     # Full deploy (build, push, restart)
```

## Build Requirements

| Requirement | Purpose |
|-------------|---------|
| `CGO_ENABLED=1` | Required for bcg729 (G.729 codec) |
| bcg729 library | G.729 audio codec support |
| Go 1.25+ | Language version |
| `mysql` build tag | Optional MySQL/MariaDB support |

## Horizontal Scaling

For high-volume deployments (10,000+ concurrent calls), enable clustering:

```yaml
cluster:
  enabled: true
  node_id: "node-1"
  heartbeat_interval: "5s"
  leader_election: true
  rtp_state_replication: true
  stream_migration: true
  redis:
    mode: "cluster"  # standalone, sentinel, cluster
    addresses: ["redis-1:6379", "redis-2:6379", "redis-3:6379"]
```

Features:
- Leader election for coordinated operations
- RTP state replication across nodes
- Stream migration on node failure
- Distributed rate limiting

## Monitoring

```bash
make health          # Check health endpoint
make metrics         # View Prometheus metrics
make logs            # Application logs
```

Prometheus metrics available at `/metrics` with OpenMetrics format.

## Security Scanning

```bash
make security-scan   # Run govulncheck
```
