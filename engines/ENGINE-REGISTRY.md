# Engine Registry

This registry lists independent candidate engines. It is not an accuracy leaderboard.

| Engine ID | Source | Research specialization | Initial status | Integration rule |
|---|---|---|---|---|
| cyt | LoOp575/cyt | Fokker-Planck, FP Live, probability, Neuron calibration, screening | AUDIT_REQUIRED | Preserve native CYT calculations; adapter only |
| whaleglass | LoOp575/whaleglass | Taker flow, MFI/CMF, pump detection, lifecycle and track record | AUDIT_REQUIRED | Preserve event and tracking outputs |
| gt | LoOp575/gt | Liquidity pressure, liquidation magnet, adjusted drift, Monte Carlo, EV | AUDIT_REQUIRED | Verify source implementation against README |
| cvlre | Quant internal specification | Funding dislocation, OI contraction proxy, signed OBI, sweep reversion, regime, Kelly, risk governance | SPEC_ONLY | Implement after formula review and data contracts |
| other repos | LoOp575 repositories | To be identified by repository-by-repository audit | DISCOVERED | No role assigned without source inspection |

## Engine selection and ranking
Do not assign one overall winner from code size or formula count. Evaluate each engine by task: directional prediction, event detection, probability calibration, liquidity/microstructure state, risk control, and execution quality. A specialist can be best at its task without being the best directional predictor.

## Audit checklist
- Locate executable source, not only README descriptions.
- Identify formulas, parameters, units, sign conventions, dependencies, and horizons.
- Determine whether outputs are live, simulated, mocked, or historical.
- Inspect and reproduce tests.
- Identify API limits, stale-data behavior, and missing-data assumptions.
- Check look-ahead leakage and survivorship bias.
- Record source commit and runtime requirements.
- Define a narrow adapter only after audit.
