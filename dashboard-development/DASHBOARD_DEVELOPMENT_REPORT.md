# Dashboard Development Report

**Project:** Olist E-Commerce Business Performance Analysis  
**Platform:** Microsoft Power BI  
**Phase:** Dashboard development, refinement, and visual review  
**Documentation version:** 2.0 — Final dashboard development report  
**Status:** Five analytical report pages finalized; business insights and recommendations are the next phase

## 1. Purpose

This phase translates the cleaned Olist e-commerce datasets, semantic model, and DAX measures into management-facing Power BI dashboards. The objective is to present commercial performance, customer geography and purchasing behavior, delivery operations, and customer feedback through five complementary analytical report pages.

This document records the **final dashboard inventory, design decisions, displayed metrics, and review outcomes**. It describes the dashboards and selected descriptive observations; the detailed interpretation of business implications and evidence-based recommendations will be developed separately in the business insights phase.

## 2. Dashboard inventory

| Report page | KPI cards | Charts | Business question |
|---|---:|---:|---|
| Executive Overview | 6 | 6 | How is the business performing overall? |
| Sales & Revenue Analysis | 0 | 5 | What drives revenue and order growth? |
| Customer & Geographic Analysis | 0 | 4 | Where are customers and revenue concentrated, and how often do customers buy? |
| Delivery & Logistics Performance | 0 | 5 | How reliable and efficient is fulfillment? |
| Customer Satisfaction & Reviews | 0 | 4 | How satisfied are customers, and how does this relate to delivery? |
| **Total** | **6** | **24** | |

The five analytical pages contain **24 charts and six KPI cards**. Separate validation pages are not included in these totals.

## 3. Executive Overview

![Executive Overview dashboard](images/Executive%20Overview.png)

**Objective:** Give decision-makers a high-level view of sales performance, delivery reliability, and customer experience.

**KPI cards shown:**

| KPI | Displayed value |
|---|---:|
| Total Revenue | R$13.59M |
| Total Orders | 99,441 |
| Average Order Value | R$136.68 |
| Total Customers | 96,096 |
| Delivery Success Rate | 97.02% |
| Average Review Score | 4.09 |

**Six charts:**

1. Monthly Revenue Trend.
2. Monthly Order Trend.
3. Monthly Average Order Value Trend.
4. Monthly Delivery Success Rate Trend.
5. Monthly On-Time Delivery Rate Trend.
6. Monthly Average Review Score Trend.

**Descriptive observations:** Revenue and order volume generally increase over the principal reporting period, while average order value varies by month. Delivery success is high overall, but on-time delivery and average review scores fluctuate. **Delivery Success Rate** measures the share of orders delivered; **On-Time Delivery Rate** measures punctuality and is a distinct metric.

## 4. Sales & Revenue Analysis

![Sales and Revenue Analysis dashboard](images/Sales%20%26%20Revenue%20Analysis.png)

**Objective:** Examine year-over-year growth and contributions from product categories, sellers, and payment methods.

**Five charts:**

1. Year-over-Year Revenue Growth Trend.
2. Year-over-Year Order Growth Trend.
3. Revenue by Product Category.
4. Top 10 Sellers by Revenue.
5. Payment Value Contribution by Payment Type.

**Descriptive observations:** The plotted 2018 year-over-year growth rates are positive over the displayed months, with growth generally moderating as the year progresses. Revenue is concentrated among certain product categories and sellers. Credit cards account for the largest share of recorded payment value, followed by boleto.

**Final presentation decisions:** Product category labels are displayed in English using the category translation data. The seller ranking retains seller IDs as identifiers; some are lengthy and may be truncated in the visual. Chart titles and presentation were reviewed for consistency.

**Metric interpretation:** The payment-type chart uses **Total Payment Value**, while product and seller charts use **Total Revenue**. These are different measures and should not be compared as though they were interchangeable.

## 5. Customer & Geographic Analysis

![Customer and Geographic Analysis dashboard](images/Customer%20and%20Geographic%20Analysis.png)

**Objective:** Understand geographic demand and observed repeat-purchasing behavior.

**Four charts:**

1. Customers by State.
2. Revenue by Customer State.
3. Top 10 Cities by Revenue.
4. Customer Purchase Frequency Distribution.

**Descriptive observations:** São Paulo (SP) leads in both customer count and revenue, followed by Rio de Janeiro (RJ) and Minas Gerais (MG). São Paulo city leads the city revenue ranking. Most customers in the purchase-frequency distribution have one recorded purchase, with fewer making repeat purchases.

**Final presentation decisions:** The city ranking uses capitalized city labels. The four charts are arranged in a consistent two-by-two layout.

**Interpretation caution:** State and city charts show absolute totals rather than population-adjusted or customer-normalized rates. The purchase-frequency distribution is based on observed records and should not be presented as a lifetime customer retention rate.

