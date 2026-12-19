# Business Insights & Recommendations Report

**Project:** Olist E-Commerce Business Performance Analysis  
**Platform:** Microsoft Power BI  
**Report status:** Completed dashboard-based business analysis  
**Scope:** Five analytical dashboards, six KPI cards and 24 charts  
**Evidence:** Final dashboard screenshots in `../dashboard-development/images/`

## 1. Executive Summary

The Olist e-commerce reporting solution shows **R$13.59 million in item-price revenue** across **99,441 orders**, with **96,096 distinct customers**, an **average order value of R$136.68**, a **97.02% delivery success rate**, and an **average review score of 4.09/5**. These figures describe the observed dataset and are not forecasts.

Three cross-functional priorities emerge:

1. **Improve delivery punctuality and investigate the March 2018 disruption.** The monthly late-delivery rate reaches approximately 21% in March 2018, coinciding with a sharp decline in average review score. Orders delivered on time have substantially higher average review scores (approximately 4.3/5) than late orders (approximately 2.6/5). This is an association, not proof of causation.
2. **Understand the drivers of slowing year-over-year growth.** Revenue and order growth remain positive through the displayed February–August 2018 period, but both growth rates fall markedly. Growth trends should be assessed alongside order volumes, average order value and the prior-year comparison base.
3. **Examine geographic concentration and repeat purchasing.** São Paulo leads customer count and revenue, while most customers have only one recorded purchase. Geographic exposure and repeat-purchase opportunities merit further investigation, accounting for the dataset's limited observation window.

The following sections distinguish **observed evidence**, **business implications**, and **proposed management actions**. Recommendations are opportunities for investigation, not claims that an intervention has already improved performance.

## 2. Business Context and Analytical Boundaries

The project analyzes the public Brazilian e-commerce dataset by Olist using cleaned source tables, a Power BI semantic model, DAX measures and five management-facing dashboards. Monetary values are in Brazilian reais (R$).

- **Total Revenue** reflects the project's item-price revenue measure; it is **not interchangeable** with **Total Payment Value** (R$16.01M), which is based on payment records.
- **Delivery Success Rate** measures orders recorded as delivered; it does **not** measure whether those deliveries were on time.
- Geographic rankings are based on **absolute counts or revenue**, not normalized performance or market potential.
- Purchase frequency reflects orders **observed in the available dataset**, not lifetime retention.
- Dashboard figures marked **approximately** are read from chart axes and labels, rather than independently extracted underlying data.

## 3. Executive Overview

![Executive Overview dashboard](../dashboard-development/images/Executive%20Overview.png)

### 3.1 Commercial performance is associated with increasing order volumes

**Evidence:** The dashboard reports R$13.59M revenue, 99,441 orders and R$136.68 average order value. Monthly revenue and order volume generally rise across the main reporting period, while average order value fluctuates without a comparable sustained upward trend.

**Business implication:** Higher transaction volume appears to be an important contributor to revenue growth. The dashboard alone does not quantify the separate contributions of order count and average order value.

**Recommendation:** Review revenue as a function of order volume and average order value. Investigate the product categories and customer segments associated with changes in volume before proposing cross-selling or other basket-size interventions.

### 3.2 High delivery completion masks fluctuations in punctuality

**Evidence:** The overall delivery success rate is 97.02%, but the monthly on-time delivery trend falls sharply in early 2018, especially around March.

**Business implication:** Completing most orders does not guarantee a consistently reliable delivery experience.

**Recommendation:** Include both delivery success and punctuality in management monitoring. Investigate months with unusual deterioration rather than relying on the completion rate alone.

### 3.3 Customer reviews and punctuality deteriorate during the same period

**Evidence:** The average review score is 4.09 overall. The monthly review-score trend drops around March 2018, when on-time delivery also weakens.

**Business implication:** The timing warrants investigation into a possible connection between logistics performance and satisfaction.

