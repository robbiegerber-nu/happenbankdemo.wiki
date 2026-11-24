# 3b — Iteration Log

[Home](Home) › 3 — Dashboards › **3b — Iteration Log**

**On this page:** [How I iterate](#how-i-iterate) · [Iterations by type (Data Quality Dashboard)](#iterations-by-type-data-quality-dashboard) · [Data Quality Dashboard](#data-quality-dashboard) · [Landing page](#landing-page) · [Operational dashboards](#operational-dashboards)

This page records how each dashboard evolves, version by version, and why: the [Data Quality Dashboard](#data-quality-dashboard) first, then the [landing page](#landing-page) and the [operational dashboards](#operational-dashboards).

## How I iterate

```
 ┌─► 1. Ship a small version that answers the core question
 │   2. Review it against the business questions, the data, and real screens (desktop, phone, dark mode)
 │   3. Write down what's missing, confusing or broken
 │   4. Change the smallest thing that fixes each item
 └── 5. Re-verify, log it here, and go round again
```

**Principles every version is held to**
- **Every number has context:** a target, a status, or a comparison.
- **Status is never colour alone:** an icon and a label always go with the colour.
- **Every chart's data is reachable without the chart:** through keyboard-accessible tooltips or an equivalent list.
- **Summary first, detail on demand.**
- **Explain it on the page:** if I'd need to explain something in a meeting, the dashboard should explain it instead.

## Iterations by type (Data Quality Dashboard)

Every change is tagged with one bucket, based on its main reason:

| Bucket | Definition |
|---|---|
| **Insight** | Adds information or analysis the user couldn't get before |
| **Usability** | Makes something faster or easier to *do* or *find* |
| **Clarity** | Makes something easier to *understand* |
| **Methodology** | Changes how something is measured, calculated or recorded |
| **Fixes & polish** | Corrects something broken or untidy |

**Total: 62 changes**

```
Usability        ███████████████  15
Clarity          █████████████    13
Methodology      ████████████     12
Fixes & polish   ████████████     12
Insight          ██████████       10
```

**Takeaway:** early versions added capability (Insight); v2.x shifted to making the dashboard understandable (Clarity). v3 and v3.1 added capability again, but only once the core page explained itself, and each new view reuses the same plain-language patterns. v3.1's Methodology changes were what made its Insight possible: an alert is only as clear as the evidence stored behind it. v3.2 was almost all Methodology: once the checks ran daily, *what* they measured mattered more than how the page looked. v3.3 was mostly Usability, bringing the page up to the same standard as the new dashboards; v3.4 closed a gap one of them exposed.

*Counting rule: only user-visible changes count (each row in a Change → Why table, plus each "found and fixed" item). Engineering notes and lessons learned are not counted. v1 is the initial build, shown as a baseline.*

---

## Data Quality Dashboard

Automated data quality checks on the contact center dataset: **[open the live dashboard](https://robbiegerber-nu.github.io/happenbankdemo/quality.html)**.

**Versions**: click the arrow on any version to open its details. To close it, click the arrow again, or use **&#9650; Back** at the bottom of the open section.

<a name="v1"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v1 &middot; Can we trust this data?</b><br>Summary tiles, table &times; dimension scorecard, filterable check results<br><i>Types of change: Baseline (initial build)</i></summary>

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

<p align="right"><a href="#v1">&#9650; Back to v1 (click its arrow to collapse)</a></p>

</details>

<a name="v2"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v2 &middot; Is it getting better?</b><br>Health trend across runs, &quot;what changed&quot; panel, click-to-drill scorecard<br><i>Types of change: Insight 3 &middot; Usability 1 &middot; Fixes &amp; polish 4</i></summary>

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

<p align="right"><a href="#v2">&#9650; Back to v2 (click its arrow to collapse)</a></p>

</details>

<a name="v2-1"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v2.1 &middot; Show me an earlier run</b><br>Run picker defaulting to the latest run, shareable <code>?run=</code> links<br><i>Types of change: Usability 2 &middot; Clarity 1 &middot; Methodology 2</i></summary>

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

<p align="right"><a href="#v2-1">&#9650; Back to v2.1 (click its arrow to collapse)</a></p>

</details>

<a name="v2-2"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v2.2 &middot; Explain it on the page</b><br>Plain-language tooltips everywhere a business user might get stuck; removed a redundant table<br><i>Types of change: Usability 2 &middot; Clarity 4</i></summary>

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

<p align="right"><a href="#v2-2">&#9650; Back to v2.2 (click its arrow to collapse)</a></p>

</details>

<a name="v2-3"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v2.3 &middot; Call it what it is</b><br>Renamed from &quot;Data Product Health&quot; to <b>Data Quality Dashboard</b> everywhere<br><i>Types of change: Clarity 1</i></summary>

| Change | Why | Type |
|---|---|---|
| Renamed **"Data Product Health"** to **"Data Quality Dashboard"**: the page title, the browser tab, and every link in the wiki and README (the wiki link previously just said "Live dashboard") | "Live dashboard" didn't say what the dashboard is about, and "data product" is data-team jargon. The new name says it in plain words, and leaves room for a separate **Contact Center Dashboard** link alongside it later. | Clarity |

*Screenshots for v1–v2.2 show the old title.*

<p align="right"><a href="#v2-3">&#9650; Back to v2.3 (click its arrow to collapse)</a></p>

</details>

<a name="v2-4"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v2.4 &middot; Show what actually changed</b><br>Before-and-now detail for every changed check: what was found, how many records or days, and what happened in the run<br><i>Types of change: Clarity 1 &middot; Methodology 1</i></summary>

**Goal:** "Fail → Pass, 1 column → 0 columns" told a business user *that* something changed, not *what*. Each change should explain itself.

| Change | Why | Type |
|---|---|---|
| **Before / Now cards** in "What changed": a plain-language headline (*Fixed: a data field that was never filled in*), the specific items found in each run with the **records or days affected**, and one line on **what happened in the run** | Turns a status flip into a story a business user can follow, e.g. close date "empty on all 4,502,633 records" became "filled in on 217,168 of 2,782,378 records" | Clarity |
| **Evidence captured with every check**, plus a plain-language summary for every run | The cards need the specific items behind each result (which fields, which days, which products). Rules now store this at check time, and runs 1–5 were back-filled from each run's stored results | Methodology |

**Honest gap:** for two earlier findings the underlying records were later fixed or rebuilt, so their evidence is what the investigation found at the time, and the card says so. One of run 4's three flagged products was never recorded.

<p align="right"><a href="#v2-4">&#9650; Back to v2.4 (click its arrow to collapse)</a></p>

</details>
<a name="v3"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v3 &middot; Look inside the data</b><br>Tabs for column profiles, a daily volume timeline with business events, and a rule catalogue with history<br><i>Types of change: Insight 3 &middot; Usability 2 &middot; Clarity 1 &middot; Methodology 1 &middot; Fixes &amp; polish 1</i></summary>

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

<p align="right"><a href="#v3">&#9650; Back to v3 (click its arrow to collapse)</a></p>

</details>
<a name="v3-1"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v3.1 &middot; Catch it, alert it, prove it's fixed</b><br>15 daily loads with planted problems: every problem caught, alerted as a GitHub Issue and closed when a run confirmed the fix<br><i>Types of change: Insight 3 &middot; Methodology 2 &middot; Clarity 1 &middot; Fixes &amp; polish 2</i></summary>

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

<p align="right"><a href="#v3-1">&#9650; Back to v3.1 (click its arrow to collapse)</a></p>

</details>

<a name="v3-2"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v3.2 &middot; Every warning means something new</b><br>Reviewed all 99 checks so a warning or failure always points at something that needs recording; a clean day now scores 100<br><i>Types of change: Methodology 5 &middot; Insight 1 &middot; Clarity 1 &middot; Fixes &amp; polish 3</i></summary>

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

<p align="right"><a href="#v3-2">&#9650; Back to v3.2 (click its arrow to collapse)</a></p>

</details>

<a name="v3-3"></a>

<details>
<summary title="Click the arrow to open or close this version's details"><b>v3.3 &middot; One look across every dashboard</b><br>Restyled to the dashboard style guide, with links, downloads and table views<br><i>Types of change: Usability 6 &middot; Clarity 2 &middot; Fixes &amp; polish 2</i></summary>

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

<p align="right"><a href="#v3-3">&#9650; Back to v3.3 (click its arrow to collapse)</a></p>

</details>

<a name="v3-4"></a>

<details open>
<summary title="Click the arrow to open or close this version's details"><b>v3.4 &middot; A check for what the checks missed</b><br>New check CON-018 and run #22: 101 of 101 checks pass, score 100<br><i>Types of change: Usability 2 &middot; Methodology 1 &middot; Clarity 1</i></summary>

**Goal:** make sure the error found by the Workforce Management dashboard can't return unnoticed. Also fix what was left over from the restyle.

| Change | Why | Type |
|---|---|---|
| **New check CON-018:** scheduled staff in the 15-minute summary must match agent schedules within 0.1 FTE | Scheduled staff were counted in the wrong 15 minutes and no check compared the two ([what happened](2a-Data-Discovery#user-content-r02)) | Methodology |
| **Tooltips stay open** while the pointer is over them, and hold still on the same item | They vanished before they could be read or copied; WCAG 2.2 AA requires this | Usability |
| **"Filters (n)" button on phones** (also on the Executive Scorecard) | Matches the other dashboards and leaves more room for the data | Usability |
| **One name and date range for the summer 2025 staffing gap** (Jun 8 – Sep 20) | The timeline called it "Summer staffing crunch", Jun 1 – Aug 31, so it looked like two events | Clarity |

**What I learned building v3.4**
- **Using the data is a check too.** All 100 checks passed while single slots were off by up to 16.3 FTE, because the daily totals were right.

<p align="right"><a href="#v3-4">&#9650; Back to v3.4 (click its arrow to collapse)</a></p>

</details>

---

## Landing page

A home page that says what each dashboard is for and what it measures: **[open the landing page](https://robbiegerber-nu.github.io/happenbankdemo/)**. These changes aren't in the Data Quality Dashboard counts above.

<a name="landing-v1"></a>

<details open>
<summary title="Click the arrow to open or close this version's details"><b>v1 &middot; Which dashboard do I need?</b><br>One page that introduces all eleven dashboards and the AI chat<br><i>Types of change: Usability 4 &middot; Clarity 3</i></summary>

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

<p align="right"><a href="#landing-v1">&#9650; Back to v1 (click its arrow to collapse)</a></p>

</details>

<a name="landing-v2"></a>

<details open>
<summary title="Click the arrow to open or close this version's details"><b>v2 &middot; Metric names explain, they don't navigate</b><br>Links to the dashboard became plain-English explanations<br><i>Types of change: Clarity 4 &middot; Usability 1</i></summary>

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

<p align="right"><a href="#landing-v2">&#9650; Back to v2 (click its arrow to collapse)</a></p>

</details>

---

## Operational dashboards

All ten are at v1, so they are baselines and aren't in the counts above. They share one header, disclaimer, KPI list and status rules ([style guide](Dashboard-Style-Guide)), calculate every ratio from totals, and refresh after each daily load that has no failed check.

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

**Found and fixed along the way**

| Found | Fix |
|---|---|
| Keyboard and screen-reader gaps on every dashboard | Skip link, keyboard trend, focus kept after redraws, labelled controls and tables, stronger borders, larger targets |
| Some meaning relied on color | "Better" and "worse" in words, diamond out-of-limit points, hatched waterfall bars |
| The font turned "(1)" into a circled digit | Ligatures turned off |
| Complaint rates skipped days with no complaints | Zero-complaint days are now counted |
| Closed days with callbacks showed an invalid number | Handled in the workforce calculations |
| Scheduled staff counted in the wrong 15 minutes | Corrected at the source and in the data ([R02](2a-Data-Discovery#user-content-r02)), then covered by CON-018 |

<a id="axe"></a>
**Automated accessibility check (Nov 2026).** axe-core 4.14 was run on all 11 dashboards and the AI chat, in light and dark mode, at desktop and phone widths. It confirmed no contrast failures.

| Found | Fix |
|---|---|
| Some scrolling tables had no keyboard stop | A table that scrolls is now reachable with Tab and has a name; one that fits is left out of the Tab order |
| 97 spoken names on Data Quality didn't contain the visible words, which matters for voice control | Names now include the words shown |
| The drill-down path's label might not be read | Given a role |
| The disclaimer sat outside the page's landmarks | Now a named region |

Afterwards it reported no violations in the states tested, including with tables and Data Quality's tabs open. It left some text contrast undecided (gradients, charts); at desktop width that was measured separately and passed. Header menus, tooltips and the "i" explanations weren't all tested open.

**Still open:** a screen-reader test on all eleven pages.

---
← [3a — Dashboard Design & First Version](3a-Dashboard-Design) · [Home](Home) · **Next:** [3c — AI Chat in the Dashboard](3c-AI-Chat) →
