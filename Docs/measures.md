# DAX Measures

Documentation for every measure in the Olist delivery operations report. All measures live in the **All Measures** table. A measure recalculates whenever a slicer or visual changes the filter context, which a calculated column would not.

---

## 1. Measure Reference

| Measure | Purpose | Result (all data) |
|---|---|---|
| Total Price | Sum of item price | R$ 13,591,643.70 |
| Total Freight | Sum of freight value | R$ 2,251,909.54 |
| Total Orders | Count of all orders | 99,441 |
| On Time Orders | Orders labeled On Time | 89,936 |
| Late Orders | Orders labeled Late | 6,534 |
| Delivered Status Orders | On Time plus Late | 96,470 |
| Late Rate | Late Orders / Delivered Status Orders | 6.8% |
| Freight Share of Price | Total Freight / Total Price | 16.6% |
| Average Lead Time | Average purchase-to-delivery days of judged orders | 12.5 days |
| Total Customers | Distinct customer_unique_id | 96,096 |
| Overall Late Rate | Late Rate with Date filters removed (baseline) | 6.8% |
| Late Rate vs Baseline | Selected Late Rate minus baseline | Percentage points |
| Seller Late Rate | Late Rate calculated for each seller | Per seller |
| Category Benchmark Late Rate | Late rate across sellers in the same categories, Unknown excluded | Per category |
| Seller Gap | Seller Late Rate minus Category Benchmark | Percentage points |
| Review Flag | 1 when a seller meets the minimum orders and gap rules | 0 or 1 |
| Sellers on Review List | Count of sellers with a flag of 1 | 77 |
| Minimum Orders Value | Reads the Min. Orders control and feeds N | Slicer value |
| Average Handling Time | Average approval-to-carrier days with valid dates | 2.73 days |

---

## 2. Base Measures

### Total Price

```dax
Total Price = SUM ( Order_Items_Cleaned[price] )
```

Formatted as currency with two decimals in Brazilian real. Result 13,591,643.70, which matches Power Query and Excel.

### Total Freight

```dax
Total Freight = SUM ( Order_Items_Cleaned[freight_value] )
```

Formatted as currency with two decimals in Brazilian real. Result 2,251,909.54, which matches Power Query and Excel.

### Total Orders

```dax
Total Orders = COUNT ( Orders_Cleaned[order_id] )
```

Counts the rows of Orders_Cleaned, where one row is one order. Result 99,441.

**Why Orders and not Order_Items:** Orders_Cleaned holds every order, including the 775 with no items. Counting Order_Items_Cleaned would return 112,650 rows or 98,666 distinct orders, so those orders would disappear. Late rate needs orders in both its numerator and denominator.

### On Time Orders

```dax
On Time Orders =
CALCULATE (
    COUNTROWS ( Orders_Cleaned ),
    Orders_Cleaned[delivery_label] = "On Time"
)
```

CALCULATE adds the filter delivery_label = On Time on top of the existing filter context. Result 89,936. A base measure reused by later ratios.

### Late Orders

```dax
Late Orders =
CALCULATE (
    COUNTROWS ( Orders_Cleaned ),
    Orders_Cleaned[delivery_label] = "Late"
)
```

Result 6,534, which matches the cleaning stage and the days_early cross-check.

### Delivered Status Orders

```dax
Delivered Status Orders = [On Time Orders] + [Late Orders]
```

Result 96,470. An order with no delivery date cannot be judged on time or late, so the measure builds from the two label measures and not from the Delivered status.

---

## 3. Rate and Ratio Measures

### Late Rate

```dax
Late Rate = DIVIDE ( [Late Orders], [Delivered Status Orders] )
```

DIVIDE avoids errors on a zero denominator. The denominator is Delivered Status Orders because only orders with a delivery date can be judged. Result 6.8%.

### Freight Share of Price

```dax
Freight Share of Price = DIVIDE ( [Total Freight], [Total Price] )
```

Formatted as a percentage with one decimal. Result 16.6%, which matches 2,251,909.54 divided by 13,591,643.70.

**Why a ratio of totals:** an average of freight divided by price on each item would give a cheap item with high freight the same weight as an expensive one.

### Average Lead Time

```dax
Average Lead Time =
CALCULATE (
    AVERAGE ( Orders_Cleaned[lead_time_days] ),
    Orders_Cleaned[delivery_label] IN { "On Time", "Late" }
)
```

