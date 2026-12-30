# Implementation notes

Record actual source mapping, transformations and calculations in implementation.md.

1. Use DuckDB read_parquet to select columns and restrict pickup time before loading into Python/Excel. Join zone lookup on LocationID (many-to-one), retain unmatched quality counts. Exclude nonpositive fare/duration/distance and duration >180 min, report exclusions.
2. Compare >=100 trips/group. Ratio of sums, not average individual trip rates.
3. Assess sensitivity to 120-minute cap..

Paste reproducible commands/formulas, input/output counts, exclusions and metric units. Link the runnable analysis.