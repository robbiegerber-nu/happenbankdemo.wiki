# 3b — Iteration Log

[Home](Home) › 3 — Dashboards › **3b — Iteration Log**

<details>
<summary><b>On this page</b> (4 sections)</summary>

- [1. How I iterate](#user-content-how-i-iterate)
- [2. What I've iterated on](#user-content-at-a-glance)
- [3. Lessons that became rules](#user-content-rules)
- [4. The iterations, area by area](#user-content-areas)

</details>

<a name="how-i-iterate"></a>

## 1. How I iterate

**My approach:** start small, look at it the way a user would, and fix what gets in their way. Then do it again.

| Step | What I do | An example |
|---|---|---|
| **1. Ship small** | Build a version that answers the core question | The Data Quality Dashboard started with one question: can we trust this data? |
| **2. Review as a user** | Check it against the business questions, the data and real screens (desktop, phone, dark mode) | I read v2.1 as a non-technical viewer |
| **3. Name the problem** | Write down what's missing, confusing or broken | It was correct, but terms like "Validity" assumed too much knowledge |
| **4. Make the smallest fix** | Change only what solves that problem | Plain-language tooltips, and one redundant table removed (v2.2) |
| **5. Check and log it** | Test it again, record what changed and why, and go round again | Tested with mouse and keyboard, on desktop and phone, in light and dark mode |
| **6. Make it stick** | If it could happen again, turn the fix into a rule or a check | An error no check had caught became check CON-018 ([more examples](#user-content-rules)) |

**Every version is held to the same principles**
- **Every number has context:** a target, a status, or a comparison.
- **Status is never colour alone:** an icon and a label always go with the colour.
- **Every chart's data is reachable without the chart:** through keyboard-accessible tooltips or an equivalent list.
- **Summary first, detail on demand.**
- **Explain it on the page:** if I'd need to explain something in a meeting, the dashboard should explain it instead.

<a name="at-a-glance"></a>

## 2. What I've iterated on

| Area | Iterations | Changes | What most of the work was about |
|---|:---:|:---:|---|
| [**Data Quality Dashboard**](3b-Iteration-Log-Data-Quality-Dashboard) | **10** | 62 | Making results easy to find and understand, then making every warning worth acting on |
| [**Landing page**](3b-Iteration-Log-Landing-Page) | **4** | 8 | Putting content first, making every click do what its name says, and keeping the pictures current |
| [**Executive Scorecard**](3b-Iteration-Log-Executive-Scorecard) | **9** | 21 | Comparing quarters as well as months, clearer change labels and fairer, labelled charts |
| [**Self-Service & Channel Shift**](3b-Iteration-Log-Self-Service-and-Channel-Shift) | **14** | 31 | Showing how containment and the request mix fit together, a trend that shows small changes, month clicks that behave as expected, and lists sorted the way the reader needs |
| [**Service & Access Operations**](3b-Iteration-Log-Service-and-Access-Operations) | **13** | 16 | Explaining the gaps and spikes on the daily chart, showing the trend beneath them, and making heatmap clicks visible in the table |
| [**Workforce Management**](3b-Iteration-Log-Workforce-Management) | **17** | 17 | Making it clear how far each day was from target, keeping the picked day in view on every pane, and giving tiles only to metrics that move |
| [**Agent & Team Coaching**](3b-Iteration-Log-Agent-and-Team-Coaching) | **12** | 12 | Making the guide to the page easy to find and understand, showing that agents can be clicked, and plainer column names |
| [**Performance Driver Explorer**](3b-Iteration-Log-Performance-Driver-Explorer) | **5** | 5 | Making the drill-down trail appear only when there's somewhere to go back to, making the waterfall chart read as a walk of a named metric, and showing the change on the small panels in time order |
| [**Forecasting & Staffing**](3b-Iteration-Log-Forecasting-and-Staffing) | **19** | 46 | A first version that walks through the forecast, handle time, Erlang C and shrinkage, with every input linked to the answer |
| [**Process Stability Monitor**](3b-Iteration-Log-Process-Stability-Monitor) | **5** | 12 | Explaining the σ limits, why they step in and out, how long the baseline is, which points each count counts, and which way each signal points |
| [**Customer Experience**](3b-Iteration-Log-Customer-Experience) | **12** | 31 | Making each card tell its story in business language: what each gap means, what each group or problem is worth to the overall result, which changes are clear, who isn't satisfied, and why |
| [**Customer & Persona Insights**](3b-Iteration-Log-Customer-and-Persona-Insights) | **15** | 45 | Explaining what each column, persona and segment means, and what each group and chart line is compared with, without adding clutter |
| [**Product Launch Impact**](3b-Iteration-Log-Product-Launch-Impact) | **4** | 16 | Making it clear what you can click (which launch, which card) and what it changes, and telling who each launch reached and how it compared with its plan as stories |
| [**Operational dashboards**](3b-Iteration-Log-Operational-Dashboards) (ten, improved together) | **19** | 50 | Accessibility, correct figures, clearer wording, honest axes and fuller persona descriptions |
| [**AI chat**](3b-Iteration-Log-AI-Chat) | **33** | 87 | More careful answers, better suggested questions, charts, persona profiles, checking answers against the database, and reader reports |
| **Total** | **191** | **459** | |

*An iteration is one round of review and change after the first version. First versions aren't counted. Changes are the rows in each area's lists; for the AI chat, the main fixes after each test run or review.*

<a name="rules"></a>

## 3. Lessons that became rules

Some fixes solve one problem. The best ones also make it harder for the problem to come back.

| What was caught | What caught it | What happens every time now |
|---|---|---|
| **A list looked unsorted** because it was ordered by a column far to the right | I noticed on the channel shift list | Lists are sorted by their main count, largest first, and say so ([details](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-5)) |
| **Clicking a month hid the later ones,** with no way back from the chart | I got stuck using it | Every click can be undone where it was made, and the later months stay in view ([details](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-3)) |
| **A longer month looked like growth:** phone contacts "rose" 3.3% from September to October 2026, but fell 0.1% a day | A review against data visualization practices | Totals are drawn per day, and the change per day is shown ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-viz)) |
| **"Too few" said something was missing, not what** | I found it confusing | Values below their minimum say "low volume", and a hover gives the count against the minimum ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol)) |
| **A trend crossing into a new year hid the year** on most marks ("Nov, Dec, Jan '26"), and month names took space | I asked for it | Every date axis mark shows the year in the shortest form: 11/15/26 for days and weeks, 1/26 for months ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-dates)) |
| **Cut-off axes made small changes look large** on line charts | I noticed on the containment chart | First, every axis started at zero, but many trends became straight lines. Now trends are zoomed in, say so in plain words and can be switched to start at zero; bars always start at zero ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zoom)) |
| **The landing page pictures still showed "better" and "worse"** after the labels changed on the dashboards | I noticed on the landing page | Any change that affects a landing page picture also regenerates it; a script keeps the framing the same ([details](3b-Iteration-Log-Landing-Page#user-content-landing-v2-1)) |
| **A picked date scrolled out of view,** and each dashboard marked it differently | I lost track of the picked day on Workforce, then asked for it everywhere | A picked day or month gets the same box, sticky blue chip and "Click × to…" line on five dashboards, from shared code and a Style Guide rule ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-picked)) |
| **"How to read this page" didn't look clickable:** blue text with no arrow, and two other pages had the same in black | I couldn't tell it was a link on Agent & Team Coaching | Page help is a light-blue pill with an arrow that opens on click, never a hover, from shared code and a Style Guide rule ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-help)) |
| **A period could end part-way through a week or month,** so a half-month was compared with a full one | I asked for complete weeks and months only | Only complete Sunday-to-Saturday weeks and calendar months can be chosen ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-periods)) |
| **Scheduled staff were counted in the wrong 15 minutes** while all 100 checks passed | Building the Workforce dashboard | Check CON-018 compares the summary with agent schedules ([v3.4](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-4)) |
| **Five warnings appeared on every run** about history already reviewed | I asked why they were there every day | Every check follows one standard for what counts as a failure or a warning ([v3.2](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-2)) |
| **Alert titles named a symptom, not the cause** | A dry run with alerts off | Problems are grouped by cause, and rule changes are rehearsed on a copy first ([v3.1](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-1), [v3.2](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-2)) |
| **"No duplicate contact events" read like good news** when it was a warning | Building the v2.2 tooltips | Findings are worded as findings; the same rule was reused in v3 ([v2.2](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v2-2), [v3](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3)) |
| **Some meaning relied on color alone** | An accessibility review | Shapes, words or patterns always go with color ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-1)) |

