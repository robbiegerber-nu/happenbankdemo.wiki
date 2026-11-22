# Happen Bank Contact Center Analytics — Project Wiki

This wiki documents, step by step, how I built a contact center analytics project from an empty database to an interactive dashboard with an AI assistant built in. It covers the decisions I made, the problems I found and how I fixed them, and how I used AI-assisted development responsibly along the way.

> **About the data:** every record in this project is **synthetic**. It was generated to look and behave like a regional bank's contact center. It is not real Happen Bank data, and all agents, supervisors and customers are fictional.

## The project in one paragraph

Contact center leaders need to see, in one place, whether customers are being served on time. They also need to see *why* performance moves: staffing gaps, product launches, seasonality, or the needs of different customer groups. I generated 34 months of realistic contact center data in PostgreSQL (5.9 million contacts plus agents, schedules, surveys, complaints, customers and product launches). I explored it to find the stories it tells, and I am building a dashboard on GitHub Pages that answers the key business questions. Users can ask an AI assistant when the charts don't show what they need.

## Phases

| # | Phase | What it covers | Status |
|---|---|---|---|
| 0 | [Goals & Business Questions](0-Goals-and-Business-Questions) | Who the dashboard is for, the questions it must answer, KPIs and targets | ✅ Done |
| 1 | [Building the Dataset](1-Building-the-Dataset) | Designing and generating the database, calibrating it, validating it | ✅ Done |
| 2 | [Data Discovery](2-Data-Discovery) | Profiling every column, 99 data quality rules, findings, root causes and fixes | ✅ Done |
| 2b | [Data Quality Pipeline](2b-Data-Quality-Pipeline) | How daily data is loaded and checked, how problems are tracked and alerted, workflow and ER diagrams | 🔄 In progress (daily loads and alerts in v3.1) |
| 3a | Dashboard Design & First Version | Design principles, exporting data for the web, the contact center dashboard v1 | 🔜 Planned |
| 3b | [Iteration Log](3b-Iteration-Log) | How each dashboard version was refined, with before/after screenshots | 🔄 Ongoing (Data Quality Dashboard v1 → v3) |
| 3c | AI Chat in the Dashboard | Letting users ask questions in plain English, safely | 🔜 Planned |
| 4 | AI-Assisted Development: How I Worked | How I prompted, reviewed and verified AI output | 🔜 Planned |
| 5 | Lessons Learned & Next Steps | What I'd do differently and what comes next | 🔜 Planned |

## Quick links

- **[Data Quality Dashboard](https://robbiegerber-nu.github.io/happenbankdemo/):** automated data quality checks on the dataset
- **Repository:** [robbiegerber-nu/happenbankdemo](https://github.com/robbiegerber-nu/happenbankdemo)
- **[Data Dictionary](Data-Dictionary)**: data model, ER diagram, every table and column, KPI formulas, dashboard views
- **Generation scripts:** [`sql/`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/sql)

## Tools

PostgreSQL 18 · SQL · PowerShell · GitHub & GitHub Pages · Claude (AI-assisted development) · *coming in Phase 3:* JavaScript charting, DuckDB-WASM and an LLM API
