# E-Commerce Business Performance Analysis

**Business Intelligence | Power BI | Power Query | DAX | Data Modelling | Business Analytics**

**Project Status:** Completed — dashboards, business insights, and project documentation; optional executive presentation not included  
**Industry:** E-Commerce / Online Retail  
**Data Source:** Brazilian E-Commerce Public Dataset by Olist

---

## 1. Executive Overview

This project involves developing an end-to-end business intelligence solution for an e-commerce business to evaluate commercial performance, customer purchasing behaviour, delivery operations and customer satisfaction.

The objective is to transform raw transactional data into reliable, actionable business insights that support management decision-making.

The project covers business requirements, data preparation, quality assurance, data modelling, KPI development, interactive reporting and evidence-based business recommendations. The five dashboards and the detailed Business Insights & Recommendations Report are complete.

## 2. Business Problem

An e-commerce business requires better visibility into its sales performance, customer activity, order fulfilment and service quality.

Management needs a reporting solution that can help answer questions such as:

- How is sales revenue performing over time?
- Which products and categories contribute most to revenue?
- Where are customers located, and how does purchasing behaviour vary?
- How efficiently are customer orders fulfilled?
- How frequently are deliveries completed later than expected?
- What relationships exist between delivery performance and customer satisfaction?

## 3. Project Objectives

The project aims to:

1. Prepare and validate nine related e-commerce datasets.
2. Develop a reliable Power BI semantic model.
3. Define meaningful business KPIs using DAX.
4. Build interactive dashboards for commercial and operational analysis.
5. Identify trends, performance gaps and data-quality risks.
6. Deliver evidence-based findings and practical business recommendations.

## 4. Scope of Work

| **Workstream** | **Expected Deliverable** | **Status** |
| --- | --- | --- |
| Data preparation | Cleaned and validated source tables | Completed |
| Data quality | Documented checks, anomalies and treatment decisions | Completed — source-table assessments |
| Data modelling | Power BI semantic model, location dimension and relationships | Completed — documented model |
| KPI development | Documented and initially validated DAX measures | Completed — measure library and initial validation |
| Reporting | Five Power BI analytical dashboards (6 KPI cards and 24 charts) | Completed — final visual review |
| Business analysis | Findings, implications, recommendations and limitations | Completed — documented business insights report |
| Quality assurance | Validation of calculations and report behaviour | Initial DAX validation and dashboard visual review completed; comprehensive technical validation not claimed |

## 5. Data Sources

The analysis uses nine related CSV datasets from the public Olist Brazilian E-Commerce dataset:

| **Dataset** | **Business Purpose** |
| --- | --- |
| Orders | Order lifecycle, status and delivery timestamps |
| Order Items | Purchased products, item prices and freight costs |
| Customers | Customer identifiers and geographical information |
| Products | Product attributes and category identifiers |
| Payments | Payment methods and transaction values |
| Reviews | Customer feedback and review scores |
| Sellers | Seller identifiers and locations |
| Geolocation | Postal-code-level geographical information |
| Product Category Translation | English translations of product categories |

## 6. Tools and Technologies

| **Tool** | **Application** |
| --- | --- |
| Power BI Desktop | Data modelling, analysis and interactive reporting |
| Power Query | Data cleaning, transformation and validation |
| DAX | Business metrics and analytical calculations |
| GitHub | Version control, documentation and project delivery |

### Technical Methods & Implementation

### Technical Methods & Implementation

Detailed Power BI implementation documentation is available in the [Technical Methods Used](technical-methods-used/) folder.

The completed technical documents cover:

1. **Data Ingestion and Power BI Workflow** — CSV ingestion, Import mode, Power Query, semantic modelling, DAX, and reporting.
2. **Group By Operations** — Numerical aggregation, frequency analysis, and grouped geographic records.
3. **Merge Queries and Join Types** — Left Anti Joins, location coverage checks, and Append operations.
4. **Other Power Query Transformations** — Data profiling, data types, text standardisation, duplicate removal, null handling, conditional columns, and custom columns.

Additional documentation covering keys, data granularity, model relationships, DAX implementation, time intelligence, and technical validation is being developed.

## 7. Completed Power BI Dashboards

Five management-facing Power BI analytical pages have been developed and visually reviewed, comprising **six KPI cards and 24 charts**. The screenshots below show the finalized dashboard presentation. The separate validation pages support measure checking and are not counted among these five dashboards.

