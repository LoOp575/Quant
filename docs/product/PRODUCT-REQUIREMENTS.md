# Product Requirements — Quant Terminal

## Product goal
Build one crypto analysis workstation representing the quantitative research engines across the LoOp575 repositories. The analyst selects a coin and analysis context once; Quant dispatches that context to every eligible independent engine and displays their native results side by side.

Quant is not a signal copier, formula merger, or automatic trading bot. It is an analysis, comparison, and research platform.

## Primary user journey
1. Open terminal and select instrument (e.g. BTCUSDT), market type, venue scope, timeframe, and forecast horizon.
2. Quant checks source coverage and freshness.
3. Every enabled engine receives the same timestamp-bounded request but only the inputs it declares.
4. Each engine runs its own calculations and returns native output plus provenance.
5. The terminal displays engine results, conflicts, missing inputs, and risk constraints.
6. The analyst opens any engine to inspect formula, parameters, input features, and source version.
7. Save a timestamped analysis snapshot for later replay and evaluation.

## Core screens

### A. Terminal / Overview
- Global instrument selector and search.
- Venue scope: Binance, Bybit, OKX, and future venues.
- Market type: Spot, Perpetual, dated futures where supported.
- Timeframe and horizon selectors are distinct.
- Market price, 24h volume, funding, OI, spread, volatility, and data freshness.
- Overall state: LONG / SHORT / WAIT / INSUFFICIENT_DATA.
- State must include a plain-language explanation and evidence links to contributing engine outputs.

### B. Engine Matrix
One card/row per independent engine:
- Engine name and status.
- Native direction or event state.
- Native score and its documented scale.
- Calibrated probability only when supported by calibration evidence.
- Forecast horizon.
- Last calculation time and latency.
- Data quality and warnings.
- Open-detail action.

### C. Engine Workbench
- Formula name and version.
- Formula expression or documented calculation steps.
- Parameter values and source of parameters.
- Input feature values, units, venue, timestamps.
- Native output and normalized output.
- Missing-input and quality diagnostics.
- Source repository, commit, and engine lifecycle state.

### D. Liquidity & Microstructure
- Order-book depth and spread by venue.
- Signed OBI and depth levels where available.
- CVD / aggressor flow where source data supports it.
- OI and funding by venue.
- Observable liquidations separated from inferred liquidation zones.
- Cross-venue divergence and timestamp alignment.

### E. Probability & Forecast Lab
- CYT Fokker-Planck / FP Live native outputs.
- Distribution visualization and forecast horizon.
- Calibration evidence, sample count, Brier score, and reliability.
- Explicit label when a value is an uncalibrated score or model estimate.

### F. Regime & Risk
- Trend / range / high-volatility / event regime with source and confidence type.
- CVLRE risk-veto state and reason codes when implemented.
- Data-integrity vetoes.
- Risk rules are not directional votes.

### G. Evaluation Lab (final validation stage)
- Walk-forward runs and dataset version.
- Per-engine metrics and baselines.
- Per-horizon, per-asset, per-venue, and per-regime breakdowns.
- Ablation: all engines vs remove-one-engine.
- Paper-trading observation and execution simulation metrics.

### H. Historical Replay (final validation stage)
- Choose a past timestamp.
- Reconstruct only information available at that time.
- Re-run each engine with frozen versions.
- Compare original recorded output to replay output.
- Show missing historical coverage explicitly.

## Workspaces
Initial release ships with stable presets:
- Full Analysis: market overview + engine matrix + risk.
- Liquidity Focus: order book + flow + OI/funding + GT/CVLRE details.
- Probability Focus: CYT + forecast distribution + calibration.
- Research Replay: historical snapshot + engine details + evaluation.

Custom drag/drop layout is a later UX enhancement, not a prerequisite for reliable analysis.

## Decision synthesis
Quant may return LONG, SHORT, WAIT, or INSUFFICIENT_DATA. It must:
- respect each engine's own horizon;
- compare only compatible forecasts;
- not count multiple correlated engines as independent votes;
- distinguish event detections from directional predictions;
- state which engines agree and disagree;
- explain missing/stale inputs;
- use calibrated probabilities only when calibration is available;
- abstain when evidence is inadequate.

The synthesis layer initially uses transparent deterministic rules and evidence summaries. A learned meta-model is deferred until sufficient out-of-sample labelled data exists.

## Non-goals for initial release
- No exchange order placement or API write permission.
- No user accounts unless required for private deployment.
- No claims of guaranteed accuracy or profit.
- No silent automatic formula/weight changes.
- No forced unification of engine formulas.
