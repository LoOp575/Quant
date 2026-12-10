# Engine Output Contract

## Purpose
Allow independent engines to appear together without forcing shared formulas or internal data models.

## Required result envelope
The following is a schema illustration, not a real prediction:

{
  "schema_version": "1.0",
  "run_id": "uuid",
  "engine": {
    "id": "cyt",
    "name": "CYT",
    "engine_version": "source-version-or-commit",
    "formula_version": "formula-version-or-unknown",
    "source_repository": "LoOp575/cyt",
    "source_commit": "git-sha-or-unknown"
  },
  "instrument": {
    "symbol": "BTCUSDT",
    "base_asset": "BTC",
    "quote_asset": "USDT",
    "venue": "binance",
    "market_type": "perpetual"
  },
  "request": {
    "timeframe": "15m",
    "horizon": "60m",
    "as_of": "ISO-8601 timestamp"
  },
  "status": "success",
  "direction": "LONG",
  "output_type": "calibrated_probability",
  "score": null,
  "probability": 0.61,
  "native_output": {},
  "inputs": {
    "snapshot_id": "snapshot-id",
    "data_window_start": "ISO-8601 timestamp",
    "data_window_end": "ISO-8601 timestamp",
    "features_used": ["ohlcv", "funding"]
  },
  "quality": {
    "data_quality": "complete",
    "staleness_ms": 0,
    "warnings": []
  },
  "calculation": {
    "started_at": "ISO-8601 timestamp",
    "completed_at": "ISO-8601 timestamp",
    "latency_ms": 0
  }
}

## Enumerations
- status: success | partial | stale | insufficient_data | error | disabled
- direction: LONG | SHORT | WAIT | NEUTRAL | UNKNOWN
- output_type: calibrated_probability | uncalibrated_score | class_label | numeric_estimate | event_detection | risk_veto
- market_type: spot | perpetual | dated_future | unknown
- data_quality: complete | degraded | stale | missing | inconsistent

## Rules
1. probability is populated only when calibration evidence exists. Otherwise null.
2. score is not probability. Preserve native scale and document range/direction.
3. native_output preserves engine-specific fields without lossy conversion.
4. Every result identifies venue, market type, timeframe, horizon, and as-of time.
5. Source commit and formula version are required for promoted/reproducible runs.
6. Partial or stale inputs must be visible and may force insufficient_data.
7. Risk vetoes are separate from directional outputs.
8. Each result has one explicit horizon.
9. Errors are recorded with stable error codes and safe diagnostic messages.
