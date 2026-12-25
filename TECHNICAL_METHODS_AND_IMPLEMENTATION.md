# Technical Methods & Implementation

**Project:** E-Commerce Business Performance Analysis (Olist)  
**Platform:** Microsoft Power BI Desktop  
**Core technologies:** Power Query (M), Power BI semantic modeling, DAX  
**Document status:** Working technical reference — verified implementation facts are distinguished from items awaiting step-level review.

## 1. Purpose and technical workflow

This document explains **how** the Olist business intelligence solution was developed, not just what its dashboards display. It is intended to help technical reviewers and interviewers assess data preparation, transformation, modeling, calculation, and validation decisions.

**Workflow:** Nine source CSV datasets → Power BI Desktop (Get Data, **Import** storage mode) → Power Query profiling, cleaning and transformations → Power BI semantic model → DAX calculations → five analytical dashboard pages.

The project uses a public dataset, not confidential employer or client data. SQL and DirectQuery were **not** part of the confirmed ingestion workflow. In Power BI, **Power Query merges** are data transformation operations; **model relationships** govern how tables interact during analysis. They should not be described interchangeably.

## 2. Technical methods at a glance

| Method | Confirmed use or project evidence | Technical purpose | Evidence / review status |
| --- | --- | --- | --- |
| CSV ingestion and Import mode | Nine Olist CSV files loaded directly into Power BI Desktop | Load source data into the semantic model for reporting | Confirmed by project workflow and Power BI inspection |
| Power Query profiling | Assessed nulls, data types, identifier uniqueness, errors, timestamps and business rules | Detect issues before modeling | Documented in source-table cleaning assessments |
| **Group By** | Used during the project; exact queries, grouping columns and aggregations to be inventoried | Aggregate or profile records at a defined grain | **Step-level details to verify** |
| **Merge Queries / joins** | A **Left Anti Join** compared product categories with translation mappings | Identify categories lacking an English translation | Confirmed in project README; other merge operations **to verify** |
| Remove duplicates | Removed **261,831 excess exact duplicates** from geolocation across all five columns | Eliminate exact repeated rows while retaining distinct coordinate combinations | Confirmed in geolocation cleaning documentation |
| Text standardization | Applied Trim, Clean and Lowercase to relevant city/category fields | Normalize inconsistent text | Confirmed in source-table assessments |
| Data type conversion | Preserved ZIP prefixes as five-character text | Retain leading zeros and support matching | Confirmed in source-table assessments |
| Power Query M | Used `Table.InsertRows` to add two project-defined missing category translations | Extend lookup coverage without modifying source CSV | Confirmed in translation cleaning documentation |
| Missing-value and anomaly handling | Retained unsupported-to-correct anomalies; preserved null coordinates for unmatched ZIP prefixes | Avoid fabricating source values | Confirmed in README |
| Lookup/dimension creation | Built `dim_location` with **19,177** distinct ZIP prefixes | Provide a unique geography key and consistent location lookup | Confirmed in modeling documentation |
| Keys and relationships | Ten many-to-one, single-direction relationships; nine active and one inactive | Control associations and filter propagation | Confirmed in current Power BI Manage relationships screenshot |
| DAX calculated date table | `dim_date = CALENDAR(DATE(2016,1,1), DATE(2018,12,31))` | Provide continuous dates for time analysis | Confirmed in Power BI formula bar |
| DAX customer-frequency table | `SUMMARIZE`, `ADDCOLUMNS`, `CALCULATE`, `DISTINCTCOUNT` | Count distinct orders by `customer_unique_id` | Confirmed in Power BI formula bar; behavior under filters merits further validation |
| DAX measures | Dedicated measure table for revenue, orders, delivery, satisfaction and time comparisons | Centralize reusable business calculations | Confirmed in README and model screenshot |

## 3. Data ingestion and storage architecture

The nine original Olist datasets were supplied as CSV files and brought into Power BI Desktop using **Get Data**. The model uses **Import** storage mode: data is loaded into the Power BI model and is refreshed from its source when a refresh is performed. The project did not use SQL to extract the source data, and it did not use DirectQuery for the CSV ingestion.

The nine source subject areas were Orders, Order Items, Customers, Products, Payments, Reviews, Sellers, Geolocation, and Product Category Translation. Not every source query was loaded as a reporting table: the original geolocation query and intermediate validation queries were retained in Power Query with loading disabled, while a prepared `dim_location` lookup was loaded instead.

**Technical interview explanation:** I chose a CSV-to-Power BI Import workflow appropriate to the supplied public files, transformed and validated them in Power Query, and organized the resulting tables into a reporting model rather than analyzing each CSV independently.

