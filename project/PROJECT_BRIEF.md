# Project brief — MTL-SOLO-DA-079

## Objective
Which three pickup zone/time bands merit a dispatch investigation based on fare revenue per recorded occupied hour?

## Scope and data
**Official dataset:** [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

Download January 2026 Yellow Taxi Trip Records PARQUET (https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet) and Taxi Zone Lookup CSV from publisher page; read Yellow Trips Data Dictionary. Use publisher links if direct path changes.

**Required scope:** January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.

**Fields to locate:** tpep_pickup_datetime; tpep_dropoff_datetime; PULocationID; trip_distance; fare_amount; payment_type; taxi zone LocationID, Borough, Zone. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which zone/time combinations show highest supported fare per occupied hour?
2. Which differ from total fare volume ranking?
3. Where should dispatch test additional evidence?

## Required output grain
`zone_time_summary.csv`: pickup_zone,time_band,trip_count,sum_fare_usd,occupied_hours,fare_per_occupied_hour,avg_fare_usd. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Use DuckDB read_parquet to select columns and restrict pickup time before loading into Python/Excel. Join zone lookup on LocationID (many-to-one), retain unmatched quality counts. Exclude nonpositive fare/duration/distance and duration >180 min, report exclusions.
2. Compare >=100 trips/group. Ratio of sums, not average individual trip rates.
3. Assess sensitivity to 120-minute cap..

## Metrics
- occupied duration hours = dropoff minus pickup
- fare per occupied hour = sum(fare_amount)/sum(valid duration_hours)
- trip count
- average fare
- median duration

## Required visualisations and decision
Heatmap of supported zone/time groups and ranked rate vs volume chart with counts.

Three dispatch investigation candidates with sample size and fare/hour; specify empty mileage, queue time, costs and demand evidence required before operational decision.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).