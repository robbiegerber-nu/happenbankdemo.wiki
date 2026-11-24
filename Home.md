# Happen Bank Contact Center Analytics — Project Wiki

This wiki documents, step by step, how I built a contact center analytics project from an empty database to a suite of interactive dashboards, with an AI chat. It covers the decisions I made, the problems I found and how I fixed them, and how I used AI-assisted development responsibly along the way.

> **About the data:** every record in this project is **synthetic**. It was generated to look and behave like a regional bank's contact center. It is not real Happen Bank data, and all agents, supervisors and customers are fictional.

## The project in one paragraph

Contact center leaders need to see, in one place, whether customers are being served on time. They also need to see *why* performance moves: staffing gaps, product launches, seasonality, or the needs of different customer groups. I generated 34 months of realistic contact center data in PostgreSQL (5.9 million contacts plus agents, schedules, surveys, complaints, customers and product launches). I explored it to find the stories it tells, and built a suite of dashboards on GitHub Pages that answers the key business questions. When the charts don't show what someone needs, they can ask an AI chat that answers from the dashboards' own calculations.

## Project phases

Each number is a phase, and each letter is a page within it.

| Phase | Page | What it covers | Status |
|---|---|---|---|
| **0 — Plan** | [0a — Goals & Business Questions](0-Goals-and-Business-Questions) | Who the dashboard is for, the questions it must answer, KPIs and targets | ✅ Done |
| **1 — Data** | [1a — Building the Dataset](1-Building-the-Dataset) | Designing and generating the database, calibrating it, validating it | ✅ Done |
| **2 — Data quality** | [2a — Data Discovery](2-Data-Discovery) | Profiling every column, 101 data quality rules, findings, root causes and fixes | ✅ Done |
|  | [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline) | How daily data is loaded and checked, how problems are tracked and alerted, workflow and ER diagrams, and 15 days of results | ✅ Done |
| **3 — Dashboards** | [3a — Dashboard Design & First Version](3a-Dashboard-Design) | Who each dashboard is for, design rules, exporting data for the web, fair comparisons ([style guide](Dashboard-Style-Guide)) | ✅ Done |
|  | [3b — Iteration Log](3b-Iteration-Log) | How each dashboard version was refined, with before/after screenshots | 🔄 Ongoing (Data Quality Dashboard v1 → v3.4, ten operational dashboards at v1) |
|  | [3c — AI Chat in the Dashboard](3c-AI-Chat) | Letting users ask questions in plain English, safely: decisions, limits, tests and what it can't do | ✅ Done |
| **4 — How I worked** | [4a — AI-Assisted Development](4-AI-Assisted-Development) | How I prompted, reviewed and verified AI output, and what it got wrong | ✅ Done |
| **5 — Wrap-up** | [5a — Lessons Learned & Next Steps](5-Lessons-Learned) | What worked, what I'd do differently and what comes next | ✅ Done |

## Quick links

- **[Executive Scorecard](https://robbiegerber-nu.github.io/happenbankdemo/executive.html):** 17 KPIs against target, for leaders
- **[Service & Access Operations](https://robbiegerber-nu.github.io/happenbankdemo/service.html):** service level, waits, abandons, forecast and staffing by 15 minutes
- **[Workforce Management](https://robbiegerber-nu.github.io/happenbankdemo/workforce.html):** adherence, shrinkage, occupancy and staffing
- **[Agent & Team Coaching](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html):** fair comparisons for coaching, agent by agent
- **[Performance Driver Explorer](https://robbiegerber-nu.github.io/happenbankdemo/drivers.html):** what changed and what drove it, with drill-down
- **[Process Stability Monitor](https://robbiegerber-nu.github.io/happenbankdemo/stability.html):** control charts for 17 KPIs
- **[Customer Experience](https://robbiegerber-nu.github.io/happenbankdemo/cx.html):** satisfaction, effort, repeat contacts and complaints, and what drives them
- **[Product Launch Impact](https://robbiegerber-nu.github.io/happenbankdemo/launch.html):** what happens after a launch, and for how long
- **[Customer & Persona Insights](https://robbiegerber-nu.github.io/happenbankdemo/personas.html):** who contacts us most, how, and who has the worst experience
- **[Self-Service & Channel Shift](https://robbiegerber-nu.github.io/happenbankdemo/selfservice.html):** are phone menus and digital channels absorbing demand
- **[Data Quality Dashboard](https://robbiegerber-nu.github.io/happenbankdemo/):** automated data quality checks on the dataset
- **[Ask the Data](https://robbiegerber-nu.github.io/happenbankdemo/chat.html):** ask a question in plain English; prepared questions for everyone, open questions with an access code
- **Repository:** [robbiegerber-nu/happenbankdemo](https://github.com/robbiegerber-nu/happenbankdemo)
- **[Data Dictionary](Data-Dictionary)**: data model, ER diagram, every table and column, KPI formulas, dashboard views
- **Generation scripts:** [`sql/`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/sql)

## Tools

PostgreSQL 18 · SQL · PowerShell · GitHub & GitHub Pages · Claude (AI-assisted development) · JavaScript and SVG charts · Cloudflare Workers · Claude API
