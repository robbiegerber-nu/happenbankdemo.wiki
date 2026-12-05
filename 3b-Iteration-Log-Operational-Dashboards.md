# Iteration Log — Operational dashboards

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Operational dashboards**

**19 iterations · 50 changes** · [See all ten](https://robbiegerber-nu.github.io/happenbankdemo/)

Ten dashboards. The [Executive Scorecard](3b-Iteration-Log-Executive-Scorecard), [Self-Service & Channel Shift](3b-Iteration-Log-Self-Service-and-Channel-Shift), [Service & Access Operations](3b-Iteration-Log-Service-and-Access-Operations), [Workforce Management](3b-Iteration-Log-Workforce-Management), [Agent & Team Coaching](3b-Iteration-Log-Agent-and-Team-Coaching) the [Performance Driver Explorer](3b-Iteration-Log-Performance-Driver-Explorer), the [Process Stability Monitor](3b-Iteration-Log-Process-Stability-Monitor) [Customer Experience](3b-Iteration-Log-Customer-Experience) [Customer & Persona Insights](3b-Iteration-Log-Customer-and-Persona-Insights) and [Product Launch Impact](3b-Iteration-Log-Product-Launch-Impact) have since had their own updates; the rest have had only the rounds below, all shared except the last. They share one design, so each round below improved several of them at once.

| Round | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**While building the ten**](#user-content-ops-1) | Problems found along the way | Keyboard access, meaning that relied on color, and incorrect figures | 6 |
| [**Accessibility check**](#user-content-axe) | An automated check of all 11 dashboards and the AI chat | Keyboard stops, spoken names and labels | 4 |
| [**Change labels**](#user-content-ops-labels) | "Better" and "worse" felt harsh | Gentler words, shown first | 4 |
| [**Axes that start at zero**](#user-content-ops-zero) | A cut-off axis can make a change look more dramatic than it is | Every value axis on all 11 dashboards, and a rule | 4 |
| [**Data visualization review**](#user-content-ops-viz) | Which other good practices weren't being followed? | Ten problems: four that could mislead, five hard to read, one mismatch with the Style Guide | 10 |
| [**Month clicks**](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-3) | Clicking a month hid the later ones | The Self-Service fix, also made on Customer Experience and the Driver Explorer | 1 |
| [**Temporary month clicks**](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-4) | A clicked month stayed on the next card | The Self-Service change, also made on Customer Experience and the Driver Explorer | 1 |
| [**Sort by**](#user-content-ops-sort) | Self-Service's "Sort by" was useful | The same on nine tables, on six dashboards | 2 |
| [**Zoomed trends**](#user-content-ops-zoom) | Starting at zero made many trends look like straight lines | Zoomed trends with a plain note and a "Start at zero" button, and a new rule | 3 |
| [**Dates on axes**](#user-content-ops-dates) | Trends that crossed into a new year hid the year on most marks | Every date axis shows the year in the shortest form (11/15/26, 1/26), on ten dashboards and the AI chat's charts, and a Style Guide rule | 2 |
| [**Complete periods**](#user-content-ops-periods) | A period could end part-way through a week or month | Complete weeks and months only, on four dashboards, and a Style Guide rule | 3 |
| [**Named comparisons**](3b-Iteration-Log-Service-and-Access-Operations#user-content-service-v1-9) | "Compared with the month before" didn't say which month | The subtitle names the earlier period and its dates, on three dashboards | 1 |
| [**Status ranges**](#user-content-ops-bands) | The Watch line in the ⓘ popovers read oddly and started in lower case | Exact Watch ranges and an Off target line, on every dashboard | 2 |
| [**Low volume**](#user-content-ops-lowvol) | "Too few" next to a value wasn't intuitive | "Low volume" with a hover note giving the count, on every dashboard, and a Style Guide rule | 2 |
| **Persona line** | The [AI chat](3b-Iteration-Log-AI-Chat) now gives each persona's digital comfort, price sensitivity and typical ages, but readers couldn't check them on Customer & Persona Insights | Added all three to the line shown when you filter to one persona, and said that it's a definition, not a measured result | 1 |
| [**Picked dates**](#user-content-ops-picked) | Workforce marked a picked day clearly, but other dashboards that let you pick a date didn't | One shared pattern on five dashboards: a box on the chart, a blue sticky chip and a "Click × to…" line, and a Style Guide rule | 1 |
| [**Page help**](#user-content-ops-help) | "How to read this page" on Agent & Team Coaching didn't look clickable | A light-blue pill with an arrow on three dashboards, and a Style Guide rule | 1 |
| [**No statistics terms**](#user-content-ops-plain) | After [Coaching v1.8](3b-Iteration-Log-Agent-and-Team-Coaching#user-content-coaching-v1-8), two other notes still said "3 standard errors" | Plain words on Customer Experience and Product Launch Impact, and a Style Guide rule | 1 |
| [**Picked from a list**](#user-content-ops-listpick) | A team picked on Coaching didn't get the sticky chip a picked agent did | Anything picked from a list gets a sticky "… picked" chip and a clickable row, on seven dashboards, and a Style Guide rule | 1 |

**The pattern:** because the dashboards share one design, fixing a problem once could improve several of them.

**Still open:** a screen-reader test on all eleven pages.

## Details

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

**What I noticed:** after [Coaching v1.8](3b-Iteration-Log-Agent-and-Team-Coaching#user-content-coaching-v1-8) dropped "3 standard errors", two notes elsewhere still used it: Customer Experience ("Beyond chance means at least 3 standard errors") and Product Launch Impact ("Bold changes are beyond chance (3 standard errors)"). I'd thought the AI chat said it too, but its answers already read "within chance, so it can't be told apart from no change".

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

**What I noticed:** after [every axis started at zero](#user-content-ops-zero), many charts looked like straight lines. I tried the new approach on [Self-Service](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-7) first, then approved it for the rest.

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

**Request:** add the [Self-Service "Sort by"](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-6) to the other tables where there's a business reason.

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
← [Product Launch Impact](3b-Iteration-Log-Product-Launch-Impact) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [AI chat](3b-Iteration-Log-AI-Chat) →
