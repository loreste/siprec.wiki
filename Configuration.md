# Configuration Reference

All configuration uses struct tags with `env:"VARIABLE_NAME"` and `default:"value"`. Environment variables always take precedence over file-based config.

## Network

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `host` | `SIP_HOST` | `0.0.0.0` | SIP bind address |
| `ports` | `SIP_PORTS` | `[5060, 5061]` | SIP listen ports (UDP/TCP) |
| `external_ip` | `EXTERNAL_IP` | `auto` | Public IP or auto-detect |
| `internal_ip` | `INTERNAL_IP` | `auto` | Internal binding IP |
| `enable_srtp` | `ENABLE_SRTP` | `false` | SRTP encryption |
| `rtp_port_min` | `RTP_PORT_MIN` | `10000` | RTP port range start |
| `rtp_port_max` | `RTP_PORT_MAX` | `20000` | RTP port range end |
| `rtp_timeout` | `RTP_TIMEOUT` | `30s` | RTP inactivity timeout |
| `rtp_bind_ip` | `RTP_BIND_IP` | `` | RTP-specific bind IP |
| `enable_tls` | `ENABLE_TLS` | `false` | TLS for SIP signaling |
| `tls_port` | `TLS_PORT` | `5062` | SIP TLS port |
| `tls_cert_file` | `TLS_CERT_FILE` | | TLS certificate path |
| `tls_key_file` | `TLS_KEY_FILE` | | TLS private key path |
| `behind_nat` | `BEHIND_NAT` | `false` | NAT traversal mode |
| `require_tls_only` | `REQUIRE_TLS_ONLY` | `false` | Reject non-TLS connections |
| `require_srtp` | `REQUIRE_SRTP` | `false` | Require SRTP for media |
| `stun_servers` | `STUN_SERVERS` | | STUN server addresses |
| `enable_audio_processing` | `ENABLE_AUDIO_PROCESSING` | `true` | Audio enhancement |

## HTTP API

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `port` | `HTTP_PORT` | `8080` | HTTP server port |
| `enabled` | `HTTP_ENABLED` | `true` | Enable HTTP server |
| `enable_metrics` | `ENABLE_METRICS` | `true` | Prometheus endpoint |
| `enable_api` | `ENABLE_API` | `true` | REST API endpoints |
| `read_timeout` | `HTTP_READ_TIMEOUT` | `10s` | HTTP read timeout |
| `write_timeout` | `HTTP_WRITE_TIMEOUT` | `30s` | HTTP write timeout |
| `tls_enabled` | `HTTP_TLS_ENABLED` | `false` | HTTPS mode |

## Recording

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `directory` | `RECORDING_DIR` | `./recordings` | Output directory |
| `format` | `RECORDING_FORMAT` | `wav` | Format: wav, mp3, opus, mp4, ogg |
| `max_duration` | `MAX_RECORDING_DURATION` | `4h` | Maximum recording length |
| `cleanup_days` | `CLEANUP_DAYS` | `30` | Auto-delete after N days |
| `combine_legs` | `COMBINE_LEGS` | `true` | Merge multi-stream recordings |
| `mp3_bitrate` | `MP3_BITRATE` | `128` | MP3 bitrate (kbps) |
| `opus_bitrate` | `OPUS_BITRATE` | `64` | Opus bitrate (kbps) |
| `quality` | `RECORDING_QUALITY` | `5` | Quality level (1-10) |

### Cloud Storage

**S3:**
| Field | Env Variable | Description |
|-------|-------------|-------------|
| `s3.enabled` | `S3_ENABLED` | Enable S3 upload |
| `s3.bucket` | `S3_BUCKET` | Bucket name |
| `s3.region` | `S3_REGION` | AWS region |
| `s3.access_key` | `S3_ACCESS_KEY` | AWS access key |
| `s3.secret_key` | `S3_SECRET_KEY` | AWS secret key |
| `s3.prefix` | `S3_PREFIX` | Key prefix |

**GCS:**
| Field | Env Variable | Description |
|-------|-------------|-------------|
| `gcs.enabled` | `GCS_ENABLED` | Enable GCS upload |
| `gcs.bucket` | `GCS_BUCKET` | Bucket name |
| `gcs.service_account_key` | `GCS_SERVICE_ACCOUNT_KEY` | Service account JSON |

**Azure Blob:**
| Field | Env Variable | Description |
|-------|-------------|-------------|
| `azure.enabled` | `AZURE_STORAGE_ENABLED` | Enable Azure upload |
| `azure.account` | `AZURE_STORAGE_ACCOUNT` | Storage account |
| `azure.container` | `AZURE_STORAGE_CONTAINER` | Container name |
| `azure.access_key` | `AZURE_STORAGE_ACCESS_KEY` | Access key |

## STT (Speech-to-Text)

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `supported_vendors` | `STT_SUPPORTED_VENDORS` | `google,openai` | Enabled providers |
| `supported_codecs` | `STT_SUPPORTED_CODECS` | `PCMU,PCMA,G722,G729` | Audio codecs for STT |
| `default_vendor` | `STT_DEFAULT_VENDOR` | `google` | Default provider |
| `enable_fallback` | `STT_ENABLE_FALLBACK` | `true` | Auto-fallback on failure |
| `language_routing` | | | Language code to provider map |

See [STT Providers](STT-Providers) for per-provider configuration.

