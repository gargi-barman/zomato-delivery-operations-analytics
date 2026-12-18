# Zomato Delivery Operations Analytics (Excel)

Zomato Delivery Operations Dataset (Kaggle). Analyzed 45,584 orders to track SLA Breach Rate, Delivery Risk Level (Weather & Traffic), Vehicle Performance, and Festival Day Demand Impact.

## Project Overview

This project examines what drives delivery delays and SLA breaches for a Zomato style food delivery operation, and how vehicle type, weather, traffic, and festival demand affect performance across 45,584 orders (44,384 of which could be assessed against an SLA target).

**Central Questions:**
- What conditions (weather, traffic, festival, city type) most impact delivery time?
- Which vehicle types deliver most reliably?
- How often are SLA targets breached, and where does it happen most?
- Does city type alone explain delivery performance, or do external conditions matter more?

## Key KPIs

- Overall SLA Breach Rate
- Breach % by City Type
- Breach % by Risk Level (Weather + Traffic severity)
- Vehicle Performance (Breach % and Avg. Delivery Time by vehicle type)
- Festival vs. Non-Festival Breach % and Avg. Delivery Time

## Key Insights

*(Source: KPI_Summary sheet unless noted. Breach % is calculated on SLA-eligible orders only, i.e. orders with a City, because the SLA target depends on city type.)*

- **Overall SLA breach rate: 26.82%** (11,906 of 44,384 SLA-eligible orders). The 1,200 orders with no City information are excluded from the denominator. SLA Performance Overview table.
- **Festival days see a 95.81% breach rate vs. 25.55% on non-festival days**, nearly a 4x spike, despite festival orders being only ~2% of SLA-eligible volume (883 of 44,384). Average delivery time is 45.52 min on festival days vs. 25.98 min otherwise. Festival Table.
- **Breach rate rises with risk level:** Low 13.39%, Medium 31.40%, High 37.92%. The risk scores are assumption-based, so treat Risk Level as a general guide, not a precise predictor (see Data Quality & Limitations). Risk Level Breach % table.
- **Motorcycles have the highest breach rate (30.55%)** among vehicle types, despite being the most-used vehicle (25,798 orders); Scooters (21.80%) and Electric Scooters (20.96%) perform notably better. Bicycle (28.57%) has only 63 orders, too few to draw conclusions. Vehicle Performance Table.
- **City type:** Semi-Urban and Metropolitan breach SLA far more than Urban (37.20% and 33.33% vs. 4.77%). Urban is also the fastest (22.98 min average vs. 27.31 Metropolitan and 49.73 Semi-Urban), but because the SLA targets differ by city type (30 / 40 / 50 min), these breach gaps partly reflect the targets themselves, not only delivery performance. Semi-Urban is only 164 orders (0.4%), all taking 44–54 min, mostly in Jam traffic, so it is best read as an anomaly in the data. Breach % by City Type table; Pivot_Summary (Average Delivery Time by City Type).
- **Traffic is the stronger external driver:** breach rate ranges from 6.91% (Low traffic) to 46.03% (Jam), compared with 11.12% (Sunny) to 40.19% (Fog) across weather conditions. Cloudy (39.37%) and Fog (40.19%) are the worst weather conditions. Pivot_Summary (SLA Status by Traffic Density / Weather Conditions).
- **Higher concurrent delivery load means longer deliveries:** average delivery time rises from 22.88 min (Multiple_deliveries = 0) to 26.85, 40.45 and 47.82 min at levels 1, 2 and 3. Level 3 covers only 361 orders (~0.8%). Pivot_Summary (Average Delivery Time by Multiple Deliveries).

## Skills Demonstrated

- **Lookup & Reference:** XLOOKUP (SLA target lookup, Weather/Traffic risk scoring), UNIQUE
- **Logical:** IF, Nested IF (SLA status, Risk Level classification)
- **Text:** PROPER, SUBSTITUTE (vehicle type standardization)
- **Math & Aggregation:** COUNTIF, COUNTIFS, COUNTBLANK, AVERAGEIFS
- **Data Organization:** Data cleaning (Text to Columns, Find & Replace), Custom Number Formatting, Structured Table references
- **Visual & Analytical Tools:** PivotTables (including Show Values As % of column/row), Conditional Formatting, Column Charts
- **Data Quality:** Denominator checks and reconciliation rows so every summary table adds up to the SLA-eligible total

## Project Walkthrough

### Step 1: Data Cleaning

- The source file contained the literal text string "NaN" (not true blank cells) across 8 columns: Delivery_person_Age, Delivery_person_Ratings, Time_Orderd, Weather_conditions, Road_traffic_density, multiple_deliveries, Festival, City (9,131 instances total). These were converted to genuine blank cells via Find & Replace.
- Order_Date, Time_Ordered, and Time_Order_picked required type verification and consistent time formatting.
- Type_of_vehicle values were inconsistently capitalized and underscore-separated (e.g., electric_scooter), cleaned using PROPER + SUBSTITUTE.
- Missing values were retained and not imputed. Instead, they are excluded from the relevant breakdowns and shown separately where they affect a table (see Data Quality & Limitations).

