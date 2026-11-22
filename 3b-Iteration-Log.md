# 3b — Iteration Log

This page records how each dashboard evolves, version by version, and why.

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

## Iterations by type

Every change is tagged with one bucket, based on its main reason:

| Bucket | Definition |
|---|---|
| **Insight** | Adds information or analysis the user couldn't get before |
| **Usability** | Makes something faster or easier to *do* or *find* |
| **Clarity** | Makes something easier to *understand* |
| **Methodology** | Changes how something is measured, calculated or recorded |
| **Fixes & polish** | Corrects something broken or untidy |

**Total: 30 changes**

```
Clarity          ████████  8
Usability        ███████   7
Insight          ██████    6
Fixes & polish   █████     5
Methodology      ████      4
```

**Takeaway:** early versions added capability (Insight); v2.x shifted to making the dashboard understandable (Clarity). v3 added capability again, but only once the core page explained itself, and each new view reuses the same plain-language patterns.

*Counting rule: only user-visible changes count (each row in a Change → Why table, plus each "found and fixed" item). Engineering notes and lessons learned are not counted. v1 is the initial build, shown as a baseline.*

---

## Data Quality Dashboard

Automated data quality checks on the contact center dataset: **[open the live dashboard](https://robbiegerber-nu.github.io/happenbankdemo/)**.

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
- Two real data defects, fixed in [Data Discovery](2-Data-Discovery)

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

<details open>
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
<a name="next"></a>

<details>
<summary title="Click the arrow to open or close the plan for v3.1"><b>Next: v3.1, automated runs and alerts</b></summary>

- **Daily data feeds** for 1–15 Nov 2026, some with planted problems (duplicates, missing feeds, timezone errors) and later correction files.
- **Load one day at a time**, run the checks, and **open a GitHub Issue** when a day goes bad; close it when the fix arrives.
- Every problem recorded as an **incident** with its cause, impact, fix and fixing file; see [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline).
- Every run kept as history, so the dashboard shows each problem appearing and being fixed.

<p align="right"><a href="#next">&#9650; Back to the v3.1 plan (click its arrow to collapse)</a></p>

</details>

---
← [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline) · [Home](Home)