## 4. Power Query: grouping, merges and joins

### 4.1 Group By

**Group By** combines rows sharing selected column values and computes aggregations such as row counts, distinct counts, minima, maxima, or other summaries. It is particularly useful for duplicate investigations, checking uniqueness, and constructing lookup-level summaries.

**Project status:** Group By was used during development, but the specific queries, columns, aggregation functions and outputs have not yet been rechecked against the Applied Steps. These details will be added after reviewing the Power Query queries. No unverified grouping operation is claimed here as a completed implementation.

**Evidence to capture in the next review:** query name; input grain; grouping column(s); aggregation and output column(s); reason for grouping; resulting row count; screenshot or M step.

### 4.2 Merge Queries and join types

Power Query's **Merge Queries** operation combines matching rows from two queries using selected key columns and a specified join type. The join type determines which matched or unmatched rows remain in the output.

**Confirmed example — Left Anti Join:** The product category translation assessment compared the **73 distinct nonblank product categories** with the original **71-row** translation lookup, using a **Left Anti Join** to identify categories without a translation. Two missing mappings were subsequently added using Power Query M (`Table.InsertRows`), producing **73 mappings** in the final lookup. The two English labels were explicitly project-defined rather than represented as original source values.

**Other joins:** The complete list of merge steps and their join types (for example, Left Outer, Inner, or other types) is **pending inspection**. We will document only join types visible in the actual query steps or M code.

| Query / task | Join type | Join keys | Result | Status |
| --- | --- | --- | --- | --- |
| Product categories compared with translation lookup | **Left Anti** | Product category name | Found two missing category mappings | Confirmed; exact query/step names to check |
| Additional merges, if any | To verify | To verify | To verify | Pending Applied Steps review |

### 4.3 Other transformations and data-quality decisions

- **Exact duplicates:** Removed **261,831** excess identical geolocation rows across five columns, while preserving differing coordinate combinations. The resulting geolocation table contained **738,332** distinct records.
- **Text cleaning:** Used Trim, Clean, and Lowercase for relevant fields, including seller cities and product-category translation values.
- **ZIP codes:** Converted relevant postal prefixes to five-character text to prevent loss of leading zeros.
- **Data-quality exceptions:** Retained 23 orders with delivery dates earlier than carrier handover, 383 zero-freight order-item records, and other anomalies when evidence was insufficient to correct them. These cases were documented rather than silently overwritten.
- **Custom M transformation:** Added two missing translation rows using `Table.InsertRows`.
- **Geographic coverage:** Built `dim_location` from **19,015** geolocation ZIP prefixes, **157** customer-only prefixes and **5** seller-only prefixes. For the additional **162** prefixes, latitude/longitude remained null rather than being invented.

**Review needed:** Identify any further Group By, Merge Queries, Append Queries, conditional columns, custom columns, or M functions from actual Applied Steps before adding them as project claims.

## 5. Keys, granularity and referential relationships

A table's **grain** is what one row represents. Defining grain before relationships or aggregations reduces the risk of duplicated totals and incorrect measures.

| Table | Relevant grain or key | Technical significance |
| --- | --- | --- |
| Orders | One row per `order_id` | `order_id` is unique in the cleaned Orders dataset |
| Order Items | One row per `(order_id, order_item_id)` | The pair is a validated composite key; `order_id` alone repeats |
| Customers | One row per `customer_id` | `customer_id` is unique; `customer_unique_id` identifies customers across orders |
| Payments | One row per `(order_id, payment_sequential)` | The pair is a validated composite key; an order may have multiple payment records |
| Products | One row per `product_id` | Product lookup identifier is unique |
| Sellers | One row per `seller_id` | Seller lookup identifier is unique |
| `dim_location` | One row per ZIP-code prefix | Unique lookup key for geographic matching |
| Reviews | Review-level records; verify relevant uniqueness and order-level assumptions | Avoid treating review rows as necessarily one-to-one with orders |

A **candidate key** uniquely identifies rows; a **composite key** uses multiple columns. In a relationship, the repeated identifier on the many side acts as a **foreign-key-like reference** to the unique identifier on the one side. Power BI's relationship system should not be described as enforcing every constraint of a transactional relational database.

### Confirmed relationship inventory

The current Power BI **Manage relationships** window shows **10 many-to-one (`*:1`) relationships**, all with **single-direction filtering**: **9 active** and **1 inactive**.

