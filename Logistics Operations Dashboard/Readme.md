# Logistics Operations Dashboard

Interactive Power BI dashboard analyzing logistics performance across orders, hubs, drivers and vehicles.

## Overview
This project tracks delivery operations end to end. It helps answer how many orders
are processed, how reliably they are delivered, how hubs perform against their
capacity, and which drivers and vehicles affect delays.

## Key Metrics (KPIs)
- Total Orders
- On Time Delivery Rate
- CSAT %
- Average Delivery Time (Hrs)

Each KPI shows the previous month (PM) value and the change from PM.

## Pages
- Dashboard (summary)
- Hub Overview
- Drivers Overview
- Vehicle Overview
- Delay Reason

## Visuals
- Orders Processed vs Hub Capacity
- Hub Performance Ranking
- Driver Experience vs Rating
- Drivers with Most Delays
- Active vs Maintenance Vehicles
- Total Orders by Vehicle Model

## Filters
Year and Month.

## Tools Used
- Power BI Desktop
- DAX (KPIs, month-over-month change, ranking measures)
- Power Query (data cleaning and transformation)
- Data modeling

## Project Structure
- data/ : source dataset
- report/ : .pbix file
- screenshots/ : dashboard images
- README.md
