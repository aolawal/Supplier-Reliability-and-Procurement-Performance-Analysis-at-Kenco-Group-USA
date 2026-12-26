# Supplier-Reliability-and-Procurement-Performance-Analysis-at-Kenco-Group-USA
Power BI and DAX-driven supplier performance analytics, exposing delivery and quality risks, identifying underperforming suppliers, and translating insights into actionable procurement strategies to improve delivery reliability and strengthen supply chain resilience.

# Supplier Reliability & Procurement Performance Analysis
## Power BI | Supply Chain Analytics | Procurement Intelligence
Project by Segun Lawal

# Executive Summary
The primary procurement challenge is not order completion, but delivery reliability.
- An analysis of 1,975 purchase orders, following the removal of 25 duplicate records, reveals significant gaps in supplier delivery performance.
- Although 86.5% of purchase orders reached Delivered status, on-time delivery stands at 50%, while On-Time In-Full (OTIF) performance is only 45%.
- Actual supplier lead times exceed expectations by 14.12%, with an average delivery delay of 5.38 days.
- These findings highlight opportunities to strengthen supplier accountability, improve procurement planning and reduce operational disruption through targeted, data-driven interventions.

# Business Problem
Kenco depends on 24 suppliers to deliver products across six categories, ensuring timely, complete, and specification-compliant shipments to five warehouses. Late or incomplete deliveries, as well as defects, disrupt warehouse operations and negatively impact downstream service levels, inventory availability, and cost efficiency. 

Leadership requires insight into the primary suppliers, shipping methods, and causes of delays to prioritize corrective actions effectively.
Scope: 2,000 synthetic purchase orders, Jan 2024 to Oct 2025. 
After removing 25 duplicates in Power Query, 1,975 POs were analysed (1.08M units ordered, 1.00M received).

Kenco . Unreliable lead times, late deliveries,. Without clean, structured data on these issues, leadership cannot objectively rank suppliers, find underperformers or make informed procurement decisions.

# Project Overview

This project leverages Power BI, Power Query, and DAX to evaluate supplier reliability, delivery performance, lead-time efficiency, and product quality within a simulated Kenco Group USA supply chain environment.

Using 1,975 validated procurement records, the analysis identifies supplier performance gaps, delivery delays, fulfilment challenges, and operational risks.

The objective is to transform procurement data into actionable insights that strengthen supplier evaluation, prioritises supplier interventions, improve procurement planning, optimise delivery reliability, support data-driven supply chain decisions and build a more resilient and efficient supply chain.

# Data Preparation & Methodology

Dataset: 2,000 synthetic procurement records
Validated reporting population: 1,975 purchase orders

Tools: · Excel · Power BI · Power Query · DAX

The analysis involved:
•	Identifying and removing 25 duplicate records.
•	Standardising procurement data and order classifications.
•	Developing a dimensional data model.
•	Creating DAX measures for delivery, fulfilment, quality and lead-time performance.
•	Developing interactive dashboards to identify supplier-level performance gaps.

# Approach: 
I cleaned, validated, analysed and visualised 2,000 synthetic procurement records (1,975 unique POs after removing 25 duplicates) in Power BI. The work covers four areas:
- Delivery reliability: on-time delivery, OTIF, late orders and average delay
- Lead-time consistency: expected vs actual lead time by supplier and month
- Product quality: defect rates by supplier and shipping mode
- Order fulfilment: received vs ordered quantity and order status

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
- 909 of 1,975 POs were late, which is 46% of all POs and 50% of orders with a delivery outcome.
- Despite strong order completion of 92%, OTIF performance remains at only 45% against an industry benchmark of 98%+. 
- Order fulfilment (92%) and fill rate (98%) are healthy. Suppliers deliver the goods, but not on schedule.
-76K units (7%) were ordered but not received.

## Business implication: 
Unreliable delivery commitments create potential risks to replenishment planning, inventory availability and warehouse scheduling.

## Recommendation: 
Prioritise on-time delivery and OTIF performance in supplier evaluations, supported by corrective-action plans for recurring failures

## Finding 2: Supplier Lead Times Exceed Procurement Expectations
- Actual lead times average 12 days, compared with 10.51 expected.
- The largest reported supplier-level deviations are:

### Supplier performance splits sharply

