# L1 Service Desk – SLA & TAT MIS Tracker

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![MIS Reporting](https://img.shields.io/badge/MIS_Reporting-1F4E78?style=for-the-badge)
![ITSM Operations](https://img.shields.io/badge/ITSM_Service_Desk-0052CC?style=for-the-badge)

## Project Overview

An automated, 4-sheet **Microsoft Excel MIS Tracker and Executive Scorecard** designed for **B2B L1 Technical Service Desk** operations. The workbook tracks multi-channel end-user incidents (**Call, Portal, Email, Chat**), enforces **P1–P4 SLA compliance** against Statement of Work (**SoW**) targets, calculates **Turnaround Time (TAT)** and **First Contact Resolution (FCR)**, and surfaces escalation bottlenecks for continuous process improvement.

---

## Dashboard Preview

![L1 Service Desk MIS Scorecard](dashboard_preview.png)


## Workbook Architecture

| Sheet Name | Purpose |
| :--- | :--- |
| `SLA_Reference` | Centralized P1–P4 priority lookup table defining contractual target resolution hours. |
| `Raw_Ticket_Log` | Structured Excel Table (`TicketLog`) capturing incident timestamps, channels, categories, escalations, and automated formula-driven KPIs. |
| `Pivot_Helper` | Multi-dimensional Pivot Tables aggregating SLA status by priority, ticket volume by channel, escalation rates by issue category, and analyst TAT performance. |
| `MIS_Scorecard` | Executive KPI summary view displaying real-time operational health metrics aligned with client SoW reporting. |

---

## SLA Matrix (`SLA_Reference`)

| Priority Level | Target SLA (Hours) |
| :--- | :---: |
| **P1 - Critical** | 2 |
| **P2 - High** | 4 |
| **P3 - Medium** | 8 |
| **P4 - Low** | 24 |

---

## Key Formulas & Automation

* **Turnaround Time (`TAT_Hours`):** Dynamically computes resolution duration in hours for closed tickets while leaving open tickets blank.
  ```excel
  =IF(TicketLog[[#This Row],[Status]]="Resolved", ROUND((TicketLog[[#This Row],[Resolved_Timestamp]]-TicketLog[[#This Row],[Created_Timestamp]])*24, 2), "")
