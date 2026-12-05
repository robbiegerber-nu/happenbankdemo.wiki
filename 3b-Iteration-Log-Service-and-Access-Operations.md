# Iteration Log — Service & Access Operations

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Service & Access Operations**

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
| [**v1.12**](#user-content-service-v1-12) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands)) | 1 |
| [**v1.13**](#user-content-service-v1-13) | I couldn't tell whether the time slot table's service level was for the late contacts only or the whole slot | A line saying what each row adds up, a Contacts in slot column, clearer two-line headers | 2 |
| [**v1.14**](#user-content-service-v1-14) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol)) | 1 |
| [**v1.15**](#user-content-service-v1-15) | I asked that anything picked from a list behave the same on every dashboard | A queue clicked in the queue table gets a "Queue picked" chip in the sticky bar, and the whole row is clickable ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-listpick)) | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 and 1.2 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards), so this dashboard's own changes start at v1.3.

## Details

<a name="service-v1-15"></a>

<details>
<summary><b>v1.15 &middot; A picked queue in the sticky bar</b> &nbsp;(1 change)</summary>

**What I changed:** a queue clicked in the queue table gets a "Queue picked: General Servicing ×" chip in the sticky filter bar ("2 queues picked: …" with Ctrl + click), with "Click × to see all phone queues again", instead of chips under the title. Clicking anywhere on a row picks it, and the subtitle says "Click a queue to filter the whole page; Ctrl + click adds." Part of the shared [picked from a list](3b-Iteration-Log-Operational-Dashboards#user-content-ops-listpick) round. The footer version is now v1.15.

</details>

<a name="service-v1-14"></a>

<details>
<summary><b>v1.14 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol) round.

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

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands) round.

</details>

<a name="service-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Opens on the latest complete month</b> &nbsp;(1 change)</summary>

**Request:** make one month the default, instead of one week.

| Change | Why | Type |
|---|---|---|
| **The page opens on the latest complete month** (Oct 2026), compared to the previous month, Sep 2026 (Sep 1–30). "1 week" and "3 months" are still in the Period menu, and "Reset to default" returns to the month | A month evens out the weekly pattern of short Saturdays and closed Sundays, so the opening view shows the level of service rather than the ups and downs of one week | Usability |

[Workforce Management](3b-Iteration-Log-Workforce-Management#user-content-workforce-v1-11) made the same change; the other dashboards with a time-frame choice already opened on a month. Links that name a week still open that week.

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

Part of the shared [picked dates](3b-Iteration-Log-Operational-Dashboards#user-content-ops-picked) round.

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

**What I changed:** the dashboard opened on "last 30 days" ending Nov 15, part-way through a week and a month. It now opens on the latest complete week, Sunday to Saturday (Nov 8–14, 2026), compared with the week before. "7 / 30 / 90 days" became "1 week / 1 month / 3 months": the Ending menu lists the last 52 weeks, or complete months only, and the cards, tables and notes say "vs prior week" (or month, or 3 months). Part of the shared [complete periods](3b-Iteration-Log-Operational-Dashboards#user-content-ops-periods) round.

</details>

<a name="service-v1-7"></a>

<details>
<summary><b>v1.7 &middot; Dates with the year on the daily chart</b> &nbsp;(1 change)</summary>

**What I changed:** the daily chart's marks read 10/18/26, 10/25/26 (each Sunday), instead of "Oct 18". In the 7-day view every day is labeled 11/9/26 … 11/15/26, instead of "Mon 9". Part of the shared [dates on axes](3b-Iteration-Log-Operational-Dashboards#user-content-ops-dates) round.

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
← [Self-Service & Channel Shift](3b-Iteration-Log-Self-Service-and-Channel-Shift) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Workforce Management](3b-Iteration-Log-Workforce-Management) →