| **Group** | **Suppliers** | **Evidence** |
|---|---|---|
| **Reliable** | Alder, Foxridge, Keystone | On-time delivery rates of 92%, 89% and 87%, respectively. Defect rates range from 0% to 1%. Lead times average 2 days below expectations. |
| **Critical Watchlist** | Elm, Oak, Timber, Juniper, Northfield, Ironwood | Each supplier appears in both the lead-time and defect performance rankings (see Sections 3.3 and 3.4). |
| **Middle Performers** | Granite, Lark, Briar | On-time delivery rates of 66%, 62% and 54%, respectively. Performance remains inconsistent, with scope for improvement. |

- Elm is the weakest overall: 25% on-time, 75% late, 62% lead-time variance, and 4% to 6% defects.
- Juniper delivers on time only 23% of the time and averages 5 days late.
- Oak has the highest share of fully delivered POs (93.59%) but the worst lead-time variance (84.72%) and a 4% defect rate. Completion rate alone hides poor reliability.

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

## Recommendation: 
Investigate the monthly spike, validate supplier commitments against actual receipt histories and revise planning assumptions where justified.


## Finding 3: Delivery Delays Require Targeted Intervention

The 909 late orders were evenly distributed across the following recorded 5 Delay reasons:

| **Cause** | **Orders** | **Share** | **Supplier Controllability** |
|---|---:|---:|---|
| Capacity Constraint | 189 | 21% | Yes |
| Weather | 188 | 21% | No |
| Material Shortage | 185 | 20% | Yes |
| Carrier Delay | 170 | 19% | Partly (carrier management) |
| Production Backlog | 165 | 18% | Yes |
| Not Stated | 12 | 1% | Unknown |

About 59% of late orders trace to supplier-side constraints (capacity, materials, backlog). No single cause dominates, so this is a planning and governance problem, not a one-off event.

## Absolute Delay Days:
Timber (7 days), Oak (6), Elm (6), Juniper (5), Northfield (4) and Ironwood (4) are the worst. Five suppliers (Foxridge, Alder, Union, Pinecrest, Keystone) deliver about 2 days ahead of expectation.

## Business implication: 
Delivery delays arise across several recorded categories, requiring differentiated operational responses.

## Recommendation:
- Strengthen supplier capacity and material-availability planning.
- Review carrier performance and contingency arrangements.
- Introduce earlier escalation of production delays.
- Investigate the 12 unclassified late orders.


## Finding 4: Supplier Performance Requires Risk-Based Evaluation
- Supplier performance varies significantly.
- Suppliers requiring priority investigation:

| **Supplier** | **On-Time Delivery** | **OTIF** |
|---|---:|---:|
| Juniper | 23% | 19% |
| Elm | 25% | 23% |
| Ironwood | 33% | 27% |

Conversely, Alder demonstrates stronger performance, with 92% on-time delivery and 86% OTIF.
Business implication: Procurement decisions based solely on completed orders may overlook suppliers with persistent delivery failures.

## Recommendation: 
Introduce supplier scorecards combining punctuality, OTIF, fulfilment, quality and operational criticality.

# Finding 5: Product Quality and Shipping Performance Require Attention

The supplier-quality analysis revealed that:
- Defect rates:	Oak, Elm, Timber and Juniper had 4% defect rates while Ironwood, Northfield, York, Summit and Driftwood had 3% defect rate.
- Shipping Mode: Parcel had the highest defect rate (4%), while LTL and FTL are 3%.
- Lead Time Variance: FTL hds the highest lead-time variance (15.58%), ahead of Parcel (13.45%) and LTL (13.31%)

## Business implication: 
Supplier quality and shipping performance may contribute to additional receiving, inspection and replenishment challenges.

## Recommendation: 
Conduct targeted supplier quality reviews, investigate Parcel-related defects and examine FTL lead-time performance.


# Finding 6: Order Fulfilment Remains an Improvement Opportunity
The analysis shows:
- 92% order fulfilment
- 93% quantity receipt rate
- 144 partially delivered orders
- 53 open orders

# Business implication: 
Outstanding and incomplete orders create potential inventory availability and procurement follow-up risks.

### Bottom line: 
Fewer than half of Kenco's purchase orders arrive on time and in full. The failure is not one bad supplier. It is a delivery system with no consistently enforced standard. A small group of suppliers drives most of the damage, and three suppliers prove the target is achievable.

# Recommendation: 
Introduce outstanding-quantity monitoring, prioritise critical purchase orders and strengthen supplier fulfilment commitments

