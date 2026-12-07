# Enterprise Helpdesk & Telecom NOC Operations

**Power BI · Interactive HTML Dashboard · Power Query · DAX · Operations Analytics · AI-Assisted Insights**

This consolidated portfolio project brings together two related service-operations disciplines: enterprise helpdesk ticket management and telecommunications NOC performance reporting.

## Interactive Dashboard

**[Open the Interactive Helpdesk Dashboard →](./interactive-dashboard.html)**

The interactive HTML dashboard is a client-facing portfolio prototype with a 16:9 report canvas, expandable navigation, client branding placeholder, date filters, and two report pages.

### Page 1 — Executive Dashboard

- Total ticket volume and monthly-over-month movement
- Monthly, weekly, and daily trend selector
- Priority distribution
- Issue-area distribution and average resolution time
- SLA breach volume and SLA met percentage
- Ticket volume by issue area
- Most common support requests
- Workload by support team
- Three AI-style insight panels for ticket demand, service efficiency, and workload/attention

### Page 2 — Ticket Details

- Total tickets
- Open tickets
- Closed tickets
- Mean time to resolution (MTTR)
- Searchable ticket records
- Date, status, priority, and team filters
- First response time, resolution time, SLA result, and customer satisfaction
- Filtered ticket export

### Demo Data & AI Notes

- The interactive dashboard generates **1,800 synthetic ticket records** in the browser.
- The sample date range is January 2025 through November 2026.
- Ticket identifiers follow the INC-001 series.
- No customer, employee, or production ticket data is included.
- AI insight panels use transparent, rule-based summaries of the current dashboard filters. They are not connected to a live external AI model.

The HTML dashboard is a visualization prototype for the portfolio. It is not a published Power BI Service report. The report structure, KPIs, filters, and visual hierarchy are intended to be reproducible in Power BI.

---

## Telecom NOC Performance — Power BI Case Study

### Business Problem

Operational teams work with incident and outage records across multiple projects and sites. Without a centralized reporting view, management can struggle to understand incident volume, restoration performance, SLA exposure, recurring issues, and the operational drivers behind KPI movement.

The Power BI NOC component demonstrates how operational ticket data can be transformed into a management-ready analytics solution for monitoring network and field-service performance.

### Business Objectives

- Monitor incident volume and operational workload
- Track **Mean Time to Repair (MTTR)**
- Monitor **uptime and availability**
- Evaluate **SLA performance and breaches**
- Analyze incidents by **Root Cause Analysis (RCA)**
- Identify recurring alarms and operational problem areas
- Compare performance across projects, portfolios, and operational dimensions
- Support data-driven escalation and improvement decisions

### NOC Data & Architecture

The NOC analytical workflow follows:

**Source Data → Power Query → Data Model → DAX Measures → Power BI Dashboard**

The project uses operational ticket data structures with fields such as incident identifiers, site identifiers, project or portfolio, alarm/incident information, escalation and dispatch timestamps, restoration/resolution timestamps, RCA classification, severity, and SLA information.

A PostgreSQL/Supabase staging layer was used for structured operational data storage and reporting connectivity.

### NOC KPI Framework

| KPI | Purpose |
|---|---|
| **MTTR** | Average time required to restore or resolve operational incidents |
| **Uptime / Availability** | Service availability relative to total operating time |
| **SLA Performance** | Whether incidents were resolved within applicable service-level targets |
| **RCA** | Root-cause grouping to identify drivers of incidents and downtime |
| **Incident Volume** | Workload distribution by project, site, alarm, or operational dimension |

### Key Business Questions

1. Which projects or portfolios have the highest incident workload?
2. Where is MTTR above the expected performance level?
3. Which RCA categories contribute most to downtime or incidents?
4. Are recurring alarms concentrated in particular sites or projects?
5. Which incidents create the greatest SLA exposure?
6. How is operational performance changing over time?

### Power BI Project Assets

The existing Power BI project and semantic model files are retained in:

- `powerbi/Project-03-Telecom-NOC.pbip`
- `powerbi/Project-03-Telecom-NOC.Report/`
- `powerbi/Project-03-Telecom-NOC.SemanticModel/`

These assets represent the Power BI NOC workstream. The interactive HTML helpdesk dashboard is provided as a separate browser-based portfolio demonstration within this same consolidated project.

---

## Tools & Skills Demonstrated

- **Power BI** — dashboard design and interactive reporting
- **Power Query** — data transformation and preparation
- **DAX** — KPI calculations and analytical measures
- **PostgreSQL / Supabase** — structured data staging
- **Excel** — operational data preparation and reporting
- **Data Modeling** — analytical relationships and reporting structure
- **Generative AI** — AI-assisted analysis, insight drafting, and documentation
- **Operations Analytics** — MTTR, uptime, SLA, RCA, ticket, and incident analysis

## Business Value

The combined project demonstrates the ability to translate service-operations requirements into clear reporting experiences: management-level visibility for ticket demand and service performance, ticket-level investigation for operational teams, and a Power BI KPI framework for telecom NOC performance.

The emphasis is on connecting **KPIs → operational drivers → business decisions**.

## Confidentiality

The interactive helpdesk dashboard uses synthetic data generated for public portfolio demonstration. Telecom NOC project descriptions use generalized operational concepts. No production customer, ticket, employee, credential, or confidential operational information is included.
