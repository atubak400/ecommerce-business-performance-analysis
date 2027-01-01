# 05 — Keys and Data Granularity

## Purpose

This document records the identifier structure and row-level granularity of the Olist E-Commerce Business Performance Analysis model. Understanding **what one row represents** is essential when defining Power BI relationships, calculating distinct counts, and preventing duplicated financial or operational results.

The findings below are based on Power Query column profiling of the **entire dataset**, the existing source-table quality assessments, and the DAX definitions displayed in Power BI Desktop. A unique identifier in a source table is described as a **candidate key**; this does not imply that Power BI enforces a database primary-key constraint.

## 1. Source-derived reporting tables

| Table | Rows | Grain (one row represents) | Candidate key / identifier | Evidence and considerations |
| --- | ---: | --- | --- | --- |
| `olist_orders_dataset` | 99,441 | One order | `order_id` | 99,441 distinct and unique order IDs; no missing IDs. `customer_id` links to Customers. |
| `olist_order_items_dataset` | 112,650 | One item entry within an order | (`order_id`, `order_item_id`) | 98,666 distinct order IDs; 21 distinct item sequence values. The combination was validated as unique in the order-items quality assessment. |
| `olist_customers_dataset` | 99,441 | One order-associated customer record | `customer_id` | 99,441 distinct and unique customer IDs. `customer_unique_id` has 96,096 distinct values and identifies underlying customers across records. |
| `olist_order_payments_dataset` | 103,886 | One payment entry for an order | (`order_id`, `payment_sequential`) | 99,440 distinct order IDs and 29 distinct payment sequence values. The combination was validated as unique in the payments quality assessment. |
| `olist_products_dataset` | 32,951 | One product | `product_id` | 32,951 distinct and unique product IDs; no missing IDs. |
| `olist_order_reviews_dataset` | 99,224 | One review record | No verified unique single-column key | 98,410 distinct `review_id` values and 98,673 distinct `order_id` values; both repeat. The combination (`review_id`, `order_id`) has not been verified as unique. |
| `olist_sellers_dataset` | 3,095 | One seller | `seller_id` | 3,095 distinct and unique seller IDs; no missing IDs. |
| `product_category_name_translation` | 73 | One Portuguese-to-English category mapping | `product_category_name` | 73 distinct and unique Portuguese category names; 73 distinct and unique English translations; no missing values. Includes two project-defined additions to the original 71 mappings. |
| `dim_location` | 19,177 | One five-character ZIP-code prefix | `geolocation_zip_code_prefix` | 19,177 distinct and unique prefixes; no missing keys. City/state labels populated; some coordinates intentionally null. |

### 1.1 Orders versus order items

`olist_orders_dataset` has **order-level grain**. Its `order_id` identifies an order once. `olist_order_items_dataset` has **order-item grain**: an order may appear on multiple rows, differentiated by `order_item_id` within that order. Neither component of the composite key is unique independently.

This distinction affects measures. Counting order-item rows (112,650) does **not** yield the number of orders (99,441). An order count should use the appropriate order-level identifier and filter context, typically a distinct count of `order_id`.

`product_id` and `seller_id` in Order Items are foreign-key fields used to associate item entries with their product and seller records. A product or seller can occur in many order-item rows.

### 1.2 Customer record versus underlying customer

`customer_id` is unique in `olist_customers_dataset` and provides the key used to associate customer records with orders. In contrast, `customer_unique_id` identifies an underlying customer and can repeat across multiple customer records.

The source contains **99,441 customer records** but **96,096 distinct underlying customer identifiers**. These are different measures: counting `customer_id` rows is not equivalent to counting people represented by `customer_unique_id`. Repeat-purchase analysis must operate at the latter grain.

### 1.3 Payment entries versus orders

The Payments table has **103,886 payment entries** for **99,440 distinct order IDs**. Multiple payment entries may belong to one order; `payment_sequential` distinguishes entries within an order. The (`order_id`, `payment_sequential`) combination was checked for uniqueness in the earlier source assessment.

Payment-entry counts must not be substituted for order counts. Likewise, `payment_value` is a payment measure and should not be assumed to equal item-price revenue. The one-order difference between distinct Orders and Payments identifiers is a **coverage question**, not proof of which specific order is unmatched; that requires a cross-table reconciliation.

### 1.4 Review records and non-unique identifiers

The Reviews table contains **99,224 rows**, but only **98,410 distinct review IDs** and **98,673 distinct order IDs**. Neither `review_id` nor `order_id` is individually unique. Consequently, the safe documented grain is **one source review record per row**, not one review per order or one row per review ID.

Do not automatically deduplicate repeated review IDs or assume that (`review_id`, `order_id`) is unique without a separate test. Review-record counts, distinct reviewed-order counts, and average review scores answer different questions and require explicit definitions.

### 1.5 Product, seller, and category lookup grain

The Products and Sellers tables each have one row per entity, identified by `product_id` and `seller_id`, respectively. The translation table has one row per Portuguese category, with `product_category_name` as the candidate lookup key. Product category values may recur across many products; the translation table's uniqueness supports lookup-style relationships.

Seller ZIP-code prefixes are **not** seller identifiers: the Sellers table has 2,246 distinct ZIP prefixes across 3,095 sellers. Several sellers may share the same prefix.

### 1.6 Geographic lookup grain

The original geolocation source contains multiple records for some ZIP prefixes, so its ZIP field cannot serve directly as a unique location lookup key. The project created `dim_location` with **one row per prefix**:

- **19,015** prefixes derived from the geolocation data;
- **157** additional customer-only prefixes;
- **5** additional seller-only prefixes.

This produces **19,177 unique prefixes**. The 162 added prefixes have null latitude/longitude rather than fabricated coordinates. Their city and state labels are retained.

