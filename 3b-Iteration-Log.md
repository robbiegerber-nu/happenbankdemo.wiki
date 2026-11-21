# 3b — Iteration Log

How the dashboards evolve, version by version, and why. The first dashboard I iterated on is the **[Data Product Health dashboard](https://robbiegerber-nu.github.io/happenbankdemo/)**. It's deliberately small, so the iteration process is the focus.

## How I iterate

```
 ┌─► 1. Ship a small version that answers the core question
 │   2. Review it: against the business questions, the data, and on real screens (desktop, phone, dark mode)
 │   3. Write down what's missing, confusing or broken
 │   4. Change the smallest thing that fixes each item
 │   5. Re-verify: data reconciles, no console errors, layout holds at every size
 └── 6. Log it here with before/after screenshots
```

Principles I hold each version to:
- **Every number has context:** a target, a status, or a comparison.
- **Status is never colour alone:** an icon and a label always go with the colour.
- **Every chart has a table twin**, readable without the chart.
- **Summary first, detail on demand.**

---

## v1: "Can we trust this data?" (published 21 Nov 2026)

**Scope (deliberately small):**
1. Summary tiles: overall health score, checks run, tables and rows monitored.
2. Health scorecard: tables × six quality dimensions, with status icon + label + score and a hover tooltip.
3. Check results: every rule with its description, measured value and thresholds, filterable by status, dimension, table and text.

**Data:** discovery run 1 (96.8 / 100, 2 failures).

![Dashboard v1](images/dashboard-v1.png)

**What worked**
- The scorecard answered "where are the problems?" at a glance: two red cells stood out immediately.
- Plain-English rule descriptions and "expected" notes meant a failure could be understood without reading SQL.

**What review found**
| # | Problem | Type |
|---|---|---|
| 1 | No history: after fixing issues there was no way to *show* the data got better | Missing capability |
| 2 | No context for change: which checks changed since last time? | Missing capability |
| 3 | The scorecard and the check list were disconnected: you had to re-create the filter by hand | Usability |
| 4 | "Checks run" tile: the Fail count wrapped onto its own line | Layout bug |
| 5 | Measured values read "1 rows", "1 days" | Copy bug |
| 6 | The two failures were real data defects | Data (fixed, see [Data Discovery](2-Data-Discovery)) |

---

## v2: "Is it getting better?" (21 Nov 2026)

**Data:** discovery runs 1–5 (latest 98.4 / 100).

| v1 problem | v2 change | Why |
|---|---|---|
| No history | **Health over time**: score trend by run, plus a runs table with what changed in each run | Shows the effect of fixes; the table twin makes it readable without the chart |
| No context for change | **Hero tile shows the change vs. the previous run** (▲/▼ with value). New **"What changed since the previous run"** panel lists every rule that changed status (e.g. Fail → Pass), with before and after values | Reviewers want to know what moved, not re-read 99 rows |
| Disconnected scorecard | **Drill-down**: click (or press Enter on) any scorecard cell to filter the check results to that table and dimension, plus a *Clear filters* button | Summary first, detail on demand |
| — | Scorecard tooltips now show **each table's score in every run** | Spot tables that are improving or regressing |
| — | Check results show **"was Fail" / "was 8 rows"** next to changed values, and **"new rule"** on rules added this run | Same context, at row level |
| Tile wrapping | Pass / Warn / Fail counts laid out on one row | Layout bug fixed |
| "1 rows" | Correct singular and plural units | Copy bug fixed |

![Dashboard v2](images/dashboard-v2.png)

**Found and fixed while building v2**
- **Sideways scrolling on phones.** Hidden screen-reader labels in the scorecard's empty cells were positioned relative to the whole page instead of their scrolling container, making the page 654px wide on a 375px phone. Fixed by anchoring them to the container.
- **Unreadable chart text on phones.** The trend chart scaled down as a whole, shrinking 11px labels to about 5px. It now redraws at the container's real width, so text stays full size at any screen size.
- **New data, new edge cases.** The schema-wide rules added in run 4 created a scorecard row with no table behind it ("— rows ·"). It now reads "Checks that span every table". The new units read "1 columns"; singular/plural now covers every unit.

**Verified:** desktop (1280px), phone (375px), light and dark mode, chart and scorecard tooltips, keyboard focus on scorecard cells, drill-down filtering, no console errors, and dashboard data reconciling with the database.

---

## Backlog: ideas for v3
- **Column profile explorer:** pick a table to see NULL %, distinct counts and top values per column (the data is already exported).
- **Daily volume timeline** per table, with outlier days marked and annotated (the outage, holidays, hiring surge).
- **Rule catalogue view:** all rules with their SQL and history of results.
- **Automated runs:** schedule discovery and alert when a rule moves to Fail.

---
← [2 — Data Discovery](2-Data-Discovery) · [Home](Home)
