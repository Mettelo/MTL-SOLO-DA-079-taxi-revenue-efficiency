# Source manifest (complete before analysis)

- Publisher: NYC TLC Yellow Taxi Trip Records
- Landing page: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- Required acquisition: Download January 2026 Yellow Taxi Trip Records PARQUET (https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet) and Taxi Zone Lookup CSV from publisher page; read Yellow Trips Data Dictionary. Use publisher links if direct path changes.
- Approved cohort: January 2026 Manhattan pickup zones, Monday–Friday, 06:00–22:00; three bands 06–10, 10–16, 16–22; use one month only. Local timestamps; no driver identification.
- Actual download URL:
- Local filename / edition / date acquired:
- File size / SHA-256 (e.g. PowerShell Get-FileHash or macOS/Linux shasum -a 256):
- Sheet / table / row grain:
- Licence / attribution verified:
- Raw row count (or source rows/cells):
- Data limitations:

| Required field or concept | Actual field | Type/unit | Missing/suppression rule | Source table |
|---|---|---|---|---|
| tpep_pickup_datetime |  |  |  |  |
| tpep_dropoff_datetime |  |  |  |  |
| PULocationID |  |  |  |  |
| trip_distance |  |  |  |  |
| fare_amount |  |  |  |  |
| payment_type |  |  |  |  |
| taxi zone LocationID, Borough, Zone |  |  |  |  |

Do not fill with invented values. Record any revision and approval.