# Iteration Log — Agent & Team Coaching

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Agent & Team Coaching**

**12 iterations · 12 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html)

Shows who could use coaching, on what, and whether it's a real gap: each agent's measures against what the same contacts took the group, by name and never ranked.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.7**](#user-content-coaching-v1-7) | "How to read this page" didn't look like something to click | A light-blue pill with an arrow, the same on two other dashboards ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-help)) | 1 |
| [**v1.8**](#user-content-coaching-v1-8) | I didn't understand what a "gap" was, and "3 standard errors" was too technical | A gap is defined in plain words, and "clear gap" replaces "beyond chance" across the page | 1 |
| [**v1.9**](#user-content-coaching-v1-9) | "Those 3 months must also fall after the agent's first 90 days" didn't say what it meant | New agents get their own bullet saying a gap can be consistent only after about 6 months, and the list says when an agent is too new to compare | 1 |
| [**v1.10**](#user-content-coaching-v1-10) | Nothing said agents could be clicked, and the picked agent's chip sat under the title, out of sight | Every table and chart says to click an agent, whole rows work, and an "Agent picked" chip in the sticky bar, as on Workforce | 1 |
| [**v1.11**](#user-content-coaching-v1-11) | "Seen" and "What's behind it" in the coaching list weren't clear, and "Seen" said "Consistent" on every row by default | "Where to look first" in plain words, and "In the 3 months before?" at the far right, shown only with new gaps included | 1 |
| [**v1.12**](#user-content-coaching-v1-12) | With an agent picked, I couldn't tell whether the two comparison charts had changed | The agent is ringed and named on both charts, with a key entry and a line saying everyone else is shown for comparison | 1 |
| [**v1.13**](#user-content-coaching-v1-13) | A team picked in the team table showed as a chip under the title, not in the sticky bar like a picked agent | A "Team picked" chip in the sticky bar, and the whole team row is clickable ([details](3b-Iteration-Log-Operational-Dashboards#user-content-ops-listpick)) | 1 |
| [**v1.14**](#user-content-coaching-v1-14) | I couldn't tell what the 0 line on the comparison charts was | The 0 line is labelled on the chart, direction labels sit under the axis, and the titles say "each agent against the group" | 1 |
| [**v1.15**](#user-content-coaching-v1-15) | "Group, same contacts" still didn't say what the benchmark was | "Group average for their mix" everywhere the page names it | 1 |
| [**v1.16**](#user-content-coaching-v1-16) | The small black ◆ and ▲ in the tables were hard to tell apart, and "above" or "below" didn't say whether that was good | Coloured pills that say "Gap" or "Strength" first, in the charts' colours | 1 |
| [**v1.17**](#user-content-coaching-v1-17) | I wanted to sort the "All agents" table or filter it to gaps and strengths | A "Show … on …" filter that keeps the list by name, instead of a sort that would rank agents | 1 |
| [**v1.18**](#user-content-coaching-v1-18) | The "All agents" filters jumped when "With a clear gap" or "With a strength" was picked | The filters keep their own row, "on" is greyed out instead of hidden, and the count sits below them | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 to 1.6 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards) (Zoomed trends, Dates on axes, Complete periods, Named comparisons, Status ranges and Low volume), so this dashboard's own changes start at v1.7.

## Details

<a name="coaching-v1-18"></a>

<details>
<summary><b>v1.18 &middot; Filters that stay put</b> &nbsp;(1 change)</summary>

**What I noticed:** picking "With a clear gap" or "With a strength" in the v1.17 filter moved the whole filter row. The "on" menu appeared only for those two choices, pushing Find and Download CSV along, and the count line above the filters grew longer, which could push the row down a line.

| Change | Why | Type |
|---|---|---|
| **The filters keep their own row under the title; "on" is always there,** greyed out for "All agents" and "Ramping up" with a tooltip ("Choose a clear gap or a strength to pick a measure"), and **the count line sits below the filters,** so a longer count can't move them | The controls stay where they were whatever is picked, on desktop and phone | Clarity |

The Style Guide's list rule now says controls stay put when a choice changes. The footer version is now v1.18.

**How it was checked:** the position of Find for each Show choice and each "on" choice, measured on desktop and at phone width (unchanged in every case); no console errors.

</details>

<a name="coaching-v1-17"></a>

<details>
<summary><b>v1.17 &middot; Find gaps and strengths without ranking anyone</b> &nbsp;(1 change)</summary>

**What I noticed:** the "All agents" table lists everyone by name, so finding the agents with a gap on one measure meant scrolling through all of them.

**What I weighed:** a "Sort by", as most other dashboards have. When "Sort by" was added across six dashboards, Coaching was left out so nobody is ranked, and sorting agents by handle time or quality would put a best and a worst at either end. A filter answers the same questions ("who has a gap on handle time?", "who could others learn from?") and keeps the list by name.

| Change | Why | Type |
|---|---|---|
| **"Show [All agents ▾] on [any measure ▾]"** beside Find. Show: All agents, With a clear gap, With a strength, or Ramping up. "On" appears for gaps and strengths: any measure, or one of the six. The line under the title counts what's shown: "17 of 99 phone agents with a clear gap on AHT · by name · click an agent…". It works with Find, the download has only the agents shown, the link keeps the choice (`?show=worse&on=aht`), and Reset clears it. "With a strength on AHT" explains why it's empty: "Short handle time is never marked as a strength, because it can mean rushed contacts." | A coach can go straight to the agents to talk to, and nobody is ranked | Clarity |

The Style Guide's list rule now says why Coaching filters instead of sorting. The landing page picture doesn't show the table, so it didn't change. The footer version is now v1.17.

**How it was checked:** each Show and On choice among phone agents in Oct 2026 (33 with a clear gap, 17 on AHT, 8 ramping up), every row shown having the pill filtered for; opening a link with the filter; the link dropping "on" for Ramping up; Find with no match; no console errors.

</details>

<a name="coaching-v1-16"></a>

<details>
<summary><b>v1.16 &middot; Gaps and strengths you can tell apart</b> &nbsp;(1 change)</summary>

**What I noticed:** in the "All agents" table, the line under each value used a tiny black ◆ or ▲ with a direction word ("◆ below", "▲ above"). Whether it was good or bad depended only on the shape, the same colour everywhere, and "similar", "ramping up" and "low volume" looked the same as the marks that mattered. On the charts, the same shapes are purple and blue.

**What I weighed:** coloured words without a pill. They're quieter, but easier to skim past in a dense table. I chose the pills.

| Change | Why | Type |
|---|---|---|
| **A clear gap or strength is a small pill under the value,** naming what it means before the direction: "◆ Gap · longer" in the charts' purple, and "▲ Strength · above" in their blue ("Strength" matches the "Strong practice to share" list). "Similar", "ramping up" and "low volume" stay plain gray text. The same words are in the chart tooltips and the strip chart's table view | Gaps and strengths stand out and can't be confused, and the table, charts and key use the same colours and shapes | Clarity |

Purple and blue, not red and green, because red and green mean off target and on target on every dashboard. The Style Guide's "Comparing people" rule now describes the pills. The landing page picture doesn't show the table, so it didn't change. The footer version is now v1.16.

**How it was checked:** the "All agents" table in light and dark themes (56 gaps and 37 strengths among phone agents in Oct 2026); no console errors.

</details>

<a name="coaching-v1-15"></a>

<details>
<summary><b>v1.15 &middot; "Group average for their mix"</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.14 labelled the 0 line "Group, same contacts", I still couldn't tell what it was. It is an average, a fairer one: the group's average for the same mix of contacts the agent handled. If the group averages 10 minutes on card disputes and 4 on balance questions, an agent with 70% disputes and 30% balance questions is compared with 70% × 10 + 30% × 4 = 8.2 minutes, not the plain average of 7. "Same contacts" dropped the word "average" and sounded like the very same calls.

| Change | Why | Type |
|---|---|---|
| **"Group average for their mix" wherever the page names the benchmark:** the 0 line on both comparison charts; the strip chart's subtitle ("0 is the group's average for the same mix of contacts each agent handled, so a harder mix doesn't count against anyone"); the scatter's subtitle; the coaching list's note; the team table's subtitle; dot tooltips; the agent detail's key; "Group, for their mix" in the handle time by part table; and "Group average" in the contact reasons table. Adherence and quality keep "Group average" | The benchmark is named as what it is, an average, with the reason it differs by agent | Clarity |

The Style Guide's "Comparing people" rule now names the benchmark this way. The landing page picture shows adherence, whose wording didn't change. The footer version is now v1.15.

**How it was checked:** handle time with an agent picked, reading every changed label, subtitle, header and note in the browser; no console errors on a fresh load.

</details>

<a name="coaching-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Saying on the chart what 0 is</b> &nbsp;(1 change)</summary>

**What I noticed:** on "Average handle time, each agent's gap to the group, by team" I couldn't tell whether the 0 line was the average. It isn't one average for everyone. For handle time, resolution, transfers and satisfaction, it's each agent's own benchmark: what the whole group took on the same kinds of contacts that agent handled. For adherence and quality it is the group average. Only the subtitle said so, the line itself had no label, "gap to the group" was jargon, and only the axis numbers showed which side meant what.

| Change | Why | Type |
|---|---|---|
| **The 0 line is labelled on the chart:** "Group, same contacts", or "Group average" for adherence and quality. **Direction labels under the axis:** "← Shorter than the group" and "Longer than the group →" for handle time, "Fewer/More transfers than the group", "Lower/Higher than the group" otherwise ("← Lower" and "Higher →" on phones). **Plainer title and subtitle:** "Average handle time: each agent against the group, by team" and "Each dot is an agent, Oct 2026 · 0 is what the group took on the same kinds of contacts · click a dot…". The handle time and resolution chart labels both 0 lines "Group, same contacts" and its subtitle starts "Each dot is an agent" | The reader can read the chart without the subtitle: what a dot is, what 0 is, and which way is longer | Clarity |

The Style Guide's "Comparing people" rule now asks for this on every chart that compares each person with the group. The landing page picture was regenerated, and its framing in `tools/home-previews.mjs` follows the new title. The footer version is now v1.14.

**How it was checked:** both charts for handle time and adherence, on desktop and a phone-width screen; no console errors.

</details>

<a name="coaching-v1-13"></a>

<details>
<summary><b>v1.13 &middot; A picked team in the sticky bar, like a picked agent</b> &nbsp;(1 change)</summary>

**What I changed:** a team clicked in the team table gets a "Team picked: Team Harbor ×" chip in the sticky filter bar, beside the "Agent picked" chip, with "Click × to see all chat teams again". The team chip under the title is gone. Clicking anywhere on a team row picks it, and the subtitle says "Click a team to filter the whole page; Ctrl + click adds." Part of the shared [picked from a list](3b-Iteration-Log-Operational-Dashboards#user-content-ops-listpick) round. The footer version is now v1.13.

</details>

<a name="coaching-v1-12"></a>

<details>
<summary><b>v1.12 &middot; The picked agent among everyone else</b> &nbsp;(1 change)</summary>

**What I noticed:** with an agent picked, the two comparison charts (each agent's gap by team, and handle time against resolution) looked the same as before. They marked the agent's dot with a thin black outline that was easy to miss, and nothing said they were still showing everyone.

**What I weighed:** filtering the charts to the picked agent. Both charts exist to show one agent against their peers, so filtered they'd show a single dot. The agent's own trend and breakdown are already in their detail. I kept everyone and made the agent stand out instead.

| Change | Why | Type |
|---|---|---|
| **The picked agent is ringed and named** on both charts: a dark ring around their dot and their name beside it, on a halo so it reads over other dots. The strip chart's key gets an "Agent picked" entry. Both subtitles add "Aaron Roberts is marked; everyone else is shown for comparison", or say the agent "isn't on this chart for these filters" (or "too few contacts to place" on the scatter) | You can find the agent at a glance and know the chart is deliberately unfiltered | Clarity |

The Style Guide's "Picking a date on a chart" rule now covers agents on comparison charts. The landing page picture has no agent picked, so it didn't change. The footer version is now v1.12.

**How it was checked:** an agent picked on both charts in light and dark themes; the name flips to the left near the right edge; an agent filtered out by team; no console errors.

</details>

<a name="coaching-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Columns that say what they mean</b> &nbsp;(1 change)</summary>

**What I noticed:**
- "Seen" was answering "was this gap also there in the 3 months before?", but its name didn't say so. By default only consistent gaps are listed, so every row said "Consistent" and the column added nothing.
- "What's behind it" read like a root cause, but it isn't one. It mixed findings in shorthand ("Talk +21 s a contact", "FCR −3.1 pts") with instructions ("Open the agent for contact reasons", "Review recent evaluations").

| Change | Why | Type |
|---|---|---|
| **"What's behind it" is now "Where to look first",** with two lines in each cell: what to look at in bold, and how big it is in words underneath. "Talk time / 21 s longer a contact than the group", "Unplanned unavailable / 11.9 min a day more than the group", "Transfers / 4.2 pts more than the group", "First contact resolution / 7.9 pts lower than the group". When the data shows nothing more: "Contact reasons / No single part stands out; see their detail" and "Recent evaluations / Quality comes from evaluator scores". **"Seen" is now "In the 3 months before?",** at the far right after Coaching, with "Yes", "No, new this period" or "Agent too new to check". It shows only when "Include new this period" is ticked | The reader knows where to start a coaching conversation without reading it as a proven cause, and the table loses a column that said the same thing on every row | Clarity |

The "Too new to compare" line from [v1.9](#user-content-coaching-v1-9) is now the "Agent too new to check" answer. The CSV always has both columns, as `where_to_look_first` and `in_3_months_before`. The Style Guide's "Comparing people" rule describes both columns. The footer version is now v1.11.

**How it was checked:** the headers with "Include new this period" off and on; every kind of "Where to look first" in the October 2026 phone list (talk time, long breaks, unplanned unavailable, transfers, contact reasons, recent evaluations); all three answers in the new column; no console errors.

</details>

<a name="coaching-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Agents you can see are clickable, and a picked agent that stays in view</b> &nbsp;(1 change)</summary>

**What I noticed:**
- Nothing on the coaching list, the strengths list or the charts said that clicking an agent opens their detail. Only the "All agents" table said so, at the bottom of the page, and only the name could be clicked.
- The picked agent showed as an "Agent: Andre Simmons ×" chip under the page title. Once the page scrolled to the agent's detail, it was out of sight. Workforce already shows a picked day or team in the sticky filter bar.

| Change | Why | Type |
|---|---|---|
| **An "Agent picked: Andre Simmons ×" chip in the sticky filter bar,** the same light-blue chip as Workforce's "Team picked", with "Click × to close their detail" beside it. The chip under the title is gone, and × or the detail's Close button clears both. **Each table and chart says it can be clicked:** the coaching list "· click an agent to see their detail", the strengths list "Click an agent to see their detail.", "All agents" "Click an agent to see their trend and detail.", and the two charts "· click a dot to see that agent's detail". **Whole rows are clickable** in all five agent tables (including the charts' table views), with a pointer and a light hover; the name stays a button for the keyboard | You can tell agents open a detail before trying, and the open agent stays named while you scroll | Clarity |

The shared chip helper (`Site.pickChip`) now takes its own screen-reader text, since "the whole page shows it" isn't true here: the agent's chip says "Their detail is open below the tiles. Remove to close it". Workforce's chips read as before. The Style Guide's "Picking a date on a chart" rule now covers a picked agent and the click hints. The landing page picture was updated for the chart subtitle. The footer version is now v1.10; site.js is 4.2.

**How it was checked:** clicking a cell other than the name in the coaching list, strengths list and "All agents"; the chip's ×, the Close button, and the link (`?agent=`); the chip at phone width; Workforce's team chip unchanged; no console errors.

</details>

<a name="coaching-v1-9"></a>

<details>
<summary><b>v1.9 &middot; When a new agent's gap can be consistent</b> &nbsp;(1 change)</summary>

**What I noticed:** one bullet in "How to read this page" ended "Those 3 months must also fall after the agent's first 90 days." It came after a sentence about ramping up, so "those 3 months" had lost its link, and it didn't say what the rule meant for the reader. It means an agent's ramp-up can't count as an earlier month, so a gap can be consistent only after about 6 months on the job: 90 days, then 3 months to compare with. An agent hired April 15 is past ramp-up by September, but June still falls in their first 90 days, so a September gap can only be new. Without that explained, "New this period" read as if the gap had just appeared, when it couldn't yet be checked.

| Change | Why | Type |
|---|---|---|
| **Two bullets instead of one.** "A coaching focus is consistent when the same clear gap was also there in the 3 months before, taken together. Only consistent gaps are listed unless you tick 'Include new this period'." Then: "New agents: in their first 90 days, agents are shown as ramping up and never listed. Their ramp-up doesn't count as an earlier month, so a gap can be consistent only after about 6 months on the job. Until then, it shows only as new this period." **In the coaching list,** with new gaps included, those gaps read "New this period" with a small line underneath: "Too new to compare with the 3 months before". The CSV says "new, too new to compare" | The reader knows why agents of about 3 to 6 months are missing from the default list, and can tell a gap that has just appeared from one that hasn't been possible to check | Clarity |

In October 2026, 5 of the 10 new gaps among phone agents are from agents too new to compare. The Style Guide's "Comparing people" rule now says this too. The footer version is now v1.9.

**How it was checked:** the bullets read in the browser; the coaching list with "Include new this period" on (56 rows: 46 consistent, 10 new, 5 of them too new to compare); the note wraps under "New this period" in a narrow window; no console errors.

</details>

<a name="coaching-v1-8"></a>

<details>
<summary><b>v1.8 &middot; What a gap is, in plain words</b> &nbsp;(1 change)</summary>

**What I noticed:** "A gap is marked only when it is well beyond chance (3 standard errors)" never said what a gap was, and "standard errors" is statistics, not business language. I first read it as standard deviations. The page does use standard errors: they measure how far an agent's average could move by luck, and they shrink as the agent handles more contacts. A standard deviation measures how much single contacts vary. The rule was right, but the reader needed it in plain words.

**What I weighed:** adding the odds ("less than a 1-in-300 chance it's luck"). It's concrete, but with about 100 agents and six measures, a gap or two would still be marked by luck, which is why only consistent gaps are listed. I left the number out.

| Change | Why | Type |
|---|---|---|
| **A gap is defined, and "clear gap" is the one plain term for a marked gap.** How to read this page: "A gap is the difference between an agent's result and the group's on the same kind of work. Small gaps come and go by luck, especially with few contacts, so a gap is called clear only when it's too big to be everyday ups and downs and there are enough contacts, surveys, days or evaluations to judge." The same words run through the page: a consistent gap is "the same clear gap" seen in the 3 months before; the strengths subtitle reads "Clearly more favorable than the group"; the handle time and resolution chart says "diamonds have a clear gap"; the chart key reads "Clear gap to look at" and "Clearly more favorable"; and with new gaps included the list says "agents have a clear gap" or "No clear gaps for these filters" | A business reader knows what a gap is and when one counts, without statistics, and the page uses the same words everywhere | Clarity |

The Style Guide's "Comparing people" rule now defines a gap and a clear gap, keeps 3 standard errors as the rule for analysts, and says pages never show "beyond chance" or "standard errors". The two other notes that said "3 standard errors" were reworded in the next shared round, [No statistics terms](3b-Iteration-Log-Operational-Dashboards#user-content-ops-plain). The landing page picture was updated for the new key. The footer version is now v1.8.

**How it was checked:** the page text read in the browser, with no "chance" or "standard error" left; the subtitle with "Include new this period" on and off; the chart key; no console errors.

</details>

<a name="coaching-v1-7"></a>

<details>
<summary><b>v1.7 &middot; A guide to the page that looks clickable</b> &nbsp;(1 change)</summary>

**What I noticed:** "How to read this page", under the title, was blue text with nothing showing it would open. Without an underline or an arrow it didn't read as something to click, so the six notes explaining how agents are compared were easy to miss.

**What I weighed:** a hover instead of a click. The notes are six bullets long, so a hover box would cover the tiles and close as soon as the mouse moved. Phones and keyboards can't hover, and the ⓘ popovers on every dashboard already open on click. Three click styles were mocked up: an arrow with an underline, a light-blue pill, and a white button with an ⓘ. I chose the pill.

| Change | Why | Type |
|---|---|---|
| **"How to read this page" is a light-blue pill:** brand-blue border and text on a pale blue fill, a little darker on hover, with a down arrow that turns up when the notes are open. The notes open below it, as before | It looks like something to click, matches the light-blue controls on Workforce, and still works with the keyboard and on phones | Clarity |

Part of the shared [page help](3b-Iteration-Log-Operational-Dashboards#user-content-ops-help) round, which gave Process Stability and the Driver Explorer the same pill. The footer version is now v1.7.

</details>

---
← [Workforce Management](3b-Iteration-Log-Workforce-Management) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Performance Driver Explorer](3b-Iteration-Log-Performance-Driver-Explorer) →