**Recommendation:** Compare review outcomes by delivery punctuality and, where possible, by month, seller and customer location. Do not infer causality from parallel trend lines alone.

## 4. Sales & Revenue Analysis

![Sales & Revenue Analysis dashboard](../dashboard-development/images/Sales%20%26%20Revenue%20Analysis.png)

### 4.1 Year-over-year growth is positive but decelerating

**Evidence:** Displayed year-over-year revenue growth declines from approximately 240% in February 2018 to around 50% in August 2018. Year-over-year order growth follows a similar pattern, from approximately 275% to around 50%.

**Business implication:** Sales remain above the comparable prior-year months, but the rate of growth is slowing. The pattern may be influenced by the prior-year base and does not, by itself, establish declining demand.

**Recommendation:** Compare absolute monthly revenue, orders and average order value with their prior-year counterparts. Examine customer acquisition and repeat-purchase contributions before assigning a cause to deceleration.

### 4.2 Leading product categories account for substantial sales

**Evidence:** Health & Beauty, Watches & Gifts, Bed Bath Table, Sports & Leisure, and Computer Accessories are among the highest-revenue categories displayed. Health & Beauty is approximately R$1.2M by the chart scale.

**Business implication:** Performance in leading categories matters to overall sales results. Revenue ranking does not reveal margin, returns or profitability.

**Recommendation:** Monitor category-level sales trends and assess margins and operational costs before reallocating promotional or inventory resources.

### 4.3 Credit cards dominate payment value

**Evidence:** Credit cards represent **78.34%** (approximately **R$12.54M**) of recorded payment value; boleto accounts for **17.92%** (approximately **R$2.87M**). Total payment value is approximately **R$16.01M**.

**Business implication:** Credit-card processing is operationally important to payment collection. The chart does not report payment success rates or processing fees.

**Recommendation:** Where payment-operations data are available, monitor card transaction failures, service availability and processing costs; retain suitable alternative payment options.

### 4.4 Seller performance merits deeper investigation

**Evidence:** The Top 10 Sellers by Revenue chart shows unequal contributions among the leading seller IDs.

**Business implication:** Seller-level performance is not uniform, but the chart alone does not establish overall seller concentration or profitability.

**Recommendation:** If seller management is in scope, calculate the leading sellers' share of total revenue and compare service and fulfillment outcomes before proposing targeted interventions.

## 5. Customer & Geographic Analysis

![Customer & Geographic Analysis dashboard](../dashboard-development/images/Customer%20and%20Geographic%20Analysis.png)

### 5.1 São Paulo is the largest customer and revenue market

**Evidence:** São Paulo (SP) has approximately 40,000 customers and more than R$5M in revenue. Rio de Janeiro (RJ) and Minas Gerais (MG) follow in both rankings. São Paulo city leads city-level revenue at approximately R$1.9M, followed by Rio de Janeiro city at approximately R$1.0M.

**Business implication:** A significant share of observed commercial activity is concentrated in major southeastern markets. Absolute totals do not establish relative market penetration, spend per customer or profitability.

**Recommendation:** Monitor SP's commercial and service performance closely, and compare normalized indicators—such as revenue per customer, average order value and late-delivery rate—before prioritizing regional expansion.

### 5.2 Most customers have only one observed purchase

**Evidence:** The customer purchase frequency chart is dominated by customers with one recorded purchase (approximately 93,000 by visual inspection); far fewer customers have multiple recorded purchases.

**Business implication:** Repeat purchasing is uncommon within the observed data. This is not equivalent to a lifetime retention or churn measure, particularly for customers first observed near the end of the period.

**Recommendation:** Conduct cohort-based repeat-purchase analysis with consistent follow-up windows. Test any re-engagement initiatives against measurable repeat-purchase outcomes rather than assuming a specific retention problem.

## 6. Delivery & Logistics Performance

![Delivery & Logistics Performance dashboard](../dashboard-development/images/Delivery%20%26%20Logistics%20Performance.png)

### 6.1 March 2018 shows an exceptional late-delivery spike

