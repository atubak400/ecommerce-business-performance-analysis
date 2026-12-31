# 04 — Other Power Query Transformations

**Project:** Olist E-Commerce Business Performance Analysis  
**Platform:** Microsoft Power BI Desktop — Power Query Editor  
**Scope:** Data profiling, type conversion, text standardization, duplicate handling, missing values, conditional columns, custom columns, and Power Query M.

## 1. Data profiling and quality assessment

The Orders query (`olist_orders_dataset`) was examined using Power Query's **Column quality**, **Column distribution**, and **Column profile** features. Profiling was changed from the default **top 1,000 rows** to the **entire data set** so that counts and missing-value assessments reflected all **99,441** orders rather than a sample.

Full-dataset profiling confirmed **99,441 distinct and unique `order_id` values** and **99,441 distinct and unique `customer_id` values**, with no errors or empty values in those fields. The `order_status` column contained **eight distinct statuses**. Profiling also highlighted missing timestamps for further investigation. These column-level checks were supplemented by business-rule and cross-field assessments; valid data types alone do not establish that all recorded events are logically consistent.

## 2. Data types and regional date interpretation

In `olist_orders_dataset`, the CSV source was opened in Power Query, the first row was promoted to headers, and five fields were explicitly converted to **Date/Time** using the **`en-GB` locale**:

- `order_purchase_timestamp`
- `order_approved_at`
- `order_delivered_carrier_date`
- `order_delivered_customer_date`
- `order_estimated_delivery_date`

The regional setting matters when interpreting ambiguous date strings and supports reliable delivery-duration and period-based analysis. The query's explicit type-conversion step targets these five timestamps; it does not separately specify conversions for the order identifiers or status field.

In `olist_sellers_dataset`, the four fields `seller_id`, `seller_zip_code_prefix`, `seller_city`, and `seller_state` were explicitly assigned **Text** types. Treating ZIP-code prefixes as text preserves leading zeros, which are essential for matching geographic keys.

## 3. Text standardization

The Sellers query applied three successive Power Query transformations to **`seller_city`**:

| Applied step | Operation | Purpose |
| --- | --- | --- |
| Trimmed text | Trim | Remove leading and trailing spaces |
| Cleaned text | Clean | Remove non-printable characters |
| Lowercased text | Lowercase | Standardize capitalization |

The geolocation query also contains Trim, Clean, and Lowercase steps before duplicate removal. Standardized location names improve comparisons and grouping; these operations should not be confused with correcting geographic facts or spelling variants not explicitly addressed by the transformations.

## 4. Removing exact duplicates from geolocation

The original geolocation source contained **1,000,163 rows**. In `olist_geolocation_dataset`, the **Removed duplicates** step compared the complete combination of five fields:

`geolocation_zip_code_prefix`, `geolocation_lat`, `geolocation_lng`, `geolocation_city`, and `geolocation_state`.

The transformation removed **261,831 excess exact duplicates**, leaving **738,332 rows**. Because all five fields were used, rows sharing a ZIP prefix but having different coordinates or location values were preserved. Removing duplicates on ZIP prefix alone would have discarded legitimate variation and would not have been equivalent to this cleaning operation.

## 5. Missing values and null handling

Full-dataset profiling of `order_delivered_customer_date` showed:

| Measure | Result |
| --- | ---: |
| Total order records | 99,441 |
| Null delivery timestamps | 2,965 |
| Non-null delivery timestamps | 96,476 |
| Conversion errors | 0 |

The missing timestamps were investigated against order status and occurred in orders not marked as delivered. They were retained rather than replaced with fabricated delivery dates. Analytical calculations that require an actual delivery timestamp must account for these nulls.

The geographic dimension used the same principle: when customer-only or seller-only ZIP prefixes lacked source coordinates, the latitude and longitude fields were deliberately left **null**, while available city and state information was retained.

## 6. Conditional column for supported seller-state corrections

The Sellers query used Power Query's **Inserted conditional column** step to create `Corrected_Seller_State`. It assigned **`RJ`** for seller ZIP prefixes **`21210`**, **`22783`**, and **`21320`**; otherwise it retained the existing `seller_state`. The original state column was then removed and the corrected column renamed to `seller_state`.

These targeted corrections followed the project's geographic cross-checks. The conditional logic did not overwrite states for other ZIP prefixes.

## 7. Custom columns for representative geographic locations

The query `dim_location_geolocation_only` grouped the cleaned geolocation data by `geolocation_zip_code_prefix` using **All Rows**, retaining the records for each ZIP prefix in a nested `Location_Data` table. Custom columns then derived a single representative row per prefix:

| Derived column | Method |
| --- | --- |
| `Representative_City` | Count occurrences of each city within the ZIP group; choose the highest count, with alphabetical ordering as a tie-break |
| `Representative_State` | Count occurrences of each state independently; choose the highest count, with alphabetical ordering as a tie-break |
| `City_State_Check` | Temporarily test whether the independently selected city and state occur together in an original grouped record |
| `Representative_Latitude` | Average the group's latitude values |
| `Representative_Longitude` | Average the group's longitude values |

The temporary `City_State_Check` column was **removed** and was not used to alter the chosen values. Consequently, the method **does not guarantee** that every selected city–state combination was observed together. The resulting coordinates are averages for a ZIP prefix, not precise addresses or individual seller/customer positions. The nested `Location_Data` table was removed after the derived columns were created, and output column types were assigned.

## 8. Power Query M and implementation approach

Power Query records the applied transformations as **M expressions**. Routine steps such as changing column types, trimming text, removing duplicates, and adding a conditional column are visible in the query's **Applied Steps** pane. The geographic custom columns also use M expressions for grouped frequency calculations and averages.

Representative excerpts from the implemented queries are:

```powerquery
// Five-field exact duplicate comparison
Table.Distinct(#"Lowercased text", {
    "geolocation_zip_code_prefix", "geolocation_lat", "geolocation_lng",
    "geolocation_city", "geolocation_state"
})
```

```powerquery
// Average latitude for the current ZIP-prefix group
List.Average([Location_Data][geolocation_lat])
```

These excerpts describe the stored transformations; they do not imply that every operation was manually coded rather than performed through the Power Query interface.

## 9. Result and downstream use

Together, these transformations prepared typed, standardized, and assessed source data for the Power BI semantic model. They preserved meaningful nulls, avoided deleting distinct geographic observations, corrected three supported seller-state discrepancies, and supported the construction of a ZIP-prefix location lookup. Power Query preparation occurred before model relationships, DAX measures, and report visualizations.

**Related documentation:** [Data Ingestion and Power BI Workflow](01-data-ingestion-and-power-bi-workflow.md) · [Group By Operations](02-group-by-operations.md) · [Merge Queries and Join Types](03-merge-queries-and-join-types.md)
