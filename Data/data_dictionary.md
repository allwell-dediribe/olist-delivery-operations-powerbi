# Data Dictionary

Column definitions for every table in the Olist delivery operations project. Each source table lists its raw columns and what happened to each one during cleaning. The calculated columns added in Power Query follow, then the Date table.

**Source:** Olist Brazilian E-Commerce Public Dataset, published on Kaggle. Orders placed 2016 to 2018.

**Status key**

| Status | Meaning |
|---|---|
| Kept | Loaded into the model unchanged |
| Kept, converted | Loaded after a data type or text change |
| Renamed | Loaded under a new name |
| Removed | Dropped from the clean query before load because no research question uses it |

---

## 1. Source Tables

| Table | File | Rows | Grain |
|---|---|---|---|
| Orders | olist_orders_dataset.csv | 99,441 | One row per order |
| Order_Items | olist_order_items_dataset.csv | 112,650 | One purchased item, supplied by one seller, inside one order |
| Customers | olist_customers_dataset.csv | 99,441 | One row per order-specific customer_id |
| Sellers | olist_sellers_dataset.csv | 3,095 | One row per seller |
| Products | olist_products_dataset.csv | 32,951 | One row per product |
| Product category translation | product_category_name_translation.csv | 71 (73 after cleaning) | One row per Portuguese category |
| Brazil states | brazil_states.csv | 27 | One row per Brazilian state. Built for this project |

Reviews, payments, and geolocation files were not used.

---

## 2. Orders

| Column | Type | Description | Status |
|---|---|---|---|
| order_id | Text | Unique order identifier. Primary key of Orders. Links to Order_Items | Kept |
| customer_id | Text | Identifier created for each order. Links to Customers. One customer_id belongs to one order | Kept |
| order_status | Text | Order stage: Delivered, Shipped, Canceled, Unavailable, Invoiced, Processing, Created, or Approved | Kept, converted (trimmed and capitalized) |
| order_purchase_timestamp | Date | Date the customer placed the order. Links to the Date table | Kept, converted to date |
| order_approved_at | Date | Date the payment was approved. 160 blanks for orders never approved | Kept, converted to date |
| order_delivered_carrier_date | Date | Date the seller handed the order to the carrier. 1,783 blanks | Kept, converted to date |
| order_delivered_customer_date | Date | Date the customer received the order. 2,965 blanks | Kept, converted to date |
| order_estimated_delivery_date | Date | Delivery date promised to the customer at purchase | Kept, converted to date |

### Calculated columns in Orders

| Column | Type | Definition |
|---|---|---|
| lead_time_days | Whole number | Delivered date minus purchase date. Blank when the delivery date is blank. Range 0 to 210 |
| days_early | Whole number | Estimated delivery date minus delivered date. Positive is early, zero is on the estimated date, negative is late. Blank when the delivery date is blank |
| delivery_label | Text | On Time, Late, Not Delivered, or Not Delivered, date missing. Rules are in the cleaning log |
| date_sequence_flag | Text | OK, Carrier before approval, Customer before carrier, Carrier date no approval date, or Customer date no carrier date |
| handling_time_days | Whole number | Days from approval to carrier handover. Valid only where date_sequence_flag is OK |
| transit_days | Whole number | Customer delivery date minus carrier date. Excludes the 20 customer-before-carrier orders |

**delivery_label values**

| Value | Meaning | Orders |
|---|---|---|
| On Time | Delivered on or before the estimated date | 89,936 |
| Late | Delivered after the estimated date | 6,534 |
| Not Delivered | Status other than Delivered, including 6 canceled orders with a delivery date | 2,963 |
| Not Delivered, date missing | Status Delivered but no delivery date | 8 |

**date_sequence_flag values**

| Value | Meaning | Orders |
|---|---|---|
| OK | No sequence problem. Includes unshipped orders with blank dates | 98,726 |
| Carrier before approval | Carrier date is earlier than the approval date | 680 |
| Customer before carrier | Customer date is earlier than the carrier date | 20 |
| Carrier date no approval date | Carrier date exists and approval date is blank | 14 |
| Customer date no carrier date | Customer date exists and carrier date is blank | 1 |

---

## 3. Order_Items

| Column | Type | Description | Status |
|---|---|---|---|
| order_id | Text | Order the item belongs to. Links to Orders | Kept |
| order_item_id | Whole number | Item sequence number inside the order. With order_id it forms the composite key | Kept |
| product_id | Text | Product sold. Links to Products | Kept |
| seller_id | Text | Seller who supplied the item. Links to Sellers | Kept |
| shipping_limit_date | Date | Deadline for the seller to hand the item to the carrier | Kept provisionally, converted to date. Removed if no measure or visual uses it |
| price | Decimal | Item price in Brazilian real. Minimum 0.85, maximum 6,735, average 120.65. No blanks | Kept |
| freight_value | Decimal | Freight charge for the item in Brazilian real. No blanks. 383 rows equal 0 | Kept |

### Calculated column in Order_Items

| Column | Type | Definition |
|---|---|---|
| freight_flag | Text | Zero freight when freight_value equals 0 (383 rows). Has freight for every other row (112,267 rows) |

---