**Raw Data**

![Raw Data](<Zomato Dataset(RAW).png>)

**Cleaned Data**

![Cleaned Data](<Zomato Dataset(Clean).png>)

### Step 2: SLA & Risk Scoring

- SLA targets (Metropolitan: 30 min, Urban: 40 min, Semi-Urban: 50 min) are illustrative assumptions defined for this analysis, not Zomato's actual targets and not part of the original dataset. They are pulled into the dataset via XLOOKUP and compared against actual delivery time via IF to flag Breached / Within SLA. Orders with no City cannot be assigned a target, so they get no SLA status.
- Risk Level is a composite score built from two reference tables (Weather severity 1–3, Traffic severity 1–3), combined into a single Low/Medium/High rating per order via XLOOKUP + nested IF. These severity scores are assumption-based judgments made for this analysis (e.g., Sunny=1, Stormy=3; Low traffic=1, Jam=3), not values provided by the original dataset, and were deliberately not tuned to the outcome being predicted.

### Step 3: KPI Summary & Pivot Analysis

- Built KPI tables (SLA Overview, Breach % by City Type, Breach % by Risk Level, Vehicle Performance, Festival comparison) using COUNTIF/COUNTIFS and AVERAGEIFS, with breach % calculated on SLA-eligible orders.
- Added "Not recorded" rows to the Risk Level and Festival tables, so each table reconciles to the 44,384 SLA-eligible orders.
- Built PivotTables for Average Delivery Time by City Type and by Multiple Deliveries, and SLA Status breakdowns by Vehicle, Traffic Density, Weather Conditions, and Festival vs. Non-Festival days. Key values are highlighted with conditional formatting (red = worst, green = best, blue vs. purple = the two groups compared in the risk-score note).

**KPI Summary**

![KPI Summary](<KPI Summary.png>)

**Pivot Summary**

![Pivot Summary](<Pivot Summary.png>)

### Step 4: Charts

- Column charts for Breach % by Vehicle, Breach % by City Type, and Breach % (Festival), with data labels and a common 0–100% axis. The Dashboard sheet is linked to the KPI_Summary tables, so the two always agree.

**Dashboard**

![Dashboard](Dashboard.png)

## Data Quality & Limitations

- **Missing City (1,200 orders):** the SLA target depends on city type, so these orders are excluded from the SLA denominator (44,384 SLA-eligible orders).
- **Missing Festival value (210 SLA-eligible orders):** shown separately as "Not recorded" in the Festival Table. All were delivered in 10–14 minutes (Within SLA).
- **Missing Weather/Traffic (594 SLA-eligible orders):** no Risk Level could be assigned. Shown separately as "Not recorded" in the Risk Level table.
- **Missing Multiple_deliveries (993 orders):** excluded from the Multiple Deliveries pivot, which covers 44,591 orders. The dataset has no data dictionary, so Multiple_deliveries is interpreted as the rider's concurrent delivery load (0 = lowest); this is an assumption.
- **Risk scores are assumption-based**, not derived from the data, and the data does not fully follow them. Cloudy (39%) and Fog (40%) orders breach SLA more often than Stormy (22%) or Sandstorms (23%), and High traffic (29%) breaches about as often as Medium (29%), while only Jam (46%) is clearly worse. Risk Levels are a general guide, not a precise predictor.
- **SLA targets are illustrative assumptions**, so breach % differences between city types partly reflect the targets, not only delivery performance. The City column in the source data is a city-type label (Metropolitan / Urban / Semi-Urban), not an individual city.
- **Small groups:** Small groups: Bicycle (63 orders) and Multiple_deliveries = 3 (361 orders) are too small to over-interpret. Semi-Urban (164 orders) has a reliable average but it is an anomaly and not a general trend.
- **Compatibility:** XLOOKUP and UNIQUE require Excel 2021 or Microsoft 365.

## Dataset

Source: Zomato Delivery Operations Analytics Dataset, Kaggle, by Saurabh Badole (45,584 rows, 20 columns).

## Tools Used

Microsoft Excel (XLOOKUP, PivotTables, Conditional Formatting, Column Charts, Structured Tables, Data Cleaning)

## Files

- `Zomato_Delivery_Operations_Analytics.xlsx`: full workbook (raw data, cleaned data, KPI summary, pivot tables, charts)
- `Zomato Dataset(RAW).png`
- `Zomato Dataset(Clean).png`
- `KPI Summary.png`
- `Pivot Summary.png`
- `Dashboard.png`

*Built by Gargi Barman | Aspiring Operations Analyst*