**Evidence:** The monthly late-delivery rate rises to approximately **21%** in March 2018, versus approximately 3–8% in many other displayed months.

**Business implication:** Punctuality can deteriorate sharply despite a high overall order-completion rate. The dashboard does not identify the operational cause.

**Recommendation:** Investigate affected orders by seller, state, product characteristics, dispatch timing and carrier data where available. Compare the period with surrounding months and avoid attributing the spike to a single cause without supporting evidence.

### 6.2 Actual delivery time is below estimated delivery time on average

**Evidence:** Previously established overall averages are approximately **12.50 days actual** and **24.37 days estimated**; the displayed monthly comparisons also show actual times below estimates.

**Business implication:** Delivery estimates appear conservative relative to recorded actual durations. However, the two overall averages should be confirmed to use comparable order populations before calculating a formal forecast-error metric.

**Recommendation:** Validate comparable cohorts and assess estimation error by geography, seller and time period. Improve precision only if this can be done without undermining delivery reliability.

### 6.3 High late-delivery counts reflect market size as well as service performance

**Evidence:** SP has approximately 2,300 late deliveries and RJ around 1,700, the highest absolute counts shown.

**Business implication:** Large markets expose more customers to delays in absolute terms, but they are not necessarily the worst-performing markets proportionally.

**Recommendation:** Rank states by late-delivery **rate**, with order-volume context, before determining operational priorities.

### 6.4 Freight cost differs substantially by state

**Evidence:** Roraima (RR), Paraíba (PB), Acre (AC) and Rondônia (RO) are among the higher-cost states displayed, at approximately R$45–R$49 average freight per order.

**Business implication:** Shipping economics vary by geography. Freight charge is not necessarily the company's actual shipping cost or profit impact.

**Recommendation:** Examine freight alongside distance, shipment weight, order value and delivery performance where available; assess optimization opportunities only after considering these drivers.

## 7. Customer Satisfaction & Reviews

![Customer Satisfaction & Reviews dashboard](../dashboard-development/images/Customer%20Satisfaction%20%26%20Reviews.png)

### 7.1 Positive ratings dominate, but one-star reviews are material

**Evidence:** The review-score distribution shows approximately 57,000 five-star reviews, 19,000 four-star reviews and 11,000–12,000 one-star reviews by chart inspection.

**Business implication:** Overall favorable sentiment coexists with a meaningful group of dissatisfied customers.

**Recommendation:** Segment low-score reviews by delivery status, timeliness, seller and product category to identify recurring patterns; review text or complaint reasons if available.

### 7.2 Satisfaction fell during the early-2018 delivery disruption

**Evidence:** Average review score reaches approximately **3.75** in March 2018 before recovering above 4.1 in April. This overlaps with the late-delivery-rate spike.

**Business implication:** The co-movement strengthens the case for investigating logistics as a possible contributor to dissatisfaction, but is not causal evidence.

**Recommendation:** Analyze order-level relationships and control for relevant differences in product, seller, geography and timing where possible.

### 7.3 Delivered orders receive higher average ratings

**Evidence:** Delivered orders average approximately **4.1/5**, while other displayed order-status categories have substantially lower averages, generally around 1.3–2.5.

**Business implication:** Order completion is associated with better customer feedback. Some non-delivered statuses may have small or otherwise non-comparable review populations.

**Recommendation:** Investigate incomplete-order experiences, while displaying counts alongside average ratings before making status-specific decisions.

### 7.4 Delivery punctuality has a substantial association with review scores

**Evidence:** On-time orders average approximately **4.3/5**, compared with **2.6/5** for late orders—an observed difference of about **1.7 points**.

**Business implication:** Punctuality is a strong candidate operational priority for customer-experience improvement. This comparison alone cannot show how much of the score difference is caused by lateness.

**Recommendation:** Track late-delivery rate and average review score together, investigate the lowest-performing cohorts and evaluate whether any operational changes are followed by sustained improvement.

