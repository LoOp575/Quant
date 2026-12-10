# CVLRE Research Specification — Memo Rev 4.2

**Working name:** Cross-Venue Liquidity & Risk Engine (CVLRE)  
**Status:** Specification captured; implementation and predictive validity not yet established.  
**Source:** User-provided two-page Rev 4.2 memo: *Cross-Venue Liquidation & Microstructure Alpha Engines* and *Risk Governance, Regime Filter & Autonomous Execution Gate*.

This document records the memo's stated design separately from engineering review notes. It does not claim the strategy is profitable or production-ready.

## 1. Alpha A — Liquidation-Cascade & Funding-Dislocation

The memo defines:

\[
z_f(t)=\frac{f_t-\mu_{f,7d}}{\sigma_{f,7d}}
\]

\[
\Lambda_{liq}(t)=\frac{|\Delta OI_{15m}|}{Vol_{24h}}\cdot\operatorname{sgn}(-\Delta P_{15m})
\]

**Trigger:** \(|z_f(t)| \ge 2.25\) and \(|\Delta OI_{15m}|/Vol_{24h} \ge 0.018\).

**Entry confirmation:** one-minute reclaim inside liquidation wick; L1 spread <= 6 bps; passive/aggressive absorption ratio >= 1.40 across top-three depth tiers.

**Exit:** session VWAP target (memo says 0.65x cascade amplitude); hard stop 1.15x ATR(15m) beyond sweep extreme; time stop 90 minutes.

**Review items:** Falling OI is not uniquely liquidation; it may reflect voluntary closures. Until confirmed by liquidation prints, label it an OI-contraction / forced-unwind proxy. Define funding sign and crowded side, units of 24h volume, wick/reclaim detection, and passive/aggressive volume measurement.

## 2. Alpha B — Orderbook Imbalance & Sweep Reversion

\[
OBI_5=
\frac{\sum_{i=1}^{5}w_iV_i^{bid}-\sum_{i=1}^{5}w_iV_i^{ask}}
{\sum_{i=1}^{5}w_i(V_i^{bid}+V_i^{ask})}
\]

\[
w_i=\exp(-0.35(i-1))
\]

**Memo conditions:** absolute OBI > 0.68, sustained across at least three consecutive 500 ms book snapshots after a stop-run pierces prior four-hour swing liquidity. Veto if top-three quote cancellation exceeds 45% inside 1.2 seconds or delta diverges from book skew. Post-only maker limit at L1 + 1 tick; cancel unfilled orders after 8 seconds.

**Review items:** Preserve signed OBI for direction; clarify whether absolute OBI is only a threshold. Displayed imbalance alone does not prove absorption. Confirm with executed trade flow and price response. Reconcile 1.5-second persistence with the 1.2-second cancellation window. Define book reconstruction, sequence-gap handling, venue aggregation, and L1 + 1 tick. Historical OHLCV cannot validate this module; record order-book snapshots/deltas and trades.

## 3. Volatility-Adjusted Fractional Kelly

\[
f^*=\min\left(f_{max},\;0.25\cdot\frac{p\cdot b-q}{b}\cdot\frac{\sigma_{target}}{\sigma_{realized}}\right),
\qquad q=1-p
\]

**Memo parameters:** p = rolling 60-trade win rate shrunk 20% toward 0.50; b = mean win/loss payoff ratio; target volatility = 12% annualized; realized volatility = 24h EWMA with lambda 0.94.

**Memo guards:** maximum notional exposure 2.5x equity; no averaging down; set size to zero when expected edge p*b-q <= 0.04.

**Review items:** Define whether f* is notional allocation or equity-at-risk. These are different. Compute stop-distance risk separately and enforce the smaller of Kelly notional and the hard loss-budget quantity. Use calibrated out-of-sample probabilities, and include fees, funding, spread, slippage, and partial fills. Align volatility units and annualization.

## 4. Hard Risk-Valve & Kill-Switch Matrix

| Risk valve | Memo trigger | Memo enforcement |
|---|---|---|
| Max risk / trade | 1.25% equity | Attach atomic exchange stop-loss on fill; reject if stop-distance risk exceeds cap |
| Daily drawdown lock | -3.5% over 24h | Flatten open legs; revoke API order-write permission for 24h |
| Correlation cap | 7d pairwise return correlation threshold 0.65 | Block new same-side leg when active-book correlation hits threshold |
| Spread / slippage guard | L1 spread >= 8 bps; book impact > 4 bps | Abort aggressive fill; downgrade to maker or skip |
| Loss-streak cooldown | 3 consecutive losses | Halve size and tighten entry requirements |

