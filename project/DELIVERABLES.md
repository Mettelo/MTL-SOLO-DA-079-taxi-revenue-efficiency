# Deliverables — Taxi Trip Revenue Efficiency Analysis

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/zone_time_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: pickup_zone,time_band,trip_count,sum_fare_usd,occupied_hours,fare_per_occupied_hour,avg_fare_usd. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Heatmap of supported zone/time groups and ranked rate vs volume chart with counts. |
| D4 | `docs/03-validation/test_results.csv` | All 8 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three dispatch investigation candidates with sample size and fare/hour; specify empty mileage, queue time, costs and demand evidence required before operational decision. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## Required content of decision pack
One-page executive summary (decision, key evidence, scope); 2–4 labelled charts with units and source; table of priority actions (group, actual result, comparison, owner, next step, measurement and limitation); methods/quality appendix. An editable workbook/script/notebook and exported CSV are required; screenshots alone do not count. Make the number of recommendations match supported evidence, not a quota achieved by inventing findings.

## Evidence standard
- occupied duration hours = dropoff minus pickup
- fare per occupied hour = sum(fare_amount)/sum(valid duration_hours)
- trip count
- average fare
- median duration

Every number in the report must be traceable to the summary table. Reviewer must be able to locate the original source cell/row and reproduce the formula. Keep raw files local.