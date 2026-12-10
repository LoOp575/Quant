# Quant Terminal

A unified crypto research workstation representing independent quantitative engines across the LoOp575 repositories.

## Core principle

CYT, WhaleGlass, GT, CVLRE, and future engines run independently with their own formulas and parameters. Quant supplies common market context, invokes engines through adapters, preserves native outputs, and compares their evidence. It does not silently merge or rewrite formulas.

## Product scope

- Historical and real-time market analysis.
- Multi-venue coverage, with Binance primary and Bybit/OKX as secondary sources.
- Independent engine matrix and formula inspection.
- Cross-engine agreement, disagreement, and data-quality analysis.
- Transparent LONG / SHORT / WAIT / INSUFFICIENT_DATA synthesis.
- Historical replay, walk-forward evaluation, and paper observation in the final validation phase.
- Read-only initial scope; no live order execution.

## Documentation map

### Product
- [Product requirements](docs/product/PRODUCT-REQUIREMENTS.md)
- [Terminal UI specification](docs/product/TERMINAL-UI-SPECIFICATION.md)

### Architecture
- [System architecture](docs/architecture/QUANT-TERMINAL-ARCHITECTURE.md)
- [Data platform and database](docs/architecture/DATA-PLATFORM-AND-DATABASE.md)
- [Backend and API design](docs/architecture/BACKEND-AND-API-DESIGN.md)
- [Formula and engine version governance](docs/architecture/FORMULA-VERSION-GOVERNANCE.md)
- [Engine output contract](docs/contracts/ENGINE-OUTPUT-CONTRACT.md)

### Engines and research
- [Engine registry](engines/ENGINE-REGISTRY.md)
- [CVLRE Rev 4.2 specification](docs/research/CVLRE-REV-4.2.md)
- [Source repository audit plan](docs/research/SOURCE-REPOSITORY-AUDIT-PLAN.md)

### Evaluation and operations
- [Common evaluation protocol](evaluation/COMMON-EVALUATION-PROTOCOL.md)
- [Security and operations](docs/operations/SECURITY-AND-OPERATIONS.md)
- [Implementation roadmap](docs/roadmap/IMPLEMENTATION-ROADMAP.md)

## Current status

The product, architecture, data, API, UI, engine contract, evaluation, governance, and roadmap designs are documented. Source repositories still require code-level audit before adapter implementation. Accuracy testing is deliberately reserved for the final validation phase. No engine is currently certified as accurate, and no live exchange order execution is enabled.
