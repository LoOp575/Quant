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

Every engine result should include engine/formula identifiers and versions, source repository/commit, symbol, venue, market type, timeframe, horizon, reproducible input snapshot, native output, data quality, timestamp, latency, and warnings.

A heuristic score must never be labelled as a calibrated probability.

## Evaluation policy

Engines are compared on identical symbols, horizons, periods, and cost assumptions. Use time-ordered walk-forward/out-of-sample tests, avoid leakage, and include fees, spread, funding, and slippage. Use Brier score/calibration for valid probabilities, precision/recall for event detection, and net expectancy, profit factor, and maximum drawdown for strategy evaluation.

## Documentation

- [System architecture](docs/architecture/QUANT-TERMINAL-ARCHITECTURE.md)
- [Engine output contract](docs/contracts/ENGINE-OUTPUT-CONTRACT.md)
- [Engine registry](engines/ENGINE-REGISTRY.md)
- [Common evaluation protocol](evaluation/COMMON-EVALUATION-PROTOCOL.md)
- [Implementation roadmap](docs/roadmap/IMPLEMENTATION-ROADMAP.md)
- [CVLRE Rev 4.2 research specification](docs/research/CVLRE-REV-4.2.md)

## Current stage

Research and repository architecture. Source engines have not yet been connected. No live order execution is enabled. No predictive accuracy claim is made at this stage.
