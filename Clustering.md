# Clustering

SIPREC supports horizontal scaling via Redis-backed clustering. When enabled, multiple SIPREC nodes coordinate through Redis for leader election, RTP state replication, stream migration, distributed rate limiting, distributed tracing, and split-brain detection.

## Enabling Clustering

```yaml
cluster:
  enabled: true
  node_id: "node-1"
  heartbeat_interval: "5s"
  node_ttl: "15s"
  leader_election_enabled: true
  rtp_state_replication: true
  distributed_rate_limiting: true
  distributed_tracing: true
  stream_migration: true
  split_brain_detection:
    enabled: true
    min_quorum: 2
    partition_action: "readonly"
  redis:
    mode: "standalone"          # standalone, sentinel, cluster
    address: "redis:6379"
    password: ""
```

| Env Variable | Default | Description |
|-------------|---------|-------------|
| `CLUSTER_ENABLED` | `false` | Enable clustering |
| `NODE_ID` | `node-1` | Unique node identifier |
| `CLUSTER_HEARTBEAT` | `5s` | Heartbeat interval |
| `REDIS_MODE` | `standalone` | Redis mode |
| `REDIS_ADDRESS` | `localhost:6379` | Redis address |
| `REDIS_PASSWORD` | | Redis password |

## Features

### Leader Election

One node is elected leader via Redis distributed locks. The leader coordinates cluster-wide operations.

- Lock TTL: 10 seconds (configurable)
- Non-leaders retry every 3 seconds
- Leadership callbacks notify components of transitions
- Single-node deployments are always leader

### RTP State Replication

RTP stream metadata is replicated to Redis so all nodes have visibility into active streams across the cluster.

**Lifecycle:**
1. **Register** — When an INVITE starts RTP forwarding, the stream state (ports, codec, SSRC) is registered in Redis
2. **Sync** — A background loop refreshes state every 30 seconds
3. **Unregister** — When a call ends (BYE or timeout), the stream is removed from Redis

**Replicated data:** call UUID, local/RTCP ports, local/remote SSRC, codec info, recording path, pause state, packet stats, jitter.

State entries have a 5-minute TTL and are keyed under `siprec:rtp:state:<call_uuid>`.

### Stream Migration

Active RTP streams can be migrated between nodes for graceful shutdown or load balancing.

**Migration flow:**
1. Source node initiates migration, saves task to Redis
2. Target node receives event via pub/sub
3. Target node allocates ports and accepts migration
4. Source node completes handoff
5. State is updated in Redis

**Automatic drain on shutdown:** When a node shuts down, it automatically discovers a peer node and migrates all active streams before stopping.

**Retry logic:** Up to 3 retries with exponential backoff. Failed migrations are recorded with error details.

Migration statuses: `pending` → `preparing` → `transfer` → `completing` → `completed` (or `failed`/`cancelled`)

### Distributed Rate Limiting

Cluster-wide rate limiting uses Redis sorted sets with Lua scripts for atomic sliding window operations.

| Limit | Default | Description |
|-------|---------|-------------|
| Global CPS | 1,000 | Calls per second across all nodes |
| Global CPM | 50,000 | Calls per minute across all nodes |
| Per-IP CPS | 10 | Calls per second from a single IP |
| Per-IP CPM | 100 | Calls per minute from a single IP |
| Burst | 20% | Short-term burst allowance above limits |

Rate limiting is checked on every SIP INVITE before authentication.

### Distributed Tracing

Cross-node call tracing provides end-to-end visibility for calls that span multiple nodes.

**Trace lifecycle:**
1. **Start** — A trace is created on SIP INVITE with a unique trace ID and span ID
2. **Propagate** — Trace context is passed via `X-Trace-ID` and `X-Span-ID` headers
3. **Continue** — When a call reaches another node, the trace is continued with a child span
4. **End** — The trace span is completed when the call terminates

Traces are stored in Redis with a 1-hour TTL. Query via the `/api/cluster/traces` endpoint.

Supports span hierarchies (parent-child relationships), tags, and log entries.

### Split-Brain Detection

Detects network partitions and prevents partitioned nodes from accepting new calls.

**Quorum check:**
- Nodes publish heartbeats to Redis
- Periodically, each node checks which peers are reachable
- If reachable nodes < `min_quorum`, the node is considered partitioned

**Partition actions:**
- `readonly` — Stop accepting new calls, continue serving existing ones
- `continue` — Ignore partition (not recommended for production)

**Fencing:** When enabled, partitioned nodes are fenced and reject all new SIP INVITE requests.

## Admin API

All cluster admin endpoints are under `/api/cluster/`. See [API Reference](API-Reference) for full details.

Key endpoints:
- `GET /api/cluster/health` — Quick cluster health check
- `GET /api/cluster/status` — Comprehensive status with all components
- `POST /api/cluster/drain` — Graceful node drain (migrates all streams)
- `GET /api/cluster/rtp-states` — View replicated stream states
- `GET /api/cluster/traces?call=<uuid>` — Trace a call across nodes

## Redis Modes

### Standalone

Single Redis instance. Suitable for development and small deployments.

```yaml
redis:
  mode: "standalone"
  address: "redis:6379"
```

### Sentinel

Redis Sentinel for high availability with automatic failover.

```yaml
redis:
  mode: "sentinel"
  sentinel_addresses: ["sentinel-1:26379", "sentinel-2:26379", "sentinel-3:26379"]
  sentinel_master: "mymaster"
```

### Cluster

Redis Cluster for sharding across multiple instances.

```yaml
redis:
  mode: "cluster"
  cluster_addresses: ["redis-1:6379", "redis-2:6379", "redis-3:6379"]
```

All modes support TLS and connection pooling.

## Architecture

```
Node 1                          Node 2
┌─────────────────┐            ┌─────────────────┐
│  SIP Handler    │            │  SIP Handler    │
│       │         │            │       │         │
│  RTP Pipeline   │            │  RTP Pipeline   │
│       │         │            │       │         │
│  Orchestrator   │            │  Orchestrator   │
│  ├─ Manager     │◄──────────►│  ├─ Manager     │
│  ├─ RTP State   │  (Redis)   │  ├─ RTP State   │
│  ├─ Migrator    │◄──────────►│  ├─ Migrator    │
│  ├─ Tracer      │  (Pub/Sub) │  ├─ Tracer      │
│  ├─ RateLimiter │◄──────────►│  ├─ RateLimiter │
│  └─ SplitBrain  │            │  └─ SplitBrain  │
└─────────────────┘            └─────────────────┘
         │                              │
         └──────────┬───────────────────┘
                    │
              ┌─────────────┐
              │    Redis     │
              │  (Pub/Sub,  │
              │   Storage,  │
              │   Locks)    │
              └─────────────┘
```

## Resilience

- **All cluster operations are non-blocking** — RTP state registration and tracing run in goroutines to never delay the media pipeline
- **Nil-safe** — When clustering is disabled, all orchestrator methods return immediately with no-op behavior
- **Error-tolerant** — Cluster errors are logged but never crash the application or drop calls
- **Graceful shutdown** — Streams are automatically migrated to peer nodes before a node stops
- **Circuit breaker integration** — Distributed rate limiting respects fencing state

## Test Coverage

The cluster module has comprehensive test coverage:

- **63 unit tests** covering all components (manager, RTP state, migration, split-brain, rate limiting, tracing, orchestrator)
- **18 leak detection tests** verifying no goroutine leaks, memory leaks, or race conditions
- **4 admin API tests** for the cluster HTTP endpoints
- All tests run with Go's `-race` detector enabled
