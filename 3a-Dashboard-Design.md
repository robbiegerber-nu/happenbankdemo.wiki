# 3a — Dashboard Design & First Version

[Home](Home) › 3 — Dashboards › **3a — Dashboard Design & First Version**

**On this page:** [The suite](#the-suite) · [Agreeing the rules first](#agreeing-the-rules-first) · [From database to page](#from-database-to-page) · [Making comparisons fair](#making-comparisons-fair) · [Checked before publishing](#checked-before-publishing) · [What the dashboards answered](#what-the-dashboards-answered) · [Known limits](#known-limits)

How the dashboards were planned, designed and built: who each one is for, how the rules were agreed, how numbers get from PostgreSQL to a web page, and how they are kept fair. The rules themselves are in the [Dashboard Style Guide](Dashboard-Style-Guide); what changed version by version is in the [Iteration Log](3b-Iteration-Log).

> **All data is simulated.** Every dashboard says so in a banner that can't be dismissed. The pages take their colors from happen.com, but use a text wordmark and no logo, and are not affiliated with or endorsed by Happen Bank.

## The suite

One page can't serve everyone: a leader needs one answer in ten seconds, an analyst needs to keep asking. So each dashboard does one job for one audience, and answers questions written down [before any data was touched](0a-Goals-and-Business-Questions).

| Dashboard | Main audience | Question it answers | Business question |
|---|---|---|---|
| [Executive Scorecard](https://robbiegerber-nu.github.io/happenbankdemo/executive.html) | Executives | Are we meeting our targets? | 1, 2, 4 |
| [Service & Access Operations](https://robbiegerber-nu.github.io/happenbankdemo/service.html) | Operations managers | When and where do customers wait? | 1, 2 |
| [Workforce Management](https://robbiegerber-nu.github.io/happenbankdemo/workforce.html) | Workforce management | Do we have the right people at the right time? | 5, 6 |
| [Agent & Team Coaching](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html) | Supervisors | Who could use coaching, on what, and is it a real gap? | 3, 7 |
| [Performance Driver Explorer](https://robbiegerber-nu.github.io/happenbankdemo/drivers.html) | Analysts | What changed, and what drove it? | 3, 4 |
| [Process Stability Monitor](https://robbiegerber-nu.github.io/happenbankdemo/stability.html) | Analysts | Is this a real change or normal variation? | 1–5 |
| [Customer Experience](https://robbiegerber-nu.github.io/happenbankdemo/cx.html) | Operations, executives | How do customers feel, and what drives it? | 4 |
| [Customer & Persona Insights](https://robbiegerber-nu.github.io/happenbankdemo/personas.html) | Product and marketing | Who contacts us most, how, and who has the worst experience? | 9 |
| [Product Launch Impact](https://robbiegerber-nu.github.io/happenbankdemo/launch.html) | Product and marketing | What happens after a launch, and for how long? | 8 |
| [Self-Service & Channel Shift](https://robbiegerber-nu.github.io/happenbankdemo/selfservice.html) | Executives, operations | Are phone menus and digital channels absorbing demand? | 10 |
| [Forecasting & Staffing](https://robbiegerber-nu.github.io/happenbankdemo/forecast.html) | Workforce management | How many agents do we need, and why? | 6 |
| [Data Quality](https://robbiegerber-nu.github.io/happenbankdemo/quality.html) | Everyone | Can we trust the data? | All |

**Build order.** I asked the AI assistant for a prioritized suite, with a leadership scorecard, a discovery dashboard and a [control chart](Glossary#user-content-control-chart) in it. It recommended what to build next and why, and I decided at each step. The scorecard came first because it fixed the KPI definitions everything else reuses. Data Quality was then restyled to match before anything new was built, so the rules were tested on an old page as well as a new one.

## Agreeing the rules first

I settled the style guide **one question at a time** before building: colors, what status colors may mean, number formats, week start, chart types, filters, phones, accessibility. The first list of questions was too long to answer well at once, so I asked to take them one at a time, starting with brand and color.

The decisions that shaped the most:

| Decision | Why |
|---|---|
| **Status colors only ever mean "against target"** | If green also means "chat", it means nothing |
| **Status is decided on the number shown** | 79.96% displays as 80.0%, so it can't be marked as missing an 80% target |
| **Ratios are always calculated from totals** | An average of daily percentages gives a quiet Sunday the weight of a busy Monday |
| **No pies, gauges or second axes** | Lengths and positions are read more accurately than angles and areas |
| **One KPI list for every page** | A KPI has the same name, formula, target and definition everywhere |
| **Every chart has a table, and tables a CSV** | Anyone can check or reuse the numbers |
| **Filters live in the link** | A shared link opens exactly what the sender saw |
| **Too few records means grey, with no status** | Twelve surveys shouldn't look like twelve hundred |

## From database to page

```mermaid
flowchart LR
    DB[("PostgreSQL<br/>cc schema")] --> CUBE["SQL cubes<br/>dash schema<br/>additive parts only"]
    CUBE --> EXP["export_dashboards.ps1<br/>staged, then copied<br/>only if all worked"]
    EXP --> JSON["JSON files<br/>large ones compressed"]
    JSON --> PAGE["HTML + JavaScript<br/>ratios worked out<br/>in the browser"]
    KPI["kpis.json<br/>names · targets · definitions"] --> PAGE
    PAGE --> WEB["GitHub Pages"]
```

- **The site is only files.** GitHub Pages runs no server, so there's no database behind the live pages. Everything a page can show is exported in advance: 271 files, about 33 MB in total, of which a page loads only the months it needs.
- **[Cubes](Glossary#user-content-cube) hold parts, not percentages.** A cube stores "answered" and "answered in time", never "service level". The browser adds the parts for whatever is selected and divides once, so any mix of filters gives the right ratio.
- **No charting library.** Charts are drawn as SVG by plain JavaScript. Every mark, label and keyboard step follows the style guide, and there's nothing to update or break.
- **Calculations are separate from pages.** Control limits, driver splits and fairness rules sit in small scripts of their own, such as [`spc.js`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/docs/assets/spc.js) and [`coaching.js`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/docs/assets/coaching.js), so they can be checked on their own.
- **Bad data stays off the dashboards.** They refresh after a [daily load](2b-Data-Quality-Pipeline) only when no check failed; otherwise they keep their last good data and say so.

Scripts: [`sql/dashboards/`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/sql/dashboards).

## Making comparisons fair

Most dashboard mistakes are unfair comparisons, not wrong sums. These methods are used across the suite:

| Problem | What the dashboards do |
|---|---|
| **Is it just noise?** | Agent, customer, launch and channel comparisons are called a difference only at 3 standard errors or more. Control charts use limits from the process itself |
| **Harder work looks like worse work** | Agents are compared with what the same queues and contact reasons took their group |
| **The mix changed, not the performance** | Changes and gaps are split exactly into mix and rate parts (explorer, [personas](Glossary#user-content-persona), launches, channel shift) |
| **Seasons look like launch effects** | Expected volume after a launch follows the contact reasons the launch didn't touch |
| **A short gap isn't a pattern** | A coaching focus is listed only if it was also there in the 3 months before |
| **Rankings shame people** | Agents and teams are listed by name, never ranked; new agents are marked as ramping up |
| **It goes together, so it must cause it** | Pages say plainly when a pattern shows association only |

## Checked before publishing

Each dashboard went through similar checks, done by the AI assistant: a sample of its numbers against direct queries or another dashboard, its filters and measures, empty or partial periods where they apply, phone width, dark mode, keyboard use and the browser's error log. Each was then reported to me with its findings, its checks and what hadn't been tested, and nothing was published until I approved it.

Some things the building process itself found:
- **A data error no check had caught.** Workforce Management takes staffing from schedules to the minute, which showed that scheduled staff were counted in the wrong 15 minutes ([the fix](2a-Data-Discovery#user-content-r02)). All 100 checks had passed; there's now a check for it.
- **Two names for one event.** Data Quality and the other dashboards dated the summer 2025 staffing gap differently. It's now one event.
- **Simulated days that repeat.** November 2026 replays October, launch contacts included, so Product Launch Impact leaves it out.

## What the dashboards answered

| Question | What the data showed |
|---|---|
| When are we short of staff? | Phone staffing was above requirement overall, yet short around lunch, when breaks bunch together |
| Who could use coaching? | In October 2026, 29 of 91 phone agents had a clear gap to the group that had lasted 3 months or more |
| Why did satisfaction fall in February 2026? | The data points to the mobile app re-platform: −8.8 points for its contact reasons, −1.3 for others |
| Who has the worst experience? | Credit Builder customers: 76.3% satisfied in Q3 2026, and only a small part of the gap is what they ask about |
| Is self-service absorbing demand? | Not shown. Over a year menu containment rose 4.3 points, chat grew 16%, phone fell 7% and all requests grew 4.6%. These trends happened together; the simulated data can't show that one caused another |

*These findings come from simulated data. They show what the dashboards can find, not anything about a real bank.*

## Known limits

- An automated checker ([axe-core](Glossary#user-content-axe-core)) has been run on all 11 pages ([what it found](3b-Iteration-Log-Operational-Dashboards#user-content-axe)). A screen-reader test is still to be done.
- Some history isn't recorded in the data: agents appear under their current team, and customers under their current persona and digital enrollment.
- The data doesn't record where in the phone menu a customer gave up.
- [Shrinkage](Glossary#user-content-shrinkage) has no dashboard target: the usual 30–35% planning guide doesn't fit this data.

---
← [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline) · [Home](Home) · **Next:** [3b — Iteration Log](3b-Iteration-Log) →
