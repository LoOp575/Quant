# WhaleGlass Source Audit — Initial Static Review

## Repository snapshot
- Repository: LoOp575/whaleglass, branch main.
- Last pushed timestamp observed: 2026-12-01T04:08:03Z.
- Review: static source-tree and selected-file inspection. No code executed and no live endpoint probed.

## Source inventory
A substantial Next.js/TypeScript scanner, Binance data layer, API routes, Prisma/Turso persistence, pump lifecycle tracking and microstructure-collector subproject are present. Collector includes order-book reconstruction, OFI, chronological splitting, label building, replay, model duel and tests.

## Candidate engine families
### Taker flow
src/lib/market/flow.ts defines deltaBase = 2 × takerBuyBase − totalBaseVolume; dominance = abs(deltaBase) / totalBaseVolume; USD flow magnitude = abs(deltaBase) × close. Default outlier condition: dominance ≥ 0.25 and absolute flow ≥ 2.5 × median baseline flow. Baseline candles must precede target candle. Zero-flow currently falls into the short side label and deserves correction/review.

### MFI / CMF
src/lib/market/mfi.ts computes MFI(14) from 15 fully closed 15m candles and CMF(20) from 20 closed candles. Both are explicitly shadow-only in the episode alert lifecycle and do not control the alert verdict. Preserve this role unless a separately tested version is approved. These are standard indicators, not unique whale detection by themselves.

### Episode lifecycle / pump tracking
src/lib/market/episode.ts defines separate catcher and gate tracks, born/alive/survived/eliminated states, close-based 5% elimination threshold, 24-hour survival window and 60-minute re-entry cooldown. Eliminated episodes remain in track record. These are event-labeling/lifecycle rules, not standalone directional predictors. Evaluation must respect exact rule version and horizon.

### Microstructure collector
services/microstructure-collector/ofi.mjs calculates event OFI from changes in best bid/ask prices and quantities. It also calculates top-of-book imbalance, microprice, spread and depth. Rolling OFI is normalized by average top depth. Correctness depends on sequence-complete order-book reconstruction and venue event semantics.

### Model duel
model-duel.mjs compares A_OFI, B_WEIGHTED_MID, C_OFI_PLUS_WEIGHTED_MID and D_FULL (adds 60s momentum and volatility) using ridge regression. It requires explicit fee, slippage, spread and impact assumptions; train/validation/test partitions; at least five labeled rows per split; and sorted receivedAt timestamps. Five rows is only an execution guard, not a statistically adequate sample. Verify chronological split and ensure feature scaling is fitted on train only.

### Other pump engines
scanner.ts, gateflow.ts, pumprate.ts, pumprate-v2.ts, episode.ts and track-record APIs represent further candidates. Detailed formula and label review remains.

## Integration recommendation
- Treat WhaleGlass as specialist engines: taker-flow outlier, pump catcher/gate/rate event detectors, lifecycle/track-record state and microstructure OFI.
- Do not turn shadow MFI/CMF into a signal.
- Integrate collector as a separate worker only after sequence handling, replay determinism and split isolation are reviewed.
- Preserve native event identity and rule version.

## Risks
- Binance Futures-centric assumptions may not generalize to spot or other venues.
- Pump detection is sensitive to scan cadence, universe selection, survivorship and event labeling.
- Repeated alerts within one episode must not count as independent successes.
- OFI is invalid when order-book sequence has gaps or out-of-order deltas.
- Five-row minimum is not a validation standard.
- Existing historical artifacts do not alone establish unbiased performance.

## Status
STATIC_REVIEW_PARTIAL. Remaining: gateflow/pumprate/scanner formulas, chronological split, label builder, event uniqueness and tests. Execute tests only in final validation phase.
