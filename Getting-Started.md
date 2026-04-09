# Getting Started

## Prerequisites

- **Go 1.25+**
- **bcg729** library (for G.729 codec support, requires CGO)
- **Docker** (optional, for containerized deployment)

## Installation

### From Source

```bash
git clone https://github.com/loreste/siprec.git
cd siprec
make build
```

For MySQL/MariaDB support:

```bash
make build-mysql
```

### Docker

```bash
# Production image
make docker-build

# Or directly
docker build -t siprec .
```

### Cross-Platform Build

```bash
make cross-build  # Builds for Linux, macOS, Windows
```

## First Run

### Minimal Configuration

The server runs with sensible defaults. At minimum, set the SIP host:

```bash
export SIP_HOST=0.0.0.0
./siprec
```

### With a Config File

Create `config.yaml`:

```yaml
network:
  host: "0.0.0.0"
  ports: [5060]
  rtp_port_min: 10000
  rtp_port_max: 20000

http:
  port: 8080
  enabled: true

recording:
  directory: "./recordings"
  format: "wav"
  combine_legs: true
```

Run:

```bash
./siprec
# or
CONFIG_FILE=config.yaml ./siprec
```

### With Docker Compose

```bash
# Development environment (includes RabbitMQ, Redis)
make dev-up

# Production
make prod-up
```

## Verify It's Running

```bash
# Health check
curl http://localhost:8080/health

# Liveness probe
curl http://localhost:8080/health/live

# Readiness probe (checks dependencies)
curl http://localhost:8080/health/ready

# Status with version
curl http://localhost:8080/status
```

## Configuration Loading Order

The server searches for configuration in this order (highest priority first):

1. **Environment variables** (always override)
2. `$CONFIG_FILE` environment variable path
3. `./config.yaml`, `./config.yml`, or `./config.json` (working directory)
4. `/etc/siprec/config.yaml`
5. `$HOME/.siprec/config.yaml`
6. Built-in default values

## Next Steps

- [Configuration](Configuration) - Full reference for all options
- [STT Providers](STT-Providers) - Set up speech-to-text
- [Deployment](Deployment) - Production deployment guide
