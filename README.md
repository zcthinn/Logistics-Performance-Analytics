# Logistics Performance Analytics — Power BI Project

## At a Glance

- **Business question:** Why are deliveries late, and how much does it affect customers?
- **Headline result:** 21.1% of orders were delayed, and satisfaction fell from 4.50 to 2.94 when they were.
- **Suggested action:** Target controllable causes such as breakdowns, sorting, hub processing and driver availability.

## Overview
This Power BI project analyzes end-to-end logistics operations for a delivery/freight network — covering **delivery performance, delay root causes, customer satisfaction, vehicle reliability, driver performance, and hub efficiency**. The dashboard is built across **6 report pages**, all cross-filterable by **Year**, and designed to help operations leadership identify where delays originate and prioritize corrective action.

**Scale of data:** 27,979 total orders | 45 vehicles | 55 drivers | 6 hubs

---

## Report Pages
![Data Model View](docs/DataModelView.png)

### 1. Delivery Performance
High-level KPI overview of order fulfillment.
- **KPIs:** Total Orders (27,979), Total Delivered (27,727), Not Successfully Delivered (252), Delay Rate (21%), Avg Satisfaction (4.17/5)
- **Visuals:** Delayed orders by month, on-time orders by month, delay count by issue category, delivery duration distribution, satisfaction split by delay status
- **Key finding:** 99.1% of orders were successfully delivered, but 21.1% experienced delays. Environmental Issues is the leading delay driver (30.2% of delayed orders).
![Delivery Performance](docs/DeliveryPerformance.png)

### 2. Correlation of Delay and Customer Satisfaction Analysis
Quantifies the relationship between delays and customer experience.
- **KPIs:** Count of Delayed Orders (5,908), Delay–Satisfaction Correlation (**-0.74**), Avg Satisfaction (4.17), Avg Satisfaction When Delayed (2.94), Avg Satisfaction When On-Time (4.50)
- **Visuals:** Satisfaction gauge, satisfaction score bands ("Very Good/Good" vs "Normal/Poor/Very Poor") by delivery days, satisfaction split donut
- **Key finding:** A strong negative correlation (-0.74) confirms longer delays are closely tied to lower satisfaction — a 1.56-point satisfaction gap between delayed (2.94) and on-time (4.50) orders.
![Customer Satisfaction](docs/CustomerSatisfaction.png)

### 3. Reason of Not Successful Delivery & Reason of Delay Analysis
Root-cause breakdown of delay/failure reasons.
- **KPIs:** Total Orders, Delayed Count (5,908), Not Successfully Delivered (252), Most Common Issue Category (Environmental Issues), Most Common Reason (Vehicle Breakdown)
- **Visuals:** Decomposition tree (Issue Category → Description), delay reason trend, delay reasons by quarter (stacked bar)
- **Key finding:** Environmental Issues (road construction, severe weather, traffic congestion) account for 30.2% of delays; Vehicle Breakdown and Road Construction are the joint largest individual reasons (623 orders, 10.5% each).
![Delay Reason](docs/DelayReasonAnalysis.png)

### 4. Vehicle Analysis
Fleet-level reliability and breakdown analysis.
- **KPIs:** Total Vehicles (45), Total Breakdowns (537), Most Breakdown-Prone Vehicle (FT-010), Most-Used Vehicle Type (Van)
- **Visuals:** Orders vs. breakdowns by vehicle type, breakdowns by purchase year, per-vehicle order/breakdown trend
- **Key finding:** Vans have the most breakdown-related delays because they carry the most orders. Their overall delay rate (21.0%) is in line with other vehicle types (21.1-21.4%).
![Vehicle Analysis](docs/VehicleAnalysis.png)

### 5. Driver Performance Analysis
Evaluates driver-level delay behavior against rating and tenure.
- **KPIs:** Driver Count (55), delay rate by driver from 17.7% to 25.7%
- **Visuals:** Delay rate by performance rating, delay rate per driver, delay by service year, experience vs. delay rate scatter
- **Key finding:** Delay rates are about 21% at every performance rating (1-5) and show no clear trend with experience.
![Driver Analysis](docs/DriverAnalysis.png)

### 6. Hub Performance Analysis
Compares the 6 distribution hubs on load and delay performance.
- **KPIs:** Hub Count (6), Avg Hub Capacity (230), delay rate by hub from 19.4% to 22.1%
- **Visuals:** Delay % by hub, capacity vs. delay scatter, hub load/delay trend, capacity vs. total orders by hub
- **Key finding:** El Paso has the lowest delay rate (19.4%) and Austin the highest (22.1%). Dallas Main Hub handles the most orders (7,345), with Houston close behind (6,875).
![Hub Analysis](docs/HubAnalysis.png)
---

## Core Metrics & Data Model (inferred)
| Entity | Fields Observed |
|---|---|
| **Orders (Fact)** | OrderID, IsDelayed, IsSuccessDelivery, DeliveryDays, Month/Quarter, Year |
| **Delay Reasons** | DelayReasonID, IssueCategory, Description (e.g., Road Construction, Severe Weather, Traffic Congestion, Vehicle Breakdown) |
| **Customer Satisfaction** | Satisfaction Score (1–5 scale), linked to IsDelayed |
| **Vehicles** | VehicleID (FT-xxx), VehicleType (Van, Truck, Pickup, Box Truck), Breakdown count, Purchase Year |
| **Drivers** | DriverID, DriverName, Performance Rating (1–5), Years of Service, Delay Rate |
| **Hubs** | HubID, HubName, Hub Capacity, Hub Load %, Delay % |

---

## Key Business Insights
1. **21.1% of orders were delayed.** Delayed orders average 2.94 satisfaction against 4.50 for on-time orders (correlation -0.74).
2. **Environmental factors** (road construction, weather, traffic) make up 30.2% of delays.
3. **Delay rates are similar across hubs, vehicle types and driver ratings**, so the data points to network-wide process causes rather than a few poor performers.
4. **Vehicle breakdowns** (623 delayed orders) remain a controllable cause worth targeting with preventive maintenance.

> Note: the driver, hub and vehicle figures above were recalculated from the CSV files. Some dashboard screenshots still show different rates while the DAX measures are being reviewed.

---

## Tools & Techniques Used
- **Power BI Desktop** — data modeling, DAX measures, report design
- **DAX** — KPI cards (Delay Rate %, Avg Satisfaction, Correlation, etc.), calculated measures for on-time/delayed splits
- **Visuals used:** Line charts, clustered/stacked bar charts, donut charts, gauges, scatter plots, decomposition tree, KPI cards
- **Interactivity:** Year slicer, cross-page filtering (IssueCategory, Description drill-through on Page 3)

---

## Recommended Next Steps
- Plan routes and delivery promises around known road works, weather and traffic
- Trial preventive maintenance and track breakdown-related delays
- Review sorting, hub processing and driver availability, which each cause about 600 delays
- Confirm the unit of hub capacity before judging any hub as overloaded

---

## Download
[Download the .pbix file](https://github.com/zcthinn/Logistics-Performance-Analytics/blob/main/data/Logistics.pbix)
to explore interactively.

---

© 2026 Zar Chi Thinn. Please do not present this work as your own.
