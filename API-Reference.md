# API Reference

Base URL: `http://localhost:8080` (default)

Authentication-exempt endpoints: `/health`, `/metrics`, `/liveness`, `/readiness`, `/websocket-client`

## Health and Monitoring

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Aggregate health status |
| GET | `/health/live` | Liveness probe (always 200) |
| GET | `/health/ready` | Readiness probe (checks dependencies) |
| GET | `/status` | Status with uptime and version |
| GET | `/metrics` | Prometheus metrics (OpenMetrics format) |
| GET | `/metrics/simple` | Simplified metrics |

## WebSocket (Real-Time)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/ws` | Live transcription streaming |
| GET | `/ws/analytics` | Real-time analytics events |

## Session Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/sessions` | List all active sessions |
| GET | `/api/sessions?id={id}` | Get specific session |
| GET | `/api/sessions/stats` | Session statistics |

## Pause / Resume

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/sessions/{id}/pause` | Pause recording/transcription |
| POST | `/api/sessions/{id}/resume` | Resume recording |
| GET | `/api/sessions/{id}/pause-status` | Get pause status |
| POST | `/api/sessions/pause-all` | Pause all active sessions |
| POST | `/api/sessions/resume-all` | Resume all sessions |
| GET | `/api/sessions/pause-status` | All session pause statuses |

## Mute / Unmute

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/sessions/{id}/mute` | Mute session |
| POST | `/api/sessions/{id}/unmute` | Unmute session |
| GET | `/api/sessions/{id}/mute-status` | Get mute status |
| GET | `/api/sessions/mute-status` | All session mute statuses |

## Configuration

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/config` | Get current configuration |
| POST | `/api/config/validate` | Validate a configuration payload |
| POST | `/api/config/reload` | Hot-reload configuration |
| GET | `/api/config/reload/status` | Get reload status |

## Speech-to-Text

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/stt/submit` | Submit an async STT job |
| GET | `/api/stt/jobs` | List all STT jobs |
| GET | `/api/stt/jobs/{id}` | Get job status |
| GET | `/api/stt/stats` | Queue statistics |
| GET | `/api/stt/metrics` | STT-specific metrics |
| POST | `/api/stt/queue/purge` | Purge the STT queue |

## Compliance (GDPR)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/compliance/status` | Compliance status overview |
| POST | `/api/compliance/gdpr/export` | Export user data |
| DELETE | `/api/compliance/gdpr/erase` | Erase user data (right to be forgotten) |

**GDPR request body:**

```json
{
  "call_id": "uuid-of-the-call"
}
```
