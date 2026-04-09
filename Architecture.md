# Architecture

## Project Structure

```
siprec/
├── cmd/
│   ├── siprec/          Main server binary
│   ├── siprecctl/       CLI administrative tool
│   └── testenv/         Test environment setup
├── pkg/
│   ├── alerting/        Multi-channel alerting (email, webhook, Slack)
│   ├── audio/           Audio codecs, VAD, noise reduction, encryption
│   ├── auth/            RBAC and API authentication
│   ├── backup/          Cloud storage backends (S3, GCS, Azure)
│   ├── cdr/             Call Detail Records
│   ├── circuitbreaker/  Circuit breaker pattern implementation
│   ├── cli/             CLI utilities
│   ├── cluster/         Distributed orchestration (Redis-backed)
│   ├── compliance/      PCI DSS and GDPR compliance
│   ├── config/          Configuration loading and validation
│   ├── core/            Core types and interfaces
│   ├── correlation/     Request correlation and tracing
│   ├── database/        MySQL/MariaDB integration
│   ├── elasticsearch/   Analytics persistence
│   ├── encryption/      AES-256-GCM, ChaCha20-Poly1305, key rotation
│   ├── errors/          Error types and handling
│   ├── http/            HTTP API server and handlers
│   ├── lawfulintercept/ LEA delivery with mTLS
│   ├── media/           RTP/SRTP processing, jitter buffer, WAV combining
│   ├── messaging/       AMQP/RabbitMQ client, circuit breaker, worker pool
│   ├── metrics/         Prometheus metrics collection
│   ├── performance/     Performance monitoring
│   ├── pii/             PII detection and redaction
│   ├── ratelimit/       Rate limiting
│   ├── realtime/        Real-time analytics and WebSocket hub
│   ├── resources/       Resource management (ports, memory)
│   ├── security/        Audit logging
│   ├── session/         Session store (memory-backed, sharded map)
│   ├── sip/             SIP protocol stack and handler
│   ├── siprec/          SIPREC metadata parsing (RFC 7865/7866)
│   ├── stt/             Speech-to-text providers and manager
│   ├── telemetry/       OpenTelemetry tracing
│   ├── util/            Shared utilities
│   ├── version/         Version information
│   └── warnings/        Warning collection
├── test/
│   ├── e2e/             End-to-end tests
│   ├── integration/     Integration tests
│   ├── unit/            Unit tests
│   └── providers/       STT provider resilience tests
├── docs/                Documentation
├── examples/            Example integrations
└── Makefile, Dockerfile, docker-compose files
```

## Component Diagram

```
                    ┌─────────────────────────────┐
                    │        SIP/SBC Device        │
                    │  (Oracle, Cisco, Avaya, etc) │
                    └──────────┬──────────────────┘
                               │ SIP INVITE (SIPREC)
                               ▼
                    ┌──────────────────────┐
                    │    SIP Handler       │
                    │  (pkg/sip)           │
                    └──────┬───────────────┘
                           │
              ┌────────────┼────────────────┐
              ▼            ▼                 ▼
     ┌──────────────┐ ┌──────────┐  ┌──────────────┐
     │ RTP/Media    │ │ SIPREC   │  │ Session      │
     │ (pkg/media)  │ │ Metadata │  │ Store        │
     └──────┬───────┘ └──────────┘  └──────────────┘
            │
    ┌───────┼──────────────┐
    ▼       ▼              ▼
┌────────┐ ┌───────────┐ ┌──────────────┐
│ WAV    │ │ Audio     │ │ STT Provider │
│ Writer │ │ Processor │ │ Manager      │
└───┬────┘ └───────────┘ └──────┬───────┘
    │                           │
    ▼                           ▼
┌────────────┐          ┌──────────────┐
│ Cloud      │          │ Transcription│
│ Storage    │          │ Service      │
│ (S3/GCS/  │          └──────┬───────┘
│  Azure)    │                 │
└────────────┘        ┌───────┼────────┐
                      ▼       ▼        ▼
               ┌──────────┐ ┌────┐ ┌──────┐
               │ AMQP/    │ │ WS │ │ HTTP │
               │ RabbitMQ │ │ Hub│ │ API  │
               └──────────┘ └────┘ └──────┘
```

## Resilience Design

### Circuit Breaker Pattern

All external integrations are wrapped with circuit breakers:

- **STT providers** - Per-provider circuit breaker with health scoring
- **AMQP client** - Circuit breaker with fallback logging
- **Cloud storage** - Retry with backoff

Circuit breaker states: **Closed** (normal) → **Open** (failing, fast-fail) → **Half-Open** (recovery test)

### Isolation Guarantees

- **AMQP failures cannot block SIP/RTP** - Non-blocking publish queue (5,000 buffer), 32-worker async pool
- **STT failures cannot block recording** - Separate goroutine with buffered pipe, panic recovery
- **Cluster operations cannot block RTP** - Registration, unregistration, and tracing run in goroutines
- **All subsystems initialize independently** - Server starts even if AMQP, STT, or Redis are unavailable

### Concurrency Model

- Sharded session map for lock-free concurrent access
- Atomic counters for metrics (no mutex contention)
- sync.Pool for message objects (reduced GC pressure)
- Worker pool pattern for AMQP publishing
- Buffered pipe pattern to decouple RTP from STT
- Redis pub/sub for cluster event propagation

### Cluster Integration Points

The cluster module is wired into the call lifecycle at three points:

1. **SIP INVITE** — RTP stream state is registered in Redis; distributed trace is started
2. **Active call** — Background sync loop refreshes stream state every 30 seconds
3. **Call teardown** — Stream state is unregistered; trace span is completed

On graceful shutdown, active streams are migrated to a peer node before the orchestrator stops.

See [Clustering](Clustering) for full details.

## Vendor Integration

Tested with major SBC/PBX vendors:
- Oracle SBC
- Cisco CUBE
- Avaya SBCE
- NICE
- Genesys
- FreeSWITCH
- Asterisk