Averages days from purchase to delivery over orders labeled On Time or Late. The label filter keeps only real deliveries, because lead_time_days holds a value for 6 canceled orders with a delivery date. Result 12.5 days, which matches the Power Query average of 12.49.

**Note:** lead time measures how long delivery takes. It does not measure days early. Days early is a separate column, days_early.

### Total Customers

```dax
Total Customers = DISTINCTCOUNT ( Customers_Cleaned[customer_unique_id] )
```

customer_id is created per order, so only customer_unique_id counts real people. Result 96,096. The total is lower than the sum of the years because a customer who bought in two years counts once.

---

## 4. Baseline Measures

### Overall Late Rate

```dax
Overall Late Rate =
CALCULATE (
    [Late Rate],
    REMOVEFILTERS ( 'Date Table' )
)
```

Removes every filter on the Date table, so the baseline is the whole-period late rate for the selected region. It ignores the Year slicer and any date axis. Result 6.8%, and the same value with 2017 selected.

**Why:** question 1 asks which months need investigation. Each month is compared with one fixed standard, so a year-long problem shows up as months above the baseline.

**Limit:** the baseline follows the Region slicer.

### Late Rate vs Baseline

```dax
Late Rate vs Baseline =
VAR SelectedRate = [Late Rate]
VAR BaselineRate = [Overall Late Rate]
RETURN
    IF (
        ISBLANK ( SelectedRate ),
        BLANK (),
        SelectedRate - BaselineRate
    )
```

Subtracts the baseline from the selected rate and returns blank when Late Rate is blank. Variables calculate each piece once, and the blank guard stops empty months from showing the baseline as a negative gap.

**Unit:** percentage points.
**Check:** January 2017 has a Late Rate of 2.9%, so the gap against the 6.8% baseline is -3.84.

---

## 5. Seller Measures

These measures drive the Seller Performance and Seller Detail pages.

### Seller Late Rate

The same Late Rate measure, calculated for each seller. Late orders divided by delivered orders for that seller. Count distinct orders, not item rows. An order with items from two sellers or categories counts for each.

```dax
VAR SellerRate = [Late Rate]
```

### Category Benchmark Late Rate

Late orders divided by delivered orders across all sellers in the same category. The category group is the one in the filter context. Unknown is excluded because it mixes unrelated products.

```dax
Category Benchmark Late Rate = 
VAR SellerCategories =
CALCULATETABLE (
VALUES ( Products_Cleaned[product_category_name_english] ),
CROSSFILTER ( Order_Items_Cleaned[product_id], Products_Cleaned[product_id], BOTH )
)
VAR KnownCategories =
FILTER ( SellerCategories, Products_Cleaned[product_category_name_english] <> "Unknown" )
RETURN
CALCULATE ( [Late Rate], REMOVEFILTERS ( Sellers_Cleaned ), KnownCategories )
```

### Seller Gap

Seller Late Rate minus Category Benchmark Late Rate, in percentage points. A positive gap means the seller is late more often than peers.

```dax
Seller Gap = 
VAR SellerRate = [Late Rate]
VAR Benchmark = [Category Benchmark Late Rate]
RETURN
IF ( ISBLANK ( SellerRate ) || ISBLANK ( Benchmark ), BLANK (), SellerRate - Benchmark )
```

### Review Flag

Returns 1 when the seller has at least N delivered orders and a gap above the margin. N is the minimum order count and the margin is the gap trigger.

```dax
Review Flag = 
VAR MinOrders = 30
VAR Margin = 0.05
RETURN
IF ( [Delivered Status Orders] >= MinOrders && [Seller Gap] > Margin, 1, 0 )
```

N = 30, margin = 0.05 percentage points 

### Sellers on Review List

Counts the sellers with a Review Flag of 1. Result 77 with all years and no minimum order filter.

```dax
Sellers on Review List = 
SUMX ( VALUES ( Sellers_Cleaned[seller_id] ), [Review Flag] )
```

### Minimum Orders Value

Reads the Min. Orders control and feeds N into the Review Flag.

```dax
Minimum Orders Value = SELECTEDVALUE('Minimum Orders'[Minimum Orders], 30)
```

### Average Handling Time

Average days from approval to carrier handover, for orders where date_sequence_flag is OK. Result 2.73 days.

