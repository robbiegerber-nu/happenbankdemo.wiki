# Iteration Log — Executive Scorecard

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Executive Scorecard**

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
| [**v1.8**](#user-content-exec-v1-8) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands)) | 1 |
| [**v1.9**](#user-content-exec-v1-9) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol)) | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). It was also part of the rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards).

## Details

<a name="exec-v1-9"></a>

<details>
<summary><b>v1.9 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol) round.

</details>

<a name="exec-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands) round.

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

**What I changed:** the 24-month trend labeled months "Feb", "Mar", with the year only on January. Every mark now reads 2/26, 3/26. Quarter marks already carried the year (Q1 '26) and stay. Every month still fits on a desktop. Part of the shared [dates on axes](3b-Iteration-Log-Operational-Dashboards#user-content-ops-dates) round.

</details>

<a name="exec-v1-5"></a>

<details>
<summary><b>v1.5 &middot; Zoomed trends that say so</b> &nbsp;(1 change)</summary>

| Change | Why | Type |
|---|---|---|
| **The trend chart and the tiles' small trends are zoomed in,** with a line that says so and a "Start at zero" button. One choice controls both | Replaces [v1.3](#user-content-exec-v1-3): small changes can be seen, and nobody is misled. Part of a [change to every dashboard](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zoom) | Insight |

</details>

<a name="exec-v1-4"></a>

<details>
<summary><b>v1.4 &middot; Contacts per day, and an event key</b> &nbsp;(2 changes)</summary>

**Request:** fix the other data visualization practices that weren't being followed.

| Change | Why | Type |
|---|---|---|
| **Contacts offered is drawn per day, and its card adds the change per day** | Months and quarters differ in length. October 2026's +4.3% is +0.9% a day | Methodology |
| **A key under the trend lists the numbered events** | The numbers meant nothing without hovering | Clarity |

Part of a [change to every dashboard](3b-Iteration-Log-Operational-Dashboards#user-content-ops-viz).

</details>

<a name="exec-v1-3"></a>

<details>
<summary><b>v1.3 &middot; Charts that start at zero</b> &nbsp;(1 change)</summary>

**Request:** no chart on any dashboard should have a cut-off axis.

| Change | Why | Type |
|---|---|---|
| **The trend chart and the tiles' small trends start at zero** | A cut-off axis makes a small change look large. Part of a [change to every dashboard](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zero) | Methodology |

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
← [Landing page](3b-Iteration-Log-Landing-Page) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Self-Service & Channel Shift](3b-Iteration-Log-Self-Service-and-Channel-Shift) →
