# 03 — Merge Queries and Join Types

## Overview

Power Query **Merge Queries** was used to compare records between tables using matching key columns. In the Olist project, the confirmed merge operations primarily supported **lookup coverage checks**: finding ZIP-code prefixes present in customer or seller data but absent from the geographic reference table. The project documentation also records a Left Anti comparison used to investigate missing product-category translations.

A **Left Anti** join retains rows from the first (left) table for which no matching key exists in the second (right) table. This differs from a Left Outer join, which retains all left-table rows and adds matching data from the right table where available.

The examples below distinguish the initial comparison, subsequent preparation of unmatched records, and the separate **Append Queries** operation used to extend the lookup.

## 1. Identify customer ZIP prefixes missing from geolocation

**Queries:** `customer_zip_coverage_check` and `dim_location_customer_extended`  
**Left table:** `olist_customers_dataset`  
**Right table:** `dim_location_geolocation_only`  
**Matching columns:** `customer_zip_code_prefix` → `geolocation_zip_code_prefix`  
**Join type:** Left Anti

### Problem

Customer ZIP-code prefixes were not all represented in the geolocation-derived lookup. Without a matching reference entry, some customer locations would lack geographic lookup coverage.

### Implementation

1. Used **Merge Queries** to compare customer ZIP prefixes against the geolocation lookup, selecting a **Left Anti** join.
2. In `customer_zip_coverage_check`, removed unnecessary columns and duplicate results to inspect unmatched prefixes.
3. In `dim_location_customer_extended`, grouped the unmatched customer records by ZIP prefix using **All Rows**.
4. Selected representative city and state values from the first customer record in each group, aligned the column names, and added null latitude and longitude values where coordinates were unavailable.
5. Used **Append Queries** to combine these customer-only locations with `dim_location_geolocation_only`.

### Result

The geographic lookup was extended by **157 customer-only ZIP prefixes**. These entries retain city and state information without assigning unsupported coordinates. The validation query and the extension query serve related but distinct purposes: one investigates the gap, while the other prepares additional lookup rows.

## 2. Identify seller ZIP prefixes still missing from the expanded lookup

**Queries:** `seller_zip_coverage_check` and `dim_location`  
**Left table:** `olist_sellers_dataset`  
**Right table:** `dim_location_customer_extended`  
**Matching columns:** `seller_zip_code_prefix` → `geolocation_zip_code_prefix`  
**Join type:** Left Anti

### Problem

After incorporating customer-only ZIP prefixes, some seller locations still had no corresponding entry in the expanded geographic lookup.

### Implementation

1. Compared seller ZIP prefixes against `dim_location_customer_extended` with **Merge Queries → Left Anti**.
2. Used `seller_zip_coverage_check` to inspect the unmatched seller records. The query returned **five rows**.
3. In `dim_location`, removed seller-specific fields that were not required for the location lookup, renamed ZIP, city and state columns to match the location dimension, and added null latitude and longitude columns.
4. **Appended** these seller-only locations to `dim_location_customer_extended`.

### Result

The final `dim_location` contains **19,177 unique ZIP-code prefixes**: 19,015 from the geolocation-based lookup, 157 added from customers, and five added from sellers. The five seller records shown at the merge stage correspond to the five seller-only prefixes recorded in the model documentation.

The same Left Anti join appears in both the seller coverage check and the final dimension-building query. It is documented here as one method applied to validation and then lookup extension, rather than as two different join techniques.

## 3. Check product-category translation coverage

**Tables involved:** Product categories and `product_category_name_translation`  
**Documented comparison:** Left Anti join to identify category names without an English translation

The source-table quality assessment records a comparison of **73 distinct nonblank product categories** against the original **71-row** translation lookup. A Left Anti comparison identified **two missing mappings**:

| Source category | Project-defined English mapping |
| --- | --- |
| `pc_gamer` | `gaming_pc` |
| `portateis_cozinha_e_preparadores_de_alimentos` | `portable_kitchen_appliances_and_food_preparation_equipment` |

The translation query's currently visible Applied Steps show text standardization and an **Added missing translations** step, not a Merge Queries step. Accordingly, the Left Anti comparison is recorded as part of the documented data-quality investigation; its original query location is not asserted. The missing mappings were added using Power Query M (`Table.InsertRows`), bringing the translation table to **73 rows**. These English descriptions are project-defined additions, not original CSV values.

## Merge Queries versus Append Queries

| Operation | How it was used | Effect |
| --- | --- | --- |
| **Merge Queries — Left Anti** | Compare customer or seller ZIP prefixes against the existing location lookup | Identify records without matching keys |
| **Group By — All Rows** | Consolidate unmatched customer records by ZIP prefix | Preserve records for deriving one representative location row per prefix |
| **Append Queries** | Combine prepared unmatched-location rows with the existing lookup | Add rows to extend ZIP-prefix coverage |

A merge compares tables based on specified matching columns. An append stacks rows from tables with compatible columns; it does not match records by key. The geographic workflow required both: **Left Anti to find gaps**, followed by **Append to fill those gaps with available source attributes**.

## Relationship to the Power BI semantic model

Power Query merges are **data preparation operations** performed before the resulting tables are loaded into the model. They should not be confused with **semantic model relationships**, which control how loaded tables interact under filters during reporting. The final location dimension is used in the reporting model, but its customer and seller coverage was prepared in Power Query.

## Technical considerations

- **Join keys and data types:** ZIP-code prefixes were maintained as five-character text values, preserving leading zeros and supporting consistent matching.
- **Sequence matters:** The customer coverage extension was built first; the seller comparison then checked against the already extended lookup, avoiding re-adding locations already represented.
- **Missing coordinates:** Additional customer-only and seller-only prefixes received null coordinates rather than estimates.
- **Scope of join types:** The inspected geographic merges use **Left Anti**. No other join type is claimed for these examples without corresponding implementation evidence.
- **Validation versus transformation:** Coverage-check queries expose unmatched records; dimension-building queries use those records to create the final lookup.

For related operations, see [02 — Group By Operations](02-group-by-operations.md) and [01 — Data Ingestion and Power BI Workflow](01-data-ingestion-and-power-bi-workflow.md).
