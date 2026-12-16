# Recommendations

Actions for Olist operations, ranked by impact and urgency. Each recommendation links to the finding behind it and names a success measure you can track in the Power BI report.

**Back to:** [Project README](../README.md) | [Data model](../docs/data_model.md) | [Measures](../docs/measures.md)

---

## 1. Situation Summary

| Finding | Evidence |
|---|---|
| Late deliveries are rising | Late rate: 1.1% (2016), 5.6% (2017), 7.7% (2018). Jan to Aug 2017 ran near 3.6%, so the like-for-like rate roughly doubled |
| Orders arrive faster but miss promised dates more often | Average lead time fell from 13.0 to 12.1 days while the late rate rose from 5.6% to 7.7% |
| Two spikes hit the network | Nov 2017 at about 12.5% after volume rose 63%. Feb and Mar 2018 at 14.1% and 19.0% on flat volume, in every region |
| The Northeast carries the largest excess | 9.4% of orders, about 18% of late orders, 12.7% late rate, and about 530 extra late orders against the 6.8% baseline |
| Freight cost grows with distance and over time | Freight share runs from 13.8% in Sao Paulo to 28.5% in Roraima and rose from 14.9% to 17.0% between 2016 and 2018 |
| The seller review list is not ready for action | 77 flagged sellers, with single-order sellers at 100% late at the top of the ranking |
| Northeast-based sellers slipped most | Late rate rose from 5.1% in 2017 to 9.8% in 2018, and they post the highest late rate for customers outside the Northeast |

