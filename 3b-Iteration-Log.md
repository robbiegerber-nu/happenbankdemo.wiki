# 3b — Iteration Log

[Home](Home) › 3 — Dashboards › **3b — Iteration Log**

<details>
<summary><b>On this page</b> (4 sections)</summary>

- [1. How I iterate](#user-content-how-i-iterate)
- [2. What I've iterated on](#user-content-at-a-glance)
- [3. Lessons that became rules](#user-content-rules)
- [4. The iterations, area by area](#user-content-areas)
  - [Data Quality Dashboard](#user-content-area-dq)
  - [Landing page](#user-content-area-landing)
  - [Executive Scorecard](#user-content-area-exec)
  - [Self-Service & Channel Shift](#user-content-area-self)
  - [Service & Access Operations](#user-content-area-service)
  - [Workforce Management](#user-content-area-workforce)
  - [Agent & Team Coaching](#user-content-area-coaching)
  - [Performance Driver Explorer](#user-content-area-drivers)
  - [Forecasting & Staffing](#user-content-area-forecast)
  - [Process Stability Monitor](#user-content-area-stability)
  - [Customer Experience](#user-content-area-cx)
  - [Customer & Persona Insights](#user-content-area-personas)
  - [Product Launch Impact](#user-content-area-launch)
  - [Operational dashboards](#user-content-area-ops)
  - [AI chat](#user-content-area-chat)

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
| [**Data Quality Dashboard**](#user-content-area-dq) | **10** | 62 | Making results easy to find and understand, then making every warning worth acting on |
| [**Landing page**](#user-content-area-landing) | **4** | 8 | Putting content first, making every click do what its name says, and keeping the pictures current |
| [**Executive Scorecard**](#user-content-area-exec) | **9** | 21 | Comparing quarters as well as months, clearer change labels and fairer, labelled charts |
| [**Self-Service & Channel Shift**](#user-content-area-self) | **14** | 31 | Showing how containment and the request mix fit together, a trend that shows small changes, month clicks that behave as expected, and lists sorted the way the reader needs |
| [**Service & Access Operations**](#user-content-area-service) | **13** | 16 | Explaining the gaps and spikes on the daily chart, showing the trend beneath them, and making heatmap clicks visible in the table |
| [**Workforce Management**](#user-content-area-workforce) | **17** | 17 | Making it clear how far each day was from target, keeping the picked day in view on every pane, and giving tiles only to metrics that move |
| [**Agent & Team Coaching**](#user-content-area-coaching) | **12** | 12 | Making the guide to the page easy to find and understand, showing that agents can be clicked, and plainer column names |
| [**Performance Driver Explorer**](#user-content-area-drivers) | **5** | 5 | Making the drill-down trail appear only when there's somewhere to go back to, making the waterfall chart read as a walk of a named metric, and showing the change on the small panels in time order |
| [**Forecasting & Staffing**](#user-content-area-forecast) | **19** | 46 | A first version that walks through the forecast, handle time, Erlang C and shrinkage, with every input linked to the answer |
| [**Process Stability Monitor**](#user-content-area-stability) | **5** | 12 | Explaining the σ limits, why they step in and out, how long the baseline is, which points each count counts, and which way each signal points |
| [**Customer Experience**](#user-content-area-cx) | **12** | 31 | Making each card tell its story in business language: what each gap means, what each group or problem is worth to the overall result, which changes are clear, who isn't satisfied, and why |
| [**Customer & Persona Insights**](#user-content-area-personas) | **15** | 45 | Explaining what each column, persona and segment means, and what each group and chart line is compared with, without adding clutter |
| [**Product Launch Impact**](#user-content-area-launch) | **4** | 16 | Making it clear what you can click (which launch, which card) and what it changes, and telling who each launch reached and how it compared with its plan as stories |
| [**Operational dashboards**](#user-content-area-ops) (ten, improved together) | **19** | 50 | Accessibility, correct figures, clearer wording, honest axes and fuller persona descriptions |
| [**AI chat**](#user-content-area-chat) | **32** | 86 | More careful answers, better suggested questions, charts, persona profiles, checking answers against the database, and reader reports |
| **Total** | **190** | **458** | |

*An iteration is one round of review and change after the first version. First versions aren't counted. Changes are the rows in each area's lists; for the AI chat, the main fixes after each test run or review.*

<a name="rules"></a>

## 3. Lessons that became rules

Some fixes solve one problem. The best ones also make it harder for the problem to come back.

| What was caught | What caught it | What happens every time now |
|---|---|---|
| **A list looked unsorted** because it was ordered by a column far to the right | I noticed on the channel shift list | Lists are sorted by their main count, largest first, and say so ([details](#user-content-self-v1-5)) |
| **Clicking a month hid the later ones,** with no way back from the chart | I got stuck using it | Every click can be undone where it was made, and the later months stay in view ([details](#user-content-self-v1-3)) |
| **A longer month looked like growth:** phone contacts "rose" 3.3% from September to October 2026, but fell 0.1% a day | A review against data visualization practices | Totals are drawn per day, and the change per day is shown ([details](#user-content-ops-viz)) |
| **"Too few" said something was missing, not what** | I found it confusing | Values below their minimum say "low volume", and a hover gives the count against the minimum ([details](#user-content-ops-lowvol)) |
| **A trend crossing into a new year hid the year** on most marks ("Nov, Dec, Jan '26"), and month names took space | I asked for it | Every date axis mark shows the year in the shortest form: 11/15/26 for days and weeks, 1/26 for months ([details](#user-content-ops-dates)) |
| **Cut-off axes made small changes look large** on line charts | I noticed on the containment chart | First, every axis started at zero, but many trends became straight lines. Now trends are zoomed in, say so in plain words and can be switched to start at zero; bars always start at zero ([details](#user-content-ops-zoom)) |
| **The landing page pictures still showed "better" and "worse"** after the labels changed on the dashboards | I noticed on the landing page | Any change that affects a landing page picture also regenerates it; a script keeps the framing the same ([details](#user-content-landing-v2-1)) |
| **A picked date scrolled out of view,** and each dashboard marked it differently | I lost track of the picked day on Workforce, then asked for it everywhere | A picked day or month gets the same box, sticky blue chip and "Click × to…" line on five dashboards, from shared code and a Style Guide rule ([details](#user-content-ops-picked)) |
| **"How to read this page" didn't look clickable:** blue text with no arrow, and two other pages had the same in black | I couldn't tell it was a link on Agent & Team Coaching | Page help is a light-blue pill with an arrow that opens on click, never a hover, from shared code and a Style Guide rule ([details](#user-content-ops-help)) |
| **A period could end part-way through a week or month,** so a half-month was compared with a full one | I asked for complete weeks and months only | Only complete Sunday-to-Saturday weeks and calendar months can be chosen ([details](#user-content-ops-periods)) |
| **Scheduled staff were counted in the wrong 15 minutes** while all 100 checks passed | Building the Workforce dashboard | Check CON-018 compares the summary with agent schedules ([v3.4](#user-content-v3-4)) |
| **Five warnings appeared on every run** about history already reviewed | I asked why they were there every day | Every check follows one standard for what counts as a failure or a warning ([v3.2](#user-content-v3-2)) |
| **Alert titles named a symptom, not the cause** | A dry run with alerts off | Problems are grouped by cause, and rule changes are rehearsed on a copy first ([v3.1](#user-content-v3-1), [v3.2](#user-content-v3-2)) |
| **"No duplicate contact events" read like good news** when it was a warning | Building the v2.2 tooltips | Findings are worded as findings; the same rule was reused in v3 ([v2.2](#user-content-v2-2), [v3](#user-content-v3)) |
| **Some meaning relied on color alone** | An accessibility review | Shapes, words or patterns always go with color ([details](#user-content-ops-1)) |

**The pattern:** most were found by using the dashboards or asking a simple question. Automated checks now keep some of them from returning; others still depend on following the rule.

<a name="areas"></a>

## 4. The iterations, area by area

Each area has a short summary table. For the full story of an iteration, click the arrow beside it under the table.

---

<a name="area-dq"></a>

### Data Quality Dashboard

**10 iterations · 62 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/quality.html)

Automated checks that show whether the data can be trusted.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v2**](#user-content-v2) | v1 had no history, so it couldn't show the data improving | Health trend across runs, a "what changed" panel, and a scorecard you can click | 8 |
| [**v2.1**](#user-content-v2-1) | Reviewers needed to see what an earlier run had found | Run picker and shareable links to any run | 5 |
| [**v2.2**](#user-content-v2-2) | Read as a non-technical viewer, it was correct but assumed too much knowledge | Plain-language tooltips and worked examples; removed a redundant table | 6 |
| [**v2.3**](#user-content-v2-3) | "Data Product Health" was jargon | Renamed Data Quality Dashboard everywhere | 1 |
| [**v2.4**](#user-content-v2-4) | "Fail → Pass" said that something changed, but not what | Before-and-now detail for every changed check | 2 |
| [**v3**](#user-content-v3) | "Can we trust it?" was answered; the follow-up questions weren't | Tabs for column profiles, daily volume with events, and rules | 8 |
| [**v3.1**](#user-content-v3-1) | The checks needed to be shown working on live, daily data | Incidents, GitHub alerts and a daily load card | 8 |
| [**v3.2**](#user-content-v3-2) | Five checks warned on every run about history already reviewed | Reviewed all 99 checks; a clean day now scores 100 | 10 |
| [**v3.3**](#user-content-v3-3) | The page needed to match the new style guide | Shared header, links, downloads and table views | 10 |
| [**v3.4**](#user-content-v3-4) | The Workforce dashboard exposed an error no check had caught | New check CON-018; clearer tooltips and phone filters | 4 |

**The pattern:** early versions added capability, then v2.x made it understandable. v3 and v3.1 added capability again, v3.2 changed what the checks measured, and v3.3 and v3.4 brought the page up to the standard of the newer dashboards.

<details>
<summary><b>What kinds of changes were they?</b></summary>

| Type | Changes | What it means |
|---|:---:|---|
| **Usability** | 15 | Makes something faster or easier to *do* or *find* |
| **Clarity** | 13 | Makes something easier to *understand* |
| **Methodology** | 12 | Changes how something is measured, calculated or recorded |
| **Fixes & polish** | 12 | Corrects something broken or untidy |
| **Insight** | 10 | Adds information or analysis the user couldn't get before |

Each change is counted once, by its main reason. Only changes a user can see are counted.

</details>

#### Details

<a name="v1"></a>

<details>
<summary><b>v1 &middot; Can we trust this data? (first version)</b></summary>

**Goal:** a small first version answering one question. **Data:** run 1 (96.8, 2 failures).

| Built | Why | Type |
|---|---|---|
| Summary tiles: health score, checks run, tables and rows monitored | One-glance answer before any detail | Baseline |
| Scorecard: tables × six quality dimensions, status icon + label + score | Shows *where* problems are, not just how many | Baseline |
| Check results: every rule with description, measured value and limits, filterable | The evidence behind every score | Baseline |

![Dashboard v1](images/dashboard-v1.png)

**Review found**
- No history to show the data improving
- No view of what changed between runs
- The scorecard and the check list weren't connected
- Two small layout/copy bugs
- Two real data defects, fixed in [Data Discovery](2a-Data-Discovery)

</details>

<a name="v2"></a>

<details>
<summary><b>v2 &middot; Is it getting better?</b> &nbsp;(8 changes)</summary>

**Goal:** prove the fixes worked. **Data:** runs 1–5 (latest 98.4).

| Change | Why | Type |
|---|---|---|
| **Health over time** trend chart | Shows the effect of each fix across runs | Insight |
| **Change vs. previous run** on the score tile (▲ +3.1) and a **"What changed"** panel (e.g. Fail → Pass) | Reviewers want to know what moved, not re-read 99 rows | Insight |
| Per-run scores in scorecard tooltips; "was Fail" / "new rule" on check rows | The same "what changed" context at every level | Insight |
| **Click a scorecard cell** to filter the check results to it | Summary first, detail on demand | Usability |
| Fixed tile wrapping and "1 rows" | Polish noticed in v1 review | Fixes & polish |

![Dashboard v2](images/dashboard-v2.png)

**Found and fixed while building v2**

| Found and fixed | Type |
|---|---|
| **Phone sideways scrolling:** hidden screen-reader labels widened the page to 654px on a 375px phone; anchored them to their container | Fixes & polish |
| **Tiny chart text on phones:** the chart shrank as a whole (11px text became about 5px); it now redraws at its real width | Fixes & polish |
| **New-data edge cases:** a scorecard row with no table behind it read "— rows ·", and units read "1 columns"; both fixed | Fixes & polish |

</details>

<a name="v2-1"></a>

<details>
<summary><b>v2.1 &middot; Show me an earlier run</b> &nbsp;(5 changes)</summary>

**Request:** open on the latest run, but let reviewers look back at any run, e.g. what run 1 flagged before the fixes.

| Change | Why | Type |
|---|---|---|
| **"Viewing" run picker**, defaulting to the latest run | The current state comes first; history is one click away | Usability |
| **Shareable `?run=3` links**; Back/Forward move between runs | Lets you point a colleague at a specific run | Usability |
| **"You're viewing an earlier run"** banner with *Back to latest* | An old run can never be mistaken for today's state | Clarity |
| Every section follows the selected run | An old run should read exactly as it did at the time, including its own "what changed" | Methodology |
| Each run exported separately, with rule wording **as it was at that run** | History isn't rewritten when rules are refined later | Methodology |

**Engineering note**

Switching runs meant every section had to redraw cleanly, so the script was restructured around one "current run" state with event handlers wired once. A request counter ignores slow responses if you switch quickly. Verified: default load, dropdown, chart click, Back/Forward, deep links, invalid `?run=99` (falls back to latest), phone in dark mode.

</details>

<a name="v2-2"></a>

<details>
<summary><b>v2.2 &middot; Explain it on the page</b> &nbsp;(6 changes)</summary>

**Goal:** a business user should understand every number without asking anyone. Reviewing v2.1 *as a non-technical viewer* showed the dashboard was correct but assumed too much knowledge: terms like "Validity" and "Warn / fail above", and a score whose maths wasn't visible.

| Change | Why | Type |
|---|---|---|
| **Removed the runs table** beside the trend chart; the chart now fills the full width | It repeated what the chart's hover already shows, and stretched the chart card, leaving empty space. Less to read, more room for the chart. *Trade-off:* it was the chart's table twin, so the principle was reworded. Run details remain reachable by keyboard tooltips and in the run picker. | Usability |
| **Warning and failure tooltips** on the Checks run tile listing which checks they are | The answer was already further down the page, but needed scrolling and filtering. Now it's one hover away, in plain words, e.g. "Unusual contact volume days · Customer contacts · 4 days flagged". | Usability |
| **"How is the score calculated?"** tooltip on the health score (ⓘ) | A score nobody can explain is a score nobody trusts. It shows the rules (pass = full credit, warning = half, failure = none; important checks count more) and **this run's actual maths**: 254 of 258 points = 98.4. | Clarity |
| **Plain-English tooltips on the scorecard column titles** | "Completeness" or "Consistency" is data-team jargon. Each now opens with the simple question it answers ("Is anything missing?", "Do the numbers agree?") plus everyday examples. | Clarity |
| **Worked example** in the Table score tooltip | Even with the rules explained, the numbers were hard to reproduce. The example lists a real table's checks with their points and adds them up to the exact number in the scorecard (e.g. 13.5 of 14 = 96). | Clarity |
| **Plain-language tooltips on the Check results column headers** | Headers like "Dimension", "Severity" and "Warn / fail above" weren't self-explanatory. Each now says what the column holds, e.g. "0 days / 10 days means even one flagged day is a warning; more than 10 is a failure." | Clarity |

![Dashboard v2.2](images/dashboard-v2.2.png)

**What I learned building v2.2**
- **Build examples from live data, not static text.** The score maths and the worked example are calculated from the run being viewed, so they always match the numbers on screen.
- **Test explanations against every run, not just the latest.** Run 4 first produced a confusing worked example ("0 of 6"); the example now picks a table with a mix of passes and non-passes.
- **Word findings as findings.** A rule named "No duplicate contact events" read like good news when it warned; tooltips now say "Duplicate contact events found".
- **Keep tooltips short.** The worked example first ran to about 700px tall; putting each check on one line roughly halved it.
- Verified with mouse and keyboard, on desktop and phone, in light and dark mode, across all five runs.

</details>

<a name="v2-3"></a>

<details>
<summary><b>v2.3 &middot; Call it what it is</b> &nbsp;(1 change)</summary>

| Change | Why | Type |
|---|---|---|
| Renamed **"Data Product Health"** to **"Data Quality Dashboard"**: the page title, the browser tab, and every link in the wiki and README (the wiki link previously just said "Live dashboard") | "Live dashboard" didn't say what the dashboard is about, and "data product" is data-team jargon. The new name says it in plain words, and leaves room for a separate **Contact Center Dashboard** link alongside it later. | Clarity |

*Screenshots for v1–v2.2 show the old title.*

</details>

<a name="v2-4"></a>

<details>
<summary><b>v2.4 &middot; Show what actually changed</b> &nbsp;(2 changes)</summary>

**Goal:** "Fail → Pass, 1 column → 0 columns" told a business user *that* something changed, not *what*. Each change should explain itself.

| Change | Why | Type |
|---|---|---|
| **Before / Now cards** in "What changed": a plain-language headline (*Fixed: a data field that was never filled in*), the specific items found in each run with the **records or days affected**, and one line on **what happened in the run** | Turns a status flip into a story a business user can follow, e.g. close date "empty on all 4,502,633 records" became "filled in on 217,168 of 2,782,378 records" | Clarity |
| **Evidence captured with every check**, plus a plain-language summary for every run | The cards need the specific items behind each result (which fields, which days, which products). Rules now store this at check time, and runs 1–5 were back-filled from each run's stored results | Methodology |

**Honest gap:** for two earlier findings the underlying records were later fixed or rebuilt, so their evidence is what the investigation found at the time, and the card says so. One of run 4's three flagged products was never recorded.

</details>

<a name="v3"></a>

<details>
<summary><b>v3 &middot; Look inside the data</b> &nbsp;(8 changes)</summary>

**Goal:** the Overview answers "can we trust it?". v3 answers the follow-ups: *what's in each field, when did volume look odd and why, and what exactly does each check do?*

| Change | Why | Type |
|---|---|---|
| **Tabs**: Overview, Columns, Daily volume, Rules, with shareable `?tab=` links that work alongside `?run=` | Three new views would have made one long page; tabs keep the Overview as the first answer | Usability |
| **Columns tab**: every field's % filled in, number of different values, typical values and plain description, with fields that are *always empty* or *the same on every record* flagged | Shows the data's shape directly. Viewing run 1 shows the original defect at a glance: close date always empty, status the same on every record | Insight |
| **Daily volume tab**: records per day against the normal range for that weekday, unusual days marked, and known events, product launches and holidays drawn on the timeline | A volume warning means nothing without context. The chart shows *when*, and whether something real happened that day | Insight |
| **Unusual days table** with a **likely explanation** (e.g. "Day before Christmas Day", "Catch-up after Labor Day"), or "No known event: worth a look" | The chart's table twin, and it does the first step of the investigation for the reader | Clarity |
| **Rules tab**: all 99 checks with plain wording, limits, a result dot for every run, "Added / Refined in run #N" tags, and the SQL under *For the data team* | One place to see what is checked and how each check has behaved over time, without reading code | Insight |
| **Phones open the volume chart on the last 90 days** | 1,000+ daily points at phone width is a solid block; 90 days is readable | Usability |
| **Business events stored as data** (`discovery.dq_event`), plus per-run column profile and volume exports | The timeline's annotations and each run's profile come from the database, not hand-written page text | Methodology |
| Dark mode: the normal-range band was too faint; given its own strength | Found in the dark-mode review | Fixes & polish |

![Dashboard v3: Daily volume tab](images/dashboard-v3.png)

**What I learned building v3**
- **Reuse the earlier lessons.** A Warning row titled "No duplicate contact events" reads as good news, so the Rules tab names non-passing checks as findings, as the tooltips already did.
- **Explanations need a sensible window.** Matching holidays to the exact day missed Sep 4, 2024, two days after Labor Day; the catch-up window is now three days.
- **Flags need a way out.** The one field flagged in the latest run (every site shares a timezone) is legitimate, so the flag's tooltip says when "same value everywhere" is fine.
- Verified: every tab on runs 1–5, `?tab=` and `?run=` together, Back/Forward, arrow keys across tabs and along the chart, phone in dark mode, no console errors.

</details>

<a name="v3-1"></a>

<details>
<summary><b>v3.1 &middot; Catch it, alert it, prove it's fixed</b> &nbsp;(8 changes)</summary>

**Goal:** show the checks working on live, daily data, and make sure every problem can be explained afterwards: *what went wrong, which records, why, and how it was fixed.* How it works, with diagrams: [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline).

| Change | Why | Type |
|---|---|---|
| **Incidents tab**: each problem with what was wrong, checks affected with record counts, cause, fix, fixing file, a day-by-day timeline and its GitHub Issue | The question after "is it broken?" is "what happened and is it fixed?"; this answers it without asking the data team | Insight |
| **Daily load card** on the Overview: every file received, missing or mismatched, rows held and released, incidents opened and resolved | Shows *what arrived* before *what's wrong*: a missing file is the first clue | Insight |
| **GitHub Issue alerts**: opened for a bad day, commented after each run, closed with the cause and fix | Nobody has to watch the dashboard for problems to be noticed | Insight |
| **Evidence for every check**, grouped by day with sample record IDs (was 10 checks) | An alert can name the day and the records; problems are grouped into one incident per bad day instead of one per check | Methodology |
| **A moving end date** and day-aware cross-day checks | The period now ends at the latest day loaded; an email answered the next day isn't reported as a problem | Methodology |
| **Run picker and trend chart show the day the data is for** (e.g. "data for Thu, Nov 5") | With daily loads, the date the check ran says nothing; the business day does | Clarity |
| Trend chart labels thinned to fit 20 runs on a phone | Found in the phone review: 20 labels overlapped | Fixes & polish |
| Run summaries count incidents open *as of that run* | Found in review: regenerated summaries said "no incidents open" on runs that had two | Fixes & polish |

![Dashboard v3.1: Incidents tab on run #10](images/dashboard-v3.1.png)

**Result:** 10 incidents over 15 days. 9 were alerted and fixed, each within one or two runs; 1 (Veterans Day) was explained without an alert. The final run scored 98.4 with every check back to its starting result.

**What I learned building v3.1**
- **Test the fix path, not just the failure.** A dry run of 1–3 November with alerts off caught three problems before any real Issue was raised: titles naming a symptom instead of the cause, volume counted as 17,852 "days", and a summary with a missing full stop.
- **Constraints shape what checks can see.** Duplicate surveys couldn't be planted: the database's own unique and range constraints reject them first. That's good design, and it moved the demo problem to one the database allows.
- **Profile performance matters at daily cadence.** Each run took 9 to 56 minutes until profiling got more sort memory for its session; then it took about 7.
- **Group by cause, not by check.** One duplicated file failed 7 checks; dated evidence turns that into one incident and one alert.

</details>

<a name="v3-2"></a>

<details>
<summary><b>v3.2 &middot; Every warning means something new</b> &nbsp;(10 changes)</summary>

**Goal:** after v3.1, five checks warned on every run about history that had already been reviewed, and a clean day scored 98.4. A warning that never goes away is one people learn to ignore. I reviewed every check against one standard: **Fail** = records are wrong or missing (incident and alert); **Warning** = unusual, needs a recorded decision; **Pass** = nothing new to record.

| Change | Why | Type |
|---|---|---|
| **Trend chart labels every run by the date its data runs through**, with "Building the checks" and "Daily loads" phases | Runs 1–5 showed the day the check ran and runs 6–20 the day the data was for; now every label means the same thing | Clarity |
| **Explained and reviewed findings stop warning** (5 checks). Holidays, known events and product launches explain unusual days by rule; a person's review is recorded with its reason. Both stay listed in the check's details | The same reviewed days warned on every run for months | Methodology |
| **Percentage checks measure the latest day** (4 checks) | Over three years, a whole bad day moved them by about 0.1 point, so they could never see one | Methodology |
| **Volume checks compare the latest day with normal for each feed** (8 checks), replacing "at least 100,000 rows in total" | The smallest table had 125,290 rows, so a missing day could never trip them; five feeds had no daily volume check at all | Methodology |
| **Freshness checks count open days** (8 checks) | On 9 Nov the contact file never arrived and the freshness check passed, because one day behind was allowed | Methodology |
| **Low-importance details warn first** (6 checks) and fail only at a meaningful volume | One uncoded survey comment counted as a failure | Methodology |
| **New check: fields that stopped being filled in** | The field checks looked at all history, so a field that stops arriving today couldn't trip them | Insight |

**Proved before going live:** I rehearsed all 15 daily loads on a copy of the database with the new checks and alerts off. Every planted problem was still caught as the same 9 incidents. Every clean day, Veterans Day included, scored **100**. Missing files were caught directly: on 4 Nov the activity file's own volume and freshness checks fired, and on 9 Nov contact freshness fired where it had passed before.

| Found and fixed in the rehearsal | Type |
|---|---|
| **A new check took 7 minutes:** the "latest day" was looked up once per row across 5.9 million contacts; it now runs once per query (the same fix sped up three older checks) | Fixes & polish |
| **The new field check flagged complaint close dates** on the newest day: complaints aren't closed yet when they arrive, so fields that fill in later are left out | Fixes & polish |
| **A missing contact file was headlined as "fields that stopped being filled in"**, a symptom; that check now ranks with the symptoms, so the headline names the missing contacts | Fixes & polish |

**What I learned building v3.2**
- **A check should measure what changed.** Checking all history is right for record-level rules (any bad record is a problem) and wrong for rates and volumes (one day disappears into three years).
- **Explanations need limits.** A holiday explains lower volume; it doesn't explain a day that lost 60% of its records or doubled.
- **Rehearse rule changes on a copy.** The rehearsal found three issues and a slow query without touching the live data or raising a single real alert.

</details>

<a name="v3-3"></a>

<details>
<summary><b>v3.3 &middot; One look across every dashboard</b> &nbsp;(10 changes)</summary>

**Goal:** match the [Dashboard Style Guide](Dashboard-Style-Guide) before building more dashboards.

| Change | Why | Type |
|---|---|---|
| **Shared header, navigation, disclaimer, footer, theme toggle, font and colors** | Every page says plainly that the data is simulated, and they all read as one site | Clarity |
| **Sticky run picker** | Changing the run no longer means scrolling back up | Usability |
| **Copy link, and filters kept in the URL** | A view can be shared exactly as it is | Usability |
| **CSV downloads for tables** | Reviewers can take the rows with them | Usability |
| **Table views for charts** | The same data is available without reading the chart | Usability |
| **Show or hide events** | The timeline can be read without annotations | Usability |
| **Shared date, time and percentage formats** | The same value looks the same on every page | Clarity |
| **44px phone controls** | Easier to tap | Usability |
| Fixed the empty Incidents badge | Found while restyling | Fixes & polish |
| Fixed the cut-off Fail count | Found while restyling | Fixes & polish |

</details>

<a name="v3-4"></a>

<details>
<summary><b>v3.4 &middot; A check for what the checks missed</b> &nbsp;(4 changes)</summary>

**Goal:** make sure the error found by the Workforce Management dashboard can't return unnoticed. Also fix what was left over from the restyle.

| Change | Why | Type |
|---|---|---|
| **New check CON-018:** scheduled staff in the 15-minute summary must match agent schedules within 0.1 FTE | Scheduled staff were counted in the wrong 15 minutes and no check compared the two ([what happened](2a-Data-Discovery#user-content-r02)) | Methodology |
| **Tooltips stay open** while the pointer is over them, and hold still on the same item | They vanished before they could be read or copied; WCAG 2.2 AA requires this | Usability |
| **"Filters (n)" button on phones** (also on the Executive Scorecard) | Matches the other dashboards and leaves more room for the data | Usability |
| **One name and date range for the summer 2025 staffing gap** (Jun 8 – Sep 20) | The timeline called it "Summer staffing crunch", Jun 1 – Aug 31, so it looked like two events | Clarity |

**What I learned building v3.4**
- **Using the data is a check too.** All 100 checks passed while single slots were off by up to 16.3 FTE, because the daily totals were right.

</details>

---

<a name="area-landing"></a>

### Landing page

**4 iterations · 8 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/)

A home page that says what each dashboard is for and what it measures. I decided the setup could be easier to use: the main address opened the Data Quality Dashboard, and the others could only be found through the toolbar menus. I kept the toolbar and introduced this page.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**Mockup review 1**](#user-content-landing-v1) | Users care most about the content, but the picture came first | Moved the text above the picture | 1 |
| [**Mockup review 2**](#user-content-landing-v1) | One card was laid out differently from the rest, which was confusing | Made the Data Quality card match | 1 |
| [**v2**](#user-content-landing-v2) | A link called "Phone service level" opened the whole dashboard, not just phone service level | Metric names became hover-over explanations | 5 |
| [**v2.1**](#user-content-landing-v2-1) | Pictures still showed the old "better" and "worse" labels | Regenerated the six affected pictures, and made it a rule | 1 |

**The pattern:** two rounds on a mockup before publishing (v1), then two after using the published page.

#### Details

<a name="landing-v1"></a>

<details>
<summary><b>v1 &middot; Which dashboard do I need? (first version, after two mockup reviews)</b></summary>

**Goal:** I decided the setup could be easier to use. The main address opened the Data Quality Dashboard, and the only way to find the other dashboards was through the toolbar menus, which give names but not what each one covers. I kept the toolbar and introduced a landing page. I reviewed a working mockup and changed it twice before publishing.

| Change | Why | Type |
|---|---|---|
| **Landing page at the main address**, one card per dashboard, grouped like the toolbar | Users can see everything that's available and choose, instead of opening menus to find out | Usability |
| **Each card has the name, the question it answers, a plain description and its main metrics** | Users can tell which dashboard they need before opening it | Clarity |
| **A picture of each dashboard** | Shows what to expect | Clarity |
| **The whole card opens the dashboard** | A large, easy target | Usability |
| **Mockup review: text moved above the picture** | Users care most about the content, so it comes first | Usability |
| **Mockup review: the Data Quality card made the same as the rest** | It was the only one with the picture beside the text, which was confusing | Clarity |
| **Data Quality moved to its own page**; old links to a run, tab, filter or incident go there automatically | Made room for the landing page without breaking shared links | Usability |

![Landing page v1: metric names as links](images/landing-v1.png)

**Review found**
- The metric names were links, and that was confusing. Someone who clicks a link called "Phone service level" expects to see only phone service level results. Instead, it opened the whole dashboard.

</details>

<a name="landing-v2"></a>

<details>
<summary><b>v2 &middot; Metric names explain, they don't navigate</b> &nbsp;(5 changes)</summary>

**Goal:** make every click do what the user expects. A metric name now tells you what the metric means, and "Open dashboard" takes you there.

| Change | Why | Type |
|---|---|---|
| **Metric names became hover-over explanations** instead of links to the dashboard | A link named after one metric promises only that metric's results, and the dashboard shows much more | Clarity |
| **Each metric explained in plain English** | Users who don't know a term can understand it before opening a dashboard | Clarity |
| **Metric names no longer look like buttons:** soft shading and a dotted underline | They look like something to read about, not somewhere to go | Clarity |
| **Pointing at a metric no longer highlights the card, and the gaps between metrics open nothing** | No accidental trips to a dashboard | Usability |
| **The intro line says how the page works** | Hover or tap for the meaning, then "Open dashboard" for the results | Clarity |

The explanations also work by keyboard and by tap, and Esc closes them. axe-core found no violations on the page, in light and dark mode, at desktop and phone widths. It couldn't judge the icon-only menu and theme buttons.

![Landing page v2: the explanation of phone service level](images/landing-v2.png)

**What I learned building v2**
- **A link's name is a promise.** The links worked, and each one selected the right metric. They were still confusing, because the page they opened showed more than the name said.

</details>

<a name="landing-v2-1"></a>

<details>
<summary><b>v2.1 &middot; Pictures that match the dashboards</b> &nbsp;(1 change)</summary>

**Request:** the pictures still showed the old language after the [change labels](#user-content-ops-labels) were updated.

| Change | Why | Type |
|---|---|---|
| **Six pictures regenerated** (Executive Scorecard, Service, Coaching, Drivers, Customer Experience and Launch) | The landing page should show what users will find when they open a dashboard | Fixes & polish |

The other six showed no old labels, so they were left alone.

**What I learned building v2.1**
- **A picture is a copy, and copies go out of date.** A change to a dashboard isn't finished until its picture matches. That is now a [rule](#user-content-rules), and a script takes the pictures with the same framing.

</details>

---

<a name="area-exec"></a>

### Executive Scorecard

**9 iterations · 21 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/executive.html)

One page for leaders: 17 KPIs against target.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.1**](#user-content-exec-v1-1) | The scorecard could only show a month, so leaders couldn't compare one quarter with another | A Month or Quarter switch, quarter comparisons, and choices that name the period they mean | 8 |
| [**v1.2**](#user-content-exec-v1-2) | "Better" and "worse" felt harsh, and wrapped awkwardly on the cards | "Improved" and "Slipped", shown first with the amount below | 2 |
| [**v1.3**](#user-content-exec-v1-3) | Cut-off axes can make a change look more dramatic than it is | The trend chart and the small trends on the tiles start at zero | 1 |
| [**v1.4**](#user-content-exec-v1-4) | A review against data visualization practices | Contacts drawn per day, and a key to the events | 2 |
| [**v1.5**](#user-content-exec-v1-5) | Starting at zero made trends look like straight lines | Trends are zoomed in, say so, and can start at zero | 1 |
| [**v1.6**](#user-content-exec-v1-6) | I asked that every axis mark show the year, as briefly as possible | Short numeric dates with the year on the trend axis (12/25, 1/26; quarters stay Q1 '26) | 1 |
| [**v1.7**](#user-content-exec-v1-7) | I found the breakdown under each trend confusing: dashed lines with no explanation, no axis and no headings | Column headings, a value axis, a named target, and a gap-to-target column | 4 |
| [**v1.8**](#user-content-exec-v1-8) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](#user-content-ops-bands)) | 1 |
| [**v1.9**](#user-content-exec-v1-9) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](#user-content-ops-lowvol)) | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). It was also part of the rounds under [Operational dashboards](#user-content-area-ops).

#### Details

<a name="exec-v1-9"></a>

<details>
<summary><b>v1.9 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](#user-content-ops-lowvol) round.

</details>

<a name="exec-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](#user-content-ops-bands) round.

</details>

<a name="exec-v1-7"></a>

<details>
<summary><b>v1.7 &middot; A breakdown that explains itself</b> &nbsp;(4 changes)</summary>

**Request:** make the breakdown under each KPI's trend (for example, occupancy by site) easier to read, with an axis and column headings where they help. I chose labelled bars from three options; the others were a zoomed dot plot and a table only.

| Change | Why | Type |
|---|---|---|
| **Column headings** (site, queue, reason or category; the KPI; Value; Gap to target; Status) **and a value axis** above the bars | Nothing said what each column or bar length meant | Clarity |
| **The target is named:** a shaded band for a target range, a dashed line for a single target, both explained in the line under the title and in a key | Two unlabelled dashed lines looked like gridlines | Clarity |
| **Gap to target column,** e.g. "4.5 pts under", or "Met" | Bars start at zero, so a 2-point miss is hard to see; the number says it | Insight |
| **Status in full words** ("✕ Off target", "! Watch"). **On phones,** the name, value and status share a line, with a full-width bar under it | "✕ off" was terse, and the columns overlapped at phone width | Usability |

Applies to every KPI's breakdown, by queue, contact reason, complaint category or site. Bars still start at zero, and the order is unchanged: the weakest first.

![Executive Scorecard v1.7: occupancy by site, with headings, an axis, the target range and gap to target](images/executive-v1.7.png)

**How it was checked:** occupancy, phone service level, NPS (which goes below zero), complaints (no target), customer satisfaction and first contact resolution, at desktop and phone widths, in light and dark mode. No labels overlap. axe-core found no violations in the breakdown and left some text contrast undecided. The Home page picture shows only the tiles, so it didn't need regenerating.

</details>

<a name="exec-v1-6"></a>

<details>
<summary><b>v1.6 &middot; The year on every month</b> &nbsp;(1 change)</summary>

**What I changed:** the 24-month trend labeled months "Feb", "Mar", with the year only on January. Every mark now reads 2/26, 3/26. Quarter marks already carried the year (Q1 '26) and stay. Every month still fits on a desktop. Part of the shared [dates on axes](#user-content-ops-dates) round.

</details>

<a name="exec-v1-5"></a>

<details>
<summary><b>v1.5 &middot; Zoomed trends that say so</b> &nbsp;(1 change)</summary>

| Change | Why | Type |
|---|---|---|
| **The trend chart and the tiles' small trends are zoomed in,** with a line that says so and a "Start at zero" button. One choice controls both | Replaces [v1.3](#user-content-exec-v1-3): small changes can be seen, and nobody is misled. Part of a [change to every dashboard](#user-content-ops-zoom) | Insight |

</details>

<a name="exec-v1-4"></a>

<details>
<summary><b>v1.4 &middot; Contacts per day, and an event key</b> &nbsp;(2 changes)</summary>

**Request:** fix the other data visualization practices that weren't being followed.

| Change | Why | Type |
|---|---|---|
| **Contacts offered is drawn per day, and its card adds the change per day** | Months and quarters differ in length. October 2026's +4.3% is +0.9% a day | Methodology |
| **A key under the trend lists the numbered events** | The numbers meant nothing without hovering | Clarity |

Part of a [change to every dashboard](#user-content-ops-viz).

</details>

<a name="exec-v1-3"></a>

<details>
<summary><b>v1.3 &middot; Charts that start at zero</b> &nbsp;(1 change)</summary>

**Request:** no chart on any dashboard should have a cut-off axis.

| Change | Why | Type |
|---|---|---|
| **The trend chart and the tiles' small trends start at zero** | A cut-off axis makes a small change look large. Part of a [change to every dashboard](#user-content-ops-zero) | Methodology |

</details>

<a name="exec-v1-2"></a>

<details>
<summary><b>v1.2 &middot; Kinder, clearer change labels</b> &nbsp;(2 changes)</summary>

**Request:** "better" and "worse" feel harsh. Choose gentler words and a better way to show them.

| Change | Why | Type |
|---|---|---|
| **"Improved" and "Slipped"** replace "better" and "worse" | Says the same thing without sounding like a judgment. "Degraded" and "Declined" were considered: one sounds like a system outage, the other is confusing when a number goes up | Clarity |
| **The result comes first, on its own line,** with the amount below it | The word no longer wraps onto a line by itself, and is easy to scan for | Usability |

</details>

<a name="exec-v1-1"></a>

<details>
<summary><b>v1.1 &middot; Compare quarters as well as months</b> &nbsp;(8 changes)</summary>

**Request:** let users compare quarter over quarter as well as month by month, with date filters that are easy to understand.

| Change | Why | Type |
|---|---|---|
| **"View by" switch: Month or Quarter.** The list beside it then shows only months or only quarters | One choice at a time, so a month can't be compared with a quarter by mistake | Usability |
| **Quarter comparisons:** with the prior quarter, or the same quarter last year | Leaders often review results by quarter, and last year's quarter allows for seasons | Insight |
| **The whole page follows the switch:** headline, tiles, findings, 8-quarter trend, drivers, table and download | Every number on the page covers the same period | Insight |
| **Each comparison names its period,** e.g. "Prior quarter (Q2 2026)" | Nobody has to work out what "prior" means | Clarity |
| **Quarters show their months,** e.g. "Q3 2026 (Jul–Sep)" | Makes clear these are calendar quarters | Clarity |
| **Says when there is nothing to compare with,** and when the data starts | The earliest periods claimed a comparison that didn't exist | Clarity |
| **Quarter results come from the three months' totals** | Averaging three monthly percentages would count a quiet month as much as a busy one | Methodology |
| **Only complete quarters are offered,** and the page names the one left out | A part-quarter is never compared with a full one | Methodology |

![Executive Scorecard v1.1: the quarter view](images/executive-v1.1.jpg)

**How it was checked**
- All 17 KPIs in all 12 quarters (204 results, including the unfinished Q4 2026) matched a separate calculation from the database, to within 0.0001.
- The published monthly values are unchanged. In six month views, the only text that differed from v1.0 was the line naming the comparison.
- Mouse, keyboard, shared links, reset, phone width and dark mode. axe-core found no violations in the quarter view (light and dark, desktop and phone widths); it left some text contrast and label names undecided.

**Good to know**
- Quarters are judged against the same targets as months. There are no separate quarterly targets.
- The scorecard still opens on the last full month. Links shared before this change still work.
- Three KPIs (staffing, adherence and occupancy) needed one more figure in the data export, so a quarter could be calculated exactly.

</details>

---

<a name="area-self"></a>

### Self-Service & Channel Shift

**14 iterations · 31 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/selfservice.html)

Follows requests from phone calls to phone menus and digital channels.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.1**](#user-content-self-v1-1) | Containment rose while the request mix looked stable. Wouldn't the mix change too? | The change in each part of the mix, how containment reaches it, and what the data can't show | 4 |
| [**v1.2**](#user-content-self-v1-2) | A review against data visualization practices | Phone contacts and hours avoided per day, and a key to the events | 2 |
| [**v1.3**](#user-content-self-v1-3) | I clicked the chart several times and couldn't get back | Month clicks that keep the chart in place and can be undone | 4 |
| [**v1.4**](#user-content-self-v1-4) | A clicked month stayed when I moved to another card | A clicked month is temporary; one from the list stays | 2 |
| [**v1.5**](#user-content-self-v1-5) | The channel shift list wasn't in order of contacts | Every list of categories is sorted by its count, largest first | 1 |
| [**v1.6**](#user-content-self-v1-6) | Could readers choose the order? | "Sort by" on three tables, where another order answers another question | 1 |
| [**v1.7**](#user-content-self-v1-7) | Starting every axis at zero made many trends look like straight lines | The trend is zoomed in, says so in plain words, and can be switched to start at zero | 2 |
| [**v1.8**](#user-content-self-v1-8) | I asked that every axis mark show the year, as briefly as possible | Short numeric dates with the year on the trend axis (both monthly charts: 10/25 … 10/26) | 1 |
| [**v1.9**](#user-content-self-v1-9) | I asked for a picked date to behave the same on every dashboard | A picked month is boxed on the trend, with a blue "Month picked" chip in the sticky bar | 1 |
| [**v1.10**](#user-content-self-v1-10) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](#user-content-ops-bands)) | 1 |
| [**v1.11**](#user-content-self-v1-11) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](#user-content-ops-lowvol)) | 1 |
| [**v1.12**](#user-content-self-v1-12) | I asked that anything picked from a list behave the same on every dashboard | A persona clicked in the persona table gets a "Persona picked" chip in the sticky bar, and the whole row is clickable ([details](#user-content-ops-listpick)) | 1 |
| [**v1.13**](#user-content-self-v1-13) | I asked for the same "click a card to chart it" callout as Product Launch Impact | A line above the cards, the charted card joined to the chart like a tab, and cards that lift when pointed at | 3 |
| [**v1.14**](#user-content-self-v1-14) | I asked for the five lower panes to tell a story, like the changes on Product Launch Impact | Two chapters, and each pane leads with a headline written from the figures, then arrows, bars or cards; the tables are under "View as table" | 7 |

The first version is described with the [other dashboards](#user-content-ops-0). It was also part of the rounds under [Operational dashboards](#user-content-area-ops).

#### Details

<a name="self-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Five panes told as a story, in two chapters</b> &nbsp;(7 changes)</summary>

**Request:** look at the dashboard as a whole and improve the story in every pane below "How requests are handled", using the changes on Product Launch Impact ([v1.7](#user-content-launch-v1-7), [v1.8](#user-content-launch-v1-8)) as the example. The five panes were plain tables. I mocked up two or three options for each with the real figures, and built the recommended option for all five.

| Change | Why | Type |
|---|---|---|
| **Two chapters, each with a heading and one line on what it covers.** "Channel shift": How each channel turns out, Where phone's share of contacts moved, Who is moving to digital. "The phone menu": What customers finish in the phone menu, What the menu could take next. Before, channel panes and menu panes were mixed | Each chapter goes from the summary to the detail, so the page reads as one story | Clarity |
| **How each channel turns out: a headline and a card for each channel.** The headline says which channel is largest and whether that changed ("**Chat is now the largest channel:** 47.3% of contacts, up from 41.9%. Phone went from 46.5% to 42.1%."), how the growing channel held up on satisfaction and handle time, and which channel has the highest satisfaction. Each card shows the share of contacts as the big number with last year beside it (blue for more, teal for less), then contacts, CSAT, FCR and AHT with their changes | The largest fact, chat passing phone, was never stated; 60 numbers had equal weight | Clarity |
| **Where phone's share of contacts moved: a headline and an arrow for each contact reason,** from a gray dot at the earlier share to the later share, teal for less and blue for more, with the change in bold when it's beyond chance. The headline says where the share went, why ("customers chose phone less for the same needs (−3.9 pts). A different mix of needs explains only −0.5 pts.") and in which reasons it moved most. It works for every channel in the Channel list. The "By persona" choice is gone, because "Who is moving to digital" now follows this pane | Replaces eight columns, two of them small decimals, with one picture and three sentences | Clarity |
| **Who is moving to digital: a headline and an arrow for each persona,** showing the digital share of contacts only. The headline says how many personas moved beyond chance and which moved most, and names the least and most digital. Clicking a persona still filters the whole page; the picked persona is bold and the others fade | Digital share is where personas differ; menu containment is nearly the same for all of them, so it moved to the table view | Clarity |
| **What customers finish in the phone menu: a headline and one bar for each task.** The blue part is the share finished in the menu, the gray part is customers who called an agent for the same need, and a mark shows the earlier share. The headline says where the menu works, where there is room to grow ("Report Lost Card, where more customers called an agent (2,678) than finished it in the menu (2,277)"), and compares contacts in the 7 days after with the 7 days before. Pointing at a bar shows the counts and the before and after figures | The point that the menu isn't failing customers was in the last two columns and a long note | Clarity |
| **"Phone reasons with no menu task" is now "What the menu could take next",** with the 12 largest reasons sorted into three cards: Good candidates, Maybe, and Needs a person, each with its agent hours and its reasons listed. The rule is written under the cards: a good candidate is handled in under 7m 30s and resolved on the first call at least 80% of the time; needs a person takes 10 minutes or more. The CSV has a new column with each reason's group | The reader had to compare handle time and first contact resolution on every row to find the answer | Clarity |
| **"View as table" on all five panes shows the previous tables** with every column and the Sort by lists; the headline stays above both views | Every number is still one click away, and each picture has a text alternative | Consistency |

**How it was checked:** in the browser for October 2026 against October 2025 (the figures match the tables), with a persona picked against the prior month, and for chat in March 2025 sorted by change; the table view and back on all five panes, clicking a persona in the arrows, the Sort by lists; light and dark mode and a narrow window; nothing runs off the page and no errors. The scale of the two arrow charts is zoomed, and a note says so. The Home page picture shows "How requests are handled", so it didn't change.

The footer version is now v1.14.

</details>

<a name="self-v1-13"></a>

<details>
<summary><b>v1.13 &middot; Cards that say they chart the measure below</b> &nbsp;(3 changes)</summary>

**Request:** add the callout from [Product Launch Impact v1.9](#user-content-launch-v1-9), so it's clear that clicking a card charts it below.

| Change | Why | Type |
|---|---|---|
| **A line above the cards:** "**Click a card to chart it below.** Charting IVR containment now." It names the charted measure and changes with each click. The note on which months are left out moved up under it | Says what clicking does before anyone has to guess | Discoverability |
| **The charted card joins the chart like a tab:** tinted blue with a small arrow pointing down; the chart below has a blue top edge, a "Charted" label, and a subtitle that starts "Click another card above to chart it instead". The arrow shows only when the six cards are in one row, so it never points at another card | Ties the card to the chart it drives | Clarity |
| **Other cards lift slightly when you point at them** (not for people who've asked their system for less motion) | Looks clickable | Discoverability |

**How it was checked:** in the browser: each of the six cards updates the line, the tint and the chart title; three cards in a row (no arrow); phone width in dark mode (two columns, no arrow, nothing off the page); no errors. The Home page picture shows a different part of this page, so it didn't change.

The footer version is now v1.13.

</details>

<a name="self-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A picked persona in the sticky bar</b> &nbsp;(1 change)</summary>

**What I changed:** a persona clicked in the persona table gets a "Persona picked: Digital Native Starter ×" chip in the sticky filter bar, with "Click × to see all personas again", instead of a chip under the title. Clicking anywhere on a row picks it, and the subtitle says "click a persona to filter the whole page". Part of the shared [picked from a list](#user-content-ops-listpick) round. The footer version is now v1.12.

</details>

<a name="self-v1-11"></a>

<details>
<summary><b>v1.11 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](#user-content-ops-lowvol) round.

</details>

<a name="self-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](#user-content-ops-bands) round.

</details>

<a name="self-v1-9"></a>

<details>
<summary><b>v1.9 &middot; A picked month you can't lose</b> &nbsp;(1 change)</summary>

**What I changed:** a month clicked on the trend now gets the same treatment as a picked day on Workforce. It's boxed on the trend, over the existing shading. A blue "Month picked: Aug 2026 ×" chip sits in the sticky filter bar, and beside it a line reads "Click × to go back to the latest month, Oct 2026". The "Month:" chip under the title is gone, since the sticky one replaces it. Part of the shared [picked dates](#user-content-ops-picked) round.

</details>

<a name="self-v1-8"></a>

<details>
<summary><b>v1.8 &middot; The year on every month</b> &nbsp;(1 change)</summary>

**What I changed:** the containment trend and the request mix now label months 10/25 … 10/26, instead of "Oct '25", "Nov" … Part of the shared [dates on axes](#user-content-ops-dates) round.

</details>

<a name="self-v1-7"></a>

<details>
<summary><b>v1.7 &middot; A zoomed trend that says so</b> &nbsp;(2 changes)</summary>

**What I noticed:** after [every axis started at zero](#user-content-ops-zero), many trends looked like straight lines. This dashboard tried a new approach before [the others changed](#user-content-ops-zoom).

| Change | Why | Type |
|---|---|---|
| **The trend is zoomed in to its values.** Its range is at least 5% of the measure's typical value, and a percentage never goes above 100 | Small changes can be seen, without random noise filling the chart | Insight |
| **A line above the chart** says where the scale starts and that changes look bigger, with a "Start at zero" button | Nobody has to notice the axis to read the chart fairly, and the full scale is one click away | Trust |

The choice stays for other cards, filters and months, and in a copied link. Reset returns to the zoomed view. The request mix keeps its full 0–100% scale.

**How it was checked:** all six measures with every persona choice, in both views: 108 checks. Each note matched its axis, full scales started at zero and no point was off the chart. The link, Reset, table view, keyboard focus after switching, and phone width in dark mode were checked too.

</details>

<a name="self-v1-6"></a>

<details>
<summary><b>v1.6 &middot; Choose how a table is sorted</b> &nbsp;(1 change)</summary>

**Request:** keep contacts as the default, but let people sort by other columns where there's a business reason.

| Change | Why | Type |
|---|---|---|
| **"Sort by" on three tables** | Each order answers a different question, and the 12 rows shown are the top 12 for that order | Insight |

| Table | Default | Other orders | Question they answer |
|---|---|---|---|
| Where share moved | Contacts | Change; effect of the move | Where did behavior change most? |
| Menu tasks | Finished in the menu | Phone contacts for the same need; lowest menu share; contacted within 7 days | Where could calls still be avoided? |
| Phone reasons with no menu task | Phone contacts | Agent hours; shortest AHT; highest FCR | Which reason is the best menu candidate? |

**How it was decided:** the main tables on all 11 dashboards were reviewed. Twelve have a business reason for another order; these three come first. Coaching is left out, so nobody is ranked.

**How it was checked:** every order with every channel, persona, "By" and comparison choice, in two months: 1,368 checks of the rows shown, none out of order. Shared links and Reset were checked too.

</details>

<a name="self-v1-5"></a>

<details>
<summary><b>v1.5 &middot; Lists sorted by count</b> &nbsp;(1 change)</summary>

**Request:** always sort the channel shift list by Contacts, largest first, even when filters change. Make it a rule.

| Change | Why | Type |
|---|---|---|
| **The channel shift list is sorted by Contacts, largest first.** So are the channel and persona lists, which had a fixed order. Each says "most contacts first" | It was sorted by "Effect of the move", a column far to the right, so it looked unsorted | Usability |

**The trade-off:** the channel shift list shows 12 reasons, now the 12 with the most contacts rather than the 12 that moved most. A small reason with a large move may only be in the download, which has every reason.

**How it was checked:** every channel, persona and "By" choice with both comparisons, in three months. Every list was in order.

</details>

<a name="self-v1-4"></a>

<details>
<summary><b>v1.4 &middot; A clicked month is temporary</b> &nbsp;(2 changes)</summary>

**Request:** if I click a month on one card's chart and then choose another card, go back to the latest month, like a reset.

| Change | Why | Type |
|---|---|---|
| **Choosing another card ends the chart click.** The page returns to the latest month, or to the month picked from the Month list. Persona and comparison stay | A click explores one card's trend; a new card starts fresh. The list is a choice for the whole page, and lets you compare a month across cards | Usability |
| **A clicked month isn't carried to other dashboards.** One from the list still is | Keeps it temporary everywhere | Usability |

**How it was checked:** on all three dashboards that use this, with and without a month from the list: card or metric changes, clicking again, the chip, the latest month and Reset. Also at phone width and in dark mode, which led to three small fixes: the Driver Explorer's month chip now shows on phones, the selected month is always named on the Self-Service and Customer Experience phone charts, and its shading is stronger in dark mode.

</details>

<a name="self-v1-3"></a>

<details>
<summary><b>v1.3 &middot; Month clicks that can be undone</b> &nbsp;(4 changes)</summary>

**Request:** explain what clicking in the chart does. I clicked several times and couldn't revert it.

**What I found:** clicking a month moved the whole page to it, and redrew the chart to end there. The later months disappeared, so there was nothing to click to come back. Only Reset or the month list could.

| Change | Why | Type |
|---|---|---|
| **The later months stay in view.** For a month older than the last 13, up to six later months stay | You can always click forward again | Usability |
| **Clicking the month again, or the latest month, returns to the latest** | A click should be undone where it was made | Usability |
| **A "Month: May 2026 ×" chip, and the month shaded on the trend** and bold on the mix chart | Shows that the page isn't on the latest month, and removes it in one click | Clarity |
| **The chart says what a click does,** and how to undo it | "Select a month to show it" explained neither | Clarity |

**How it was checked:** on all three dashboards that use this: clicking earlier and later months, clicking again, the chip, the latest month, the month list (including early 2024), Reset and the keyboard. The comparison still works when its month is outside the chart.

</details>

<a name="self-v1-2"></a>

<details>
<summary><b>v1.2 &middot; Totals per day, and an event key</b> &nbsp;(2 changes)</summary>

**Request:** fix the other data visualization practices that weren't being followed.

| Change | Why | Type |
|---|---|---|
| **Phone contacts and hours avoided are drawn per day;** cards and the "What changed" note add the change per day when the months differ in length | Phone contacts "rose" 3.3% from September to October 2026 only because October is longer: they fell 0.1% a day | Methodology |
| **A key under the trend lists the numbered events,** and the one-line legend is gone | The numbers meant nothing without hovering; the legend repeated the title | Clarity |

Part of a [change to every dashboard](#user-content-ops-viz).

</details>

<a name="self-v1-1"></a>

<details>
<summary><b>v1.1 &middot; How containment and the request mix fit together</b> &nbsp;(4 changes)</summary>

**Request:** the top chart says containment improved, but the mix below looks stable. Make it clear.

**What I found:** both charts were right. Containment is a share of calls to the phone menu; the mix is a share of all requests. The mix had shifted, but stacked bars hid it.

| Change | Why | Type |
|---|---|---|
| **"What changed" table** under the mix: each part's change in share and in requests | Only the bottom part of a stacked bar has a steady baseline, so changes in the others are hard to see | Insight |
| **How containment reaches the mix:** the part from containment and the part from menu calls' share of requests | In Oct 2026, +4.3 points of containment was worth +2.4 here; menu calls becoming a smaller share of requests took back 1.1 | Clarity |
| **Says what the data can't show** | Containment was simulated separately from other contacts, so it can't show that one reduced the other | Methodology |
| **Years on the mix chart's months** | Two months had the same name | Clarity |

The containment trend also starts at zero now, with [every other chart](#user-content-ops-zero).

**Good to know:** the claim on the design page that "most demand moved rather than disappeared" went further than the data allows, and has been corrected.

</details>

---

<a name="area-service"></a>

### Service & Access Operations

**13 iterations · 16 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/service.html)

Shows when and where customers wait, one channel at a time.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.3**](#user-content-service-v1-3) | The daily line looked broken, and only a line of small print said why | Closed days are shaded gray, named in the key, and listed in the table | 1 |
| [**v1.4**](#user-content-service-v1-4) | Saturdays still jumped up, holidays looked like odd days, and the weekly pattern hid the trend | Short-hours days striped, open holidays marked, and an optional weekly average | 3 |
| [**v1.5**](#user-content-service-v1-5) | I clicked a heatmap square and the table below didn't change | The table follows the picked day and outlines the picked time | 1 |
| [**v1.6**](#user-content-service-v1-6) | A reminder that weeks run Sunday to Saturday | The weekly average uses Sunday-to-Saturday weeks | 1 |
| [**v1.7**](#user-content-service-v1-7) | I asked that every axis mark show the year, as briefly as possible | Short numeric dates with the year on the trend axis (10/18/26, 10/25/26; the 7-day view labels every day the same way) | 1 |
| [**v1.8**](#user-content-service-v1-8) | I wanted the latest completed performance by week, and only complete periods | Opens on the latest complete week; 1 week, 1 month or 3 months, all complete | 1 |
| [**v1.9**](#user-content-service-v1-9) | "Compared with the month before" didn't say which month | The comparison is named, with its dates | 1 |
| [**v1.10**](#user-content-service-v1-10) | I asked for a picked date to behave the same on every dashboard | A picked day is boxed, gets a blue chip in the sticky bar, and is named on every pane | 1 |
| [**v1.11**](#user-content-service-v1-11) | I wanted the page to open on a month, not a week | Opens on the latest complete month | 1 |
| [**v1.12**](#user-content-service-v1-12) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](#user-content-ops-bands)) | 1 |
| [**v1.13**](#user-content-service-v1-13) | I couldn't tell whether the time slot table's service level was for the late contacts only or the whole slot | A line saying what each row adds up, a Contacts in slot column, clearer two-line headers | 2 |
| [**v1.14**](#user-content-service-v1-14) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](#user-content-ops-lowvol)) | 1 |
| [**v1.15**](#user-content-service-v1-15) | I asked that anything picked from a list behave the same on every dashboard | A queue clicked in the queue table gets a "Queue picked" chip in the sticky bar, and the whole row is clickable ([details](#user-content-ops-listpick)) | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 and 1.2 came from the shared rounds under [Operational dashboards](#user-content-area-ops), so this dashboard's own changes start at v1.3.

#### Details

<a name="service-v1-15"></a>

<details>
<summary><b>v1.15 &middot; A picked queue in the sticky bar</b> &nbsp;(1 change)</summary>

**What I changed:** a queue clicked in the queue table gets a "Queue picked: General Servicing ×" chip in the sticky filter bar ("2 queues picked: …" with Ctrl + click), with "Click × to see all phone queues again", instead of chips under the title. Clicking anywhere on a row picks it, and the subtitle says "Click a queue to filter the whole page; Ctrl + click adds." Part of the shared [picked from a list](#user-content-ops-listpick) round. The footer version is now v1.15.

</details>

<a name="service-v1-14"></a>

<details>
<summary><b>v1.14 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](#user-content-ops-lowvol) round.

</details>

<a name="service-v1-13"></a>

<details>
<summary><b>v1.13 &middot; A time slot table that says what it counts</b> &nbsp;(2 changes)</summary>

**What I asked:** in "Time slots with contacts past the threshold", is the service level in each row only for the contacts past the threshold, or for the whole time slot?

**The answer:** only the first column counts contacts past the threshold. Service level and every other rate are for all contacts in the slot, and each row adds up the same weekday and 15 minutes across the period. The table didn't say either.

| Change | Why | Type |
|---|---|---|
| **A line under the title says what a row is:** "Each row adds up the same weekday and 15 minutes across the period: Friday, 12:00 pm – 12:15 pm covers 5 Fridays. Service level and the other rates are for all contacts in the slot, not only those past the threshold." The example follows the top row | Readers know a row is several days added together, and what the rates describe | Clarity |
| **A Contacts in slot column, and two-line headers with clearer names:** Contacts / past threshold, Contacts / in slot, Share of all / past threshold, Service / level, Average speed / of answer, Abandon / rate, Staffing / gap, Versus / forecast | "208 past threshold of 274 in the slot" can be read straight off the row, and it matches the 24.1% service level (66 ÷ 274). The two-line headers keep nine columns on screen without scrolling | Clarity |

Contacts in slot leaves out calls abandoned within 5 seconds, as service level does; the note under the table says so. The "Sort by" choice and the CSV (a new `contacts_in_slot` column) use the same names. The queue table further down keeps its headers.

**How it was checked:** October, phone: 208 of 274 and 24.1% agree; all nine columns fit at desktop width; no console errors.

</details>

<a name="service-v1-12"></a>

<details>
<summary><b>v1.12 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](#user-content-ops-bands) round.

</details>

<a name="service-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Opens on the latest complete month</b> &nbsp;(1 change)</summary>

**Request:** make one month the default, instead of one week.

| Change | Why | Type |
|---|---|---|
| **The page opens on the latest complete month** (Oct 2026), compared to the previous month, Sep 2026 (Sep 1–30). "1 week" and "3 months" are still in the Period menu, and "Reset to default" returns to the month | A month evens out the weekly pattern of short Saturdays and closed Sundays, so the opening view shows the level of service rather than the ups and downs of one week | Usability |

[Workforce Management](#user-content-workforce-v1-11) made the same change; the other dashboards with a time-frame choice already opened on a month. Links that name a week still open that week.

**How it was checked:** the page with no saved choices, switching to 1 week and back with Reset, and no console errors. The landing page picture was updated.

</details>

<a name="service-v1-10"></a>

<details>
<summary><b>v1.10 &middot; The picked day stays in view</b> &nbsp;(1 change)</summary>

**What I changed:** a day clicked on the daily chart now works as it does on Workforce Management:
- **On the chart:** a black box frames the day.
- **In the sticky filter bar:** a blue "Day picked: Thursday, Oct 8, 2026 ×" chip, with "Click × to see all of Oct 2026 again" beside it.
- **Under the tiles:** a note explains that there's no comparison for a single day.
- **On the panes:** the day is named on the heatmap, the time-slot list, the forecast-and-staffing chart (instead of "Average day … averaged over 1 open day") and the queue table.
- **A day with no contacts,** such as a Sunday, says "No contacts on Sunday, Oct 18, 2026." instead of showing empty charts.

Part of the shared [picked dates](#user-content-ops-picked) round.

</details>

<a name="service-v1-9"></a>

<details>
<summary><b>v1.9 &middot; Naming the comparison</b> &nbsp;(1 change)</summary>

**Request:** say "compared to the previous month" or "compared to the previous week", and name it with its dates.

| Change | Why | Type |
|---|---|---|
| **The page subtitle names the earlier period:** "compared to the previous week, Nov 1–7, 2026", "compared to the previous month, Sep 2026 (Sep 1–30)", "compared to the previous 3 months, May – Jul 2026 (May 1 – Jul 31)" | Readers can see exactly what every "vs prior" figure on the page is measured against, without working it out | Clarity |

The same wording is on Workforce Management and Agent & Team Coaching, which build their subtitle the same way. The Workforce shrinkage note says "the tick marks the previous week" (or month).

**How it was checked:** week, month and 3 months, including a period that crosses a year (Nov 2025 – Jan 2026), on all three dashboards; no console errors.

</details>

<a name="service-v1-8"></a>

<details>
<summary><b>v1.8 &middot; The latest complete week</b> &nbsp;(1 change)</summary>

**What I changed:** the dashboard opened on "last 30 days" ending Nov 15, part-way through a week and a month. It now opens on the latest complete week, Sunday to Saturday (Nov 8–14, 2026), compared with the week before. "7 / 30 / 90 days" became "1 week / 1 month / 3 months": the Ending menu lists the last 52 weeks, or complete months only, and the cards, tables and notes say "vs prior week" (or month, or 3 months). Part of the shared [complete periods](#user-content-ops-periods) round.

</details>

<a name="service-v1-7"></a>

<details>
<summary><b>v1.7 &middot; Dates with the year on the daily chart</b> &nbsp;(1 change)</summary>

**What I changed:** the daily chart's marks read 10/18/26, 10/25/26 (each Sunday), instead of "Oct 18". In the 7-day view every day is labeled 11/9/26 … 11/15/26, instead of "Mon 9". Part of the shared [dates on axes](#user-content-ops-dates) round.

</details>

<a name="service-v1-6"></a>

<details>
<summary><b>v1.6 &middot; Weeks that start on Sunday</b> &nbsp;(1 change)</summary>

**What was wrong:** the [Style Guide](Dashboard-Style-Guide) says weeks run Sunday to Saturday, but the weekly average added in [v1.4](#user-content-service-v1-4) used Monday-to-Sunday weeks.

| Change | Why | Type |
|---|---|---|
| **The weekly average uses Sunday-to-Saturday weeks** | Matches the Style Guide and the Process Stability Monitor, so a week means the same thing on every dashboard | Correctness |

Phone and chat are closed on Sundays, so their weekly values didn't change. Channels open on Sundays did: for email, Sunday, Nov 8 now belongs to the week of Nov 8–14, not to the week before.

**Checked across the dashboards:** the Process Stability Monitor already starts weeks on Sunday. Product Launch Impact counts weeks from launch day, an exception the Style Guide allows. No other dashboard groups by week. The database column `cc.dim_date.week_start` still starts on Monday, and no dashboard uses it.

</details>

<a name="service-v1-5"></a>

<details>
<summary><b>v1.5 &middot; A heatmap click the table answers</b> &nbsp;(1 change)</summary>

**What I noticed:** clicking a square in the heatmap did filter the page, but the cards, the daily chart and the queue table are above or further down. The table right under the heatmap, the one I was looking at, stayed the same. It ignored the click on purpose, like the heatmap, so it would keep listing every day.

| Change | Why | Type |
|---|---|---|
| **The time slot table follows the picked day and outlines the picked time.** Its title and note name the day and say the heatmap still shows every day. A picked time outside the top 10 is added last with its rank, such as "(51st)". Clicking a row picks it, and clicking it again clears it, like the heatmap. The heatmap's own note now says the click filters the page and that the table follows | A click should change what you're looking at, and the list should still say how far it is narrowed | Clarity |

"Share of all" still compares with all days, so the shares stay comparable after a day is picked. The CSV downloads the rows for the picked day.

**How it was checked:** a picked cell in the top 10 (Tuesday 11:45 am) and outside it (Tuesday 7:30 pm, 51st); clicking a row, and clicking it again to clear; no console errors. The landing page picture was updated.

</details>

<a name="service-v1-4"></a>

<details>
<summary><b>v1.4 &middot; Short days, holidays and the trend beneath them</b> &nbsp;(3 changes)</summary>

**What I noticed:** after closed days were shaded, the line still looked jumpy. Every Saturday reached about 95%, Veterans Day had half the usual calls, and the weekly pattern made it hard to see whether service level was improving.

| Change | Why | Type |
|---|---|---|
| **Short-hours days are striped,** with "Short hours" in the key. Hovering says when the center was open and when it usually is (Saturday 8:00 am – 5:00 pm, weekdays 7:00 am – 9:00 pm), and the table has a Note column | A Saturday at 95% is a shorter, quieter day, not a better one | Clarity |
| **Holidays the center stays open are marked** with a dotted line and "Holiday, open" in the key. The hover text and table give the holiday's name; closed holidays are named too, such as "Closed: Christmas Day" | A lighter day has a reason on the page, so it isn't mistaken for a problem | Clarity |
| **An optional "Weekly average",** off by default and kept in a copied link. Each Monday-to-Sunday week is one flat line across its open days, so it breaks on Sundays like the daily line, which fades behind it. It counts every contact that week, so a short Saturday weighs less than a full weekday. For contacts offered it is the average per open day. Hovering gives the week's dates and says when only part of the week is loaded | Shows the direction under the weekly up-and-down | Insight |

**First try, changed:** the average was first a rolling 7-day line. It moved every day and ran straight across closed Sundays, which read as a second, confusing trend. A flat line per week answers the question more directly: was this week better than last?

Opening hours come from the data: the first and last 15 minutes with contacts on the channel. A day counts as short when it is open less than 80% as long as the most common day. Holiday names come from the date table the Data Quality Dashboard already uses.

**How it was checked:** phone and chat; 7, 30 and 90 days; November 2026 (Veterans Day), November 2025 (Thanksgiving, a closed Thursday inside one week) and December 2025 (Christmas Day); service level and contacts offered; table view and CSV columns; average on and off, and kept in the link; light and dark mode; no console errors. The landing page picture was updated.

</details>

<a name="service-v1-3"></a>

<details>
<summary><b>v1.3 &middot; Closed days you can see</b> &nbsp;(1 change)</summary>

**What I noticed:** on the "by day" chart, the line stopped every Sunday and on holidays. The only explanation was "the line breaks on closed days" at the end of the subtitle, so the gaps looked like missing data.

| Change | Why | Type |
|---|---|---|
| **Closed days are shaded light gray,** with "Closed" in the key. Hovering a band names the day, and on wide charts the band is labeled. The table view lists closed days as "Closed", and the subtitle says "gray days are closed, so the line breaks there" | Readers can see at a glance that a gap is a closed day, not a problem with the data | Clarity |

A day counts as closed when the channel had no contacts at all that day, whatever queue, day or time is selected. Phone is closed on Sundays and on Christmas Day. Chat follows its own hours.

**How it was checked:** phone and chat; 7-day, 30-day and December 2025 views (Christmas Day is shaded); table view; light and dark mode; no console errors. The landing page picture was updated.

</details>

---

<a name="area-workforce"></a>

### Workforce Management

**17 iterations · 17 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/workforce.html)

Shows whether we have the right people at the right time: adherence, shrinkage, occupancy and staffing.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.1**](#user-content-workforce-v1-1) | The amber "watch range" under the adherence line was hard to read | The daily chart shows bars above or below the target, with the watch range kept | 1 |
| [**v1.2**](#user-content-workforce-v1-2) | I clicked a day again to clear it, and a black box stayed around it | Only keyboard focus draws an outline on chart marks, on every dashboard | 1 |
| [**v1.3**](#user-content-workforce-v1-3) | After v1.2 there was no box at all, and I wanted it to show which day the page is filtered to | A box around the picked day, there while the filter is on and gone when it's cleared | 1 |
| [**v1.4**](#user-content-workforce-v1-4) | I couldn't see the value of the conformance tile | Conformance moved under the adherence tile as "Hours worked", where it helps explain adherence | 1 |
| [**v1.5**](#user-content-workforce-v1-5) | After scrolling past the daily chart I lost track of the picked day that filters everything below | A "Day picked" chip in the sticky filter bar, and the day and date named on every pane | 1 |
| [**v1.6**](#user-content-workforce-v1-6) | The "Day picked" chip didn't say how to get back to the whole period | A line beside it: "Click × to see all of Nov 8–14, 2026 again" | 1 |
| [**v1.7**](#user-content-workforce-v1-7) | The black-and-white "Day picked" chip was easy to miss | A blue chip: brand-blue border and text on a pale blue fill | 1 |
| [**v1.8**](#user-content-workforce-v1-8) | I asked for a picked date to behave the same on every dashboard | The chip and box moved into shared code used by five dashboards; the "Date:" chip under the title is gone | 1 |
| [**v1.9**](#user-content-workforce-v1-9) | The shrinkage chart had no axis, and I couldn't tell how different the reasons were or what the tick meant | An axis, a key for the tick, each change in points, and unplanned and planned grouped with subtotals | 1 |
| [**v1.10**](#user-content-workforce-v1-10) | The shrinkage chart's two number columns had no headers | Two-line headers: "Share / Nov 8–14" and "Change vs / Nov 1–7" | 1 |
| [**v1.11**](#user-content-workforce-v1-11) | I wanted every dashboard with a time frame to open on a month | Opens on the latest complete month | 1 |
| [**v1.12**](#user-content-workforce-v1-12) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](#user-content-ops-bands)) | 1 |
| [**v1.13**](#user-content-workforce-v1-13) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](#user-content-ops-lowvol)) | 1 |
| [**v1.14**](#user-content-workforce-v1-14) | Five small "Staff not available" charts were too short to show how far breaks and lunches strayed from the schedule | Taken minus scheduled for lunch, breaks and coaching, above and below a line; unplanned time and absence summed in a sentence | 1 |
| [**v1.15**](#user-content-workforce-v1-15) | On one scale, lunch and coaching looked flat beside breaks | Lunch and coaching share a zoomed scale, said in a note and on each chart, with a button back to one scale | 1 |
| [**v1.16**](#user-content-workforce-v1-16) | The zoom button and the "Zoomed" labels looked unrelated | All are the same light-blue pill, and the labels work as the button | 1 |
| [**v1.17**](#user-content-workforce-v1-17) | Clicking a team filtered the panes above without saying so, and only the name could be clicked | A "Team picked" chip like the day's, and the whole row picks or clears the team | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). Its earlier changes came from the shared rounds under [Operational dashboards](#user-content-area-ops), so this dashboard's own changes start at v1.1.

#### Details

<a name="workforce-v1-17"></a>

<details>
<summary><b>v1.17 &middot; A picked team you can see, and rows you can click</b> &nbsp;(1 change)</summary>

**What I noticed:**
- Clicking a team in the table filtered every pane above it, but nothing up there said so.
- Only the team's name was clickable. The highlighted row looked like a target, but clicking elsewhere on it did nothing.

| Change | Why | Type |
|---|---|---|
| **A "Team picked: Team Atlas ×" chip in the sticky filter bar,** beside the "Day picked" chip, with "Click × to see all phone teams again". It says "2 teams picked: Team Keystone (Partner), Team Compass" when Ctrl + click adds a second team. Each chip clears only its own filter. The team chip under the title is gone. **The whole row is clickable:** any cell picks the team, clicking the picked row again clears it, and Ctrl + click adds. Rows show a pointer and a light hover, and the subtitle reads "Click a team to filter the whole page". The name stays a button, so the keyboard works as before | You can see that the page shows one team, and the row behaves the way it looks | Clarity |

The shared chip helper (`Site.pickChip`) can now hold several chips, each with its own line. The other four dashboards using it are unchanged. On phones each line stays under its own chip. The Style Guide's "Picking a date on a chart" rule now covers a picked team and clickable rows. The footer version is now v1.17.

**How it was checked:**
- **Team table:** clicking a cell other than the name, clicking the picked row again, Ctrl + click on a second team, and clearing from the chip.
- **Two chips at once:** a link with both a day and a team, on desktop and a phone-width screen.
- **Other dashboards:** Service & Access, Customer Experience, Self-Service and the Driver Explorer still show their chips.
- No console errors.

</details>

<a name="workforce-v1-16"></a>

<details>
<summary><b>v1.16 &middot; One look for the zoom controls</b> &nbsp;(1 change)</summary>

**Request:** make "Use one scale for all" and the "Zoomed · scale ±1.5" labels look alike, as rounded light-blue pills, and keep "Zoom lunch and coaching" the same after switching.

| Change | Why | Type |
|---|---|---|
| **The note's button and the zoomed labels are the same pill:** a brand-blue border and text on a light blue fill, a little darker on hover. "Zoom lunch and coaching" looks the same after switching to one scale. The zoomed labels are now buttons too, and clicking one switches to one scale, as the note's button does, so a control that looks clickable is. Breaks' plain "scale ±6" label stays a gray outline, since it isn't zoomed and does nothing | The zoom controls read as one set, and nothing looks clickable without being clickable | Clarity |

The footer version is now v1.16.

**How it was checked:** both states, switching from the note's button and from a zoomed label (the link updates and keyboard focus moves to the note's button), a phone-width screen and dark mode; no console errors. The landing page picture shows the note and the Lunch label, so it was regenerated.

</details>

<a name="workforce-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Zoomed in where the changes are small</b> &nbsp;(1 change)</summary>

**What I noticed:** on the shared ±6 scale set by breaks, lunch and coaching moved by about one person either way, so their bars were barely visible.

| Change | Why | Type |
|---|---|---|
| **Lunch and coaching share a zoomed scale, and breaks keeps its own.** The scale comes from the data: ±1.5 staff for lunch and coaching and ±6 for breaks in Nov 8–14. A note above the charts says so: "Lunch and coaching are zoomed in. They share a scale of ±1.5 staff; breaks uses ±6, so their bars aren't comparable by height." Each chart's title has a scale label, highlighted blue when zoomed ("Zoomed · scale ±1.5"). "Use one scale for all" switches back, and the choice is kept in the link. If lunch or coaching ever swing as much as breaks, all three share one scale and the note goes away | Small departures from the plan can be seen, and no one mistakes a zoomed bar for a big one | Clarity |

This follows the [zoomed trends](#user-content-ops-zoom) rule: zoom in, say so in plain words, and offer a way back. The bars still start at the zero line. The subtitle no longer says the charts share a scale. The footer version is now v1.15.

**How it was checked:** a week and a month (±1.5 and ±6), a picked day (±2 and ±8), "Use one scale for all" and back (the link and keyboard focus kept), a phone-width screen and dark mode; no console errors. The landing page picture shows this section, so it was regenerated.

</details>

<a name="workforce-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Breaks and lunches against the plan</b> &nbsp;(1 change)</summary>

**What I noticed:** "Staff not available, by reason" was five charts about 50 pixels tall on one scale set by the busiest reason, Breaks. Every other reason lay flat along the bottom. Scheduled time was drawn as an outline behind the bar, so the gap between plan and actual, the point of the view, was nearly invisible.

I chose from three mocked-up options: one stacked chart of everyone off the queue, taken minus scheduled, and a heatmap of reason by time of day.

| Change | Why | Type |
|---|---|---|
| **"Breaks, lunches and coaching: taken vs scheduled."** For each planned reason, every 15 minutes shows staff off the queue minus staff scheduled to be off. Purple bars rise above the line when more were off than planned, and blue bars fall below it when fewer were. The three charts share one time axis and one scale, centered on zero. Hovering gives the time, staff off, staff scheduled and the difference. Unplanned unavailable and absent have no plan, so they're summed in a sentence underneath: the average and the busiest time. The table view and CSV now list scheduled beside taken for each planned reason | You can see at a glance where breaks drifted from the plan. For Nov 8–14, 5.4 more people were on break than scheduled at 2:30 pm, and 2.4 fewer at 9:45 am, while lunches tracked the plan closely | Clarity |

The mockup used red for "more off". Red-orange means "off target" in the Style Guide, and these bars have no target, so they use brand purple instead. Up or down also shows the direction, so color isn't the only cue. The footer version is now v1.14.

**How it was checked:** a week, a month, a picked day, chat agents, a phone-width screen, dark mode and the table view; no console errors. The landing page picture shows this section, so it was regenerated.

</details>

<a name="workforce-v1-13"></a>

<details>
<summary><b>v1.13 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](#user-content-ops-lowvol) round.

</details>

<a name="workforce-v1-12"></a>

<details>
<summary><b>v1.12 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](#user-content-ops-bands) round.

</details>

<a name="workforce-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Opens on the latest complete month</b> &nbsp;(1 change)</summary>

**Request:** make one month the default on every dashboard that lets the reader choose a time frame.

| Change | Why | Type |
|---|---|---|
| **The page opens on the latest complete month** (Oct 2026), compared to the previous month, Sep 2026 (Sep 1–30). "1 week" and "3 months" are still in the Period menu, and "Reset to default" returns to the month | Matches [Service & Access](#user-content-service-v1-11) and the dashboards that already open on a month, and a month smooths out the weekly pattern | Consistency |

The footer version had stayed at v1.5 while this log moved on; it now matches the log (v1.11).

**How it was checked:** the page with no saved choices, switching to 1 week and back with Reset, and no console errors.

</details>

<a name="workforce-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Headers on the number columns</b> &nbsp;(1 change)</summary>

**Request:** label the two number columns so it's clear the first is the period shown and the second compares it with the earlier period. I chose from four wordings and looked at a mockup. The one-line headers ran too long, so they were split onto two lines.

| Change | Why | Type |
|---|---|---|
| **Two-line headers over the number columns:** "Share" above the period shown, and "Change vs" above the comparison period, with a thin rule underneath. The dates use their short form and follow the period: "Nov 8–14" and "Nov 1–7" for a week, "Aug 30–Sep 5" for a week that crosses months, "Oct 2026" for a month, "Aug–Oct 2026" for 3 months (the year is dropped on phones). With a day picked, only "Share / Thu, Nov 12" shows. The shares are now right-aligned under their header | Each column says what it is and which period it covers, without long lines | Clarity |

**How it was checked:** a week, a week crossing months, a month, 3 months, a picked day, a phone-width screen (week and 3 months) and dark mode; no console errors.

</details>

<a name="workforce-v1-9"></a>

<details>
<summary><b>v1.9 &middot; A shrinkage chart you can read</b> &nbsp;(1 change)</summary>

**What I noticed:** "Shrinkage by reason" had bars with no axis, so I couldn't tell whether 6.0% and 5.3% were close or far apart. The tick for the previous period was explained only by a few words in the subtitle, and the size of each change wasn't shown. "Planned" and "unplanned" were only words at the end of each row.

I chose from three mocked-up options: the same chart with an axis, a key and the change; a dot plot from last week to this week; and that first option grouped into unplanned and planned.

| Change | Why | Type |
|---|---|---|
| **The chart is grouped and measured.** Unplanned reasons come first, as the ones a manager can act on, then planned, largest first within each group. Each group has a subtotal ("Unplanned: 6.7%") and its change. A 0-based axis with gridlines runs along the bottom, in 1-, 2- or 5-point steps. Each row shows its share and its change from the previous period ("+0.6 pts"). Unplanned bars are striped, so the type isn't shown by color or text alone. A key names the bars and the tick ("│ Previous week"). The subtitle names the earlier period with its dates and states the main point: "the tick marks the previous week, Nov 1–7, 2026 · unplanned rose 0.8 pts" | How big each reason is, how much it moved, and whether it was planned can be read straight off the chart | Clarity |

Changes are worked out before rounding, so a subtotal's change can differ by 0.1 from the difference between the rounded shares. With a day picked there's no comparison, so the tick, the change column and the key entry go away.

The [list sort rule](#user-content-self-v1-5) still applies within each group. Grouping by type comes first here, because the split between planned and unplanned is what this chart is for.

**How it was checked:** a week, a month and 3 months; a picked day; a phone-width screen (axis labels thinned so they don't overlap); light and dark mode; no console errors.

</details>

<a name="workforce-v1-8"></a>

<details>
<summary><b>v1.8 &middot; The same everywhere</b> &nbsp;(1 change)</summary>

**What I changed:** the picked-day pattern from v1.3–v1.7 moved into the shared files, so four other dashboards use exactly the same code: the box, the blue sticky chip and the "Click × to…" line. The "Date:" chip under the page title is gone, since the sticky chip says the same and stays in view. Part of the shared [picked dates](#user-content-ops-picked) round.

</details>

<a name="workforce-v1-7"></a>

<details>
<summary><b>v1.7 &middot; A chip you notice</b> &nbsp;(1 change)</summary>

**Request:** make the "Day picked" chip brighter so it's easier to see. I picked from four mocked-up options: solid blue, a blue tint, solid black, and solid blue with a filter icon. Amber, green and red weren't offered, because on this dashboard they mean Watch, On target and Off target.

| Change | Why | Type |
|---|---|---|
| **The chip has a brand-blue border and blue text on a pale blue fill,** a little stronger on hover. Its text contrast is 8.1:1 in light mode and 5.7:1 in dark | It stands out from the gray filter controls without looking like a status | Clarity |

**How it was checked:** light and dark mode, a phone-width screen, and text contrast measured in both modes.

</details>

<a name="workforce-v1-6"></a>

<details>
<summary><b>v1.6 &middot; How to get back to the whole period</b> &nbsp;(1 change)</summary>

**Request:** next to the "Day picked" chip, say that clicking × returns to the whole period. I chose from four wordings. The one I picked names the period, so it says exactly where you'll land.

| Change | Why | Type |
|---|---|---|
| **A line beside the chip reads "Click × to see all of Nov 8–14, 2026 again".** It names the period as the Ending menu does: "Nov 8–14, 2026" for a week, "Oct 2026" for a month, "Aug – Oct 2026" for 3 months. The chip's spoken label says the same. On a phone the line sits under the chip | Readers know the chip is the way back, and what they'll see when they use it | Clarity |

**How it was checked:** a week, a month and 3 months; no day picked (no line); a phone-width screen; no console errors.

</details>

<a name="workforce-v1-5"></a>

<details>
<summary><b>v1.5 &middot; The picked day stays in view</b> &nbsp;(1 change)</summary>

**What I noticed:** picking a day on the daily chart filters every pane below it, but only the box on the chart and a chip under the page title said so. Once I scrolled down, nothing did. The panes even kept their usual wording: "averaged over 1 day", "average FTE per week slot" and "weekly slots average…".

Before building it, I mocked up the eight places it would appear.

| Change | Why | Type |
|---|---|---|
| **The picked day is named everywhere it applies, in full ("Thursday, Oct 8, 2026"):** (1) a "Day picked" chip in the sticky filter bar, which stays on screen and clears the day when clicked; (2) a note under the tiles that the change lines are gone because there's no comparison for a single day; (3) the daily chart's subtitle says the rest of the page shows the boxed day; (4) the staff chart's title is the day instead of "Average day", and its subtitle says "on" the day instead of "averaged over 1 day"; (5) "Staff not available, by reason"; (6) the time slots title, with "FTE per 15-minute slot on that day" and "slots on [day] had…" instead of the weekly wording; (7) shrinkage by reason, with "no comparison for a single day"; (8) the teams table | Whichever pane you're reading, it says it shows one day and which day. The wording fits one day instead of an average | Clarity |

A day with no one scheduled can only be reached by a link. Each pane then says "No one was scheduled on Sunday, Oct 18, 2026." instead of showing empty charts. On a phone, the chip gets its own row in the sticky bar.

**How it was checked:** every title, subtitle and note with a working day picked, a Sunday with no one scheduled, and no day picked (unchanged); scrolling down with the chip in view; clearing the day from the chip; a phone-width screen; no console errors. The landing page picture shows the page with no day picked, so it didn't change.

</details>

<a name="workforce-v1-4"></a>

<details>
<summary><b>v1.4 &middot; Conformance helps explain adherence</b> &nbsp;(1 change)</summary>

**Question:** what does the conformance tile add?

**What I found:** conformance is logged-in time as a share of scheduled time, at any hour. In principle it shows *why* adherence is low. About 100% means people worked their hours but at the wrong times, below 100% means hours were missed, and above 100% means unplanned extra time. In this data it never moves: every day in October 2026 was 100.0–100.4%, every team 100.0–100.5%, and every month since January 2024 100.1–100.3%. It had no target, always said "No change vs prior month", and took a headline tile beside metrics that do change.

| Change | Why | Type |
|---|---|---|
| **The Conformance tile is gone. The adherence tile now has a line, "Hours worked: 100.3% of scheduled".** Its info popover explains how to read the two together. Conformance stays a column in the team table and the team CSV. An older link that opens the daily chart on conformance now opens on adherence | The figure now sits where it helps explain adherence, and the tile row holds only metrics that move or have a target | Clarity |

**How it was checked:** phone and chat; a week and a month; a phone-width screen; light and dark mode; the info popover; a link naming conformance; no console errors. The landing page picture shows the "Average day" chart, so it didn't change.

</details>

<a name="workforce-v1-3"></a>

<details>
<summary><b>v1.3 &middot; A box that means "filtered to this day"</b> &nbsp;(1 change)</summary>

**What I noticed:** v1.2 removed the stuck box, but then nothing on the chart said the page was filtered. I wanted the box back while a day is picked. Before v1.2 it only showed by accident, as the browser's focus outline.

| Change | Why | Type |
|---|---|---|
| **The picked day gets a black box around its whole column,** drawn from the filter itself. It appears when you pick a day, by click or with Enter, and goes away when you clear it, by clicking again, pressing Enter again, removing the "Date" chip or pressing Reset. Keyboard focus keeps its own blue outline | Readers can see that the whole page now shows one day, and which day it is | Clarity |

This is on the Workforce daily chart only, for every metric (bars and lines).

**How it was checked:** picking and clearing a day with the mouse, and with the arrow keys and Enter (the box is there only while the day is picked; the blue focus outline shows only with the keyboard); no console errors.

</details>

<a name="workforce-v1-2"></a>

<details>
<summary><b>v1.2 &middot; A click that clears leaves nothing behind</b> &nbsp;(1 change)</summary>

**What I noticed:** clicking a day on the daily chart filtered the page and drew a black box around the day. Clicking it again cleared the filter, but the box stayed.

**What was wrong:** the box wasn't the selection. The selected day is shown by an outline on its bar, and that did clear. The box was the browser's own focus outline. After each click the chart redraws and puts focus back on the day you clicked, so keyboard users don't lose their place. The site styles the outline for keyboard focus only, so after a mouse click the browser drew its default black one.

| Change | Why | Type |
|---|---|---|
| **Chart marks show a focus outline only when you're using the keyboard.** A mouse click leaves just the selection outline on the bar, which goes away when the day is cleared. Moving with the arrow keys still shows the blue outline | What's on the chart should match what's selected | Correctness |

The fix is in the shared stylesheet, so it applies to clickable chart marks on every dashboard, not just this one.

**How it was checked:** clicking a day and clicking it again (the box no longer appears, and the bar's selection outline comes and goes); the arrow keys and Enter (blue outline, and Enter still picks the day); no console errors.

</details>

<a name="workforce-v1-1"></a>

<details>
<summary><b>v1.1 &middot; Bars that measure each day against the target</b> &nbsp;(1 change)</summary>

**What I noticed:** the daily adherence chart was a zoomed-in line with a dashed target at 90% and an amber band below it. I had to ask what the band meant. The question the chart answers is "how far from target was each day?", and a line around a dashed target made me work that out.

| Change | Why | Type |
|---|---|---|
| **Metrics with one target (adherence, and staffing vs required) are drawn as bars from the target line.** Days above target are blue bars going up. Days below go down: dark amber inside the watch range (88.0–89.9% for adherence), red-orange below it. The amber watch band is kept between the target line and the watch edge. The left axis reads in points from target (+2 pts, −2 pts); the right axis gives the matching adherence (92%, 88%). The key names each status and the watch range's values. The tooltip and spoken label add the gap, such as "3.6 pts above target" | How far each day was from target, and in which direction, can be read straight off the chart. Being below target and being off target look different | Clarity |

The bars start at the target line, which is the zero of the gap, so the zoomed-axis note and its "Start at zero" button aren't needed for these metrics. Occupancy (a target range with a watch band on each side) and forecast accuracy (within ±10%) keep the line, because a gap from a range would hide where in the range each day landed. Conformance and shrinkage have no target and keep the line too. Days with no one scheduled have no bar. Days with too few agents are drawn as hollow bars, as the dots were. Before building it, I mocked up two versions: bars both ways, and dots above with bars below. I picked bars both ways.

**How it was checked:** adherence for a week, a month and 3 months; staffing; occupancy and shrinkage still drawn as lines; a phone-width screen; light and dark mode; tooltips and spoken labels; no console errors. The landing page picture shows the "Average day" chart, so it didn't change.

</details>

---

<a name="area-coaching"></a>

### Agent & Team Coaching

**12 iterations · 12 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html)

Shows who could use coaching, on what, and whether it's a real gap: each agent's measures against what the same contacts took the group, by name and never ranked.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.7**](#user-content-coaching-v1-7) | "How to read this page" didn't look like something to click | A light-blue pill with an arrow, the same on two other dashboards ([details](#user-content-ops-help)) | 1 |
| [**v1.8**](#user-content-coaching-v1-8) | I didn't understand what a "gap" was, and "3 standard errors" was too technical | A gap is defined in plain words, and "clear gap" replaces "beyond chance" across the page | 1 |
| [**v1.9**](#user-content-coaching-v1-9) | "Those 3 months must also fall after the agent's first 90 days" didn't say what it meant | New agents get their own bullet saying a gap can be consistent only after about 6 months, and the list says when an agent is too new to compare | 1 |
| [**v1.10**](#user-content-coaching-v1-10) | Nothing said agents could be clicked, and the picked agent's chip sat under the title, out of sight | Every table and chart says to click an agent, whole rows work, and an "Agent picked" chip in the sticky bar, as on Workforce | 1 |
| [**v1.11**](#user-content-coaching-v1-11) | "Seen" and "What's behind it" in the coaching list weren't clear, and "Seen" said "Consistent" on every row by default | "Where to look first" in plain words, and "In the 3 months before?" at the far right, shown only with new gaps included | 1 |
| [**v1.12**](#user-content-coaching-v1-12) | With an agent picked, I couldn't tell whether the two comparison charts had changed | The agent is ringed and named on both charts, with a key entry and a line saying everyone else is shown for comparison | 1 |
| [**v1.13**](#user-content-coaching-v1-13) | A team picked in the team table showed as a chip under the title, not in the sticky bar like a picked agent | A "Team picked" chip in the sticky bar, and the whole team row is clickable ([details](#user-content-ops-listpick)) | 1 |
| [**v1.14**](#user-content-coaching-v1-14) | I couldn't tell what the 0 line on the comparison charts was | The 0 line is labelled on the chart, direction labels sit under the axis, and the titles say "each agent against the group" | 1 |
| [**v1.15**](#user-content-coaching-v1-15) | "Group, same contacts" still didn't say what the benchmark was | "Group average for their mix" everywhere the page names it | 1 |
| [**v1.16**](#user-content-coaching-v1-16) | The small black ◆ and ▲ in the tables were hard to tell apart, and "above" or "below" didn't say whether that was good | Coloured pills that say "Gap" or "Strength" first, in the charts' colours | 1 |
| [**v1.17**](#user-content-coaching-v1-17) | I wanted to sort the "All agents" table or filter it to gaps and strengths | A "Show … on …" filter that keeps the list by name, instead of a sort that would rank agents | 1 |
| [**v1.18**](#user-content-coaching-v1-18) | The "All agents" filters jumped when "With a clear gap" or "With a strength" was picked | The filters keep their own row, "on" is greyed out instead of hidden, and the count sits below them | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 to 1.6 came from the shared rounds under [Operational dashboards](#user-content-area-ops) (Zoomed trends, Dates on axes, Complete periods, Named comparisons, Status ranges and Low volume), so this dashboard's own changes start at v1.7.

#### Details

<a name="coaching-v1-18"></a>

<details>
<summary><b>v1.18 &middot; Filters that stay put</b> &nbsp;(1 change)</summary>

**What I noticed:** picking "With a clear gap" or "With a strength" in the v1.17 filter moved the whole filter row. The "on" menu appeared only for those two choices, pushing Find and Download CSV along, and the count line above the filters grew longer, which could push the row down a line.

| Change | Why | Type |
|---|---|---|
| **The filters keep their own row under the title; "on" is always there,** greyed out for "All agents" and "Ramping up" with a tooltip ("Choose a clear gap or a strength to pick a measure"), and **the count line sits below the filters,** so a longer count can't move them | The controls stay where they were whatever is picked, on desktop and phone | Clarity |

The Style Guide's list rule now says controls stay put when a choice changes. The footer version is now v1.18.

**How it was checked:** the position of Find for each Show choice and each "on" choice, measured on desktop and at phone width (unchanged in every case); no console errors.

</details>

<a name="coaching-v1-17"></a>

<details>
<summary><b>v1.17 &middot; Find gaps and strengths without ranking anyone</b> &nbsp;(1 change)</summary>

**What I noticed:** the "All agents" table lists everyone by name, so finding the agents with a gap on one measure meant scrolling through all of them.

**What I weighed:** a "Sort by", as most other dashboards have. When "Sort by" was added across six dashboards, Coaching was left out so nobody is ranked, and sorting agents by handle time or quality would put a best and a worst at either end. A filter answers the same questions ("who has a gap on handle time?", "who could others learn from?") and keeps the list by name.

| Change | Why | Type |
|---|---|---|
| **"Show [All agents ▾] on [any measure ▾]"** beside Find. Show: All agents, With a clear gap, With a strength, or Ramping up. "On" appears for gaps and strengths: any measure, or one of the six. The line under the title counts what's shown: "17 of 99 phone agents with a clear gap on AHT · by name · click an agent…". It works with Find, the download has only the agents shown, the link keeps the choice (`?show=worse&on=aht`), and Reset clears it. "With a strength on AHT" explains why it's empty: "Short handle time is never marked as a strength, because it can mean rushed contacts." | A coach can go straight to the agents to talk to, and nobody is ranked | Clarity |

The Style Guide's list rule now says why Coaching filters instead of sorting. The landing page picture doesn't show the table, so it didn't change. The footer version is now v1.17.

**How it was checked:** each Show and On choice among phone agents in Oct 2026 (33 with a clear gap, 17 on AHT, 8 ramping up), every row shown having the pill filtered for; opening a link with the filter; the link dropping "on" for Ramping up; Find with no match; no console errors.

</details>

<a name="coaching-v1-16"></a>

<details>
<summary><b>v1.16 &middot; Gaps and strengths you can tell apart</b> &nbsp;(1 change)</summary>

**What I noticed:** in the "All agents" table, the line under each value used a tiny black ◆ or ▲ with a direction word ("◆ below", "▲ above"). Whether it was good or bad depended only on the shape, the same colour everywhere, and "similar", "ramping up" and "low volume" looked the same as the marks that mattered. On the charts, the same shapes are purple and blue.

**What I weighed:** coloured words without a pill. They're quieter, but easier to skim past in a dense table. I chose the pills.

| Change | Why | Type |
|---|---|---|
| **A clear gap or strength is a small pill under the value,** naming what it means before the direction: "◆ Gap · longer" in the charts' purple, and "▲ Strength · above" in their blue ("Strength" matches the "Strong practice to share" list). "Similar", "ramping up" and "low volume" stay plain gray text. The same words are in the chart tooltips and the strip chart's table view | Gaps and strengths stand out and can't be confused, and the table, charts and key use the same colours and shapes | Clarity |

Purple and blue, not red and green, because red and green mean off target and on target on every dashboard. The Style Guide's "Comparing people" rule now describes the pills. The landing page picture doesn't show the table, so it didn't change. The footer version is now v1.16.

**How it was checked:** the "All agents" table in light and dark themes (56 gaps and 37 strengths among phone agents in Oct 2026); no console errors.

</details>

<a name="coaching-v1-15"></a>

<details>
<summary><b>v1.15 &middot; "Group average for their mix"</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.14 labelled the 0 line "Group, same contacts", I still couldn't tell what it was. It is an average, a fairer one: the group's average for the same mix of contacts the agent handled. If the group averages 10 minutes on card disputes and 4 on balance questions, an agent with 70% disputes and 30% balance questions is compared with 70% × 10 + 30% × 4 = 8.2 minutes, not the plain average of 7. "Same contacts" dropped the word "average" and sounded like the very same calls.

| Change | Why | Type |
|---|---|---|
| **"Group average for their mix" wherever the page names the benchmark:** the 0 line on both comparison charts; the strip chart's subtitle ("0 is the group's average for the same mix of contacts each agent handled, so a harder mix doesn't count against anyone"); the scatter's subtitle; the coaching list's note; the team table's subtitle; dot tooltips; the agent detail's key; "Group, for their mix" in the handle time by part table; and "Group average" in the contact reasons table. Adherence and quality keep "Group average" | The benchmark is named as what it is, an average, with the reason it differs by agent | Clarity |

The Style Guide's "Comparing people" rule now names the benchmark this way. The landing page picture shows adherence, whose wording didn't change. The footer version is now v1.15.

**How it was checked:** handle time with an agent picked, reading every changed label, subtitle, header and note in the browser; no console errors on a fresh load.

</details>

<a name="coaching-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Saying on the chart what 0 is</b> &nbsp;(1 change)</summary>

**What I noticed:** on "Average handle time, each agent's gap to the group, by team" I couldn't tell whether the 0 line was the average. It isn't one average for everyone. For handle time, resolution, transfers and satisfaction, it's each agent's own benchmark: what the whole group took on the same kinds of contacts that agent handled. For adherence and quality it is the group average. Only the subtitle said so, the line itself had no label, "gap to the group" was jargon, and only the axis numbers showed which side meant what.

| Change | Why | Type |
|---|---|---|
| **The 0 line is labelled on the chart:** "Group, same contacts", or "Group average" for adherence and quality. **Direction labels under the axis:** "← Shorter than the group" and "Longer than the group →" for handle time, "Fewer/More transfers than the group", "Lower/Higher than the group" otherwise ("← Lower" and "Higher →" on phones). **Plainer title and subtitle:** "Average handle time: each agent against the group, by team" and "Each dot is an agent, Oct 2026 · 0 is what the group took on the same kinds of contacts · click a dot…". The handle time and resolution chart labels both 0 lines "Group, same contacts" and its subtitle starts "Each dot is an agent" | The reader can read the chart without the subtitle: what a dot is, what 0 is, and which way is longer | Clarity |

The Style Guide's "Comparing people" rule now asks for this on every chart that compares each person with the group. The landing page picture was regenerated, and its framing in `tools/home-previews.mjs` follows the new title. The footer version is now v1.14.

**How it was checked:** both charts for handle time and adherence, on desktop and a phone-width screen; no console errors.

</details>

<a name="coaching-v1-13"></a>

<details>
<summary><b>v1.13 &middot; A picked team in the sticky bar, like a picked agent</b> &nbsp;(1 change)</summary>

**What I changed:** a team clicked in the team table gets a "Team picked: Team Harbor ×" chip in the sticky filter bar, beside the "Agent picked" chip, with "Click × to see all chat teams again". The team chip under the title is gone. Clicking anywhere on a team row picks it, and the subtitle says "Click a team to filter the whole page; Ctrl + click adds." Part of the shared [picked from a list](#user-content-ops-listpick) round. The footer version is now v1.13.

</details>

<a name="coaching-v1-12"></a>

<details>
<summary><b>v1.12 &middot; The picked agent among everyone else</b> &nbsp;(1 change)</summary>

**What I noticed:** with an agent picked, the two comparison charts (each agent's gap by team, and handle time against resolution) looked the same as before. They marked the agent's dot with a thin black outline that was easy to miss, and nothing said they were still showing everyone.

**What I weighed:** filtering the charts to the picked agent. Both charts exist to show one agent against their peers, so filtered they'd show a single dot. The agent's own trend and breakdown are already in their detail. I kept everyone and made the agent stand out instead.

| Change | Why | Type |
|---|---|---|
| **The picked agent is ringed and named** on both charts: a dark ring around their dot and their name beside it, on a halo so it reads over other dots. The strip chart's key gets an "Agent picked" entry. Both subtitles add "Aaron Roberts is marked; everyone else is shown for comparison", or say the agent "isn't on this chart for these filters" (or "too few contacts to place" on the scatter) | You can find the agent at a glance and know the chart is deliberately unfiltered | Clarity |

The Style Guide's "Picking a date on a chart" rule now covers agents on comparison charts. The landing page picture has no agent picked, so it didn't change. The footer version is now v1.12.

**How it was checked:** an agent picked on both charts in light and dark themes; the name flips to the left near the right edge; an agent filtered out by team; no console errors.

</details>

<a name="coaching-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Columns that say what they mean</b> &nbsp;(1 change)</summary>

**What I noticed:**
- "Seen" was answering "was this gap also there in the 3 months before?", but its name didn't say so. By default only consistent gaps are listed, so every row said "Consistent" and the column added nothing.
- "What's behind it" read like a root cause, but it isn't one. It mixed findings in shorthand ("Talk +21 s a contact", "FCR −3.1 pts") with instructions ("Open the agent for contact reasons", "Review recent evaluations").

| Change | Why | Type |
|---|---|---|
| **"What's behind it" is now "Where to look first",** with two lines in each cell: what to look at in bold, and how big it is in words underneath. "Talk time / 21 s longer a contact than the group", "Unplanned unavailable / 11.9 min a day more than the group", "Transfers / 4.2 pts more than the group", "First contact resolution / 7.9 pts lower than the group". When the data shows nothing more: "Contact reasons / No single part stands out; see their detail" and "Recent evaluations / Quality comes from evaluator scores". **"Seen" is now "In the 3 months before?",** at the far right after Coaching, with "Yes", "No, new this period" or "Agent too new to check". It shows only when "Include new this period" is ticked | The reader knows where to start a coaching conversation without reading it as a proven cause, and the table loses a column that said the same thing on every row | Clarity |

The "Too new to compare" line from [v1.9](#user-content-coaching-v1-9) is now the "Agent too new to check" answer. The CSV always has both columns, as `where_to_look_first` and `in_3_months_before`. The Style Guide's "Comparing people" rule describes both columns. The footer version is now v1.11.

**How it was checked:** the headers with "Include new this period" off and on; every kind of "Where to look first" in the October 2026 phone list (talk time, long breaks, unplanned unavailable, transfers, contact reasons, recent evaluations); all three answers in the new column; no console errors.

</details>

<a name="coaching-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Agents you can see are clickable, and a picked agent that stays in view</b> &nbsp;(1 change)</summary>

**What I noticed:**
- Nothing on the coaching list, the strengths list or the charts said that clicking an agent opens their detail. Only the "All agents" table said so, at the bottom of the page, and only the name could be clicked.
- The picked agent showed as an "Agent: Andre Simmons ×" chip under the page title. Once the page scrolled to the agent's detail, it was out of sight. Workforce already shows a picked day or team in the sticky filter bar.

| Change | Why | Type |
|---|---|---|
| **An "Agent picked: Andre Simmons ×" chip in the sticky filter bar,** the same light-blue chip as Workforce's "Team picked", with "Click × to close their detail" beside it. The chip under the title is gone, and × or the detail's Close button clears both. **Each table and chart says it can be clicked:** the coaching list "· click an agent to see their detail", the strengths list "Click an agent to see their detail.", "All agents" "Click an agent to see their trend and detail.", and the two charts "· click a dot to see that agent's detail". **Whole rows are clickable** in all five agent tables (including the charts' table views), with a pointer and a light hover; the name stays a button for the keyboard | You can tell agents open a detail before trying, and the open agent stays named while you scroll | Clarity |

The shared chip helper (`Site.pickChip`) now takes its own screen-reader text, since "the whole page shows it" isn't true here: the agent's chip says "Their detail is open below the tiles. Remove to close it". Workforce's chips read as before. The Style Guide's "Picking a date on a chart" rule now covers a picked agent and the click hints. The landing page picture was updated for the chart subtitle. The footer version is now v1.10; site.js is 4.2.

**How it was checked:** clicking a cell other than the name in the coaching list, strengths list and "All agents"; the chip's ×, the Close button, and the link (`?agent=`); the chip at phone width; Workforce's team chip unchanged; no console errors.

</details>

<a name="coaching-v1-9"></a>

<details>
<summary><b>v1.9 &middot; When a new agent's gap can be consistent</b> &nbsp;(1 change)</summary>

**What I noticed:** one bullet in "How to read this page" ended "Those 3 months must also fall after the agent's first 90 days." It came after a sentence about ramping up, so "those 3 months" had lost its link, and it didn't say what the rule meant for the reader. It means an agent's ramp-up can't count as an earlier month, so a gap can be consistent only after about 6 months on the job: 90 days, then 3 months to compare with. An agent hired April 15 is past ramp-up by September, but June still falls in their first 90 days, so a September gap can only be new. Without that explained, "New this period" read as if the gap had just appeared, when it couldn't yet be checked.

| Change | Why | Type |
|---|---|---|
| **Two bullets instead of one.** "A coaching focus is consistent when the same clear gap was also there in the 3 months before, taken together. Only consistent gaps are listed unless you tick 'Include new this period'." Then: "New agents: in their first 90 days, agents are shown as ramping up and never listed. Their ramp-up doesn't count as an earlier month, so a gap can be consistent only after about 6 months on the job. Until then, it shows only as new this period." **In the coaching list,** with new gaps included, those gaps read "New this period" with a small line underneath: "Too new to compare with the 3 months before". The CSV says "new, too new to compare" | The reader knows why agents of about 3 to 6 months are missing from the default list, and can tell a gap that has just appeared from one that hasn't been possible to check | Clarity |

In October 2026, 5 of the 10 new gaps among phone agents are from agents too new to compare. The Style Guide's "Comparing people" rule now says this too. The footer version is now v1.9.

**How it was checked:** the bullets read in the browser; the coaching list with "Include new this period" on (56 rows: 46 consistent, 10 new, 5 of them too new to compare); the note wraps under "New this period" in a narrow window; no console errors.

</details>

<a name="coaching-v1-8"></a>

<details>
<summary><b>v1.8 &middot; What a gap is, in plain words</b> &nbsp;(1 change)</summary>

**What I noticed:** "A gap is marked only when it is well beyond chance (3 standard errors)" never said what a gap was, and "standard errors" is statistics, not business language. I first read it as standard deviations. The page does use standard errors: they measure how far an agent's average could move by luck, and they shrink as the agent handles more contacts. A standard deviation measures how much single contacts vary. The rule was right, but the reader needed it in plain words.

**What I weighed:** adding the odds ("less than a 1-in-300 chance it's luck"). It's concrete, but with about 100 agents and six measures, a gap or two would still be marked by luck, which is why only consistent gaps are listed. I left the number out.

| Change | Why | Type |
|---|---|---|
| **A gap is defined, and "clear gap" is the one plain term for a marked gap.** How to read this page: "A gap is the difference between an agent's result and the group's on the same kind of work. Small gaps come and go by luck, especially with few contacts, so a gap is called clear only when it's too big to be everyday ups and downs and there are enough contacts, surveys, days or evaluations to judge." The same words run through the page: a consistent gap is "the same clear gap" seen in the 3 months before; the strengths subtitle reads "Clearly more favorable than the group"; the handle time and resolution chart says "diamonds have a clear gap"; the chart key reads "Clear gap to look at" and "Clearly more favorable"; and with new gaps included the list says "agents have a clear gap" or "No clear gaps for these filters" | A business reader knows what a gap is and when one counts, without statistics, and the page uses the same words everywhere | Clarity |

The Style Guide's "Comparing people" rule now defines a gap and a clear gap, keeps 3 standard errors as the rule for analysts, and says pages never show "beyond chance" or "standard errors". The two other notes that said "3 standard errors" were reworded in the next shared round, [No statistics terms](#user-content-ops-plain). The landing page picture was updated for the new key. The footer version is now v1.8.

**How it was checked:** the page text read in the browser, with no "chance" or "standard error" left; the subtitle with "Include new this period" on and off; the chart key; no console errors.

</details>

<a name="coaching-v1-7"></a>

<details>
<summary><b>v1.7 &middot; A guide to the page that looks clickable</b> &nbsp;(1 change)</summary>

**What I noticed:** "How to read this page", under the title, was blue text with nothing showing it would open. Without an underline or an arrow it didn't read as something to click, so the six notes explaining how agents are compared were easy to miss.

**What I weighed:** a hover instead of a click. The notes are six bullets long, so a hover box would cover the tiles and close as soon as the mouse moved. Phones and keyboards can't hover, and the ⓘ popovers on every dashboard already open on click. Three click styles were mocked up: an arrow with an underline, a light-blue pill, and a white button with an ⓘ. I chose the pill.

| Change | Why | Type |
|---|---|---|
| **"How to read this page" is a light-blue pill:** brand-blue border and text on a pale blue fill, a little darker on hover, with a down arrow that turns up when the notes are open. The notes open below it, as before | It looks like something to click, matches the light-blue controls on Workforce, and still works with the keyboard and on phones | Clarity |

Part of the shared [page help](#user-content-ops-help) round, which gave Process Stability and the Driver Explorer the same pill. The footer version is now v1.7.

</details>

---

<a name="area-drivers"></a>

### Performance Driver Explorer

**5 iterations · 5 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/drivers.html)

Shows what changed in a KPI and what drove it: each change split exactly into a mix part and a rate part, with drill-down, cross-filtering and a 13-month trend.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.10**](#user-content-drivers-v1-10) | "All contacts › By queue" under the title looked like something to click, but did nothing before a drill-down | The trail shows only after a drill-down, says "Drilled down to:", and has one "Back" button | 1 |
| [**v1.11**](#user-content-drivers-v1-11) | I couldn't tell the waterfall chart was a walk of service level: it said "the result" and "a net change" without naming the metric | The title, subtitle, axis and key name the metric, and the subtitle says it's how the result got from one month to the next | 1 |
| [**v1.12**](#user-content-drivers-v1-12) | In "Other ways to look at it", I couldn't tell what the black tick was, and a 3-point rise was only a few pixels | The bars show the change since the month before from a zero line named for that month, with the result beside each name and a key | 1 |
| [**v1.13**](#user-content-drivers-v1-13) | The panel headings read "Oct 2026 · Sep 2026", later month first, which isn't how a chart axis reads | Left to right in time order: Sep 2026 on the zero line, then the Oct 2026 result, then the change | 1 |
| [**v1.14**](#user-content-drivers-v1-14) | On the walk, "Sep 2026" and "Oct 2026" looked like any other row, so it wasn't clear they were the start and end | The two month labels are bold, like their values | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 to 1.9 came from the shared rounds under [Operational dashboards](#user-content-area-ops), among them Month clicks, Temporary month clicks, Picked dates, Page help and Picked from a list, so this dashboard's own changes start at v1.10.

#### Details

<a name="drivers-v1-14"></a>

<details>
<summary><b>v1.14 &middot; The walk's start and end stand out</b> &nbsp;(1 change)</summary>

**What I noticed:** on the walk chart, the first and last rows ("Sep 2026" and "Oct 2026") were in the same weight as the reasons between them. Nothing set them apart as the two results the walk goes between.

| Change | Why | Type |
|---|---|---|
| **"Sep 2026" and "Oct 2026" are bold,** in the same weight as their values (87.1% and 87.6%) at the right | The start and end of the walk read as its anchors, and the rows between as the steps from one to the other | Clarity |

The footer version is now v1.14. The landing page picture shows the walk's first row, so it was regenerated.

**How it was checked:** in a headless browser on phone, chat, and email & secure message service level and net promoter score, with and without a drill-down; no console errors. A comment placed at the end of a line of code hid the rest of that line and broke the page in the first try; the page script is now syntax-checked before each check.

</details>

<a name="drivers-v1-13"></a>

<details>
<summary><b>v1.13 &middot; Small panels in time order</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.12, each panel's headings read "Oct 2026" (the result column, beside the names) and then "Sep 2026" (the zero line). The later month came first, which is hard to read: a chart axis runs from earlier on the left to later on the right.

| Change | Why | Type |
|---|---|---|
| **The October result moved to the right of the bars.** Each panel now reads left to right in time order: name, the Sep 2026 zero line and the change bar, the Oct 2026 result, then the change in a column headed "Change". The subtitle reads "Change in phone service level from Sep 2026 to Oct 2026, with the Oct 2026 result and the change at the right" | The months appear in the order a reader expects, earlier to later | Clarity |

The footer version is now v1.13. The landing page picture doesn't show these panels, so it didn't change.

**How it was checked:** in a headless browser on phone and email & secure message service level, speed of answer and contacts offered, with a queue picked, and in an earlier month; rises and falls; light and dark themes; no console errors.

</details>

<a name="drivers-v1-12"></a>

<details>
<summary><b>v1.12 &middot; Small panels that show the change</b> &nbsp;(1 change)</summary>

**What I noticed:** the four small panels under "Other ways to look at it" drew each group's result as a bar from zero, with a black tick for the month before. The tick was explained only in the subtitle ("the tick marks Sep 2026"). Results were all around 80%, so the tick sat almost on the end of every bar, and a 3-point rise was a few pixels.

**What I weighed:** three mockups: (A) keep the bars and add a key and a change column; (B) dots from September to October on a zoomed scale; (C) bars that show the change, with the result written beside each name. I chose C, and asked for the zero line to be named for the month it stands for.

| Change | Why | Type |
|---|---|---|
| **Each bar is the change since the month before,** from a zero line labelled with that month ("Sep 2026"), blue for a rise and hatched purple for a fall, as in the walk chart. The Oct 2026 result has its own column beside each name, the change is written at the right in the same unit as the bar, and there's a change axis and a key: "Rose since Sep 2026", "Fell since Sep 2026", "Sep 2026 result (no change)". Panel titles use the full metric name. For contact counts, the subtitle says when the two months have different numbers of days | The comparison is the bar itself, not a tick to find, and every mark is named on the chart. Bars still start at zero, because zero means "no change" | Clarity |

The footer version is now v1.12. The landing page picture doesn't show these panels, so it didn't change.

**How it was checked:** in a headless browser on phone and email & secure message service level, speed of answer and contacts offered, with a queue picked, and in an earlier month; rises only, falls only and mixed; the zero line's name moves beside the line when it's at an edge; light and dark themes; no console errors.

</details>

<a name="drivers-v1-11"></a>

<details>
<summary><b>v1.11 &middot; A walk that says what it's walking</b> &nbsp;(1 change)</summary>

**What I noticed:** the waterfall chart was titled "Account Servicing contributed +0.30 pts to a net change of +0.42 pts in Oct 2026". Nothing on it said which measure had changed: the key said "Raised the result" and "Result for the month", the axis said "Change since Sep 2026", and the metric appeared only as "SL, chat" in the subtitle. I had to ask whether it was a walk of service level.

| Change | Why | Type |
|---|---|---|
| **The chart names its metric everywhere.** Title: "Chat service level, Sep 2026 to Oct 2026: Account Servicing contributed +0.30 pts of the +0.42 pts change" (with "for Chat – General Servicing" after a drill-down). Subtitle: "How chat service level got from 87.1% in Sep 2026 to 87.5% in Oct 2026: each reason group's part of the change, largest first". Axis: "Change in chat service level since Sep 2026". Key: "Raised chat service level (+)", "Lowered chat service level (−)", "Chat service level for the month". The chart's spoken name starts with the metric too | The chart reads as a walk from one month's result to the next, and says which result, whatever metric is picked | Clarity |

The footer version is now v1.11. The landing page picture shows this chart's title, so it was regenerated.

**How it was checked:** in a headless browser on phone, chat, email & secure message service level and net promoter score, by queue and by reason group, with and without a drill-down; narrow width (axis shortens to "Change"); no console errors.

</details>

<a name="drivers-v1-10"></a>

<details>
<summary><b>v1.10 &middot; A drill-down trail only when you've drilled down</b> &nbsp;(1 change)</summary>

**What I noticed:** under the title, every visit showed "All contacts › By queue". It made me think I was supposed to click something. It was a breadcrumb for the breakdown table further down the page, but before a drill-down there was nowhere to go back to, it had no label, and "By queue" only repeated the "Break down by" menu.

**What I weighed:** three mockups, each shown before and after a drill-down: (A) show it only after a drill-down, with a label, under the title; (B) move it into the breakdown table card; (C) remove it and rely on the sticky "Queue picked" chip. I chose A.

| Change | Why | Type |
|---|---|---|
| **The trail appears only after a drill-down,** reads "Drilled down to: Phone – General Servicing › by reason group", and has one **"↑ Back to all queues"** button that goes up one level (two levels down, "Back to all reason groups"). The old row of links is gone. Clicking a name in the table to filter, without drilling, doesn't show it | Nothing looks clickable unless it does something, and the label says what the line is | Clarity |

The Style Guide's drill-down rule now describes the trail. The footer version is now v1.10. The landing page picture starts at the trend card, below the trail, so it didn't change.

**How it was checked:** in a headless browser: no trail at the top level or after clicking a name; drilling one and two levels down; Back from each level, with focus kept on Back and then moved to the table when the trail goes; reloading a drilled-down link; light and dark themes; hidden at phone width as before; no console errors.

</details>

---

<a name="area-forecast"></a>

### Forecasting & Staffing

**19 iterations · 46 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/forecast.html)

Walks through how a staffing number is built, one step at a time: the call forecast, handle time, Erlang C and shrinkage. Every input can be changed, and a bar at the top shows each step's result and how far it moved.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.0**](#user-content-forecast-v1-0) | I wanted one page under Data that shows every forecasting input, why it matters and how the inputs are linked, simply enough for anyone to follow | A new six-step dashboard on real phone history, with a live chain from calls to agents to schedule | 8 |
| [**v1.1**](#user-content-forecast-v1-1) | After "View as table" and then "View as chart", the daily chart came back narrower than its card | The chart is shown again before it measures its width | 1 |
| [**v1.2**](#user-content-forecast-v1-2) | I liked the walk-through in the top bar, but it wasn't clear it was the result of the inputs below | The bar is labelled "Live result", each box carries its step number and flashes when it changes, and each step says its inputs update the bar | 3 |
| [**v1.3**](#user-content-forecast-v1-3) | I asked why a black box sat on the daily chart by default: nothing said what it was | The box is named ("Staffing Mon, Oct 5 (busiest day)" or "(your pick)"), stops at the chart's edge and has a key; overlapping date marks on a phone are fixed | 3 |
| [**v1.4**](#user-content-forecast-v1-4) | "More advanced forecasting methods" listed other methods, but it wasn't clear which one the charts above were using | The half-hour chart and its sentence name the method in use, and the section is "More advanced methods (not used on this page)", opening with the method you picked; the top bar fits one row at medium widths | 3 |
| [**v1.5**](#user-content-forecast-v1-5) | I asked what the list of methods the page can't use added: there was no way to pick them | The section is gone; the driver-based idea moved to the events slider, which already works that way | 2 |
| [**v1.6**](#user-content-forecast-v1-6) | The sliders were confusing: some started at zero on the left, others in the middle. I asked for − on the left and + on the right, picked from three mockups, and asked for a blue handle | Every slider starts in the middle at its starting value, with − and + buttons, a fill from the middle and a blue handle | 3 |
| [**v1.7**](#user-content-forecast-v1-7) | Only fraud & dispute calls could be changed; I wanted to pick any reason for calling and change each one | A "Calls for" menu picks the reason, a click on its row does the same, and every reason keeps its own change, shown in a new column | 3 |
| [**v1.8**](#user-content-forecast-v1-8) | I wanted to change handle time for one reason too, and to see in the table when handle time was changed | "Handle time for [All calls or a reason]" works like the calls slider, and the table shows each reason's handle time as before → after with a Change in handle time column | 3 |
| [**v1.9**](#user-content-forecast-v1-9) | I wanted "All calls" in the calls menu too, as the handle time menu has | "Calls for" opens on All calls, which changes every reason by the same share, on top of each reason's own change | 1 |
| [**v1.10**](#user-content-forecast-v1-10) | Each click on − or + for calls moved 5%, but handle time moves 1% | Calls move 1% a click too | 1 |
| [**v1.11**](#user-content-forecast-v1-11) | The calls changes showed only as percentages; I wanted the number of calls they create on the picked day, as handle time shows minutes | A "Calls on Mon, Oct 5" column shows each reason's calls that day, before → after; each change column now comes before the number it changes | 2 |
| [**v1.12**](#user-content-forecast-v1-12) | After an All calls change, picking a reason put its slider back at zero, so + started from nothing | A reason's slider starts from the All calls change and adds to it, for calls and for handle time | 2 |
| [**v1.13**](#user-content-forecast-v1-13) | Each slider's value sat at the right end of its row, under the table's last column, so it looked like a row total | The value rides in a bubble above the handle on every slider | 1 |
| [**v1.14**](#user-content-forecast-v1-14) | The service level target moved 5 points a click, and the answer time offered only 20, 30 or 60 seconds | The target moves 1 point a click, and the answer time runs 5 to 60 seconds in steps of 5 | 2 |
| [**v1.15**](#user-content-forecast-v1-15) | In step 5, "Target raised to 90%" didn't say which target, and the what-if sizes were fixed. I wanted to change them without confusing them with the plan's inputs, and picked from two mockups | Each row has its own test size in a gray dashed stepper, under a "Stress test your plan" banner; the target row names the service level | 3 |
| [**v1.16**](#user-content-forecast-v1-16) | I couldn't square a 17-second average wait with a target of 80% within 30 seconds, or see how occupancy was worked out | Each step 3 tile shows how it's worked out with this half hour's numbers, and a bar and two short paragraphs explain who waits and how busy agents are, in plain words | 2 |
| [**v1.17**](#user-content-forecast-v1-17) | The accuracy table's headings (WAPE, MAPE, bias) were acronyms a business reader wouldn't know. I asked what they stood for and picked from three mockups | Plain names with a one-line meaning and an ⓘ that gives the full name, what it means and how it's worked out; each error also in calls | 2 |
| [**v1.18**](#user-content-forecast-v1-18) | The "Test only" tag on the step 5 table repeated what the banner above it already said | Removed; the banner and the gray test steppers make the point | 1 |

#### Details

<a name="forecast-v1-18"></a>

<details>
<summary><b>v1.18 &middot; One way to say "test only"</b> &nbsp;(1 change)</summary>

**What I noticed:** the step 5 table had a small "Test only" tag next to "What if…". The banner right above it already says the tests change only this table, the gray dashed steppers look nothing like the plan's sliders, and the subtitle says each row tests one change on its own.

| Change | Why | Type |
|---|---|---|
| **Removed the "Test only" tag** | It repeated the banner, and its small capitals drew the eye away from the "What if…" heading | Fixes & polish |

The footer version is now v1.18. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: the table heading reads "What if…", the four rows and the banner are unchanged; no console errors.

</details>

<a name="forecast-v1-17"></a>

<details>
<summary><b>v1.17 &middot; Forecast accuracy in plain words</b> &nbsp;(2 changes)</summary>

**What I noticed:** the step 1 accuracy table's headings, "Daily error, % of volume (WAPE)", "Average daily error (MAPE)" and "Bias: month forecast vs actual", leaned on acronyms and statistics terms. A business reader couldn't tell what they meant or which mattered.

| Change | Why | Type |
|---|---|---|
| **Plain headings with a one-line meaning underneath:** "Off overall · Share of all the month's calls missed", "Off on a typical day · Average of each day's miss", "Too high or too low · The month's forecast vs what came in". **Each error is also given in calls:** "3.7% · about 110 calls a day", "+1.5% too high · about 1,171 more calls than came in" | A percentage becomes something a planner can picture | Clarity |
| **An ⓘ on each heading,** like the KPI definitions on the other dashboards, opens the full name (WAPE, weighted absolute percentage error; MAPE, mean absolute percentage error; bias), what it means in a sentence, how it's worked out ("Sum of each day's miss ÷ all the month's calls") and how to read it ("Lower is better", "Closest to 0% is best"). A short note under the table says what good looks like (about 5% for the month, 10% for a day) and points to the ⓘ | The acronyms are standard terms analysts and vendors use, so they stay one click away for anyone who wants them, without cluttering the table | Clarity |

**Options I picked from:** I asked whether the acronyms meant anything; they do. A mockup showed **A**, the full names spelled out in the note; **B**, three definition cards under the table; **C**, an ⓘ on each heading. I picked C. A first draft, with the acronyms in small print and a long "How to read this" note, was replaced before it was published.

The footer version is now v1.17. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser for October 2026 at desktop and phone width: the four methods' rows, the calls a day and over the month; each ⓘ opens its definition without picking a method, Esc closes it and returns to the button, a click elsewhere closes it, and on a phone it fits the screen; no console errors.

</details>

<a name="forecast-v1-16"></a>

<details>
<summary><b>v1.16 &middot; How the step 3 numbers are worked out</b> &nbsp;(2 changes)</summary>

**What I noticed:** in step 3, the average wait was 17 seconds while the target was 80% answered within 30 seconds. Intuitively the two didn't fit, and nothing on the page said how occupancy (89.7%) was worked out. I asked for explanations and formulas in words a business reader would use.

| Change | Why | Type |
|---|---|---|
| **Each tile has a second line showing how it's worked out,** with this half hour's numbers: "251 calls × 7m 42s ÷ 30 minutes", "Add agents one at a time until the target is met", "73% answered at once + 10% after a short wait", "27% wait × about 62 s each", "64.6 ÷ 72 agents: about 27 of every 30 minutes" | Every number can be traced back to the inputs without knowing Erlang C | Clarity |
| **"What happens to the 251 calls in this half hour":** a bar of calls answered at once (73%), after a wait of up to 30 seconds (10%) and after longer (17%), with counts in the key. Two short paragraphs explain **why the average wait is shorter than the target** (most callers wait no time at all, the 27% who queue wait about 62 seconds, and the service level only counts who got past 30 seconds), and **how occupancy is worked out** (64.6 agents' worth of talking shared by 72 agents; only agents on the phones count; above about 85–90% for long stretches, agents tire) | Shows that a good average can hide a minority who wait a long time, and what occupancy does and doesn't include | Insight |

All the numbers follow the inputs. On a phone, a bar segment too narrow for its label shows none; the key below gives every count. The footer version is now v1.16. The landing page picture starts at these tiles, so it was regenerated (images `?v=2.20`).

**How it was checked:** in the browser at desktop and phone width: the tiles, bar, key and paragraphs for the busiest half hour of Oct 5 (251 calls, 72 agents); the numbers add up (73% + 10% + 17%; 27% × 62 s ≈ 17 s; 64.6 ÷ 72 = 89.7%); no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Stress tests you can size</b> &nbsp;(3 changes)</summary>

**What I noticed:** in step 5, "Target raised to 90%" didn't say it was the service level target. Every row's size was fixed (10% more calls, 5 points of shrinkage). I wanted to try other sizes, but without them being mistaken for the plan's inputs above.

**Options I picked from:** a mockup showed **A**, a size in each row as a small gray stepper, and **B**, one shared size for every row. I picked A.

| Change | Why | Type |
|---|---|---|
| **Each row's size sits inside its sentence, in a small gray dashed box with − and +:** "Calls come in [+10%] vs the forecast", "Handle time changes by [+10%]", "Shrinkage changes by [+5 pts]", "Service level target changes by [+5 pts] (to 85% in 30 seconds)". Sizes go both ways, so the old "10% less time (agent assist)" row is now the handle time row set below zero | Any size can be tested, one row at a time, from the current plan | Usability |
| **Kept apart from the plan:** a dashed "Stress test your plan" banner says the tests change only this table, not the inputs above or the live result at the top; the table header has a "Test only" label; "Reset tests" puts the sizes back. The steppers look nothing like the blue round sliders, the tests aren't in the link, and the top bar doesn't move | Nobody mistakes a test for a change to the plan | Clarity |
| **The last row names the service level target and where it moves to,** and the last column is now "Service level with today's schedule", judged against the target in that row: a higher target shows today's service level against the new one | Every row says exactly what it changes | Clarity |

The page's Reset also resets the tests. The footer version is now v1.15. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: handle time from +10% down to −10% (83 agents instead of 101), the target from +5 to +8 points (to 88%), Reset tests; the top bar and the link don't change; no sideways scrolling of the page and no console errors.

</details>

<a name="forecast-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Finer service level targets</b> &nbsp;(2 changes)</summary>

**What I noticed:** in step 3, each click on the service level target moved it 5 points, while the sliders in step 2 move 1% a click. The "…within" menu offered only 20, 30 or 60 seconds.

| Change | Why | Type |
|---|---|---|
| **The service level target moves 1 point a click,** still from 65% to 95%; the bubble reads "81% (+1 pt)" | Small changes to the target can be tried, and the sliders behave alike | Usability |
| **"…within" offers 5 to 60 seconds in steps of 5,** still starting at 30 seconds | A target such as 80% in 20 or 25 seconds can be tried, not only the three set values | Usability |

A link with an answer time that isn't a step of 5 opens at 30 seconds. The footer version is now v1.14. The landing page picture starts below the target slider, so it didn't change.

**How it was checked:** in the browser: + twice on the target (81%, 82%), 25 seconds picked, the tiles and curve, and the link; a link with 7 seconds opens at 30; no console errors.

</details>

<a name="forecast-v1-13"></a>

<details>
<summary><b>v1.13 &middot; The value rides above the handle</b> &nbsp;(1 change)</summary>

**What I noticed:** in step 2, each slider's value ("−4%", "+9%") sat at the far right of its label row, right under the table's last column. It looked like a total of the rows above, and it wasn't clear it belonged to the reason picked in that slider's menu.

| Change | Why | Type |
|---|---|---|
| **On every slider, the value sits in a small bubble above the blue handle, pointing at it,** and moves with it: purple when more than the start, blue when less, gray at "No change". At either end of the range the bubble stays inside the track, and its point stays on the handle. The value is no longer at the end of the label row | The number is next to the thing it describes, so it reads as "this reason's change" rather than a total | Clarity |

Screen readers still hear the value from the slider itself. The Style Guide's "What-if sliders" rule now says the value rides above the handle. The footer version is now v1.13. The landing page picture starts below the step 3 slider, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: all five sliders, including the service level target at its top end (95%) and shrinkage at its bottom end (6.5%), where the bubbles stay inside the track; moving the handles; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A reason starts from the All calls change</b> &nbsp;(2 changes)</summary>

**What I noticed:** with handle time +1% for All calls, every row in the table showed +1%, but picking Account Servicing in the menu put the slider back at "No change". One click of + then made it +1% on its own, so the slider and the table disagreed. Calls did the same.

| Change | Why | Type |
|---|---|---|
| **A reason's slider shows its total change, starting from the All calls change.** With handle time +1% for all calls, picking Account Servicing shows +1%, and one click of + makes it +2%. A reason's change is now the All calls change plus its own, added rather than multiplied, so +3% for all and a further +1% makes +4%, the same number in the slider and the table. Lowering All calls later lowers every reason by the same amount, keeping each one's extra | The slider always shows what the table shows for that reason, and + and − move on from there | Usability |
| **The hint and the sentence say how the two combine:** "This includes +3% set for all calls." and "With 3% more calls for every reason and a further 1% more Account Servicing calls…". The sentence no longer says "takes 7m 42s instead of 7m 42s" when the mix barely moves the average | The reader can see why a reason's number is what it is | Clarity |

Links keep the same parts as before (`cal=`, `aht=`, `mx=`, `ah=`). A link that combined All calls with a reason's change now adds the two, which can differ from before by a tenth of a point. The footer version is now v1.12. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: +3% calls and +1% handle time for all calls, then Account Servicing picked in both menus (+3% and +1%), one click of + on each (+4% and +2%), the table, the hint, the sentence, then All calls back to zero (Account Servicing keeps its own +1%); reloading the link; no console errors.

</details>

<a name="forecast-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Calls on the picked day</b> &nbsp;(2 changes)</summary>

**What I noticed:** the table showed handle time changes in minutes ("6m 52s → 7m 09s"), but calls only as a percentage ("+10%"). I wanted to see how many calls a change adds or takes away on the day picked in step 1.

| Change | Why | Type |
|---|---|---|
| **A "Calls on Mon, Oct 5" column** after Share of calls, named for the day picked in step 1. Each reason shows its calls that day, and when changed reads "1,132 → 1,245" in purple (more) or blue (fewer); the All calls row reads "3,795 → 4,018". The subtitle says the half hour staffed below gets its usual share of them (6.6%) | A percentage becomes a number of calls a planner can picture, as the handle time column already does | Clarity |
| **Each change comes before what it changes:** Share of calls, **Change in calls**, Calls on Mon, Oct 5, Share after the change, then **Change in handle time**, Average handle time. I asked for this after seeing the first draft, which had the numbers first | The table reads left to right as cause, then effect, for calls and for handle time alike | Clarity |

The day's calls include any extra calls for planned events from step 1, so the column starts from the same total as the forecast. The footer version is now v1.11. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser with all calls +10%, Card −20% and Card handle time +5%: the column order, each row, the total and the subtitle; no console errors.

</details>

<a name="forecast-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Calls move 1% a click</b> &nbsp;(1 change)</summary>

**What I noticed:** in step 2, each click on − or + under "Calls for" moved the change 5%, while the handle time slider beside it moved 1%.

| Change | Why | Type |
|---|---|---|
| **The calls slider moves 1% a click,** for All calls and for each reason, still from −50% to +50% | The two sliders in step 2 behave the same, and small changes can be tried | Usability |

The footer version is now v1.10. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: +1%, +2%, +3% on All calls, then −1% on Card; the link keeps both; no console errors.

</details>

<a name="forecast-v1-9"></a>

<details>
<summary><b>v1.9 &middot; All calls in the calls menu</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.8, the handle time menu offered "All calls", but the calls menu only listed the reasons, so the two sliders worked differently.

| Change | Why | Type |
|---|---|---|
| **"Calls for" has All calls first, and opens on it,** like "Handle time for". It changes every reason's calls by the same share, on top of each reason's own change (Card −20% with all calls +10% shows −12% for Card and +5.9% overall). The hint says it leaves the mix and the average handle time as they are, and works like extra calls from planned events in step 1; the sentence lists it with the others: "With 20% fewer Card calls and 10% more calls for every reason…" | The two sliders in step 2 now work the same way | Usability |

The link keeps it as `cal=10`; links with a reason picked, or the older `fr=`, open as before. The footer version is now v1.9. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: All calls +10%, then Card −20% on top; the table, the sentence and the top bar; an older `fr=10` link; no console errors.

</details>

<a name="forecast-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Change handle time for any reason</b> &nbsp;(3 changes)</summary>

**What I noticed:** after v1.7, calls could be changed for any reason, but handle time only for all calls at once. The table also didn't show when handle time had been changed: with handle time 3% longer, every row still showed its old average.

| Change | Why | Type |
|---|---|---|
| **The handle time slider is "Handle time for [All calls or a reason]",** like the calls slider. Each reason keeps its own change, and All calls applies on top of them (Card +3% with all calls −5% gives Card −2.1%). Clicking a reason's row picks it for both sliders | Tries a fix aimed at one kind of call, such as a better knowledge article for card calls, as well as a tool for everyone | Usability |
| **The table groups calls, then handle time:** Share of calls, Change in calls, Share after the change, then Average handle time and a new **Change in handle time** column. A changed handle time reads "6m 08s → 6m 00s", in purple when longer and blue when shorter, and the All calls row shows the average before → after with its change | Shows at a glance which reasons' handle time moved and by how much, and how that adds up to the average | Clarity |
| **The hint names what the slider changes** ("Changes handle time for Card calls only (6m 08s now)…", or for every call), and the sentence under the sliders lists every handle time change: "With handle time 3% longer for Card calls and 5% shorter for all calls, the average call takes 7m 23s." | Explains combined changes in words | Clarity |

Changes are kept in the link (`ah=Card:3`, one per reason; `aht=` stays for all calls). The footer version is now v1.8. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: −5% for all calls, then Card picked from its row and +3% for Card; the table, the hint, the sentence and the top bar; reloading the link; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-7"></a>

<details>
<summary><b>v1.7 &middot; Change calls for any reason</b> &nbsp;(3 changes)</summary>

**What I noticed:** in step 2, the only reason for calling that could be changed was Fraud/Dispute. I wanted to pick which reason to change, and to be able to change all of them.

| Change | Why | Type |
|---|---|---|
| **The slider is "Calls for [reason]",** with a menu of every reason for calling; clicking a reason's row in the table picks it too. Each reason keeps its own change, so several can be changed at once, and the slider shows the picked one's setting | Any shift in the mix can be tried, such as fewer card calls after a self-service launch alongside more complaints | Usability |
| **A "Change in calls" column** shows each reason's change (purple more, blue fewer), with the overall change in calls on the All calls row, which also reads "7m 42s → 7m 50s" when the mix moves the average | All the changes can be seen in one place, not just the one on the slider | Clarity |
| **The slider's hint compares the picked reason with the average call:** "Complaint calls take 10m 31s, longer than the average call (7m 42s). More of them add calls and raise the average handle time; fewer do the opposite." The sentence under it lists every change: "With 20% fewer Card calls, 10% more Fraud/Dispute calls and 30% more Complaint calls…" | Explains why the same change in calls moves the average up for some reasons and down for others | Clarity |

Changes are kept in the link (`mx=Card:-20`, one per reason), and older links with `fr=` still open with that change on Fraud/Dispute. The footer version is now v1.7. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: − and + on Fraud/Dispute, then picking Card from the table and Complaint from the menu, each keeping its own change; the table, sentence, hint and top bar; reloading the link; no sideways scrolling and no console errors. With 20% fewer card calls and more fraud and complaint calls, calls fell 1.6% but the average call grew 8 seconds, so the agents needed stayed at 72.

</details>

<a name="forecast-v1-6"></a>

<details>
<summary><b>v1.6 &middot; One kind of slider, starting in the middle</b> &nbsp;(3 changes)</summary>

**What I noticed:** the five sliders behaved differently. Events and fraud calls started at zero on the far left, handle time started in the middle, and the service level target and shrinkage started part-way along. It wasn't clear where "no change" was, or which way was more. I asked for − on the left and + on the right, with notches either way, for every slider.

**Options I picked from:** a mockup showed three styles with working buttons: **A**, a slider centered on the start with − and + and a fill from the middle; **B**, a − / + stepper with no slider; **C**, today's slider with buttons added. I picked A, and asked for the handle to be blue so it stands out.

| Change | Why | Type |
|---|---|---|
| **Every slider starts in the middle, at its starting value,** marked by a line, with an even range either side and "Fewer · Start · More" (or Shorter / Longer, Lower / Higher) under it. Events run −30% to +30% (minus for quieter days, such as a holiday), fraud & dispute calls −50% to +50%, handle time −20% to +20%, the target 65% to 95% around 80%, and shrinkage 15 points either side of last month's measured value | "No change" is always in the same place, and either direction is a click away | Usability |
| **− and + buttons** either side move one notch, and dim at the end of the range; the track fills from the middle, purple for more and blue for less, and the value reads "+10%", "−10%", "75% (−5 pts)" or "80% (start)" in the same color | Shows how far from the start, and which way, in words as well as color | Usability |
| **A brand-blue handle** with a white ring | Stands out on the gray track, as I asked | Clarity |

Sentences now handle less as well as more: "With 10% fewer fraud & dispute calls…", "including −5% for events". The Style Guide has a new "What-if sliders" rule, and its site table now lists Forecasting & Staffing under Data. The footer version is now v1.6. The landing page picture starts below the step 3 slider, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: − and + on all five sliders, the values, colors and fills, the top bar, the link they write, and sentences with negative values; "Start" sits exactly under the center line; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-5"></a>

<details>
<summary><b>v1.5 &middot; Only methods you can use</b> &nbsp;(2 changes)</summary>

**What I noticed:** after v1.4 labelled it clearly, "More advanced methods (not used on this page)" still listed ARIMA, Prophet or machine learning, and driver-based forecasting, with no way to pick any of them. On a page where everything else can be changed, it read like a menu with no buttons, and added nothing to the walk-through.

| Change | Why | Type |
|---|---|---|
| **Removed the section,** with its closing line. "Every method should beat same day last week" is still said when that button is picked | Everything on the page is something the reader can use or change | Usability |
| **The events slider's hint now ends "This is the simplest form of a driver-based forecast: calls = rate × driver, such as 12 calls per 1,000 letters mailed."** | Keeps the one idea that mattered beside the control that already works that way | Clarity |

The v1.4 wording that names the method in use stays on the half-hour chart. The footer version is now v1.5. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: no section under the half-hour chart, the new hint under the events slider, the sentence with +8% for events; no console errors.

</details>

<a name="forecast-v1-4"></a>

<details>
<summary><b>v1.4 &middot; Which forecast method is in use</b> &nbsp;(3 changes)</summary>

**What I noticed:** opening "More advanced forecasting methods" under the half-hour chart listed ARIMA, Prophet and driver-based forecasting, right below a chart that didn't say which method it used. It read as though one of those might be behind the numbers.

| Change | Why | Type |
|---|---|---|
| **The half-hour chart's subtitle and the sentence below it name the method,** e.g. "This is the “Holt-Winters (exponential smoothing)” forecast for Monday, Sep 14, 2026…", and include any extra calls added for events | The numbers that feed the next steps say where they came from, and follow the method buttons | Clarity |
| **The section is now "More advanced methods (not used on this page)"** and opens with "The charts above use the method you picked: “Same day last week”, one of the four buttons above the daily chart. The methods below aren’t built into this page…" | Separates the four methods the page runs from the ones it only describes | Clarity |
| **The top bar fits on one row at medium widths** (about 770 to 1,240 pixels): the boxes share the row, their labels wrap, the arrows hide and "from start" is shortened, so Copy link no longer drops to a second row | Found while checking the change in a narrower window | Fixes & polish |

The footer version is now v1.4. The landing page picture shows step 3 at full width, so it didn't change.

**How it was checked:** in the browser: the method name follows the buttons (Same day last week, Holt-Winters) in the subtitle, the sentence and the section; the top bar's height at 800, 1,024 and 1,300 pixels wide; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-3"></a>

<details>
<summary><b>v1.3 &middot; The picked day says what it is</b> &nbsp;(3 changes)</summary>

**What I noticed:** a black box sat over one day of the daily chart as soon as the page opened, with nothing saying why. It marks the day the steps below staff (the busiest forecast day, until another is clicked), but only the subtitle's "Click a day to staff it" hinted at that. It also reached down to the date marks, next to "10/4/26", so it seemed to belong to that Sunday.

| Change | Why | Type |
|---|---|---|
| **A label over the box:** "Staffing Mon, Oct 5 (busiest day)", or "(your pick)" after a click, kept inside the chart at either edge | The box explains itself, and says whether the page or the reader chose the day | Clarity |
| **The box stops at the bottom of the plot,** clear of the date marks, and **the key has a box: "The day the steps below staff. Click another day to change it."** | It no longer looks attached to a date mark, and the key says what to do with it | Clarity |
| **On a phone, the 1st of the month has no date mark when the first Sunday is too close,** so "10/1/26" and "10/4/26" no longer overlap | Found while checking the label at phone width | Fixes & polish |

The footer version is now v1.3. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: the label for the busiest day and after clicking Oct 29, the label kept inside the chart, the date marks at both widths; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-2"></a>

<details>
<summary><b>v1.2 &middot; The top bar reads as the result of the inputs</b> &nbsp;(3 changes)</summary>

**What I noticed:** the five boxes in the top bar (calls in the half hour through agents to schedule) walk through the chain well, but nothing said they were the outcome of the sliders and buttons further down. They looked like fixed figures.

| Change | Why | Type |
|---|---|---|
| **"Live result: Updates as you change the inputs below"** at the start of the bar, with a green dot | The bar names what it is before the reader reaches the numbers | Clarity |
| **Each box carries the number of the step that sets it** (1 for calls, 2 for handle time, 3 for workload and agents on the phones, 4 for agents to schedule), in the same blue circle as the step headings, and **flashes blue when an input changes its value** | Ties each number to its inputs, and shows the link at the moment it happens. With reduced motion turned on, there is no flash; the "from start" change still shows | Clarity |
| **"↑ Changing these updates the live result in the bar at the top of the page."** under the inputs of steps 1 to 4 | Points from the inputs back to the bar, for a reader who starts lower on the page | Clarity |

On a phone, Reset and Copy link now share the "Live result" line, so the bar is no taller than before. The footer version is now v1.2. The landing page picture starts below the new line in step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: the label and step numbers show, the boxes whose values change flash after a slider moves and the others don't, the number links go to their steps; no sideways scrolling on a phone and no console errors.

</details>

<a name="forecast-v1-1"></a>

<details>
<summary><b>v1.1 &middot; The daily chart keeps its width after the table</b> &nbsp;(1 change)</summary>

**What I noticed:** in step 1, clicking "View as table" and then "View as chart" brought the daily chart back smaller than its card, centered with empty space either side.

| Change | Why | Type |
|---|---|---|
| **The chart is shown before it is drawn.** It used to be drawn while still hidden, when it has no width, so it fell back to a guessed 800 pixels and was then scaled to fit | A chart is drawn at its real width, so its text and lines stay the same size whichever view came before | Fixes & polish |

The footer version is now v1.1. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at 1,600 pixels wide: the chart's width matched its card (1,190 pixels) before and after switching to the table and back; no console errors.

</details>

<a name="forecast-v1-0"></a>

<details>
<summary><b>v1.0 &middot; First version</b> &nbsp;(8 changes)</summary>

**What prompted it:** forecasting and staffing is a chain, and a service level miss can come from any link in it. I wanted a page that walks through the chain step by step, says why each input matters and shows what changing it does to the answer. I gave a long list of methods and terms and asked for only the most important ones, to keep it simple.

| Change | Why | Type |
|---|---|---|
| **A chain in the sticky bar:** calls in the half hour → average handle time → workload in Erlangs → agents on the phones → agents to schedule, each with how far it moved from the start | The inputs are linked; the reader sees every link move at once, wherever they are on the page | Clarity |
| **Step 1, forecast the calls:** four methods from simplest to most advanced (same day last week, average of the last 4 weeks, same day last year plus growth, Holt-Winters), each run on real daily phone calls using only the days before the chosen month, then scored on WAPE, MAPE and bias. A slider adds calls for planned events | Shows that every method must beat the simplest one, and that bias matters more than the size of the error. In Oct 2026, "same day last week" (3.7%) beat Holt-Winters (4.1%) | Insight |
| **The day split into half hours** using each weekday's usual pattern from the 2 months before; click a day, then a half hour, to staff it (the busiest are picked at first) | Planners forecast the day, then staff each half hour; the next steps need one half hour's calls | Insight |
| **Step 2, handle time by reason for calling,** largest share first, with sliders for more fraud & dispute calls and a change in handle time | A shift in the mix changes the average: fraud calls take about 10.5 minutes, card calls about 6 | Insight |
| **Step 3, Erlang C:** workload, agents needed, service level, average wait and occupancy, with the service level curve and its labels 4 agents either side, as in my interview notes | Shows the curve is steep: in the busiest half hour of Oct 5, 4 agents fewer (−6%) drops service level from 83.2% to 54.0% | Insight |
| **Step 4, shrinkage,** starting at phone agents' real shrinkage for the month before (21.6% for Sep 2026), with a bar of agents on the phones and away | Agents to schedule = agents on the phones ÷ (1 − shrinkage); the note explains why this dataset is lower than the usual 30–35% (paid time off isn't in scheduled time) | Clarity |
| **Step 5, what-ifs:** 10% more calls, calls 10% longer or shorter, shrinkage 5 points higher, a higher target; the change in agents to schedule as bars from zero, and the service level if they aren't added | Every input multiplies the others; 10% more calls than planned drops that half hour to about 19% if no one is added | Insight |
| **Step 6 and "more to know":** where to look when service level misses, in order, and the levers during the day; Erlang C's assumptions, Erlang A and B, Little's Law and a pooling table, in sections that open on click | Keeps the page short while the fuller explanation is one click away | Clarity |

The page is in the Data menu, has a card and picture on the landing page (tools/home-previews.mjs has its framing), a README row and the short links happendemo.com/forecast and /staffing. The footer version is v1.0. The Erlang C code was checked against the worked example in my notes: 300 calls, 5-minute handle time, 80% in 30 seconds gives 56 agents at 83.0%, 52 agents at 42.7% with a 105-second wait, 61 agents at a 5:30 handle time, and 84 to schedule at 33% shrinkage.

**How it was checked:** in the browser at desktop and phone width: every slider, method button, day and half-hour click, month change, Reset and a shared link; no console errors and no sideways scrolling on a phone.

</details>

---

<a name="area-stability"></a>

### Process Stability Monitor

**5 iterations · 12 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/stability.html)

Tells a real change from normal variation: control charts for 17 KPIs, with limits from 1.0 to 3.0 sigma, run rules, small panels by queue or other dimension, and weekly or daily points.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.8**](#user-content-stability-v1-8) | I asked whether "3σ" in the chart title meant 3 standard deviations, whether that's the industry standard, and whether readers could change it. They could, with the Limits slider, but nothing near the chart said so | A line under the subtitle says what the setting means in words and how often a stable process crosses it by chance, with a "Change the limits ↑" button that takes you to the slider | 2 |
| [**v1.9**](#user-content-stability-v1-9) | I asked why the upper and lower limits on phone service level weren't straight lines. Nothing on the chart said they follow each week's call volume, and the calls behind each week weren't shown | A line under the chart explains why the limits step in and out; the hover and the table show each point's calls (or chats, surveys…) | 3 |
| [**v1.10**](#user-content-stability-v1-10) | The baseline was shaded gray, but nothing said how many weeks it held. Adding the count showed 25 weeks in a band that held 26 points: the week of Apr 26 was shaded but not used | The band, subtitle and key give the baseline's length, and a week that starts before the period now counts in the baseline | 2 |
| [**v1.11**](#user-content-stability-v1-11) | A queue panel said "3 outside", but I could see 5 red diamonds. I guessed the baseline points weren't counted, and asked for the count to show which points it meant | Baseline signals are drawn hollow and named in the key; hovering any count lists its points, enlarges them on the chart and says what it leaves out | 3 |
| [**v1.12**](#user-content-stability-v1-12) | I asked whether run rules were using baseline weeks: 2 of the 23 counted signals came from a run that started in the baseline. Then I noticed "on one side" didn't say above or below | Runs that reach back into the baseline still count, and say so ("including 3 baseline weeks"); every signal says which way it points ("8 in a row above the center line") | 2 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 to 1.7 came from the shared rounds under [Operational dashboards](#user-content-area-ops), among them Zoomed trends, Dates on axes, Complete periods, Page help and Picked from a list, so this dashboard's own changes start at v1.8.

#### Details

<a name="stability-v1-12"></a>

<details>
<summary><b>v1.12 &middot; Signals that say which way, and where they started</b> &nbsp;(2 changes)</summary>

**What I noticed:** on phone service level, the run rules seemed to include baseline weeks. Checking showed two things. The hollow rings in the gray band were baseline signals, which v1.11 already leaves uncounted. But the rules read every point in order, so a pattern could start in the baseline and finish in the period: May 31 and Jun 7, 2026 were flagged "8 in a row" because service level had been above the center since the week of Apr 12. Counting period weeks only would give 21 run-rule signals instead of 23. While looking at these, I also noticed "8 in a row on one side" didn't say whether the weeks were above or below the center line.

**What I weighed:** cutting runs at the start of the period, or keeping them. Applying the rules to the unbroken sequence against the same center line is the usual practice, and cutting the run would hide a shift that was already under way until 8 period weeks had passed. I chose to keep them and say so.

| Change | Why | Type |
|---|---|---|
| **A period signal whose pattern reaches back into the baseline says how far:** "8 in a row above the center line, including 3 baseline weeks" (May 31), "…including 2 baseline weeks" (Jun 7), "2 of 3 beyond 2σ above the center line, including 1 baseline week" (May 3). For "2 of 3", only the baseline weeks the pattern needs are counted. It shows in the point hover, the table, the count notes and the summary line; the page help explains it. The count stays at 23 | The reader can see why a week early in the period completes an 8-week run, without the rule changing | Clarity |
| **Every signal says which way it points:** "Above the upper limit" or "Below the lower limit" instead of "Outside the limits"; "8 in a row above (or below) the center line" instead of "on one side"; "6 in a row rising (or falling)"; "2 of 3 beyond 2σ above (or below) the center line". Multiple rules are separated by semicolons. The page help's rule list uses the same words | Whether a metric shifted up or down is the first thing a reader needs; for handle time, "below the lower limit" means faster calls | Clarity |

The footer version is now v1.12. The landing page picture shows the summary line, so it was regenerated.

**How it was checked:** in the browser: phone service level's table and notes (May 3, May 10, May 31, Jun 7 and Jun 14, 2026; baseline weeks rising, falling and below the lower limit); handle time ("below the lower limit; 8 in a row below the center line"); the count stays 23 and the outside count 2; no console errors. A cached copy of the page first hid the change, so the page was reloaded fresh before checking.

</details>

<a name="stability-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Counts that show what they count</b> &nbsp;(3 changes)</summary>

**What I noticed:** on the "by queue" panels, Phone – General Servicing said "3 outside", but I could see 5 red diamonds: 2 in the gray baseline and 3 after it. I suspected the baseline points weren't counted, and that was right: the counts cover only the period, but signals in the baseline were drawn the same way as the ones counted. The main chart had the same mismatch ("2 weeks outside the limits", 4 diamonds).

| Change | Why | Type |
|---|---|---|
| **Signals in the baseline are drawn hollow:** an outlined diamond for outside the limits, an outlined amber ring for a run rule, with a key entry "Signal in the baseline (not counted)". Their hover adds "in the baseline, not counted" | Filled marks are the ones counted, so the counts match what you see. Baseline signals stay visible, because they're still worth knowing about when trusting the limits | Clarity |
| **Hovering or tabbing to a count explains it:** the "3 outside" and "22 run rules" chips on each panel, and the "2 weeks outside the limits" and "23 run-rule signals" phrases on the main chart (now dotted-underlined). The note lists the weeks and values, oldest first (the latest 6, with the rule for run rules), and ends "Not counted: 2 weeks in the baseline, drawn hollow." It sits above the count, so the chart stays in view | The count names its points, and what it leaves out, where the question comes up | Clarity |
| **The points a count refers to are enlarged** with a dark outline while its note is open, and the other points fade. The page help now says counts cover the period only | You can see which marks the count means without reading dates | Clarity |

The footer version is now v1.11. The landing page picture shows the main chart, so it was regenerated.

**How it was checked:** in the browser: the General Servicing chip lists May 3, 10 and 17, 2026 and the 2 baseline weeks it leaves out; Lending & Mortgage's 21 run rules list the latest 6 and "15 earlier weeks not listed"; the main chart's phrases and key; the enlarged points and faded others; dark mode; phone width (panels hidden as before, main chart phrases still work); no console errors.

</details>

<a name="stability-v1-10"></a>

<details>
<summary><b>v1.10 &middot; How long the baseline is</b> &nbsp;(2 changes)</summary>

**What I noticed:** the baseline was shaded gray, and the subtitle gave its dates, but I wanted to know how many weeks it held without counting points.

**What I weighed:** a label on the band itself, a hover note, a bracket under the axis, or a count in the summary line. I chose the label on the band, where the eye already goes, repeated in the subtitle and the key for anyone reading the text.

**What building it turned up:** the label first read "25 weeks", but the band held 26 points. The week of Apr 26 (Sunday Apr 26 to Saturday May 2) crosses from the baseline months into the period. Only weeks wholly inside Nov 1 – Apr 30 were used for the limits, so it was drawn in the band and labelled "(baseline)" in the table, but wasn't in the baseline or the period. I asked whether to include it, and whether that would change the baseline.

| Change | Why | Type |
|---|---|---|
| **The baseline's length is on the chart:** "Baseline · 26 weeks" at the top left of the gray band, with "(26 weeks)" in the subtitle and "Baseline (26 weeks)" in the key. Daily charts count days with data ("152 days"); if low-volume points are left out, it reads "26 weeks, 24 used". The label shortens to "Baseline" on a narrow band, and there's no band or label when the baseline is the period itself | The reader sees how much history the limits come from without counting points | Clarity |
| **A week that starts before the period counts in the baseline,** even if it ends inside the period, so every point in the band is used. The subtitle names the weeks actually used: "baseline Nov 2, 2025 – May 2, 2026 (26 weeks)". The page help says so. On phone service level, the center line moved from 73.0% to 73.4%, and the latest week's 3σ limits from 56.1%–89.9% to 56.9%–90.0%; still 2 weeks outside the limits and 23 run-rule signals | What's drawn as baseline is what the limits use. The change is small, because one week out of 26 moved | Correctness |

The footer version is now v1.10. The landing page picture shows this chart, so it was regenerated.

**How it was checked:** in the browser: phone service level weekly (label, subtitle, key, center and limits before and after, signal counts, table rows); daily (unchanged, 152 days); a 3-month baseline that has to be extended back ("Jun 15 – Nov 1, 2025 (20 weeks)", with the extension note); the period itself as baseline (no band or label); phone width; no console errors.

</details>

<a name="stability-v1-9"></a>

<details>
<summary><b>v1.9 &middot; Why the limits step in and out</b> &nbsp;(3 changes)</summary>

**What I noticed:** on phone service level, the dashed upper and lower limits stepped up and down from week to week instead of running straight. I had to ask why. The reason is that a percentage from fewer calls swings more by chance, so a Laney p′ chart widens each week's limits when there are fewer calls. The widest weeks were holiday weeks: the week of Jun 28, 2026 (July 4) had 12,907 calls against 16,722 the week before, and its 3σ limits ran from 53.4% to 92.6%. The only explanation was one line in the page help at the bottom of the page, and the hover gave the volume as "n = 20,432".

| Change | Why | Type |
|---|---|---|
| **A line under the limits line explains the steps,** on every percentage chart: "Why the limits step in and out: each week's limits come from that week's number of calls. Fewer calls make the percentage swing more by chance, so the limits widen, as in holiday weeks. Hover over a point to see its calls." The daily version mentions weekends and holidays. Each metric names its own volume: chats, surveys, IVR sessions and so on. Charts whose limits are straight (times, counts, NPS, adherence, occupancy) don't show it | The reader sees the reason at the chart, in words, without opening the page help | Clarity |
| **The hover names the volume in words:** "20,432 calls" instead of "n = 20,432" | "n" is a statistics term; the Style Guide keeps those off the dashboards | Clarity |
| **The table has a volume column** ("Calls", "Surveys", "Answered calls"…) between the metric and the center line, on every metric that has one. The page help now says the limits step with each week's or day's volume | The numbers behind each week's limits can be read without hovering | Clarity |

The footer version is now v1.9. The landing page picture starts at this chart's card, so it was regenerated.

**How it was checked:** in the browser: phone service level weekly (line shown, hover "20,432 calls", Calls column, the July 4 week at 12,907); CSAT daily (the daily wording with "surveys", Surveys column); handle time (line hidden, Answered calls column); contacts (line hidden, no volume column); no console errors.

</details>

<a name="stability-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Limits that explain themselves</b> &nbsp;(2 changes)</summary>

**What I noticed:** the chart title read "Phone service level, weekly, 3σ limits". I had to ask whether 3σ meant 3 standard deviations, whether 3 was the industry standard, and whether a reader could change it to suit their tolerance. The Limits slider was already in the filter bar (1σ to 3σ in half steps), but nothing on the chart pointed to it, and the explanation was in the page help at the bottom of the page.

| Change | Why | Type |
|---|---|---|
| **A line under the subtitle explains the setting in words,** and changes with the slider. At 3σ: "3σ limits (the industry standard): 3 standard deviations either side of the center line. On a stable process, only about 3 points in 1,000 fall outside by chance." At 2σ, about 1 point in 20, "often used as an early warning"; at 1σ, about 1 in 3, "so most signals at this setting are false alarms". The page help now says 3σ, the default, is the industry standard | A reader sees what the symbol means and what the trade-off is, at the chart, whatever setting they pick | Clarity |
| **A "Change the limits ↑" button** after the line moves focus to the Limits slider and briefly highlights it. The slider now reads "3 standard deviations" to screen readers instead of "3". On phones, where the filters are hidden, the button is hidden too | The control is easy to find from where the question comes up | Clarity |

The σ symbol stays in the title, the limit labels and the key, which are short and now explained. The footer version is now v1.8. The landing page picture starts at this chart's card, so it was regenerated.

**How it was checked:** in the browser: the line at each setting; the button moves focus to the slider, which then changes with the arrow keys and updates the title, line and link; one line under the subtitle at 1600 pixels, with the buttons still on the right; phone width in dark mode, with the button hidden; no console errors.

</details>

---

<a name="area-cx"></a>

### Customer Experience

**12 iterations · 31 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/cx.html)

How customers feel, and what drives it: satisfaction, NPS, first contact resolution and four more measures over 13 months, each group's pull on the overall result, what goes with higher scores, comment themes, and complaints by category, cause and severity.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.10**](#user-content-cx-v1-10) | I found three columns of the "by contact reason" table hard to read for business users: "Reading", "Pull on overall" and "n" | The gap and whether it's clear share one column; "Effect on overall CSAT" is in points, with a hover sentence and a key; a takeaway line names the biggest drag; "n" is "Surveys" or "Contacts" | 4 |
| [**v1.11**](#user-content-cx-v1-11) | Every row in the "vs prior month" column said "within chance". I asked why, and whether it meant anything | Changes that aren't clear are gray with no label; clear ones keep "Improved" or "Slipped"; the note says how big a change a typical group needs | 2 |
| [**v1.12**](#user-content-cx-v1-12) | I found the note's sentence on "No clear difference" confusing: "…that it could be" left the reader to work out what "it" was | The sentence says it outright: the gap could just be everyday ups and downs, because it is small or based on few surveys | 1 |
| [**v1.13**](#user-content-cx-v1-13) | I liked the story in "What goes with higher scores", but "Share that did not" and "Overall if all matched" were hard to follow, and I asked for a clarity check of the whole table | Rows name the problem; columns read how often → score when it happened and when it didn't → gap → effect on overall, as in the table above; a takeaway line; a note that the effects overlap; a full CSV | 5 |
| [**v1.14**](#user-content-cx-v1-14) | I found the new note under "What goes with lower scores" confusing and asked for plain business language | Four short sentences: where problems are counted, what the effect means, don't add the rows up, and problems that go with lower scores don't always cause them | 1 |
| [**v1.15**](#user-content-cx-v1-15) | The "mix of answers" chart looked the same every month, and the table under it was hard to follow. I asked what story the card should tell | "Who isn't satisfied?": a takeaway line, a chart of only the customers who weren't satisfied on a scale that shows change, and a Sep → Oct → change table | 4 |
| [**v1.16**](#user-content-cx-v1-16) | I found the new takeaway line on "Who isn't satisfied?" confusing | It leads with "About 1 in 6 customers", says "most of them" and "of all customers" so the numbers are clear, and drops the repeated "(no clear change)" | 1 |
| [**v1.17**](#user-content-cx-v1-17) | "What customers said" had no headline or story, its CSAT column was always 100% or 0%, and I didn't know what CES stood for | Themes grouped under satisfied, neutral and dissatisfied, with a takeaway line; the CSAT column removed; "Effort score (CES)" explained; unclear changes gray | 4 |
| [**v1.18**](#user-content-cx-v1-18) | I hadn't known what CES stood for. The tiles gave full names and the tables gave short ones, with nothing tying them together | The tiles show each short name ("CSAT · Target ≥ 80.0%"); table headings with a short name show the full name under it; the "What goes with" title spells it out | 3 |
| [**v1.19**](#user-content-cx-v1-19) | When I scrolled "What customers said", the answer-group row slid under the column headers and the two overlapped | Group rows now scroll with the table, and the headers stay clean | 1 |
| [**v1.20**](#user-content-cx-v1-20) | "Complaints by category" said "within chance" on every row and had no headline. I asked what the story was | A takeaway line: where complaints come from, which are most serious, which are slowest to close, and whether any changed clearly. Unclear changes are gray, with no "within chance" line; the note says what high severity means | 4 |
| [**v1.21**](#user-content-cx-v1-21) | I asked what "Regulatory" meant on the complaints card. The note said "flagged as a regulatory matter", which didn't explain it | The note says "Regulatory is the share the bank must report to a regulator." | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 to 1.9 came from the shared rounds under [Operational dashboards](#user-content-area-ops), among them Month clicks, Temporary month clicks, Picked dates, No statistics terms and Picked from a list, so this dashboard's own changes start at v1.10.

#### Details

<a name="cx-v1-21"></a>

<details>
<summary><b>v1.21 &middot; What "Regulatory" means</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.20 explained severity, I asked what the Regulatory column meant. The note said "the share flagged as a regulatory matter", which repeats the word instead of explaining it.

| Change | Why | Type |
|---|---|---|
| **The note now reads "Regulatory is the share the bank must report to a regulator."** This is the data dictionary's definition ("True if reportable to a regulator") in plain words | Readers can tell it apart from the Regulator Referral row under "Received through", which counts complaints that came in through a regulator | Clarity |

The footer version is now v1.21. The landing page picture doesn't show this card, so it didn't change.

**How it was checked:** in the browser, the complaints note reads the new sentence; no console errors.

</details>

<a name="cx-v1-20"></a>

<details>
<summary><b>v1.20 &middot; Complaints, with a story</b> &nbsp;(4 changes)</summary>

**What I noticed:** every row of "vs prior month" on "Complaints by category" said "within chance", the same problem v1.11 fixed in the by-group table. The card also had ten columns and no headline, so I asked what its story was.

**What the data says (Oct 2026):** three categories make up 84% of complaints, and Fees & Charges alone is about 2 in 5. Fraud & Disputes complaints are the most serious: 22% are high severity, about twice the 10% average. Cards & Payments complaints are the slowest to close: 56% closed within 7 days, against 65% overall. No category changed clearly from Sep 2026.

| Change | Why | Type |
|---|---|---|
| **A takeaway line above the table** that tells that story for whichever view is picked. By category, root cause or channel: the three largest and their share, the biggest one as a plain fraction, the most serious (if its high-severity share is at least 1.5 times the average), the slowest to close (if it is at least 7 points behind overall), and any clear change. By severity: how many complaints were high severity, and how much longer they take to close. Groups with fewer than 30 complaints are left out of "most serious" and "slowest" | The reader gets the point before reading ten columns | Clarity |
| **Unclear changes are gray**, with no "within chance" line under them, as in the by-group table since v1.11. Clear changes keep "Improved" or "Slipped". The column heading says what is compared: "change in per 1,000" | Only real changes stand out | Clarity |
| **The note says what gray means:** "Gray changes are too small to tell apart from everyday ups and downs." | The same words as the other cards | Clarity |
| **The note says what severity means:** "Severity is how serious the complaint is: High means the customer lost money, couldn't get to their account, or the bank faces legal risk." I asked what high severity meant; the data only labels each complaint Low, Medium or High, so this is the usual meaning at a bank | The takeaway and a column lean on "high severity", and nothing on the page said what it was | Clarity |

Compared with the same month last year, the line names the clear changes, for example "Chat rose clearly from Oct 2025 (+3.11 per 1,000 contacts)". The footer version is now v1.20. The landing page picture shows the tiles and the trend chart, so it didn't change.

**How it was checked:** in the browser, all four views (category, root cause, severity, channel), compared with both the prior month and the same month last year. This caught a severity sentence that named low severity instead of high, and a borderline "slowest to close" (Callback, 60% against 65%); both were fixed. No console errors.

</details>

<a name="cx-v1-19"></a>

<details>
<summary><b>v1.19 &middot; A clean header when scrolling</b> &nbsp;(1 change)</summary>

**What I noticed:** scrolling the themes table in "What customers said" made "Satisfied (4–5)" print over "Theme" and the other column headers.

| Change | Why | Type |
|---|---|---|
| **The answer-group rows (Satisfied, Neutral, Dissatisfied) scroll with the table** and have a solid background. Every table heading on this page stays at the top of its box when you scroll. The group rows are built as headings too, so they stuck at the top as well, and their see-through shading let the column headers show through | Only the column headers stay put, so the table reads cleanly at any scroll position | Fixes & polish |

The footer version is now v1.19. The landing page picture shows the tiles and the trend chart, so it didn't change.

**How it was checked:** in the browser, scrolled the themes table part way and confirmed the column headers stay clean and the group rows scroll under them; no console errors.

</details>

<a name="cx-v1-18"></a>

<details>
<summary><b>v1.18 &middot; Short names tied to full ones</b> &nbsp;(3 changes)</summary>

**What I noticed:** after v1.17 I asked for the same fix across the page. The tiles said "Customer effort score" and the tables said "CES", but nothing on the page connected the two. The same was true of CSAT, NPS and FCR.

| Change | Why | Type |
|---|---|---|
| **Each tile with a short name shows it on its target line:** "CSAT · Target ≥ 80.0%", "NPS · Target ≥ +30", "CES · No target", "FCR · Target ≥ 75.0%". Putting it after the tile's name made "Customer satisfaction (CSAT)" wrap to three lines and pushed that tile's number out of line, so it went on the target line instead | The tiles are where readers learn the measures, so that's where the short name is introduced | Clarity |
| **Table headings with a short name show the full name under it:** "CSAT / Customer satisfaction" in the by-group table, and "CSAT when it happened / Customer satisfaction" in "What goes with lower scores". Also "Complaints / 1K / Complaints per 1,000 contacts" and the other measures whose short name differs | A reader who lands on a table still sees what the column is | Clarity |
| **The "What goes with" title spells it out:** "What goes with lower scores: Customer satisfaction (CSAT)" | The card's title no longer depends on knowing the short name | Clarity |

"Effort score (CES)" on the themes card was already spelled out in v1.17. The footer version is now v1.18. The landing page picture shows the tiles, so it was regenerated (images ?v=2.26).

**How it was checked:** in the browser, every tile and both tables at desktop width, the tiles' numbers lined up, and the new landing picture on the Home page; no console errors.

</details>

<a name="cx-v1-17"></a>

<details>
<summary><b>v1.17 &middot; What customers said, and why</b> &nbsp;(4 changes)</summary>

**What I noticed:** "What customers said" listed 12 comment themes with Surveys, Share, vs prior month, CSAT and CES. It had no headline, the CSAT column read 100.0% or 0.0% on every row, and I didn't know what CES stood for (I guessed Customer Experience Score).

**What I found:** CES is the Customer Effort Score: how easy it was to get help, from 1 to 7, higher is easier. Each theme comes from one answer group: the four praise themes only from satisfied customers (4–5), "Took longer than expected" and "Okay experience" only from neutral ones (3), and the six complaints only from dissatisfied ones (1–2). That's why CSAT was always 100% or 0%. Grouped that way, the card tells the story behind the one above it: satisfied customers praise four things about equally, neutral customers, the ones easiest to win over, mostly say it took longer than expected (52%), and the few dissatisfied mostly say their issue wasn't resolved (48%). I mocked it up (docs/_mockup-cx-themes.html) and chose it.

| Change | Why | Type |
|---|---|---|
| **Themes are grouped under their answer:** "Satisfied (4–5) · 13,325 surveys, 83.4% of all", then Neutral (3) and Dissatisfied (1–2). A theme goes under the group most of its surveys answered in. "Share" is the share of that group (52% of neutral customers). The sort menu (Surveys, Effort score, Change in share) works inside each group | Shows why customers answered as they did, group by group | Clarity |
| **The title is "What customers said, in their own words", with a takeaway line:** "Satisfied customers spread their praise evenly across 4 themes. Neutral customers most often said 'Took longer than expected' (52% of them). The few dissatisfied customers most often said 'Issue not resolved' (48% of them)." It's worked out from the data each month | The story without reading the rows | Clarity |
| **The CSAT column is gone, and "CES" is "Effort score (CES)", "1–7, higher is easier".** A note under the table spells out Customer Effort Score | The group heading already says whether customers were satisfied; the effort score says what it measures and which way is better | Clarity |
| **Changes in share that aren't clear are gray**, using the same test as the other tables. In Feb 2026, six stand out, such as "Took longer than expected" +2.4 pts. The CSV adds the answer group, the share of the group and whether each change is clear | Consistent with the rest of the page; only real changes catch the eye | Consistency |

The footer version is now v1.17. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, Oct and Feb 2026, at desktop and phone widths, in light and dark mode; no console errors. The group headings first showed in plain type and were fixed before release.

</details>

<a name="cx-v1-16"></a>

<details>
<summary><b>v1.16 &middot; A takeaway line that reads at first glance</b> &nbsp;(1 change)</summary>

**What I noticed:** the v1.15 line read: "In Aug 2026, 16.8% of customers weren't satisfied, about 1 in 6. Almost all were neutral (15.6%); only 1.2% were dissatisfied. That's about the same as Jul 2026 (no clear change)." "Almost all were neutral" had no subject (almost all of whom?), so 15.6% looked like a share of the unhappy group rather than of all customers. The bold fell on "were neutral", and "about the same… (no clear change)" said the same thing twice.

| Change | Why | Type |
|---|---|---|
| **The line now reads:** "About 1 in 6 customers wasn't satisfied in Aug 2026 (16.8%). Most of them were neutral (15.6% of all customers); only 1.2% were dissatisfied. That's about the same as Jul 2026." Only "1 in 6" is bold. A clear change still says so: "That's up 5.3 pts from Jan 2026, a clear change." NPS: "About 1 in 2 customers wasn't a promoter… 32.3% were passives and 16.5% were detractors." | It leads with the plain fraction, says whom each number is a share of, and says each thing once | Clarity |

The footer version is now v1.16. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT for Aug and Feb 2026, NPS and effort score; no console errors.

</details>

<a name="cx-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Who isn't satisfied?</b> &nbsp;(4 changes)</summary>

**What I noticed:** "Customer satisfaction: mix of answers" looked the same every month, and the "What changed" table under it led with the change, then split two share columns and two survey columns. I asked what story the card was meant to tell.

**What I found:** the blue "Satisfied (4–5)" part of each bar is the CSAT score, so most of the chart repeated the trend above it and squeezed the rest into a sliver on a 0–100% scale. The story was in the sliver: about 1 in 6 customers isn't satisfied, and almost all of them are neutral (15.3% answered 3 in Oct 2026; 1.3% answered 1 or 2). That share rose from 16.5% in Jan to 21.8% in Feb 2026, the month of the mobile app re-platform, and took until May to settle. I mocked it up (docs/_mockup-cx-mix.html) and chose it.

| Change | Why | Type |
|---|---|---|
| **The card asks a question:** "Customer satisfaction: who isn't satisfied?" ("who isn't a promoter?" for NPS, "who didn't find it easy?" for effort). The subtitle says the rest were satisfied, which is the CSAT score | The card says what it's for, and how it relates to the score above | Clarity |
| **A takeaway line:** "In Oct 2026, 16.6% of customers weren't satisfied, about 1 in 6. Almost all were neutral (15.3%); only 1.3% were dissatisfied. That's about the same as Sep 2026 (no clear change)." In Feb 2026 it reads "That's up 5.3 pts from Jan 2026, a clear change." | The story in one sentence, with the month's numbers | Clarity |
| **The chart shows only the customers who weren't satisfied** (neutral and dissatisfied stacked), each month's total on top, on a scale from zero to a little above the highest month (0–30% for CSAT). The hover adds the satisfied share and the survey count | The Feb–Mar rise is easy to see; bars still start at zero | Accuracy |
| **The table is "Compared with Sep 2026":** Not satisfied (1–3), Neutral, Dissatisfied, and Satisfied: the CSAT score, each Sep → Oct → Change, in time order. Changes that aren't clear are gray; clear ones say Improved or Slipped. Survey counts moved to the hover and the CSV. A note explains neutral answers ("usually the easiest to win over") and gray changes | Reads left to right like the rest of the page, and only real changes stand out | Clarity |

"View as table" lists the not-satisfied share first, then each answer. The footer version is now v1.15. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT for Oct and Feb 2026, NPS and effort score, at desktop and phone widths, in light and dark mode; no console errors.

</details>

<a name="cx-v1-14"></a>

<details>
<summary><b>v1.14 &middot; The note in plain business language</b> &nbsp;(1 change)</summary>

**What I noticed:** the v1.13 note was accurate but hard going: "Effect on overall is how much lower (or higher) overall CSAT is because these surveys scored differently: how often it happened times the gap. The effects overlap…" It explained the arithmetic and used analyst words ("overlap", "what causes what").

| Change | Why | Type |
|---|---|---|
| **The note now reads:** "Problems are counted on the surveyed contact or in the 7 days after it. Effect on overall is how much each problem lowers overall CSAT. Don't add the rows up: one contact can have several problems, such as not being resolved and then a repeat contact. And a problem that goes with lower scores doesn't always cause them: difficult issues get transferred more and score lower anyway, so fixing a problem may win back less than its effect." | Each sentence makes one point, in words a manager would use, and the warnings say what to do ("don't add the rows up") | Clarity |

The footer version is now v1.14. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, the note on CSAT and effort score; no console errors.

</details>

<a name="cx-v1-13"></a>

<details>
<summary><b>v1.13 &middot; What goes with lower scores, in plain words</b> &nbsp;(5 changes)</summary>

**What I noticed:** two columns, "Share that did not" and "Overall if all matched", were hard to understand, so I asked for a check of the whole table. It found seven problems:
- Row names mixed good outcomes ("Resolved on first contact") with missing bad ones ("Not transferred"), so "When it did not" on "Not transferred" meant *was* transferred.
- "Share that did not" didn't say what didn't happen.
- "Overall if all matched" was the same idea as "Effect on overall" in the table above (how often × the gap: 23.9% × 34.6 = 8.3 pts), under another name.
- The five "+" figures added to 14 pts, which would put CSAT at 97%. They overlap, and nothing said so.
- How often and what it costs were at the far right.
- "Difference" still said "within chance".
- The CSV left out the share and overall columns.

I mocked up a fix (docs/_mockup-cx-goeswith.html) and chose it.

| Change | Why | Type |
|---|---|---|
| **Rows name what went wrong:** Not resolved on first contact · Contacted us again within 7 days · Answered after the service level · Transferred · Escalated. The title is "What goes with lower scores: CSAT" ("a harder experience" for effort) | "When it happened" always means the problem: no double negatives | Clarity |
| **Columns read as the story:** How often (share of surveys) → CSAT when it happened → When it didn't → Gap (−34.6 pts) → Effect on overall CSAT. Sorted by how often, most first, as the [sorting rule](Dashboard-Style-Guide) asks, and the subtitle says so | The two facts a reader needs first are no longer at the far right, and the order is easy to see | Clarity |
| **"Overall if all matched" is "Effect on overall CSAT"** (−8.3 pts), with the same bar, key and hover as the table above: "Surveys where this happened take 8.3 pts off overall CSAT. If they had scored like the rest, overall would be 91.7%." Gaps that aren't clear say "No clear difference" | One name and one look for one idea across the page | Consistency |
| **A takeaway line above the table:** "Not resolved on first contact goes with the biggest drop: it happened on 23.9% of surveys, which scored 34.6 pts lower, taking 8.3 pts off overall CSAT." It names the largest clear effect | The main point without reading the columns | Clarity |
| **The note says the effects overlap and can't be added up**, and that fixing a problem may not win back all of its effect, because they show what goes together, not causes. The CSV now has every column: share, both scores and counts, gap, effect and whether the gap is clear | Stops readers adding the effects or reading them as a promise; the download matches the table | Accuracy |

Also fixed: the subtitle on non-survey measures said "because fcr isn't a survey score"; it now keeps short names in capitals ("FCR"). The footer version is now v1.13. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT, NPS, effort score, and FCR and repeat contacts (which show CSAT), with the hover, at desktop and phone widths, in light and dark mode; no console errors.

</details>

<a name="cx-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A plainer note on "No clear difference"</b> &nbsp;(1 change)</summary>

**What I noticed:** the note under the by-group table said: "'No clear difference' means the gap is small enough, or based on few enough surveys, that it could be." The sentence ended on "it could be", which only made sense by reading back to the sentence before.

| Change | Why | Type |
|---|---|---|
| **The sentence now reads:** "'No clear difference' means the gap could just be everyday ups and downs, because it is small or based on few surveys." ("contacts" for the measures counted by contact) | It says what it means first, then why, without leaning on the sentence before | Clarity |

The footer version is now v1.12. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, the note on CSAT by contact reason; no console errors.

</details>

<a name="cx-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Only clear changes stand out</b> &nbsp;(2 changes)</summary>

**What I noticed:** in October every contact reason's change against the prior month said "within chance", even −8.7 pts on P2P Payments Help. I asked why, and whether the label was worth showing.

**What I found:** the test was right; one reason in one month just has too few surveys. P2P Payments Help has about 200 a month, so a change needs to be about 13 pts to clear 3 standard errors. Across all 34 months and every contact reason, 11 of 1,254 month-to-month changes were clear, and a typical reason needed about 9 pts. Overall CSAT, with about 16,000 surveys, shows clear changes often (−5.4 pts in Feb 2026). A looser test (2 standard errors) would flag 93, about 2 reasons a month by chance alone among roughly 38, so I kept the test and changed how the column shows it. The bold numbers made noise look important, and a "within chance" line on every row said nothing.

| Change | Why | Type |
|---|---|---|
| **Changes that aren't clear are gray and plain, with no label.** Clear ones keep their color and "Improved" or "Slipped". Feb 2026 now shows two slips (Mobile App Error −7.4 pts, Password Reset / Locked Out −8.2 pts) among 36 gray rows. A clear change on response rate, which has no better direction, is tagged "Clear change" | The column points to the few changes worth acting on | Clarity |
| **The note under the table says how big a change needs to be:** "Changes against the prior month in gray are too small to tell apart from everyday ups and downs: a typical contact reason here needs to change by about 8 pts to be clear." It's worked out from the groups in the table, in the measure's unit (pts, effort score, or per 1,000 contacts) | Readers know why most rows are gray, and what would count | Clarity |

The footer version is now v1.11. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT for Oct, Feb and Mar 2026, effort score for Feb 2026 (12 clear slips), response rate and complaints; no console errors.

</details>

<a name="cx-v1-10"></a>

<details>
<summary><b>v1.10 &middot; A results table business users can read</b> &nbsp;(4 changes)</summary>

**What I noticed:** on "Customer satisfaction by contact reason", three columns only made sense after reading the footnote. "Reading" said "less favorable than the rest" or "within chance", which repeated the gap beside it in statistics language. "Pull on overall" was a number with no unit (−0.24 of what?) and no plain meaning. "n" was shorthand.

**What I weighed:** I mocked up two options. Both merge the gap and its reading, and rename "n". They differ in the pull column. Option A shows the effect in points ("−0.24 pts"). Option B shows what overall CSAT would be if the group matched the average ("83.6%"). B is easier to grasp on its own, but for groups above average it shows a lower overall, which can look like bad news, and its bar is harder to place. I chose A, with B's sentence in the hover.

| Change | Why | Type |
|---|---|---|
| **"vs all" and "Reading" are one column, "vs average"** (the overall result under the heading). The gap is the number; under it, **Clearly lower** or **Clearly higher** (green when favorable, red when not, bold and uncolored for response rate, which has no better direction) or *No clear difference*. Low volume shows there too | One column less, and the chance test sits under the number it tests, in plain words. I first wrote "could be chance", but it still sounded technical; "No clear difference" is the plain opposite of "Clearly lower" | Clarity |
| **"Pull on overall" is "Effect on overall CSAT"**, with its unit ("−0.24 pts"; per 1,000 contacts for complaints) and a line under the heading, "points it adds or takes". Hovering or tabbing to a value says it in a sentence: "If Dispute a Charge matched the average, overall CSAT would be 0.24 pts higher (83.7% instead of 83.4%)." A key names the bar colors: "Holds overall back" and "Helps overall". The footnote explains why a large group a little off the average can matter more than a small one far off, and that "No clear difference" means the gap is small enough, or based on few enough surveys, that it could be everyday ups and downs. The sort is now "Effect on overall, largest downside first" | The number says what it is and what it means for the result a manager reports | Clarity |
| **A takeaway line above the table** names the group that holds the overall back the most, and what matching the average is worth: "Fee Complaint takes the most off overall CSAT: 0.71 pts. If it matched the 83.4% average, overall would be 84.1%." It's hidden for response rate, and whenever no group holds the result back | A reader gets the point without reading the columns | Clarity |
| **"n" is "Surveys"** for satisfaction, NPS and effort, **"Contacts"** for resolution, repeats, complaints and response rate, in the column, the "most first" sort and the CSV | Says what's counted | Clarity |

The CSV columns are now `effect_on_overall`, `clearly_different` and `surveys` or `contacts`. "Within chance" under the "vs prior month" changes, and elsewhere on the site, is unchanged for now; the footnote ties the two together. The footer version is now v1.10. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, all seven measures by contact reason: CSAT, NPS (whole points), effort (three decimals, no unit), FCR, repeat contacts and complaints (lower is better, so "adds the most to"), and response rate (no takeaway, no key). Hover by mouse; desktop and phone widths; light and dark mode; no console errors. A name clash with an existing variable stopped the page on the first load and was fixed before release.

</details>

---

<a name="area-personas"></a>

### Customer & Persona Insights

**15 iterations · 45 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/personas.html)

Who contacts us most, how, and who has the worst experience: eight measures by persona, segment, age band and digital enrollment, each group against the rest, with the reasons behind each gap.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.7**](#user-content-personas-v1-7) | Many column names were familiar, but a newer reader might not know what Reach or FCR meant, what each persona stood for, or what the segments were | Hover or tap notes on every column heading and on each persona, segment and digital-enrollment name: what it means, who is in it, and for segments what the name usually means at a bank | 5 |
| [**v1.8**](#user-content-personas-v1-8) | I found the last sentence of the segment notes, "Happen Bank's data doesn't record its own definition", unnecessary | The sentence is gone; "In banking, … usually means" already says it's the usual meaning | 1 |
| [**v1.9**](#user-content-personas-v1-9) | I didn't think it was clear what the group table compared each value with | One comparison in plain words: "compared with all customers" in the title, a short description, the All customers row moved to the top and shaded, and a hover note on each small number | 4 |
| [**v1.10**](#user-content-personas-v1-10) | On the small trend charts, a segment sat above the "All shown" line. I couldn't see how a group could be higher than all of them | The gray line is "All customers together", the subtitle says it's the same line in every chart and that groups above it raise the overall figure, and "All shown" is "All customers" everywhere on the page | 3 |
| [**v1.11**](#user-content-personas-v1-11) | I still didn't think the two sentences above and below the group table told an everyday business user how to read it. I asked for options and chose a short key | A "How to read this table" key in four bullets; the gap columns renamed "due to what they contact us about" and "due to how it went"; the note below explains both in plain words | 4 |
| [**v1.12**](#user-content-personas-v1-12) | After I clicked Reset, the Customer satisfaction tile was still outlined as selected. I wanted the default view clear of all selections | No tile is selected at first or after Reset; the cards below show customer satisfaction until a tile is clicked, and clicking the selected tile again clears it | 2 |
| [**v1.13**](#user-content-personas-v1-13) | Nothing said the cards at the top could be clicked to change the tables and charts below, and nothing in the sticky bar showed when a measure was picked | A line above the cards says what clicking one does; a picked measure gets a "Measure picked" chip in the sticky bar, beside any picked persona or segment | 2 |
| [**v1.14**](#user-content-personas-v1-14) | I picked "Customers who contacted", but the trend charts showed contacts per 100 customers. The card and the chart didn't match | The trend charts show the picked measure for every card: reach by quarter, the rest by month | 1 |
| [**v1.15**](#user-content-personas-v1-15) | Two cards were named differently from their table columns: "Customers who contacted" (Reach) and "Contacts per 100 customers a month" (Contact rate) | "Customers who contacted (reach)" and "Contact rate", with the full meaning of contact rate in its ⓘ popover and column note | 2 |
| [**v1.16**](#user-content-personas-v1-16) | On "How each group contacts", I didn't know how Phone and Callback differed, and the preferred-channel line under the chart was hard to read | Hover notes on each channel in the key; each persona's preferred channel beside its bar ("Prefers chat"); a note that the preference is a definition and the bars show what they actually used | 4 |
| [**v1.17**](#user-content-personas-v1-17) | The "Prefers" labels disappeared when the chart was shown by segment | Every grouping gets a "Prefers" label: for segments, age bands and digital groups, it's the channel most of their customers' personas are defined as preferring | 2 |
| [**v1.18**](#user-content-personas-v1-18) | The labels beside the bars didn't match the bars: 35–44 said "Prefers phone" though chat was its biggest share, and Mass said phone though half its contacts were chat | The label is now "Most used: chat", taken from the bar itself, so it always matches and changes with every filter and quarter; a persona's defined preference moved to its hover notes | 3 |
| [**v1.19**](#user-content-personas-v1-19) | "What customers contact about" was a plain grid of numbers that didn't tell a story, and its rate column wasn't called contact rate | Ranked bars of the top 10 reasons by contact rate, a one-sentence headline, "Fix first" tags, red CSAT and FCR cells below the all-customer average, and an all-customers bar with "× usual" when a group is picked; chosen from three mockups (Option A, with Option C's red cells) | 6 |
| [**v1.20**](#user-content-personas-v1-20) | "How often customers contact" was another plain grid that didn't tell its story | Stacked bars of each group's customers by number of contacts, ranked by the share contacting 4 or more times, with all customers on top and a plain-sentence headline; chosen from three mockups (Option A) and five headline wordings (4) | 5 |
| [**v1.21**](#user-content-personas-v1-21) | The headline on "What customers contact about" read awkwardly: long reason names in two bold runs | Labelled bullets, one fact per line ("Most common:", "More than usual:" when filtered, "Fix first:"), with the most common reason's share as a percentage too; chosen from five wordings (2) | 1 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 to 1.6 came from the shared rounds under [Operational dashboards](#user-content-area-ops): Sort by, Zoomed trends, Persona line, Dates on axes, Status ranges, Low volume and Picked from a list, so this dashboard's own changes start at v1.7.

#### Details

<a name="personas-v1-21"></a>

<details>
<summary><b>v1.21 &middot; A clearer headline for contact reasons</b> &nbsp;(1 change)</summary>

**What I noticed:** the v1.19 headline ran the long reason names together in two bold phrases ("Balance & Transaction Inquiry drives the most contacts (1 in 11). Password Reset / Locked Out, Mobile App Error and Online Banking Navigation are common and go worst: …"), which read awkwardly. I chose from five wordings: two labelled bullets. I also asked for the most common reason's share as a percentage, as well as "1 in 11".

| Change | Why | Type |
|---|---|---|
| **The headline is now labelled bullets, one fact per line.** For all customers in Q3 2026: "**Most common:** Balance & Transaction Inquiry, 1 in 11 contacts (9.1%)." and "**Fix first:** Password Reset / Locked Out, Mobile App Error and Online Banking Navigation. They're common and below average on both satisfaction and first-contact resolution." With a group picked, a middle line says "**More than usual:**" with the reasons it contacts about much more than all customers, for example Credit Builder: Fraud Alert Verification (1.73×), Dispute a Charge (1.72×) and Overdraft & Fee Question (1.62×). When nothing qualifies, the line says "none" and why | The labels make the long names easy to pick out, "Fix first" matches the tags on the bars, and the percentage gives the exact share beside "1 in 11". Each line is a whole sentence, ready for translation | Clarity |

**How it was checked:** in the browser for all customers, Credit Builder, Private (no "more than usual" and no "fix first" reasons), and a selection with no contacts. No console errors.

The footer version is now v1.21.

</details>

<a name="personas-v1-20"></a>

<details>
<summary><b>v1.20 &middot; How often customers contact, told as a story</b> &nbsp;(5 changes)</summary>

**What I noticed:** like the contact reasons card before v1.19, this card was a grid: customers, then the share with no contacts, 1, 2–3 and 4 or more, and the share of contacts from the 4 or more. Its story is that a small group of frequent contacters makes a big share of contacts, and some groups have far more of them than others. You had to work that out from the numbers. I asked for mockups and chose Option A, stacked bars (the others were "few customers, many contacts" bars and a highlighted table). Its first headline was hard to read, so I chose from five wordings: "one plain sentence, story first".

| Change | Why | Type |
|---|---|---|
| **The card is now stacked bars:** each bar is 100% of a group's customers, split into no contacts, 1, 2–3 and 4 or more. The 4-or-more part is purple, at the right end. Its figure sits inside the bar, or just after it when the part is too thin. All customers (or "All shown") is the first row, shaded | Each group's split can be compared at a glance, and the frequent contacters stand out | Storytelling |
| **Groups are ranked by the share contacting 4 or more times,** largest first, and the subtitle says so | The ranking is the story: which groups have the most frequent contacters. This is an exception to the usual "largest count first" order, and the subtitle names it | Storytelling |
| **"Contacts made by the 4 or more" is at the right of each row,** in bold when above all customers | Shows how much of each group's contacts the frequent contacters make | Clarity |
| **A one-sentence headline, story first,** written from the figures for each grouping and filter. For all customers in Q3 2026: "A few customers make many of our contacts: the 5% who contacted us 4 or more times made 19% of all contacts. Credit Builders and Small Business Owners have the most of these customers." Each grouping has its own whole sentence (segments, age bands, digital enrollment), ready for translation | The reader gets the point before the numbers. I chose this wording over percentages only, bullets, big numbers and a title with one line | Storytelling |
| **"View as table" shows the full figures** in the same order, with all customers first. Group names keep their hover notes, and pointing to a bar shows its figures | Every number is still one click away | Consistency |

**How it was checked:** in the browser by persona, segment, age band and digital enrollment, with persona, segment and age filters, an earlier quarter (Q1 2025), and a selection with no customers. Also the table view, hover notes, and light and dark mode. No console errors. The figures match the mockup.

The footer version is now v1.20. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-19"></a>

<details>
<summary><b>v1.19 &middot; What customers contact about, told as a story</b> &nbsp;(6 changes)</summary>

**What I noticed:** the card was a grid of the top 15 reasons with contacts, share, a rate, CSAT and FCR. It answered "why do customers contact us, and how well do we handle each reason?", but left the reader to find the answer in the numbers. The comparison with all customers only appeared after filtering. The rate column was called "Per 100 customers a month" rather than contact rate. I asked for a more compelling way to tell the story and was shown three mockups: ranked bars with "Fix first" flags (A), a "where to act" chart (B) and a table with highlights (C). I chose A with C's red cells, and asked for bold, easier-to-see column headings.

| Change | Why | Type |
|---|---|---|
| **The card is now ranked bars of the top 10 reasons by contact rate,** biggest first, with CSAT and FCR beside each bar under bold column headings. Point to a reason for its contacts, share, CSAT, FCR and the meaning of contact rate | The biggest drivers stand out at a glance, and each reason's results sit on the same line | Storytelling |
| **A one-sentence headline above the bars says what matters,** written from the figures. For all customers in Q3 2026: "Balance & Transaction Inquiry drives the most contacts (1 in 11). Password Reset / Locked Out, Mobile App Error and Online Banking Navigation are common and go worst: below average on both satisfaction and first-contact resolution." | The reader gets the story before reading any numbers | Storytelling |
| **"Fix first" tags** mark reasons in the top 10 that are below the all-customer average on both CSAT and FCR | Shows where improvement would help the most customers | Storytelling |
| **CSAT and FCR cells are shaded red when below the all-customer average** for the quarter (83.7% and 77.0% in Q3 2026), in the chart and the table. Low-volume figures say "low volume" and aren't shaded | Weak results are easy to spot without comparing numbers | Clarity |
| **When a group is picked, each reason gets a second, lighter bar for all customers, and "× usual"** (bold at 1.5× or more). The small line under CSAT and FCR is the difference from all customers for the same reason. The headline names the reasons the group contacts about much more than usual, for example Credit Builders: fraud alert verification (1.73×), disputes (1.72×) and overdraft and fees (1.62×). The title names the group ("What Private customers contact about") | The comparison with all customers is the most useful part, and it now shows in the picture and the headline, not only in a table column | Storytelling |
| **"View as table" lists all 38 reasons,** with Sort by, contacts and share. The column is now **Contact rate**, with its meaning on hover, and the red cells are there too | Every reason is still available, and the column name matches the card above | Consistency |

**How it was checked:** in the browser for all customers, Credit Builder, Private, ages 18–24, not enrolled in digital banking, two filters at once, and a selection with no contacts (the headline says so, and the key and note are hidden). Also the table view and its sorting, hover notes, low-volume figures, and light and dark mode. No console errors. The figures match the mockup.

The footer version is now v1.19. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-18"></a>

<details>
<summary><b>v1.18 &middot; The label beside each bar matches the bar</b> &nbsp;(3 changes)</summary>

**What I noticed:** the "Prefers" labels from v1.16 and v1.17 didn't match the bars. By age band, 35–44 said "Prefers phone" though chat was its biggest share (48% against 40%). By segment, Mass said phone though half its contacts were chat. The labels came from how each group's personas are defined, not from what the group did. They also ignored the other filters. What I wanted was the channel each group uses most.

| Change | Why | Type |
|---|---|---|
| **The label beside each bar is now "Most used: chat" (or phone, email…),** the longest part of that bar. It comes from the same numbers as the bar, so it changes with the quarter, the grouping and every filter | The label and the bar always agree | Accuracy |
| **A persona's defined preference is in its hover notes,** not beside the bar. Its name and its bar both say "Defined as preferring phone". The table view has a "Most used" column for every grouping, plus "Defined as preferring" for personas | The definition is still there for anyone who wants it, but isn't mistaken for what the persona did. The v1.17 estimate for segments and other groups is removed | Clarity |
| **The note under the chart says what the label means:** "'Most used' is the channel each age band contacted us through most in Q3 2026, the longest part of its bar." By persona it adds that pointing to a name shows its defined preference. On narrow screens it says to point to or tap a bar | People know where the label comes from | Clarity |

**How it was checked:** in the browser, by checking each label against its bar's figures for 9 views: every grouping, with segment, age, digital and persona filters, and an earlier quarter (Q1 2025). Every label matched (48 bars). No console errors.

The footer version is now v1.18. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-17"></a>

<details>
<summary><b>v1.17 &middot; "Prefers" for every grouping</b> &nbsp;(2 changes)</summary>

**What I noticed:** after v1.16, "Prefers chat" and the other labels showed beside each persona's bar, but disappeared when the chart was shown by segment, age band or digital enrollment.

| Change | Why | Type |
|---|---|---|
| **Every group's bar has a "Prefers" label,** in the chart, its hover note and the table view. For a segment, age band or digital group, it's the preferred channel shared by most of its customers' personas, for the picked quarter. The hover note gives the share, for example Mass: "Prefers phone: 58% of its customers belong to personas defined as preferring phone" | The labels work the same way whichever grouping is picked. Only personas have a defined preference, so other groups take theirs from the personas their customers belong to. Mass customers mostly prefer phone but used chat most in Q3 2026 (50% against 41%) | Consistency |
| **The note under the chart explains it for each grouping:** "'Prefers' is the channel most customers in each segment are expected to prefer, based on the personas they belong to. It is not a measured result. The bars show the channels they actually used." On narrow screens, it says to point to or tap a bar | People can see where the label comes from without opening a hover note | Clarity |

**How it was checked:** in the browser by persona, segment, age band and digital enrollment (a label beside every bar), the hover notes and the note under the chart. No new console errors.

The footer version is now v1.17. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-16"></a>

<details>
<summary><b>v1.16 &middot; What each channel is, and each persona's preference</b> &nbsp;(4 changes)</summary>

**What I noticed:** the channel chart's key listed Phone, Callback, Chat, Email and Secure Message with no explanation, and I didn't know how Phone and Callback differed. Under the chart, one long line ran all eight preferred channels together ("Digital Native Starter chat · Busy Young Family chat · …"), which was hard to read and easy to take for the most-used channel.

| Change | Why | Type |
|---|---|---|
| **Each channel in the key has a hover note,** with the same dotted underline as elsewhere. Phone: "The customer called us and waited in the phone queue to speak to an agent." Callback: "The customer asked us to call them back instead of waiting on hold, and an agent called them." Chat, Email and Secure Message are explained too | Every channel is explained the same way, including the ones most readers know. The data dictionary says how each channel starts and is answered; Secure Message is described with its usual banking meaning (sent from inside online or mobile banking) | Clarity |
| **Each persona's preferred channel sits at the end of its bar:** "Prefers chat", "Prefers phone". The bar's hover note says it too | Each preference is beside the bar it belongs to, so it can be read across a row and compared with what the persona actually used | Usability |
| **The note under the chart is one plain sentence:** "'Prefers' is the channel each persona is defined as preferring, not a measured result. The bars show the channels they actually used." On screens too narrow for the labels, it says to point to or tap a persona's name instead | It replaces the long list, and says the preference is part of the persona's definition. For example, Credit Builders prefer phone but used chat a little more in Q3 2026 (47% against 44%) | Clarity |
| **The table view has a Prefers column,** and its channel headings have the same hover notes | The table says the same as the chart | Consistency |

**How it was checked:** in the browser, by persona at desktop and tablet widths (labels beside every bar, light and dark mode), by segment (no labels or note, because only personas have a preference), the table view, and every hover note. On phones this card is hidden, as before. While testing, an apostrophe in the narrow-screen note stopped the page loading; it was fixed and checked before logging. No console errors.

The footer version is now v1.16. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Card names that match the table</b> &nbsp;(2 changes)</summary>

**What I noticed:** the card called "Customers who contacted" is the group table's "Reach" column, and "Contacts per 100 customers a month" is its "Contact rate" column. Nothing tied them together.

| Change | Why | Type |
|---|---|---|
| **The card reads "Customers who contacted (reach)".** The same name is used in the "Measure picked" chip, the line above the cards, the trend title and the ⓘ popover | Readers can match the card to the Reach column in the table | Clarity |
| **"Contacts per 100 customers a month" is now "Contact rate"** on the card, chip, line above the cards and trend title. Its ⓘ popover and column note keep the full meaning: "Contacts per 100 customers a month: how many times identified customers contacted us, for every 100 customers on the books. No target; it shows who needs help most often." | The card matches the table column and is short, and the long name is one click or hover away | Clarity |

**How it was checked:** in the browser, with reach and then contact rate picked: card, chip, line above the cards, trend title, popover and column note. On a desktop-width screen "Customers who contacted (reach)" fits on one line; on narrower ones it wraps to two. No console errors.

The footer version is now v1.15. The landing page picture doesn't show the cards, so it didn't change.

</details>

<a name="personas-v1-14"></a>

<details>
<summary><b>v1.14 &middot; The chart always shows the picked card</b> &nbsp;(1 change)</summary>

**What I noticed:** with "Customers who contacted" picked, the trend card showed "Contacts per 100 customers a month by persona", with only a note at the end of the subtitle saying why. Reach is counted per quarter, so it had no monthly trend, and the card quietly showed a different measure.

| Change | Why | Type |
|---|---|---|
| **Reach has its own trend, by quarter:** "Customers who contacted by persona, 5 quarters", Q3 2025 to Q3 2026, about the same span as the 13 months the other measures show. The subtitle says "Reach is counted per quarter, so this chart is by quarter"; the table view and CSV are by quarter too | The picked card, the highlighted table column and the trend charts now always show the same measure | Correctness |

**How it was checked:** in the browser, all eight cards in turn: the highlighted column in the group table and the trend title matched the card each time, and the latest point for all customers matched the card's value (reach: 66.5%). Also reach with a persona picked and by segment (card, chart and table all 76.6%), and the table view. No console errors.

The footer version is now v1.14. The landing page picture shows the customer satisfaction trend, which didn't change.

</details>

<a name="personas-v1-13"></a>

<details>
<summary><b>v1.13 &middot; Picking a measure, made visible</b> &nbsp;(2 changes)</summary>

**What I noticed:** the eight cards at the top change the group table and the trend charts, but nothing said so. Once a card was picked, only its outline showed it, and the outline scrolls out of view. Other dashboards show anything picked as a chip in the sticky bar.

| Change | Why | Type |
|---|---|---|
| **A line above the cards says what clicking one does:** "Click a card to show that measure in the group table and trend charts below. Until you do, they show customer satisfaction." Once one is picked: "Showing net promoter score in the group table and trend charts below. Click another card to change it." | Readers learn the cards are controls, and which parts of the page they change. Channels, contact reasons and "How often" don't change, so the line names only the two that do | Usability |
| **A picked measure gets a chip in the sticky bar:** "Measure picked: Net promoter score ×", with "Click × to go back to customer satisfaction" (or "Click × to clear it" for customer satisfaction). It sits beside any persona, segment, age band or digital enrollment picked, so with two picks both chips show | It stays in view while scrolling, and works like the other "… picked" chips on every dashboard | Consistency |

**How it was checked:** in the browser: page open, click NPS, pick Credit Builder from the table (two chips), × on the measure chip, click Customer satisfaction, Reset; and a link with a persona, a segment and a measure (three chips). The line, chips and link matched each time; the spoken label says only the table and trend charts change. No console errors.

The footer version is now v1.13. The landing page picture doesn't show the cards, so it didn't change.

</details>

<a name="personas-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A clear default view</b> &nbsp;(2 changes)</summary>

**What I noticed:** after Reset, the Customer satisfaction tile still had a blue outline, so the page looked as if something was still picked. It was the default measure for the cards below, shown as a selection.

| Change | Why | Type |
|---|---|---|
| **No tile is selected when the page opens or after Reset.** The cards below still show customer satisfaction, and their titles and column names say so | The default view looks clear, so Reset visibly clears everything | Usability |
| **Clicking the selected tile again clears it,** returning to the default. A link with a picked measure keeps it | One click undoes a tile choice, as it does for a picked row | Usability |

**How it was checked:** in the browser: page open, click NPS, click NPS again, click FCR, Reset, click Customer satisfaction. Each time the outline, the trend title, the gap column names and the link matched. No console errors.

The footer version is now v1.12. The landing page picture doesn't show the tiles, so it didn't change.

</details>

<a name="personas-v1-11"></a>

<details>
<summary><b>v1.11 &middot; How to read the group table</b> &nbsp;(4 changes)</summary>

**What I noticed:** after v1.9, the group table's description was still one dense sentence about the comparison, and the note under it ("From what they ask is the gap you would expect from the group's channels and contact reasons alone, at everyone's results") explained the method, not how to read the table. I asked for options in everyday business language. Option A was a short key; option B a worked example using one row. I chose A.

| Change | Why | Type |
|---|---|---|
| **A "How to read this table" key in four bullets:** the top row is all customers and every persona is compared with it; the big number is the result and the small number how far above or below all customers it is; ▲ clearly better, ◆ clearly worse, no mark too small to call; click a persona to see the whole page for just those customers | A list can be scanned, and each bullet answers one question a reader has. The marks are shown in their table colors | Clarity |
| **The gap columns are renamed** "CSAT gap due to what they contact us about" and "CSAT gap due to how it went" (for whichever measure is picked), with wider columns so each name fits on two lines. Their hover notes say the same in a sentence | "From what they ask" and "The rest of the gap" didn't say what either part was | Clarity |
| **The note below explains the split in plain words:** "The last two columns split each persona's CSAT gap in two. What they contact us about: some reasons and channels have lower CSAT for every customer, so a group that uses them more has lower CSAT too. How it went: how this group's contacts turned out compared with other customers who contacted us about the same things. The two parts add up to the gap." For repeat contacts it says "higher" | The old note described the calculation | Clarity |
| **Measures with no split say how to see one:** "To see why each group is above or below all customers, pick CSAT, NPS, FCR or repeat contacts in the tiles at the top." | Replaces "have no mix split", an analyst term | Clarity |

**How it was checked:** in the browser, CSAT, repeat contacts and contact rate, by persona and by segment, on desktop and at phone width in dark mode. No console errors.

The footer version is now v1.11. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-10"></a>

<details>
<summary><b>v1.10 &middot; What the gray line is</b> &nbsp;(3 changes)</summary>

**What I noticed:** on "Repeat contact rate by segment, 13 months", Small Business ran above the "All shown" line. "All shown" read like a total, and a part can't be bigger than its total. The line is the rate for all customers together, a weighted average, so some groups sit above it and some below.

| Change | Why | Type |
|---|---|---|
| **The subtitle explains the lines:** "Blue is each segment; gray is all customers together, the same line in every chart. A segment above the gray line raises the overall figure, and one below lowers it." It's in short sentences, and the notes on reach and contact rate are sentences too | Says outright that the gray line is an overall figure groups can be above or below | Clarity |
| **The key says "Segment" (or Persona, Age band, Group) and "All customers together",** not "Group" and "All shown" | Names both lines in the reader's terms | Clarity |
| **"All shown" is "All customers" everywhere on the page** when no other filter is on: the trend table, chart hover notes, spoken labels and "How often customers contact". With another filter on, it stays "All shown" | Matches the "All customers" row added in v1.9, so one name means one thing | Consistency |

**How it was checked:** in the browser, repeat contacts by segment: subtitle, key, hover and spoken labels, and the "How often" table. No console errors.

The footer version is now v1.10. The landing page picture shows the trend charts' key, so it was regenerated.

</details>

<a name="personas-v1-9"></a>

<details>
<summary><b>v1.9 &middot; What each group is compared with</b> &nbsp;(4 changes)</summary>

**What I noticed:** in "Each group against the rest", I couldn't tell what the numbers were compared with. The table made two comparisons without saying which was which: the small number under each value was the difference from the "All shown" row at the bottom, but the ◆ and ▲ marks tested each group against everyone else, which is what the title's "the rest" meant. The two always point the same way, so readers only need one idea: compared with all customers.

| Change | Why | Type |
|---|---|---|
| **The title says what the comparison is:** "Each segment compared with all customers" (or persona, age band, or "Enrolled and not enrolled customers"). With other filters on, it ends "compared with all customers shown" | "Against the rest" named a comparison the small numbers didn't use | Clarity |
| **The description is short sentences:** "The small number under each value is the gap to All customers, the first row. ▲ clearly better, ◆ clearly worse; no mark means the gap could be everyday ups and downs. Sorted by customers, most first. Click a row to filter the page." | It replaces a long line joined by dots, and drops "the rest" and "beyond chance". The "clearly" wording matches Customer Experience | Clarity |
| **The comparison row is first, shaded, and called "All customers"** ("All shown" with other filters on). It was the last row | Readers see what everything is compared with before they read the groups, and it no longer scrolls out of view below them | Usability |
| **Each small number has a hover note,** for example "Mass, CSAT: 83.4%, against 83.7% for all customers (−0.3 pts). Clearly worse than everyone else (84.6%)." Unmarked gaps say "No clear difference." There is no underline, so the table looks the same | A small gap can still be clear for a large group: Mass is 73% of customers, so it pulls the overall figure toward itself. Giving everyone else's figure shows why | Clarity |

**How it was checked:** in the browser, by segment with no filters and with a persona picked (title, description and "All shown"), every hover note on the Mass row, light and dark mode, and phone width. The test behind the marks didn't change. No console errors.

The footer version is now v1.9. The landing page picture shows the trend charts, not this table, so it didn't change.

</details>

<a name="personas-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Shorter segment notes</b> &nbsp;(1 change)</summary>

**What I noticed:** each segment note in v1.7 ended with "Happen Bank's data doesn't record its own definition." I didn't think readers needed it.

| Change | Why | Type |
|---|---|---|
| **The sentence is removed from the Mass, Mass Affluent, Private and Small Business notes.** They now end with the usual meaning, for example "In banking, Mass Affluent usually means customers with roughly $100K to $1M to invest." | "In banking, … usually means" already says it's the usual meaning, so the note is shorter with nothing lost | Clarity |

**How it was checked:** in the browser, all four segment notes, and nowhere else on the page uses the sentence.

The footer version is now v1.8. The landing page picture doesn't show the notes, so it didn't change.

</details>

<a name="personas-v1-7"></a>

<details>
<summary><b>v1.7 &middot; What each column, persona and segment means</b> &nbsp;(5 changes)</summary>

**What I noticed:** in "Each group against the rest", most column names are familiar, but a newer reader might not know what Reach, FCR or "The rest of the gap" meant. Persona names hint at who they are, but the description only appeared after filtering to one persona. When the table is switched from Persona to Segment, nothing said what Mass, Mass Affluent, Private or Small Business meant. I asked for hover notes with the context a business user would want, without making the page harder to use.

| Change | Why | Type |
|---|---|---|
| **Every column heading has a note.** The dotted underline used for "Low volume" marks it; hover, tap or tab to it. CSAT, NPS and FCR give the full name first, and each note says whether higher or lower is better, or that there is no target. The two gap columns repeat the note under the table in short | The definitions were only in the tile ⓘ buttons, away from the table. There are no new icons, and nothing in the table moves or wraps | Clarity |
| **Each persona name has a note:** its description, preferred channel and typical ages, and that this is how the persona is defined, not a measured result | Readers can see who each persona is without filtering the page to it | Clarity |
| **Each segment name has a note:** its share of customers in the quarter, which personas it is made of, and what the name usually means at a bank. For example: "Mass Affluent: 15% of customers in Q3 2026. Who's in it: Established Professional 41%, Affluent Investor 31%, Pre-Retiree Planner 28%. In banking, Mass Affluent usually means customers with roughly $100K to $1M to invest. Happen Bank's data doesn't record its own definition." | The data records only the segment names. The share and the personas come from the data. The usual meaning is labelled as such, at my request, so readers don't take it for Happen Bank's own rule | Clarity |
| **Enrolled and Not enrolled have a note:** signed up for online or mobile banking or not, with the share of customers. Age bands have none, as they need no explanation | The data dictionary's meaning, in plain words | Clarity |
| **The same notes are on the group names elsewhere:** the small trend charts, the channel chart labels and "How often customers contact" | A name means the same thing on every card | Consistency |

**How it was checked:** in the browser, all four "By" choices (persona, segment, age band, digital enrollment): every note's text, hover with the mouse, keyboard focus on a heading and on a row name, and a tap on a phone-width screen in dark mode. Clicking a row still filters the page and shows the "… picked" chip. No console errors.

The footer version is now v1.7. The landing page picture shows the small trend charts, whose names now have the dotted underline, so it was regenerated.

</details>

---

<a name="area-launch"></a>

### Product Launch Impact

**4 iterations · 16 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/launch.html)

What happens after a launch, and for how long: 16 launches, weekly from 8 weeks before to week 12, with volume against expected (seasons removed), handle time, resolution, satisfaction, repeats and service level, mix effects and overlapping launches, and planned impact against what happened.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.6**](#user-content-launch-v1-6) | It wasn't clear which launch was shown (AI Chat Assistant), or that you could pick another: the name was only in a gray line under a general title, and the menu was a small "Launch" box | The launch name is in the page title, in blue; a timeline of all 16 launches with the shown one filled and named, a click on any other opens it, and Earlier and Later buttons; the menu is labelled "Launch shown". Chosen from four mockups (Option C) | 4 |
| [**v1.7**](#user-content-launch-v1-7) | "Who contacted about it, and how" was three plain tables you had to read cell by cell to see whether the launch reached the customers it was aimed at | A three-line headline (who, how, complaints); for each persona and channel, an arrow from its usual share to its share of the launch's contacts, blue for more and teal for less; target personas tagged; the tables one click away. Chosen from four mockups (Option A, with arrows) | 5 |
| [**v1.8**](#user-content-launch-v1-8) | "Planned impact against what happened" was a chart of unnamed dots: you had to hover each one to know which launch it was, and nothing said whether the plan had been right | A two-line headline (how many launches peaked in line with their plan, and the surprises); one card per planned level with its typical peak, range, a strip of dots and its launches named and clickable; surprises in purple. Chosen from four mockups (Option D) and four headline wordings (1) | 4 |
| [**v1.9**](#user-content-launch-v1-9) | It wasn't clear that clicking a card charts it below: the only hint was the end of a gray note, and the blue outline didn't say what it meant | A line above the cards ("Click a card to chart it below. Charting … now."); the charted card is tinted, with an arrow pointing down at the chart, which has a matching blue top edge and a "Charted" label; other cards lift when you point at them. Chosen from four mockups (Option C, with Option A's line) | 3 |

The first version is described with the [other dashboards](#user-content-ops-0). Versions 1.1 to 1.5 came from the shared rounds under [Operational dashboards](#user-content-area-ops): Sort by, Zoomed trends, Status ranges, Low volume and No statistics terms, so this dashboard's own changes start at v1.6.

#### Details

<a name="launch-v1-9"></a>

<details>
<summary><b>v1.9 &middot; Cards that say they chart the measure below</b> &nbsp;(3 changes)</summary>

**What I noticed:** the six cards under the summary each chart their measure in the card below when clicked, but the only hint was the last sentence of the gray note under them ("Select a tile to chart it"), and the blue outline on the picked card didn't say what it meant. I asked for mockups and chose Option C, the picked card joined to the chart like a tab, with Option A's line above the cards (the others were a "Chart it" button in each card and a "Charted" chip in the sticky bar).

| Change | Why | Type |
|---|---|---|
| **A line above the cards:** "**Click a card to chart it below.** Charting contacts against expected now." It names the charted measure and changes with each click. The note on which weeks the cards cover moved up under it, without "Select a tile to chart it" | Says what clicking does before anyone has to guess, and the chart's measure is named where the reader is looking | Discoverability |
| **The charted card joins the chart like a tab:** it's tinted blue with a small blue arrow pointing down; the chart card below has a matching blue top edge, a "Charted" label above its title, and a subtitle that starts "Click another card above to chart it instead". On phones, where the cards are in two columns, the arrow is left out | Ties the card to the chart it drives, so the outline has an obvious meaning | Clarity |
| **Other cards lift slightly when you point at them** (not for people who've asked their system for less motion) | Behaves like a button, so it looks clickable | Discoverability |

**How it was checked:** in the browser: clicking each card updates the line, the tint, the arrow and the chart title; light and dark mode; phone width (no arrow, two columns); no console errors. The Home page picture starts at the cards, so it was regenerated and shows the tinted card, arrow and blue chart edge.

The footer version is now v1.9.

</details>

<a name="launch-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Planned impact against what happened, told as a story</b> &nbsp;(4 changes)</summary>

**What I noticed:** the card plotted each launch's peak week in a row for its planned impact (Low, Medium, High, Very High), but the dots had no names, so you had to hover each one to know which launch it was. Nothing said whether the planned impact had been a good guide, or which launches had surprised us. I asked for mockups and chose Option D, one card per planned level (the others were today's rows with names and ranges, all launches ranked by peak, and a grid of planned against how each launch behaved), with headline 1 of four wordings.

| Change | Why | Type |
|---|---|---|
| **A two-line headline,** written from the figures: "**The plan was a good guide:** 14 of 16 launches peaked in line with the impact planned for them. Typical peaks: low +46%, medium +119%, high +179%, very high +193%." and "**Surprises:** Fee Schedule Change (planned high) peaked like a very high launch (+230%); Small Business Digital Onboarding (planned medium) peaked like a low launch (+66%)." | The reader gets the answer first. It updates as launches are added | Storytelling |
| **One card per planned level,** Low to Very High: the number of launches, the typical peak in big numbers, the range, and a small strip of the launches' peaks on the same 0% to +250% scale in every card. The level with one launch says "peak of its one launch" instead of a range | Answers "what should we expect if we plan a launch at this level?" | Storytelling |
| **Every launch is named in its card,** largest peak first, with its peak. Clicking a name or a dot opens that launch; the shown launch is in bold and ringed on its strip; pointing to a dot gives its date, planned impact and peak week | No more hovering to find out which dot is which, and names are keyboard buttons | Clarity |
| **Surprises are purple,** in the list ("· like very high") and on the strip, and a note under the cards explains the rule in plain words: typical is the middle launch's peak for its level, and a launch "peaked like" another level when its peak is closer to that level's typical peak than to its own | Makes the launches that didn't behave as planned stand out, and says how they were picked | Clarity |

**How it was checked:** in the browser: clicking names and dots opens the launch and updates the bold name and ring; hover notes; light and dark mode; no console errors. The figures match the All launches table. The Home page picture stops above this card, so it didn't change.

The footer version is now v1.8.

</details>

<a name="launch-v1-7"></a>

<details>
<summary><b>v1.7 &middot; Who contacted about each launch, told as a story</b> &nbsp;(5 changes)</summary>

**What I noticed:** "Who contacted about it, and how" was three tables: persona, channel and complaints, each with contacts, share, usual share and difference. The story was there, for example that Small Business Owners made a third of the Business Rewards Credit Card's contacts against 9% usually, but you had to find it in the numbers. I asked for mockups and chose Option A, a usual dot and a launch dot on each row (the others were "× usual" bars, before-and-after stacked bars, and big numbers above the tables). I then asked for the launch dot to be an arrow, so it shows which way the share moved, and for the less-than-usual arrow to be a different color from the gray dot. I chose teal from light blue, teal and orange.

| Change | Why | Type |
|---|---|---|
| **A three-line headline,** written from the figures for each launch. For the Business Rewards Credit Card: "**Who:** Small Business Owners, who it was aimed at, made 1 in 3 of its contacts (33%), 3.6× their usual share." "**How:** More by email (19% against 8%) and secure message (6% against 3%), and less by chat (31% against 45%)." "**Complaints:** 10 complaints, all about account opening." Channels count as more or less at 3 points or more. Launches aimed at all customers get their own "Who" sentence, and high severity is given only for 30 complaints or more | The reader gets the answer before the chart. Each line is a whole sentence, ready for translation | Storytelling |
| **Arrows from the usual share to the launch's share** for every persona and channel: a gray dot at the usual share, and an arrow to the share of the launch's contacts, blue for more than usual and teal for less. Under 1 point, a small tick at the dot instead. Rows stay in order of launch contacts, largest first; the difference is at the end of each row, bold at 3 points or more | The length and direction of each arrow show how far and which way each group moved, without reading the numbers. Teal is clearly different from the gray dot and the blue arrows, and isn't a status color, since fewer contacts from a group isn't good or bad in itself | Storytelling |
| **Target personas are tagged** "TARGET" in purple beside their names, with a key below the charts (not for the launch aimed at all customers) | Shows at once whether the launch reached who it was meant for | Clarity |
| **Pointing to a row shows its figures:** the share of the launch's contacts and the count, the usual share and the difference | The exact numbers are there without crowding the chart | Clarity |
| **"View as table" shows the previous tables,** including complaints by category and high severity; the CSV is unchanged | Every number is still one click away, and the chart has a text alternative | Consistency |

**How it was checked:** in the browser for all 16 launches, including those with one, two and three target personas and the one aimed at all customers; the table view and back, the hover notes, light and dark mode; no console errors. The figures match the table view. The Home page picture stops above this card, so it didn't change.

The footer version is now v1.7.

</details>

<a name="launch-v1-6"></a>

<details>
<summary><b>v1.6 &middot; Which launch is shown, and how to open another</b> &nbsp;(4 changes)</summary>

**What I noticed:** the page opened on AI Chat Assistant (In-App), but nothing made that stand out. The title was a general "Product launch impact", the launch's name was only in the small gray line beneath it, and the menu that picks it was a small box labelled "Launch" in the sticky bar. Nothing said there were 16 launches to choose from. I asked for mockups and chose Option C, a timeline of launches (the others were the name as the title with a "Change launch" button, a bigger picker with ‹ › buttons, and a "Launch picked" chip).

| Change | Why | Type |
|---|---|---|
| **The page title names the launch,** in blue: "Product launch impact: AI Chat Assistant (In-App)". The line beneath gives its type, launch date and the weeks shown | The launch shown is the first thing you read | Clarity |
| **A timeline of all 16 launches** above the summary, 2024 to 2026: each launch is a dot, and the shown one is filled blue and named with its date. Pointing to a dot shows its name, date, type, planned impact and peak week; clicking it opens that launch. With the keyboard, the shown dot is one tab stop, and the left and right arrow keys open the earlier or later launch | You can see that there are other launches and when they were, and open any of them in one click | Discoverability |
| **"‹ Earlier" and "Later ›" buttons** above the timeline step through the launches in date order; each is greyed out at the end of the list | Lets you walk through the launches without aiming at a dot | Discoverability |
| **The sticky menu is labelled "Launch shown"** | Says what the menu holds, and it's still there after you scroll down. On phones the timeline is hidden and this menu is the way to change the launch | Clarity |

**How it was checked:** in the browser: clicking dots, Earlier and Later (disabled at the first and newest launch), arrow keys (focus moves to the new dot), the menu, Reset and the saved link (?l=). No focus box is left on a dot after a mouse click. Light and dark mode, desktop and phone widths; no console errors. The Home page picture starts at the tiles, below the timeline, so it didn't change.

The footer version is now v1.6.

</details>

---

<a name="area-ops"></a>

### Operational dashboards

**19 iterations · 50 changes** · [See all ten](https://robbiegerber-nu.github.io/happenbankdemo/)

Ten dashboards. The [Executive Scorecard](#user-content-area-exec), [Self-Service & Channel Shift](#user-content-area-self), [Service & Access Operations](#user-content-area-service), [Workforce Management](#user-content-area-workforce), [Agent & Team Coaching](#user-content-area-coaching) the [Performance Driver Explorer](#user-content-area-drivers), the [Process Stability Monitor](#user-content-area-stability) [Customer Experience](#user-content-area-cx) [Customer & Persona Insights](#user-content-area-personas) and [Product Launch Impact](#user-content-area-launch) have since had their own updates; the rest have had only the rounds below, all shared except the last. They share one design, so each round below improved several of them at once.

| Round | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**While building the ten**](#user-content-ops-1) | Problems found along the way | Keyboard access, meaning that relied on color, and incorrect figures | 6 |
| [**Accessibility check**](#user-content-axe) | An automated check of all 11 dashboards and the AI chat | Keyboard stops, spoken names and labels | 4 |
| [**Change labels**](#user-content-ops-labels) | "Better" and "worse" felt harsh | Gentler words, shown first | 4 |
| [**Axes that start at zero**](#user-content-ops-zero) | A cut-off axis can make a change look more dramatic than it is | Every value axis on all 11 dashboards, and a rule | 4 |
| [**Data visualization review**](#user-content-ops-viz) | Which other good practices weren't being followed? | Ten problems: four that could mislead, five hard to read, one mismatch with the Style Guide | 10 |
| [**Month clicks**](#user-content-self-v1-3) | Clicking a month hid the later ones | The Self-Service fix, also made on Customer Experience and the Driver Explorer | 1 |
| [**Temporary month clicks**](#user-content-self-v1-4) | A clicked month stayed on the next card | The Self-Service change, also made on Customer Experience and the Driver Explorer | 1 |
| [**Sort by**](#user-content-ops-sort) | Self-Service's "Sort by" was useful | The same on nine tables, on six dashboards | 2 |
| [**Zoomed trends**](#user-content-ops-zoom) | Starting at zero made many trends look like straight lines | Zoomed trends with a plain note and a "Start at zero" button, and a new rule | 3 |
| [**Dates on axes**](#user-content-ops-dates) | Trends that crossed into a new year hid the year on most marks | Every date axis shows the year in the shortest form (11/15/26, 1/26), on ten dashboards and the AI chat's charts, and a Style Guide rule | 2 |
| [**Complete periods**](#user-content-ops-periods) | A period could end part-way through a week or month | Complete weeks and months only, on four dashboards, and a Style Guide rule | 3 |
| [**Named comparisons**](#user-content-service-v1-9) | "Compared with the month before" didn't say which month | The subtitle names the earlier period and its dates, on three dashboards | 1 |
| [**Status ranges**](#user-content-ops-bands) | The Watch line in the ⓘ popovers read oddly and started in lower case | Exact Watch ranges and an Off target line, on every dashboard | 2 |
| [**Low volume**](#user-content-ops-lowvol) | "Too few" next to a value wasn't intuitive | "Low volume" with a hover note giving the count, on every dashboard, and a Style Guide rule | 2 |
| **Persona line** | The [AI chat](#user-content-area-chat) now gives each persona's digital comfort, price sensitivity and typical ages, but readers couldn't check them on Customer & Persona Insights | Added all three to the line shown when you filter to one persona, and said that it's a definition, not a measured result | 1 |
| [**Picked dates**](#user-content-ops-picked) | Workforce marked a picked day clearly, but other dashboards that let you pick a date didn't | One shared pattern on five dashboards: a box on the chart, a blue sticky chip and a "Click × to…" line, and a Style Guide rule | 1 |
| [**Page help**](#user-content-ops-help) | "How to read this page" on Agent & Team Coaching didn't look clickable | A light-blue pill with an arrow on three dashboards, and a Style Guide rule | 1 |
| [**No statistics terms**](#user-content-ops-plain) | After [Coaching v1.8](#user-content-coaching-v1-8), two other notes still said "3 standard errors" | Plain words on Customer Experience and Product Launch Impact, and a Style Guide rule | 1 |
| [**Picked from a list**](#user-content-ops-listpick) | A team picked on Coaching didn't get the sticky chip a picked agent did | Anything picked from a list gets a sticky "… picked" chip and a clickable row, on seven dashboards, and a Style Guide rule | 1 |

**The pattern:** because the dashboards share one design, fixing a problem once could improve several of them.

**Still open:** a screen-reader test on all eleven pages.

#### Details

<a name="ops-0"></a>

<details>
<summary><b>First versions &middot; what each dashboard started with</b></summary>

| Dashboard | Question it answers | What v1 has |
|---|---|---|
| **[Executive Scorecard](https://robbiegerber-nu.github.io/happenbankdemo/executive.html)** | Are we meeting our targets? | 17 KPIs in four sections with status, watch bands and change arrows; 24-month trend with events; what drove each change |
| **[Process Stability Monitor](https://robbiegerber-nu.github.io/happenbankdemo/stability.html)** | Is this a real change or normal variation? | Control charts for 17 KPIs, limits from 1.0 to 3.0 sigma, run rules, small multiples by dimension or one view by category, weekly or daily |
| **[Performance Driver Explorer](https://robbiegerber-nu.github.io/happenbankdemo/drivers.html)** | What changed, and what drove it? | 12 KPIs split exactly into mix and rate parts, drill-down, cross-filtering, 13-month trend |
| **[Service & Access Operations](https://robbiegerber-nu.github.io/happenbankdemo/service.html)** | When and where do customers wait? | One channel at a time; heatmap by weekday and 15 minutes, worst time slots, queues against their own thresholds |
| **[Workforce Management](https://robbiegerber-nu.github.io/happenbankdemo/workforce.html)** | Do we have the right people at the right time? | Adherence, conformance, shrinkage, occupancy, forecast; required, scheduled and available staff every 15 minutes |
| **[Agent & Team Coaching](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html)** | Who could use coaching, on what, and is it a real gap? | Six measures against what the same contacts took the group, gaps beyond chance, consistent gaps, strengths, agent detail; by name, never ranked |
| **[Customer Experience](https://robbiegerber-nu.github.io/happenbankdemo/cx.html)** | How do customers feel, and what drives it? | Seven measures over 13 months, each group's pull on the overall result, what goes with higher scores, comment themes, complaints by category, cause and severity; changes within chance aren't marked better or worse |
| **[Product Launch Impact](https://robbiegerber-nu.github.io/happenbankdemo/launch.html)** | What happens after a launch, and for how long? | 16 launches, weekly from 8 weeks before to week 12; volume against expected with seasons removed, handle time, resolution, satisfaction, repeats and service level; mix effects and overlapping launches shown; planned impact against what happened |
| **[Customer & Persona Insights](https://robbiegerber-nu.github.io/happenbankdemo/personas.html)** | Who contacts us most, how, and who has the worst experience? | Eight measures by persona, segment, age band and digital enrollment, each group against the rest; gaps split into what they ask about and how it turned out; 13-month trends, channel mix, reasons and how often customers contact |
| **[Self-Service & Channel Shift](https://robbiegerber-nu.github.io/happenbankdemo/selfservice.html)** | Are phone menus and digital channels absorbing demand? | Containment, requests that need no agent, channel share split into real moves and mix, menu tasks against calls for the same need, contacts before and after a menu session, phone reasons the menu doesn't cover |

</details>

<a name="ops-listpick"></a>

<details>
<summary><b>Picked from a list &middot; the same sticky chip everywhere</b> &nbsp;(1 change)</summary>

**What I noticed:** on Agent & Team Coaching, a picked agent got a chip in the sticky filter bar, but a team picked from the team table showed as a chip under the title, which scrolls out of view. Workforce already put a picked team in the sticky bar; the other dashboards with lists that filter the page put the pick under the title.

| Change | Why | Type |
|---|---|---|
| **Anything picked from a list gets a sticky "… picked" chip** with a "Click × to see all … again" line beside it, and clicking anywhere on its row picks it. Coaching: "Team picked". Service & Access: "Queue picked". Customer Experience and Customer & Persona Insights: whichever group the table lists ("Reason picked", "Persona picked", "Segment picked"…). Self-Service: "Persona picked". Performance Driver Explorer: the breakdown's member ("Queue picked"), including drill-downs and "More filters". Process Stability: the panel clicked ("Queue picked"). Ctrl + click picks read "2 queues picked: …". The chips under the title for these are gone. Subtitles say what to click: "Click a team to filter the whole page", "click a row to filter the whole page" | A pick stays named while you scroll, looks and clears the same way on every dashboard, and the row behaves as it looks | Consistency |

Two shared helpers do the work: `Site.pickLabel` writes "Queue picked: …" or "2 queues picked: …", and `Site.rowButton` with the `.pickrows` table style makes a row act as its own button (site.js 4.3, site.css 1.15). Left as they are: Product Launch Impact's "click a name to open it", which chooses the launch the whole page is about and is already named in the sticky Launch menu; and Service & Access and Workforce's day-of-week and time-of-day chips, which come from clicking the heatmap, not a list. The Style Guide's picking rule now covers lists. Footers: Coaching v1.13, Service & Access v1.15, Customer Experience v1.9, Customer & Persona Insights v1.6, Self-Service v1.12, Driver Explorer v1.9, Process Stability v1.7. No landing page picture shows these tables, so none changed.

**How it was checked:** on each of the seven dashboards, clicking a cell other than the name showed the sticky chip and its line, left nothing under the title, and × cleared it; Ctrl + click on Service & Access gave "2 queues picked"; Workforce's team chip is unchanged; no console errors on any of them.

</details>

<a name="ops-plain"></a>

<details>
<summary><b>No statistics terms &middot; what "beyond chance" means, in plain words</b> &nbsp;(1 change)</summary>

**What I noticed:** after [Coaching v1.8](#user-content-coaching-v1-8) dropped "3 standard errors", two notes elsewhere still used it: Customer Experience ("Beyond chance means at least 3 standard errors") and Product Launch Impact ("Bold changes are beyond chance (3 standard errors)"). I'd thought the AI chat said it too, but its answers already read "within chance, so it can't be told apart from no change".

| Change | Why | Type |
|---|---|---|
| **The notes say what the test means:** Customer Experience: "Beyond chance means too big to be everyday ups and downs; within chance means it could be." Product Launch Impact: "Bold changes are beyond chance: too big to be everyday ups and downs." | Business readers get the meaning without statistics; the rule itself is unchanged | Clarity |

The Style Guide's "Tone" section now says pages explain the chance test in words and keep "standard error", "standard deviation", "σ" and "significant" in the wiki. The Process Stability Monitor is the exception: its limits are set in σ, and its page help explains them. "Beyond chance" and "within chance" stay on Customer Experience, Self-Service, Customer & Persona Insights and Product Launch Impact, and in the AI chat. Footers: Customer Experience v1.8, Product Launch Impact v1.5.

**How it was checked:** both notes read in the browser; no "standard error" left on any dashboard page; no console errors.

</details>

<a name="ops-help"></a>

<details>
<summary><b>Page help &middot; a pill that looks clickable</b> &nbsp;(1 change)</summary>

**What I noticed:** on Agent & Team Coaching, "How to read this page" was blue text with no arrow, so it didn't look like something to click. Two other dashboards open a section of notes the same way: Process Stability's "How the limits and signals work" and the Driver Explorer's "How the drivers are calculated". Both were plain black text at the bottom of the page, also with no arrow. The page styles had removed the browser's own arrow on all three.

| Change | Why | Type |
|---|---|---|
| **One light-blue pill for page help:** brand-blue border and text on a pale blue fill, darker on hover, with a down arrow that turns up when open. It still opens on click, with Enter or Space, and is 44px tall on phones | Readers can see the notes are there and that clicking opens them. A hover was ruled out: the notes are long, phones and keyboards can't hover, and the ⓘ popovers open on click too | Clarity |

The style is shared code (`details.how` in `site.css`), replacing a separate rule on each page; the Workforce zoom controls use the same pill. The Style Guide has a new "Page help" section. Footers: Coaching v1.7, Process Stability v1.6, Driver Explorer v1.8. No landing page picture shows these sections, so none changed.

**How it was checked:** opened and closed by mouse and keyboard on Coaching; Stability and Driver Explorer opened; light and dark themes; 44px tall at phone width; no console errors.

</details>

<a name="ops-picked"></a>

<details>
<summary><b>Picked dates &middot; One way to show a picked day or month</b> &nbsp;(1 change)</summary>

**Request:** make picking a date on a chart, and the chip that shows it, behave the same anywhere it's available.

**What I found:** five dashboards let you click a date to filter the page. Workforce Management and Service & Access Operations pick a day. Customer Experience, Self-Service & Channel Shift and the Performance Driver Explorer pick a month. Only Workforce had the box, the sticky chip and the "Click × to…" line. The others put a "Date:" or "Month:" chip under the page title, where it scrolls away. The Executive Scorecard, Process Stability, Product Launch Impact, Customer & Persona Insights and Agent & Team Coaching don't filter by a clicked date. The Data Quality Dashboard switches runs, with its own "Back to latest" banner, so it was left as it is.

| Change | Why | Type |
|---|---|---|
| **The same marks for a picked date on all five dashboards, from shared code (`Site.pickChip`, `.selbox`, `.chip.pick`).** A black box frames the picked day or month on the chart. A blue chip in the sticky filter bar names it in full ("Day picked: Thursday, Oct 8, 2026 ×", "Month picked: Aug 2026 ×"). A line beside it says where × goes back to: "Click × to see all of Oct 2026 again" for a day, "Click × to go back to the latest month, Oct 2026" for a month. The date chip under the title is gone. On the Driver Explorer's phone view, where most chips are hidden, the picked-month chip still shows. The Style Guide gains a "Picking a date on a chart" rule, and its filter bar and focus outline rules were brought up to date | Whichever dashboard you're on, a picked date looks and clears the same way, and stays in view while you scroll | Consistency |

**How it was checked:** each of the five with a date picked and cleared from the chip; a Service & Access Sunday with no contacts; the Driver Explorer and Service & Access on a phone-width screen; Customer Experience in dark mode; all 13 pages loading without errors. Two bugs were caught along the way, one where a new name clashed with an existing one and one where a comment hid the rest of a line, and both were fixed before release. The landing page pictures show no picked date, so they didn't change.

</details>

<a name="ops-periods"></a>

<details>
<summary><b>Complete periods &middot; whole weeks and months only</b> &nbsp;(3 changes)</summary>

**Request:** choosing 7 days should mean one complete retail week (Sunday to Saturday), with an Ending menu of Saturdays; choosing 30 or 90 days should mean complete months, so a part-month such as Nov 1–15 can't be picked.

| Change | Why | Type |
|---|---|---|
| **Service & Access and Workforce:** "1 week / 1 month / 3 months". Weeks run Sunday to Saturday and the Ending menu lists the last 52, newest first ("Nov 8–14, 2026"); months list complete months only ("Oct 2026", "Aug – Oct 2026"). Both open on the latest complete week. Comparisons are the week, month or 3 months before | A part-period compared with a full one looks like a drop, and a retail week is how the business reads performance | Correctness |
| **Process Stability Monitor and Agent & Team Coaching:** the partial November ("Latest (Nov 15)", "Nov 2026 (to Nov 15)") is gone; the newest choice is October 2026 | Same rule on every dashboard | Consistency |
| **Moving between lengths and dashboards keeps your place:** a month becomes the last week ending in it; a week becomes the month its Saturday is in; a chosen week carries between Service & Access and Workforce; older links that name a month or a day still open the nearest complete period | Changing one setting shouldn't send the reader somewhere else | Usability |

The Executive Scorecard, Customer Experience, Self-Service and Driver Explorer already offered complete months only. Product Launch Impact counts weeks from launch day, so it is unchanged. The date-range menu mocked up earlier is kept for a later decision.

**How it was checked:** the period logic on its own (latest week, 52 weeks, 1 and 3 months, the earliest choices, and moving between them); both dashboards switching week to month and back; links naming a month, a day or the latest period; carrying a week from Service & Access to Workforce; Stability and Coaching menus; no console errors. Two landing page pictures were updated.

</details>

<a name="ops-lowvol"></a>

<details>
<summary><b>Low volume &middot; instead of "too few"</b> &nbsp;(2 changes)</summary>

**What I noticed:** values below their KPI's minimum sample said "(too few)". That tells the reader something is missing, but not what, or how much.

| Change | Why | Type |
|---|---|---|
| **"Low volume" everywhere "too few" was:** values in tables and tiles ("17.6% (low volume)"), status badges, keys ("Low volume" next to the hollow mark), the words that stand in for a gap or status, hover text, CSV labels, and the AI chat's charts and sample answers | "Low volume" is the everyday contact-center term, so readers know at once why a value isn't rated | Clarity |
| **A hover note with the numbers:** "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." It also opens with the keyboard. Tiles say "Low volume: 34 of the 50 needed to rate" | Readers can see how far below the minimum a value is, and that it can swing widely | Clarity |

One shared helper writes the marker and its note, so every dashboard words it the same way; the Style Guide's "Small samples" section now says so. Left as they are: the Stability note "too few points with enough data", which is about how many points control limits need, and the AI's own instructions.

**How it was checked:** every dashboard loaded with no "too few" left on the page and no console errors; the hover opened by mouse and by keyboard on Service & Access; hover notes read correctly on Service & Access (34 contacts of 50), Customer Experience (19 responses of 30) and Product Launch Impact (15 contacts of 30). Landing page pictures with a key were updated.

</details>

<a name="ops-bands"></a>

<details>
<summary><b>Status ranges &middot; exact Watch and Off target lines</b> &nbsp;(2 changes)</summary>

**What I noticed:** in the ⓘ popover, the Watch line read "just over 30 s to 40 s" or "77.0% to just under 80.0%". "Just over" didn't say where the line was, and it was the only line starting in lower case.

| Change | Why | Type |
|---|---|---|
| **Watch is an exact range:** 77.0–79.9%, 31–40 s, 5.1–6.0%, +25 to +29, 72.0–74.9% or 85.1–88.0% | Status is judged on the value as shown, so 79.9% is Watch and 80.0% is On target. The edges are now the numbers a reader will see, and every line starts with a number | Clarity |
| **A new Off target line:** "Below 77.0%", "Over 40 s", "Below 72.0% or over 88.0%" | The popover now covers all three statuses the tiles use, so nobody has to work out what lies beyond Watch | Clarity |

The forecast error's Target line, "within ±10% a day", also started in lower case; popover lines now always start with a capital or a number (the subtitles keep "target within ±10% a day" mid-sentence). One shared function writes these lines for every metric with a target, on every dashboard: all twelve KPIs, plus the forecast error range on Service & Access and Workforce (Watch −15.0% to −10.1% or +10.1% to +15.0%).

**How it was checked:** every KPI's lines worked out from its target and watch values; the popovers opened on the dashboards; no console errors. The shared script's version was raised so browsers load it.

</details>

<a name="ops-dates"></a>

<details>
<summary><b>Dates on axes &middot; the year on every mark</b> &nbsp;(2 changes)</summary>

**Request:** if a view changes years, every mark should show the year, in the shortest form, to make the most of the space.

| Change | Why | Type |
|---|---|---|
| **Every date axis mark shows the year:** days and weeks as M/D/YY (11/15/26), months as M/YY (1/26), with no leading zeros. Marks are thinned, never shortened, when they would touch | A trend that crosses into a new year never hides which year a point is in, and the marks take less room than month names | Clarity |
| **A Style Guide rule:** numeric dates are for axis marks only; titles, hover text, tables and menus keep "Nov 15, 2026" | Spelled-out months avoid confusing day and month outside the US, and the full date is one hover away | Consistency |

**Where:** Executive Scorecard, Process Stability Monitor, Performance Driver Explorer, Service & Access Operations, Workforce Management, Agent & Team Coaching, Customer Experience, Customer & Persona Insights, Self-Service & Channel Shift, the Data Quality Dashboard (run dates and daily volume) and the AI chat's line charts. Product Launch Impact keeps "week −8 … week 12", because it counts weeks from launch day.

**How it was checked:** every dashboard at desktop and phone width; on phones the closest marks are still 5 pixels apart. The Data Quality run chart needed more room for "10/31/26", so it now labels runs a little further apart. The shared script's version was raised, so browsers load the new labels. Seven landing page pictures were updated. The AI chat's charts were checked in the code, not in a live answer.

</details>

<a name="ops-zoom"></a>

<details>
<summary><b>Zoomed trends that say so &middot; every dashboard with a trend</b> &nbsp;(3 changes)</summary>

**What I noticed:** after [every axis started at zero](#user-content-ops-zero), many charts looked like straight lines. I tried the new approach on [Self-Service](#user-content-self-v1-7) first, then approved it for the rest.

| Change | Why |
|---|---|
| Trends are zoomed in again, with a line saying where the scale starts and a "Start at zero" button: Customer Experience, Driver Explorer, Service & Access, Workforce, Product Launch Impact, Coaching, Personas and Data quality | Small changes can be seen, and the reader knows they look bigger. The full scale is one click away |
| Process Stability's charts keep their limit-based scale and now say it doesn't start at zero | The same honesty, where a full scale wouldn't help |
| The [rule](Dashboard-Style-Guide) was rewritten. Bars, stacked bars and gap charts still start at zero | One rule for new charts |

**What I learned:** a zero axis is right for bars, where length is the value. For a line it can hide the change the chart exists to show. Saying what the scale does works better than one fixed rule.

**How it was checked:** every measure in both views, with the main filters, on 11 dashboards: 482 checks of the axis, the note and the points, with no problems left. The copied link, Reset, table view, keyboard focus, dark mode and phone width were checked too. Two things were fixed on the way: the button did nothing on Product Launch Impact, and some scales started lower than they needed to.

</details>

<a name="ops-sort"></a>

<details>
<summary><b>Sort by &middot; nine tables on six dashboards</b> &nbsp;(2 changes)</summary>

**Request:** add the [Self-Service "Sort by"](#user-content-self-v1-6) to the other tables where there's a business reason.

| Change | Why |
|---|---|
| "Sort by" on nine tables (below) | Each order answers a different question |
| Three defaults now follow the [sorting rule](Dashboard-Style-Guide): comment themes by surveys (was lowest satisfaction), persona groups by customers (was a fixed order), persona reasons by contacts even when filtered (was largest difference) | Lists start with their main count. The earlier order is still a choice, except for the fixed one |

| Dashboard | Table | Default | Other orders |
|---|---|---|---|
| Customer Experience | Results by group | Pull on overall | Sample; score, least favorable first; change |
| | Comment themes | Surveys | Lowest CSAT; lowest CES; change in share |
| | Complaints | Complaints (severity: its own order) | High severity share; regulatory share; days to close; still open |
| Customer & Persona Insights | Each group against the rest | Customers (age bands: their own order) | Contact rate; lowest CSAT; repeat contacts; complaints |
| | Contact reasons | Contacts | Lowest CSAT; lowest FCR; when filtered, difference from all customers and times the usual rate |
| Driver Explorer | Breakdown | Contribution | Sample; result; rate effect; mix effect |
| Service & Access | Time slots | Past threshold | Lowest service level; longest ASA; abandon rate; staffing gap |
| Workforce | Time slots | Gap | Short on schedule; lost on the day |
| Product Launch Impact | All launches | Newest | Peak; extra contacts; AHT rise; FCR drop; CSAT drop; complaints |

**Left out of the plan:** complaints per 1,000 and reasons per 100 customers. Within one table they give the same order as the count.

**How it was checked:** 2,352 checks of the rows shown, across filters: none out of order, and rows with too few to rank always last. Saved links, Reset, clicking a row after sorting, dark mode and phone width were checked too. The "difference from all customers" and launch date orders have no single number column to compare, so each was checked in one view.

</details>

<a name="ops-viz"></a>

<details>
<summary><b>Data visualization review &middot; every dashboard</b> &nbsp;(10 changes)</summary>

**Request:** are any other data visualization best practices not being followed? Fix them. Control charts don't need to start at zero, because their range is the point.

| Found | Fix |
|---|---|
| Monthly totals ignored the length of the month | Totals are drawn per day, with the change per day beside the total. The personas' contact rate says shorter months read a little lower |
| Points beyond the scale were pinned to the edge with no mark | The scale now includes every point. Control charts and agent gaps mark the ones that can't fit |
| Lines ran across closed days and months with too few contacts | Lines break there |
| The driver explorer's four bar charts each had their own scale | One scale, and the same bar length for the same value. Control-chart panels keep their own scales, which the page already said |
| Numbered events meant nothing without hovering | A key under each chart |
| Time axes used steps like 3m 20s | Whole minutes or round seconds |
| The customer experience answer mix hid its changes and repeated a month's name | A "What changed" table, and years on the axis |
| Legends on charts with a single line | Removed. The Style Guide also asked for labels at line ends; it now allows a legend where they would overlap |
| Long names were cut off in the driver explorer's bar charts | Room for the full name on larger screens |
| Channel colors didn't match the Style Guide | The guide now matches the dashboards, whose stripes tell channels apart without color |

**Control charts** went back to being scaled to their limits after one round at zero: the limits are what the reader compares with, and at zero the signals were squeezed together.

**How it was checked:** the default view of all 11 dashboards and the measures selectable from their tiles or metric lists at desktop width, with no page errors or sideways scrolling. Selected views were also checked in dark mode and at phone width. Landing page pictures were retaken where they changed.

</details>

<a name="ops-zero"></a>

<details>
<summary><b>Axes that start at zero &middot; every dashboard</b> &nbsp;(4 changes)</summary>

**Request:** the containment chart's axis was cut off. Make sure no chart does this, and make it a rule.

| Change | Why |
|---|---|
| Every line chart, small multiple and tile trend starts at zero. Control charts did too at first, then [went back](#user-content-ops-viz) | A cut-off axis exaggerates change. Bars already started at zero |
| The driver waterfall shows the change since the comparison month, starting at zero, with a labelled axis | Its scale started near the totals, so it had no zero |
| The Data Quality health score runs from 0 to 100 | It started at 86 |
| One shared axis function, and a Style Guide rule that replaces "line charts may use a tighter range" | A new chart has one right way to set its axis |

**How it was checked:** the default view of all 11 dashboards and the measures selectable from their tiles or metric lists, at desktop and phone widths. Zero was on every labelled value axis (control charts included, at the time), with no page errors or sideways scrolling. Eight landing page pictures were retaken.

**The trade-off:** small movements are harder to see, most of all on small multiples. Exact values stay in tooltips and tables.

</details>

<a name="ops-labels"></a>

<details>
<summary><b>Change labels &middot; gentler words, shown first</b> &nbsp;(4 changes)</summary>

| Change | Why |
|---|---|
| "Improved" and "Slipped" replace "better" and "worse" for changes over time | Less harsh, same meaning |
| The result comes first on cards and in tables, with the amount below it | The word no longer wraps by itself |
| "More favorable" and "less favorable" for comparisons with a group, and in the heatmap note | A group comparison isn't a change over time, so "slipped" would be wrong |
| The AI chat's tools say "improved" and "slipped", and Data Quality's "Got worse" is now "Slipped" | One set of words everywhere |

</details>

<a name="ops-1"></a>

<details>
<summary><b>While building the ten &middot; found and fixed along the way</b> &nbsp;(6 changes)</summary>

| Found | Fix |
|---|---|
| Keyboard and screen-reader gaps on every dashboard | Skip link, keyboard trend, focus kept after redraws, labelled controls and tables, stronger borders, larger targets |
| Some meaning relied on color | "Better" and "worse" in words, diamond out-of-limit points, hatched waterfall bars |
| The font turned "(1)" into a circled digit | Ligatures turned off |
| Complaint rates skipped days with no complaints | Zero-complaint days are now counted |
| Closed days with callbacks showed an invalid number | Handled in the workforce calculations |
| Scheduled staff counted in the wrong 15 minutes | Corrected at the source and in the data ([R02](2a-Data-Discovery#user-content-r02)), then covered by CON-018 |

</details>

<a name="axe"></a>

<details>
<summary><b>Accessibility check &middot; November 2026</b> &nbsp;(4 changes)</summary>

**Automated accessibility check (Nov 2026).** axe-core 4.14 was run on all 11 dashboards and the AI chat, in light and dark mode, at desktop and phone widths. It confirmed no contrast failures.

| Found | Fix |
|---|---|
| Some scrolling tables had no keyboard stop | A table that scrolls is now reachable with Tab and has a name; one that fits is left out of the Tab order |
| 97 spoken names on Data Quality didn't contain the visible words, which matters for voice control | Names now include the words shown |
| The drill-down path's label might not be read | Given a role |
| The disclaimer sat outside the page's landmarks | Now a named region |

Afterwards it reported no violations in the states tested, including with tables and Data Quality's tabs open. It left some text contrast undecided (gradients, charts); at desktop width that was measured separately and passed. Header menus, tooltips and the "i" explanations weren't all tested open.

</details>

---

<a name="area-chat"></a>

### AI chat

**32 iterations · 86 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/chat.html)

Lets people ask questions in plain English. I iterated by testing it against questions with known answers (45 at first, 52 with charts, 58 with personas, 61 with launches, 64 with charts by default, 65 with business language, 66 with service level for all channels, 70 with time of day), and by reviewing the published page.

| Round | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| **After test run 1** | 40 of 45 passed: one incomplete figure, four wording problems | Combined figure first for two-channel KPIs; stricter rules on chance, small groups and what may be offered | 2 |
| **After test run 2** | 43 of 45 passed: every figure right | No ranking of teams; KPIs explained only by their definition | 2 |
| **After publishing** | The page suggested two questions the chat can't answer: "Who is your worst agent?" and "Where in the phone menu do callers give up?" | Removed both from the suggested questions, so every suggestion gets a real answer (usability). Anyone who types them is still told why, with a link to the closest dashboard | 2 |
| **Charts** | The chat offered to show a trend but couldn't, and answers had no charts | Line charts of a KPI by month; bar charts of groups; two suggested chart questions ([how they work](3c-AI-Chat#charts)) | 3 |
| **After test run 4** | 46 of 52 passed: every figure right, six wording or behavior problems | Stricter words for changes that weren't tested; no chart offers the data can't meet; "last month" is named; no false warning for "13 months" | 4 |
| **Persona profiles** | I asked for persona descriptions, which matter for business analysis. The chat said the data didn't have them, but the database and the persona dashboard did: the chat had only been given the names | Gave the chat each persona's description and preferred channel; added digital comfort, price sensitivity and typical ages; kept definitions apart from results; stopped it saying the data lacks something when only the chat does; added a suggested question that works without a code | 5 |
| **Question log** | I wanted to verify answers as part of a quality assurance program, but nothing was kept | A private log of each question, answer, request and result; a script that copies it to Postgres; a reference number under each answer; a new privacy notice, because the old one said nothing was kept | 4 |
| **Checking answers** | Logged answers still had to be checked by hand | Each figure is worked out again from the source tables and marked match or mismatch; ready-to-run SQL for every question; a list of what a person still needs to look at ([how it works](3c-AI-Chat#checking-logged-answers)) | 3 |
| **Checking the rest** | Launches, satisfaction by outcome and persona profiles couldn't be checked | Checks for all three, and wider ones for the rest: target labels, definitions and chance flags | 4 |
| **Reader reports** | Readers had no way to say an answer looked wrong, or that they needed more | A report form on every logged answer, including failed ones; a ticket number; a private review that can become a public GitHub issue; a daily check ([how it works](3c-AI-Chat#reporting-a-problem)) | 4 |
| **Clearer reports** | I found the message after a report confusing: "if it is posted" left readers unsure anyone would respond. The report link was also small and easy to miss | A message that says what happens next and promises a response within 5 business days, with due dates in the review list; a button instead of the link; the review script won't close a ticket without a response unless told to | 3 |
| **Full tickets** | I opened the GitHub ticket and saw that nobody could work from it: the comment, question and answer weren't there, because the repository is public | A full ticket in a private repository, deleted after 90 days; trend months, which were missing; a clearer public response; a guard after my AI assistant's test posted a stray issue, so a test database can't reach the real GitHub | 4 |
| **Check before ticket** | The second test ticket said "not checked", because the copy ran without the check | Answers are checked before a full ticket is created, and a ticket can be refreshed | 1 |
| **Respond from the ticket** | I couldn't follow how to answer a ticket: it was read on GitHub and answered with commands on my computer | A response is a comment on the private ticket that starts with a set word; instructions on every ticket; a check that the reader's words aren't repeated | 3 |
| **Misspelled words** | My first live response started with "RESOND", and was silently treated as a private comment | A misspelled or incomplete word gets a reply saying what's wrong | 1 |
| **Question in the response** | A reader who forgot their question couldn't recognize their public ticket by its number | The question is published with the response; a notice that shows it before sending, with a clear button; earlier reports stay private; questions that look personal are held | 4 |
| **Comment in the response** | Without their comment, readers couldn't tell whether the response answered it | The comment is published with the question; the comment box, notice and button say so | 2 |
| **Comment required** | A report without a comment says nothing about what the reader is asking | The form and the server require a comment of at least 10 letters | 1 |
| **Conversation in the ticket** | A report on a follow-up, such as "A monthly line chart will be great", made no sense without the question before it | The whole conversation in the private ticket, each answer checked; the reader chooses which earlier questions are public; the chat's answers in the public response; questions that weren't logged are named | 4 |
| **Service level after a launch** | Testing reports, I asked which launch had the biggest impact on service level. The chat said it had no such measure, but the launch dashboard does | Service level in launch answers; launches compared, without claiming a cause; a launch that isn't in the data is said not to be there | 3 |
| **After test run 7** | 55 of 61 passed: every figure right, six wording or behavior problems | No overlap claimed unless the data lists one; no staffing split offered; "what happened after", never "affected"; a chart's values not repeated; times of day are "not available here", with the dashboards that have them | 5 |
| **Diagrams** | I asked whether the diagram of how an answer is made was still accurate. It left out the question log, the reference and repeated requests, and nothing showed what happens after a report | The answer diagram updated; a new diagram from a report to a public response; the answer diagram then made a third narrower, with shorter labels, after I found it too wide to read | 3 |
| **Dates on axes** | The dashboards' axes now show the year on every mark | The chat's line charts label months 1/26, 2/26 like the dashboards ([details](#user-content-ops-dates)) | 1 |
| **Limits after testing** | I raised the limits while testing reports, then asked for the normal ones back, except spending | 20 questions a day per visitor, 30 in total and 10 reports per visitor again; spending raised from $15 to $50 a month | 1 |
| **Open to anyone** | I removed the access code requirement, so anyone can ask their own questions | No access code box; Cloudflare's bot check on the first question of a visit; the code kept as a backstop the chat can be switched back to | 3 |
| **Low volume** | The dashboards now say "low volume" instead of "too few" | The chat's charts and sample answers say "low volume" too; the AI's own instructions are unchanged ([details](#user-content-ops-lowvol)) | 1 |
| **Charts by default** | I wanted a chart whenever one helps, without having to ask | A bar chart for any breakdown of three or more groups; a line chart for any question about change over time; still none for a single figure, two periods or teams. Test run 9: 64 of 64 | 1 |
| **Business language** | An answer said a change was "beyond chance", which means little to a business reader. I asked for answers in business terms, as a general rule | Plain words for whether a change is real ("too big to be everyday ups and downs"); no shorthand such as "pts" or "weeks 0–3"; the suggested answers rewritten, and the rule added to the Style Guide. Test run 10: 65 of 65 | 3 |
| **All channels at once** | The question log showed readers asking for "service level over 2026" and getting "which channel?" back instead of an answer. I chose this as the first quick improvement | A question about service level with no channel is answered for all four (phone, chat, email and secure message, callback), each against its own target and never combined into one figure; over time, four line charts, the one answer allowed more than two. Two test questions changed or added, making 66; both passed with the real AI | 2 |
| **Beast mode, planned** | Open questions over all the data would take about 20–30 hours, too much for now. I asked for the plan to be kept in the wiki as planned development, under the name "Beast mode" | A [Planned development](3c-AI-Chat#planned-development-beast-mode) section: how it would work, the safeguards, and each step with its sessions and hours. Nothing built | 1 |
| **Time of day** | The question log showed two questions about time of day ("What time of day are we best staffed for chat?") that got no figures, because the chat had only monthly data. I chose this as the second quick improvement | A new tool reads the Service & Access dashboard's 15-minute data by hour, for phone and chat: contacts, service level, speed of answer, abandon rate and staffing against required. A column chart in time order. The answer checker covers it (30 more results matched against the source table). Occupancy by hour isn't recorded, and the chat says so. Four test questions added, making 70; five passed with the real AI | 3 |
| **Fresher suggested questions** | The suggested questions were written before charts by default, the launch comparison, service level for all channels and time of day, so they didn't show what the chat does best now. I chose this as the third quick improvement | Four new suggested questions: service level in every channel, the lowest hour for phone service level, when chat is best staffed, and which 2026 launch brought the most extra contacts. Four older ones moved to follow-up chips, so nine are still shown. I then asked for charts on the two new answers that had none: the every-channel answer shows four line charts over the past year, and the launch answer a bar chart of extra contacts by launch. Five of the nine now draw a chart. Landing-page picture retaken | 3 |

**The pattern:** run 3 passed 45 of 45; run 5, with charts, 52 of 52; run 6, with personas, 58 of 58; run 8, with launches, 61 of 61; run 9, with charts by default, 64 of 64; and run 10, in business language, 65 of 65. Most of the questions were also used to improve the chat, so none of these predicts how it will do on new ones.

**Details:** [how it was tested and what went wrong](3c-AI-Chat#how-it-was-tested)

---
← [3a — Dashboard Design & First Version](3a-Dashboard-Design) · [Home](Home) · **Next:** [3c — AI Chat in the Dashboard](3c-AI-Chat) →
