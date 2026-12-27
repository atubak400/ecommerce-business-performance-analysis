# 01 — Data Ingestion and Power BI Workflow

**Project:** E-Commerce Business Performance Analysis  
**Platform:** Microsoft Power BI Desktop  
**Source:** Brazilian E-Commerce Public Dataset by Olist

## 1. Overview

The Olist analysis uses nine related CSV datasets. Data was brought into Power BI Desktop through the **Get Data → Text/CSV** workflow, prepared in **Power Query Editor**, and loaded using **Import** storage mode. The resulting semantic model provides the tables, relationships and calculations used by five analytical report pages.

The workflow separates data preparation from modeling and reporting. Power Query handles source-level transformations; the semantic model organizes the prepared data; DAX defines analytical calculations; and report visuals display those calculations under the selected filters.

## 2. End-to-end data flow

```text
Olist public dataset (nine CSV files)
            |
            v
Power BI Desktop — Get Data / Text/CSV
            |
            v
Power Query Editor
  - inspect columns, types and data quality
  - clean and transform source queries
  - build geographic lookup and supporting queries
  - control which queries are loaded
            |
            v
Close & Apply — Import into Power BI semantic model
  - loaded reporting tables
  - keys, relationships and filter directions
  - DAX calculated tables and reusable measures
            |
            v
Power BI report pages
  - KPI cards, charts and date filtering
            |
            v
Five dashboards and documented business findings
```

This diagram shows the logical processing stages, not separate database systems. No SQL database was used as an ingestion source in this project.

## 3. Source files and initial connection

The following CSV files formed the source of the analysis:

| Dataset | Role in the analysis |
| --- | --- |
| Orders | Order status and purchase, approval, dispatch and delivery dates |
| Order Items | Products purchased, item prices, freight and seller references |
| Customers | Customer identifiers and customer locations |
| Products | Product attributes and category references |
| Order Payments | Payment types, values and sequences |
| Order Reviews | Review scores and feedback |
| Sellers | Seller identifiers and locations |
| Geolocation | ZIP-prefix, city, state and coordinate observations |
| Product Category Translation | Portuguese-to-English category mappings |

**Connection method:** Power BI Desktop's **Get Data** feature, using CSV files as the source.  
**Storage mode:** **Import**, confirmed in the Power BI model properties.

Import mode loads data into the semantic model rather than issuing live queries against the original CSV files whenever a report visual is used. When source files or transformations change, the imported model needs to be refreshed to incorporate those changes.

## 4. Power Query: preparation before loading

The source queries were reviewed and transformed in **Power Query Editor**. Work included checking completeness, data types, identifier uniqueness, timestamp consistency and cross-table suitability. Transformations were applied where supported by the source evidence, while uncertain records were generally retained and documented rather than replaced with assumed values.

Examples of work carried out include:

- **Type and text standardization:** ZIP-code prefixes were represented as five-character text values to preserve leading zeros; selected city names were standardized using Trim, Clean and Lowercase.
- **Duplicate handling:** 261,831 excess exact duplicate geolocation records were removed across all five geolocation fields, while distinct coordinate combinations were retained.
- **Grouping and aggregation:** Geolocation observations were grouped by ZIP-code prefix to calculate average coordinates; other Group By operations counted location combinations or retained grouped rows for subsequent transformations.
- **Merging and joins:** A **Left Anti** merge identified customer ZIP prefixes missing from the geolocation-derived lookup. A separate Left Anti comparison was used to identify product categories without English translations.
- **Appending:** Additional location records were appended to the geographic lookup, with latitude and longitude left null where source coordinates were unavailable.
- **Targeted corrections:** Three seller state assignments were corrected using supporting ZIP-code evidence, and two missing product-category translations were added as project-defined mappings.

These operations were performed within Power Query. Power Query records transformations as M expressions, including when steps are configured through its graphical interface. The presence of generated M expressions does not mean every transformation was manually coded.

The detailed transformation choices are documented in the existing [`data-cleaning/`](../data-cleaning/) reports and in [02 — Group By Operations](02-group-by-operations.md).

## 5. Supporting queries and the geographic lookup

The original geolocation data contained repeated ZIP prefixes and did not cover every ZIP prefix found in the customer and seller tables. A separate `dim_location` lookup was prepared at **one row per five-character ZIP-code prefix**.

The resulting location coverage was:

| Source of ZIP-prefix coverage | Unique prefixes added | Running total |
| --- | ---: | ---: |
| Geolocation-derived locations | 19,015 | 19,015 |
| Additional customer-only prefixes | 157 | 19,172 |
| Additional seller-only prefixes | 5 | **19,177** |

The location lookup retains representative city and state attributes. For the 162 additional prefixes without geolocation observations, coordinates were kept **null**, not estimated.

