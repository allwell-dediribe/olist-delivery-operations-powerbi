# Data Model

Semantic model design for the Olist delivery operations report. The model holds six data tables and one measures table, joined by five active relationships that form a tree, so no two tables connect by more than one route.

![Semantic model](Images/data_model.png)

---

## 1. Model Summary

| Item | Value |
|---|---|
| Data tables | Orders, Order_Items, Customers, Sellers, Products, Date |
| Measures table | All Measures (empty table created with Enter Data, placeholder column hidden) |
| Relationships | 5, all active |
| Fact table | Order_Items |
| Order header table | Orders |
| Date table | Date, marked as the date table |

Measures reference the cleaned query names, such as `Orders_Cleaned`, `Order_Items_Cleaned`, and `Customers_Cleaned`.

---

## 2. Table Roles and Grain

| Table | Grain | Role | Key columns |
|---|---|---|---|
| Order_Items | One purchased item, supplied by one seller, inside one order | **Fact table.** Holds the numbers the KPIs add up: price and freight_value | order_id plus order_item_id (composite key), seller_id, product_id |
| Orders | One row per order | **Order header.** Holds dates, status, labels, and flags. Connects Customers and Date to the model | order_id, customer_id, order_purchase_timestamp |
| Customers | One row per order-specific customer_id | Customer attributes for slicers and the Total Customers card | customer_id, customer_unique_id, customer_state_name, customer_region |
| Sellers | One row per seller | Seller identity and location | seller_id, seller_state_name, seller_region |
| Products | One row per product | English category for seller peer benchmarks | product_id, product_category_name_english |
| Date | One row per calendar date, 1 Jan 2016 to 31 Dec 2018 (1,096 rows) | Time grouping and filtering | Date, Year, Year Month |

**Why Order_Items is the fact table.** It has the finest grain and holds the additive numbers, price and freight_value. Sellers and Products link to it directly.

---

## 3. Relationships

| From table | To table | Key columns | Cardinality | Filter direction |
|---|---|---|---|---|
| Date | Orders | Date[Date] to Orders[order_purchase_timestamp] | One-to-many | Date to Orders |
| Customers | Orders | customer_id to customer_id | One-to-one | Both |
| Orders | Order_Items | order_id to order_id | One-to-many | Both |
| Sellers | Order_Items | seller_id to seller_id | One-to-many | Sellers to Order_Items |
| Products | Order_Items | product_id to product_id | One-to-many | Products to Order_Items |

```mermaid
erDiagram
    DATE ||--o{ ORDERS : "purchase date"
    CUSTOMERS ||--|| ORDERS : "customer_id"
    ORDERS ||--o{ ORDER_ITEMS : contains
    SELLERS ||--o{ ORDER_ITEMS : fulfills
    PRODUCTS ||--o{ ORDER_ITEMS : describes
```

---

## 4. Design Decisions

### Orders to Order_Items filters in both directions

Seller selections filter Order_Items, and delivery_label sits in Orders. Order-level counts by seller need the filter to travel back to Orders. The model is a tree with no second route between any two tables, so the two-way filter creates no ambiguity.

### Customers stays a separate table

The relationship is a clean one-to-one on customer_id, and Power BI filters both ways on a one-to-one link.

- **Decision:** no merge into Orders.
- **Reason:** a separate table keeps customer attributes (customer_unique_id, customer_state, customer_state_name, customer_region) in one place for slicers and the Total Customers card. It also keeps Orders focused on dates, status, labels, and flags.
- **Trade-off accepted:** a merge gives a leaner model. No second route exists between the two tables, so the two-way filter creates no ambiguity.

### Date table links to the purchase date only

Question 1 groups orders by the month they were placed. The delivered and estimated dates stay unlinked.

- Marked as the date table using the Date column. DAX time intelligence needs a marked date table with one continuous column of unique dates, and Power BI validates this when you mark it.
- Built in Power Query so it refreshes with the other queries.
- Year Month uses the yyyy-MM format, which sorts in time order without a sort key (36 distinct values).
- Auto date/time is turned off so Power BI does not build a hidden date table for every date column.

### Naming and column choices

- Lookup columns carry the owning table as a prefix: customer_state_name, customer_region, seller_state_name, seller_region. Two columns named state_name in one model confuse slicers and the field list.
- Unused columns were removed from each clean query before load to reduce memory.
- Only six data tables load. Raw, test, translation, missing-categories, and brazil_states queries do not load.
- All measures live in one table, All Measures, so they are easy to find.

## Minimum Orders parameter table

The Minimum Orders table feeds the Min Orders Value slicer. It is disconnected and holds no relationships, so the model still holds five active relationships. The Minimum Orders Value Selected measure reads its value and drives the volume rule for the seller review list.

---

## 5. Model Validation

After setting relationships, three tests confirmed the model passes filters correctly and drops no rows.

| Test | Result |
|---|---|
| Year Month with Sum of price | Totals 13,591,643.70 and shows a different value for each month |
| Customer state name with Sum of freight_value | Totals 2,251,909.54 |
| Seller 001cca7ae9ae17fb1caed9dfb1094831 with order count | Shows 200 orders. A hand count from the raw data also gives 200 |

- Both totals match the raw files, so no relationship blocks filters or drops rows.
- Order counts differ from seller to seller, and no single seller shows the 99,441 total. This shows the two-way filter on Orders to Order_Items passes seller selections to order-level columns.
- A Year slicer test confirmed filter context. A click on 2016, 2017, or 2018 filters Date[Year], the filter travels from Date to Orders and then to Order_Items, and the three yearly values add up to the totals.

---

## 6. Related Documents

- [Data cleaning log](data_cleaning_log.md)
- [Measures](measures.md)