Memo reset rules: desk review and next UTC open for daily drawdown; position closure or correlation < 0.55 for correlation cap; spread < 5 bps for 15 seconds; two consecutive positive-R wins for loss-streak cooldown.

**Review items:** The correlation row prints rho < 0.65 while enforcement describes blocking at or above 0.65. Resolve the inequality. Define NAV source, UTC boundary, unrealized PnL, fees, funding, outages, partial fills, retries, and reconciliation. Risk controls must fail closed when required data is stale or unavailable. Revoking write permission alone may not cancel existing orders.

## 5. Regime Filter

The memo routes on 15-minute closes using ADX(14), volatility expansion, volume ratio, OI, spread, and scheduled macro windows.

### Regime A — Trend / Breakout
- Detect: ADX(14) > 28; volume ratio 1.0–1.8; rising OI.
- Action: breakout pullbacks to VWAP; disable counter-trend fades.
- Cap: 1.0x Eq. (3) size; trail 1.5x ATR(15m).

### Regime B — Chop / Reversion
- Detect: ADX(14) < 20; volume ratio < 1.05; |funding Z-score| < 1.5.
- Action: sweep fades at range edges, requiring |OBI5| > 0.68.
- Cap: 0.75x Eq. (3) size; exit at mid-range VWAP.

### Regime C — Event / Cash Lock
- Detect: volatility > 2.2, spread > 12 bps, or CPI/FOMC/NFP window (T-30m to +45m).
- Action: 100% flat in cash; cancel limits; tighten live stops.
- Cap: 0.0x exposure until spread < 6 bps.

**Review items:** Define volatility ratio precisely (memo page text references sigma_24h / sigma_30d), volume-ratio baseline, OI-rise window, event calendar timezone and overrides. Validate thresholds per asset and timeframe.

## 6. Seven-Step Pre-Trade Gate

1. Classify regime and macro window; abort with VETO_EVENT if Regime C is active.
2. Validate Module A trigger or post-sweep OBI > 0.68 across three ticks.
3. Audit microstructure: L1 spread < 8 bps, projected slippage < 4 bps, top-three cancellation <= 45%.
4. Poll risk valves: daily drawdown above -3.5%, pairwise book correlation < 0.65, apply x0.5 scalar after three losses.
5. Compute quarter-Kelly size; enforce <= 1.25% trade risk, gross exposure <= 2.5x, edge > 0.04.
6. Dispatch atomic OCO: post-only maker at L1+1 tick, native stop-loss and VWAP target; cancel unfilled after 8 seconds.
7. Log fill, expected R and slippage; flatten residual exposure at 90 minutes.

Memo latency illustration: ingest 110 ms, signal/regime 22 ms, risk gate 14 ms, OCO route 290 ms, total 436 ms p50. These are memo figures, not measured Quant Terminal benchmarks.

## 7. Quant Terminal Integration Boundary

CVLRE is an independent candidate engine. It does not rewrite CYT, WhaleGlass, or GT formulas.

Proposed outputs:
- funding-dislocation state and score;
- OI-contraction / liquidation-proxy state;
- sweep detection and signed OBI;
- reversion setup state;
- regime classification;
- position-sizing recommendation;
- risk-veto status and reason codes.

The central analysis layer may compare CVLRE with other engines. The hard risk governor remains a separate veto layer: no model score or confidence can override a hard veto.

## 8. Validation and Promotion Gates

1. Mathematical/unit tests: dimensions, edge cases, sign conventions, book reconstruction, deterministic outputs.
2. Historical walk-forward: time-ordered out-of-sample periods, realistic fees/spread/slippage, no look-ahead leakage.
3. Microstructure replay: recorded order-book and trade data; never infer historical OBI from candles.
4. Ablation: test Module A, Module B, regime filter, and combinations separately.
5. Paper trading: monitor data quality, latency, fills, vetoes, and failure handling.
6. Versioned promotion review against predeclared acceptance thresholds.

Use task-appropriate metrics: precision/recall for event detection; Brier score and calibration for probabilities; net expectancy, profit factor, drawdown, turnover, and fill quality for strategies.

**Current decision:** Preserve memo formulas and thresholds as the source specification. Record corrections as unresolved review items. Do not enable live execution or claim predictive accuracy before testing and paper trading.
