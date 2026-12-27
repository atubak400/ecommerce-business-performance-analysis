# 02 — Group By Operations

## Overview

Power Query's **Group By** feature was used during preparation of the Olist geographic lookup data. Grouping brings together records that share a specified key and makes it possible to calculate a summary or retain the underlying records for subsequent transformations.

Three applications are described below: averaging coordinates, counting distinct location combinations, and consolidating unmatched customer ZIP-code prefixes. The transformations were reviewed against the Power Query Applied Steps and the expressions generated or used by the queries. The emphasis here is on the operations performed and their purpose, rather than on reproducing the underlying M code.

## 1. Average coordinates by ZIP-code prefix

**Query:** `dim_geolocation`  
**Source:** `olist_geolocation_dataset`  
**Group By column:** `geolocation_zip_code_prefix`  
**Aggregations:** Average of `geolocation_lat` and Average of `geolocation_lng`

### Problem

The geolocation source contains multiple coordinate observations for some ZIP-code prefixes. A geographic reference table at ZIP-prefix level requires a consistent level of detail rather than multiple coordinate rows for the same prefix.

### Implementation

The records were grouped by `geolocation_zip_code_prefix` in Power Query. Two **Average** aggregations were applied:

- `geolocation_lat` → `Average_Latitude`
- `geolocation_lng` → `Average_Longitude`

### Result and rationale

The resulting query contains one row per ZIP-code prefix, with the average latitude and longitude of the observations in that group. This is a numerical aggregation: several source rows are summarized into a single geographic reference row.

Averaged coordinates are approximate representative positions for a ZIP-code prefix, not verified street-level locations.

## 2. Count distinct location combinations by ZIP-code prefix

**Query:** `geolocation_location_lookup`  
**Source:** `olist_geolocation_dataset`  
**Group By column:** `geolocation_zip_code_prefix`  
**Aggregation:** Count Rows → `City_State_Count`

### Problem

The source can contain repeated city, state and ZIP-prefix combinations. Counting raw rows would conflate repeated observations with distinct location combinations.

### Implementation

1. Removed duplicates using the combination of `geolocation_city`, `geolocation_state`, and `geolocation_zip_code_prefix`.
2. Removed the latitude, longitude and city columns from the intermediate result.
3. Grouped the remaining rows by `geolocation_zip_code_prefix` and applied **Count Rows**, creating `City_State_Count`.
4. Sorted `City_State_Count` in descending order.

### Result and rationale

The result provides one row per ZIP-code prefix and a count of the distinct city–state–ZIP combinations retained after duplicate removal. It is an example of using Group By for **frequency analysis**, rather than averaging numerical values.

The count should not be described as the number of distinct cities alone: it is based on the combinations preserved by the earlier duplicate-removal step.

## 3. Group unmatched customer locations for lookup coverage

**Query:** `dim_location_customer_extended`  
**Source:** `olist_customers_dataset`  
**Group By column:** `customer_zip_code_prefix`  
**Operation:** All Rows → `Customer_Location_Data`

### Problem

Some customer ZIP-code prefixes were absent from the geolocation-based location lookup. These needed to be identified and represented so that the geographic lookup could cover additional customer locations.

### Implementation

1. Used **Merge Queries** with a **Left Anti** join, matching `customer_zip_code_prefix` from the customer dataset to `geolocation_zip_code_prefix` in `dim_location_geolocation_only`. This retained customer records without a matching geolocation prefix.
2. Grouped the unmatched customer records by `customer_zip_code_prefix`, selecting **All Rows**. Each ZIP prefix then had a nested `Customer_Location_Data` table containing its associated records.
3. Used subsequent custom-column operations to count distinct cities and states within each group and take the city and state from the first record in the nested table as representative attributes.
4. Renamed the ZIP-prefix field to match the location lookup, added null latitude and longitude fields for locations without coordinates, and **appended** the resulting rows to `dim_location_geolocation_only`.

### Result and rationale

Unlike the first two examples, **All Rows** did not immediately calculate a single average or count. It preserved the source records within each ZIP-prefix group so that later transformations could derive location attributes. The approach supported extending the geographic lookup to ZIP prefixes found in customer data but missing from the original geolocation lookup.

The representative city and state in this query were taken from the first record in each group; they were **not** selected by highest frequency. The distinct-city and distinct-state counts were calculated during preparation but were not retained in the final selected columns. The appended customer-only locations have null coordinates rather than invented geographic positions.

## Comparison of the three methods

| Query | Group By operation | Purpose | Output grain |
| --- | --- | --- | --- |
| `dim_geolocation` | Average | Summarize numerical latitude and longitude observations | One row per ZIP prefix |
| `geolocation_location_lookup` | Count Rows | Count distinct location combinations after deduplication | One row per ZIP prefix |
| `dim_location_customer_extended` | All Rows | Preserve unmatched customer records for further location preparation | One grouped record per unmatched customer ZIP prefix before append |

## Technical considerations

**Choosing the aggregation:** Average was suitable for deriving approximate coordinates; Count Rows was suitable for measuring the frequency of retained combinations; All Rows was suitable when later steps still needed access to the original records in each group.

**Granularity:** Grouping changes the level of detail. In these queries, the intended output was organized by ZIP-code prefix rather than by individual source observation or customer.

**Order of operations:** Removing duplicates before counting changes what the count represents. Similarly, identifying unmatched ZIP prefixes before grouping ensures that the extension query operates on missing geographic coverage rather than all customer locations.

**Scope:** These examples describe the selected Group By operations in the Olist geographic data-preparation workflow. Related merge, append, custom-column and model-relationship decisions are covered in their respective technical documents.
