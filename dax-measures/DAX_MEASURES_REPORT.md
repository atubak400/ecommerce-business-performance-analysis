# DAX Measures Development and Validation Report

**Project:** Olist E-Commerce Business Performance Analysis  
**Platform:** Microsoft Power BI / DAX  
**Stage:** Business KPI development, time-intelligence calculations, and measure validation  
**Status:** Completed for the current reporting requirements

## 1. Objective

Develop and validate reusable DAX measures to support the analysis of Olist e-commerce business performance.

The measures were designed to answer business questions relating to revenue, order volume, customer activity, product performance, delivery operations, and customer satisfaction.

Time-intelligence calculations were also developed to evaluate business performance across months, years, and year-to-date periods.

The objective was not to maximize the number of measures, but to establish a reliable analytical foundation for report and dashboard development.

## 2. Measure organization

A dedicated `DAX Measures` table was created in Power BI to centralize the calculations and separate business measures from the underlying source tables.

Measures were developed across the following analytical areas:

| Category | Analytical purpose |
|---|---|
| Revenue and payments | Measure sales performance, transaction values, and revenue contribution |
| Orders and customers | Analyze order volume, customer activity, and purchasing behavior |
| Products and sellers | Evaluate product activity and seller performance |
| Fulfillment and delivery | Monitor delivery success, delays, freight costs, and operational efficiency |
| Customer reviews | Evaluate satisfaction, review coverage, and differences across order statuses |
| Time intelligence | Compare business performance across months, years, and year-to-date periods |

The measures use the existing Power BI relationships and filter context to support dynamic analysis.

## 3. Revenue and payment measures

Revenue measures were developed to quantify business activity and provide a foundation for financial performance reporting.

| Measure | Validated overall result |
|---|---:|
| Total Revenue | R$ 13,591,643.70 |
| Total Payment Value | R$ 16,008,872.12 |
| Average Order Value | R$ 136.68 |
| Average Payment Value per Order | R$ 160.99 |
| Total Freight Cost | R$ 2,251,909.54 |
| Average Freight Cost per Order | R$ 22.65 |

**Revenue definition:** Total Revenue represents the sum of product item prices in the order-items dataset. It does not include freight charges.

**Payment definition:** Total Payment Value represents recorded customer payments and is not equivalent to product revenue. The payment dataset may contain multiple payment records for an order.

This distinction prevents the report from presenting payment receipts and merchandise sales as interchangeable business metrics.

Average Order Value was calculated using revenue divided by the relevant order count, while payment-based averages were kept separate.

## 4. Orders and customer measures

Order and customer measures provide information about transaction activity and customer participation.

| Measure | Validated overall result |
|---|---:|
| Total Orders | 99,441 |
| Total Customers | 96,096 |
| Total Sellers | 3,095 |
| Total Products Sold | 112,650 |
| Average Items per Order | 1.13 |
| Total Products | 32,951 |
| Total Product Categories | 73 |

Total Orders counts distinct orders rather than order-item rows.

Total Customers represents distinct customer identities as defined by the customer analysis measure, rather than simply counting customer-table rows.

Total Products Sold counts order-item records, which represent purchased item units in the Olist dataset.

The product-category count excludes blank category values. This was verified during development after identifying a difference between the initial distinct count and the number of populated categories.

Other developed measures support analysis of average orders per customer, average orders per seller, average revenue per seller, and product activity across customers and sellers.

## 5. Fulfillment and delivery measures

Delivery measures were developed to evaluate operational performance, delivery reliability, and differences between actual and estimated delivery dates.

### 5.1 Order fulfillment

| Measure | Validated overall result |
|---|---:|
| Total Delivered Orders | 96,478 |
| Delivery Success Rate | 97.02% |
| Total Cancelled Orders | 625 |
| Cancellation Rate | 0.63% |

Delivery Success Rate represents delivered orders as a percentage of total orders.

Cancellation Rate represents canceled orders as a percentage of total orders.

Other order statuses remain part of the underlying dataset and should not automatically be classified as canceled or delivered.

### 5.2 Delivery punctuality

| Measure | Validated overall result |
|---|---:|
| Late Delivered Orders | 7,826 |
| Late Delivery Rate | 8.11% |
| On-Time Delivered Orders | 88,652 |
| On-Time Delivery Rate | 91.89% |
| Early Delivered Orders | 88,644 |
| Early Delivery Rate | 91.88% |

The distinction between early and on-time delivery was preserved.

Early deliveries occur before the estimated delivery date, while on-time deliveries include deliveries that meet the defined delivery deadline.

The measures support comparisons between delivery punctuality and customer satisfaction.

### 5.3 Delivery duration

