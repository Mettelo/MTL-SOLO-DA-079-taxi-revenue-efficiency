# Data sources

**Official dataset:** [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

Download January 2026 Yellow Taxi Trip Records PARQUET (https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet) and Taxi Zone Lookup CSV from publisher page; read Yellow Trips Data Dictionary. Use publisher links if direct path changes.

**Required scope:** January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.

**Fields to locate:** tpep_pickup_datetime; tpep_dropoff_datetime; PULocationID; trip_distance; fare_amount; payment_type; taxi zone LocationID, Borough, Zone. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

NYC Open Data public use terms https://www.nyc.gov/opendata/get-started/FAQs ; credit TLC; verify file terms; no identification; keep raw local. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

See [source register](SOURCE_REGISTER.md) for attribution and [manifest](metadata/SOURCE_MANIFEST.md) to record acquisition.