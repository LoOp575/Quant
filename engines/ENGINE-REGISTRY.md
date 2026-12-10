# Engine Registry

This registry lists independent candidate engines. It is not an accuracy leaderboard.

| Engine ID | Source | Research specialization | Audit status | Integration decision |
|---|---|---|---|---|
| cyt-screen-v2 | LoOp575/cyt | Demand-quality coin screening | STATIC_REVIEW_PARTIAL | Candidate adapter after route and formula audit |
| cyt-fp-v1 | LoOp575/cyt | Fokker-Planck distribution / PDE | STATIC_REVIEW_PARTIAL | Preserve as distinct forecast engine |
| cyt-fp-v2 | LoOp575/cyt | Flow, microprice, spoof/iceberg-aware PDE parameter translation | STATIC_REVIEW_PARTIAL | Separate output, but correlated with FP v1 |
| cyt-fp-live | LoOp575/cyt | 5/15/30/60m forward tendency and first-passage outputs | STATIC_REVIEW_PARTIAL | Candidate; verify live route and calibration |
| cyt-neuron | LoOp575/cyt | Internal adaptive calibration, memory and weight governance | STATIC_REVIEW_PARTIAL | Keep inside CYT; Quant consumes versioned approved outputs |
| wg-taker-flow | LoOp575/whaleglass | Taker delta, dominance and outlier detection | STATIC_REVIEW_PARTIAL | Candidate specialist engine |
| wg-pump-family | LoOp575/whaleglass | Catcher, Gate, Pump Rate, event lifecycle | STATIC_REVIEW_PARTIAL | Split event detection from lifecycle tracking |
| wg-microstructure | LoOp575/whaleglass | OFI, microprice, order-book features and replay | STATIC_REVIEW_PARTIAL | Candidate isolated worker after sequence audit |
| wg-mfi-cmf | LoOp575/whaleglass | MFI(14), CMF(20) shadow observations | STATIC_REVIEW_PARTIAL | Informational only; not a verdict engine currently |
| gt-liquidity-mc | LoOp575/gt | Liquidity pressure, liquidation magnet, GBM, EV | DOCUMENTED_ONLY | Do not integrate as executable until source is found/restored |
| cvlre | Quant internal specification | Funding dislocation, order-book microstructure, risk governance | SPEC_ONLY | Implementation pending formula review |
| other repos | LoOp575 repositories | To be discovered | DISCOVERED | Audit before assigning a role |

## Accuracy and dominance
Dominance is workflow breadth or unique functionality. Accuracy is measured on a defined target and horizon. Do not assign one overall winner based on code size or formula count.

## Audit documents
- CYT: docs/research/CYT-SOURCE-AUDIT.md
- WhaleGlass: docs/research/WHaleGlass-SOURCE-AUDIT.md
- GT: docs/research/GT-SOURCE-AUDIT.md

## Governance
Every result preserves source commit, formula version, input snapshot, venue, market type, timeframe, horizon, native output, quality and timestamp. Correlated models must not be counted as independent votes. MFI/CMF remain shadow-only unless separately validated and approved.
