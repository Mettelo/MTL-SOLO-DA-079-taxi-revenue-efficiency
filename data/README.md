# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

Download January 2026 Yellow Taxi Trip Records PARQUET (https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet) and Taxi Zone Lookup CSV from publisher page; read Yellow Trips Data Dictionary. Use publisher links if direct path changes.

**Required scope:** January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.

**Fields to locate:** tpep_pickup_datetime; tpep_dropoff_datetime; PULocationID; trip_distance; fare_amount; payment_type; taxi zone LocationID, Borough, Zone. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
NYC Open Data public use terms https://www.nyc.gov/opendata/get-started/FAQs ; credit TLC; verify file terms; no identification; keep raw local. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Datetime filter respected
- lookup unique
- no join expansion
- positive hours
- fare totals reconcile
- five manual duration checks
- ≥100 trips/group
- cannot claim profit or driver net earning.