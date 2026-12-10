# Source Repository Audit Plan

## Purpose
Select and integrate the most useful engines based on actual source quality and measured performance, not repository names or README claims.

## Audit order
1. CYT — broad probability / Fokker-Planck / Neuron research system.
2. WhaleGlass — flow, whale activity, pump/event detection.
3. GT — liquidity, liquidation proxy, Monte Carlo and expected value.
4. Pool and Pumo — inspect whether their methods add independent signal or duplicate existing engines.
5. Tool-Trade, Fut, Eagle, Prediction-, Exp, Investig, Vsn, Matematika, Matem, Radar-, Cry, Whale-act.
6. Scan remaining repositories for overlooked quantitative or data modules.

This is a prioritization order, not a conclusion that these repositories are accurate.

## Required audit record per repository
- Repository URL, default branch, commit SHA, last activity.
- Actual source tree and executable entry points.
- Runtime, dependencies, environment variables, external APIs.
- Formula inventory with exact source file and line references.
- Input fields, units, sampling interval, lookback, and missing-data behavior.
- Output semantics, sign conventions, scales, horizons.
- Tests, fixtures, and reproducibility.
- Live vs mocked vs simulated vs historical status.
- Security and operational risks.
- Integration option and estimated changes.
- Known defects and unresolved questions.

## Dominance and accuracy are separate
Dominance means breadth, centrality, or unique functionality in the research workflow. Accuracy means measured performance on a defined target and horizon. A large engine may be inaccurate; a narrow event detector may be excellent at its own task.

## Duplicate and complement analysis
For each formula pair:
- compare target, input, horizon, and mathematical family;
- identify exact duplicates and near-duplicates;
- measure output correlation on the same timestamps;
- perform remove-one-engine ablation;
- retain complementary specialists even if they do not predict direction directly.

## Integration decision
Preserve each original repository. Quant uses adapters or pinned source packages/commits. Do not bulk-copy all source code into Quant. Any later vendoring requires license/dependency review and a recorded upstream commit.
