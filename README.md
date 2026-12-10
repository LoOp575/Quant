# Quant Terminal

A unified research workstation that represents and compares independent quantitative engines from the LoOp575 ecosystem.

## Core principle

Each source repository remains an independent engine. Quant Terminal does not merge, rewrite, or silently replace its formulas. It connects to each engine through an explicit adapter, preserves provenance, and compares their outputs for deeper coin analysis.

## Planned engine registry

| Engine | Primary research domain | Integration status |
|---|---|---|
| CYT | Fokker-Planck, probability, Neuron calibration | Research / audit |
| WhaleGlass | Whale flow, order flow, pump detection | Research / audit |
| GT | Liquidity pressure, liquidation magnet, Monte Carlo, EV | Research / audit |
| CVLRE | Funding dislocation, order-book microstructure, risk governance | Specification recorded; not implemented or validated |

The registry is provisional. No engine is ranked by predictive accuracy until it passes common out-of-sample evaluation.

## Architecture

- **Market Data Center:** historical and real-time multi-venue data with source, timestamp, sequence, and quality metadata.
- **Independent Engines:** each engine calculates using its own formulas and parameters.
- **Adapters:** translate requests and outputs without changing engine mathematics.
- **Analysis Layer:** compares direction, probability, horizon, confidence, conflicts, and data quality.
- **Evaluation Lab:** reproducible walk-forward and paper-trading evaluation.
- **Risk Layer:** independent veto rules; predictive confidence cannot override a hard risk veto.

## Required output contract

Every engine result should include:

- engine and formula identifiers, version, and source repository/commit;
- symbol, venue, market type, timeframe, and prediction horizon;
- input snapshot or reproducible input reference;
- output value, direction, and probability only when calibrated;
- calculation timestamp, latency, and data-quality status;
- warnings, missing inputs, and parameter version.

A heuristic score must never be labelled as a calibrated probability.

## Evaluation policy

Engines are compared on identical symbols, horizons, periods, and cost assumptions. Use time-ordered walk-forward / out-of-sample tests, avoid leakage, and include fees, spread, and slippage. Report metrics appropriate to each task, including Brier score and calibration for probabilities, precision/recall for event detection, and net expectancy, profit factor, and maximum drawdown for strategies.

## Current stage

Research and repository architecture. No live order execution is enabled. No predictive accuracy claim is made at this stage.

See [CVLRE Rev 4.2 research specification](docs/research/CVLRE-REV-4.2.md).