| **Priority** | **Action** | **Why** | **Owner** |
|---|---|---|---|
| 1 | Place the six high-risk suppliers on formal improvement plans with monthly reviews and risk-based scorecards. | They feature across late delivery, lead-time variability and defect rankings. | Procurement |
| 2 | Enforce delivery and quality SLAs, supported by incentives, penalties and a proposed 98%+ OTD target. | Current OTD of 50% highlights a critical reliability gap. | Procurement / Legal |
| 3 | Re-baseline supplier lead times, strengthen demand planning and allocate appropriate volumes to reliable suppliers. | Unrealistic lead times increase stock-out, expediting and disruption risks. | Supply / Demand Planning |
| 4 | Address supplier bottlenecks through capacity commitments, material checks and backlog monitoring. | Capacity, material shortages and production backlogs account for 59% of recorded delays. | Supplier Management |
| 5 | Strengthen carrier and shipping-mode controls through performance reviews, SLAs and packaging standards. | FTL has the highest lead-time variance (15.58%); Parcel has the highest defect rate (4%). | Logistics |
| 6 | Improve quality inspections, defect prevention and monitoring of partial and outstanding deliveries. | Approximately 32K defective units and 92% fulfilment highlight improvement opportunities. | Quality / Operations |
| 7 | Mandate delay-reason capture, investigate the September–October 2025 variance spike and automate risk alerts. | Better visibility enables earlier intervention and more effective root-cause analysis. | Analytics / Operations |

# Implementation Priorities

## Days 1–30: Establish Accountability
- Validate KPI calculations and supplier performance baselines.
- Investigate recurring delivery failures.
- Initiate corrective-action reviews for priority suppliers.

## Days 31–60: Address Operational Weaknesses
- Review supplier lead-time commitments.
- Investigate the August–October lead-time spike.
- Strengthen delivery planning and supplier quality controls.

## Days 61–90: Measure Improvement
- Review supplier performance against agreed targets.
- Evaluate corrective-action effectiveness.
- Escalate persistent supplier failures.
- Consider alternative sourcing where operational risk justifies intervention.

# Dashboard Overview
Five Power BI pages, each filterable by year, month, warehouse, product category, supplier and shipping mode:

| **Dashboard Page** | **Purpose** |
|---|---|
| Supplier Reliability & Delivery Performance I | Executive KPI overview, order status, delay reasons, warehouse and product category performance. |
| Supplier Reliability & Delivery Performance II | Supplier-level order status and delivery distribution. |
| Supplier Reliability & Delivery Performance III | Supplier scorecard covering order volumes, quantities received, on-time delivery, delays, fulfilment, defects and OTIF. |
| Lead-Time Reliability Analysis | Expected vs. actual lead times, supplier-level variance and monthly performance trends. |
| Supplier Quality & Order Fulfilment | Defect rates by supplier and shipping mode, alongside lead-time variance by shipping mode. |


<img width="922" height="523" alt="image" src="https://github.com/user-attachments/assets/1b282ec1-9127-413a-a114-aa5acc9ca193" />


<img width="926" height="522" alt="image" src="https://github.com/user-attachments/assets/12ecad9e-f083-4554-b2a9-62df379c70b6" />


<img width="920" height="523" alt="image" src="https://github.com/user-attachments/assets/d8e4d8b5-3024-4fe3-a690-fe8365a24ad5" />


<img width="926" height="520" alt="image" src="https://github.com/user-attachments/assets/1bd4227f-5646-4249-92d6-f713d46d15f4" />


<img width="920" height="524" alt="image" src="https://github.com/user-attachments/assets/e98821e0-193d-4dec-8eaf-fd3ac94f804a" />


# Executive Conclusion
The findings demonstrate that supplier reliability, rather than purchase-order completion alone, is the critical priority for improving procurement performance and strengthening supply chain resilience.

With approximately half of eligible orders delivered late, OTIF performance at just 45%, and actual lead times consistently exceeding expectations, the analysis exposes significant weaknesses in delivery reliability, supplier accountability and procurement planning.

Management must move beyond retrospective performance monitoring to proactive supplier risk management. This requires prioritising underperforming suppliers, addressing recurring delivery bottlenecks, strengthening quality controls and introducing risk-based supplier evaluations supported by clear accountability and measurable improvement targets.

The proposed 90-day action plan provides a practical framework to close these performance gaps, improve delivery reliability, optimise procurement decisions and reduce operational exposure.

Ultimately, supplier performance should not be measured simply by whether an order is completed, but by whether the right materials arrive on time, in full and to the required quality standards.

A completed purchase order closes a transaction. Dependable supply protects the operation.

Tools: Power BI · Power Query · DAX | Author: Segun | Dataset: Kenco_Supplier_Performance_Data.csv (synthetic)

# Please Note : 
This analysis uses synthetic procurement data for a simulated supply chain scenario. Findings are based on the supplied dashboards and should not be interpreted as actual Kenco Group performance.