## 6. Delivery & Logistics Performance

![Delivery and Logistics Performance dashboard](images/Delivery%20%26%20Logistics%20Performance.png)

**Objective:** Assess delivery punctuality, actual versus estimated delivery times, geographic patterns in late deliveries and freight costs, and fulfillment status.

**Five charts:**

1. Monthly Late Delivery Rate.
2. Actual vs. Estimated Delivery Time.
3. Late Deliveries by State.
4. Average Freight Cost by State.
5. Delivery Status Distribution.

**Descriptive observations:** Monthly late-delivery rates vary, including visible spikes. Average actual delivery time is generally shorter than estimated delivery time in the displayed monthly comparisons. SP has the highest absolute count of late deliveries, while average freight costs differ across states. Delivered orders dominate the order-status distribution: **96,478 delivered orders**, or **97.02%** of **99,441 total orders**.

**Final presentation decisions:** The monthly punctuality visual presents **Late Delivery Rate**. Actual and estimated delivery times are compared in a clustered column chart. The delivery-status donut presents percentage-of-total labels, and chart titles and measure labels were refined for readability.

**Interpretation caution:** A high absolute number of late deliveries does not necessarily indicate a high state-level late-delivery **rate**, because states differ in total order volume. Average freight cost is not total freight expenditure.

## 7. Customer Satisfaction & Reviews

![Customer Satisfaction and Reviews dashboard](images/Customer%20Satisfaction%20%26%20Reviews.png)

**Objective:** Examine review scores and their relationship to order status and delivery punctuality.

**Four charts:**

1. Review Score Distribution.
2. Monthly Average Review Score.
3. Average Review Score by Order Status.
4. Average Review Score: On-Time vs. Late Deliveries.

**Descriptive observations:** Five-star ratings form the largest group in the review score distribution. Monthly average scores fluctuate. Delivered orders have higher average review scores than the other order statuses displayed. On-time deliveries also have higher average scores than late deliveries (approximately **4.3 versus 2.6** in the displayed comparison).

**Final presentation decisions:** The order-status comparison was sorted for readability, and the punctuality comparison clearly distinguishes on-time from late deliveries.

**Interpretation caution:** Differences in review scores are associations, not proof that delivery timing alone causes the difference. Order-status groups may have unequal sample sizes.

## 8. Report design and analytical implementation

- The report has **five purpose-specific analytical pages** with consistent layout and styling.
- The Executive Overview contains six KPI cards and six monthly trend charts; the remaining pages provide focused analysis of revenue, customers, logistics, and reviews.
- Visual types include line charts, horizontal bar charts, column charts, clustered columns, and donut charts.
- The dashboards use a consistent light visual theme with predominantly blue data marks.
- Date-based analysis uses year-month reporting axes; year-over-year trends are presented separately from monthly operational trends.
- Product category names are translated into English for the revenue ranking.
- Customer city names, visual titles, and relevant measure labels were refined for presentation consistency.
- The report uses the project's semantic model and DAX measures. Calculation definitions and prior validation evidence are documented in [DAX Measures Development and Validation Report](../dax-measures/DAX_MEASURES_REPORT.md).
- Separate business intelligence validation content exists outside the five analytical dashboards.

## 9. Final review and quality assurance status

**Completed dashboard-level checks:**

- Confirmed the presence of all **five analytical pages**, **24 charts**, and **six KPI cards**.
- Reviewed the final dashboard screenshots for layout, visual alignment, title consistency, and readability.
- Confirmed the Executive Overview's displayed KPI values against the previously established project figures.
- Reviewed category translations, city labels, selected visual sorting, delivery chart naming, and donut percentage labeling.
- Distinguished measures that represent different business concepts, including revenue versus payment value and delivery success versus on-time delivery.
- Completed the dashboard presentation review and accepted the five pages as final for this project phase.

**Scope of this review:** Visual inspection and consistency with previously established values do **not** constitute an independent, exhaustive revalidation of every DAX formula, relationship, filter interaction, or underlying source record. This report therefore does not claim a new end-to-end technical audit. The project’s existing data preparation, modeling, and DAX validation documentation provides the supporting technical record.

## 10. Next phase: Business insights and portfolio integration

Dashboard development is complete. The next phase will interpret the evidence from the five analytical pages, identify business implications, and develop practical, evidence-based recommendations.

The detailed analysis will be documented separately in the planned file:

`business-insights/BUSINESS_INSIGHTS_REPORT.md`

Once completed, that report will be linked from the main project README. An executive PowerPoint presentation may optionally be produced from the completed insights report; it is not a prerequisite for completing the portfolio project.

**Related project documentation:**

- [Project README](../README.md)
- [DAX Measures Development and Validation Report](../dax-measures/DAX_MEASURES_REPORT.md)
- [Data Modeling Report](../data-modeling/DATA_MODELING_REPORT.md)
