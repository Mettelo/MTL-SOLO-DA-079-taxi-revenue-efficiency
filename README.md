# Taxi Trip Revenue Efficiency Analysis

**MTL-SOLO-DA-079 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A fleet analyst needs to compare recorded fare earnings while occupied by pickup period and location before testing a dispatch schedule.

**Decision owner:** Taxi operations planning manager at a fictional organisation.

**Commissioned decision:** Which three pickup zone/time bands merit a dispatch investigation based on fare revenue per recorded occupied hour?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Jan 2026 yellow trips Parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet)
- [Taxi-zone lookup CSV](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv)



**Official dataset:** [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

Download January 2026 Yellow Taxi Trip Records PARQUET (https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet) and Taxi Zone Lookup CSV from publisher page; read Yellow Trips Data Dictionary. Use publisher links if direct path changes.

**Required scope:** January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.

**Fields to locate:** tpep_pickup_datetime; tpep_dropoff_datetime; PULocationID; trip_distance; fare_amount; payment_type; taxi zone LocationID, Borough, Zone. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** NYC Open Data public use terms https://www.nyc.gov/opendata/get-started/FAQs ; credit TLC; verify file terms; no identification; keep raw local. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which zone/time combinations show highest supported fare per occupied hour?
2. Which differ from total fare volume ranking?
3. Where should dispatch test additional evidence?

## 4. How to complete it

1. Use DuckDB read_parquet to select columns and restrict pickup time before loading into Python/Excel. Join zone lookup on LocationID (many-to-one), retain unmatched quality counts. Exclude nonpositive fare/duration/distance and duration >180 min, report exclusions.
2. Compare >=100 trips/group. Ratio of sums, not average individual trip rates.
3. Assess sensitivity to 120-minute cap..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: DuckDB SQL (free) plus optional Excel/LibreOffice for aggregated results. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/zone_time_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: pickup_zone,time_band,trip_count,sum_fare_usd,occupied_hours,fare_per_occupied_hour,avg_fare_usd. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Heatmap of supported zone/time groups and ranked rate vs volume chart with counts. |
| D4 | `docs/03-validation/test_results.csv` | All 8 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three dispatch investigation candidates with sample size and fare/hour; specify empty mileage, queue time, costs and demand evidence required before operational decision. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- occupied duration hours = dropoff minus pickup
- fare per occupied hour = sum(fare_amount)/sum(valid duration_hours)
- trip count
- average fare
- median duration

- Datetime filter respected.
- lookup unique.
- no join expansion.
- positive hours.
- fare totals reconcile.
- five manual duration checks.
- ≥100 trips/group.
- cannot claim profit or driver net earning..

**Example (invented solely to demonstrate calculation):** Illustrative: $600 fare / 30 occupied hours = $20 per occupied hour; not profit or revenue per shift.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-079-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
