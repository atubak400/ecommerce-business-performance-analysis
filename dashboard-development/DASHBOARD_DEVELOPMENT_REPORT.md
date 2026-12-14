# Dashboard Development Report

**Project:** Olist E-Commerce Business Performance Analysis  
**Platform:** Microsoft Power BI  
**Phase:** Dashboard development and initial review  
**Documentation version:** 1.0 — Before visual refinement  
**Status:** Five report pages developed; presentation refinement and final quality assurance pending

## 1. Purpose

This phase translates the cleaned Olist datasets, semantic model and DAX measures into management-facing Power BI reports. The objective is to bring together commercial performance, customer geography and behavior, logistics, and customer feedback in a structured set of five analytical pages.

This document records **what has been built so far**. It does not present the dashboards as fully polished or make claims of completed final QA. The screenshots are a baseline for later comparison after refinement.

## 2. Dashboard inventory

| Report page | KPI cards | Charts | Business question |
|---|---:|---:|---|
| Executive Overview | 6 | 6 | How is the business performing overall? |
| Sales & Revenue Analysis | 0 | 5 | What drives revenue and order growth? |
| Customer & Geographic Analysis | 0 | 4 | Where are customers and revenue concentrated, and how often do customers buy? |
| Delivery & Logistics Performance | 0 | 5 | How reliable and efficient is fulfillment? |
| Customer Satisfaction & Reviews | 0 | 4 | How satisfied are customers, and how does this relate to delivery? |
| **Total** | **6** | **24** | |

## 3. Executive Overview

![Executive Overview dashboard](images/Executive%20Overview.png)

**Objective:** Give decision-makers a high-level view of commercial results, delivery reliability, and customer experience.

**KPI cards shown:**

| KPI | Displayed value |
|---|---:|
| Total Revenue | R$ 13.59M |
| Total Orders | 99,441 |
| Average Order Value | R$ 136.68 |
| Total Customers | 96,096 |
| Delivery Success Rate | 97.02% |
| Average Review Score | 4.09 |

**Six charts:** Monthly Revenue Trend; Monthly Order Trend; Monthly Average Order Value Trend; Monthly Delivery Success Rate Trend; Monthly On-Time Delivery Rate Trend; Monthly Average Review Score Trend.

**Initial observations:** Revenue and orders generally rise across the principal reporting period, while average order value varies from month to month. Delivery success remains relatively high, but on-time delivery and average review scores show more pronounced fluctuations. These are descriptive observations from the current visuals, not explanations of causation.

## 4. Sales & Revenue Analysis

![Sales and Revenue Analysis dashboard](images/Sales%20%26%20Revenue%20Analysis.png)

**Objective:** Examine growth and the contributions of products, sellers, and payment methods.

**Five charts:**

1. Year-over-Year Revenue Growth Trend.
2. Year-over-Year Order Growth Trend.
3. Revenue by Product Category.
4. Top 10 Sellers by Revenue.
5. Payment Value Contribution by Payment Type.

**Initial observations:** The displayed year-over-year growth rates are positive over the plotted 2018 months but generally moderate as the year progresses. Revenue is concentrated in a subset of product categories and sellers. Credit cards account for the largest share of recorded payment value, followed by boleto.

**Metric interpretation:** The payment-type chart uses **Total Payment Value**, whereas product and seller charts use **Total Revenue**. These are different measures and must not be treated as interchangeable. The current category labels are in the source dataset's Portuguese naming convention, and seller labels are IDs.

## 5. Customer & Geographic Analysis

![Customer and Geographic Analysis dashboard](images/Customer%20and%20Geographic%20Analysis.png)

**Objective:** Understand geographic demand and repeat purchasing behavior.

**Four charts:**

1. Customers by State.
2. Revenue by Customer State.
3. Top 10 Cities by Revenue.
4. Customer Purchase Frequency Distribution.

**Initial observations:** São Paulo (SP) is the largest state in both customer count and revenue, followed by Rio de Janeiro (RJ) and Minas Gerais (MG). São Paulo city leads the city revenue ranking. The purchase-frequency distribution is heavily weighted toward customers with one recorded purchase, with a much smaller number making repeat purchases.

