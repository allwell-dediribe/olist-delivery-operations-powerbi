<p align="center">
  
  <img src="Docs/Images/banner.png" alt="Olist Delivery Operations Dashboard" width="100%">
</p>

# Olist Delivery Operations Analysis

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-264653)
![Power Query](https://img.shields.io/badge/Power_Query-2A9D8F)
![Domain](https://img.shields.io/badge/Domain-Supply_Chain-E76F51)

[Full Report](Docs/Olist_Delivery_Operations_Analysis.docx) | [Presentation](Docs/Olist_Delivery_Operations_Presentation.pptx) | [Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**End-to-end Power BI analysis of delivery reliability, regional freight cost, and seller performance across 99,441 e-commerce orders.**

This project covers the full analytics workflow: data sourcing, cleaning in Power Query, semantic modeling, DAX measures, a five-page interactive dashboard, findings, and recommendations. It was built for the TDI (The Data Immersed) Power BI Data Analysis Capstone, a multi-table project in the supply chain and logistics domain.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Results at a Glance](#2-results-at-a-glance)
3. [Business Questions](#3-business-questions)
4. [Dataset](#4-dataset)
5. [Repository Structure](#5-repository-structure)
6. [Tools and Technologies](#6-tools-and-technologies)
7. [Data Preparation and Quality Assurance](#7-data-preparation-and-quality-assurance)
8. [Data Model](#8-data-model)
9. [KPI and Measure Definitions](#9-kpi-and-measure-definitions)
10. [Dashboard](#10-dashboard)
11. [Analysis and Findings](#11-analysis-and-findings)
12. [Recommendations](#12-recommendations)
13. [Project Workflow](#13-project-workflow)
14. [Deliverables](#14-deliverables)
15. [How to Use This Repository](#15-how-to-use-this-repository)
16. [Skills Demonstrated](#16-skills-demonstrated)
17. [Author](#17-author)

---

## 1. Project Overview

Olist connects small sellers across Brazil to customers through online marketplaces. Its operations team needs to know where deliveries fail, what delivery costs customers, and which sellers need attention.

This project turns the public Olist order data into a decision tool for three stakeholders:

| Stakeholder | Decision supported |
|---|---|
| Fulfillment operations manager | Monitor overall delivery reliability and find the months to investigate |
| Logistics network planner | Prioritize regional carrier reviews and evaluate regional stocking options |
| Seller performance manager | Build a seller review queue and separate seller handover delays from carrier transit delays |

The capstone brief required at least three related tables, a main table with five or more columns, Power Query cleaning, DAX measures, interactive slicers, and drill-through pages. Dataset cleaning was a group activity. Data modeling, analysis, and the dashboard were completed individually.

---

## 2. Results at a Glance

| Metric | Value |
|---|---|
| Total orders | 99,441 |
| Orders judged for lateness (on time plus late) | 96,470 |
| Late orders | 6,534 |
| Late rate | 6.8% |
| Average lead time (purchase to delivery) | 12.5 days |
| Freight share of product price | 16.6% |
| Distinct customers | 96,096 |
| Sellers on the review list (25+ judged orders, 5+ extra late orders) | 72 |
| Extra late orders from flagged sellers | about 808 (12.4% of late orders) |

**Headline findings**

- **Late deliveries are rising.** The late rate moved from 1.1% in 2016 to 5.6% in 2017 and 7.7% in 2018. Jan to Aug 2017 ran near 3.6%, so the like-for-like rate roughly doubled while average lead time fell from 13.0 to 12.1 days.
- **Two spikes hit the network.** November 2017 reached about 12.5% after order volume rose 63% in one month. February and March 2018 reached 14.1% and 19.0% at normal volume and in every region.
- **The Northeast carries a disproportionate burden.** It places 9.4% of orders and receives about 18% of late orders, which is roughly 530 more late orders than the baseline implies.
- **Freight cost rises with distance.** Freight share runs from 13.8% in Sao Paulo to 28.5% in Roraima and grew each year from 14.9% to 17.0%.
- **The seller review list needed two rules.** A volume rule of 25 judged orders removed single-order sellers at 100% late. A materiality rule of 5 extra late orders cut 277 qualifying sellers to 72. These 72 sellers explain about 808 extra late orders, or 12.4% of all late orders. Seller performance is a secondary driver compared with Northeast lanes and the early 2018 network event.

---

## 3. Business Questions

1. Are orders arriving on time, and what does delivery cost?
2. Is the late rate improving, and which months need investigation?
3. Which customer states wait longest and pay the most freight relative to product price?
4. Which sellers are late more often than their own category peers, and who goes on the review list?
5. Why is a given seller late, and in which categories?

---

## 4. Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), a public dataset available on Kaggle. It holds real, anonymized order records from Olist marketplace sellers in Brazil.

**Period:** Orders placed 2016 to 2018, with full monthly volume through August 2018.

**Tables used in the workflow**

| Table | Rows | Description |
|---|---|---|
| Orders | 99,441 | One row per order with status and delivery timestamps |
| Order_Items | 112,650 | One row per item in an order, with seller, price, and freight |
| Customers | 99,441 | One row per order-specific customer ID, with unique customer ID and state |
| Sellers | 3,095 | One row per seller, with location |
| Products | 32,951 | One row per product, with category |
| Product category translation | 73 | Portuguese to English category names (71 source rows plus 2 added) |
| Brazil states lookup | 27 | State code, name, and region. Built for this project and verified against the official IBGE list |

**Tables excluded:** Reviews, Payments, and Geolocation. They do not support the research questions, and dropping Geolocation reduces model memory load.

---

## 5. Repository Structure

```text
olist-delivery-operations-powerbi/
│
├── README.md
├── LICENSE
│
├── Data/
│   ├── Raw/                          # Source CSV files as downloaded
│   │   ├── olist_orders_dataset.csv
│   │   ├── olist_order_items_dataset.csv
│   │   ├── olist_customers_dataset.csv
│   │   ├── olist_sellers_dataset.csv
│   │   ├── olist_products_dataset.csv
│   │   ├── product_category_name_translation.csv
│   │   └── brazil_states.csv
│   └── data_dictionary.md            # Column definitions and key fields
│
├── Power-Bi/
│   └── Olist_Delivery_Operations.pbix
│
├── Docs/
│   ├── data_cleaning_log.md          # Cleaning decisions and reconciliation checks
│   ├── data_model.md                 # Relationships, grain, and design notes
│   ├── measures.md                   # DAX measure names, logic, and purpose
│   ├── Olist_Store_Delivery_Operations_Analysis.docx
│   ├── Olist_Delivery_Operations_Presentation.pptx
│   └── Images/
│       ├── banner.png
│       ├── 01_overview.png
│       ├── 02_delivery_reliability.png
│       ├── 03_geography.png
│       ├── 04_seller_performance.png
│       ├── 05_seller_detail.png
│       ├── drillthrough_demo.gif
│       ├── data_model.png
│       ├── dax_measures.png
│       ├── power_query_queries.png
│       ├── power_query_date_flag.png
│       ├── reconciliation_checks.png
│       ├── finding_reliability.png
│       ├── finding_geography.png
│       └── finding_sellers.png
│
└── Findings/
    └── recommendations.md
```

---

## 6. Tools and Technologies

| Area | Tool |
|---|---|
| Data cleaning and transformation | Power Query (M) |
| Data modeling | Power BI semantic model |
| Calculations | DAX |
| Visualization | Power BI Desktop |
| Reporting | Microsoft Word |
| Presentation | Microsoft PowerPoint |
| Version control | Git and GitHub |

---

## 7. Data Preparation and Quality Assurance

The cleaning approach keeps every record and makes questionable data visible. Raw queries were kept apart from clean queries, which preserves the source data and leaves a reproducible trail. Nothing was deleted silently.

| Check | Result | Treatment |
|---|---|---|
| Row-count reconciliation | Orders 99,441, Order_Items 112,650, Customers 99,441, Sellers 3,095, Products 32,951 | Counts unchanged after cleaning |
| Order-item grain | order_id plus order_item_id gives 112,650 distinct keys | Supports item-level aggregation without duplicate keys |
| Orphan item links | Left Anti tests to Orders, Products, and Sellers returned zero rows | No unmatched item records |
| Orders with no items | 775 orders, mostly unavailable or canceled | Kept at order grain so total orders are not understated |
| Category translation | Two missing translations found. Lookup grew from 71 to 73 rows | Controlled lookup repair |
| Unknown category | 610 products (1.9%) linked to 1,603 item rows (1.4%) | Labeled Unknown. Kept in seller late rates and excluded from the category benchmark |
| Date-sequence anomalies | 680 carrier-before-approval rows, 20 customer-before-carrier rows, 14 carrier dates without approval, 1 customer date without carrier | Flagged with date_sequence_flag and retained. Measures apply explicit exclusion rules |
| Zero freight | 383 item rows across 339 orders | Retained and flagged. Zero freight is a valid value and may reflect free shipping |
| Missing delivery dates | 8 delivered-status orders | Excluded from the late-rate denominator because they cannot be judged |
| Totals reconciliation | Price R$13,591,643.70 and freight R$2,251,909.54 matched across Power Query, cleaned queries, and the source CSV | Key financial sums verified |
| State lookup | All customer and seller state codes matched. Four Brazilian states have no sellers | Seller coverage is not nationwide |

**Date anomaly detail**

- The 680 carrier dates earlier than approval range from -1 to -171 days and average about -1.9 days. Most sit between -1 and -4 days, and one extreme record looks like a data-entry error.
- The 20 customer-delivery dates earlier than carrier handover range from -1 to -16 days and average -3.85 days.
- Handling time excludes every row where date_sequence_flag is not OK. Transit time excludes only the 20 customer-before-carrier cases. Each time metric in the report states its population.

**Power Query screenshots**

![Raw and clean queries](Docs/Images/power_query_queries.png)

![Date sequence flag](Docs/Images/power_query_date_flag.png)

![Reconciliation checks](Docs/Images/reconciliation_checks.png)

---

## 8. Data Model

Orders is the order-level table and Order_Items is the item-level fact table, which stores price and freight at item grain. A Date table spans 1 January 2016 to 31 December 2018 (1,096 continuous dates) and links to order purchase date.

### Semantic model screenshot

![Semantic model](Docs/Images/data_model.png)

### Relationship diagram

```mermaid
erDiagram
    DATE ||--o{ ORDERS : "purchase date"
    CUSTOMERS ||--|| ORDERS : "customer_id"
    ORDERS ||--o{ ORDER_ITEMS : contains
    SELLERS ||--o{ ORDER_ITEMS : fulfills
    PRODUCTS ||--o{ ORDER_ITEMS : describes
```

| Table | Grain / role | Analytical use |
|---|---|---|
| Orders | One row per order | Order status, delivery labels, dates, lead time, date-quality flags |
| Order_Items | One purchased item within an order, supplied by a seller | Price, freight, and the order, seller, and product relationships |
| Customers | One row per order-specific customer_id | Unique customer ID, state, and region for geographic analysis |
| Sellers | One row per seller | Seller identity, state, and region |
| Products | One row per product | English product category for seller peer benchmarks |
| Date | One row per calendar date | Year and month slicing and time grouping |

The model holds five active relationships: Date to Orders, Orders to Order_Items, Sellers to Order_Items, and Products to Order_Items are one-to-many, and Customers to Orders is one-to-one. Full detail is in [Docs/data_model.md](Docs/data_model.md).

---

## 9. KPI and Measure Definitions

| KPI | Definition | Note |
|---|---|---|
| Late Rate | Late orders / (on-time orders + late orders) | Orders without a delivery date are excluded because they cannot be judged |
| Delivered Status Orders | On-time orders + late orders | Returns 96,470 judged deliveries, not the 96,478 Delivered statuses |
| Average Lead Time | Average purchase-to-delivery days for on-time and late orders | Measures delivery duration, not days early. Power Query check: 12.49 days |
| Freight Share of Price | Total freight / total price | A ratio of totals weights each item by value |
| Total Customers | Distinct count of customer_unique_id | Counts people, not order-specific IDs |
| Overall Late Rate | Late Rate with Date filters removed | Serves as the period baseline and still responds to Region |
| Late Rate vs Baseline | Selected Late Rate minus Overall Late Rate | Measured in percentage points |
| Seller Late Rate | Seller late orders / seller delivered orders | Counts distinct orders, since one order holds several item rows |
| Category Benchmark | Late rate across sellers in the same category, Unknown excluded | Gives a fair peer comparison |
| Seller Gap | Seller Late Rate minus Category Benchmark | Ranks sellers against peers and feeds Extra Late Orders |
| Meets Volume Rule | 1 when a seller has at least the Min. Orders value in judged orders, else 0 | Default is 25. Removes sellers whose late rates rest on small samples |
| Extra Late Orders | Seller Gap multiplied by judged orders, for sellers above benchmark who pass the volume rule | Gross excess lateness. Sellers below benchmark are not netted off |
| Extra Late Orders Total | Sum of Extra Late Orders across sellers | Correct total, since the Seller Gap total row reads zero by design |
| Review List Count | Number of sellers with 5 or more Extra Late Orders | Drives the review-list card |
| Flagged Extra Late Orders | Sum of Extra Late Orders for sellers on the review list | Shows how much excess lateness the list covers |
| Average Handling Time | Approval-to-carrier days where date_sequence_flag = OK | Isolates the seller dispatch stage from carrier transit |
| Days Early | Estimated delivery date minus actual delivery date | Negative values mark late orders. Shown in the Seller Detail table |

![DAX measures](Docs/Images/dax_measures.png)

Full measure documentation: [Docs/measures.md](Docs/measures.md)

---

## 10. Dashboard

The report holds five pages with a shared navigation panel, Year buttons, and a Region slicer.

| Page | Question answered | Visuals and controls |
|---|---|---|
| Overview | Are orders arriving on time, and what does delivery cost? | KPI cards, monthly orders and late-rate combo chart, late rate by region, Year and Region slicers |
| Delivery Reliability | Is the late rate improving, and which months need investigation? | Late rate, baseline, gap, and delivered-order cards, monthly line against baseline, months table |
| Geography | Which states wait longest and pay the most freight? | Freight-share treemap, lead time versus freight share scatter, KPI cards |
| Seller Performance | Which sellers are late more than their category peers? | Seller review table ranked by extra late orders, category late-rate chart, review-list card, Min. Orders control (default 25) |
| Seller Detail | Why is this seller late, and in which categories? | Drill-through by seller, benchmark gap, handling time, order-level table with handling and transit days, Status slicer |

### Overview

![Overview](Docs/Images/01_overview.png)

### Delivery Reliability

![Delivery Reliability](Docs/Images/02_delivery_reliability.png)

### Geography

![Geography](Docs/Images/03_geography.png)

### Seller Performance

![Seller Performance](Docs/Images/04_seller_performance.png)

### Seller Detail

![Seller Detail](Docs/Images/05_seller_detail.png)

### Drill-through demo

![Drill-through demo](Docs/Images/drillthrough_demo.gif)

---

## 11. Analysis and Findings

### 11.1 Delivery reliability

![Late rate by month](Docs/Images/finding_reliability.png)

**Answer: the late rate is getting worse.** It rose each year while average lead time fell.

| Measure | 2016 | 2017 | 2018 | All years |
|---|---|---|---|---|
| Total orders | 329 | 45,101 | 54,011 | 99,441 |
| Orders judged for lateness | 267 | 43,426 | 52,777 | 96,470 |
| Orders not judged | 62 (18.8%) | 1,675 (3.7%) | 1,234 (2.3%) | 2,971 (3.0%) |
| Late rate | 1.1% | 5.6% | 7.7% | 6.8% |
| Average lead time (days) | 19.7 | 13.0 | 12.1 | 12.5 |
| Average handling time (days) | 13.02 | 2.89 | 2.55 | 2.73 |
| Freight share of price | 14.9% | 16.0% | 17.0% | 16.6% |
| Distinct customers | 326 | 43,713 | 52,749 | 96,096 |

2016 holds 329 orders and reflects the launch period. 2018 holds eight full months, so the fair comparison is Jan to Aug 2018 against Jan to Aug 2017.

- **The deterioration is larger than the yearly figures show.** Jan to Aug 2017 ran near 3.6%, with monthly rates between about 3% and 6.6%. Jan to Aug 2018 ran at 7.7%. The 2017 full-year figure looks better than the like-for-like picture because the November 2017 peak sits inside it.
- **Orders arrive faster but miss the promise more often.** Lead time fell from 13.0 to 12.1 days and handling time from 2.89 to 2.55 days, yet the late rate rose from 5.6% to 7.7%. Promised delivery dates became tighter, or the slowest orders became slower.
- **Order completion improved.** The share of orders not delivered fell from 18.8% in 2016 to 3.7% in 2017 and 2.3% in 2018.

| Month | Orders | Late rate | Gap to 6.8% baseline | What happened |
|---|---|---|---|---|
| 2017-11 | 7.5K | about 12.5% | Above baseline | Orders rose 63% from 4.6K in October. Volume pressure drove the spike |
| 2018-02 | 6.7K | 14.1% | +7.35 points | Volume flat against January. Late rate more than doubled |
| 2018-03 | 7.2K | 19.0% | +12.19 points | Highest rate of any month with real volume. Seen in every region |
| 2018-06 | 6.2K | 1.2% | -5.61 points | Best month. The network delivers well when conditions allow |

November 2017 followed a volume surge. February and March 2018 did not: orders held between 6.7K and 7.2K, in line with the 7.3K of January 2018. The March 2018 peak appears in the Central-West, North, Northeast, South, and Southeast views, which points to a network-wide cause such as carrier performance, not one region. September 2016 shows +93% against baseline on fewer than five orders and stays out of any month ranking.

### 11.2 Geography and freight

![Regional late rate and freight share](Docs/Images/finding_geography.png)

**Answer: wait time and freight cost rise with distance from the Southeast.** The Northeast is the weakest region on reliability and the second most expensive on freight.

| Customer region | Orders | Share of orders | Late rate | Lead time (days) | Freight share | Share of late orders |
|---|---|---|---|---|---|---|
| Southeast | 68,266 | 68.7% | 6.1% | 10.7 | 15.1% | about 62% |
| South | 14,148 | 14.2% | 5.9% | 14.0 | 17.6% | about 12% |
| Northeast | 9,394 | 9.4% | 12.7% | 19.9 | 21.7% | about 18% |
| Central-West | 5,782 | 5.8% | 6.5% | 15.0 | 17.5% | about 6% |
| North | 1,851 | 1.9% | 8.6% | 22.5 | 22.7% | about 2% |

- **Northeast.** Its 12.7% late rate is about double the Southeast and South. Against the 6.8% baseline it produces roughly 530 extra late orders (9,044 judged orders times 5.9 points).
- **North.** It waits longest at 22.5 days but misses the promise less often (8.6%) than the Northeast (12.7% at 19.9 days). A long wait does not mean a missed promise, so promised dates look more realistic for the North.
- **Freight by state.** The highest shares are Roraima 28.5%, Maranhao 26.3%, Rondonia 24.7%, Amazonas 24.5%, and Piaui 24.4%. The lowest are Sao Paulo 13.8%, Mato Grosso do Sul 16.4%, and Distrito Federal 16.7%.
- **Roraima is a validation target, not a proven failure.** It combines 29.3 days of lead time and a 28.5% freight share on only 46 orders. The 2016 state shares, such as Roraima at 82.3%, rest on very few orders and carry no weight.
- **Distance and cost move together.** In the state scatter, lead time and freight share rise together, and Sao Paulo, the largest bubble, sits at the low end of both.
- **Freight burden grows each year.** Freight share moved from 14.9% to 16.0% to 17.0%.

### 11.3 Seller performance

![Seller review table and categories](Docs/Images/finding_sellers.png)

**Answer: the review list flags 72 sellers, and they explain about 12% of late orders.** A seller qualifies with at least 25 judged orders and at least 5 extra late orders above its category benchmark. Extra late orders equal judged orders multiplied by the seller gap.

- **The volume rule removes single-order noise.** The first version of the list ranked single-order sellers at 100% late at the top, with seller gaps of 90% to 97%. Sellers above benchmark fall as the minimum rises: 667 at 5 orders, 501 at 10, 372 at 15, 316 at 20, and 277 at 25. The count keeps falling, so 25 is a judgment call. It puts at least 25 orders behind every rate.
- **The materiality rule keeps the sellers worth a call.** Requiring 5 or more extra late orders cuts the 277 sellers to 72. The 72 explain about 808 of the 1,185 extra late orders at a minimum of 25 orders. The 205 sellers dropped average under 2 extra late orders each.
- **Seller lateness is a secondary driver.** The 1,185 extra late orders equal 18.1% of the 6,534 late orders. The 72 flagged sellers account for 12.4%, and the top 10 sellers account for 291, which is 36% of the flagged total. At a minimum of 5 orders the total rises to 1,571 (24.0%), but the added 386 come from small samples.
- **Two kinds of seller lead the list.** Large sellers such as 4a3ca931 matter through volume. Mid-size sellers such as 06a2c3af and 88460e8e show the largest gaps and need a cause review first.

| Seller (first 8 characters) | Judged orders | Extra late orders | Gap to peers |
| --------------------------- | ------------- | ----------------- | ------------ |
| 4a3ca931                    | 1,772         | about 46          | about 2.6 points |
| 06a2c3af                    | 389           | about 45          | about 11.6 points |
| 4869f7a5                    | 1,124         | about 39          | about 3.5 points |
| 88460e8e                    | 246           | about 26          | about 10.6 points |
| 7d13fca1                    | 558           | about 26          | about 4.7 points |

- **Extra late orders are a gross figure.** They count sellers above benchmark and do not net off sellers below it. The Seller Gap total row reads zero by design, so use Extra Late Orders Total for totals.
- **Sensitivity.** The review list holds 72 sellers at 5 extra late orders.
- **Northeast-based sellers drive long-haul lateness.** In the Overview late rate by seller region, Northeast-based sellers rose from 5.1% in 2017 to 9.8% in 2018, the largest increase. They post the highest late rate for Central-West, North, South, and Southeast customers (9.9%, 11.1%, 11.4%, and 6.8%) and the lowest for Northeast customers (9.2%).
- **Local fulfillment performs best.** Where own-region sellers appear, they post the lowest late rate in three of four views: Central-West 2.4%, South 3.6%, and Northeast 9.2%.

| Category | All years | 2017 | 2018 |
|---|---|---|---|
| audio | 11.8% | 11.3% | 12.3% |
| furniture_mattress_and_upholstery | 13.5% | Outside top 10 | 21.1% |
| home_comfort_2 | 12.5% | Outside top 10 | 28.6% |
| fashion_underwear_beach | 9.4% | Outside top 10 | 18.9% |
| home_confort | 9.4% | 8.9% | 10.3% |

---

## 12. Recommendations

| Priority | Action | Evidence | Success measure |
|---|---|---|---|
| 1. Immediate | Run a Northeast lane review. Compare promised and actual dates by carrier and seller region for Northeast-bound orders, then reroute or reset promise dates | 12.7% late rate, about 18% of late orders from 9.4% of orders | Northeast late rate moving toward the 6.8% baseline |
| 2. Immediate | Treat February and March 2018 as a network event. Split late orders into handling and transit days, week by week | 14.1% and 19.0% late at flat volume, in all regions | Named root cause and a guard against repeat |
| 3. Immediate | Work the seller review list in order of extra late orders. Start with the 10 sellers behind 291 extra late orders, and review mid-size sellers with large gaps first, such as 06a2c3af and 88460e8e. Add a handling versus transit split for each | 72 sellers pass 25 judged orders and 5 extra late orders. They explain about 808 extra late orders, 12.4% of all late orders | Extra late orders from the flagged list falling each quarter, with a named cause for each top 10 seller |
| 4. Immediate | Recalibrate promised delivery dates by region | Lead time fell from 13.0 to 12.1 days while late rate rose from 5.6% to 7.7% | Late rate falls with lead time unchanged |
| 5. Near term | Build a November peak plan with added carrier capacity and promise buffers when weekly orders pass a set multiple of trend | November 2017 volume up 63%, late rate near 12.5% | Peak-month late rate within 2 points of baseline |
| 6. Near term | Pilot a freight policy for North and Northeast customers, such as shipping thresholds or nearer fulfillment. Validate Roraima route and carrier data first | Freight is 21.7% to 22.7% of price against 15.1% in the Southeast and rising each year | Freight share and order volume in pilot states |
| 7. Near term | Review packaging and carrier choice for audio, furniture_mattress_and_upholstery, home_comfort_2, and fashion_underwear_beach | Repeated high late rates, worse in 2018 | Category late rate against benchmark |
| 8. Near term | Tighten data governance. Add a missing-delivery-date KPI, show order counts beside every rate, flag low-volume states and sellers, and validate the date anomalies at source | Rates on small samples swing widely, and flagged dates distort stage durations | Share of ranked entities meeting the sample rule |
| 9. Medium term | Set a formal delivery SLA separate from the historical baseline and extend freight analysis with carrier, service level, route, and basket value | The 6.8% baseline shows typical performance, not acceptable service | SLA attainment and period-over-period improvement |

---

## 13. Project Workflow

| Phase | Activity |
|---|---|
| 1. Business understanding | Defined stakeholders, decisions, and research questions |
| 2. Data sourcing | Selected the Olist multi-table dataset and scoped seven source tables |
| 3. Data inspection | Profiled row counts, keys, grain, and relationships |
| 4. Data cleaning | Repaired lookups, flagged date anomalies, and reconciled totals in Power Query |
| 5. Semantic modeling | Built the Date table and five active relationships |
| 6. DAX measures | Created KPI, baseline, benchmark, handling-time, and extra-late-order measures, with a volume rule and a materiality rule for the seller list |
| 7. Dashboarding | Designed five pages with slicers, drill-through, and navigation |
| 8. Analysis | Investigated reliability, geography, freight, and seller behavior |
| 9. Communication | Wrote the report and built the stakeholder presentation |

---

## 14. Deliverables

| Deliverable | Link |
|---|---|
| Power BI report | [Olist_Delivery_Operations.pbix](Power-Bi/Olist_Delivery_Operations.pbix) |
| Written report | [Olist_Store_Delivery_Operations_Analysis.docx](Docs/Olist_Store_Delivery_Operations_Analysis.docx) |
| Presentation | [Olist_Delivery_Operations_Presentation.pptx](Docs/Olist_Delivery_Operations_Presentation.pptx) |
| Cleaning log | [Docs/data_cleaning_log.md](Docs/data_cleaning_log.md) |
| Measure documentation | [Docs/measures.md](Docs/measures.md) |
| Data dictionary | [Data/data_dictionary.md](Data/data_dictionary.md) |

---

## 15. How to Use This Repository

1. Clone the repository: `git clone https://github.com/allwell-dediribe/olist-delivery-operations-powerbi.git`
2. Open `Power-Bi/Olist_Delivery_Operations.pbix` in Power BI Desktop.
3. If Power BI asks for the data location, open Transform data, then Data source settings, and point each query to the matching file in `Data/Raw/`.
4. Select Refresh to reload the model.
5. Use the navigation panel to move between pages. Select a seller on Seller Performance and use drill-through to open Seller Detail.

---

## 16. Skills Demonstrated

- Business problem framing and stakeholder-driven dashboard design
- Data profiling, quality checks, and reconciliation in Power Query
- Semantic modeling with grain-aware fact tables, one-to-many and one-to-one relationships, and a marked Date table
- DAX measures for rates, baselines, peer benchmarks, and stage durations
- Interactive reporting with slicers, drill-through, and navigation
- Supply chain and logistics analysis: delivery performance, freight cost, and seller performance
- Written and visual communication of findings to operations stakeholders
- Sample-size controls for ranked lists: a volume rule, a materiality rule, and a sensitivity test

---

## 17. Author

**Allwell Dediribe**
Data analyst focused on operations and supply chain analytics.

- LinkedIn: [Allwell Dediribe](https://www.linkedin.com/in/allwell-dediribe-932439322)
- GitHub: [allwell-dediribe](https://github.com/allwell-dediribe)
- Email: dediribeallwell@gmail.com

---

*Dataset credit: Olist, Brazilian E-Commerce Public Dataset. Data is used for educational and portfolio purposes.*
