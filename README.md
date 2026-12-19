# Supplier-Reliability-and-Procurement-Performance-Analysis-at-Kenco-Group-USA
Power BI and DAX-driven supplier performance analytics, exposing delivery and quality risks, identifying underperforming suppliers, and translating insights into actionable procurement strategies to improve delivery reliability and strengthen supply chain resilience.

# Supplier Reliability & Procurement Performance Analysis
## Power BI | Supply Chain Analytics | Procurement Intelligence
Project by Segun Lawal

# Executive Summary
The primary procurement challenge is not order completion, but delivery reliability.
An analysis of 1,975 purchase orders, following the removal of 25 duplicate records, reveals significant gaps in supplier delivery performance.
Although 86.5% of purchase orders reached Delivered status, on-time delivery stands at 50%, while On-Time In-Full (OTIF) performance is only 45%.
Actual supplier lead times exceed expectations by 14.12%, with an average delivery delay of 5.38 days.
These findings highlight opportunities to strengthen supplier accountability, improve procurement planning and reduce operational disruption through targeted, data-driven interventions.

# Business Problem
Kenco depends on 24 suppliers to deliver products across six categories, ensuring timely, complete, and specification-compliant shipments to five warehouses. Late or incomplete deliveries, as well as defects, disrupt warehouse operations and negatively impact downstream service levels, inventory availability, and cost efficiency. Leadership requires insight into the primary suppliers, shipping methods, and causes of delays to prioritize corrective actions effectively.
Scope: 2,000 synthetic purchase orders, Jan 2024 to Oct 2025. After removing 25 duplicates in Power Query, 1,975 POs were analysed (1.08M units ordered, 1.00M received).

Kenco . Unreliable lead times, late deliveries,. Without clean, structured data on these issues, leadership cannot objectively rank suppliers, find underperformers or make informed procurement decisions.

# Project Overview

This project leverages Power BI, Power Query, and DAX to evaluate supplier reliability, delivery performance, lead-time efficiency, and product quality within a simulated Kenco Group USA supply chain environment.

Using 1,975 validated procurement records, the analysis identifies supplier performance gaps, delivery delays, fulfilment challenges, and operational risks.

The objective is to transform procurement data into actionable insights that strengthen supplier evaluation, prioritises supplier interventions, improve procurement planning, optimise delivery reliability, support data-driven supply chain decisions and build a more resilient and efficient supply chain.

# Data Preparation & Methodology

Dataset: 2,000 synthetic procurement records
Validated reporting population: 1,975 purchase orders

# Tools: · Excel · Power BI · Power Query · DAX

The analysis involved:
•	Identifying and removing 25 duplicate records.
•	Standardising procurement data and order classifications.
•	Developing a dimensional data model.
•	Creating DAX measures for delivery, fulfilment, quality and lead-time performance.
•	Developing interactive dashboards to identify supplier-level performance gaps.

# Approach: 
I cleaned, validated, analysed and visualised 2,000 synthetic procurement records (1,975 unique POs after removing 25 duplicates) in Power BI. The work covers four areas:
Delivery reliability: on-time delivery, OTIF, late orders and average delay
Lead-time consistency: expected vs actual lead time by supplier and month
Product quality: defect rates by supplier and shipping mode
Order fulfilment: received vs ordered quantity and order status

# Headline finding: 
Only 45% of orders arrive on time and in full, against an industry standard of 98%+. Six suppliers drive most of the delays and defects.

# Business value: 
The analysis supports better supplier selection, procurement planning, delivery reliability and overall supply chain efficiency, and ends with prioritised, executive-ready recommendations.

# Headline KPIs
| **Metric** | **Result** | **Target** | **Verdict** |
|---|---:|---:|---|
| **OTIF Rate** | **45%** | 98%+ | Critical performance gap |
| **On-Time Delivery** | **50%** | 98%+ | Critical gap (909 late orders) |
| **Average Delay** | **5.38 days** | Minimal | Unacceptable delay |
| **Lead-Time Variance** | **14.12%** (12.00 vs. 10.51 days) | Near 0% | Systematic lead-time deviation |
| **Order Fulfilment Rate** | **92%** | 98%+ | Below target |
| **Defect Rate** | **2%** (32K defective units)* | Lower | Requires improvement |
| **Quality Score** | **98** | N/A | Strong |
| **Supplier Performance Score** | **75.38** | N/A | Mid-range


# Key Findings & Business Insights

## Finding 1: 

## Delivery Reliability Is the Primary Performance Gap
Of the 1,811 orders classified by delivery timeliness, 909 were late, representing approximately 50.2%.

Delivery reliability is the core failure
•	909 of 1,975 POs were late, which is 46% of all POs and 50% of orders with a delivery outcome.
•	Despite strong order completion of 92%, OTIF performance remains at only 45% against an industry benchmark of 98%+. 
•	Order fulfilment (92%) and fill rate (98%) are healthy. Suppliers deliver the goods, but not on schedule.
•	76K units (7%) were ordered but not received.

##### Business implication: Unreliable delivery commitments create potential risks to replenishment planning, inventory availability and warehouse scheduling.
##### Recommendation: Prioritise on-time delivery and OTIF performance in supplier evaluations, supported by corrective-action plans for recurring failures

## Finding 2: Supplier Lead Times Exceed Procurement Expectations
Actual lead times average 12 days, compared with 10.51 expected.
The largest reported supplier-level deviations are:

### Supplier performance splits sharply

| **Group** | **Suppliers** | **Evidence** |
|---|---|---|
| **Reliable** | Alder, Foxridge, Keystone | On-time delivery rates of 92%, 89% and 87%, respectively. Defect rates range from 0% to 1%. Lead times average 2 days below expectations. |
| **Critical Watchlist** | Elm, Oak, Timber, Juniper, Northfield, Ironwood | Each supplier appears in both the lead-time and defect performance rankings (see Sections 3.3 and 3.4). |
| **Middle Performers** | Granite, Lark, Briar | On-time delivery rates of 66%, 62% and 54%, respectively. Performance remains inconsistent, with scope for improvement. |

•	Elm is the weakest overall: 25% on-time, 75% late, 62% lead-time variance, and 4% to 6% defects.
•	Juniper delivers on time only 23% of the time and averages 5 days late.
•	Oak has the highest share of fully delivered POs (93.59%) but the worst lead-time variance (84.72%) and a 4% defect rate. Completion rate alone hides poor reliability.

Lead time: five suppliers drive the variance
| **Supplier** | **Expected Lead Time (Days)** | **Actual Lead Time (Days)** | **Lead-Time Variance** |
|---|---:|---:|---:|
| Oak | 7.00 | 12.93 | **84.72%** |
| Northfield | 6.00 | 10.15 | **69.25%** |
| Elm | 9.00 | 14.61 | **62.34%** |
| Timber | 12.00 | 18.64 | **55.30%** |
| Driftwood | 8.00 | 11.03 | **37.86%** |

Highest share of POs fully delivered: Oak 93.59%, Elm 91.36%, Cedar 90.79%, Pinecrest 90.53%, Northfield 89.87%. Lowest: Keystone 78.26%, Ironwood 79.41%, Union 80.00%.


The monthly trend also shows a sharp increase in average lead-time deviation between August and October 2025.
Business implication: Inaccurate lead-time assumptions can weaken procurement scheduling and replenishment decisions.

### Recommendation: Investigate the monthly spike, validate supplier commitments against actual receipt histories and revise planning assumptions where justified.





