# Formula and Engine Version Lifecycle

## Immutable versioning
Every engine release and formula configuration receives an immutable version identifier. Historical runs always point to the exact engine commit and formula/parameter version used.

## Change categories
- Code change: implementation behavior changes.
- Formula change: mathematical expression or feature definition changes.
- Parameter change: coefficient, threshold, lookback, or weight changes.
- Data contract change: input schema, unit, sampling, or venue mapping changes.
- Calibration change: probability mapping or calibration dataset changes.

Each change creates a new version and changelog entry.

## Parameter governance
- Engines calculate with their own native parameters.
- Calibration workers may propose parameter candidates.
- A proposal includes training/validation windows, metrics, sample count, stability, and comparison with current version.
- No silent promotion or overwriting of a live parameter set.
- Keep previous approved versions available for rollback.
- CYT Neuron remains within CYT's calibration boundary unless a separately reviewed cross-engine contract is approved.
- Quant compares outputs; it does not take ownership of CYT's internal learning logic.

## Formula registry fields
formula_id, engine_id, formula_name, formula_version, description, source_path, source_commit, expression_or_method, input_schema, units, parameters, output_schema, horizon, status, created_at, approved_at, supersedes_version.

## Lifecycle states
DRAFT → REVIEW_REQUIRED → IMPLEMENTED → REPLAY_TESTED → OUT_OF_SAMPLE_REVIEW → APPROVED → DEPRECATED.

Research-only formulas may remain DRAFT or REVIEW_REQUIRED. Status reflects evidence, not ambition.