## 4. Customers

| Column | Type | Description | Status |
|---|---|---|---|
| customer_id | Text | Order-specific identifier. Links to Orders | Kept |
| customer_unique_id | Text | Identifier of the real person. 96,096 distinct values. Used to count customers | Kept |
| customer_state | Text | Two-letter state code. 27 distinct values | Kept |
| customer_zip_code_prefix | Text | First digits of the customer zip code | Removed |
| customer_city | Text | Customer city | Removed |

### Columns added by the states lookup

| Column | Type | Description |
|---|---|---|
| customer_state_name | Text | Full state name from brazil_states. Renamed from state_name |
| customer_region | Text | Region from brazil_states. Renamed from region |

---

## 5. Sellers

| Column | Type | Description | Status |
|---|---|---|---|
| seller_id | Text | Unique seller identifier. Links to Order_Items | Kept |
| seller_state | Text | Two-letter state code. 23 distinct values. Trimmed and uppercased | Kept, converted |
| seller_zip_code_prefix | Text | First digits of the seller zip code | Removed |
| seller_city | Text | Free-text city with entry errors such as zip codes and email addresses | Removed |

### Columns added by the states lookup

| Column | Type | Description |
|---|---|---|
| seller_state_name | Text | Full state name from brazil_states. Renamed from state_name |
| seller_region | Text | Region from brazil_states. Renamed from region |

---

## 6. Products

| Column | Type | Description | Status |
|---|---|---|---|
| product_id | Text | Unique product identifier. Links to Order_Items | Kept |
| product_category_name | Text | Category name in Portuguese. 610 blanks | Removed after translation |
| product_name_lenght | Whole number | Characters in the product name. The source spells it lenght | Removed |
| product_description_lenght | Whole number | Characters in the product description. The source spells it lenght | Removed |
| product_photos_qty | Whole number | Number of product photos. 610 blanks | Removed |
| product_weight_g | Whole number | Weight in grams. 2 blanks | Removed |
| product_length_cm | Whole number | Length in centimeters. 2 blanks | Removed |
| product_height_cm | Whole number | Height in centimeters. 2 blanks | Removed |
| product_width_cm | Whole number | Width in centimeters. 2 blanks | Removed |

### Column added by the translation merge

| Column | Type | Description |
|---|---|---|
| product_category_name_english | Text | English category from the translation table. The 610 products with no category carry the value Unknown |

---

## 7. Product Category Translation

| Column | Type | Description | Status |
|---|---|---|---|
| product_category_name | Text | Portuguese category name. Join key to Products | Kept |
| product_category_name_english | Text | English category name | Kept |

The source holds 71 rows. Two missing categories were appended, which brings the table to 73 rows.

| Portuguese category added | English name added |
|---|---|
| pc_gamer | gaming_pc |
| portateis_cozinha_e_preparadores_de_alimentos | small_kitchen_appliances_and_food_preparers |

---

## 8. Brazil States Lookup

Built for this project and saved as `brazil_states.csv`. The list was drafted with AI assistance, and every row was verified against the official IBGE list.

| Column | Type | Description |
|---|---|---|
| state_code | Text | Two-letter state code. Join key to customer_state and seller_state |
| state_name | Text | Full state name |
| region | Text | Brazilian region: North, Northeast, Central-West, Southeast, or South |

27 rows. Every state code in customers and sellers has a match. Four states have no sellers.

---

## 9. Date Table

Built in Power Query from 1 January 2016 to 31 December 2018, which gives 1,096 rows. Marked as the date table in Power BI and linked to order_purchase_timestamp.

| Column | Type | Description |
|---|---|---|
| Date | Date | One row per calendar day. Relationship key |
| Year | Whole number | Calendar year. Drives the Year slicer |
| Year Month | Text | Format yyyy-MM, for example 2017-11. Sorts in time order without a sort key. 36 distinct values |

---

## 10. Relationships

| From | To | Key | Cardinality | Filter direction |
|---|---|---|---|---|
| Date[Date] | Orders[order_purchase_timestamp] | Date | One-to-many | Date to Orders |
| Customers[customer_id] | Orders[customer_id] | customer_id | One-to-one | Both |
| Orders[order_id] | Order_Items[order_id] | order_id | One-to-many | Both |
| Sellers[seller_id] | Order_Items[seller_id] | seller_id | One-to-many | Sellers to Order_Items |
| Products[product_id] | Order_Items[product_id] | product_id | One-to-many | Products to Order_Items |

See [docs/data_model.md](../docs/data_model.md) for the design decisions.

---

## 11. Data Quality Notes

| Topic | Note |
|---|---|
| Missing delivery dates | 2,965 orders have no delivery date. 8 are delivered-status orders and are labeled Not Delivered, date missing |
| Date sequence problems | 715 orders carry a date_sequence_flag other than OK. They are flagged and kept |
| Unknown category | 610 products have no category and show as Unknown. They stay in seller late rates and leave the category benchmark |
| Zero freight | 383 item rows across 339 orders. Kept and flagged |
| Orders with no items | 775 orders have no item rows. They stay in Orders |

Full detail is in [docs/data_cleaning_log.md](../docs/data_cleaning_log.md).