## 8. Prioritized Management Recommendations

| Priority | Recommended action | Evidence motivating action | Suggested monitoring |
|---|---|---|---|
| **High** | Investigate March 2018 delivery disruption and recurring late-delivery patterns | ~21% late-delivery rate in March; review-score decline in same period | Late-delivery rate by month, state and seller; review score by punctuality |
| **High** | Establish a combined fulfillment and customer-experience scorecard | 97.02% delivered, but punctuality and reviews fluctuate; ~4.3 vs ~2.6 average reviews | Delivery success, on-time delivery, late-delivery rate, review score |
| **High** | Diagnose slowing year-over-year sales growth | Revenue and order growth fall toward ~50% by August 2018 | YoY revenue and order growth, monthly order count, average order value |
| **Medium** | Investigate repeat purchasing with cohort analysis | Most customers have one recorded purchase | Repeat-purchase rate by acquisition cohort and observation window |
| **Medium** | Evaluate geographic exposure and normalized regional performance | SP leads customer and revenue totals; regional late counts and freight differ | Revenue/customer, average order value, late-delivery rate, freight by state |
| **Medium** | Review category and payment-channel dependencies | Leading categories contribute substantial revenue; cards account for 78.34% of payment value | Category revenue and margin (if available); payment failures and fees (if available) |

**Priority labels** are analytical judgments based on the dashboards, not a quantified cost–benefit assessment. Final business prioritization would require operational ownership, feasibility, financial impact and additional data.

## 9. Limitations and Further Validation

1. **Observational analysis:** Correlations and coincident trends do not establish causation. The link between lateness and review scores is particularly important to investigate rather than overstate.
2. **Screenshot precision:** Approximate chart values should be confirmed from Power BI measures or exported data before use in formal financial or operational decisions.
3. **Time coverage:** The dashboard observation window is limited; early and late periods may have incomplete coverage or different follow-up opportunities. Year-over-year comparisons are sensitive to the prior-year base.
4. **Different analytical grains:** Orders, items, payments, reviews and customers can have different record counts. Measures must respect their intended grain to avoid duplication.
5. **Revenue versus payments:** Item-price revenue and total recorded payment value are different concepts and must not be directly reconciled as though they should match.
6. **Missing commercial variables:** Profit margin, acquisition cost, campaign exposure, returns and payment-processing costs are not established by these dashboards.
7. **Geographic normalization:** Absolute customer, revenue and late-delivery counts cannot establish per-customer spending, market penetration or late-delivery risk.
8. **Delivery estimate comparison:** Overall actual and estimated delivery averages should be checked for comparable eligible orders before calculating a direct gap.
9. **Review representativeness:** Status-specific review counts and missing-review behavior should be checked before generalizing results to all orders.
10. **Technical QA:** Dashboard visual review has been completed; this report does not claim a fresh independent audit of every DAX measure, relationship and filter interaction.

## 10. Conclusion

The dashboards show an e-commerce business with substantial recorded sales, high delivery completion, concentrated geographic demand and predominantly positive customer reviews. They also reveal slowing year-over-year growth, inconsistent delivery punctuality and a marked association between lateness and lower review scores.

The strongest near-term analytical opportunity is to investigate the delivery disruption and assess its relationship with customer experience, while maintaining attention to revenue drivers and repeat purchasing. The recommendations above are proposed next steps for management consideration—not evidence of completed operational improvements.

## 11. Supporting Project Documentation

- [Main project README](../README.md)
- [Dashboard Development Report](../dashboard-development/DASHBOARD_DEVELOPMENT_REPORT.md)
- [DAX Measures Development and Validation Report](../dax-measures/DAX_MEASURES_REPORT.md)
- [Data Modeling Report](../data-modeling/DATA_MODELING_REPORT.md)
- [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**Optional subsequent deliverable:** An executive PowerPoint presentation summarizing the highest-priority findings, implications and recommendations. This is separate from the completed Markdown analysis and is not required for project completion.