Intermediate queries, including geographic preparation and coverage-check queries, were retained in Power Query with **Enable load** disabled. This allowed them to support transformations without appearing as separate reporting tables in the semantic model. The original cleaned geolocation source was also not loaded as a standalone reporting table.

## 6. Loading data into the semantic model

After preparing the queries, **Close & Apply** transferred the load-enabled query results into the Power BI model in **Import** mode.

Nine source-derived or Power Query-prepared tables were included in the documented reporting model:

1. `olist_orders_dataset`
2. `olist_order_items_dataset`
3. `olist_customers_dataset`
4. `olist_order_payments_dataset`
5. `olist_products_dataset`
6. `olist_order_reviews_dataset`
7. `olist_sellers_dataset`
8. `product_category_name_translation`
9. `dim_location`

This is a count of the source-derived reporting tables, **not** a count of every object subsequently visible in Model view. Additional DAX calculated tables and a dedicated measures table were created within the model.

### Model relationships

The final model screenshot and relationship list confirmed **10 many-to-one (`*:1`) relationships**, all with **single-direction filtering**: **nine active and one inactive**.

Examples include Order Items → Orders (`order_id`), Orders → Customers (`customer_id`), and Customers → `dim_location` (ZIP-code prefix). The Sellers → `dim_location` relationship is inactive to avoid ambiguous filter paths. An active Orders → `dim_date` relationship supports date-based analysis.

Power Query **Merge Queries** operations and semantic-model **relationships** serve different purposes. A merge transforms query data by combining or selecting rows from sources. A model relationship defines how loaded tables are connected and how filters propagate during analysis; it does not, by itself, physically merge those tables.

See the [Data Modeling and Location Dimension Report](../data-modeling/DATA_MODELING_REPORT.md) for the original modeling decisions. The final model also includes the later date-table relationship shown in Power BI.

## 7. DAX and analytical calculations

Once the data was loaded and related, DAX was used to build reusable calculations and calculated tables.

- **`dim_date`:** a DAX calculated calendar covering **1 January 2016 to 31 December 2018**, created using `CALENDAR(DATE(2016,1,1), DATE(2018,12,31))`.
- **`Customer Purchase Frequency`:** a disconnected DAX calculated table that summarizes customers by `customer_unique_id` and calculates distinct order counts using `SUMMARIZE`, `ADDCOLUMNS`, `CALCULATE` and `DISTINCTCOUNT`.
- **DAX Measures table:** organizes reusable calculations for revenue, orders, delivery, satisfaction and period comparisons.

Calculated tables are evaluated when the model is processed or refreshed. Measures are evaluated in the filter context of report visuals, including selections made through slicers. These are distinct from the transformations performed earlier in Power Query.

See the [DAX Measures Report](../dax-measures/DAX_MEASURES_REPORT.md) for measure definitions and the documented initial validation.

## 8. Reporting and interaction

The semantic model supports five Power BI report pages:

| Report page | Main analytical focus |
| --- | --- |
| Executive Overview | Headline KPIs and monthly performance trends |
| Sales & Revenue Analysis | Revenue growth, categories, sellers and payments |
| Customer & Geographic Analysis | Customer distribution, location and purchase frequency |
| Delivery & Logistics Performance | Delivery timing, delays, freight and order status |
| Customer Satisfaction & Reviews | Review scores and their association with delivery outcomes |

Together, the five pages contain **six KPI cards and 24 charts**. A separate validation page used date selections to examine how DAX measures respond to changing periods. The report pages use the imported model rather than reading the CSV files directly for each visual.

See the [Dashboard Development Report](../dashboard-development/DASHBOARD_DEVELOPMENT_REPORT.md) for the report layouts and visual descriptions.

## 9. Refresh and validation boundaries

The documented checks include source-table quality assessments, saved-and-reopened Power Query transformations, initial DAX checks using cards and date selections, and visual review of the five report pages. These do **not** establish that every cross-table calculation, filter interaction or source-grain assumption has undergone comprehensive end-to-end testing.

The key technical distinction throughout the workflow is:

| Stage | Responsibility |
| --- | --- |
| CSV source | Supplies the original transactional and reference records |
| Power Query | Profiles, cleans, reshapes and prepares data for loading |
| Import semantic model | Holds the loaded tables and defines relationships and filter behavior |
| DAX | Defines calculated tables and analytical measures |
| Report view | Presents and filters analytical results from the model |

## Related documentation

- [02 — Group By Operations](02-group-by-operations.md)
- [Data Modeling and Location Dimension Report](../data-modeling/DATA_MODELING_REPORT.md)
- [DAX Measures Report](../dax-measures/DAX_MEASURES_REPORT.md)
- [Dashboard Development Report](../dashboard-development/DASHBOARD_DEVELOPMENT_REPORT.md)
- [Business Insights & Recommendations Report](../business-insights/BUSINESS_INSIGHTS_REPORT.md)
