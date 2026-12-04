# Happen Bank Contact Center Analytics — Project Wiki

This wiki documents, step by step, how I built a contact center analytics project from an empty database to a suite of interactive dashboards, with an AI chat. It covers the decisions I made, the problems I found and how I fixed them, and how I used AI-assisted development responsibly along the way.

> **About the data:** every record in this project is **synthetic**. It was generated to look and behave like a regional bank's contact center. It is not real Happen Bank data, and all agents, supervisors and customers are fictional.

## The project in one paragraph

Contact center leaders need to see, in one place, whether customers are being served on time. They also need to see *why* performance moves: staffing gaps, product launches, seasonality, or the needs of different customer groups. I generated 34 months of realistic contact center data in PostgreSQL (5.9 million contacts plus agents, schedules, surveys, complaints, customers and product launches). I explored it to find the stories it tells, and built a suite of dashboards on GitHub Pages that answers the key business questions. When the charts don't show what someone needs, they can ask an AI chat that answers from the dashboards' own calculations.

![How the pieces fit together: PostgreSQL on my computer exports JSON files, GitHub hosts the dashboards, the reader's browser works out every figure, and a Cloudflare server connects the AI chat to Claude](images/how-it-fits-together.svg)

## Where to start

| If you want to… | Go to |
|---|---|
| See the finished dashboards | The [dashboards home page](https://robbiegerber-nu.github.io/happenbankdemo/), or the [list below](#live-dashboards) |
| Follow the project from the start | [0a — Goals & Business Questions](0a-Goals-and-Business-Questions), then **Next** at the bottom of each page |
| See how AI was used, and checked | [4a — AI-Assisted Development](4a-AI-Assisted-Development) and [3c — AI Chat in the Dashboard](3c-AI-Chat) |
| Know whether the data can be trusted | [2a — Data Discovery](2a-Data-Discovery) and [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline) |
| Check what a term means | [Glossary](Glossary) |
| Look up a table, column or KPI | [Data Dictionary](Data-Dictionary) or [KPI Definitions](Data-Dictionary-KPI-Definitions) |

## Project phases

Each number is a phase, and each letter is a page within it.

| Phase | Page | What it covers | Status |
|---|---|---|---|
| **0 — Plan** | [0a — Goals & Business Questions](0a-Goals-and-Business-Questions) | Who the dashboard is for, the questions it must answer, KPIs and targets | ✅ Done |
| **1 — Data** | [1a — Building the Dataset](1a-Building-the-Dataset) | Designing and generating the database, calibrating it, validating it | ✅ Done |
| **2 — Data quality** | [2a — Data Discovery](2a-Data-Discovery) | Profiling every column, 101 data quality rules, findings, root causes and fixes | ✅ Done |
|  | [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline) | How daily data is loaded and checked, how problems are tracked and alerted, workflow and ER diagrams, and 15 days of results | ✅ Done |
| **3 — Dashboards** | [3a — Dashboard Design & First Version](3a-Dashboard-Design) | Who each dashboard is for, design rules, exporting data for the web, fair comparisons ([style guide](Dashboard-Style-Guide)) | ✅ Done |
|  | [3b — Iteration Log](3b-Iteration-Log) | How each dashboard version was refined, with before/after screenshots | 🔄 Ongoing |
|  | [3c — AI Chat in the Dashboard](3c-AI-Chat) | Letting users ask questions in plain English, safely: decisions, limits, tests and what it can't do | ✅ Done |
| **4 — How I worked** | [4a — AI-Assisted Development](4a-AI-Assisted-Development) | How I prompted, reviewed and verified AI output, and what it got wrong | ✅ Done |
| **5 — Wrap-up** | [5a — Lessons Learned & Next Steps](5a-Lessons-Learned) | What worked, what I'd do differently and what comes next | ✅ Done |

## Live dashboards

**[Open the dashboards home page](https://robbiegerber-nu.github.io/happenbankdemo/)** to see what each dashboard measures, or go straight to one:

| Group | Dashboard | What it shows |
|---|---|---|
| **Overview** | [Executive Scorecard](https://robbiegerber-nu.github.io/happenbankdemo/executive.html) | 17 KPIs against target, for leaders |
|  | [Ask the Data (AI chat)](https://robbiegerber-nu.github.io/happenbankdemo/chat.html) | Ask a question in plain English; suggested questions, or your own |
| **Operations** | [Service & Access Operations](https://robbiegerber-nu.github.io/happenbankdemo/service.html) | Service level, waits, abandons, forecast and staffing by 15 minutes |
|  | [Workforce Management](https://robbiegerber-nu.github.io/happenbankdemo/workforce.html) | Adherence, shrinkage, occupancy and staffing |
|  | [Agent & Team Coaching](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html) | Fair comparisons for coaching, agent by agent |
| **Analysis** | [Performance Driver Explorer](https://robbiegerber-nu.github.io/happenbankdemo/drivers.html) | What changed and what drove it, with drill-down |
|  | [Process Stability Monitor](https://robbiegerber-nu.github.io/happenbankdemo/stability.html) | Control charts for 17 KPIs |
| **Customers** | [Customer Experience](https://robbiegerber-nu.github.io/happenbankdemo/cx.html) | Satisfaction, effort, repeat contacts and complaints, and what drives them |
|  | [Customer & Persona Insights](https://robbiegerber-nu.github.io/happenbankdemo/personas.html) | Who contacts us most, how, and who has the worst experience |
|  | [Product Launch Impact](https://robbiegerber-nu.github.io/happenbankdemo/launch.html) | What happens after a launch, and for how long |
|  | [Self-Service & Channel Shift](https://robbiegerber-nu.github.io/happenbankdemo/selfservice.html) | Are phone menus and digital channels absorbing demand |
| **Data** | [Forecasting & Staffing](https://robbiegerber-nu.github.io/happenbankdemo/forecast.html) | How many agents are needed and why, one step at a time |
|  | [Data Quality Dashboard](https://robbiegerber-nu.github.io/happenbankdemo/quality.html) | Automated data quality checks on the dataset |

## Reference

- **[Data Dictionary](Data-Dictionary):** data model, ER diagram, every table and column, KPI formulas, dashboard views
- **[Glossary](Glossary):** plain-language meanings for contact center, data and technology terms
- **[Dashboard Style Guide](Dashboard-Style-Guide):** the design rules every dashboard follows
- **Repository:** [robbiegerber-nu/happenbankdemo](https://github.com/robbiegerber-nu/happenbankdemo)
- **Generation scripts:** [`sql/`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/sql)

## Tools

PostgreSQL 18 · SQL · PowerShell · GitHub & GitHub Pages · Claude (AI-assisted development) · JavaScript and SVG charts · Cloudflare Workers · Claude API
