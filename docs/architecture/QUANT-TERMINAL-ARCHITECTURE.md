# Quant Terminal — System Architecture

## Product definition
Quant Terminal is a multi-engine crypto research workstation. It represents independent quantitative repositories and lets an analyst inspect calculations, compare conclusions, identify disagreements, and evaluate historical reliability for a selected coin and horizon. It is an analysis and research system first; live order execution is out of scope initially.

## Non-negotiable principles
1. Independent engines: CYT, WhaleGlass, GT, CVLRE, and future engines retain their own formulas, parameters, and internal logic.
2. No silent formula rewriting: adapters translate data and results, not mathematics.
3. One shared data foundation, multiple calculations: normalized market events are distributed to engines; each engine chooses its required fields and transformations.
4. Comparable, not homogenized: common result envelope while retaining native outputs and methodology.
5. Evidence before ranking: no accuracy ranking until comparable out-of-sample tests are completed.
6. Traceability: every result identifies engine version, formula version, input window, venue, timestamp, and data quality.
7. Independent risk: risk veto is not a directional vote and cannot be overridden by model confidence.
8. Fail visibly: stale, missing, delayed, or inconsistent data must be shown, never silently replaced.

## Logical architecture
Exchange REST / WebSocket
→ Market Data Connectors
→ Raw Event Store + Normalizer
→ Shared Feature / Snapshot Bus
→ Independent engines: CYT | WhaleGlass | GT | CVLRE | other repos
→ Engine Adapters / Result Registry
→ Evaluation & Replay + Risk Governance
→ Comparison / Analysis Layer
→ Quant Terminal UI

## Engine independence and adapters
Each source repository is an external engine boundary. An adapter may map symbols/timeframes, provide reproducible input snapshots, invoke a source API/package/isolated worker, map native outputs into the common envelope, and preserve raw responses and errors.

An adapter must not change formulas, silently tune weights, reinterpret heuristic scores as probabilities, hide missing inputs, or overwrite another engine's result.

Integration modes are selected per repository after audit: API/service adapter, package/library adapter, isolated worker, or manual research-only adapter.

## Data coverage
Venue priorities: Binance Spot and USD-M Futures primary; Bybit and OKX secondary. Historical and real-time modes use the same normalized schema. Venue and market type remain explicit. Spot and perpetual data must never be treated as identical.

Data families: OHLCV, trades/aggregate trades, order-book snapshots and deltas, open interest, funding, mark/index price, observable liquidation events, instrument metadata, tick size, lot size, and contract multiplier.

Historical depth and liquidation availability vary by venue and endpoint. Record coverage metadata; never imply missing history exists.

## Analysis workflow
1. Resolve instrument identity and data availability.
2. Build a timestamp-aligned input snapshot.
3. Dispatch only required inputs to each engine.
4. Run engines independently and record success, partial, stale, insufficient-data, or failure.
5. Normalize outputs without discarding native values.
6. Compare directions, horizons, probability calibration, and warnings.
7. Apply independent risk governance.
8. Present LONG, SHORT, WAIT, or INSUFFICIENT_DATA with reasons, conflicts, and missing evidence.

No simple majority vote.

## Workstation areas
- Market Overview: symbol, price, venue, timeframe, regime, data health.
- Engine Matrix: native signal, direction, horizon, confidence/probability type, status, timestamp.
- Engine Detail: formula, native output, inputs, parameters, source commit, warnings.
- Liquidity & Flow: order book, OBI, CVD, funding, OI, liquidation observations/proxies.
- Probability Lab: CYT distribution outputs and other genuinely calibrated probabilities.
- Regime & Risk: trend/chop/event classification, risk constraints, veto reasons.
- Evaluation Lab: walk-forward metrics, calibration, ablations, per-regime performance.
- Replay: reproduce a historical timestamp using only information available then.

Panels may become configurable. First ship a reliable fixed layout before drag-and-drop customization.

## Technology direction
Recommended first implementation: Next.js + TypeScript frontend, Python numerical services where appropriate, PostgreSQL persistence, WebSocket or server-sent events for live updates, and background workers for scans/replay/evaluation.

Start as a modular monolith with isolated engine workers. Avoid premature microservices. Confirm exact stack after inspecting existing source repositories.

## Safety boundary
Initial release is read-only analysis and paper evaluation. No exchange order-write credentials are required. CVLRE risk rules may produce analysis vetoes, but real order routing remains disabled pending separate design, failure-mode review, and explicit approval.

## Promotion gates
DISCOVERED → AUDITED → ADAPTED → REPLAY_TESTED → OUT_OF_SAMPLE_TESTED → PAPER_VALIDATED → APPROVED.

A status never advances merely because code compiles.
