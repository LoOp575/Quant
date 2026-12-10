# Backend Services and API Design

## Deployment shape
Start as a modular monolith with isolated engine workers. Separate modules by responsibility, not by premature network boundaries.

Suggested logical packages:
- api
- market_data
- normalization
- snapshots
- engine_registry
- engine_runtime
- adapters
- analysis
- risk
- evaluation
- replay
- persistence
- observability

Python is preferred for numerical workers where useful. TypeScript/Next.js serves the web app and API-for-frontend. PostgreSQL stores persistent state. Use a queue/worker for long scans and evaluations only when needed.

## API groups

### Instruments and market data
- GET /api/v1/instruments?query=
- GET /api/v1/market/overview?instrument_id=&venue_scope=
- GET /api/v1/market/candles?instrument_id=&timeframe=&from=&to=
- GET /api/v1/market/coverage?instrument_id=
- GET /api/v1/market/health

### Analysis
- POST /api/v1/analysis
  Request: instrument, market_type, venue_scope, timeframe, horizon, as_of (optional), engine_ids (optional).
  Response: analysis_id, snapshot_id, run states, result references.
- GET /api/v1/analysis/{analysis_id}
- GET /api/v1/analysis/{analysis_id}/engines
- GET /api/v1/analysis/{analysis_id}/synthesis

### Engines
- GET /api/v1/engines
- GET /api/v1/engines/{engine_id}
- GET /api/v1/engines/{engine_id}/versions
- GET /api/v1/engines/{engine_id}/runs/{run_id}

### Evaluation and replay (final stage)
- POST /api/v1/evaluations
- GET /api/v1/evaluations/{evaluation_id}
- POST /api/v1/replays
- GET /api/v1/replays/{replay_id}

### Live updates
Use a WebSocket or SSE channel keyed by analysis_id/instrument_id. Publish market freshness and engine run status separately so a slow engine does not block the whole terminal.

## Engine runtime lifecycle
1. Resolve engine version and enabled status.
2. Validate required input coverage and freshness.
3. Create immutable input snapshot reference.
4. Invoke adapter with timeout and resource limits.
5. Validate returned envelope against schema.
6. Persist native output, normalized fields, warnings, and timing.
7. Mark run success/partial/stale/insufficient_data/error.
8. Emit update event to UI.

A failed engine must not prevent other engines from returning results.

## Adapter interface
Conceptual interface:
- metadata(): engine identity, versions, declared input requirements.
- health(): readiness and dependency status.
- run(request, snapshot): native engine execution.
- normalize(native_result): common envelope plus untouched native payload.

Adapter implementations are per source repo and may be HTTP, library, or isolated worker adapters.

## Reliability
- Per-engine timeout and concurrency cap.
- Circuit breaker for repeatedly failing external workers.
- Bounded retries only for safe/idempotent operations.
- Backpressure on high-volume market streams.
- Idempotency key for analysis requests.
- Structured logs with analysis_id, run_id, engine_id, instrument_id.
- Secrets only in server-side environment/secret manager; never expose exchange secrets to browser.
