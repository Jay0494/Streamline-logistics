# Streamline Logistics Solutions — Delivery Performance & Root Cause Analysis

[Dashboard link](https://app.powerbi.com/view?r=eyJrIjoiMmExN2UyNzMtODVlOS00ZmY2LWIzNjgtNGRmOWIxNDI1MTNlIiwidCI6ImIyMTFiMjkwLWFkNzUtNGJlNC1iZDk3LWI5Y2MxZDlmMzdlZCJ9)

## Project Overview

This project was conducted as part of a logistics performance consulting engagement through DataIntell Analytics.

Streamline Logistics Solutions was experiencing persistent delivery delays, increasing SLA breaches, rising operational costs, and declining customer satisfaction despite implementing logistics optimization strategies.

The objective of this project was to investigate the operational causes behind the delivery failures and determine whether the issues were driven by workload imbalance, order volume, route inefficiencies, or deeper systemic operational constraints.

---

# Business Problem

The company faced several operational challenges:

* Growing order backlogs
* Severe delivery delays
* Increasing customer complaints
* Rising overtime and expedited shipping costs
* Poor customer visibility into delivery status
* Declining SLA compliance

A major challenge during the engagement was the absence of a mature data infrastructure.

Operational processes were poorly documented, historical records were fragmented, and there was no centralized reporting system capable of supporting operational analysis.

To establish an analytical baseline, logistics operations were monitored between March 1st and March 8th, where delivery activity was manually captured and stored in Excel.

---

# Project Objectives

The analysis aimed to:

* Measure delivery performance against SLA targets
* Identify operational bottlenecks driving delays
* Evaluate workload distribution across drivers and zones
* Determine whether order volume influenced SLA breaches
* Analyze route and zone-level performance
* Build interactive Power BI dashboards for operational visibility

---

# Tools & Technologies

| Tool        | Purpose                                  |
| ----------- | ---------------------------------------- |
| Excel       | Operational data collection              |
| Power Query | Data cleaning and transformation         |
| Power BI    | Data modelling and dashboard development |
| DAX         | KPI calculations and performance metrics |

---

# Data Preparation Process

The workflow followed the following stages:

1. Operational delivery data was collected in Excel
2. Raw data was imported into Power Query
3. Missing values and inconsistencies were cleaned
4. Data relationships were modelled in Power BI
5. DAX measures were created for KPI analysis
6. Interactive dashboards were developed for operational monitoring

---

# Dashboards Developed

## 1. Delivery Performance Overview

Focused on:

* SLA compliance
* Delivery delay severity
* Customer satisfaction
* Operational trends over time

## 2. Performance Breakdown

Focused on:

* Delivery performance by zone
* Delivery performance by route
* Workload distribution analysis
* Delay rate trends

## 3. Root Cause Analysis

Focused on:

* Systemic operational inefficiencies
* Delay contribution analysis
* Driver performance comparison
* Identification of structural delivery constraints

---

# Key KPIs

| KPI                    | Result   |
| ---------------------- | -------- |
| On-Time Delivery Rate  | 3.1%     |
| Delayed Delivery Rate  | 96.9%    |
| SLA Breach Rate        | 68.5%    |
| Average Delivery Time  | 152 mins |
| Customer Satisfaction  | 32.7%    |
| Orders Delivered       | 1,500+   |
| Longest Delivery Delay | 29 mins  |
| SLA Performance Gap    | 32 mins  |

---

# Key Insights

## 1. Delivery Failures Were Systemic

Delivery delays remained consistently high across all routes and delivery zones.

### Delay Rate by Zone
<img width="436" height="236" alt="image" src="https://github.com/user-attachments/assets/ff5fb2e4-7f40-4c3f-a526-0a5a1e45b078" />

* Zone 1: 96.2%
* Zone 2: 97.7%
* Zone 3: 96.9%

### Delay Contribution by Route
<img width="403" height="262" alt="image" src="https://github.com/user-attachments/assets/cabae77d-0b87-4888-b7e8-e8555d11996d" />

* Route contributions remained evenly distributed between 19% and 21%

This indicated that operational inefficiencies were systemic rather than isolated to specific locations or routes.

---

## 2. Workload Imbalance Was Not the Root Cause
<img width="1770" height="733" alt="image" src="https://github.com/user-attachments/assets/49476719-e97d-49c1-9e20-7f4433243232" />

Driver workload remained relatively balanced across all zones:

* Zone 1: 5.3 orders per driver
* Zone 2: 5.2 orders per driver
* Zone 3: 4.6 orders per driver

This eliminated workload imbalance as the primary operational bottleneck.

---

## 3. SLA Breaches Were Not Strongly Influenced by Order Volume
<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/58dd7721-5d88-4acf-bc12-9b1041ccb8d7" />

Trend analysis showed that lower order volumes did not improve delivery performance.

Example:

* Orders dropped from 210 to 177 on March 4th
* Delay rate still increased to 98.3%

This demonstrated that operational inefficiencies persisted regardless of demand fluctuations.

---

## 4. Temporary Operational Interventions Were Unsustainable

Management interventions briefly improved SLA performance on March 3rd and March 6th.

However:

* Minimum SLA breach rate still remained above 64%

This indicated that operational responses were reactive rather than structurally effective.

---

## 5. Operational Constraints Existed Across the Entire Delivery System
<img width="859" height="512" alt="image" src="https://github.com/user-attachments/assets/11bcdf9c-a0c9-40e5-9c05-130cff48dc13" />

Even top-performing drivers experienced significant delays across multiple routes.

This suggested that:

* Driver capability was not the dominant issue
* The operational system itself constrained efficiency

The analysis pointed toward deeper inefficiencies involving:

* Dispatch coordination
* Route sequencing
* Fulfillment timing
* Operational workflow execution

---

# Recommendations

Based on the analysis, the following recommendations were proposed:

* Implement real-time SLA monitoring dashboards
* Standardize backlog escalation procedures
* Improve operational workflow documentation
* Investigate dispatch and fulfillment bottlenecks
* Introduce automated customer tracking updates
* Establish operational performance scorecards

---

# Outcome

This project transformed fragmented operational records into a structured analytical reporting framework capable of supporting operational decision-making.

The analysis successfully demonstrated that:

* Delivery failures were systemic
* Workload imbalance was not the primary issue
* SLA breaches persisted independently of order volume
* Existing interventions lacked sustainability

The resulting Power BI dashboards provided management with a centralized operational monitoring system for identifying delivery instability and supporting future optimization initiatives.
