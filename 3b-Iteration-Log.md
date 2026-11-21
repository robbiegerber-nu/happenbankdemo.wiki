# 3b — Iteration Log

How the **[Data Quality Dashboard](https://robbiegerber-nu.github.io/happenbankdemo/)** evolved, version by version, and why. I kept it deliberately small so the iteration process is the focus.

## At a glance

| Version | Theme | Headline changes |
|---|---|---|
| [v1](#v1-can-we-trust-this-data) | *Can we trust this data?* | Summary tiles, table × dimension scorecard, filterable check results |
| [v2](#v2-is-it-getting-better) | *Is it getting better?* | Health trend across runs, "what changed" panel, click-to-drill scorecard |
| [v2.1](#v21-show-me-an-earlier-run) | *Show me an earlier run* | Run picker defaulting to the latest run, shareable `?run=` links |
| [v2.2](#v22-explain-it-on-the-page) | *Explain it on the page* | Plain-language tooltips everywhere a business user might get stuck; removed a redundant table |
| [v2.3](#v23-call-it-what-it-is) | *Call it what it is* | Renamed from "Data Product Health" to **Data Quality Dashboard** everywhere |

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
- **Explain it on the page:** if I'd need to explain something in a meeting, the dashboard should explain it instead *(added in v2.2)*.

---

## v1: Can we trust this data?

**Goal:** a small first version answering one question. **Data:** run 1 (96.8, 2 failures).

| Built | Why |
|---|---|
| Summary tiles: health score, checks run, tables and rows monitored | One-glance answer before any detail |
| Scorecard: tables × six quality dimensions, status icon + label + score | Shows *where* problems are, not just how many |
| Check results: every rule with description, measured value and limits, filterable | The evidence behind every score |

![Dashboard v1](images/dashboard-v1.png)

**Review found:**
- no history to show the data improving
- no view of what changed between runs
- the scorecard and the check list weren't connected
- two small layout/copy bugs
- two real data defects, fixed in [Data Discovery](2-Data-Discovery)

---

## v2: Is it getting better?

**Goal:** prove the fixes worked. **Data:** runs 1–5 (latest 98.4).

| Change | Why |
|---|---|
| **Health over time** trend chart | Shows the effect of each fix across runs |
| **Change vs. previous run** on the score tile (▲ +3.1) and a **"What changed"** panel (e.g. Fail → Pass) | Reviewers want to know what moved, not re-read 99 rows |
| **Click a scorecard cell** to filter the check results to it | Summary first, detail on demand |
| Per-run scores in scorecard tooltips; "was Fail" / "new rule" on check rows | The same "what changed" context at every level |
| Fixed tile wrapping and "1 rows" | Polish noticed in v1 review |

![Dashboard v2](images/dashboard-v2.png)

<details><summary>Found and fixed while building v2</summary>

- **Phone sideways scrolling:** hidden screen-reader labels widened the page to 654px on a 375px phone; anchored them to their container.
- **Tiny chart text on phones:** the chart shrank as a whole (11px text became about 5px); it now redraws at its real width.
- **New-data edge cases:** a scorecard row with no table behind it read "— rows ·", and units read "1 columns"; both fixed.
</details>

---

## v2.1: Show me an earlier run

**Request:** open on the latest run, but let reviewers look back at any run, e.g. what run 1 flagged before the fixes.

| Change | Why |
|---|---|
| **"Viewing" run picker**, defaulting to the latest run | The current state comes first; history is one click away |
| Every section follows the selected run | An old run should read exactly as it did at the time, including its own "what changed" |
| **"You're viewing an earlier run"** banner with *Back to latest* | An old run can never be mistaken for today's state |
| **Shareable `?run=3` links**; Back/Forward move between runs | Lets you point a colleague at a specific run |
| Each run exported separately, with rule wording **as it was at that run** | History isn't rewritten when rules are refined later |

<details><summary>Engineering note and verification</summary>

Switching runs meant every section had to redraw cleanly, so the script was restructured around one "current run" state with event handlers wired once. A request counter ignores slow responses if you switch quickly. Verified: default load, dropdown, chart click, Back/Forward, deep links, invalid `?run=99` (falls back to latest), phone in dark mode.
</details>

---

## v2.2: Explain it on the page

**Goal:** a business user should understand every number without asking anyone. Reviewing v2.1 *as a non-technical viewer* showed the dashboard was correct but assumed too much knowledge: terms like "Validity" and "Warn / fail above", and a score whose maths wasn't visible.

| Change | Why |
|---|---|
| **Removed the runs table** beside the trend chart; the chart now fills the full width | It repeated what the chart's hover already shows, and stretched the chart card, leaving empty space. Less to read, more room for the chart. *Trade-off:* it was the chart's table twin, so the principle was reworded. Run details remain reachable by keyboard tooltips and in the run picker. |
| **"How is the score calculated?"** tooltip on the health score (ⓘ) | A score nobody can explain is a score nobody trusts. It shows the rules (pass = full credit, warning = half, failure = none; important checks count more) and **this run's actual maths**: 254 of 258 points = 98.4. |
| **Warning and failure tooltips** on the Checks run tile listing which checks they are | The answer was already further down the page, but needed scrolling and filtering. Now it's one hover away, in plain words, e.g. "Unusual contact volume days · Customer contacts · 4 days flagged". |
| **Plain-English tooltips on the scorecard column titles** | "Completeness" or "Consistency" is data-team jargon. Each now opens with the simple question it answers ("Is anything missing?", "Do the numbers agree?") plus everyday examples. |
| **Worked example** in the Table score tooltip | Even with the rules explained, the numbers were hard to reproduce. The example lists a real table's checks with their points and adds them up to the exact number in the scorecard (e.g. 13.5 of 14 = 96). |
| **Plain-language tooltips on the Check results column headers** | Headers like "Dimension", "Severity" and "Warn / fail above" weren't self-explanatory. Each now says what the column holds, e.g. "0 days / 10 days means even one flagged day is a warning; more than 10 is a failure." |

![Dashboard v2.2](images/dashboard-v2.2.png)

<details><summary>What I learned building v2.2</summary>

- **Build examples from live data, not static text.** The score maths and the worked example are calculated from the run being viewed, so they always match the numbers on screen.
- **Test explanations against every run, not just the latest.** Run 4 first produced a confusing worked example ("0 of 6"); the example now picks a table with a mix of passes and non-passes.
- **Word findings as findings.** A rule named "No duplicate contact events" read like good news when it warned; tooltips now say "Duplicate contact events found".
- **Keep tooltips short.** The worked example first ran to about 700px tall; putting each check on one line roughly halved it.
- Verified with mouse and keyboard, on desktop and phone, in light and dark mode, across all five runs.
</details>

---

## v2.3: Call it what it is

| Change | Why |
|---|---|
| Renamed **"Data Product Health"** to **"Data Quality Dashboard"**: the page title, the browser tab, and every link in the wiki and README (the wiki link previously just said "Live dashboard") | "Live dashboard" didn't say what the dashboard is about, and "data product" is data-team jargon. The new name says it in plain words, and leaves room for a separate **Contact Center Dashboard** link alongside it later. |

*Screenshots for v1–v2.2 show the old title.*

---

## Backlog: ideas for v3
- **Column profile explorer:** NULL %, distinct values and top values per column (the data is already exported).
- **Daily volume timeline** per table, with outlier days annotated (the outage, holidays, the hiring surge).
- **Rule catalogue:** every rule with its history of results.
- **Automated runs:** schedule discovery and alert when a rule moves to Fail.

---
← [2 — Data Discovery](2-Data-Discovery) · [Home](Home)
