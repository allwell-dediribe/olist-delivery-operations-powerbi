# Data Cleaning Log

Every cleaning decision for the Olist delivery operations project, in the order a reviewer would check it. All transformations were built in Power Query so they refresh with the data.

**Source:** Olist Brazilian E-Commerce Public Dataset, orders placed 2016 to 2018.

**Principles**

- Keep every record and flag questionable data. Removing rows changes order totals.
- Leave raw queries untouched and clean in duplicate queries.
- Reconcile row counts and value totals after cleaning, in two tools.
- Read the row count after the last step of every query.

---

## 1. Scope and Query Organization

| Step | Decision | Reason |
|---|---|---|
| Tables loaded | Orders, Order_Items, Customers, Sellers, Products, Product_Category_Name_Translation | These six tables support the three research questions |
| Tables excluded | Reviews, payments, geolocation | No question uses review scores, payment types, or coordinates. The geolocation file is large and adds memory load on an 8 GB machine |
| Query design | One duplicate query per table for cleaning | Raw queries stay untouched |
| Query groups | Raw data, Clean data, Data tests | Separates source, output, and checks |
| Load settings | Load turned off for raw queries, test queries, translation, the missing-categories table, and brazil_states | Queries that only feed or check the clean queries add memory load. The model loads six tables |
| Auto date/time | Turned off for the current file and new files | It creates a hidden date table for every date column, and the model uses one Date table built in Power Query |

---

## 2. Table Profiling

| Table | Rows | Keys and distinct values | Blanks |
|---|---|---|---|
| Customers | 99,441 | customer_id 99,441 distinct. customer_unique_id 96,096 distinct | None |
| Orders | 99,441 | order_id 99,441 distinct | order_approved_at 160. order_delivered_carrier_date 1,783. order_delivered_customer_date 2,965. None in purchase or estimated delivery columns |
| Order_Items | 112,650 | order_id 98,666 distinct. order_item_id 21 distinct | None in price or freight_value |
| Sellers | 3,095 | seller_id 3,095 distinct | None |
| Products | 32,951 | product_id 32,951 distinct | product_category_name, product_name_lenght, and product_photos_qty 610 each. Weight and the three dimension columns 2 each |
| Product translation | 71 | One row per Portuguese category | None |

The source file spells product_name_lenght and product_description_lenght with this misspelling, and the names appear here as they do in the source.

After the left join of products to the translation table, product_category_name_english held 623 blanks (see section 9).

---

## 3. Order Status and Missing Delivery Dates

| order_status | Orders | Blank delivery dates |
|---|---|---|
| Delivered | 96,478 | 8 |
| Shipped | 1,107 | 1,107 |
| Canceled | 625 | 619 |
| Unavailable | 609 | 609 |
| Invoiced | 314 | 314 |
| Processing | 301 | 301 |
| Created | 5 | 5 |
| Approved | 2 | 2 |
| **Total** | **99,441** | **2,965** |

Eight delivered orders have no delivery date, and six canceled orders have one.

**Decision:** keep both groups and label them with delivery_label.
**Reason:** removing rows changes order totals, and the label stops these orders from counting as On Time or Late.

---

## 4. Data Types

- Changed order_purchase_timestamp, order_approved_at, order_delivered_carrier_date, order_delivered_customer_date, and order_estimated_delivery_date to date. Dropped the time of day. Whole dates are easier to interpret and link directly to the Date table.
- Trimmed and capitalized each word in order_status.
- Changed shipping_limit_date in Order_Items to date.

---

## 5. Date Sequence Validation

Expected order: purchase, approval, carrier handover, customer delivery. Rule for each pair: if both dates exist, compare them. If either is missing, label the row Not Testable.

| Check | Fine | Not Testable | Violation | Total |
|---|---|---|---|---|
| Purchase to approval | 99,281 | 160 | 0 | 99,441 |
| Approval to carrier handover | 96,964 | 1,797 | 680 | 99,441 |
| Carrier handover to customer | 96,455 | 2,966 | 20 | 99,441 |

### Problem found and fixed

The first version of two checks totaled 99,281 instead of 99,441, which is 160 rows short and equal to the blank approval dates.

- **Cause:** a filter step left on in clean orders removed rows with a blank approval date.
- **Fix:** turned off the filter.
- **Result:** Orders holds 99,441 rows and each check totals 99,441.
- **Lesson:** read the row count after the last step of every query.

### Violations

**680 orders show the carrier date before approval.**
- Gaps run from -1 to -171 days with an average near -1.9 days. Most fall between -1 and -4 days.
- The -171 row looks like a data-entry error: status Delivered, purchase 7/16/2018, approval 7/16/2018, carrier date 1/26/2018.
- 14 more orders have a carrier date but no approval date, so the check could not test them.

**20 orders show the customer date before carrier handover.**
- Gaps run from -16 to -1 days with an average of -3.85 days.
- 1 more order has a customer date but no carrier date.

