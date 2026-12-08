# IR Tickets Analytics | WFM Operations Dashboard

> An end-to-end Power BI project analyzing Workforce Management (WFM) Incident Report (IR) tickets: volumes, statuses, team performance, and SLA compliance.

**[View the live report on Power BI]([PASTE_YOUR_POWER_BI_PUBLIC_LINK_HERE](https://app.powerbi.com/view?r=eyJrIjoiNmI0N2Y3YzQtYTYzYy00NGFlLTg5MjgtZTY1Yzc3YzMxOTc5IiwidCI6IjI4NzlmMmQ1LWVlODYtNGUzMi04NjFlLTcyMzgxYjJlOTkzZCJ9&embedImagePlaceholder=true)**

## Table of Contents
- [Project Overview](#project-overview)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Project Workflow](#project-workflow)
- [Data Model](#data-model)
- [Key Performance Indicators](#key-performance-indicators)
- [Dashboard Pages](#dashboard-pages)
- [Key Findings](#key-findings)
- [Author](#author)
- [Repository Structure](#repository-structure)
- [Project Status](#project-status)
- [Project Resources](#project-resources)

## Project Overview

The **IR Tickets Analytics** project analyzes incident report (IR) tickets raised in the IR tool by operations teams and handled by the Workforce Management (WFM) team. Tickets cover issues such as home-setup (HSH) problems, early-leave requests, performance reviews, unplanned meetings, annual leave, and quality coaching.

The project uses a dataset of **228,446 tickets covering January 1 to December 6, 2026**. It turns raw ticket exports into an interactive, multi-page Power BI report that helps WFM leaders track workload, ticket outcomes, team and supervisor performance, and tickets handled outside the SLA.

This project was built **end to end in Power BI by a single analyst**, with no Python or SQL. Power Query handles data preparation, the data model and DAX handle the analytics, and the report layer handles storytelling and navigation.

## Business Questions

1. How many IR tickets are raised, and how does volume change over time (by month and by day)?
2. Which ticket categories and Sub-LOBs generate the most tickets?
3. What share of tickets is handled by the WFM team compared with other teams (GSM)?
4. What is the status split of tickets (Approved, Disapproved, Closed, Pending, Open, Exception)?
5. How is the workload distributed across supervisors, seniors, and team members?
6. Which tickets are still open, and what is their detail?
7. Which tickets are handled after the SLA limit?
8. Is there a difference in ticket volume by gender?

## Dataset

- **Source:** IR tool ticket export (CSV files stored in a SharePoint folder and loaded through Power Query)
- **Coverage:** January 1 – December 6, 2026
- **Volume:** 228,446 unique tickets, 35 raw columns, 3 request types, 28 categories, and 178 sites
- **Data type:** Internal operational ticket data (ticket details, status, category, LOB, site, time stamps, editor)
- **Reference tables:** Site-to-supervisor mapping, team members, seniors, and LOB filter list (small lookup tables built inside Power Query)

> **Data note:** December 2026 is a partial month (data ends on December 6). The data is internal company data, so **the raw data and the `.pbix` file are not published in this repository**. The report is shared only through the public Power BI link below.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Power Query (M) | Data loading from SharePoint, cleaning, type conversion, merging lookup tables |
| Power BI Desktop | Data modeling, DAX measures, report design |
| DAX | KPI measures, contribution percentages, SLA logic |
| Power BI Service | Publishing and sharing the report |
| Git & GitHub | Version control and documentation |

## Project Workflow

| Phase | Description | Tools | Status |
|---|---|---|---|
| 1. Data Collection | Connect to the SharePoint folder holding the IR ticket export | Power Query | Completed |
| 2. Data Cleaning | Combine files, set data types, remove duplicates and blank rows, build lookup tables | Power Query | Completed |
| 3. Data Modeling | Link tickets to sites and team members, create date helper columns | Power BI | Completed |
| 4. DAX Measures | 30 measures for volumes, statuses, contribution %, WFM vs GSM split, and SLA | DAX | Completed |
| 5. Report Design | 7 pages: 3 main dashboards, 3 detail pages, 1 tooltip page; bookmarks and navigation buttons | Power BI | Completed |
| 6. Publishing | Publish to Power BI Service and share a public report link | Power BI Service | Completed |
| 7. Insights | Summarize findings and document the project | Documentation | Completed |

## Data Model

The model has one main fact table and several lookup tables:

- **Fact table:** `IR_Data` (one row per ticket)
- **Lookups:** `Data_Site` (site, LOB, Sub-LOB, senior, supervisor), `Dim_Team` (team members and their IR user names), `Seniors`, `LOB_Filter`
- **Measures table:** `Daxs` (all 30 DAX measures)

**Relationships**

| From | To | Type |
|---|---|---|
| `IR_Data[Sub_LOB]` | `Data_Site[Sup_Site]` | Many-to-one, single direction |
| `IR_Data[last_edit_by]` | `Dim_Team[IR_Users]` | Many-to-one, single direction |

**Calculated columns on `IR_Data`:** `Added_Date`, `LastEdit_Date`, `Day`, `Month Num`, `Month Name Add`, `Month Name Edit`, `Category Group`.

## Key Performance Indicators

| KPI | Definition (DAX measure) |
|---|---|
| Total Tickets | Distinct count of ticket IDs (`Total TKTs`) |
| WFM Tickets | Distinct tickets whose Sub-LOB is mapped to a WFM senior (`Total Data TKTS`) |
| GSM Tickets / WFM Tickets % | Tickets edited by users outside the WFM team, and WFM share of all handled tickets |
| Avg Tickets per Employee | WFM tickets divided by distinct editors (`Avg Tickets per Employee`) |
| Ticket Status Counts | Approved, Disapproved, Closed, Open, Pending, Exception |
| Status Distribution % | Share of each status out of total tickets |
| Team / Senior / Employee Contribution % | Share of tickets handled by each team member, senior, or employee |
| Category %, Site %, LOB %, Sub-LoB % | Share of tickets by category, site, LOB, and Sub-LOB |
| Female % / Male % | Ticket share by gender |
| Tickets After 2 Hours | Tickets whose last edit happened more than 2 hours after creation |
| Tickets After SLA | Tickets handled after the SLA limit: more than 6 hours for the "HSH EC" sub-category, more than 2 hours for all others |

## Dashboard Pages

| # | Page | Type | Content |
|---|---|---|---|
| 1 | **Over All** (WFM Operations) | Main (landing page) | KPI cards, total tickets by day, ticket status, tickets by gender, top 10 categories, top 10 Sub-LOBs, month filter, navigation buttons |
| 2 | **Supervisor Performance** | Main | Status cards, daily ticket and status trends, ticket volume by category, status distribution, team members chart, team contribution %, supervisor/LOB/month/day filters |
| 3 | **Senior Performance** | Main | Same layout as page 2, analyzed per senior and team member |
| 4 | **TKTs_Info** | Drill-through | Ticket-level detail (ID, category, team member, status, date) |
| 5 | **Open_TKTs_Info** | Detail | Detail of tickets still open |
| 6 | **Exceeded Time line** | Drill-through | Tickets handled after the SLA, by senior, LOB, category, and team member |
| 7 | **Senior Des** | Tooltip | Tickets by senior and status, shown on hover |

All pages share one design: a consistent layout, custom icons, reset-filter buttons, and 12 bookmarks that drive navigation and view switching. The canvas size is 1920 x 1080.

### Screenshots

| Over All | Supervisor Performance |
|---|---|
| ![Over All](images/01_over_all.png) | ![Supervisor Performance](images/02_supervisor_performance.png) |

| Senior Performance | Open Tickets Detail |
|---|---|
| ![Senior Performance](images/03_senior_performance.png) | ![Open Tickets Detail](images/04_open_tickets_info.png) |

## Key Findings

Figures below are for **WFM tickets (179,723 of 228,446 total)** through December 6, 2026.

- About **79%** of all tickets are handled by the WFM team.
- **75% Approved** and **22% Disapproved**. Closed, Exception, Open, and Pending together are under 3%.
- **HSH Problem** is the largest category (about 39% of tickets), followed by Performance review and Early leave request.
- Monthly volume peaks in **May** (about 24 thousand tickets), with about **529 tickets per day** on average.
- About **65%** of tickets come from female employees and **35%** from male employees.
- About **15%** of tickets are handled after the SLA limit, which flags where follow-up is needed.

## Author

| Name | Role |
|---|---|
| Eslam Magdy | Data Analyst: data preparation, data modeling, DAX, report design, and publishing (sole contributor) |

## Repository Structure

```text
IR-Tickets-Analytics-2026/
│
├── images/
│   ├── 01_over_all.png
│   ├── 02_supervisor_performance.png
│   ├── 03_senior_performance.png
│   └── 04_open_tickets_info.png
│
├── docs/
│   ├── DAX_Measures.md               # All 30 DAX measures with explanations
│   └── Data_Dictionary.md            # Tables and columns description
│
├── .gitignore
└── README.md
```

> The `.pbix` file and raw ticket data are **not** committed because they contain internal company and employee information. Add `*.pbix`, `*.csv`, and `*.xlsx` to `.gitignore`.

## Project Status

**Current status:** Completed

- [x] Data collection
- [x] Data cleaning (Power Query)
- [x] Data model and relationships
- [x] DAX measures
- [x] Report pages, navigation, and tooltips
- [x] Publishing to Power BI Service
- [x] Insights and documentation

## Project Resources

- **Live report (Power BI, public link):** [Open the report](https://app.powerbi.com/view?r=eyJrIjoiNmI0N2Y3YzQtYTYzYy00NGFlLTg5MjgtZTY1Yzc3YzMxOTc5IiwidCI6IjI4NzlmMmQ1LWVlODYtNGUzMi04NjFlLTcyMzgxYjJlOTkzZCJ9&embedImagePlaceholder=true)

---

*Final version of the project, December 2026.*