**Interpretation caution:** State and city charts show absolute totals, not per-capita or customer-normalized performance. The frequency chart describes the behavior represented in this dataset; it is not a measured lifetime retention rate.

## 6. Delivery & Logistics Performance

![Delivery and Logistics Performance dashboard](images/Delivery%20%26%20Logistics%20Performance.png)

**Objective:** Assess late deliveries, delivery time expectations, freight costs, and fulfillment status.

**Five charts:**

1. Monthly Late Delivery Rate.
2. Average Actual vs. Estimated Delivery Time.
3. Late Deliveries by State.
4. Average Freight Cost by State.
5. Delivery Status Distribution.

**Initial observations:** The late-delivery rate varies considerably by month, with visible spikes. Average actual delivery time is generally below the estimated delivery time in the displayed monthly comparisons. SP has the highest absolute number of late deliveries, while some other states have higher average freight costs. The delivery-status distribution is dominated by delivered orders: approximately 96.48K, or 97.02% of all 99,441 orders.

**Interpretation caution:** A state with more late deliveries may also have far more orders; absolute late-delivery counts should not be interpreted as state-level late-delivery *rates*. Average freight cost is not the same as total freight expenditure.

## 7. Customer Satisfaction & Reviews

![Customer Satisfaction and Reviews dashboard](images/Customer%20Satisfaction%20%26%20Reviews.png)

**Objective:** Examine customer review scores and their relationship to order status and delivery punctuality.

**Four charts:**

1. Review Score Distribution.
2. Monthly Average Review Score.
3. Average Review Score by Order Status.
4. Average Review Score: On-Time vs. Late Deliveries.

**Initial observations:** Five-star reviews form the largest part of the score distribution. Monthly average scores fluctuate, with a visible low point around early 2018 before recovery. Delivered orders have a higher average review score than the other statuses shown. Orders categorized as on-time also have a higher average review score than late deliveries.

**Interpretation caution:** The association between delivery timeliness and review score does not, by itself, establish causation. Order-status categories may differ in sample size; conclusions about small categories require care.

## 8. Report design and analytical implementation

- Five separate, purpose-specific Power BI report pages have been developed.
- The Executive Overview combines six KPI cards with six trend charts; the other pages contain more focused analytical visuals.
- Visual types include line charts, horizontal bar charts, column charts, clustered columns, and doughnut charts.
- The current layout uses a consistent light background, white visual containers, and predominantly blue data marks.
- Date-based analysis uses a year-month reporting axis. The project also contains separate KPI and time-intelligence validation pages, outside the five business dashboards.
- The report draws on previously developed DAX measures and the project's semantic model. Detailed calculation definitions and validation evidence are documented separately in `../dax-measures/DAX_MEASURES_REPORT.md`.

## 9. Initial review and outstanding work

The five pages and their 24 charts have been assembled, and screenshots have been captured. The following tasks remain for the **refinement and final QA phase**:

- Improve crowded month labels and chart readability.
- Standardize chart titles, spacing, axis formats, and presentation details.
- Review the readability of long seller IDs and untranslated category names.
- Recheck visual-level filters, reporting periods, and treatment of sparse months, especially on year-over-year charts.
- Confirm that displayed measures, filter interactions, and chart totals remain consistent with the documented DAX definitions.
- Record final business insights and recommendations only after the refined report has been reviewed.

These are planned review items, **not claims that the current charts are incorrect**.

## 10. Next documentation update

After dashboard refinement, update this report with final screenshots, confirmed chart-formatting decisions, completed QA checks, and revised insights. The current screenshots and report provide a record of the initial dashboard-development milestone.

**Related project documentation:**

- [Project README](../README.md)
- [DAX Measures Development and Validation Report](../dax-measures/DAX_MEASURES_REPORT.md)
- [Data Modeling Report](../data-modeling/DATA_MODELING_REPORT.md)