**Decision:** keep and flag all of them.
**Reason:** removing rows changes order totals. Measures that use these dates exclude flagged rows.

### date_sequence_flag

Rules in priority order. An order fitting two rules takes the earlier one.

| Priority | Flag | Rule | Orders |
|---|---|---|---|
| 1 | Carrier before approval | Both dates exist and the carrier date is earlier than the approval date | 680 |
| 2 | Customer before carrier | Both dates exist and the customer date is earlier than the carrier date | 20 |
| 3 | Carrier date, no approval date | A carrier date exists and the approval date is blank | 14 |
| 4 | Customer date, no carrier date | A customer date exists and the carrier date is blank | 1 |
| 5 | OK | All other orders, including unshipped orders with blank dates | 98,726 |
| | **Total** | | **99,441** |

Each group matches its earlier pair check, so no order fit two rules. A blank date is normal until the event happens. The 8 delivered orders with no delivery date and the 6 canceled orders with a delivery date are handled by delivery_label.

---

## 6. Keys, Links, and Grain

| Test | Result |
|---|---|
| order_id plus order_item_id in Order_Items | 112,650 distinct values for 112,650 rows. The two columns together identify each row |
| Grain | One purchased item, supplied by one seller, inside one order |
| Left Anti merges from Order_Items to Orders, Products, and Sellers | 0 rows each. No orphan items |
| Orders to Customers and Customers to Orders | 0 rows each. Every order has a customer and every customer has an order |
| Duplicate keys | None. The distinct count of each key equals the row count of its table |
| Translation table | Distinct product_category_name count equals the 73 rows |
| Orders with no items | 775 orders: 603 unavailable, 164 canceled, 5 created, 2 invoiced, 1 shipped |

**Decision for the 775 orders:** keep in Orders. They add no rows to the fact table, and delivery measures use delivered orders only.

---

## 7. Price and Freight

**Price.** 112,650 values, no blanks, no zeros. Minimum 0.85, maximum 6,735, average 120.65. The top values step down gradually. **Decision:** keep. They look like real high-priced items, not entry errors.

**Freight.** No blanks. 383 rows across 339 orders have freight of 0. **Decision:** keep and flag. A zero is a valid value for free shipping, and question 2 compares freight with price.

**freight_flag** in clean Order_Items:

| Rule | Label | Rows |
|---|---|---|
| freight_value equals 0 | Zero freight | 383 |
| Any other value | Has freight | 112,267 |
| | **Total** | **112,650** |

The label states the fact without claiming a cause, since the data does not show why freight is zero.

---

## 8. Geography

| Step | Result | Decision |
|---|---|---|
| customer_state | 27 distinct values, no lowercase, spaces, or odd codes | No change |
| seller_state | 23 distinct values, 5 appear once. Trimmed spaces and uppercased the codes. A Left Anti merge to customer states returned 0 rows | No change after trimming. The four states without sellers are a business fact, not a data error |
| seller_city | Free-text entry errors such as a zip code, state codes attached to cities, and an email address typed as a city | Column dropped because no question uses it |
| State lookup | Built a lookup of Brazil's 27 states (code, name, region), saved as brazil_states.csv. Drafted with AI assistance and every row verified against the official IBGE list | Loaded as the brazil_states query |
| Merges | brazil_states merged to customers on customer_state and to sellers on seller_state | Added state name and region |
| Renamed columns | customer_state_name, customer_region, seller_state_name, seller_region | A prefix shows which table each column belongs to and avoids two columns named state_name |

**Lookup tests (Left Anti merges):**

| Test | Rows |
|---|---|
| Customer states with no match in brazil_states | 0 |
| Seller states with no match | 0 |
| brazil_states with no customers | 0 |
| brazil_states with no sellers | 4 |

Every state code in customers and sellers has a name and region. State_name and region show 0 blanks in both clean tables.

---

## 9. Products and Categories

**Translation gap.** After merging products with the translation table, product_category_name_english had 623 blanks: 610 with no Portuguese category and 13 with a Portuguese category but no English match.

- The translation table was missing two categories: pc_gamer and portateis_cozinha_e_preparadores_de_alimentos.
- **Fix:** added a small table with gaming_pc and small_kitchen_appliances_and_food_preparers and used Append Queries. The translation table went from 71 to 73 rows.
- **Reason:** this repairs the incomplete lookup, keeps the original column, and covers future products in the same categories.

**Unknown category.** 610 blanks remained after the fix. These products have no category at all.

| Test | Result |
|---|---|
| Products affected | 610 of 32,951 (1.9%) |
| Item rows affected | 1,603 of 112,650 (1.4%) |
| Sellers affected | 257 of 3,095 (8.3%), about 6 item rows each |
| Concentration | The top five sellers hold 618 of the 1,603 Unknown item rows (38.6%) |