```dax
Average Handling Time = 
CALCULATE (
AVERAGE ( Orders_Cleaned[handling_time_days] ),
Orders_Cleaned[delivery_label] IN { "On Time", "Late" }
)
```

## Seller review list measures

The review list uses two rules. The volume rule keeps sellers with at least the Min. Orders value in judged orders. The default is 25. The materiality rule keeps sellers with 5 or more extra late orders.

### Min Orders Selected

Reads the Min. Orders slicer and falls back to 25 when nothing is selected.

```dax
Min Orders Selected =
SELECTEDVALUE ( 'Min Orders'[Min Orders], 25 )
```

### Meets Volume Rule

Returns 1 when a seller has enough judged orders for its late rate to carry meaning.

```dax
Meets Volume Rule =
IF ( [Delivered Status Orders] >= [Min Orders Selected], 1, 0 )
```

### Extra Late Orders

Seller Gap multiplied by judged orders, for sellers above their category benchmark who pass the volume rule. It measures excess lateness against peers.

```dax
Extra Late Orders =
VAR Gap = [Seller Gap]
RETURN
IF ( [Meets Volume Rule] = 1 && Gap > 0, Gap * [Delivered Status Orders] )
```

### Extra Late Orders Total

Sum of Extra Late Orders across sellers. Use it on cards and total rows, since the Seller Gap total reads zero by design.

```dax
Extra Late Orders Total =
SUMX ( VALUES ( Sellers[seller_id] ), [Extra Late Orders] )
```

### Review List Count

Number of sellers with 5 or more extra late orders.

```dax
Review List Count =
SUMX ( VALUES ( Sellers[seller_id] ), IF ( [Extra Late Orders] >= 5, 1, 0 ) )
```

### Flagged Extra Late Orders

Sum of Extra Late Orders for sellers on the review list.

```dax
Flagged Extra Late Orders =
SUMX ( VALUES ( Sellers[seller_id] ), IF ( [Extra Late Orders] >= 5, [Extra Late Orders], 0 ) )
```

At a minimum of 25 orders the value is about 808, which is 12.4% of the 6,534 late orders. All qualifying sellers together hold 1,185.

### Notes

- Extra Late Orders is a gross figure. Sellers below benchmark are not netted off.
- The materiality value of 5 is a judgment call. Counts at 3 and 10 are in the README sensitivity note.
---

## 6. Measures by Report Page

| Page | Question | Measures used |
|---|---|---|
| Overview | Are orders arriving on time, and what does delivery cost? | Total Orders, Late Rate, Average Lead Time, Freight Share of Price, Total Customers |
| Delivery Reliability | Is the late rate improving, and which months need investigation? | Late Rate, Overall Late Rate, Late Rate vs Baseline, Delivered Status Orders |
| Geography | Which customer states wait longest and pay the most freight relative to price? | Freight Share of Price, Average Lead Time, Late Rate, Total Orders (bubble size) |
| Seller Performance | Which sellers are late more often than peers in their categories? | Seller Late Rate, Category Benchmark Late Rate, Seller Gap, Review Flag, Sellers on Review List, Minimum Orders Value, Average Handling Time |
| Seller Detail | Why is this seller late, and in which categories? | Delivered Status Orders, Late Rate, Category Benchmark Late Rate, Seller Gap, Average Handling Time |

The Seller Detail table also uses these columns from Orders_Cleaned: order_id, days_early, delivery_label, handling_time_days, and transit_days. It uses the product category from Products_Cleaned.

---

## 7. Measure Validation

| Check | Result |
|---|---|
| Total Price and Total Freight against Power Query and Excel | Match |
| Year slicer test (2016, 2017, 2018) | Both totals change with each year and the three values add up to the whole |
| Total Orders against the Orders row count | 99,441 on both |
| On Time Orders and Late Orders against the cleaning stage | 89,936 and 6,534 |
| Delivered Status Orders | 89,936 plus 6,534 equals 96,470 |
| Average Lead Time against Power Query | 12.5 days against 12.49 |
| Overall Late Rate | Stays fixed at 6.8% on every Year Month row and with 2017 selected |

---

## 8. Related Documents

- [Data cleaning log](data_cleaning_log.md) for how lead_time_days, days_early, delivery_label, date_sequence_flag, handling_time_days, and transit_days were built
- [Data model](data_model.md)