Detail for each finding sits in the [README](../README.md#11-analysis-and-findings).

---

## 2. Recommendations at a Glance

| # | Recommendation | Horizon | Primary stakeholder |
|---|---|---|---|
| 1 | Run a Northeast lane review | Immediate | Logistics network planner |
| 2 | Investigate Feb and Mar 2018 as a network event | Immediate | Fulfillment operations manager |
| 3 | Rebuild the seller review list | Immediate | Seller performance manager |
| 4 | Recalibrate promised delivery dates by region | Immediate | Fulfillment operations manager |
| 5 | Build a November peak plan | Near term | Fulfillment operations manager |
| 6 | Pilot a freight policy for North and Northeast customers | Near term | Logistics network planner |
| 7 | Review packaging and carrier choice for four categories | Near term | Seller performance manager |
| 8 | Tighten data governance in the report | Near term | Analytics owner |
| 9 | Set a formal delivery SLA and extend the freight analysis | Medium term | Fulfillment operations manager |

---

## 3. Immediate Actions

### 1. Run a Northeast lane review

**Action.** Compare promised and actual delivery dates by carrier and seller region for Northeast-bound orders. Then reroute the weakest lanes or reset promise dates for them.

**Why.**
- The Northeast has a 12.7% late rate against 6.1% in the Southeast and 5.9% in the South.
- It places 9.4% of orders and receives about 18% of late orders.
- Flagged sellers are spread evenly across regions (8 to 11 per 10,000 orders), so the cause sits in the lanes, not in a group of weak sellers.
- Northeast-based sellers post the highest late rate for customers in Central-West, North, South, and Southeast, and the lowest for Northeast customers (9.2%). Long-haul lanes out of the Northeast carry the problem.

**Size of the prize.** Bringing the Northeast to the 6.8% baseline removes about 530 late orders and lowers the overall late rate from 6.8% to about 6.2%.

**Success measure.** Northeast late rate moving toward the 6.8% baseline.

**First step.** Filter the report to Northeast customers and split the late orders by seller region, then by handling and transit days.

### 2. Investigate February and March 2018 as a network event

**Action.** Split late orders into handling days and transit days, week by week, for February and March 2018. Name the cause and add a safeguard against a repeat.

**Why.**
- Late rate hit 14.1% in February and 19.0% in March, the highest of any month with real volume.
- Orders stayed between 6.7K and 7.2K, in line with the 7.3K of January 2018, so volume does not explain the spike.
- The March peak appears in the Central-West, North, Northeast, South, and Southeast views, which points to a cause shared across the network, such as carrier performance.
- June 2018 ran at 1.2%, so the network delivers well when conditions allow.

**Size of the prize.** The two months produced more than 1,300 late orders above the baseline.

**Success measure.** A named root cause and an early-warning rule, such as a weekly late-rate alert above a set gap to baseline.

### 3. Work the seller review list in order of extra late orders

The review list holds 72 sellers with at least 25 judged orders and at least 5 extra late orders. They explain about 808 extra late orders, which is 12.4% of all late orders. The top 10 sellers account for 291.

| Seller ID | Judged orders | Extra late orders | Gap to peers |
| --------- | ------------- | ----------------- | ------------ |
| 4a3ca9315b744ce9f8e9374361493884 | 1,772 | about 46 | about 2.6 points |
| 06a2c3af7b3aee5d69171b0e14f0ee87 | 389 | about 45 | about 11.6 points |
| 4869f7a5dfa277a7dca6462dcf3b52b2 | 1,124 | about 39 | about 3.5 points |
| 88460e8ebdecbfecb5f9601833981930 | 246 | about 26 | about 10.6 points |
| 7d13fca15225358621be4086e1eb0964 | 558 | about 26 | about 4.7 points |

Start with the mid-size sellers with large gaps, then add a handling versus transit split for each seller. 

**Success measure.** Extra late orders from the flagged list fall each quarter, with a named cause for each top 10 seller.

### 4. Recalibrate promised delivery dates by region

**Action.** Compare the promised delivery window with the actual delivery time for each customer region. Reset estimates where the window is tighter than the lanes allow.

**Why.**
- Lead time fell from 13.0 to 12.1 days and handling time from 2.89 to 2.55 days, yet the late rate rose from 5.6% to 7.7%. Promised dates tightened, or the slowest orders slowed down.
- The North waits longest (22.5 days) but misses promises less often (8.6%) than the Northeast (12.7% at 19.9 days). A long wait does not cause a missed promise, so estimates matter as much as speed.

**Success measure.** Late rate falls while average lead time stays flat.

---

## 4. Near-Term Actions

### 5. Build a November peak plan

**Action.** Add carrier capacity and promise buffers when weekly orders pass a set multiple of trend. Agree the trigger before the season starts.

**Why.** November 2017 orders rose 63% in one month, from 4.6K to 7.5K, and the late rate reached about 12.5%. That is about 400 late orders above the baseline.

**Success measure.** Peak-month late rate within 2 points of the baseline.

### 6. Pilot a freight policy for North and Northeast customers

**Action.** Test shipping thresholds or nearer fulfillment for North and Northeast customers. Validate route and carrier data for Roraima before acting on it.

**Why.**
- Freight is 22.7% of price in the North and 21.7% in the Northeast, against 15.1% in the Southeast.
- Freight share rose every year, from 14.9% to 16.0% to 17.0%.
- Roraima combines a 28.5% freight share and 29.3 days of lead time on only 46 orders. It is a validation target, not a proven failure.

**Success measure.** Freight share and order volume in the pilot states against comparison states.

### 7. Review packaging and carrier choice for four categories

**Action.** Review packaging, carrier choice, and seller handling for audio, furniture_mattress_and_upholstery, home_comfort_2, and fashion_underwear_beach.

**Why.** Audio stays high in every year (11.8% overall). The other three worsened sharply in 2018: 21.1% for furniture_mattress_and_upholstery, 28.6% for home_comfort_2, and 18.9% for fashion_underwear_beach.

**Success measure.** Category late rate against the category benchmark.

### 8. Tighten data governance in the report

**Action.**
- Add a KPI for delivered orders with a missing delivery date (8 orders).
- Show order counts beside every rate.
- Flag low-volume states and sellers.
- Validate the 680 carrier-before-approval and 20 customer-before-carrier date anomalies at the source.

**Why.** Rates on small samples swing widely, as the 2016 state shares and the single-order sellers show. Flagged dates distort stage durations.

**Success measure.** Share of ranked entities that meet the sample rule, and the resolution rate of date anomalies.

---

## 5. Medium-Term Action

### 9. Set a formal delivery SLA and extend the freight analysis

**Action.** Define a delivery service level separate from the historical baseline. Extend the freight analysis with carrier, service level, route, and basket value.

**Why.** The 6.8% baseline shows typical performance, not acceptable service. A target needs a business decision, and a freight analysis needs the route data the current dataset does not hold.

**Success measure.** SLA attainment and period-over-period improvement.

---

## 6. Metrics to Track

| Metric | Report page | Measure | Today |
|---|---|---|---|
| Late rate | Overview | Late Rate | 6.8% |
| Late rate vs baseline by month | Delivery Reliability | Late Rate vs Baseline | Feb 2018 +7.35 points, Mar 2018 +12.19 points |
| Northeast late rate | Overview with Region set to Northeast | Late Rate | 12.7% |
| Average lead time | Overview | Average Lead Time | 12.5 days |
| Freight share of price | Geography | Freight Share of Price | 16.6% |
| Sellers on the review list | Seller Performance | Sellers on Review List | 77 (before a minimum order rule) |
| Average handling time | Seller Performance | Average Handling Time | 2.73 days |

Definitions for each measure are in [docs/measures.md](../docs/measures.md).