**The pattern:** most were found by using the dashboards or asking a simple question. Automated checks now keep some of them from returning; others still depend on following the rule.

<a name="areas"></a>

## 4. The iterations, area by area

Each area has its own page: a short summary table, then the full story of each iteration. Click the arrow beside an iteration to open it.

- <a name="area-dq"></a>[**Data Quality Dashboard**](3b-Iteration-Log-Data-Quality-Dashboard): 10 iterations · 62 changes
- <a name="area-landing"></a>[**Landing page**](3b-Iteration-Log-Landing-Page): 4 iterations · 8 changes
- <a name="area-exec"></a>[**Executive Scorecard**](3b-Iteration-Log-Executive-Scorecard): 9 iterations · 21 changes
- <a name="area-self"></a>[**Self-Service & Channel Shift**](3b-Iteration-Log-Self-Service-and-Channel-Shift): 14 iterations · 31 changes
- <a name="area-service"></a>[**Service & Access Operations**](3b-Iteration-Log-Service-and-Access-Operations): 13 iterations · 16 changes
- <a name="area-workforce"></a>[**Workforce Management**](3b-Iteration-Log-Workforce-Management): 17 iterations · 17 changes
- <a name="area-coaching"></a>[**Agent & Team Coaching**](3b-Iteration-Log-Agent-and-Team-Coaching): 12 iterations · 12 changes
- <a name="area-drivers"></a>[**Performance Driver Explorer**](3b-Iteration-Log-Performance-Driver-Explorer): 5 iterations · 5 changes
- <a name="area-forecast"></a>[**Forecasting & Staffing**](3b-Iteration-Log-Forecasting-and-Staffing): 19 iterations · 46 changes
- <a name="area-stability"></a>[**Process Stability Monitor**](3b-Iteration-Log-Process-Stability-Monitor): 5 iterations · 12 changes
- <a name="area-cx"></a>[**Customer Experience**](3b-Iteration-Log-Customer-Experience): 12 iterations · 31 changes
- <a name="area-personas"></a>[**Customer & Persona Insights**](3b-Iteration-Log-Customer-and-Persona-Insights): 15 iterations · 45 changes
- <a name="area-launch"></a>[**Product Launch Impact**](3b-Iteration-Log-Product-Launch-Impact): 4 iterations · 16 changes
- <a name="area-ops"></a>[**Operational dashboards**](3b-Iteration-Log-Operational-Dashboards): 19 iterations · 50 changes
- <a name="area-chat"></a>[**AI chat**](3b-Iteration-Log-AI-Chat): 33 iterations · 87 changes

---
← [3a — Dashboard Design & First Version](3a-Dashboard-Design) · [Home](Home) · **Next:** [3c — AI Chat in the Dashboard](3c-AI-Chat) →
