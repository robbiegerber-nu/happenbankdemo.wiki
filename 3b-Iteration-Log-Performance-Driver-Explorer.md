# Iteration Log — Performance Driver Explorer

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Performance Driver Explorer**

**5 iterations · 5 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/drivers.html)

Shows what changed in a KPI and what drove it: each change split exactly into a mix part and a rate part, with drill-down, cross-filtering and a 13-month trend.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.10**](#user-content-drivers-v1-10) | "All contacts › By queue" under the title looked like something to click, but did nothing before a drill-down | The trail shows only after a drill-down, says "Drilled down to:", and has one "Back" button | 1 |
| [**v1.11**](#user-content-drivers-v1-11) | I couldn't tell the waterfall chart was a walk of service level: it said "the result" and "a net change" without naming the metric | The title, subtitle, axis and key name the metric, and the subtitle says it's how the result got from one month to the next | 1 |
| [**v1.12**](#user-content-drivers-v1-12) | In "Other ways to look at it", I couldn't tell what the black tick was, and a 3-point rise was only a few pixels | The bars show the change since the month before from a zero line named for that month, with the result beside each name and a key | 1 |
| [**v1.13**](#user-content-drivers-v1-13) | The panel headings read "Oct 2026 · Sep 2026", later month first, which isn't how a chart axis reads | Left to right in time order: Sep 2026 on the zero line, then the Oct 2026 result, then the change | 1 |
| [**v1.14**](#user-content-drivers-v1-14) | On the walk, "Sep 2026" and "Oct 2026" looked like any other row, so it wasn't clear they were the start and end | The two month labels are bold, like their values | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 to 1.9 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards), among them Month clicks, Temporary month clicks, Picked dates, Page help and Picked from a list, so this dashboard's own changes start at v1.10.

## Details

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
← [Agent & Team Coaching](3b-Iteration-Log-Agent-and-Team-Coaching) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Forecasting & Staffing](3b-Iteration-Log-Forecasting-and-Staffing) →