The unique ZIP-prefix grain is essential for many-to-one relationships from customer or seller location fields. It does **not** imply that a ZIP prefix uniquely identifies an individual customer, seller, or precise geographic point.

## 2. DAX calculated tables

These two tables were created in the Power BI model with DAX, rather than imported as additional source CSVs.

### 2.1 `dim_date` — daily grain

The date dimension uses:

```dax
dim_date =
CALENDAR(DATE(2016, 1, 1), DATE(2018, 12, 31))
```

The table contains **1,096 rows**, one for each calendar date from **1 January 2016 through 31 December 2018**, including the 2016 leap day. The `Date` column is the candidate key; the displayed `Year-Month` field is repeated across the dates of each month and is not a key.

A continuous daily calendar enables consistent period-based filtering and time-intelligence calculations, including dates on which no orders occurred. The screenshot confirms the table definition and row count, but does not independently establish whether Power BI has marked it as a date table or verify its relationship configuration.

### 2.2 `Customer Purchase Frequency` — unique-customer grain

The displayed DAX definition is:

```dax
Customer Purchase Frequency =
ADDCOLUMNS(
    SUMMARIZE(
        olist_customers_dataset,
        olist_customers_dataset[customer_unique_id]
    ),
    "Purchase Count",
    CALCULATE(
        DISTINCTCOUNT(olist_orders_dataset[order_id])
    )
)
```

The resulting table has **96,096 rows** and the columns `customer_unique_id` and `Purchase Count`. `SUMMARIZE` establishes **one row per underlying customer**; `ADDCOLUMNS` adds a purchase count evaluated using `CALCULATE` and a distinct count of order IDs. The calculation depends on the model's customer-to-order filter propagation for the per-customer result.

The project's model documentation describes this table as **disconnected** and used for purchase-frequency reporting. Its disconnected status is not demonstrated by the Data-view screenshot alone and should be verified in Model view when reviewing relationships.

## 3. Keys, foreign keys, and relationship expectations

| Lookup / one-side table | Key | Referencing / many-side table | Referencing field | Expected grain relationship |
| --- | --- | --- | --- | --- |
| Orders | `order_id` | Order Items | `order_id` | One order to many item entries |
| Orders | `order_id` | Payments | `order_id` | One order to multiple payment entries |
| Orders | `order_id` | Reviews | `order_id` | One order to potentially multiple review records |
| Customers | `customer_id` | Orders | `customer_id` | One customer record to its associated order |
| Products | `product_id` | Order Items | `product_id` | One product to many item entries |
| Sellers | `seller_id` | Order Items | `seller_id` | One seller to many item entries |
| Category Translation | `product_category_name` | Products | `product_category_name` | One category mapping to many products |
| Location | `geolocation_zip_code_prefix` | Customers | `customer_zip_code_prefix` | One ZIP prefix to many customer records |
| Location | `geolocation_zip_code_prefix` | Sellers | `seller_zip_code_prefix` | One ZIP prefix to many seller records |

These are **logical key relationships and expected cardinalities**, not a claim that each link has been freshly inspected in Model view for this document. The model report separately records **ten many-to-one, single-direction relationships (nine active, one inactive)**; the seller-to-location relationship is inactive to avoid ambiguous filter paths. The active Orders-to-date relationship is also part of the documented model.

## 4. Analytical implications of mixed granularity

1. **Define the unit being counted.** Orders, order items, payment entries, review records, customer records, and unique customers are different populations.
2. **Avoid multiplying amounts through joins.** Combining order-level, item-level, and payment-level data without accounting for their grains can repeat values. In particular, joining multiple one-to-many tables at raw row level can multiply item and payment records.
3. **Use distinct identifiers deliberately.** `DISTINCTCOUNT(order_id)` answers a different question from `COUNTROWS(Order Items)` or `COUNTROWS(Payments)`.
4. **Keep financial concepts separate.** Item-price revenue, freight charges, and payment value have different source fields and may require reconciliation rather than interchangeability.
5. **Treat review multiplicity explicitly.** Review-row averages and order-weighted review summaries need not produce the same result when some orders have multiple review records.
6. **Preserve lookup uniqueness.** `dim_location`, Products, Sellers, Customers, and category translations provide unique lookup keys at their documented grains; the raw geolocation source does not provide unique ZIP-prefix rows.
7. **Distinguish key validation from referential integrity.** A unique lookup key does not prove that every foreign-key value matches. Cross-table coverage and unmatched-record checks are separate validation tasks.
8. **Respect filter paths.** Relationship activity and direction affect which rows contribute to a DAX measure; expected cardinality alone does not establish actual report behavior.

## 5. Verification scope and outstanding checks

**Verified in full-dataset Power Query profiling:** single-column uniqueness and completeness for Orders, Customers, Products, Sellers, the category translation table, and `dim_location`; repeated identifier counts for Order Items, Payments, and Reviews.

**Supported by earlier source-table quality assessments:** uniqueness of (`order_id`, `order_item_id`) and (`order_id`, `payment_sequential`).

**Verified from DAX definitions and Data view:** the construction and displayed row counts of `dim_date` and `Customer Purchase Frequency`.

**Not newly verified here:** uniqueness of (`review_id`, `order_id`); complete foreign-key match rates across all tables; all relationship settings in Model view; date-table marking; and comprehensive DAX/report-level behavior. These belong in subsequent semantic-model and technical-validation documentation.

## Conclusion

The Olist model combines multiple levels of detail: order, order item, payment entry, review record, customer record, underlying customer, product, seller, product category, ZIP prefix, and calendar date. Documenting each grain and its identifying fields establishes the basis for defensible relationship design, reliable DAX measures, and accurate interpretation of the five Power BI dashboards.