| Many-side table | One-side table | Matching field / relationship | Status |
| --- | --- | --- | --- |
| Customers | `dim_location` | Customer ZIP prefix → location ZIP prefix | Active |
| Order Items | Orders | `order_id` | Active |
| Order Items | Products | `product_id` | Active |
| Order Items | Sellers | `seller_id` | Active |
| Payments | Orders | `order_id` | Active |
| Reviews | Orders | `order_id` | Active |
| Orders | Customers | `customer_id` | Active |
| Orders | `dim_date` | Order purchase date → `Date` | Active |
| Products | Product Category Translation | Product category name | Active |
| Sellers | `dim_location` | Seller ZIP prefix → location ZIP prefix | **Inactive** |

**Note:** The precise Power BI column names and data types for any truncated fields in the screenshot should be checked in the relationship editor before calling this a final field-by-field specification.

**Why an inactive relationship?** The seller-to-location relationship is inactive to prevent ambiguous filter paths. Where a measure specifically needs seller geography, the relevant relationship can be invoked deliberately in DAX, subject to validation. Do not claim that a particular measure uses `USERELATIONSHIP` until its code has been inspected.

**Power Query joins vs. model relationships:** A merge materializes or transforms columns/rows during preparation. A semantic-model relationship preserves separate tables and determines filter propagation during report queries. The project's 10 model relationships are **not** evidence of 10 Power Query joins.

## 6. Calculated tables and DAX

### 6.1 Date dimension

The date dimension is a DAX calculated table:

```dax
dim_date = CALENDAR(DATE(2016,1,1), DATE(2018,12,31))
```

It supplies a continuous date range from **1 January 2016 through 31 December 2018** and has an active relationship to Orders. The model also contains a Year-Month field. The date dimension supports monthly reporting and time-based measures; individual time-intelligence formulas and any date-table marking should be confirmed against the project before further claims.

### 6.2 Customer Purchase Frequency

The model includes a disconnected DAX calculated table:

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

It creates a customer-level summary and calculates distinct order counts for the purchase-frequency chart. As a calculated table, its values are evaluated during model processing/refresh rather than being recalculated like a measure for every report filter. The intended handling of report filters and any reconciliation checks should be documented after inspection.

### 6.3 Measures and analytical logic

A dedicated **DAX Measures** table organizes calculations for revenue and average order value; order and delivery counts; freight and payment values; delivery timing and success; reviews and satisfaction; and month-over-month, year-over-year, and year-to-date comparisons.

Initial validation used card visuals and selected date periods. Comprehensive validation of all cross-filter interactions, record-grain assumptions and geographic roles is **not claimed**. Payment value is deliberately distinguished from item-price revenue to avoid conflating different business definitions.

See the project's [DAX Measures Report](../dax-measures/DAX_MEASURES_REPORT.md) for the existing measure inventory and validation notes.

## 7. Reporting outputs and technical limitations

The final report contains **five dashboard pages**, **24 charts**, and **six KPI cards**. Separate DAX validation pages are not included in those dashboard totals.

Key technical limitations and checks to discuss honestly in interviews:

- CSV Import data requires refresh to reflect source changes; it is not a live DirectQuery feed.
- Some source anomalies were retained and may require measure-specific exclusions or careful interpretation.
- Payments and reviews do not necessarily have the same grain as Orders; careless joins or sums can duplicate results.
- The disconnected customer-frequency calculated table is not dynamically recomputed by slicers like a measure.
- Seller geography requires care because the corresponding location relationship is inactive.
- Initial measure checks and visual reviews were completed; exhaustive model/report validation was not claimed.

## 8. Evidence and next review checklist

**Verified sources available:** Main project README; data-cleaning reports; Power BI model diagram; current Manage relationships screenshot; formula-bar screenshots for `dim_date` and `Customer Purchase Frequency`.

**To complete in the next technical review:**

1. Inspect Power Query **Applied Steps** for all relevant queries and inventory each actual **Group By** operation (columns, aggregation, result).
2. Inventory each **Merge Queries** operation, exact join type, join keys, and reason; verify whether any Append operations were used.
3. Verify the complete field names for all 10 model relationships and whether any measures invoke the inactive relationship.
4. Review Power Query M and any conditional/custom columns actually implemented.
5. Validate the customer purchase-frequency calculation and relevant filter behavior.
6. Update the main README's earlier **nine-relationship** and **nine-loaded-table** descriptions to reflect the current final model, distinguishing source CSVs, loaded tables, calculated tables and the measures table.

---

**Portfolio documentation principle:** Technical credibility comes from explaining decisions with reproducible evidence. This document intentionally separates **confirmed work** from **details awaiting verification**, rather than presenting plausible techniques as if they were all used.
