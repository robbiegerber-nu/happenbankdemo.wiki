# Iteration Log — Self-Service & Channel Shift

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Self-Service & Channel Shift**

**14 iterations · 31 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/selfservice.html)

Follows requests from phone calls to phone menus and digital channels.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.1**](#user-content-self-v1-1) | Containment rose while the request mix looked stable. Wouldn't the mix change too? | The change in each part of the mix, how containment reaches it, and what the data can't show | 4 |
| [**v1.2**](#user-content-self-v1-2) | A review against data visualization practices | Phone contacts and hours avoided per day, and a key to the events | 2 |
| [**v1.3**](#user-content-self-v1-3) | I clicked the chart several times and couldn't get back | Month clicks that keep the chart in place and can be undone | 4 |
| [**v1.4**](#user-content-self-v1-4) | A clicked month stayed when I moved to another card | A clicked month is temporary; one from the list stays | 2 |
| [**v1.5**](#user-content-self-v1-5) | The channel shift list wasn't in order of contacts | Every list of categories is sorted by its count, largest first | 1 |
| [**v1.6**](#user-content-self-v1-6) | Could readers choose the order? | "Sort by" on three tables, where another order answers another question | 1 |
| [**v1.7**](#user-content-self-v1-7) | Starting every axis at zero made many trends look like straight lines | The trend is zoomed in, says so in plain words, and can be switched to start at zero | 2 |
| [**v1.8**](#user-content-self-v1-8) | I asked that every axis mark show the year, as briefly as possible | Short numeric dates with the year on the trend axis (both monthly charts: 10/25 … 10/26) | 1 |
| [**v1.9**](#user-content-self-v1-9) | I asked for a picked date to behave the same on every dashboard | A picked month is boxed on the trend, with a blue "Month picked" chip in the sticky bar | 1 |
| [**v1.10**](#user-content-self-v1-10) | The Watch line in the ⓘ popovers read oddly ("just over 30 s to 40 s") | Exact Watch ranges and a new Off target line ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands)) | 1 |
| [**v1.11**](#user-content-self-v1-11) | "Too few" next to a value didn't say what was missing | "Low volume", with a hover note giving the count against the minimum ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol)) | 1 |
| [**v1.12**](#user-content-self-v1-12) | I asked that anything picked from a list behave the same on every dashboard | A persona clicked in the persona table gets a "Persona picked" chip in the sticky bar, and the whole row is clickable ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-listpick)) | 1 |
| [**v1.13**](#user-content-self-v1-13) | I asked for the same "click a card to chart it" callout as Product Launch Impact | A line above the cards, the charted card joined to the chart like a tab, and cards that lift when pointed at | 3 |
| [**v1.14**](#user-content-self-v1-14) | I asked for the five lower panes to tell a story, like the changes on Product Launch Impact | Two chapters, and each pane leads with a headline written from the figures, then arrows, bars or cards; the tables are under "View as table" | 7 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). It was also part of the rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards).

## Details

<a name="self-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Five panes told as a story, in two chapters</b> &nbsp;(7 changes)</summary>

**Request:** look at the dashboard as a whole and improve the story in every pane below "How requests are handled", using the changes on Product Launch Impact ([v1.7](3b-Iteration-Log-Product-Launch-Impact#user-content-launch-v1-7), [v1.8](3b-Iteration-Log-Product-Launch-Impact#user-content-launch-v1-8)) as the example. The five panes were plain tables. I mocked up two or three options for each with the real figures, and built the recommended option for all five.

| Change | Why | Type |
|---|---|---|
| **Two chapters, each with a heading and one line on what it covers.** "Channel shift": How each channel turns out, Where phone's share of contacts moved, Who is moving to digital. "The phone menu": What customers finish in the phone menu, What the menu could take next. Before, channel panes and menu panes were mixed | Each chapter goes from the summary to the detail, so the page reads as one story | Clarity |
| **How each channel turns out: a headline and a card for each channel.** The headline says which channel is largest and whether that changed ("**Chat is now the largest channel:** 47.3% of contacts, up from 41.9%. Phone went from 46.5% to 42.1%."), how the growing channel held up on satisfaction and handle time, and which channel has the highest satisfaction. Each card shows the share of contacts as the big number with last year beside it (blue for more, teal for less), then contacts, CSAT, FCR and AHT with their changes | The largest fact, chat passing phone, was never stated; 60 numbers had equal weight | Clarity |
| **Where phone's share of contacts moved: a headline and an arrow for each contact reason,** from a gray dot at the earlier share to the later share, teal for less and blue for more, with the change in bold when it's beyond chance. The headline says where the share went, why ("customers chose phone less for the same needs (−3.9 pts). A different mix of needs explains only −0.5 pts.") and in which reasons it moved most. It works for every channel in the Channel list. The "By persona" choice is gone, because "Who is moving to digital" now follows this pane | Replaces eight columns, two of them small decimals, with one picture and three sentences | Clarity |
| **Who is moving to digital: a headline and an arrow for each persona,** showing the digital share of contacts only. The headline says how many personas moved beyond chance and which moved most, and names the least and most digital. Clicking a persona still filters the whole page; the picked persona is bold and the others fade | Digital share is where personas differ; menu containment is nearly the same for all of them, so it moved to the table view | Clarity |
| **What customers finish in the phone menu: a headline and one bar for each task.** The blue part is the share finished in the menu, the gray part is customers who called an agent for the same need, and a mark shows the earlier share. The headline says where the menu works, where there is room to grow ("Report Lost Card, where more customers called an agent (2,678) than finished it in the menu (2,277)"), and compares contacts in the 7 days after with the 7 days before. Pointing at a bar shows the counts and the before and after figures | The point that the menu isn't failing customers was in the last two columns and a long note | Clarity |
| **"Phone reasons with no menu task" is now "What the menu could take next",** with the 12 largest reasons sorted into three cards: Good candidates, Maybe, and Needs a person, each with its agent hours and its reasons listed. The rule is written under the cards: a good candidate is handled in under 7m 30s and resolved on the first call at least 80% of the time; needs a person takes 10 minutes or more. The CSV has a new column with each reason's group | The reader had to compare handle time and first contact resolution on every row to find the answer | Clarity |
| **"View as table" on all five panes shows the previous tables** with every column and the Sort by lists; the headline stays above both views | Every number is still one click away, and each picture has a text alternative | Consistency |

**How it was checked:** in the browser for October 2026 against October 2025 (the figures match the tables), with a persona picked against the prior month, and for chat in March 2025 sorted by change; the table view and back on all five panes, clicking a persona in the arrows, the Sort by lists; light and dark mode and a narrow window; nothing runs off the page and no errors. The scale of the two arrow charts is zoomed, and a note says so. The Home page picture shows "How requests are handled", so it didn't change.

The footer version is now v1.14.

</details>

<a name="self-v1-13"></a>

<details>
<summary><b>v1.13 &middot; Cards that say they chart the measure below</b> &nbsp;(3 changes)</summary>

**Request:** add the callout from [Product Launch Impact v1.9](3b-Iteration-Log-Product-Launch-Impact#user-content-launch-v1-9), so it's clear that clicking a card charts it below.

| Change | Why | Type |
|---|---|---|
| **A line above the cards:** "**Click a card to chart it below.** Charting IVR containment now." It names the charted measure and changes with each click. The note on which months are left out moved up under it | Says what clicking does before anyone has to guess | Discoverability |
| **The charted card joins the chart like a tab:** tinted blue with a small arrow pointing down; the chart below has a blue top edge, a "Charted" label, and a subtitle that starts "Click another card above to chart it instead". The arrow shows only when the six cards are in one row, so it never points at another card | Ties the card to the chart it drives | Clarity |
| **Other cards lift slightly when you point at them** (not for people who've asked their system for less motion) | Looks clickable | Discoverability |

**How it was checked:** in the browser: each of the six cards updates the line, the tint and the chart title; three cards in a row (no arrow); phone width in dark mode (two columns, no arrow, nothing off the page); no errors. The Home page picture shows a different part of this page, so it didn't change.

The footer version is now v1.13.

</details>

<a name="self-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A picked persona in the sticky bar</b> &nbsp;(1 change)</summary>

**What I changed:** a persona clicked in the persona table gets a "Persona picked: Digital Native Starter ×" chip in the sticky filter bar, with "Click × to see all personas again", instead of a chip under the title. Clicking anywhere on a row picks it, and the subtitle says "click a persona to filter the whole page". Part of the shared [picked from a list](3b-Iteration-Log-Operational-Dashboards#user-content-ops-listpick) round. The footer version is now v1.12.

</details>

<a name="self-v1-11"></a>

<details>
<summary><b>v1.11 &middot; "Low volume" instead of "too few"</b> &nbsp;(1 change)</summary>

**What I changed:** a value below its KPI's minimum sample reads "(low volume)" instead of "(too few)", and hovering it gives the count, for example "Based on 34 contacts; 50 are needed to rate it, so this can swing widely." Part of the shared [low volume](3b-Iteration-Log-Operational-Dashboards#user-content-ops-lowvol) round.

</details>

<a name="self-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Exact status ranges in the ⓘ popovers</b> &nbsp;(1 change)</summary>

**What I changed:** the Watch line in each metric's ⓘ popover is an exact range (for example 77.0–79.9%), and a new Off target line follows it (Below 77.0%). Part of the shared [status ranges](3b-Iteration-Log-Operational-Dashboards#user-content-ops-bands) round.

</details>

<a name="self-v1-9"></a>

<details>
<summary><b>v1.9 &middot; A picked month you can't lose</b> &nbsp;(1 change)</summary>

**What I changed:** a month clicked on the trend now gets the same treatment as a picked day on Workforce. It's boxed on the trend, over the existing shading. A blue "Month picked: Aug 2026 ×" chip sits in the sticky filter bar, and beside it a line reads "Click × to go back to the latest month, Oct 2026". The "Month:" chip under the title is gone, since the sticky one replaces it. Part of the shared [picked dates](3b-Iteration-Log-Operational-Dashboards#user-content-ops-picked) round.

</details>

<a name="self-v1-8"></a>

<details>
<summary><b>v1.8 &middot; The year on every month</b> &nbsp;(1 change)</summary>

**What I changed:** the containment trend and the request mix now label months 10/25 … 10/26, instead of "Oct '25", "Nov" … Part of the shared [dates on axes](3b-Iteration-Log-Operational-Dashboards#user-content-ops-dates) round.

</details>

<a name="self-v1-7"></a>

<details>
<summary><b>v1.7 &middot; A zoomed trend that says so</b> &nbsp;(2 changes)</summary>

**What I noticed:** after [every axis started at zero](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zero), many trends looked like straight lines. This dashboard tried a new approach before [the others changed](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zoom).

| Change | Why | Type |
|---|---|---|
| **The trend is zoomed in to its values.** Its range is at least 5% of the measure's typical value, and a percentage never goes above 100 | Small changes can be seen, without random noise filling the chart | Insight |
| **A line above the chart** says where the scale starts and that changes look bigger, with a "Start at zero" button | Nobody has to notice the axis to read the chart fairly, and the full scale is one click away | Trust |

The choice stays for other cards, filters and months, and in a copied link. Reset returns to the zoomed view. The request mix keeps its full 0–100% scale.

**How it was checked:** all six measures with every persona choice, in both views: 108 checks. Each note matched its axis, full scales started at zero and no point was off the chart. The link, Reset, table view, keyboard focus after switching, and phone width in dark mode were checked too.

</details>

<a name="self-v1-6"></a>

<details>
<summary><b>v1.6 &middot; Choose how a table is sorted</b> &nbsp;(1 change)</summary>

**Request:** keep contacts as the default, but let people sort by other columns where there's a business reason.

| Change | Why | Type |
|---|---|---|
| **"Sort by" on three tables** | Each order answers a different question, and the 12 rows shown are the top 12 for that order | Insight |

| Table | Default | Other orders | Question they answer |
|---|---|---|---|
| Where share moved | Contacts | Change; effect of the move | Where did behavior change most? |
| Menu tasks | Finished in the menu | Phone contacts for the same need; lowest menu share; contacted within 7 days | Where could calls still be avoided? |
| Phone reasons with no menu task | Phone contacts | Agent hours; shortest AHT; highest FCR | Which reason is the best menu candidate? |

**How it was decided:** the main tables on all 11 dashboards were reviewed. Twelve have a business reason for another order; these three come first. Coaching is left out, so nobody is ranked.

**How it was checked:** every order with every channel, persona, "By" and comparison choice, in two months: 1,368 checks of the rows shown, none out of order. Shared links and Reset were checked too.

</details>

<a name="self-v1-5"></a>

<details>
<summary><b>v1.5 &middot; Lists sorted by count</b> &nbsp;(1 change)</summary>

**Request:** always sort the channel shift list by Contacts, largest first, even when filters change. Make it a rule.

| Change | Why | Type |
|---|---|---|
| **The channel shift list is sorted by Contacts, largest first.** So are the channel and persona lists, which had a fixed order. Each says "most contacts first" | It was sorted by "Effect of the move", a column far to the right, so it looked unsorted | Usability |

**The trade-off:** the channel shift list shows 12 reasons, now the 12 with the most contacts rather than the 12 that moved most. A small reason with a large move may only be in the download, which has every reason.

**How it was checked:** every channel, persona and "By" choice with both comparisons, in three months. Every list was in order.

</details>

<a name="self-v1-4"></a>

<details>
<summary><b>v1.4 &middot; A clicked month is temporary</b> &nbsp;(2 changes)</summary>

**Request:** if I click a month on one card's chart and then choose another card, go back to the latest month, like a reset.

| Change | Why | Type |
|---|---|---|
| **Choosing another card ends the chart click.** The page returns to the latest month, or to the month picked from the Month list. Persona and comparison stay | A click explores one card's trend; a new card starts fresh. The list is a choice for the whole page, and lets you compare a month across cards | Usability |
| **A clicked month isn't carried to other dashboards.** One from the list still is | Keeps it temporary everywhere | Usability |

**How it was checked:** on all three dashboards that use this, with and without a month from the list: card or metric changes, clicking again, the chip, the latest month and Reset. Also at phone width and in dark mode, which led to three small fixes: the Driver Explorer's month chip now shows on phones, the selected month is always named on the Self-Service and Customer Experience phone charts, and its shading is stronger in dark mode.

</details>

<a name="self-v1-3"></a>

<details>
<summary><b>v1.3 &middot; Month clicks that can be undone</b> &nbsp;(4 changes)</summary>

**Request:** explain what clicking in the chart does. I clicked several times and couldn't revert it.

**What I found:** clicking a month moved the whole page to it, and redrew the chart to end there. The later months disappeared, so there was nothing to click to come back. Only Reset or the month list could.

| Change | Why | Type |
|---|---|---|
| **The later months stay in view.** For a month older than the last 13, up to six later months stay | You can always click forward again | Usability |
| **Clicking the month again, or the latest month, returns to the latest** | A click should be undone where it was made | Usability |
| **A "Month: May 2026 ×" chip, and the month shaded on the trend** and bold on the mix chart | Shows that the page isn't on the latest month, and removes it in one click | Clarity |
| **The chart says what a click does,** and how to undo it | "Select a month to show it" explained neither | Clarity |

**How it was checked:** on all three dashboards that use this: clicking earlier and later months, clicking again, the chip, the latest month, the month list (including early 2024), Reset and the keyboard. The comparison still works when its month is outside the chart.

</details>

<a name="self-v1-2"></a>

<details>
<summary><b>v1.2 &middot; Totals per day, and an event key</b> &nbsp;(2 changes)</summary>

**Request:** fix the other data visualization practices that weren't being followed.

| Change | Why | Type |
|---|---|---|
| **Phone contacts and hours avoided are drawn per day;** cards and the "What changed" note add the change per day when the months differ in length | Phone contacts "rose" 3.3% from September to October 2026 only because October is longer: they fell 0.1% a day | Methodology |
| **A key under the trend lists the numbered events,** and the one-line legend is gone | The numbers meant nothing without hovering; the legend repeated the title | Clarity |

Part of a [change to every dashboard](3b-Iteration-Log-Operational-Dashboards#user-content-ops-viz).

</details>

<a name="self-v1-1"></a>

<details>
<summary><b>v1.1 &middot; How containment and the request mix fit together</b> &nbsp;(4 changes)</summary>

**Request:** the top chart says containment improved, but the mix below looks stable. Make it clear.

**What I found:** both charts were right. Containment is a share of calls to the phone menu; the mix is a share of all requests. The mix had shifted, but stacked bars hid it.

| Change | Why | Type |
|---|---|---|
| **"What changed" table** under the mix: each part's change in share and in requests | Only the bottom part of a stacked bar has a steady baseline, so changes in the others are hard to see | Insight |
| **How containment reaches the mix:** the part from containment and the part from menu calls' share of requests | In Oct 2026, +4.3 points of containment was worth +2.4 here; menu calls becoming a smaller share of requests took back 1.1 | Clarity |
| **Says what the data can't show** | Containment was simulated separately from other contacts, so it can't show that one reduced the other | Methodology |
| **Years on the mix chart's months** | Two months had the same name | Clarity |

The containment trend also starts at zero now, with [every other chart](3b-Iteration-Log-Operational-Dashboards#user-content-ops-zero).

**Good to know:** the claim on the design page that "most demand moved rather than disappeared" went further than the data allows, and has been corrected.

</details>

---
← [Executive Scorecard](3b-Iteration-Log-Executive-Scorecard) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Service & Access Operations](3b-Iteration-Log-Service-and-Access-Operations) →
