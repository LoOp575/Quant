# GT (LQ-Short Hunter) Source Audit — Initial Static Review

## Repository snapshot
- Repository: LoOp575/gt, branch main.
- Last pushed timestamp observed: 2026-06-18T03:19:41Z.
- Review: metadata, recursive source-tree listing and README inspection.

## Visible source tree
main currently exposes .gitignore, README.md, components (one-byte blob), next.config.js and package.json. No executable Monte Carlo library, API route, page implementation or test file was present in the inspected recursive tree.

## README-documented model
- Liquidity pressure: L = 0.4 SpotFlow + 0.3 OIFlow + 0.3 LiquidationMagnet.
- Liquidation magnet: (ShortLiqAbove − LongLiqBelow) / (ShortLiqAbove + LongLiqBelow).
- Adjusted drift: muAdjusted = mu + lambda × L.
- GBM: S_T = S_0 exp((muAdjusted − 0.5 sigma²)T + sigma sqrt(T) Z).
- Expected value: EV = ProbabilityTP × Gain − ProbabilitySL × Loss.

README says a Binance USDT screener pair sends latest price and estimated annualized volatility to a Monte Carlo engine. The referenced lib/monteCarlo.js, pages and API files are absent from the inspected main tree.

## Mathematical/data questions
- Define SpotFlow and OIFlow precisely, including units, normalization windows and signs.
- Liquidation-magnet sign is not automatically bearish. A larger ShortLiqAbove term may indicate upside liquidation attraction depending on level definitions.
- Define zero-denominator behavior.
- Define lambda units and scale.
- GBM assumes lognormal diffusion with constant drift/volatility; crypto returns can have jumps, volatility clustering and fat tails. Treat as baseline scenario engine, not ground truth.
- ProbabilityTP/SL require barrier definitions, horizon and handling of paths hitting neither barrier.
- EV must include fees, spread, funding, slippage and probability mass not reaching either barrier.
- README probability labels are not calibrated evidence.

## Integration recommendation
GT is DOCUMENTED_ONLY based on inspected main branch. Keep README formulas as research specification, not a callable engine. Locate implementation in another branch/commit or reimplement as a separately versioned GT-compatible module after definitions are specified. Do not claim the old engine is integrated.

## Status
STATIC_REVIEW_COMPLETE_FOR_VISIBLE_MAIN_TREE. Check branch/history for missing implementation. Accuracy remains unassessed.
