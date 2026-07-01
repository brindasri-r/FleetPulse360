# FleetPulse360 — Logistics & Fleet Operations Dashboard

A Power BI dashboard analyzing fleet performance, driver efficiency, and route operations across a simulated logistics company — built on a star schema with advanced DAX measures, interactive navigation, bookmarks, and conditional formatting.

## Overview

This project simulates a real-world logistics and fleet operations scenario across 5 depots in India (Delhi, Mumbai, Bengaluru, Kolkata, Nagpur) with 25 vehicles, 20 drivers, and 1,100+ trip records to analyze:

- Fleet utilization and distance coverage by vehicle
- Driver performance and on-time delivery rates
- Route efficiency and trip status breakdown
- Fuel and maintenance cost analysis
- Regional performance comparison

## Data Model

Built using a star schema with one fact table and four dimension tables:

- **Fact_Trips** — trip-level grain (1,100 rows): trip date, vehicle, driver, depot, origin, destination, distance, fuel cost, maintenance cost, expected vs actual delivery date, status, load weight
- **Dim_Vehicle** — vehicle master: type, region, capacity, fuel type, purchase year
- **Dim_Driver** — driver details: name, experience, rating, region
- **Dim_Depot** — depot locations with latitude/longitude for map visual
- **Dim_Date** — standard calendar table for time intelligence

## Pages

### Home
Landing page with dashboard title and navigation buttons to all sections.

### Overview
- KPI cards: Total Trips, On-Time Delivery %, Avg Cost Per KM
- Bar chart: Total Distance by Vehicle (ranking all 25 vehicles)
- Map visual: Trip volume by depot city across India
- Line chart: Trip trend by month (2024–2025)
- Insight callout: key fleet finding highlighted

### Driver Performance
- Scorecard table: all 20 drivers with Experience, Rating, Total Trips, On-Time Delivery % — color-coded red to green using conditional formatting
- Bar chart: Average Rating by Driver
- Bar chart: Total Trips by Driver
- Insight callout: lowest-performing driver flagged

### Route Analysis
- Route table: Origin, Destination, Distance, Trip Status
- Donut chart: Trip breakdown by status (Delivered/Delayed/In Transit/Cancelled)
- Region slicer: filter all visuals by depot region
- Bookmark toggle buttons: switch between "All Trips" and "Delayed Only" views
- Insight callout: delivery success rate highlighted

## DAX Measures

| Measure | Description |
|---|---|
| Total Trips | COUNTROWS of Fact_Trips |
| Total Distance | SUM of DistanceKM |
| Total Fuel Cost | SUM of FuelCostINR |
| Total Maintenance Cost | SUM of MaintenanceCostINR |
| On Time Trips | CALCULATE with delivery date filter |
| OnTime Delivery % | DIVIDE of on-time trips by total trips |
| Delayed Trips | CALCULATE filtered to Delayed status |
| Cancelled Trips % | DIVIDE of cancelled count by total |
| Avg Cost Per KM | DIVIDE of fuel cost by distance |
| Avg Lead Time Variance | AVERAGEX with DATEDIFF in days |
| YoY Trip Growth % | VAR construct with SAMEPERIODLASTYEAR |
| Vehicle Rank by Distance | RANKX with ALL for cross-vehicle ranking |

## Advanced Features

- Star schema data modeling (5 tables, single-direction relationships)
- DAX time intelligence (SAMEPERIODLASTYEAR, YoY growth)
- RANKX for dynamic vehicle ranking
- Conditional formatting (red/green heatmap on driver scorecard)
- Bookmarks + toggle buttons (All Trips / Delayed Only)
- Page navigation buttons across all pages
- Map visual with depot lat/long coordinates
- Region slicer for cross-page filtering
- Insight callout text on every page

## Tools & Skills

Power BI Desktop, Power Query, DAX (CALCULATE, DIVIDE, AVERAGEX, DATEDIFF, RANKX, SAMEPERIODLASTYEAR, VAR), Star Schema Modeling, Conditional Formatting, Bookmarks, Page Navigation, Map Visuals.

## Files

- `FleetPulse360.pbix` — main Power BI file (Google Drive link below if file exceeds GitHub limit)
- `Fact_Trips.csv` — 1,100 trip records
- `Dim_Vehicle.csv` — 25 vehicles
- `Dim_Driver.csv` — 20 drivers
- `Dim_Depot.csv` — 5 depot locations with coordinates

## Screenshots

*(Add screenshots of all 4 pages here after uploading)*

## Author

Brindasri R — [GitHub](https://github.com/brindasri-r) | [LinkedIn](https://www.linkedin.com/in/brindasri-r)