**Decision:** replaced null with Unknown using Replace Values, which leaves 0 blanks. Unknown rows stay in each seller's late rate and are excluded from the category benchmark.
**Reason:** the deliveries are real, so the rows show up as one visible group instead of being dropped or left blank in slicers. Unknown mixes unrelated products, so its late rate is not a fair benchmark.

**Row check.** The products query has 32,951 rows after the merge and both fixes, the same as the source. The translation table holds one row per category, so the merge did not duplicate products.

**Weight and dimensions.** 2 products have blank weight, length, height, and width. No action, because the columns are removed before load.

---

## 10. Calculated Columns

| Column | Table | Definition | Notes |
|---|---|---|---|
| lead_time_days | Orders | Delivered date minus purchase date, in whole days | Blank when the delivery date is blank (2,965 blanks). Range 0 to 210 days |
| days_early | Orders | Estimated delivery date minus delivered date, in whole days | Positive is early, zero is on the estimated date, negative is late. Blank when the delivery date is blank |
| delivery_label | Orders | See rules below | Counts reconcile to 99,441 |
| date_sequence_flag | Orders | See section 5 | Counts reconcile to 99,441 |
| handling_time_days | Orders | Days from approval to carrier handover | Excludes rows where date_sequence_flag is not OK |
| transit_days | Orders | Customer delivery date minus carrier date | Excludes the 20 customer-before-carrier orders. The 680 carrier-before-approval orders have a wrong handling time but a valid transit time. Minimum -16, maximum 205 |
| freight_flag | Order_Items | See section 7 | Counts reconcile to 112,650 |

**delivery_label rules in priority order**

1. Any status other than Delivered is Not Delivered, including 6 canceled orders with a delivery date.
2. Delivered with no delivery date is Not Delivered, date missing (8 orders).
3. Delivered on or before the estimated date is On Time.
4. Delivered after the estimated date is Late.

| Label | Orders |
|---|---|
| On Time | 89,936 |
| Late | 6,534 |
| Not Delivered | 2,963 |
| Not Delivered, date missing | 8 |
| **Total** | **99,441** |

A label must not contradict an order's status, and blank dates are tested before any comparison.

---

## 11. Date Table

- Built in Power Query from 1 Jan 2016 to 31 Dec 2018, with 1,096 rows (366 + 365 + 365). It refreshes with the other queries.
- DAX time intelligence needs a continuous table of full calendar years, and a table that starts or stops mid-year distorts year-based measures.
- The five order date columns run from 4 Sep 2016 to 12 Nov 2018. The latest date is an estimated delivery date, and estimates run past the last purchase and delivery.
- Added a Year Month column in yyyy-MM format. Year first and a two-digit month sort in time order without a sort key. Distinct count: 36.
- The table links to the purchase date only (see [data_model.md](data_model.md)).

---

## 12. Column Decisions

Unused columns were removed as the last step of each clean query, before loading, because they add memory load.

| Table | Kept | Removed |
|---|---|---|
| Orders | All 12 columns: 8 original and 4 calculated (lead_time_days, days_early, delivery_label, date_sequence_flag). Each feeds a relationship, a filter, a calculation, or a flag | None |
| Order_Items | order_item_id (part of the grain key). shipping_limit_date, provisionally | shipping_limit_date is removed if no measure or visual uses it by the end of the DAX stage |
| Customers | customer_unique_id (counts distinct people, since customer_id is created per order) | customer_zip_code_prefix, customer_city |
| Sellers | seller_id, state name, region | seller_city, seller_zip_code_prefix |
| Products | product_id, product_category_name_english | product_category_name, width, height, length, weight, photos quantity, description length, name length |

---

## 13. Reconciliation and Validation

**Row counts, raw then clean**

| Table | Raw | Clean |
|---|---|---|
| Orders | 99,441 | 99,441 |
| Order_Items | 112,650 | 112,650 |
| Customers | 99,441 | 99,441 |
| Sellers | 3,095 | 3,095 |
| Products | 32,951 | 32,951 |
| Translation | 71 | 73 (2 missing categories added) |
| Date | not applicable | 1,096 |

**Value totals.** Order_Items price 13,591,643.70 and freight_value 2,251,909.54 matched across the raw query in Power Query, the clean query in Power Query, and the raw CSV in Excel. A COUNTA of order_id in Excel matched the row count. Equal row counts alone hide changed values, so the totals were checked in two tools. The test queries used for the check were set to not load.

**Result:** cleaning did not drop, duplicate, or change rows or values.

**Label cross-check.** delivery_label agreed with days_early on all 96,478 delivered orders:

| days_early | Orders | Matches |
|---|---|---|
| Negative | 6,534 | Late |
| Zero or positive | 89,936 | On Time |
| Blank | 8 | Not Delivered, date missing |

---

## 14. Lessons

- Read the row count after the last step of every query.
- Check value totals in a second tool, not only row counts.
- Keep and flag questionable records, and make each exclusion rule explicit in the measures.
- Pick names that identify the owning table, such as customer_state_name and seller_state_name.
