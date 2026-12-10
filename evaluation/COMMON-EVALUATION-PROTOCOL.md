# Common Evaluation Protocol

## Objective
Compare engines fairly on identical instruments, timestamps, horizons, and cost assumptions while respecting each engine's task.

## Dataset discipline
- Use time-ordered train, calibration, validation, and final test windows.
- Never shuffle time-series observations across temporal boundaries.
- Use only data available at prediction time.
- Include delisted/failed instruments where available to reduce survivorship bias.
- Record venue, market type, timestamp, symbol mapping, missingness, and source.
- Keep a final untouched out-of-sample period for promotion decisions.

## Baselines
Use suitable simple baselines: random-walk/no-change for price, simple momentum for direction, volatility baseline for range estimates, and unconditional event rate for event detection.

## Metrics by task
### Probability and directional forecasts
Brier score, log loss where valid, reliability/calibration curve, precision, recall, F1 at predeclared thresholds, coverage/abstention rate, and performance by horizon, asset, venue, and regime.

### Event detection
Precision, recall, false positives per symbol-day, detection lead time, and event capture rate. Fix event definition and evaluation window before testing.

### Strategy simulations
Net expectancy after fees/funding/spread/slippage, profit factor, maximum drawdown, turnover, exposure, adverse/favorable excursion, fill rate, maker/taker mix, and rejected/cancelled orders.

### Risk controls
Veto correctness, false-veto rate, drawdown containment in replay, and fail-closed behavior under stale data, exchange outage, and partial fills.

## Walk-forward procedure
1. Freeze engine and formula versions.
2. Build timestamp-aligned inputs.
3. Run each engine independently.
4. Store immutable predictions before outcomes resolve.
5. Score only after the outcome window completes.
6. Refit/calibrate only on permitted past data.
7. Repeat across rolling folds.
8. Report aggregate and per-regime results with sample counts and uncertainty intervals.

## Ablation and ensemble tests
Test each engine alone, then combinations. Remove one engine at a time and add specialist outputs one at a time to measure incremental contribution. Do not use majority vote by default. Any synthesis model must be trained/calibrated on a separate training window and tested out of sample.

## Promotion requirements
Predeclare target definition/horizon, minimum sample count, calibration/error threshold, net performance after costs, maximum drawdown, operational failure limits, and stability requirements. Set thresholds per task before inspecting final test results.
