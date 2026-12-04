# 1a — Building the Dataset

[Home](Home) › 1 — Data › **1a — Building the Dataset**

<details>
<summary><b>On this page</b> (10 sections)</summary>

- [Why synthetic data?](#why-synthetic-data)
- [The prompt (summary)](#the-prompt-summary)
- [Design decisions](#design-decisions)
- [What's in the database](#whats-in-the-database)
- [How the data is generated](#how-the-data-is-generated)
- [Calibration: checking the AI's work](#calibration-checking-the-ais-work)
- [Validation](#validation)
- [Stories built into the data](#stories-built-into-the-data)
- [How to rebuild it](#how-to-rebuild-it)
- [What I'd do differently](#what-id-do-differently)

</details>

**Goal:** a realistic contact center database that can answer every question on the [Goals](0a-Goals-and-Business-Questions) page, big enough to feel real, with stories in it worth finding.

## Why synthetic data?
I looked for public datasets first. Public contact center datasets are small (a few thousand calls), and none link contacts to **customer demographics**, **[personas](Glossary#user-content-persona)** and **product launches**. Generating the data myself solved that. It also let me build in known patterns (a staffing crunch, launch spikes, persona differences), so I could check that the dashboard surfaces them, the same way you'd test a system against known answers.

## The prompt (summary)
I used Claude (an AI assistant) running on my own computer with access to my local PostgreSQL server. I worked in three rounds:

1. **Ask for a recommendation, not code.** I described the goal: a contact center dataset for demonstrating dashboard best practices, focused on contact center metrics but able to show correlations with product launches and with customer demographics and personas. I asked whether to generate the data or find it online. Then I asked it to **write a prompt I could review**, covering the tables and relationships, with at least 100K records per table over two years, and **without running anything yet**.
2. **Review and tighten the spec.** I extended the period to **1 Jan 2024 – 31 Oct 2026**. I added explicit requirements: [service level](Glossary#user-content-service-level) for every contact; channel (phone, chat, email); the **agent name** on each contact; **[schedule adherence](Glossary#user-content-adherence)**; **time waiting in queue before answer**; and **[wrap-up](Glossary#user-content-wrap-up) time** after the customer disconnects. The revised spec added timestamps at every stage of a contact, plus separate **planned schedule** and **actual agent activity** tables.
3. **Approve and run.** Once the spec covered everything, I told it to build the database, then reviewed the results and asked for corrections (see *Calibration* below).

> **Lesson:** asking for the *plan* first, reviewing it, and only then saying "run it" caught several requirement gaps before any data was generated.

## Design decisions
| Decision | Choice | Why |
|---|---|---|
| Period | 1 Jan 2024 – 31 Oct 2026 (34 months) | Two full years for year-over-year comparison, plus enough months to show trends and recovery |
| Model | [Star schema](Glossary#user-content-star-schema): 13 lookup tables + 10 fact tables | Easy to filter and slice in any BI tool; clear joins |
| [Grain](Glossary#user-content-grain) | One row per contact, per 15-minute interval × queue, per agent × day, per schedule block | Each grain answers a different question (detail, intraday, workforce) |
| "100K rows per table" | Applied to every fact and customer table; lookup tables keep natural sizes | Padding 8 personas to 100K rows would break the model. A correct schema is itself a best practice |
| Agents | ~175 working at any time (374 people over the period, incl. attrition) | The original 550 would have meant ~7 contacts per agent per day; this keeps workloads realistic (~40/day) |
| Generation | Pure SQL inside PostgreSQL, with a fixed random seed | No extra software to install; the dataset can be rebuilt with one script |
| Realism | Contacts generated *inside* each agent's logged-in time | Agents can never handle two calls at once, and poor adherence or understaffing directly lowers service level, just like a real contact center |

## What's in the database
- **5.9 million contacts** across phone, chat, email, callback and secure message, each with timestamps for offered → answered (or abandoned) → customer disconnect → wrap-up end.
- **Workforce:** 374 fictional agents and supervisors in 12 teams at 3 sites (one outsourced); 803K planned schedule blocks; 1.25M actual activity states; 123K agent-day summaries.
- **Customers:** 400K customers across 8 personas, with age, income, gender, region and segment; 2.8M product holdings (about 7 per customer).
- **Experience:** 4.6M [IVR](Glossary#user-content-ivr) sessions, 468K surveys ([CSAT](Glossary#user-content-csat), [NPS](Glossary#user-content-nps), effort), 271K complaints.
- **Business events:** 16 product launches and pricing changes, plus a two-day online banking outage.

| Table | Rows | | Table | Rows |
|---|---:|---|---|---:|
| contact | 5,901,809 | | agent_activity | 1,252,996 |
| ivr_session | 4,553,450 | | interval_volume | 834,427 |
| customer_product | 2,782,378 | | agent_schedule | 803,390 |
| survey_response | 468,488 | | complaint | 271,190 |
| customer | 400,000 | | agent_daily | 123,533 |

*Counts reflect the fixes made in [2a — Data Discovery](2a-Data-Discovery): 6,047 out-of-hours contacts removed, product holdings regenerated.*

Full schema, every column and KPI formulas: **[Data Dictionary](Data-Dictionary)**.

```mermaid
erDiagram
    customer }o--|| dim_persona : ""
    customer ||--o{ contact : makes
    dim_agent ||--o{ contact : handles
    dim_queue ||--o{ contact : ""
    product_launch ||--o{ contact : "driven by"
    contact ||--o| survey_response : ""
    contact ||--o| ivr_session : ""
    customer ||--o{ complaint : ""
    dim_agent ||--o{ agent_schedule : plan
    dim_agent ||--o{ agent_activity : actual
    dim_agent ||--o{ agent_daily : summary
    dim_queue ||--o{ interval_volume : ""
```

## How the data is generated
1. **Workforce first.** Hiring classes and attrition create the roster. Each agent gets a shift pattern, a planned schedule (breaks, lunch, coaching, meetings, training, PTO) and actual activity (late logins, long breaks, absences).
2. **Demand.** A planned staffing baseline is multiplied by seasonality, paydays, holidays, launch effects and the outage to give expected contacts per 15 minutes. Dividing by the staff actually logged in gives the *pressure* on the center.
3. **Contacts.** These are packed into each agent's available time. Higher pressure means less idle time, longer queue waits and more abandons.
4. **Everything else** is derived from the contacts: IVR, surveys, complaints, product openings and closures, the interval and agent-day summaries.

## Calibration: checking the AI's work
The first build ran without errors, but **running without errors is not the same as being right.** I compared the output against realistic contact center benchmarks and fixed what didn't match:

| What I checked | What I found | Fix | Result |
|---|---|---|---|
| Load on the center over time | Later years were permanently overloaded. Lasting volume from each launch kept piling up | Staffing now "plans" against the trailing 90 days of volume, like a real forecast | 2024 load ≈ 82%; spikes only where they should be |
| Phone service level | ~74% in normal months, below the 80% target | Tuned the queue-wait curve | ~80–84% in normal months; dips remain |
| Schedule adherence | ~98% for everyone, unrealistically high and flat | Added realistic off-schedule breaks, late returns and unplanned "aux" time, without moving any contacts | Typical agents ~92.6%, chronic offenders ~87%, range 84–98% |
| NPS | About −5, too low for bank service surveys | Recalibrated the score mapping | ≈ +34 (CSAT ≈ 82%) |
| Totals reconciliation | Interval totals were off by **one** contact | A callback requested late on a Sunday, when the center was closed, fell outside the reporting grid | Grid now includes any interval with activity |
| Build performance | One step stalled for over 10 minutes | A date-range join was missing its upper bound | Fixed; the step now runs in ~3 minutes |

## Validation
`sql/99_validate.sql` runs **24 automated checks**, and all pass. Among them:
- Every contact's timestamps are in order.
- Durations equal the timestamp differences.
- Abandoned contacts have no agent or talk time.
- No agent handles overlapping calls, and chat agents never exceed 3 chats at once.
- Every contact happens while its agent is logged in.
- Interval and agent-day totals [reconcile](Glossary#user-content-reconcile) exactly to the contact detail.
- All 43 [foreign keys](Glossary#user-content-key) are in place.

## Stories built into the data
These give the dashboard something real to find. [2a — Data Discovery](2a-Data-Discovery) confirms them through exploration.

| Story | What the data shows |
|---|---|
| Summer 2025 staffing gap | Phone service level falls from 78.3% in April 2025 to **40.6% in August 2025**, then recovers to 77.2% in November |
| Mobile App Re-platform (Feb 2026) | Related contacts run **156% above expected** in the first four weeks, peaking at 193% above; CSAT for those reasons falls from 76.6% to 67.8% |
| Fee Schedule Change (Mar 2025) | Fee complaints rise from 2,201 in February to 6,548 in March; CSAT for related contacts falls from 81.8% to 66.8%; checking account closures rise |
| High-Yield Savings launch (Jan 2025) | Related contacts run 110% above expected, with no detectable change in CSAT (88.8% to 90.6%, [within chance](Glossary#user-content-within-chance)), a contrast with the other two |
| Personas | Retirees have the longest calls but the highest CSAT (90%); Credit Builders have the lowest (74%) |
| Online banking outage (Apr 2026) | A two-day spike in digital access contacts, a good test for annotations |

## How to rebuild it
```powershell
powershell -File sql\run_all.ps1
```
Requires PostgreSQL 18 on `localhost`. It takes about 75 minutes and drops and recreates the `happen_demo` database.

## What I'd do differently
- **Agree the realism benchmarks up front**: target adherence, NPS and service level ranges in the original spec, rather than calibrating afterwards.
- **Build a small sample first** (one month) to check the shape of the data in minutes before generating 34 months.

---
← [0a — Goals & Business Questions](0a-Goals-and-Business-Questions) · [Home](Home) · **Next:** [2a — Data Discovery](2a-Data-Discovery) →