**Full documentation:** [Dashboard Development Report](dashboard-development/DASHBOARD_DEVELOPMENT_REPORT.md)

### 7.1 Executive Overview

![Executive Overview dashboard](dashboard-development/images/Executive%20Overview.png)

Provides six headline KPIs — Total Revenue (**R$13.59M**), Total Orders (**99,441**), Average Order Value (**R$136.68**), Total Customers (**96,096**), Delivery Success Rate (**97.02%**), and Average Review Score (**4.09**) — alongside six monthly trends covering revenue, orders, order value, delivery success, on-time delivery, and review scores.

### 7.2 Sales & Revenue Analysis

![Sales and Revenue Analysis dashboard](dashboard-development/images/Sales%20%26%20Revenue%20Analysis.png)

Five charts examine year-over-year revenue and order growth, revenue by product category, the ten highest-revenue sellers, and payment value by payment type. **Payment value and item-price revenue are distinct measures.**

### 7.3 Customer & Geographic Analysis

![Customer and Geographic Analysis dashboard](dashboard-development/images/Customer%20%26%20Geographic%20Analysis.png)

Four charts examine customers by state, revenue by customer state, the ten highest-revenue cities, and the distribution of customer purchase frequency.

### 7.4 Delivery & Logistics Performance

![Delivery and Logistics Performance dashboard](dashboard-development/images/Delivery%20%26%20Logistics%20Performance.png)

Five charts cover monthly late-delivery rates, actual versus estimated delivery time, late deliveries by state, average freight cost by state, and order delivery status.

### 7.5 Customer Satisfaction & Reviews

![Customer Satisfaction and Reviews dashboard](dashboard-development/images/Customer%20Satisfaction%20%26%20Reviews.png)

Four charts examine review score distribution, monthly average review score, average review score by order status, and the difference in average review scores between on-time and late deliveries.

**Interpretation note:** These dashboards support descriptive analysis and exploration. The completed [Business Insights & Recommendations Report](business-insights/BUSINESS_INSIGHTS_REPORT.md) documents findings, implications, recommendations and analytical limitations. Associations in the visuals do not, by themselves, establish causation.

### Business Insights & Recommendations

**[Read the Business Insights & Recommendations Report](business-insights/BUSINESS_INSIGHTS_REPORT.md)** for the executive summary, dashboard-supported evidence, prioritized management actions, and limitations. The report references the existing dashboard screenshots without duplicating them.

## 8. Data Quality Assessment

Data quality is assessed before developing analytical measures and reports.

Checks include column completeness, data types, identifier uniqueness, missing values, business-rule validation, timestamp consistency and cross-table investigations.

**All nine source datasets have been assessed, cleaned where appropriate, documented and verified after saving.** Unusual records have been retained where there is insufficient evidence to justify changing or removing them. Cross-table integrity and analytical suitability continue to be assessed through DAX validation and report development.

### Orders Dataset — Completed Assessment

The Orders dataset contains **99,441 orders**.

Key findings:

- Order IDs are unique, with no missing or erroneous identifiers.
- Customer identifiers contain no missing values or errors.
- Missing customer delivery timestamps occur in orders not marked as delivered.
- No recorded customer delivery date precedes its purchase timestamp.
- **23 orders** have a customer delivery timestamp earlier than the recorded carrier handover timestamp.

The 23 flagged orders have been retained without modifying their original dates. They will be excluded from calculations that require a valid carrier-to-customer delivery interval, while remaining available for other relevant analyses.

