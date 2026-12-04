# Dashboard Style Guide

[Home](Home) › Reference › **Dashboard Style Guide**

<details>
<summary><b>On this page</b> (8 sections)</summary>

- [Brand identity](#brand-identity)
- [Disclaimer (required on every dashboard)](#disclaimer-required-on-every-dashboard)
- [Color story](#color-story)
- [Language and tone](#language-and-tone)
- [Numbers and formatting](#numbers-and-formatting)
- [Layout and navigation](#layout-and-navigation)
- [Charts and interaction](#charts-and-interaction)
- [Accessibility](#accessibility)

</details>

The rules every Happen Bank Contact Center dashboard follows, so the suite looks and reads as one product.

> **Status:** complete (first version, Nov 2026). Every rule below was a deliberate decision; change a rule here first, then in the dashboards.

## Brand identity

- **Look and feel** mirrors the public Happen Bank website (happen.com): warm cream page, white cards, near-black text, brand blue accent, Rethink Sans type.
- **No Happen Bank logo.** The logo is Happen Bank's trademark and we do not have permission to use it. The header uses a text wordmark instead: **Happen Bank Contact Center** with a small "Demo" tag, set in Rethink Sans weight 800 in `--text-primary`.
- **Font:** Rethink Sans (Google Fonts), with `system-ui` as fallback. Headlines weight 800 with tight tracking (−0.02em); body weight 400.
- **Shapes:** 8px radius on buttons and cards, 4px on small controls; flat surfaces with light shadows.
- **Brand gradient** (blue → purple → red-orange → orange) is **decoration only**, used as a thin strip under the header. It never encodes data.

## Disclaimer (required on every dashboard)

A banner at the top of every dashboard that cannot be dismissed, repeated in the footer:

> **Demonstration only.** All data is simulated and does not reflect real customers, employees or performance. Not affiliated with or endorsed by Happen Bank.

## Color story

### Base palette (from happen.com)

| Token | Hex | Use |
|---|---|---|
| `--brand-blue` | `#2626FF` | Primary series, links, focus, selected state |
| `--brand-blue-hover` | `#1E1FCA` | Hover |
| `--brand-blue-active` | `#171897` | Pressed |
| `--brand-purple` | `#AD11E3` | Second series |
| `--page` | `#F7F1ED` | Page background |
| `--surface` | `#FFFFFF` | Chart cards |
| `--surface-warm` | `#FFFDFB` | Secondary surfaces |
| `--text-primary` | `#232222` | Headings, values |
| `--text-secondary` | `#333333` | Body text |
| `--text-muted` | `#636363` | Labels, captions |

### Status colors are reserved for "against target"

**Decision:** brand orange and red-orange are never used as series or category colors. Red-orange means "off target"; brand orange is not used for data at all (it appears only in the decorative gradient). Status colors appear only where a value is compared against a target, or against control limits on control charts, or shows a data quality result.

**Data quality results** keep the words Pass, Warn and Fail, and use the on-target, watch and off-target colors in that order. Unusual days in the daily volume chart use the watch color.

| Status | Wash (backgrounds) | Ink (text, icons, marks) | Meaning |
|---|---|---|---|
| On target | `#03B87B` (brand green) | `#00704A` | Meets or beats target |
| Watch | `#F2A900` (added amber; the site has none) | `#7A5200` | Inside the KPI's watch band, close to target |
| Off target | `#FD4621` (brand red-orange) | `#B8260B` | Misses target beyond the watch band |

#### Watch bands (one per KPI)

**Decision:** each KPI has its own "watch" band sized to how that KPI normally moves, not one rule for all. The bands below are proposed starting values and can be tuned once we see how often each KPI lands in them.

| KPI | Target | Watch (amber) | Off target (red-orange) |
|---|---|---|---|
| Service level, phone (incl. Fraud 80/20) | ≥ 80% | 77.0–79.9% | < 77% |
| Service level, chat | ≥ 85% | 82.0–84.9% | < 82% |
| Service level, email & secure message | ≥ 90% | 87.0–89.9% | < 87% |
| Service level, callback | ≥ 80% | 77.0–79.9% | < 77% |
| ASA, phone | ≤ 30 s | 31–40 s | > 40 s |
| ASA, chat | ≤ 60 s | 61–75 s | > 75 s |
| Abandon rate | ≤ 5.0% | 5.1–6.0% | > 6.0% |
| First contact resolution | ≥ 75% | 72.0–74.9% | < 72% |
| CSAT | ≥ 80% | 78.0–79.9% | < 78% |
| NPS | ≥ +30 | +25 to +29 | < +25 |
| Schedule adherence | ≥ 90% | 88.0–89.9% | < 88% |
| Occupancy (two-sided) | 75–85% | 72–74.9% or 85.1–88% | < 72% or > 88% |
| Quality score | ≥ 85 | 82–84.9 | < 82 |
| Forecast accuracy (daily) | within ±10% | ±10–15% | beyond ±15% |
| Staffing gap (scheduled − required FTE) | ≥ 0 | 0 to −5% of required | below −5% |

#### Trend is shown by the arrow, not the status color

**Decision:** status color means only *where the number is now against its target*. A KPI that is on target but slipping stays green. Its direction is shown by a change arrow next to the value:

- The arrow points the way the number moved (up or down).
- The arrow is colored by whether the move is **good or bad for that KPI**, not by its direction. AHT going up is bad; CSAT going up is good.
  - Improved: brand green (dark text shade)
  - Slipped: brand red-orange (dark text shade)
  - No meaningful change: grey, shown as a flat dash
- The arrow always has a label with the change and the comparison period, e.g. "▼ 2.1 pts vs Oct".

KPIs with no target (AHT, wrap time, volume, IVR containment) get no status color. They are shown in neutral colors with their trend.

The bright wash colors fail contrast as text or marks on cream, so status **text, icons and chart marks** always use the ink shade (see [Accessibility](#accessibility)). Status is never shown by color alone: every status also has an icon and a word.

### Series and category colors

Data series use brand blue, purple, blue tints and greys. Each channel has the same color on every dashboard:

| Channel | Color |
|---|---|
| Phone | Brand blue `#2626FF` |
| Chat | Brand purple `#AD11E3` |
| Email | Warm grey `--control` (`#8A8580`, dark mode `#7E7B78`) |
| Callback | Brand-blue stripes |
| Secure message | Brand-purple stripes |

Stripes keep the five channels apart without relying on color alone.

### Business events on time charts

**Decision:** events are drawn as lines and bands, so readers can see both when an event happened and how long it lasted.

| Event kind | Examples | Drawn as |
|---|---|---|
| One-day event | Product launch, pricing change | Thin vertical line, `--text-muted` at 60%, with a short label at the top |
| Event spanning a period | Two-day online banking outage (Apr 2026), summer 2025 staffing gap | Light shaded band (`--text-muted` at 10–12%) behind the data, with a label at the top left |

- Events are neutral grey. They never use brand or status colors, so they don't compete with the data.
- Lines and bands sit **behind** the data series.
- Hovering an event shows its name, dates and a one-line description.
- Events are numbered markers on the chart. **A key under the chart lists each number, name and start date,** so it works in print and screenshots; hovering adds the description.
- A legend toggle ("Show events") turns all events on or off.

### Control charts

| Element | Style |
|---|---|
| Data line and points | Brand blue |
| Centre line (mean or p̄ of the baseline period) | Solid, `--text-primary` |
| Upper and lower control limits | Dashed, `--text-muted`, labelled "UCL" / "LCL" with their value and the chosen sigma (e.g. "UCL · 3σ") |
| Baseline period | Light neutral shading behind the points used to calculate the limits |
| Point outside the limits | Filled red-orange ink `#B8260B` **diamond**, larger than normal points |
| Point flagged by a run rule | Brand-blue point with an amber ink `#7A5200` ring |
| Low-sample point (below minimum n) | Hollow grey point, excluded from the limits |

**Decision:** control charts use the two status colors to separate the two kinds of signal. Red-orange is a sharp break outside the limits. Amber is a pattern building up inside them (8 in a row on one side of the centre line, 6 in a row trending, 2 of 3 beyond 2σ). Here status colors compare against the control limits rather than a target. A run rule flags the point that completes the pattern and any that continue it. Hovering a flagged point names the rule that caught it.

**By-category view:** categories sit on the x-axis, and each one's limits come from its own day-to-day variation around the whole-center result. It is turned off for volume and complaint categories, which are sizes or parts of one total.

### Dark mode

**Decision:** every dashboard, including the Data Quality Dashboard, supports light and dark themes:

- The dashboard opens in the viewer's system setting (`prefers-color-scheme`).
- A toggle in the header switches themes, and the choice is remembered on that device.
- The website is light-only, so the dark theme is derived from the brand palette. Brand blue `#2626FF` is too dark to read on a dark background, so dark mode uses lighter versions of the brand and status colors.

Dark tokens (checked for WCAG AA contrast, Nov 2026). In dark mode the status colors are light enough to serve as both wash and ink:

| Token | Light | Dark |
|---|---|---|
| `--page` | `#F7F1ED` | `#141313` |
| `--surface` | `#FFFFFF` | `#1E1D1D` |
| `--surface-warm` | `#FFFDFB` | `#2A2828` |
| `--text-primary` | `#232222` | `#F7F1ED` |
| `--text-secondary` | `#333333` | `#D6D0CC` |
| `--text-muted` | `#636363` | `#9E9A97` |
| `--brand-blue` | `#2626FF` | `#8080FF` |
| `--brand-purple` | `#AD11E3` | `#C95BF0` |
| On target | `#03B87B` | `#2FD39A` |
| Watch | `#F2A900` | `#F2B92E` |
| Off target | `#FD4621` | `#FF6E4F` |

## Language and tone

### KPI names

**Decision:** dashboards use standard contact center industry terms ("service level", "abandon rate", "AHT", "FCR", "adherence"), matching the wiki's [KPI Definitions](Data-Dictionary-KPI-Definitions) page.

- Every KPI label has a hover or tap definition in plain English, with the formula and the target, e.g. *Abandon rate: the share of customers who hung up before reaching an agent. Abandoned ÷ offered. Target ≤ 5%.*
- Executives get help from those definitions and from plain-language summary lines; the labels themselves stay standard.
- One name per KPI everywhere: on tiles, charts, filters, tooltips and in the AI chat.

### Chart titles

**Decision:** the title style depends on the dashboard's job.

| Dashboard | Title style | Example |
|---|---|---|
| Executive Scorecard | **States the finding** | "Phone missed service level 3 months running" |
| Performance Driver Explorer | **States the finding** for the current selection | "Fraud volume drove 70% of the AHT increase" |
| Operational dashboards (Service & Access, WFM, Coaching, CX, Launch, Persona, Self-service) | **Names what the chart shows** | "Service level by queue, last 30 days" |
| Process Stability Monitor (control charts) | **Names what the chart shows** | "Abandon rate, weekly, 3σ limits" |

- Finding titles are generated from the data for the current filters. When no clear finding exists, the title falls back to naming the chart, never to a vague statement.
- Finding titles always include the number and the period, so they can be checked against the chart.
- Every chart, whatever its title style, has a smaller subtitle naming the metric, the grain and the period, e.g. "Service level %, monthly, Nov 2025 – Oct 2026".

### Tone

**Decision:** all dashboard text (summary lines, titles, tooltips, notes, and the AI chat's answers) is **neutral and factual**.

- Say **what changed, by how much, and against what**: "Abandon rate rose to 6.4%, 1.4 pts above target, driven by Tuesday mornings."
- Short sentences, active voice, no filler ("It is interesting to note that…").
- No exclamation marks, emoji, hype or alarm words ("huge", "disaster", "crushing it").
- No blame. Describe the metric, not the person: "AHT for Team 4 is 48 s above the center average", not "Team 4 is slow".
- State causes only when the data shows them. Otherwise say "coincides with" or "is concentrated in", not "caused by".
- Say when a number is uncertain, e.g. "based on 22 surveys".
- **No statistics terms on the page, or in an Ask the data answer.** The chance test is 3 standard errors, but pages and answers say what it means: "beyond chance" is "too big to be everyday ups and downs", "within chance" is "too small to tell apart from everyday ups and downs", and on Agent & Team Coaching a marked gap is a "clear gap". "Standard error", "standard deviation", "σ" and "significant" stay in the wiki, except on the Process Stability Monitor, whose control limits are set in σ.
- **Ask the data answers are in business language.** The answer comes first, then what it's based on. No shorthand: "points" not "pts", "the first 4 weeks after launch" not "weeks 0–3", "more contacts than expected" not "contacts against expected". The rule covers the AI's answers, the suggested answers and the wording the page hands the AI ([details](3c-AI-Chat#business-language)).

### Short forms

**Decision:** full names where there is room, short forms where space is tight.

| Use the full name | Use the short form |
|---|---|
| Page and section headings | Chart axes and legends |
| Executive Scorecard tiles | Table column headers |
| Finding titles and summary lines | Filter and dropdown labels |
| Tooltips and definitions (always) | Small tiles and phone layouts |

Approved short forms (no others): **AHT** average handle time · **ASA** average speed of answer · **FCR** first contact resolution · **CSAT** customer satisfaction · **NPS** net promoter score · **CES** customer effort score · **SL** service level (axes and columns only) · **IVR** interactive voice response · **FTE** full-time equivalent · **WFM** workforce management · **UCL / LCL** upper / lower control limit.

### "So what" lines

**Decision:** one-sentence "so what" lines appear **only on the Executive Scorecard and the Performance Driver Explorer**, under their main charts and KPI tiles. Operational dashboards and control charts do not have them.

- A "so what" line names the **likely driver** and, where useful, **where to look next**: "Concentrated in the Fraud queue, 9–11 am. See Workforce Management for staffing in those intervals."
- It follows the tone rules: evidence only, "coincides with" unless the data shows a cause, and no blame.
- It is generated from the data for the current filters. When the data shows no clear driver, the line is left out, never filled with a generic statement.
- At most one per chart or tile.

### Capitalization

**Decision:** sentence case everywhere: page and chart titles, subtitles, labels, buttons, filters and tooltips. This matches the Data Quality Dashboard and happen.com.

- Example: "Service level by queue, last 30 days", not "Service Level by Queue, Last 30 Days".
- Keep capitals for approved short forms (AHT, FCR, UCL), proper names (Happen Bank, Fraud queue, High-Yield Savings) and month and day names.
- No ALL CAPS for emphasis. Use weight or color tokens instead.

## Numbers and formatting

### Percentages

**Decision:** percentages show **one decimal place**, and changes in a percentage are written in **percentage points**.

- Values: "82.4%", "5.0%", "100.0%". Keep the trailing zero so columns line up.
- Changes: "+1.2 pts", "−0.8 pts", using a true minus sign (−), with "pt" for exactly 1.0 ("+1.0 pt").
- A relative change, when one is needed, is labelled as such: "volume +12.5% vs Oct".
- Status is decided on the **displayed (rounded) value**, rounded half up to one decimal, so a tile never shows a number that contradicts its color. For example, 79.96% displays as "80.0%" and counts as on target.
- The customer effort score (1–7) shows two decimals, because real changes are often under 0.1.
- Data quality failure rates and limits under 1% show three decimals ("0.010%"), because one decimal would show them as 0.0%.
- Driver contributions (mix, rate and total) show two decimals for rates and one for seconds, because many real drivers are under 0.1. Volume contributions are whole numbers.
- Axis ticks may drop the decimal ("80%") when every tick is a whole number.

### Durations

**Decision:** handle-type times read as minutes and seconds; wait-type times read in seconds, matching how their targets are set.

| Measure | Format | Examples |
|---|---|---|
| AHT, talk, hold, wrap | `Xm YYs` | "6m 12s", "0m 48s" on tiles; "48s" allowed in tight table cells |
| ASA, longest wait (under 2 minutes) | `N s` | "28 s", "1 s" |
| ASA, longest wait (2 minutes or more) | `Xm YYs` | "2m 15s" |
| Email, secure message, callback response times | hours or days | "3.4 h", "1.2 d" |
| Changes in a duration | signed, same unit as the value | "+14 s", "−1m 05s" |

- Times are rounded to whole seconds for display; status uses the displayed value, as for percentages.
- Never use clock-style `m:ss` ("6:12"), which can be misread as a time of day.
- Chart axes use one unit per axis (seconds or minutes), stated in the axis title.

### Large numbers

**Decision:** short form on tiles and chart labels, full figures in tables and tooltips.

| Where | Format | Examples |
|---|---|---|
| KPI tiles, chart data labels, axis ticks | Short, up to 3 significant digits | "184K", "5.9M", "1.24M", "950" |
| Tables, tooltips, exports | Full, with thousands separators | "184,312", "5,912,404" |

- Suffixes: **K** thousand, **M** million, **B** billion, with no space ("184K").
- Numbers under 1,000 are never shortened.
- Hovering a shortened number always shows the full figure.
- Changes follow the same rule: "+12.4K contacts" on a tile, "+12,388" in a tooltip.
- Rates per 1,000 are written out: "2.3 complaints per 1,000 contacts".

### Dates and weeks

**Decision:** US-style dates with the month name in text, short numeric dates **with the year** on chart axes, and weeks that **start on Sunday**.

| Where | Format | Examples |
|---|---|---|
| Full date | `Mon D, YYYY` | "Nov 15, 2026" |
| Date in the current year, tight spaces | `Mon D` | "Nov 15" |
| Month | `Mon YYYY` | "Nov 2026" |
| Week | "Week of" + Sunday date | "Week of Nov 15, 2026" |
| Date range | en dash, year once if shared | "Nov 1–15, 2026", "Nov 2025 – Oct 2026" |
| Time of day | 12-hour with am/pm | "9:30 am", "9–11 am" |
| Data freshness | date plus time zone | "Data through Nov 15, 2026 · refreshed Nov 16, 6:05 am CT" |
| **Axis mark, day or week** | `M/D/YY`, no leading zeros | "9/7/25", "11/15/26" |
| **Axis mark, month** | `M/YY`, no leading zero | "12/25", "1/26" |

- **Axis marks always show the year**, on every mark, so a change of year is never hidden. They use the shortest numeric form to save space; when marks would touch, label every second (or third) mark rather than drop the year. A weekly axis is labeled by each week's Sunday.
- **Everywhere else, spell the month out:** titles, subtitles, hover text, tables, menus and notes keep "Nov 15, 2026". Numeric dates are ambiguous outside the US, so they are kept to axis marks, where the full date is one hover away.
- Day names are shortened to three letters in tight spaces ("Tue").

**Data note:** `cc.dim_date.week_start` uses Postgres `date_trunc('week')`, which starts weeks on **Monday**. Dashboard weekly figures must not use that column. They use a Sunday week start (`full_date - extract(dow FROM full_date)::int`), ideally added to `dim_date` as `week_start_sun` and carried into the dashboard data cubes, so every weekly number on the dashboards agrees.

### Default time windows

**Decision:** each dashboard opens on the period that suits its job, and **only complete periods can be chosen**: a week runs Sunday to Saturday, and months are calendar months. A week or month still in progress is never offered.

| Dashboard | Opens on | Trend context |
|---|---|---|
| Executive Scorecard | Last full calendar month; can switch to calendar quarters | Month: 13-month sparkline per KPI, vs prior month or same month last year. Quarter: 8-quarter sparkline, vs prior quarter or same quarter last year |
| Service & Access Operations | Latest complete month, daily, one channel at a time (Phone first), because service level targets differ by channel. Can switch to 1 complete week (Sunday to Saturday) or 3 complete months | Interval heatmap for the same period; compared with the week, month or 3 months before. The Ending menu lists the last 52 weeks, or complete months |
| Performance Driver Explorer | Last full month **vs** the month before | "What changed?" compares the two periods |
| Process Stability Monitor | 6 months ending with the last complete month, weekly | Baseline defaults to the 6 months before that window, so weekly limits have at least 20 points. Daily is available, but Sundays (email and secure message only, few contacts) widen the daily limits of several KPIs |
| Workforce Management | Latest complete month, daily, one agent group at a time (Phone first); can switch to 1 complete week or 3 complete months | Average day by 15 minutes; compared with the week, month or 3 months before |
| Agent & Team Coaching | Last full month | 6-month trend per agent; quality over 3 months |
| Customer Experience | Last full month, compared with the month before | 13-month trend. Changes within chance (under 3 standard errors) are neutral, not improved or slipped |
| Product Launch Impact | Most recent launch, 8 weeks before to week 12 after | Weeks are counted from launch day, not Sunday. Baseline is weeks −8 to −3, before the announcement. Data from November 2026 is left out, because its simulated days repeat October's |
| Customer & Persona Insights | Last full quarter, compared with the quarter before | 13-month trend per group, all on one scale. Gender, income and language are left out on purpose |
| Self-Service & Channel Shift | Last 13 months, monthly, ending with the last full month | Compared with the same month last year, because channel use is seasonal |

- "Last full month" means the most recent month with complete data. A partial week or month is never offered, so a part-period is never compared with a full one.
- Choosing a different length keeps your place: a month becomes the last week ending in it, and a week becomes the month its Saturday falls in. A chosen week carries between Service & Access and Workforce; month-only dashboards take the month.
- The selected period is always printed in the chart subtitle.

## Layout and navigation

### Site structure

**Decision:** one site on GitHub Pages, with a shared header and top navigation bar on every dashboard, including the existing Data Quality Dashboard.

The shared header contains, from left to right:

1. **Wordmark:** "Happen Bank Contact Center" with the "Demo" tag
2. **Navigation bar:** the dashboards, grouped by tier
3. **Data-freshness badge:** "Data through Nov 15, 2026 · all checks passing", linking to the Data Quality Dashboard. The date is the page's own data date. Dashboards are refreshed after a daily load only when no check failed, so after a bad load the badge reads "newer data to Nov 16, 2026 not shown yet"
4. **Theme toggle:** light / dark

The disclaimer banner sits directly under the header on every page, followed by the thin brand-gradient strip.

| Nav group | Dashboards |
|---|---|
| **Overview** | Executive Scorecard |
| **Operations** | Service & Access · Workforce Management · Agent & Team Coaching |
| **Analysis** | Performance Driver Explorer · Process Stability Monitor |
| **Customers** | Customer Experience · Customer & Persona Insights · Product Launch Impact · Self-Service & Channel Shift |
| **Data** | Forecasting & Staffing · Data Quality Dashboard |

- The current dashboard is marked in the nav with brand blue and an underline, not color alone.
- On phones the nav collapses into a menu button.
- Each dashboard has its own URL, so it can be bookmarked and linked to directly.
- All dashboards share one stylesheet of tokens from this guide, so changing a color changes it everywhere.

### Filters across dashboards

**Decision:** only the **date range** carries over when moving between dashboards. All other filters (channel, queue, site, team, persona and so on) reset to the new dashboard's defaults.

- The date carries over **only after a user has changed it**. Until then, each dashboard opens on its own default window (see [Default time windows](#default-time-windows)).
- If a carried-over date doesn't suit a dashboard (e.g. one day on the Process Stability Monitor, which needs enough points for limits), the dashboard widens to its minimum and says so: "Showing 6 months; control limits need at least 20 points."
- A "Reset to default" link next to the date filter returns to the dashboard's own window.
- Filters are written into the URL, so a shared link opens with exactly the same view.

### Filter bar

**Decision:** each dashboard's filters sit in a **sticky bar** directly under the disclaimer, which stays visible while scrolling.

- **Order, left to right:** date range first, then the dashboard's filters from broadest to narrowest (channel → queue → site → team), then "Reset to default".
- **Active filters** show as removable chips with their value ("Channel: Chat ×"), under the page title. A filter left at its default shows no chip.
- **A pick is the exception:** a day or month clicked on a chart, or a row picked from a list, gets its chip in the sticky bar instead, so it stays in view while scrolling (see [Picking from a chart or a list](#picking-from-a-chart-or-a-list)).
- **Up to about 6 filters** in the bar. A dashboard that needs more (the Performance Driver Explorer) adds a "More filters" dropdown in the same bar rather than a side panel.
- **Phones:** the bar collapses into a single "Filters (2)" button showing the number of active filters, which opens a full-screen sheet.
- The bar uses `--surface` with a bottom border, so charts scroll underneath it cleanly in both themes.

### KPI definitions

**Decision:** every KPI has a small **ⓘ info icon** next to its label. Clicking or tapping it opens a popover with:

1. The **full name** and a one-sentence plain-English definition
2. The **formula**, in words ("Abandoned ÷ offered")
3. The **target** and **watch band**, when the KPI has them
4. Any **exclusions** ("Excludes abandons under 5 seconds")
5. A **"Full definition"** link to that KPI on the wiki's [KPI Definitions](Data-Dictionary-KPI-Definitions) page, which opens in a new tab

- The wiki stays the single source: popover text is generated from the same definitions file, never written by hand on each dashboard.
- Hovering the KPI label itself still shows the short one-line definition; the ⓘ icon is for the full detail.
- The popover is reachable by keyboard and closes with Esc.

### Page help

**Decision:** an explanation of how to read a page ("How to read this page", "How the limits and signals work") is a **light-blue pill that opens a section in the page when clicked**. It is never a hover.

- **Looks clickable:** brand-blue border and text on a pale blue fill, with a down arrow that turns up when the section is open. Blue text alone didn't read as something to click.
- **Click, not hover:** the text is several bullets long, a hover box would cover the tiles and close when the mouse moves, and phones and keyboards can't hover. The ⓘ popovers and "View as table" open on click too.
- **One style everywhere:** shared code (`details.how` in `site.css`) on Agent & Team Coaching, Process Stability Monitor and the Performance Driver Explorer. The same light-blue pill is used for Workforce's zoom controls.
- Opens with Enter or Space, and is 44px tall on phones.

### Phone support

**Decision:** phone support depends on the dashboard's job. Every page is readable at phone width (no horizontal page scroll, 16px side margins), but only some are fully interactive there.

| Level | Dashboards | On a phone |
|---|---|---|
| **Fully usable** | Executive Scorecard, Service & Access, Workforce Management, Agent & Team Coaching, Customer Experience, Data Quality | Every chart and filter works. Tiles stack in one column, tables scroll sideways inside their card, the filter bar becomes "Filters (n)". |
| **Readable summary** | Performance Driver Explorer, Process Stability Monitor, Product Launch Impact, Customer & Persona Insights, Self-Service & Channel Shift | Read-only. Shows the current view's headline chart and finding, plus a note: "Open on a larger screen to drill down and compare." |

- The breakpoint is 768px: below it, phone rules apply.
- Touch targets are at least 44 × 44px.
- Hover information is available by tap on phones.

## Charts and interaction

### Chart types

**Decision:** no pie, donut, gauge or 3D charts. They encode values as angles, areas or depth, which people read far less accurately than lengths and positions.

| Instead of | Use |
|---|---|
| Pie or donut for a mix (channel mix, reason mix) | 100% stacked bar, or sorted horizontal bars |
| Gauge for one KPI against target | Bullet chart, or a KPI tile with status and target |
| 3D anything | The 2D version |

Approved chart types:

| Chart | Use for |
|---|---|
| Line | Trends over time |
| Vertical bar | Counts per period |
| Horizontal bar, sorted | Comparing categories (queues, teams, reasons) |
| Stacked / 100% stacked bar | Mix and composition |
| Bullet chart | A value against its target and watch band |
| Heatmap | Day × interval patterns. One hue (brand blue), stronger color is always less favorable (or busier, for volume); status colors are not used. The scale tops out at the 98th percentile |
| Scatter / quadrant | Two KPIs per agent or team (e.g. AHT vs FCR) |
| Control chart (p′ or XmR) | Process stability |
| Waterfall | Explaining a change (mix vs rate) in the explorer |
| Sparkline | Trend inside a KPI tile |
| Small multiples | The same chart repeated per category |
| Table | Exact values and rankings |

- **Trend lines are zoomed in to their values, and say so.** Starting every axis at zero turned many trends into straight lines. A zoomed axis makes changes look bigger, so the reader is always told and can switch.
  - **A line above the chart** says where the scale starts, in plain words ("Zoomed in to show detail. This scale starts at 36%, not 0%, so changes look bigger than they would on a full scale."), with a **"Start at zero"** button. It is never only a tooltip or an icon. It is part of the chart's spoken description, and is hidden in the table view.
  - Small trends in a set share one line and one button: the Executive tiles, the Coaching agent charts and the Persona groups.
  - The choice applies to the whole dashboard and stays for other cards and filters. A copied link keeps it and Reset returns to zoomed, except on the Data quality dashboard, where it lasts until the page is reloaded.
  - The scale includes every point, the target, the watch range and any normal range. Its range is at least 5% of the measure's typical value, so noise doesn't fill the chart, and it starts on a labelled round number.
  - If the zoomed scale would reach zero, or nearly, the chart starts at zero with no line and no button. Measures that cross zero keep zero on the axis.
  - Percentages stop at 100%, unless a value is higher.
  - **Control charts** are scaled to their limits, because the limits are what the reader compares with. They show the line, without a button.
  - New trends use the shared `Site.trendAxis` and `Site.axisNote`, so the wording and behavior match.
- **Bars, stacked bars, areas and profiles always start at zero,** with no button. A bar's length is its value, so cutting it off would mislead. Charts of a gap or change put zero, meaning no difference, on the axis. Time axes and heatmap colors aren't value axes.
- Waterfall charts show the change since the comparison period, starting at zero. The two totals are drawn as points, with their values beside them. Raised is brand blue and lowered is purple **hatching**, because solid blue and purple look alike in red-green color blindness. Status colors are not used.
- **Totals over months or quarters are drawn per day,** because periods differ in length. Cards still show the total, and add the change per day when the two periods have different lengths.
- **Lines break where a period is missing, closed or too small to rate.** A gap is never joined as if it had been measured.
- **Nothing is drawn at the chart edge without saying so.** The scale includes every point; where one can't fit (control charts, agent gaps), it gets its own mark and legend entry.
- **Small charts shown side by side share one scale,** with the same width for the same value, or say on the page that they don't.
- **Lists of categories are sorted by their main count, largest first,** usually Contacts. The order holds whatever the filters, unless the reader picks another from "Sort by", and the line under the title says what it is. When only the first rows are shown, they are the largest.
  - A list whose purpose is another order may keep it, if the page says so: worst first, largest contribution first, newest first, or by name. People and teams are never ranked on the Coaching page.
  - A table that explains a stacked chart keeps the chart's order.
  - Ordered categories (age bands, severity) default to their own order, with the count as a choice.
  - **Offer "Sort by" where another order would lead to a different decision.** It lists only useful orders, each naming its direction ("AHT, shortest first"). The whole list is sorted before it is cut to the rows shown, low-volume rows come last, the line under the title and the download name the order, the link keeps it, and Reset returns to the default. Coaching doesn't offer it: its "All agents" table filters instead, with "Show [All agents / With a clear gap / With a strength / Ramping up] on [any measure / one measure]", so a coach can find who to talk to without anyone being ranked. The list stays by name, the line under the title counts what's shown ("17 of 99 phone agents with a clear gap on AHT"), the download and the link follow it, and Reset clears it.
  - **Controls stay put when a choice changes.** A menu that doesn't apply is disabled with a tooltip saying why, not hidden, and a line that changes with the choice (a count) sits below the controls, so nothing above them moves.
- **Axis steps are round:** whole minutes or seconds for times.
- **A stacked bar over time comes with a table of each part's change,** because only the bottom part has a steady baseline.
- **Time axes name the year** on the first month and each January.
- No dual y-axes. Use two aligned charts instead.

### Targets on charts

**Decision:** charts of a KPI with a target show both the **target line** and the **watch band**.

- **Target line:** dashed, 1.5px, `--text-primary` at 70%, labelled at the right end with its value ("Target 80%").
- **Watch band:** a faint amber fill (watch color at 12% in both themes; at 18%, muted text on a dark green wash fails AA contrast) covering the watch range from the KPI's row in [Watch bands](#watch-bands-one-per-kpi). Two-sided KPIs (occupancy) get a band on each side.
- Both sit **behind** the data, above event bands.
- When a chart mixes queues with different targets (e.g. phone 80/30 and Fraud 80/20), the target line follows the selected queue. With several queues shown together, use small multiples so each panel has its own target.
- KPIs with no target show no line or band.
- **Control charts are the exception:** they show no target line or watch band. Limits describe what the process does, and a target beside them is easily mistaken for a limit.

### Hover and click

**Decision:** **hover shows, click filters.** The same on every dashboard.

- **Hover (tap on phones):** a tooltip with the exact value, the period, the counts behind a rate ("412 of 5,190 offered"), and the target and status where relevant.
- **Click a bar, point, cell or legend item:** filters every chart on the dashboard to that value. A chip appears in the filter bar ("Channel: Chat ×").
  - Click the same element again, or remove the chip, to clear it.
  - **Clicking a month** on a monthly trend shows that month on the whole page. The trend keeps its later months in view, and the month is shown as in [Picking from a chart or a list](#picking-from-a-chart-or-a-list). Clicking it again undoes it; removing the chip or clicking the latest month returns to the latest.
  - **A clicked month is temporary.** Choosing another card or metric returns to the month in the Month list (the latest, unless one was picked), and it isn't carried to other dashboards. A month picked from the list stays, and is carried.
  - Ctrl/Cmd + click adds a second value to the same filter.
  - The clicked element stays fully colored and the others' marks fade to 30% (text turns muted instead, so it keeps its contrast), so the selection is visible on its own chart.
- **Drill-down is only in the Performance Driver Explorer**, which adds it on top of click-to-filter. A labelled trail under the title appears only after a drill-down ("Drilled down to: Phone – General Servicing › by reason group") with one "↑ Back to all queues" button that goes up one level. At the top level there is no trail, because a link with nowhere to go reads as something to click. Other dashboards never change a chart's level on click.
- Clickable elements show a pointer cursor and can be selected with the keyboard. The focus outline shows when using the keyboard, not after a mouse click, so a click never leaves a box behind.

### Picking from a chart or a list

**Decision:** a day or month clicked on a chart filters the whole page, and it's marked the same way on every dashboard. Today that's a day on Workforce Management and Service & Access Operations, and a month on Customer Experience, Self-Service & Channel Shift and the Performance Driver Explorer.

- **On the chart:** a black box (2px, `--text-primary`) frames the picked day's or month's whole column. It's drawn from the filter itself, so it shows only while the date is picked. Clicking the same date again clears it.
- **In the sticky filter bar:** a blue chip names it in full: "Day picked: Thursday, Oct 8, 2026 ×" or "Month picked: Aug 2026 ×". It has a 2px brand-blue border and brand-blue text on a 12% brand-blue tint. It isn't a status color, because amber, green and red mean Watch, On target and Off target. Clicking anywhere on the chip clears the date. The date isn't repeated in the chips under the title.
- **Beside the chip,** a line says where × goes back to, naming it as the filter bar does: "Click × to see all of Nov 8–14, 2026 again" for a picked day, "Click × to go back to the latest month, Oct 2026" for a picked month. On phones the chip and the line each take their own row of the sticky bar.
- **On every pane the date filters,** the title or subtitle names it in the same full form, and wording made for a period fits one date: "Thursday, Oct 8, 2026: required, scheduled and available staff", not "Average day … averaged over 1 day". A note under the tiles says why there's no comparison: "Showing Thursday, Oct 8, 2026 only, so there's no comparison with the previous month." Monthly pages already name the shown month on each pane.
- **A date with no data,** reachable only by a link, says so on each pane ("No one was scheduled on Sunday, Oct 18, 2026."), instead of showing empty charts.
- **Anything picked from a list works the same way.** A row clicked in a table that filters the page gets its own chip in the sticky bar, beside any date's, never a chip under the title: "Team picked: Team Atlas ×", "Queue picked: General Servicing ×", "Persona picked: Digital Native Starter ×", or "2 queues picked: …" with Ctrl + click. Beside it: "Click × to see all phone teams again". Each chip clears only its own filter. The same chip shows when the filter was set from the filter bar's menu, so a filter is always shown one way. Today: teams on Workforce and Coaching, queues on Service & Access, the listed group on Customer Experience and Customer & Persona Insights, personas on Self-Service, the breakdown on the Performance Driver Explorer, and the panel picked on Process Stability.
- **A picked agent** on Agent & Team Coaching opens their detail and gets "Agent picked: Andre Simmons ×" with "Click × to close their detail". Every table and chart with clickable agents says so in its subtitle: "click an agent to see their detail", or "click a dot…" on charts. Charts that compare agents keep everyone while an agent is picked: the agent gets a dark ring and their name beside it, an "Agent picked" key entry, and a subtitle line ("Aaron Roberts is marked; everyone else is shown for comparison", or "isn't on this chart…" when filtered out).
- **A table row that filters is clickable anywhere on the row,** not just on its name, with a pointer and a light blue hover, and clicking the picked row again clears it. The name stays a button for the keyboard. The subtitle says what to click: "Click a queue to filter the whole page".
- **Not a pick:** a list that chooses what the whole page is about, such as the launch on Product Launch Impact, is named by its menu in the sticky bar and needs no chip. Day-of-week and time-of-day picked on a heatmap stay as chips under the title.
- **One implementation:** pages use `Site.pickChip`, `Site.pickLabel`, `Site.rowButton` and the `.selbox`, `.chip.pick` and `.pickrows` styles in the shared files, so the pattern can't drift between dashboards.

### What-if sliders

**Decision:** every slider that changes an input looks and works the same way, so none starts at the left while another starts in the middle. Used on Forecasting & Staffing.

- **It starts in the middle, at the starting value,** marked by a short line, with an even range either side: "Fewer · Start · More" (or Shorter / Longer, Lower / Higher) under the track.
- **− on the left and + on the right** move it one notch; dragging still works. A button at the end of the range is dimmed.
- **The handle is brand blue,** with a white ring, so it stands out on the gray track.
- **The track fills from the middle:** purple to the right (more than the start), blue to the left (less), the same colors as the what-if bars. Not red or green, which mean on or off target.
- **The value rides in a bubble above the handle,** pointing at it, so it's clear which slider it belongs to; it never sits at the end of a row, where it could read as a total. It says how far it is from the start, in the same color: "+10%", "−10%", "No change", or for a level "75% (−5 pts)" and "80% (start)". At either end of the range it stays inside the track. Screen readers hear the same text.

### Export and sharing

**Decision:** every **table** has a "Download CSV" button. Charts are not exported; their data is available through the table views.

- The CSV contains exactly what the table shows with the current filters, with **full unrounded values** and the same column names as the table.
- File name: `happen-demo_<dashboard>_<data-through-date>.csv`, e.g. `happen-demo_service-access_2026-11-15.csv`.
- **The first line of every file is the disclaimer:** `# Demonstration only. All data is simulated and does not reflect real customers, employees or performance. Not affiliated with or endorsed by Happen Bank.` The second line lists the filters applied.
- **Sharing** is by link: filters are stored in the URL (see [Filters across dashboards](#filters-across-dashboards)), and a "Copy link" button sits at the right of the filter bar.

### Small samples

**Decision:** each type of metric has its own minimum sample size. Below the minimum, a value is still shown but marked **low volume** and not rated.

- **In a table or tile:** the value in gray, then "(low volume)", with a dotted underline. Hover or keyboard focus shows the count against the minimum: "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Where a word stands in for a value or a status, it is "low volume" (or "Low volume" on a status badge).
- **In a key:** "Low volume" next to the hollow or gray mark.
- **Never "too few":** it says something is missing without saying what. "Low volume" is the everyday contact-center term, and the hover note gives the numbers.

| Metric type | KPIs | Minimum (n) | Counted as |
|---|---|---|---|
| Survey metrics | CSAT, NPS, CES | 30 | Survey responses |
| Contact rates | Service level, abandon rate, FCR, transfer rate, repeat contact rate | 50 | SL-eligible, offered or answered contacts (the KPI's denominator) |
| Averages | AHT, ASA, talk, hold, wrap | 20 | Answered contacts |
| Agent-day metrics | Adherence, occupancy, conformance, shrinkage | 5 | Scheduled agent-days |
| Quality score | Quality score | 5 | Evaluations |

Below the minimum, a value:

- is shown in `--text-muted` grey (a hollow point on charts), with **no status color**;
- carries a note in its tooltip or cell: "n = 12, below 30";
- is **excluded** from control-limit calculations and from "what changed?" rankings in the explorer;
- is never used in a finding title or "so what" line.

### Comparing people

**Decision:** pages that show individual agents compare them fairly and never rank them.

- Agents are compared **only within their own group** (phone, chat or email). Handle time, resolution, transfers and satisfaction are compared with what the **same queues and contact reasons** took the group that month. Adherence and quality use the whole group's average.
- A gap is the difference between a person's result and the group's on the same kind of work. On the page it is called a **clear gap** only at **3 standard errors** or more (too big to be everyday ups and downs) and at the minimum sample or above. Otherwise it reads "similar" or "low volume". Pages say "clear gap", never "beyond chance" or "standard errors".
- A clear gap is **consistent** when it was also there in the 3 months before, and those months fall after the agent's first 90 days, so a gap can be consistent only after about 6 months on the job. Only consistent gaps are listed by default. When new gaps are included, an "In the 3 months before?" column appears at the far right: "Yes", "No, new this period" or "Agent too new to check". It is hidden otherwise, since every listed gap would say "Yes".
- **"Where to look first"** names the part of the result that adds most to the gap, never a cause: the part of the day for adherence (late start, early finish, long breaks, unplanned unavailable), the part of the contact for handle time (talk, hold, wrap-up), or a related measure with its own clear gap (transfers for resolution, resolution for satisfaction). The size is said in words underneath ("21 s longer a contact than the group"). When nothing stands out it points to the agent's contact reasons, and for quality to recent evaluations.
- Agents in their first 90 days read "ramping up" and are not listed. Agents who have left are not listed.
- **In tables, a clear gap or strength is a pill** under the value, named for what it means first and its direction second: "◆ Gap · longer" in the charts' purple, "▲ Strength · above" in their blue. "Similar", "ramping up" and "low volume" stay plain gray text. Red and green are never used, because they mean off and on target.
- **Name the benchmark in plain words:** for measures compared on the same queues and contact reasons, the benchmark is "the group average for their mix" (the group's average for the same mix of contacts the agent handled), never "same contacts" on its own. Column headers say "Group, for their mix" or "Group average".
- **Charts that compare each person with the group say what 0 is, on the chart:** a label on the 0 line ("Group average for their mix", or "Group average" for adherence and quality), direction labels under the axis ("← Shorter than the group", "Longer than the group →"), and "Each dot is an agent" in the subtitle.
- People and teams are listed **by name**. A short handle time is never marked as good, and occupancy isn't shown because agents don't control it.
- Agent-level quality covers 3 months, because about four evaluations a month are recorded per agent.
- Gaps use purple diamonds, strengths use blue triangles, always with the word beside them. Status colors are not used for people.

## Accessibility

**Decision:** every dashboard meets **WCAG 2.2 level AA**, and the palette is tested for color-vision deficiency.

### Contrast

| Element | Minimum contrast | Applies to |
|---|---|---|
| Body text, labels, values | 4.5 : 1 | Against `--page` and `--surface` |
| Large text (24px+, or 18.7px+ bold) | 3 : 1 | Headlines, KPI tile values |
| Chart marks, icons, focus outlines, control borders | 3 : 1 | Lines, bars, points, arrows, status icons |

**Contrast check of the palette (Nov 2026)** against the cream page and white cards:

| Color | On cream / white | Result | Rule |
|---|---|---|---|
| Brand blue `#2626FF` | 6.7 / 7.5 | Passes for text and marks | Use freely |
| Purple `#AD11E3` | 4.7 / 5.3 | Passes for text and marks | Use freely |
| Text muted `#636363` | 5.4 / 6.0 | Passes for text | Use freely |
| Brand green `#03B87B` | 2.3 / 2.6 | **Fails** for text and marks | Wash backgrounds only |
| Amber `#F2A900` | 1.8 / 2.0 | **Fails** for text and marks | Wash backgrounds only |
| Red-orange `#FD4621` | 3.1 / 3.5 | Marks only, borderline | Wash backgrounds only |
| Green ink `#00704A` | 5.5 / 6.2 | Passes for text and marks | Status text, icons, arrows, points |
| Amber ink `#7A5200` | 6.2 / 6.9 | Passes for text and marks | Status text, icons, arrows, rings |
| Red-orange ink `#B8260B` | 5.7 / 6.3 | Passes for text and marks | Status text, icons, arrows, points |

**Resulting rule:** the bright brand status colors are used **only as light washes** (tile backgrounds, the watch band, control-chart signal halos). Anything that must be seen on its own (status text, icons, trend arrows, out-of-limit points, run-rule rings) uses the **ink** shade.

Two palette adjustments came out of the check, and are already applied above:

- **Email** was first planned as mid blue `#6A6AFF`. The dashboards use warm grey instead, so it isn't mistaken for Phone.
- **Dark-mode brand blue** is `#8080FF` (5.2 : 1 on the dark surface). The first proposal, `#6B6BFF`, was 4.1 : 1 and failed for text.

All dark-mode status colors pass at 6 : 1 or better against the dark surface.

### Color is never the only signal

- Status always has an icon and a word: ✓ On target · ! Watch · ✕ Off target.
- Trend arrows always have a signed label, with the result first ("Slipped", then "▼ −2.1 pts vs Oct" below). Comparisons with a group say more or less favorable.
- Series in line charts differ by dash or weight as well as color. A legend is left out when a chart has one line and nothing else to explain. Lines that end close together use a legend, because end labels would overlap.
- Out-of-limit control-chart points are diamonds; run-rule points are circles with a ring. The shape differs, not just the color.

### Color-vision testing

Before each dashboard ships, its screens are checked with protanopia, deuteranopia and tritanopia simulations (e.g. the browser's DevTools rendering emulation). Green versus red-orange is the riskiest pair; the icon and word rule above is what keeps it readable.

### Keyboard, screen readers and motion

- Everything works by keyboard: Tab order follows the visual order, Esc closes popovers and sheets, Enter or Space activates.
- Visible focus outline on every interactive element when using the keyboard: 2px brand blue with a 2px offset. It isn't drawn after a mouse click.
- Every chart has a text alternative: a one-sentence summary in its `aria-label` and a "View as table" toggle.
- Tooltips appear on keyboard focus as well as hover, and don't disappear while the pointer is over them.
- A "Skip to content" link comes first, focus stays on the same item when a chart redraws, and borders of form controls meet 3 : 1.
- Touch targets are at least 44 × 44px (stricter than WCAG 2.2's 24px).
- Animations are under 300ms and turned off when the viewer has `prefers-reduced-motion` set.
- Page language is set (`lang="en"`), and each dashboard has a unique page title.
