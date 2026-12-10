# Data Platform and Database Design

## Data principles
- Keep raw exchange observations immutable where practical.
- Preserve venue, market type, symbol mapping, event time, receive time, and sequence.
- Store normalized events separately from derived features and engine outputs.
- Store observed facts separately from estimates and model-derived proxies.
- Every analysis run references a reproducible snapshot or exact input window.
- Record data coverage and retention; missing historical depth must remain missing, not synthesized.

## Canonical instrument identity
Use a stable internal instrument_id. Exchange symbols are aliases, not universal identifiers.

Instrument fields:
- instrument_id
- base_asset
- quote_asset
- settlement_asset (nullable)
- venue
- market_type (spot/perpetual/dated_future)
- venue_symbol
- contract_multiplier
- tick_size
- lot_size
- price_precision
- quantity_precision
- active_from / active_to
- metadata_version

## Canonical event envelope
Every normalized event contains:
- event_id
- venue
- instrument_id
- market_type
- event_type
- event_time
- received_at
- sequence_id (nullable)
- source_endpoint / stream
- schema_version
- payload
- quality_status
- raw_reference

Event types include candle, trade, book_snapshot, book_delta, open_interest, funding, mark_price, index_price, liquidation, instrument_metadata.

## Suggested PostgreSQL entities

### Reference and ingestion
- venues
- instruments
- instrument_aliases
- data_sources
- ingestion_runs
- data_coverage
- raw_market_events

### Normalized market data
- candles
- trades (partition by date/venue as volume requires)
- orderbook_snapshots
- orderbook_deltas (shorter retention / partitioned)
- open_interest_observations
- funding_observations
- mark_index_observations
- liquidation_observations

### Features and snapshots
- feature_definitions
- feature_observations
- analysis_snapshots
- snapshot_components
- data_quality_events

### Engine and research registry
- engines
- engine_versions
- formula_versions
- engine_input_requirements
- engine_runs
- engine_results
- engine_result_warnings

### Evaluation and governance
- datasets
- dataset_partitions
- evaluation_runs
- evaluation_metrics
- prediction_outcomes
- experiment_definitions
- experiment_results
- model_parameter_versions
- approval_events
- risk_veto_events

## Key relationships
- One engine has many engine_versions.
- One engine_version has many formula_versions.
- One analysis_snapshot may be consumed by many engine_runs.
- One engine_run belongs to exactly one engine_version and one request/horizon.
- One engine_run may produce multiple engine_results, each with one explicit horizon/output type.
- Evaluation runs reference frozen engine versions and dataset partitions.
- Parameter updates create new immutable versions; do not overwrite historical parameters.

## Storage strategy
- PostgreSQL is the system of record for metadata, snapshots, results, and evaluations.
- Large raw streams can be partitioned by time and venue; evaluate object storage for raw archives if database growth requires it.
- Retain candles longer than high-volume tick/order-book streams.
- Define retention only after measuring ingestion volume and operational budget.
- Index common queries by instrument_id + event_time, engine_id + calculated_at, and analysis_snapshot_id.
- Add TimescaleDB only if its operational benefits justify the extension; plain PostgreSQL is a valid first stage.

## Data quality states
COMPLETE, DEGRADED, STALE, MISSING, INCONSISTENT, SEQUENCE_GAP, UNSUPPORTED.

A connector must report rate-limit errors, reconnects, sequence gaps, clock skew, and data freshness.