| Measure | Validated overall result |
|---|---:|
| Average Delivery Time | 12.50 days |
| Average Estimated Delivery Time | 24.37 days |
| Average Delivery Time Difference | 11.88 days |
| Average Late Delivery Days | 8.87 days |
| Maximum Delivery Delay | 188 days |

Other developed calculations include Average Early Delivery Days and Maximum Early Delivery Days.

Delivery-duration measures provide a more detailed view of fulfillment performance than delivery success alone.

**Interpretation:** A high delivery success rate does not necessarily mean every order arrived on time. Delivery success and punctuality therefore remain separate analytical measures.

## 6. Customer satisfaction and review measures

Review measures were developed to assess customer feedback and identify differences in satisfaction across order statuses.

| Measure | Validated overall result |
|---|---:|
| Total Product Reviews | 98,410 |
| Total Orders Reviewed | 98,673 |
| Review Coverage Rate | 99.23% |
| Total Unreviewed Orders | 768 |
| Unreviewed Orders Rate | 0.77% |
| Average Review Score | 4.09 |
| Average Review Score Delivered | 4.16 |
| Average Review Score Cancelled | 1.81 |
| Average Review Score Shipped | 2.01 |
| Average Review Score Unavailable | 1.53 |
| Review Score Difference | 2.34 |

Review coverage was calculated at the order level rather than assuming that the number of review records equals the number of distinct reviewed orders.

Review scores were also analyzed by order status to support investigation of possible relationships between fulfillment outcomes and customer satisfaction.

The results show substantial differences in average review scores across order statuses.

However, these differences should be interpreted as associations rather than proof that a particular fulfillment status caused a review score.

## 7. Date dimension and time-intelligence development

A dedicated `dim_date` table was introduced to support consistent date filtering and time-based comparisons.

The table provides the date context required for measures that compare current performance with earlier periods.

Time-intelligence measures were developed for:

- Previous-month revenue and orders
- Month-over-month revenue and order growth
- Previous-year revenue and orders
- Year-over-year revenue and order growth
- Year-to-date revenue and orders
- Previous-year year-to-date comparisons
- Year-to-date revenue and order growth
- Previous-period Average Order Value
- Month-over-month and year-over-year Average Order Value growth
- Year-to-date Average Order Value comparisons

These calculations allow report users to distinguish changes in revenue caused by order-volume growth from changes associated with average transaction value.

### 7.1 Representative calculation logic

**Month-over-Month Revenue Growth (%)**

```dax
Month-over-Month Revenue Growth (%) = DIVIDE([Total Revenue] - [Revenue Previous Month], [Revenue Previous Month])
```

**Year-over-Year Orders Growth (%)**

```dax
Year-over-Year Orders Growth (%) = DIVIDE([Total Orders] - [Orders Previous Year], [Orders Previous Year])
```

**YTD Revenue Growth (%)**

```dax
YTD Revenue Growth (%) = DIVIDE([Revenue Year to Date] - [Revenue YTD Previous Year], [Revenue YTD Previous Year])
```

These calculations compare the current measure against a corresponding historical period.

The `DIVIDE` function was used to handle division safely when comparison values are zero or unavailable.

### 7.2 Missing historical comparison periods

An important validation issue was identified when testing 2017 reporting periods.

The dataset did not contain a complete corresponding previous-year comparison for those periods.

Initially, some growth measures displayed `0.00%` when historical comparison data was unavailable.

This was misleading because zero growth implies that a valid comparison was made and no change occurred.

The measures were corrected to return blank when the required comparison period was unavailable.

For example:

```dax
Year-over-Year Orders Growth (%) = DIVIDE([Total Orders] - [Orders Previous Year], [Orders Previous Year])
```

This preserves the distinction between:

- A valid calculation producing zero growth
- A calculation that cannot be performed because historical data is unavailable

The corrected behavior was verified using the report's date slicer.

## 8. Time-intelligence validation

A dedicated testing page was used in Power BI Report view.

Card visuals displayed individual measures, while a date slicer controlled the reporting period.

Measures were tested across different months and years to confirm that they responded to date filters.

### 8.1 June 2018 validation

**Selected period:** June 1–30, 2018

