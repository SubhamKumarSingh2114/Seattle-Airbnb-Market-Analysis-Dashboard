# Dataset Directory

This folder contains the three raw CSV datasets used in the Seattle Airbnb Market Analysis project.

## Files

| File | Description | Rows (approx.) |
|---|---|---|
| `Listings.csv` | Core property data — price, bedrooms, zipcode, host info | ~3,818 |
| `Calendar.csv` | Day-level availability and pricing per listing (full year) | ~1.3M |
| `Reviews.csv` | Guest reviews per listing | ~84,000 |

## Source

**Seattle Airbnb Open Data** — Originally sourced from the publicly available Inside Airbnb dataset for Seattle, Washington, USA (2016).

## Data Dictionary

### Listings.csv

| Column | Type | Description |
|---|---|---|
| id | Integer | Unique listing ID |
| host_id | Integer | Unique host ID |
| host_identity_verified | String | Whether host is verified (t/f) |
| zipcode | String | 5-digit zip code of listing |
| bedrooms | Integer | Number of bedrooms |
| price | Float | Nightly listing price (USD) |
| scrape_id | Integer | Data collection batch ID |

### Calendar.csv

| Column | Type | Description |
|---|---|---|
| listing_id | Integer | References Listings.id |
| date | Date | Specific date of record |
| available | String | Availability flag (t/f) |
| price | String | Price for that date (may include $ and commas) |

### Reviews.csv

| Column | Type | Description |
|---|---|---|
| id | Integer | Unique review ID |
| listing_id | Integer | References Listings.id |
| reviewer_id | Integer | Unique reviewer ID |

> **Note:** The actual CSV data files are not included in this repository due to file size constraints. Please download the dataset from the Inside Airbnb website (Seattle dataset, 2016) and place the files in this directory before opening the Tableau workbook.
