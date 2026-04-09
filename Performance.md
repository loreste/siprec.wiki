# Performance

## Benchmarks

Load test results on standard hardware:

| Concurrent Calls | Duration | Transport | Success Rate | Peak Memory | Peak CPU |
|-----------------|----------|-----------|--------------|-------------|----------|
| 100 | 30s | UDP | 100% | 46 MB | ~1% |
| 1,000 | 30s | UDP | 100% | 70 MB | ~2% |
| 5,000 | 30s | UDP | 100% | 356 MB | ~7% |
| 6,000 | 5 min | TCP | 100% | 1,006 MB | ~5% |
| 10,000 | 30s | UDP | 100% | 548 MB | ~11% |
| 20,000 | 30s | UDP | 100% | 1,554 MB | ~17% |

## Key Metrics

- **Memory per call**: ~55 KB
- **CPU per call**: ~0.001%
- **SIP signaling latency**: Sub-50 ms
- **STT streaming latency**: <100 ms
- **RTP throughput**: 10,000+ packets/sec per core

## Tuning

### Resource Limits

```yaml
resources:
  max_concurrent_calls: 500     # Increase for larger deployments
  max_rtp_streams: 1500         # Typically 2-3x max calls
  worker_pool_size: 0           # 0 = auto-size by CPU count
  max_memory_mb: 0              # 0 = unlimited
```

### RTP Port Range

For high call volumes, ensure sufficient port range:

```yaml
network:
  rtp_port_min: 10000
  rtp_port_max: 40000          # 30,000 ports for 15,000 calls
```

### AMQP Worker Pool

The AMQP transcription listener runs 32 workers with a 5,000-message buffer by default. Under extreme load, messages are dropped with backpressure rather than blocking.

### STT Concurrency

Each STT stream runs in its own goroutine with a 4 KB buffered pipe. STT backpressure never blocks RTP processing.

## Running Benchmarks

```bash
make benchmark
```

## Monitoring

### Prometheus Metrics

Available at `GET /metrics`:

- `siprec_rtp_packets_received_total` - RTP packet count
- `siprec_rtp_processing_time` - RTP processing latency
- `siprec_sip_requests_total` - SIP request count by method
- `siprec_sip_sessions_active` - Current active sessions
- `siprec_stt_requests_total` - STT requests by provider and status
- `siprec_stt_latency_seconds` - STT latency histogram
- `siprec_active_calls` - Current active calls

### Health Endpoints

- `GET /health` - Aggregate health
- `GET /health/live` - Liveness (always 200)
- `GET /health/ready` - Readiness (checks dependencies)

### Real-Time Analytics

Connect via WebSocket at `/ws/analytics` for live event streaming.