| Measure | Validated result |
|---|---:|
| Total Revenue | R$ 865,124.31 |
| Revenue Previous Month | R$ 996,517.68 |
| Month-over-Month Revenue Growth | -13.19% |
| Revenue Previous Year | R$ 433,038.60 |
| Year-over-Year Revenue Growth | 99.78% |
| Revenue Year to Date | R$ 5,635,712.25 |
| Revenue YTD Previous Year | R$ 2,040,997.16 |
| YTD Revenue Growth | 176.13% |
| Orders Previous Month | 6,873 |
| Month-over-Month Orders Growth | -10.27% |
| Orders Previous Year | 3,245 |
| Year-over-Year Orders Growth | 90.05% |
| Orders Year to Date | 41,187 |
| Orders YTD Previous Year | 14,611 |
| YTD Orders Growth | 181.89% |
| Average Order Value Previous Month | R$ 144.99 |
| Month-over-Month Average Order Value Growth | -3.25% |
| Average Order Value Previous Year | R$ 133.45 |
| Year-over-Year Average Order Value Growth | 5.12% |
| Average Order Value YTD | R$ 136.83 |
| Average Order Value YTD Previous Year | R$ 139.69 |

These results demonstrate that revenue, orders, and average order value can be compared over the same selected reporting period.

### 8.2 May 2018 validation

**Selected period:** May 1–31, 2018

| Measure | Validated result |
|---|---:|
| Total Revenue | R$ 996,517.68 |
| Revenue Previous Month | R$ 996,647.75 |
| Month-over-Month Revenue Growth | -0.01% |
| Revenue Previous Year | R$ 506,071.14 |
| Year-over-Year Revenue Growth | 96.91% |
| Revenue Year to Date | R$ 4,770,587.94 |
| Revenue YTD Previous Year | R$ 1,607,958.56 |
| YTD Revenue Growth | 196.69% |
| Orders Year to Date | 35,020 |
| Orders YTD Previous Year | 11,366 |
| YTD Orders Growth | 208.11% |
| Average Order Value YTD | R$ 136.22 |
| Average Order Value YTD Previous Year | R$ 141.47 |

The results changed when the slicer moved from June to May, demonstrating that the measures respond to the selected reporting period.

### 8.3 June 2017 validation

**Selected period:** June 1–30, 2017

The previous-year revenue, order, and Average Order Value comparison cards returned blank.

Corresponding year-over-year and year-to-date growth measures also returned blank where the required historical comparison was unavailable.

This behavior was retained as the appropriate treatment of missing historical comparison data.

## 9. Validation approach

Measure validation was performed incrementally during development.

The process included:

1. Creating individual measures in the dedicated DAX table.
2. Displaying results using Power BI Card visuals.
3. Checking calculations against known dataset totals and related measures.
4. Formatting currency, percentage, count, and duration measures appropriately.
5. Testing date-dependent measures using a date slicer.
6. Comparing results across multiple reporting periods.
7. Identifying and correcting misleading outputs for unavailable historical comparisons.
8. Saving the Power BI file after validation checkpoints.

The testing page was used to verify measure behavior and was not intended to represent the final dashboard layout.

## 10. Analytical considerations and limitations

- **Revenue versus payment value:** Product revenue and customer payment totals represent different financial concepts and must not be combined without clear definitions.
- **Historical coverage:** The dataset does not support complete year-over-year comparisons for every available period. Missing comparisons should remain blank.
- **Date context:** Time-intelligence measures depend on the date dimension and the active date-filtering relationship.
- **Partial reporting periods:** Comparisons involving incomplete months or years may require careful interpretation.
- **Delivery performance:** Successful delivery, on-time delivery, and early delivery represent different operational outcomes.
- **Review coverage:** Review records and distinct reviewed orders are not interchangeable.
- **Customer satisfaction:** Differences in review scores across order statuses do not establish causation.
- **Geographic analysis:** Customer and seller geography require attention to the location relationships documented in the Data Modeling Report.
- **Data completeness:** Measures reflect the available historical Olist records and should not be interpreted as current business performance.

These considerations will guide the selection, labeling, and interpretation of dashboard visuals.

## 11. Development outcome

The DAX development phase established a reusable collection of business measures covering financial performance, customer and seller activity, product performance, fulfillment, delivery operations, customer reviews, and time-based comparisons.

The measures were tested using individual cards and date slicers.

Important calculation distinctions were preserved, and missing historical comparisons were handled to avoid misleading growth results.

The current measure collection is sufficient to proceed with report development.

Further measures may be introduced if specific dashboard requirements reveal a genuine analytical need.

## 12. Next stage

Develop a professional, interactive Power BI report that translates the validated measures into meaningful business insights.

The next phase will focus on:

- Defining report pages and their business questions
- Selecting appropriate visualizations
- Designing KPI summaries and analytical comparisons
- Implementing useful slicers and interactions
- Analyzing revenue, customers, products, delivery performance, and satisfaction
- Documenting insights, assumptions, and recommendations
- Preparing the completed project for presentation in the GitHub portfolio

The priority is to transform the completed data preparation, modeling, and DAX work into a clear, decision-focused business intelligence solution.
