# Data Dictionary

Everything you need to understand and query the `happen_demo` database: the data model, conventions, every table and column, KPI formulas and the ready-made dashboard views.

> All data is **synthetic** and generated for demonstration. It is not real Happen Bank data.

## Pages in this section

| Page | What's in it |
|---|---|
| **Data Dictionary** (this page) | Connection details, conventions, ER diagram, contact timeline, table index |
| [Lookup Tables](Data-Dictionary-Lookup-Tables) | Every column of the 14 descriptive tables (calendar, channels, queues, agents, personas, products, launches…) |
| [Fact & Customer Tables](Data-Dictionary-Fact-Tables) | Every column of the 10 event and measurement tables |
| [KPI Definitions](Data-Dictionary-KPI-Definitions) | Formulas for service level, ASA, AHT, adherence, occupancy, FCR, CSAT, NPS… |
| [Dashboard Views](Data-Dictionary-Views) | The 8 `v_*` views that join facts to their descriptions |

The column-level pages are **generated from the database itself**. Every table and column has a description stored in PostgreSQL ([`sql/12_column_comments.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/12_column_comments.sql)), and [`tools/generate_data_dictionary.ps1`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/tools/generate_data_dictionary.ps1) rebuilds these pages from it. The database stays the single source of truth, and any tool that connects (Power BI, Tableau, DBeaver) sees the same descriptions.

## Connection and conventions

| | |
|---|---|
| **Database** | PostgreSQL 18 · `localhost:5432` · database `happen_demo` · schema `cc` |
| **Period** | 2024-01-01 → 2026-10-31 (34 months, 1,035 days) |
| **Time zone** | All timestamps are `timestamptz`, shown in America/Chicago |
| **Opening hours** | Phone & chat: Mon–Fri 7:00–21:00, Sat 8:00–17:00, closed Sundays and 6 major holidays. Email and secure messages arrive 24/7 and are worked in business hours. |
| **Naming** | `dim_*` = lookup table · `*_id` = key · `*_ts` = timestamp · `*_sec` / `*_min` = duration · `*_pct` = percentage (0–100) · `is_*` = yes/no flag · `date_key` = yyyymmdd integer joining to `dim_date` |
| **Keys** | Every table has a primary key; all 43 relationships are enforced as foreign keys |

## Entity-relationship diagram

```mermaid
erDiagram
    dim_persona ||--o{ customer : "segments"
    dim_region ||--o{ customer : "lives in"
    customer ||--o{ customer_product : holds
    dim_product ||--o{ customer_product : ""
    product_launch ||--o{ customer_product : "opened via"
    dim_product ||--o{ product_launch : "launched as"
    product_launch ||--o{ launch_reason_impact : drives
    dim_contact_reason ||--o{ launch_reason_impact : ""

    customer ||--o{ contact : makes
    dim_channel ||--o{ dim_queue : has
    dim_channel ||--o{ contact : via
    dim_queue ||--o{ contact : "routed to"
    dim_agent ||--o{ contact : handles
    dim_contact_reason ||--o{ contact : about
    product_launch ||--o{ contact : "driven by"
    dim_date ||--o{ contact : ""
    dim_time_interval ||--o{ contact : ""

    contact ||--o| ivr_session : "came through"
    customer ||--o{ ivr_session : ""
    contact ||--o| survey_response : rated
    dim_agent ||--o{ survey_response : ""
    customer ||--o{ complaint : raises
    contact ||--o{ complaint : ""
    product_launch ||--o{ complaint : ""

    dim_site ||--o{ dim_team : hosts
    dim_team ||--o{ dim_agent : contains
    dim_agent ||--o| dim_team : supervises
    dim_agent ||--o{ agent_schedule : "planned"
    dim_agent ||--o{ agent_activity : "actual"
    dim_agent ||--o{ agent_daily : "summary"
    dim_queue ||--o{ interval_volume : ""
    dim_date ||--o{ interval_volume : ""
    dim_time_interval ||--o{ interval_volume : ""
```

## The life of a contact

```
offered_ts ──queue wait──▶ answered_ts ──talk + hold──▶ customer_end_ts ──wrap-up──▶ wrap_end_ts
           └──(gave up)──▶ abandoned_ts
handle_sec = talk_sec + hold_sec + wrap_sec
```

| Channel | `offered_ts` | `answered_ts` | `customer_end_ts` |
|---|---|---|---|
| Phone / Chat | Entered the queue | Agent connected | Customer disconnected |
| Email / Secure message | Message received | Agent opened it | Reply sent |
| Callback | Callback requested | Agent called back | Call ended |

- Agents only handle contacts while logged in and **Available** (`agent_activity`).
- Phone, email and callback agents never overlap contacts. Chat agents run 2–3 chats at once (`concurrent_chats`).
- Abandoned contacts have no agent, talk, hold or wrap time.

## Plan vs. actual (schedule adherence)

| Planned (`agent_schedule.activity`) | Matches actual (`agent_activity.state`) |
|---|---|
| Open Shift | Available |
| Break / Lunch / Training / Coaching / Meeting | Same name |
| PTO | (no activity expected) |
| — | **Unavailable** = unplanned aux time, never in adherence |

Adherence = minutes where the actual state matched the plan ÷ scheduled minutes. No activity row means the agent was logged out.

## Table index

| Table | Type | Rows | Grain |
|---|---|---:|---|
| [`contact`](Data-Dictionary-Fact-Tables#contact) | Fact | 5,901,809 | One contact (answered or abandoned) |
| [`ivr_session`](Data-Dictionary-Fact-Tables#ivr_session) | Fact | 4,553,450 | One IVR call |
| [`customer_product`](Data-Dictionary-Fact-Tables#customer_product) | Fact | 2,782,378 | Customer × product held |
| [`agent_activity`](Data-Dictionary-Fact-Tables#agent_activity) | Fact | 1,252,996 | One actual agent state |
| [`interval_volume`](Data-Dictionary-Fact-Tables#interval_volume) | Fact (summary) | 834,427 | 15-minute interval × queue |
| [`agent_schedule`](Data-Dictionary-Fact-Tables#agent_schedule) | Fact | 803,390 | One planned schedule block |
| [`survey_response`](Data-Dictionary-Fact-Tables#survey_response) | Fact | 468,488 | One survey |
| [`customer`](Data-Dictionary-Fact-Tables#customer) | Customer | 400,000 | One customer |
| [`complaint`](Data-Dictionary-Fact-Tables#complaint) | Fact | 271,190 | One complaint |
| [`agent_daily`](Data-Dictionary-Fact-Tables#agent_daily) | Fact (summary) | 123,533 | Agent × scheduled workday |
| [`dim_date`](Data-Dictionary-Lookup-Tables#dim_date) | Lookup | 1,035 | Day |
| [`dim_agent`](Data-Dictionary-Lookup-Tables#dim_agent) | Lookup | 374 | Agent or supervisor |
| [`dim_time_interval`](Data-Dictionary-Lookup-Tables#dim_time_interval) | Lookup | 96 | 15-minute slot of the day |
| [`launch_reason_impact`](Data-Dictionary-Lookup-Tables#launch_reason_impact) | Lookup (bridge) | 46 | Launch × contact reason it drives |
| [`dim_region`](Data-Dictionary-Lookup-Tables#dim_region) | Lookup | 40 | Metro / area |
| [`dim_contact_reason`](Data-Dictionary-Lookup-Tables#dim_contact_reason) | Lookup | 38 | Contact reason |
| [`dim_product`](Data-Dictionary-Lookup-Tables#dim_product) | Lookup | 28 | Product |
| [`product_launch`](Data-Dictionary-Lookup-Tables#product_launch) | Lookup | 16 | Launch or pricing change |
| [`dim_queue`](Data-Dictionary-Lookup-Tables#dim_queue) | Lookup | 14 | Routing queue |
| [`dim_team`](Data-Dictionary-Lookup-Tables#dim_team) | Lookup | 12 | Team |
| [`dim_persona`](Data-Dictionary-Lookup-Tables#dim_persona) | Lookup | 8 | Customer persona |
| [`dim_channel`](Data-Dictionary-Lookup-Tables#dim_channel) | Lookup | 5 | Channel |
| [`dim_site`](Data-Dictionary-Lookup-Tables#dim_site) | Lookup | 3 | Contact center site |
| [`dataset_info`](Data-Dictionary-Lookup-Tables#dataset_info) | Metadata | 6 | Key / value |

## NULLs: what they mean
A blank value isn't always missing data. In this database:

| Column | NULL means | Expected? |
|---|---|---|
| `contact.answered_ts`, `agent_id`, `customer_end_ts`, `wrap_end_ts` | The contact was abandoned | ✅ By design |
| `contact.abandoned_ts` | The contact was answered | ✅ By design |
| `contact.customer_id` | Anonymous / unauthenticated caller (~8% of phone and chat) | ✅ Meaningful |
| `contact.first_contact_resolved`, `sentiment_score` | Abandoned, so no outcome | ✅ By design |
| `complaint.closed_ts`, `days_to_close` | Complaint still open | ✅ By design |
| `customer.income_band`, `gender` | Not captured (~2% each) | ⚠️ Genuinely missing |
| `agent_daily.adherence_pct` | PTO or absent day | ✅ By design |

---
**Next:** [Lookup Tables](Data-Dictionary-Lookup-Tables) · [Fact & Customer Tables](Data-Dictionary-Fact-Tables) · [KPI Definitions](Data-Dictionary-KPI-Definitions) · [Dashboard Views](Data-Dictionary-Views)