## Messaging (AMQP/RabbitMQ)

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `amqp_url` | `AMQP_URL` | | Connection URL |
| `queue_name` | `AMQP_QUEUE_NAME` | | Queue name |
| `tls_enabled` | `AMQP_TLS_ENABLED` | `false` | Enable TLS |
| `heartbeat` | `AMQP_HEARTBEAT` | `10s` | Heartbeat interval |
| `connection_timeout` | `AMQP_CONNECTION_TIMEOUT` | `30s` | Connect timeout |
| `max_connections` | `AMQP_MAX_CONNECTIONS` | `10` | Connection pool size |
| `max_channels_per_conn` | `AMQP_MAX_CHANNELS_PER_CONN` | `100` | Channels per connection |
| `cb_failure_threshold` | `AMQP_CB_FAILURE_THRESHOLD` | `5` | Circuit breaker threshold |
| `cb_timeout` | `AMQP_CB_TIMEOUT` | `60s` | Circuit breaker timeout |
| `enable_realtime` | `ENABLE_REALTIME_AMQP` | `false` | Real-time publishing |

## Resources

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `max_concurrent_calls` | `MAX_CONCURRENT_CALLS` | `500` | Max simultaneous calls |
| `max_rtp_streams` | `MAX_RTP_STREAMS` | `1500` | Max RTP streams (2-3x calls) |
| `worker_pool_size` | `WORKER_POOL_SIZE` | `0` | Worker pool (0 = auto by CPU) |
| `max_memory_mb` | `MAX_MEMORY_MB` | `0` | Memory limit (0 = unlimited) |
| `horizontal_scaling` | `HORIZONTAL_SCALING` | `false` | Enable clustering |

## Cluster

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `enabled` | `CLUSTER_ENABLED` | `false` | Enable clustering |
| `node_id` | `NODE_ID` | `node-1` | This node's ID |
| `heartbeat_interval` | `CLUSTER_HEARTBEAT` | `5s` | Node heartbeat interval |
| `leader_election` | `LEADER_ELECTION` | `true` | Enable leader election |
| `rtp_state_replication` | `RTP_STATE_REPLICATION` | `true` | Replicate RTP state |
| `stream_migration` | `STREAM_MIGRATION` | `true` | Migrate streams on failover |

Redis is used as the cluster backend with support for standalone, sentinel, and cluster modes.

## Encryption

| Field | Description |
|-------|-------------|
| `encryption.enabled` | Enable recording encryption |
| `encryption.algorithm` | AES-256-GCM or ChaCha20-Poly1305 |
| `encryption.key_rotation_interval` | Automatic key rotation period |

## Compliance

| Field | Description |
|-------|-------------|
| `compliance.pci_dss_enabled` | PCI DSS compliance mode |
| `compliance.gdpr_enabled` | GDPR compliance (export/erase) |
| `lawful_intercept.enabled` | LEA delivery support |
| `lawful_intercept.mutual_tls` | Require mTLS for intercept delivery |

## Authentication

| Field | Description |
|-------|-------------|
| `auth.enabled` | Enable API authentication |
| `auth.type` | Authentication type |
| `auth.api_keys` | Static API keys |

## Tracing

| Field | Env Variable | Description |
|-------|-------------|-------------|
| `tracing.enabled` | `TRACING_ENABLED` | Enable OpenTelemetry |
| `tracing.endpoint` | `OTEL_EXPORTER_ENDPOINT` | OTLP endpoint |

## Cluster

See [Clustering](Clustering) for a full guide. Key settings:

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `cluster.enabled` | `CLUSTER_ENABLED` | `false` | Enable clustering |
| `cluster.node_id` | `NODE_ID` | `node-1` | Unique node identifier |
| `cluster.heartbeat_interval` | `CLUSTER_HEARTBEAT` | `5s` | Heartbeat interval |
| `cluster.node_ttl` | `CLUSTER_NODE_TTL` | `15s` | Node expiry TTL |
| `cluster.leader_election_enabled` | `LEADER_ELECTION` | `true` | Enable leader election |
| `cluster.rtp_state_replication` | `RTP_STATE_REPLICATION` | `true` | Replicate RTP state |
| `cluster.stream_migration` | `STREAM_MIGRATION` | `true` | Enable stream migration |
| `cluster.distributed_rate_limiting` | `DISTRIBUTED_RATE_LIMITING` | `true` | Cluster-wide rate limits |
| `cluster.distributed_tracing` | `DISTRIBUTED_TRACING` | `true` | Cross-node tracing |

**Redis:**

| Field | Env Variable | Default | Description |
|-------|-------------|---------|-------------|
| `cluster.redis.mode` | `REDIS_MODE` | `standalone` | standalone, sentinel, cluster |
| `cluster.redis.address` | `REDIS_ADDRESS` | `localhost:6379` | Redis address |
| `cluster.redis.password` | `REDIS_PASSWORD` | | Redis password |

**Split-Brain Detection:**

| Field | Default | Description |
|-------|---------|-------------|
| `cluster.split_brain_detection.enabled` | `false` | Enable partition detection |
| `cluster.split_brain_detection.min_quorum` | `2` | Minimum nodes for quorum |
| `cluster.split_brain_detection.partition_action` | `readonly` | Action on partition |
| `cluster.split_brain_detection.enable_fencing` | `true` | Fence partitioned nodes |

## Hot Reload

Configuration can be reloaded at runtime without restarting:

```bash
curl -X POST http://localhost:8080/api/config/reload
```
