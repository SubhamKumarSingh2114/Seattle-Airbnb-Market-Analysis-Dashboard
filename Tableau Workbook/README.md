# Tableau Workbook

This folder contains the packaged Tableau workbook for the Seattle Airbnb Market Analysis Dashboard.

## File

| File | Description |
|---|---|
| `Seattle_Airbnb_Dashboard.twbx` | Packaged Tableau workbook — includes all worksheets, dashboard, and embedded data |

## How to Open

1. Ensure you have **Tableau Desktop** (2020.1 or later) or **Tableau Public** installed.
2. Double-click `Seattle_Airbnb_Dashboard.twbx` to open the packaged workbook.
3. Navigate to the **Dashboard 1** tab at the bottom to see the full interactive dashboard.

## Workbook Structure

The workbook contains the following sheets:

| Sheet | Visualization Type | Description |
|---|---|---|
| Sheet 1 | Bar Chart | Average Price by Zipcode |
| Sheet 2 | Geographic Map | Price per Zipcode (Map) |
| Sheet 3 | Line Chart | Revenue for Year (Weekly Trend) |
| Sheet 4 | Bar Chart | Avg Price per Bedroom |
| Sheet 5 | Text Table | Distinct Count of Bedroom Listing |
| Dashboard 1 | Combined Dashboard | All 5 views in one interactive layout |

## Data Model

The workbook connects three tables:
- **Listings** (primary table)
- **Calendar** (linked via `listing_id`)
- **Reviews** (linked via `listing_id`)

Tableau Relationships (not joins) are used to preserve aggregation accuracy across tables.
