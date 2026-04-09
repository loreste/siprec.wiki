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

## Cluster Administration

These endpoints are only available when clustering is enabled. Returns 503 if clustering is disabled.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cluster/status` | Full cluster status (node ID, leader, components) |
| GET | `/api/cluster/nodes` | List all registered cluster nodes |
| GET | `/api/cluster/health` | Cluster health (leader, quorum, fencing status) |
| POST | `/api/cluster/drain` | Gracefully migrate all streams off this node |
| GET | `/api/cluster/migrations` | List pending stream migrations |
| POST | `/api/cluster/migrations` | Initiate a stream migration |
| GET | `/api/cluster/split-brain` | Split-brain detection status |
| POST | `/api/cluster/split-brain/check` | Force an immediate quorum check |
| GET | `/api/cluster/traces` | Query distributed traces |
| GET | `/api/cluster/rtp-states` | List replicated RTP stream states |

**Drain request body (optional):**

```json
{
  "target_node_id": "node-2"
}
```

If `target_node_id` is omitted, the server auto-selects a peer node.

**Migration request body:**

```json
{
  "call_uuid": "call-id-to-migrate",
  "target_node_id": "node-2"
}
```

**Trace query parameters:**
- `?id=<trace_id>` — get all spans for a trace
- `?call=<call_uuid>` — get traces for a call
- No parameters — returns tracer statistics

**RTP state query parameters:**
- `?node=<node_id>` — filter by node (default: local node)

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
