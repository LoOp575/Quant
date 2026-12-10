# CYT Source Audit — Initial Static Review

## Repository snapshot
- Repository: LoOp575/cyt, branch main.
- Last pushed timestamp observed: 2026-12-09T01:17:31Z.
- Review: static source-tree and selected-file inspection. No code executed and no live endpoint probed.

## Source inventory
Core Python modules include screening_v2.py, screening.py, fokker_planck.py, fokker_planck_v2.py, fp_live.py, fp_v2_engine.py, neuron.py, neuron_core.py, neuron_memory.py, neuron_memory_v2.py, neuron_logistic.py, neuron_live.py, neuron_live_store.py, calibration_lab.py, weight_lab.py, market_data.py, pump_radar_v2.py and onset.py. Tests exist for screening, Fokker-Planck v1/v2, FP Live, calibration, market data, onset and symbol lookup.

## Architectural observation
README describes a curated stateless build whose documented primary stack is screening_v2 + Fokker-Planck v1 + Neuron core/memory/logistic + weight_lab. It says FP v2 compare, FP Live and some calibration experiments were removed from the lean 15-route server. However, current main source tree contains fp_live.py, fokker_planck_v2.py, neuron_live.py and corresponding frontend pages. File presence does not prove production route wiring or runtime health. Verify route registration and deployment separately.

## Candidate engines
### Screener v2
README selects screening_v2.py and describes seven accuracy fixes, including removal of a multicollinearity feature, removal of a coin-age dead zone and z-score standardization. Exact formulas still need line-level audit.

### Fokker-Planck v1
README describes fokker_planck.py as a PDE solver supporting candles, order book, simulation and backtest. Treat as a separate distribution/forecast engine.

### Fokker-Planck v2
Source header describes an independent parameter translation layer over a shared Chang-Cooper PDE primitive: trade-flow priority, iceberg absorption, spoof-filtered Stoikov micro-price and volatility-adaptive exponential distance decay. It has separate caches and v1/v2 comparison helpers. It is not statistically independent of v1 because it shares the PDE solver and overlapping market data.

### FP Live
Source header describes 5/15/30/60-minute forward tendency, dual-resolution 1m/5m data, order book/trade flow, optional BTC leader synchronization, regime-adaptive drift/diffusion, free-space distribution and absorbing-barrier first-passage probabilities. It imports v1 and v2 primitives. Treat as a distinct forecast workflow with explicit dependency overlap. Its production wiring remains unverified.

### Neuron and calibration
README describes a stateless flow: predict → close episode with realized return → refit proposal → validation gate → provisional weights. State is client-carried because Vercel functions are ephemeral. README describes 30 closed episodes before refit and 50 before weight_lab validation. Neuron should remain CYT-owned; Quant consumes approved output/version metadata and must not create a competing Neuron.

## Integration recommendation
- Preserve CYT and its native modules.
- Candidate adapters: screening_v2 and the Fokker-Planck family as separately named engines, subject to route/runtime review.
- Keep Neuron inside CYT as its calibration subsystem.
- Preserve native outputs, formula version, input snapshot, horizon and calibration metadata.
- Do not count FP v1, FP v2 and FP Live as independent votes without dependence-aware evaluation.

## Risks and unresolved questions
- README route scope differs from files currently present.
- Client-carried Neuron state requires integrity and persistence review.
- FP models overlap in PDE primitive and market data; inspect look-ahead, solver boundaries, mass conservation and calibration.
- README accuracy claims are not independent performance evidence.

## Status
STATIC_REVIEW_PARTIAL. Remaining: exact formula blocks, route wiring, deployment config and tests. Execute tests only in final validation phase.
