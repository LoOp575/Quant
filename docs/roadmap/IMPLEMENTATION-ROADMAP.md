# Quant Terminal Implementation Roadmap

## Stage 0 — Repository foundation
- [x] Initialize project README.
- [x] Record CVLRE Rev 4.2 research specification.
- [x] Define system architecture and independent-engine principle.
- [x] Define common engine output contract.
- [x] Establish candidate engine registry.
- [x] Define common evaluation protocol.

## Stage 1 — Repository-by-repository audit
- [ ] Audit CYT source, formulas, dependencies, tests, and runtime status.
- [ ] Audit WhaleGlass source, formulas, event definitions, and track record reproducibility.
- [ ] Audit GT source implementation against documented formulas.
- [ ] Audit remaining candidate repositories and discover specialist engines.
- [ ] Record findings with exact source commit references.

## Stage 2 — Data foundation
- [ ] Define canonical instrument identity and venue mapping.
- [ ] Implement Binance historical and real-time connectors.
- [ ] Add Bybit and OKX after schema and rate-limit review.
- [ ] Normalize candles, trades, order-book events, OI, funding, mark/index, and liquidation observations.
- [ ] Persist raw events and reproducible snapshots.
- [ ] Add data health, freshness, gap, and coverage reporting.

## Stage 3 — Engine adapter framework
- [ ] Implement engine registry and invocation interface.
- [ ] Add isolated adapters one repository at a time.
- [ ] Preserve native output and source provenance.
- [ ] Add timeout, retry, stale-input, and error states.
- [ ] Add deterministic replay fixtures.

## Stage 4 — Evaluation laboratory
- [ ] Implement walk-forward runner.
- [ ] Add per-task metrics and baseline comparisons.
- [ ] Add ablation and per-regime analysis.
- [ ] Persist immutable predictions and evaluation runs.
- [ ] Build evidence-based engine scorecards.

## Stage 5 — Analysis workstation
- [ ] Market overview and symbol/timeframe controls.
- [ ] Independent engine matrix.
- [ ] Native formula and input detail panels.
- [ ] Cross-engine agreement/conflict analysis.
- [ ] Probability calibration and evaluation panels.
- [ ] Risk veto and data-health panels.
- [ ] Historical replay.

## Stage 6 — Paper validation
- [ ] Run approved adapters against live data in read-only mode.
- [ ] Record latency, missing data, engine failures, and result stability.
- [ ] Compare live observations with historical evaluation.
- [ ] Approve engine versions individually.

## Scope guard
Do not activate live exchange order execution. Do not claim model accuracy until the evaluation protocol is completed and documented.