**Detailed documentation:** [Orders Data Cleaning and Quality Assessment](https://github.com/atubak400/ecommerce-business-performance-analysis/blob/main/data-cleaning/01-orders-data-cleaning.md)

### Order Items Dataset — Completed Assessment

The Order Items dataset contains **112,650 records**.

Key findings:

- All seven columns passed completeness and validity checks.
- The combination of `order_id` and `order_item_id` is unique.
- Item prices are positive, with a minimum recorded value of **R$0.85**.
- No negative freight charges were identified.
- **383 records**, representing **339 orders**, have zero freight charges.
- Shipping-limit dates include unusually late values requiring consideration during analysis.

Zero-freight records were retained because they may represent legitimate free-shipping arrangements; their precise cause has not been established.

### Customers Dataset — Completed Assessment

The Customers dataset contains **99,441 records** across five columns.

Key findings:

- All five columns passed the completed data-quality checks.
- `customer_id` is unique.
- No null values or errors were found in the assessed columns.
- Customer postcode prefixes were standardised as five-character text values to preserve leading zeros and support geographical matching.

The Customers table has been retained for subsequent relationship and customer-level analysis.

### Order Payments Dataset — Completed Assessment

The Order Payments dataset contains **103,886 payment records** associated with **99,440 distinct orders**.

Key findings:

- All five columns contain valid values, with no nulls or errors detected.
- Five payment types were identified: `credit_card`, `boleto`, `voucher`, `debit_card` and `not_defined`.
- Credit cards account for **76,795 payment records**.
- **Three** payment records use the category `not_defined`; their business meaning requires caution.
- **Two** credit-card records have zero instalments despite positive payment values.
- **Six** voucher payment records have zero payment value, across five orders.
- The combination of `order_id` and `payment_sequential` is unique.
- **80 orders** have irregular payment sequence numbering; **78** are marked delivered, **one** unavailable and **one** processing.

The anomalous payment records were retained. Missing sequence numbers were not fabricated, and zero amounts were not replaced with assumed values.

**Detailed documentation:** [Order Payments Data Cleaning and Quality Assessment](https://github.com/atubak400/ecommerce-business-performance-analysis/blob/main/data-cleaning/04-order-payments-data-cleaning.md)

### Products Dataset — Completed Assessment

The Products dataset contains **32,951 product records** across nine columns.

Key findings:

- All **32,951 product identifiers** are unique, with no missing values or errors.
- **610 products** have no category name or accompanying name-length, description-length and photo-quantity metadata.
- All 610 products with missing category names were matched to Order Items records, confirming that they appear in recorded purchases.
- **Two products** have missing weight and dimensional measurements.
- **Four products** have a recorded weight of zero; these belong to the `cama_mesa_banho` category and have non-zero dimensions.
- The highest recorded product weight is **40,425 g**, while **143 products** have a recorded weight of **30,000 g**.
- Product weights of at least **29,000 g** occur across several categories, indicating that high weights are not confined to a single product category.
- Product length ranges from **7 to 105 cm**, height from **2 to 105 cm**, and width from **6 to 118 cm**.

Missing metadata, zero weights and unusually high weights were retained because the source data does not provide sufficient evidence to determine corrected values.

These findings will be considered when analysing product categories, freight costs and delivery performance. Products with missing categories will not be assigned invented category labels.

**Detailed documentation:** [Products Data Cleaning and Quality Assessment](https://github.com/atubak400/ecommerce-business-performance-analysis/blob/main/data-cleaning/05-products-data-cleaning.md)

### Order Reviews Dataset — Completed Assessment

The Reviews dataset contains **99,224 records**. Its source-table assessment and cleaning are complete. Review data will support customer satisfaction analysis, including review scores and their relationship with delivery performance. Review-level relationships and the appropriate analytical grain remain important considerations when interpreting measures and building report visuals.

**Detailed documentation:** [Reviews Data Cleaning Report](data-cleaning/06-reviews-data-cleaning.md)

### Sellers Dataset — Completed Assessment

The Sellers dataset contains **3,095 records** across four columns.

Key findings and actions:

- All **3,095 seller identifiers** are distinct and unique.
- Seller ZIP code prefixes were stored as five-character text to preserve leading zeros.
- City names were standardised using Trim, Clean and Lowercase.
- Investigated city–state inconsistencies using ZIP code evidence and cross-checks against customer records.
- Corrected **three** seller state values to `RJ` for ZIP prefixes `21210`, `22783` and `21320`.
- Final columns passed validity and completeness checks.

**Detailed documentation:** [Sellers Data Cleaning Report](data-cleaning/07-sellers-data-cleaning.md)

### Geolocation Dataset — Completed Assessment

The Geolocation dataset initially contained **1,000,163 records** across five columns.

Key findings and actions:

- Standardised ZIP code prefixes as five-character text, preserving leading zeros.
- Cleaned city names and verified all **27** Brazilian state and Federal District codes.
- Investigated latitude and longitude ranges and identified **31 potential coordinate outlier records** using combined screening conditions. These were retained rather than corrected without sufficient supporting evidence.
- Identified **128,174 groups** of repeated identical records, containing **390,005 records** in total.
- Removed **261,831 excess exact duplicates** across all five columns, preserving different coordinate combinations.
- Final table contains **738,332 distinct records**.

The geographical dataset requires particular care during modelling because ZIP code prefixes are not necessarily unique and a direct relationship could introduce ambiguous matches or duplicate aggregations.

**Detailed documentation:** [Geolocation Data Cleaning Report](data-cleaning/08-geolocation-data-cleaning.md)

### Product Category Translation Dataset — Completed Assessment

The Product Category Translation dataset originally contained **71** Portuguese-to-English category mappings.

Key findings and actions:

- Promoted the first row to column headers.
- Applied Trim, Clean and Lowercase to both category columns using the Power Query interface.
- Compared **73 distinct nonblank product categories** with the translation table using a Left Anti Join.
- Identified and added two missing mappings using Power Query M (`Table.InsertRows`):
  - `pc_gamer` → `gaming_pc`
  - `portateis_cozinha_e_preparadores_de_alimentos` → `portable_kitchen_appliances_and_food_preparation_equipment`
- Final table contains **73 rows**, with **73 distinct and unique values** in each column, no errors and no empty values.

The added English descriptions are project-defined mappings, not values from the original CSV. **610 products** still have no source category; these have not been assigned invented categories.

**Detailed documentation:** [Product Category Translation Data Cleaning Report](data-cleaning/09-product-category-translation-data-cleaning.md)

### Cross-Table Validation and Model Readiness

Source-table cleaning is complete. The initial semantic model has been created and its ten relationships configured with many-to-one cardinality and single-direction filtering. The location dimension incorporates ZIP prefixes missing from the geolocation source. Further validation remains necessary for payment-to-order reconciliation, calculation behavior across tables, and the analytical implications of payment and review record grains. Initial DAX measures have been tested, but these outstanding checks are not described as fully completed.

## 8A. Power BI Data Modeling — Completed Initial Model

The Power BI semantic model includes **nine loaded reporting tables derived from the source datasets**: seven transactional and business-entity tables (orders, order items, customers, payments, products, reviews and sellers), the product-category translation lookup, and `dim_location`. It also includes the DAX calculated tables `dim_date` (a continuous calendar from 1 January 2016 to 31 December 2018) and `Customer Purchase Frequency` (a disconnected customer-level purchase-count table), alongside a dedicated `DAX Measures` table. The original geolocation source and intermediate validation queries remain in Power Query with loading disabled, preserving the transformation work without cluttering the reporting model.

### Geographic dimension and coverage

The `dim_location` lookup uses a unique five-character ZIP-code prefix as its key. It combines **19,015** prefixes from geolocation with **157** additional customer-only prefixes and **5** additional seller-only prefixes, producing **19,177 unique ZIP prefixes**. City and state labels remain available for all locations. Coordinates for the 162 additional prefixes are intentionally null rather than estimated.

### Relationships and filtering

The current model has **ten many-to-one relationships** with single-direction filtering: **nine active and one inactive**. The active `orders`-to-`dim_date` relationship supports time-based reporting. The customer-to-location relationship is active. The seller-to-location relationship is **inactive** to prevent ambiguous filter paths and can be activated within suitable DAX calculations when seller geography is needed. This is an initial, documented reporting model. Initial DAX measure validation is complete; report-level validation remains upcoming.

**Detailed documentation:** [Data Modeling and Location Dimension Report](data-modeling/DATA_MODELING_REPORT.md)

**Model diagram:** [View Power BI relationship diagram](data-modeling/images/power-bi-data-model.png)

## 8B. DAX Measures — Completed Initial Development and Validation

A dedicated `DAX Measures` table was created in Power BI to organize reusable business calculations. The initial measure library has been developed and tested using card visuals and date-filter scenarios. These validation pages are working checks, not the final dashboard design.

### Measures covered

- **Sales and revenue:** total revenue, average order value, payment value, freight cost, revenue per customer and product, and related averages.
- **Orders and fulfillment:** order counts, delivered and cancelled orders, delivery success, item counts, and order-related averages.
- **Delivery performance:** early, on-time and late deliveries, delivery rates, average delivery durations, delays and maximum delay measures.
- **Customer satisfaction:** review counts, review coverage, unreviewed orders, average review scores and review comparisons by order status.
- **Time intelligence:** previous-month and previous-year comparisons, month-over-month and year-over-year growth, year-to-date metrics and prior-year YTD comparisons for revenue, orders and average order value.

### Initial validation and limitations

Measures were checked in Power BI using report-page card visuals, including comparisons across selected 2017 and 2018 date ranges. Prior-year measures may correctly return blank when a comparable earlier period is unavailable. These checks establish an initial baseline; they do not replace end-to-end validation of interactive visuals, cross-filtering, geographic roles or all source-grain assumptions.

Further DAX measures will be introduced only if a specific reporting or analytical requirement makes them necessary.

**Detailed documentation:** [DAX Measures Report](dax-measures/DAX_MEASURES_REPORT.md)

**Validation screenshots:** [Measures — Page 1](dax-measures/images/dax-measures-page-1.png) | [Measures — Page 2](dax-measures/images/dax-measures-page-2.png)

## 9. Analytical Approach

The project follows a structured workflow:

1. Understand the business requirements and source data.
2. Profile and prepare individual datasets.
3. Investigate and document data-quality issues.
4. Design and validate the semantic model.
5. Develop and test business KPIs.
6. Build management-focused Power BI reports.
7. Validate analytical results and report functionality.
8. Present findings, recommendations and limitations.

## 10. Project Progress

**Completed — Data Preparation and Quality Assessment**

- Defined the business objectives, analytical questions and reporting scope.
- Imported, assessed and cleaned all **nine** Olist source datasets.
- Investigated missing values, exact duplicates, timestamp inconsistencies, payment anomalies, product attributes, seller locations and coordinate outliers.
- Standardised relevant ZIP code prefixes and text columns.
- Corrected three supported seller state assignments.
- Removed 261,831 exact duplicate geolocation records while retaining 31 potential coordinate outliers for cautious downstream use.
- Added two missing product category translations, increasing coverage from 71 to 73 nonblank categories.
- Prepared and committed individual data-cleaning documentation for all nine datasets.
- Saved and reopened the Power BI project to verify the transformations persisted.

**Completed — Initial Semantic Modeling**

- Built `dim_location` with **19,177 unique ZIP-code prefixes**, extending the original geolocation coverage to include customer-only and seller-only locations.
- Retained missing latitude and longitude as null rather than inventing coordinates.
- Configured **ten many-to-one, single-direction relationships** (nine active, one inactive) across the reporting model, including the `dim_date` relationship.
- Kept the seller-to-location relationship inactive to avoid ambiguous filter paths.
- Created `dim_date` using DAX `CALENDAR(DATE(2016,1,1), DATE(2018,12,31))` and a disconnected `Customer Purchase Frequency` calculated table using `SUMMARIZE`, `ADDCOLUMNS`, `CALCULATE` and `DISTINCTCOUNT`.
- Disabled loading of intermediate validation and transformation queries without deleting them.
- Documented the model and added a Power BI relationship diagram in [`data-modeling/`](data-modeling/DATA_MODELING_REPORT.md).

**Completed — Initial DAX KPI Development and Validation**

- Created a dedicated `DAX Measures` table and developed reusable measures across sales, orders, fulfillment, delivery, reviews and time intelligence.
- Tested measures with card visuals and date selections, including month-over-month, year-over-year and year-to-date comparisons.
- Documented KPI development and validation evidence in [`dax-measures/`](dax-measures/DAX_MEASURES_REPORT.md).
- Deferred additional measures unless needed for a defined reporting requirement.

**Completed — Power BI Dashboard Development and Visual Review**

- Developed five business-facing report pages containing **six KPI cards and 24 charts**.
- Finalized chart titles, category labels, layouts, and presentation refinements.
- Reviewed all five dashboard pages visually and confirmed displayed headline KPIs against the previously established values.
- Updated dashboard screenshots and documentation in [`dashboard-development/`](dashboard-development/DASHBOARD_DEVELOPMENT_REPORT.md).
- Kept visual review separate from comprehensive technical validation of every calculation, relationship, and interaction.

**Completed — Business Insights and Portfolio Documentation**

- Analyzed all five dashboards across sales, customers, geography, logistics, and satisfaction.
- Documented dashboard evidence, business implications, prioritized recommendations, and analytical limitations.
- Added the [Business Insights & Recommendations Report](business-insights/BUSINESS_INSIGHTS_REPORT.md), referencing the existing dashboard screenshots without duplicating image files.
- Linked the report from the main README for portfolio navigation.

## 11. Data Source

**Dataset:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
