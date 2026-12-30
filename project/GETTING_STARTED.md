# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

Download January 2026 Yellow Taxi Trip Records PARQUET (https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet) and Taxi Zone Lookup CSV from publisher page; read Yellow Trips Data Dictionary. Use publisher links if direct path changes.

**Required scope:** January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.

**Fields to locate:** tpep_pickup_datetime; tpep_dropoff_datetime; PULocationID; trip_distance; fare_amount; payment_type; taxi zone LocationID, Borough, Zone. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use DuckDB SQL (free) plus optional Excel/LibreOffice for aggregated results. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for tpep_pickup_datetime; tpep_dropoff_datetime; PULocationID; trip_distance; fare_amount; payment_type; taxi zone LocationID, Borough, Zone. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Use DuckDB read_parquet to select columns and restrict pickup time before loading into Python/Excel. Join zone lookup on LocationID (many-to-one), retain unmatched quality counts. Exclude nonpositive fare/duration/distance and duration >180 min, report exclusions.
2. Compare >=100 trips/group. Ratio of sums, not average individual trip rates.
3. Assess sensitivity to 120-minute cap..

Pause and calculate one metric manually before charting. Illustrative: $600 fare / 30 occupied hours = $20 per occupied hour; not profit or revenue per shift. Work from the actual data rather than the example.

## Day 6: build the charts
Heatmap of supported zone/time groups and ranked rate vs volume chart with counts. Export the table to `outputs/zone_time_summary.csv` with columns pickup_zone,time_band,trip_count,sum_fare_usd,occupied_hours,fare_per_occupied_hour,avg_fare_usd. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Datetime filter respected.
2. lookup unique.
3. no join expansion.
4. positive hours.
5. fare totals reconcile.
6. five manual duration checks.
7. ≥100 trips/group.
8. cannot claim profit or driver net earning..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three dispatch investigation candidates with sample size and fare/hour; specify empty mileage, queue time, costs and demand evidence required before operational decision.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).