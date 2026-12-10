# Quant Terminal Implementation Roadmap

## Phase A — Product and architecture design
- [x] Initialize repository and README.
- [x] Record CVLRE Rev 4.2 research specification.
- [x] Define independent-engine architecture.
- [x] Define engine output contract and registry.
- [x] Define common evaluation protocol.
- [x] Define product requirements and terminal screens.
- [x] Design market data platform and database entities.
- [x] Design backend modules, API groups, and engine runtime lifecycle.
- [x] Specify desktop and mobile terminal UI.
- [x] Define source repository audit and selection process.
- [x] Define security, operations, and release boundaries.
- [x] Define formula and parameter version governance.

## Phase B — Source repository audit and detailed implementation design
- [x] Initial static audit of CYT source tree and selected core modules.
- [x] Initial static audit of WhaleGlass flow, MFI/CMF, episode and microstructure modules.
- [x] Audit visible GT main tree and identify missing executable engine source.
- [ ] Complete CYT route wiring, formula and deployment audit.
- [ ] Complete WhaleGlass pump-family and chronological evaluation audit.
- [ ] Check GT branches/history for missing implementation.
- [ ] Audit Pool, Pumo and remaining candidate repositories.
- [ ] Produce formula duplicate/complement and dependency matrix.
- [ ] Freeze technology choices and integration mode from actual audit evidence.

## Phase C — Core implementation
- [ ] Build backend skeleton and configuration.
- [ ] Build database migrations and repositories.
- [ ] Build instrument registry and venue symbol mapping.
- [ ] Build data connector framework and Binance connectors.
- [ ] Add Bybit and OKX connectors.
- [ ] Build normalization, snapshotting and data-health services.
- [ ] Build engine registry, adapter interface and isolated worker runtime.
- [ ] Add engine adapters one repository at a time.
- [ ] Build analysis synthesis and independent risk-veto interface.
- [ ] Build frontend terminal screens and live updates.

## Phase D — Research and operations implementation
- [ ] Build formula registry and immutable version records.
- [ ] Build run history, logs and observability.
- [ ] Build historical replay framework.
- [ ] Build walk-forward evaluation and baseline metrics.
- [ ] Build ablation and per-regime scorecards.
- [ ] Build paper-observation mode without order-write credentials.

## Phase E — Final validation (intentionally last)
- [ ] Unit and integration tests.
- [ ] Data connector gap, stale-feed, rate-limit and reconnect tests.
- [ ] Deterministic engine replay tests.
- [ ] Historical walk-forward and out-of-sample evaluation.
- [ ] Probability calibration and reliability review.
- [ ] Fees, funding, spread, slippage and fill-model sensitivity.
- [ ] Cross-engine ablation and incremental contribution analysis.
- [ ] Live read-only paper observation.
- [ ] Security, backup/restore, load and failure-mode review.
- [ ] Versioned go/no-go decision per engine and whole terminal.

## Execution policy
Design and implementation precede final validation. No accuracy claims, engine rankings or production-readiness claims before Phase E is complete. No live exchange order execution or exchange order-write credentials in the initial scope.
