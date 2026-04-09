# Security

## Transport Security

### SIP TLS

```yaml
network:
  enable_tls: true
  tls_port: 5062
  tls_cert_file: "/path/to/cert.pem"
  tls_key_file: "/path/to/key.pem"
  require_tls_only: true    # Reject non-TLS SIP
```

### SRTP

```yaml
network:
  enable_srtp: true
  require_srtp: true        # Reject non-SRTP media
```

### HTTP TLS

```yaml
http:
  tls_enabled: true
  tls_cert_file: "/path/to/cert.pem"
  tls_key_file: "/path/to/key.pem"
```

### AMQP TLS

```yaml
messaging:
  amqp_tls_enabled: true
  amqp_tls_cert_file: "/path/to/cert.pem"
  amqp_tls_key_file: "/path/to/key.pem"
  amqp_tls_ca_file: "/path/to/ca.pem"
```

## Authentication

API endpoints (except health/metrics) can require authentication:

```yaml
auth:
  enabled: true
```

## Recording Encryption

Recordings encrypted at rest:

```yaml
encryption:
  enabled: true
  algorithm: "aes-256-gcm"    # or chacha20-poly1305
  key_rotation_interval: "24h"
```

- AES-256-GCM for standard deployments
- ChaCha20-Poly1305 as alternative
- Automatic key rotation

## PII Protection

Built-in PII detection and redaction for transcriptions:

```yaml
pii:
  enabled: true
```

Detects and redacts sensitive information before storage or transmission.

## Compliance

### GDPR

```yaml
compliance:
  gdpr_enabled: true
```

Endpoints for data subject rights:
- `POST /api/compliance/gdpr/export` - Data export
- `DELETE /api/compliance/gdpr/erase` - Right to erasure

### PCI DSS

```yaml
compliance:
  pci_dss_enabled: true
```

### Lawful Intercept

```yaml
lawful_intercept:
  enabled: true
  delivery_endpoint: "https://lea.example.com/deliver"
  mutual_tls: true
  client_cert_path: "/path/to/cert.pem"
  client_key_path: "/path/to/key.pem"
  warrant_verification_endpoint: "https://verify.example.com"
  audit_log_path: "/var/log/siprec/li_audit.log"
  retention_days: 365
```

- Mutual TLS required by default for LEA delivery
- External warrant verification
- Immutable audit logging
- Configurable retention period

## Audit Logging

Security-relevant events are logged via the audit subsystem (`pkg/security/audit`):
- Authentication attempts
- Configuration changes
- Session access
- Compliance operations
- STT provider usage

## Dependency Security

- **Dependabot** monitors all Go module dependencies
- **govulncheck** available via `make security-scan`
- Circuit breakers prevent compromised external services from affecting core operations

## Reporting Vulnerabilities

See the [Security Policy](https://github.com/loreste/siprec/security/policy) for responsible disclosure instructions.
