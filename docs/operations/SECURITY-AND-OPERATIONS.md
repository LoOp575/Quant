# Security, Operations, and Release Boundaries

## Credentials
- Initial analysis uses public market data wherever possible.
- Never request exchange withdrawal permissions.
- No order-write permissions in the initial product.
- Keep secrets server-side; never commit .env files or credentials.
- Use least-privilege credentials if private data integration is later approved.
- Rotate credentials and redact secrets from logs.

## Network and API controls
- Respect venue rate limits and documented WebSocket rules.
- Use reconnect backoff, subscription recovery, sequence-gap detection, and clock synchronization.
- Do not bypass venue restrictions.
- Record source endpoint, response status, and ingestion timestamp.

## Operational controls
- Health endpoints for API, database, connectors, and workers.
- Per-engine timeouts and concurrency limits.
- Queue depth and worker heartbeat monitoring.
- Database backup and restore procedure before production.
- Retention and storage-growth monitoring.
- Structured logs and correlation IDs.
- Alert on stale feeds, sequence gaps, repeated engine errors, and DB failures.

## Release environments
- local: development with fixtures;
- preview: isolated test environment and non-sensitive data;
- production: read-only market analysis with monitoring.

Do not point preview environments at production credentials. No exchange order execution is part of the initial product.

## Release gates
Architecture and contracts reviewed; secrets scan clean; dependency/license review complete; connector failure behavior documented; migrations reversible or forward-fix documented; smoke tests pass; backup/restore verified before production data is considered durable.
