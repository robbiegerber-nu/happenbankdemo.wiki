# Iteration Log — Workforce Management

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Workforce Management**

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
| [**v1.12**](#user-content-workforce-v1-12) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands)) | 1 |
| [**v1.13**](#user-content-workforce-v1-13) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol)) | 1 |
| [**v1.14**](#user-content-workforce-v1-14) | Five small "Staff not available" charts were too short to show how far breaks and lunches strayed from the schedule | Taken minus scheduled for lunch, breaks and coaching, above and below a line; unplanned time and absence summed in a sentence | 1 |
| [**v1.15**](#user-content-workforce-v1-15) | On one scale, lunch and coaching looked flat beside breaks | Lunch and coaching share a zoomed scale, said in a note and on each chart, with a button back to one scale | 1 |
| [**v1.16**](#user-content-workforce-v1-16) | The zoom button and the "Zoomed" labels looked unrelated | All are the same light-blue pill, and the labels work as the button | 1 |
| [**v1.17**](#user-content-workforce-v1-17) | Clicking a team filtered the panes above without saying so, and only the name could be clicked | A "Team picked" chip like the day's, and the whole row picks or clears the team | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Its earlier changes came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards), so this dashboard's own changes start at v1.1.

## Details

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

This follows the [zoomed trends](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zoom) rule: zoom in, say so in plain words, and offer a way back. The bars still start at the zero line. The subtitle no longer says the charts share a scale. The footer version is now v1.15.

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

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol) round.

</details>

<a name="workforce-v1-12"></a>

<details>
<summary><b>v1.12 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands) round.

</details>

<a name="workforce-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Opens on the latest complete month</b> &nbsp;(1 change)</summary>

**Request:** make one month the default on every dashboard that lets the reader choose a time frame.

| Change | Why | Type |
|---|---|---|
| **The page opens on the latest complete month** (Oct 2026), compared to the previous month, Sep 2026 (Sep 1–30). "1 week" and "3 months" are still in the Period menu, and "Reset to default" returns to the month | Matches [Service & Access](3b-Iteration-Log-Service-and-Access-Operations#user-content-service-v1-11) and the dashboards that already open on a month, and a month smooths out the weekly pattern | Consistency |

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

The [list sort rule](3b-Iteration-Log-Self-Service-and-Channel-Shift#user-content-self-v1-5) still applies within each group. Grouping by type comes first here, because the split between planned and unplanned is what this chart is for.

**How it was checked:** a week, a month and 3 months; a picked day; a phone-width screen (axis labels thinned so they don't overlap); light and dark mode; no console errors.

</details>

<a name="workforce-v1-8"></a>

<details>
<summary><b>v1.8 &middot; The same everywhere</b> &nbsp;(1 change)</summary>

**What I changed:** the picked-day pattern from v1.3–v1.7 moved into the shared files, so four other dashboards use exactly the same code: the box, the blue sticky chip and the "Click × to…" line. The "Date:" chip under the page title is gone, since the sticky chip says the same and stays in view. Part of the shared [picked dates](3b-Iteration-Log-Operational-Dashboards#user-content-ops-picked) round.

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
← [Service & Access Operations](3b-Iteration-Log-Service-and-Access-Operations) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Agent & Team Coaching](3b-Iteration-Log-Agent-and-Team-Coaching) →
