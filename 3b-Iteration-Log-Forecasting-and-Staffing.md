# Iteration Log — Forecasting & Staffing

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Forecasting & Staffing**

**19 iterations · 46 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/forecast.html)

Walks through how a staffing number is built, one step at a time: the call forecast, handle time, Erlang C and shrinkage. Every input can be changed, and a bar at the top shows each step's result and how far it moved.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.0**](#user-content-forecast-v1-0) | I wanted one page under Data that shows every forecasting input, why it matters and how the inputs are linked, simply enough for anyone to follow | A new six-step dashboard on real phone history, with a live chain from calls to agents to schedule | 8 |
| [**v1.1**](#user-content-forecast-v1-1) | After "View as table" and then "View as chart", the daily chart came back narrower than its card | The chart is shown again before it measures its width | 1 |
| [**v1.2**](#user-content-forecast-v1-2) | I liked the walk-through in the top bar, but it wasn't clear it was the result of the inputs below | The bar is labelled "Live result", each box carries its step number and flashes when it changes, and each step says its inputs update the bar | 3 |
| [**v1.3**](#user-content-forecast-v1-3) | I asked why a black box sat on the daily chart by default: nothing said what it was | The box is named ("Staffing Mon, Oct 5 (busiest day)" or "(your pick)"), stops at the chart's edge and has a key; overlapping date marks on a phone are fixed | 3 |
| [**v1.4**](#user-content-forecast-v1-4) | "More advanced forecasting methods" listed other methods, but it wasn't clear which one the charts above were using | The half-hour chart and its sentence name the method in use, and the section is "More advanced methods (not used on this page)", opening with the method you picked; the top bar fits one row at medium widths | 3 |
| [**v1.5**](#user-content-forecast-v1-5) | I asked what the list of methods the page can't use added: there was no way to pick them | The section is gone; the driver-based idea moved to the events slider, which already works that way | 2 |
| [**v1.6**](#user-content-forecast-v1-6) | The sliders were confusing: some started at zero on the left, others in the middle. I asked for − on the left and + on the right, picked from three mockups, and asked for a blue handle | Every slider starts in the middle at its starting value, with − and + buttons, a fill from the middle and a blue handle | 3 |
| [**v1.7**](#user-content-forecast-v1-7) | Only fraud & dispute calls could be changed; I wanted to pick any reason for calling and change each one | A "Calls for" menu picks the reason, a click on its row does the same, and every reason keeps its own change, shown in a new column | 3 |
| [**v1.8**](#user-content-forecast-v1-8) | I wanted to change handle time for one reason too, and to see in the table when handle time was changed | "Handle time for [All calls or a reason]" works like the calls slider, and the table shows each reason's handle time as before → after with a Change in handle time column | 3 |
| [**v1.9**](#user-content-forecast-v1-9) | I wanted "All calls" in the calls menu too, as the handle time menu has | "Calls for" opens on All calls, which changes every reason by the same share, on top of each reason's own change | 1 |
| [**v1.10**](#user-content-forecast-v1-10) | Each click on − or + for calls moved 5%, but handle time moves 1% | Calls move 1% a click too | 1 |
| [**v1.11**](#user-content-forecast-v1-11) | The calls changes showed only as percentages; I wanted the number of calls they create on the picked day, as handle time shows minutes | A "Calls on Mon, Oct 5" column shows each reason's calls that day, before → after; each change column now comes before the number it changes | 2 |
| [**v1.12**](#user-content-forecast-v1-12) | After an All calls change, picking a reason put its slider back at zero, so + started from nothing | A reason's slider starts from the All calls change and adds to it, for calls and for handle time | 2 |
| [**v1.13**](#user-content-forecast-v1-13) | Each slider's value sat at the right end of its row, under the table's last column, so it looked like a row total | The value rides in a bubble above the handle on every slider | 1 |
| [**v1.14**](#user-content-forecast-v1-14) | The service level target moved 5 points a click, and the answer time offered only 20, 30 or 60 seconds | The target moves 1 point a click, and the answer time runs 5 to 60 seconds in steps of 5 | 2 |
| [**v1.15**](#user-content-forecast-v1-15) | In step 5, "Target raised to 90%" didn't say which target, and the what-if sizes were fixed. I wanted to change them without confusing them with the plan's inputs, and picked from two mockups | Each row has its own test size in a gray dashed stepper, under a "Stress test your plan" banner; the target row names the service level | 3 |
| [**v1.16**](#user-content-forecast-v1-16) | I couldn't square a 17-second average wait with a target of 80% within 30 seconds, or see how occupancy was worked out | Each step 3 tile shows how it's worked out with this half hour's numbers, and a bar and two short paragraphs explain who waits and how busy agents are, in plain words | 2 |
| [**v1.17**](#user-content-forecast-v1-17) | The accuracy table's headings (WAPE, MAPE, bias) were acronyms a business reader wouldn't know. I asked what they stood for and picked from three mockups | Plain names with a one-line meaning and an ⓘ that gives the full name, what it means and how it's worked out; each error also in calls | 2 |
| [**v1.18**](#user-content-forecast-v1-18) | The "Test only" tag on the step 5 table repeated what the banner above it already said | Removed; the banner and the gray test steppers make the point | 1 |

## Details

<a name="forecast-v1-18"></a>

<details>
<summary><b>v1.18 &middot; One way to say "test only"</b> &nbsp;(1 change)</summary>

**What I noticed:** the step 5 table had a small "Test only" tag next to "What if…". The banner right above it already says the tests change only this table, the gray dashed steppers look nothing like the plan's sliders, and the subtitle says each row tests one change on its own.

| Change | Why | Type |
|---|---|---|
| **Removed the "Test only" tag** | It repeated the banner, and its small capitals drew the eye away from the "What if…" heading | Fixes & polish |

The footer version is now v1.18. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: the table heading reads "What if…", the four rows and the banner are unchanged; no console errors.

</details>

<a name="forecast-v1-17"></a>

<details>
<summary><b>v1.17 &middot; Forecast accuracy in plain words</b> &nbsp;(2 changes)</summary>

**What I noticed:** the step 1 accuracy table's headings, "Daily error, % of volume (WAPE)", "Average daily error (MAPE)" and "Bias: month forecast vs actual", leaned on acronyms and statistics terms. A business reader couldn't tell what they meant or which mattered.

| Change | Why | Type |
|---|---|---|
| **Plain headings with a one-line meaning underneath:** "Off overall · Share of all the month's calls missed", "Off on a typical day · Average of each day's miss", "Too high or too low · The month's forecast vs what came in". **Each error is also given in calls:** "3.7% · about 110 calls a day", "+1.5% too high · about 1,171 more calls than came in" | A percentage becomes something a planner can picture | Clarity |
| **An ⓘ on each heading,** like the KPI definitions on the other dashboards, opens the full name (WAPE, weighted absolute percentage error; MAPE, mean absolute percentage error; bias), what it means in a sentence, how it's worked out ("Sum of each day's miss ÷ all the month's calls") and how to read it ("Lower is better", "Closest to 0% is best"). A short note under the table says what good looks like (about 5% for the month, 10% for a day) and points to the ⓘ | The acronyms are standard terms analysts and vendors use, so they stay one click away for anyone who wants them, without cluttering the table | Clarity |

**Options I picked from:** I asked whether the acronyms meant anything; they do. A mockup showed **A**, the full names spelled out in the note; **B**, three definition cards under the table; **C**, an ⓘ on each heading. I picked C. A first draft, with the acronyms in small print and a long "How to read this" note, was replaced before it was published.

The footer version is now v1.17. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser for October 2026 at desktop and phone width: the four methods' rows, the calls a day and over the month; each ⓘ opens its definition without picking a method, Esc closes it and returns to the button, a click elsewhere closes it, and on a phone it fits the screen; no console errors.

</details>

<a name="forecast-v1-16"></a>

<details>
<summary><b>v1.16 &middot; How the step 3 numbers are worked out</b> &nbsp;(2 changes)</summary>

**What I noticed:** in step 3, the average wait was 17 seconds while the target was 80% answered within 30 seconds. Intuitively the two didn't fit, and nothing on the page said how occupancy (89.7%) was worked out. I asked for explanations and formulas in words a business reader would use.

| Change | Why | Type |
|---|---|---|
| **Each tile has a second line showing how it's worked out,** with this half hour's numbers: "251 calls × 7m 42s ÷ 30 minutes", "Add agents one at a time until the target is met", "73% answered at once + 10% after a short wait", "27% wait × about 62 s each", "64.6 ÷ 72 agents: about 27 of every 30 minutes" | Every number can be traced back to the inputs without knowing Erlang C | Clarity |
| **"What happens to the 251 calls in this half hour":** a bar of calls answered at once (73%), after a wait of up to 30 seconds (10%) and after longer (17%), with counts in the key. Two short paragraphs explain **why the average wait is shorter than the target** (most callers wait no time at all, the 27% who queue wait about 62 seconds, and the service level only counts who got past 30 seconds), and **how occupancy is worked out** (64.6 agents' worth of talking shared by 72 agents; only agents on the phones count; above about 85–90% for long stretches, agents tire) | Shows that a good average can hide a minority who wait a long time, and what occupancy does and doesn't include | Insight |

All the numbers follow the inputs. On a phone, a bar segment too narrow for its label shows none; the key below gives every count. The footer version is now v1.16. The landing page picture starts at these tiles, so it was regenerated (images `?v=2.20`).

**How it was checked:** in the browser at desktop and phone width: the tiles, bar, key and paragraphs for the busiest half hour of Oct 5 (251 calls, 72 agents); the numbers add up (73% + 10% + 17%; 27% × 62 s ≈ 17 s; 64.6 ÷ 72 = 89.7%); no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Stress tests you can size</b> &nbsp;(3 changes)</summary>

**What I noticed:** in step 5, "Target raised to 90%" didn't say it was the service level target. Every row's size was fixed (10% more calls, 5 points of shrinkage). I wanted to try other sizes, but without them being mistaken for the plan's inputs above.

**Options I picked from:** a mockup showed **A**, a size in each row as a small gray stepper, and **B**, one shared size for every row. I picked A.

| Change | Why | Type |
|---|---|---|
| **Each row's size sits inside its sentence, in a small gray dashed box with − and +:** "Calls come in [+10%] vs the forecast", "Handle time changes by [+10%]", "Shrinkage changes by [+5 pts]", "Service level target changes by [+5 pts] (to 85% in 30 seconds)". Sizes go both ways, so the old "10% less time (agent assist)" row is now the handle time row set below zero | Any size can be tested, one row at a time, from the current plan | Usability |
| **Kept apart from the plan:** a dashed "Stress test your plan" banner says the tests change only this table, not the inputs above or the live result at the top; the table header has a "Test only" label; "Reset tests" puts the sizes back. The steppers look nothing like the blue round sliders, the tests aren't in the link, and the top bar doesn't move | Nobody mistakes a test for a change to the plan | Clarity |
| **The last row names the service level target and where it moves to,** and the last column is now "Service level with today's schedule", judged against the target in that row: a higher target shows today's service level against the new one | Every row says exactly what it changes | Clarity |

The page's Reset also resets the tests. The footer version is now v1.15. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: handle time from +10% down to −10% (83 agents instead of 101), the target from +5 to +8 points (to 88%), Reset tests; the top bar and the link don't change; no sideways scrolling of the page and no console errors.

</details>

<a name="forecast-v1-14"></a>

<details>
<summary><b>v1.14 &middot; Finer service level targets</b> &nbsp;(2 changes)</summary>

**What I noticed:** in step 3, each click on the service level target moved it 5 points, while the sliders in step 2 move 1% a click. The "…within" menu offered only 20, 30 or 60 seconds.

| Change | Why | Type |
|---|---|---|
| **The service level target moves 1 point a click,** still from 65% to 95%; the bubble reads "81% (+1 pt)" | Small changes to the target can be tried, and the sliders behave alike | Usability |
| **"…within" offers 5 to 60 seconds in steps of 5,** still starting at 30 seconds | A target such as 80% in 20 or 25 seconds can be tried, not only the three set values | Usability |

A link with an answer time that isn't a step of 5 opens at 30 seconds. The footer version is now v1.14. The landing page picture starts below the target slider, so it didn't change.

**How it was checked:** in the browser: + twice on the target (81%, 82%), 25 seconds picked, the tiles and curve, and the link; a link with 7 seconds opens at 30; no console errors.

</details>

<a name="forecast-v1-13"></a>

<details>
<summary><b>v1.13 &middot; The value rides above the handle</b> &nbsp;(1 change)</summary>

**What I noticed:** in step 2, each slider's value ("−4%", "+9%") sat at the far right of its label row, right under the table's last column. It looked like a total of the rows above, and it wasn't clear it belonged to the reason picked in that slider's menu.

| Change | Why | Type |
|---|---|---|
| **On every slider, the value sits in a small bubble above the blue handle, pointing at it,** and moves with it: purple when more than the start, blue when less, gray at "No change". At either end of the range the bubble stays inside the track, and its point stays on the handle. The value is no longer at the end of the label row | The number is next to the thing it describes, so it reads as "this reason's change" rather than a total | Clarity |

Screen readers still hear the value from the slider itself. The Style Guide's "What-if sliders" rule now says the value rides above the handle. The footer version is now v1.13. The landing page picture starts below the step 3 slider, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: all five sliders, including the service level target at its top end (95%) and shrinkage at its bottom end (6.5%), where the bubbles stay inside the track; moving the handles; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A reason starts from the All calls change</b> &nbsp;(2 changes)</summary>

**What I noticed:** with handle time +1% for All calls, every row in the table showed +1%, but picking Account Servicing in the menu put the slider back at "No change". One click of + then made it +1% on its own, so the slider and the table disagreed. Calls did the same.

| Change | Why | Type |
|---|---|---|
| **A reason's slider shows its total change, starting from the All calls change.** With handle time +1% for all calls, picking Account Servicing shows +1%, and one click of + makes it +2%. A reason's change is now the All calls change plus its own, added rather than multiplied, so +3% for all and a further +1% makes +4%, the same number in the slider and the table. Lowering All calls later lowers every reason by the same amount, keeping each one's extra | The slider always shows what the table shows for that reason, and + and − move on from there | Usability |
| **The hint and the sentence say how the two combine:** "This includes +3% set for all calls." and "With 3% more calls for every reason and a further 1% more Account Servicing calls…". The sentence no longer says "takes 7m 42s instead of 7m 42s" when the mix barely moves the average | The reader can see why a reason's number is what it is | Clarity |

Links keep the same parts as before (`cal=`, `aht=`, `mx=`, `ah=`). A link that combined All calls with a reason's change now adds the two, which can differ from before by a tenth of a point. The footer version is now v1.12. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: +3% calls and +1% handle time for all calls, then Account Servicing picked in both menus (+3% and +1%), one click of + on each (+4% and +2%), the table, the hint, the sentence, then All calls back to zero (Account Servicing keeps its own +1%); reloading the link; no console errors.

</details>

<a name="forecast-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Calls on the picked day</b> &nbsp;(2 changes)</summary>

**What I noticed:** the table showed handle time changes in minutes ("6m 52s → 7m 09s"), but calls only as a percentage ("+10%"). I wanted to see how many calls a change adds or takes away on the day picked in step 1.

| Change | Why | Type |
|---|---|---|
| **A "Calls on Mon, Oct 5" column** after Share of calls, named for the day picked in step 1. Each reason shows its calls that day, and when changed reads "1,132 → 1,245" in purple (more) or blue (fewer); the All calls row reads "3,795 → 4,018". The subtitle says the half hour staffed below gets its usual share of them (6.6%) | A percentage becomes a number of calls a planner can picture, as the handle time column already does | Clarity |
| **Each change comes before what it changes:** Share of calls, **Change in calls**, Calls on Mon, Oct 5, Share after the change, then **Change in handle time**, Average handle time. I asked for this after seeing the first draft, which had the numbers first | The table reads left to right as cause, then effect, for calls and for handle time alike | Clarity |

The day's calls include any extra calls for planned events from step 1, so the column starts from the same total as the forecast. The footer version is now v1.11. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser with all calls +10%, Card −20% and Card handle time +5%: the column order, each row, the total and the subtitle; no console errors.

</details>

<a name="forecast-v1-10"></a>

<details>
<summary><b>v1.10 &middot; Calls move 1% a click</b> &nbsp;(1 change)</summary>

**What I noticed:** in step 2, each click on − or + under "Calls for" moved the change 5%, while the handle time slider beside it moved 1%.

| Change | Why | Type |
|---|---|---|
| **The calls slider moves 1% a click,** for All calls and for each reason, still from −50% to +50% | The two sliders in step 2 behave the same, and small changes can be tried | Usability |

The footer version is now v1.10. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: +1%, +2%, +3% on All calls, then −1% on Card; the link keeps both; no console errors.

</details>

<a name="forecast-v1-9"></a>

<details>
<summary><b>v1.9 &middot; All calls in the calls menu</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.8, the handle time menu offered "All calls", but the calls menu only listed the reasons, so the two sliders worked differently.

| Change | Why | Type |
|---|---|---|
| **"Calls for" has All calls first, and opens on it,** like "Handle time for". It changes every reason's calls by the same share, on top of each reason's own change (Card −20% with all calls +10% shows −12% for Card and +5.9% overall). The hint says it leaves the mix and the average handle time as they are, and works like extra calls from planned events in step 1; the sentence lists it with the others: "With 20% fewer Card calls and 10% more calls for every reason…" | The two sliders in step 2 now work the same way | Usability |

The link keeps it as `cal=10`; links with a reason picked, or the older `fr=`, open as before. The footer version is now v1.9. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: All calls +10%, then Card −20% on top; the table, the sentence and the top bar; an older `fr=10` link; no console errors.

</details>

<a name="forecast-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Change handle time for any reason</b> &nbsp;(3 changes)</summary>

**What I noticed:** after v1.7, calls could be changed for any reason, but handle time only for all calls at once. The table also didn't show when handle time had been changed: with handle time 3% longer, every row still showed its old average.

| Change | Why | Type |
|---|---|---|
| **The handle time slider is "Handle time for [All calls or a reason]",** like the calls slider. Each reason keeps its own change, and All calls applies on top of them (Card +3% with all calls −5% gives Card −2.1%). Clicking a reason's row picks it for both sliders | Tries a fix aimed at one kind of call, such as a better knowledge article for card calls, as well as a tool for everyone | Usability |
| **The table groups calls, then handle time:** Share of calls, Change in calls, Share after the change, then Average handle time and a new **Change in handle time** column. A changed handle time reads "6m 08s → 6m 00s", in purple when longer and blue when shorter, and the All calls row shows the average before → after with its change | Shows at a glance which reasons' handle time moved and by how much, and how that adds up to the average | Clarity |
| **The hint names what the slider changes** ("Changes handle time for Card calls only (6m 08s now)…", or for every call), and the sentence under the sliders lists every handle time change: "With handle time 3% longer for Card calls and 5% shorter for all calls, the average call takes 7m 23s." | Explains combined changes in words | Clarity |

Changes are kept in the link (`ah=Card:3`, one per reason; `aht=` stays for all calls). The footer version is now v1.8. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: −5% for all calls, then Card picked from its row and +3% for Card; the table, the hint, the sentence and the top bar; reloading the link; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-7"></a>

<details>
<summary><b>v1.7 &middot; Change calls for any reason</b> &nbsp;(3 changes)</summary>

**What I noticed:** in step 2, the only reason for calling that could be changed was Fraud/Dispute. I wanted to pick which reason to change, and to be able to change all of them.

| Change | Why | Type |
|---|---|---|
| **The slider is "Calls for [reason]",** with a menu of every reason for calling; clicking a reason's row in the table picks it too. Each reason keeps its own change, so several can be changed at once, and the slider shows the picked one's setting | Any shift in the mix can be tried, such as fewer card calls after a self-service launch alongside more complaints | Usability |
| **A "Change in calls" column** shows each reason's change (purple more, blue fewer), with the overall change in calls on the All calls row, which also reads "7m 42s → 7m 50s" when the mix moves the average | All the changes can be seen in one place, not just the one on the slider | Clarity |
| **The slider's hint compares the picked reason with the average call:** "Complaint calls take 10m 31s, longer than the average call (7m 42s). More of them add calls and raise the average handle time; fewer do the opposite." The sentence under it lists every change: "With 20% fewer Card calls, 10% more Fraud/Dispute calls and 30% more Complaint calls…" | Explains why the same change in calls moves the average up for some reasons and down for others | Clarity |

Changes are kept in the link (`mx=Card:-20`, one per reason), and older links with `fr=` still open with that change on Fraud/Dispute. The footer version is now v1.7. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: − and + on Fraud/Dispute, then picking Card from the table and Complaint from the menu, each keeping its own change; the table, sentence, hint and top bar; reloading the link; no sideways scrolling and no console errors. With 20% fewer card calls and more fraud and complaint calls, calls fell 1.6% but the average call grew 8 seconds, so the agents needed stayed at 72.

</details>

<a name="forecast-v1-6"></a>

<details>
<summary><b>v1.6 &middot; One kind of slider, starting in the middle</b> &nbsp;(3 changes)</summary>

**What I noticed:** the five sliders behaved differently. Events and fraud calls started at zero on the far left, handle time started in the middle, and the service level target and shrinkage started part-way along. It wasn't clear where "no change" was, or which way was more. I asked for − on the left and + on the right, with notches either way, for every slider.

**Options I picked from:** a mockup showed three styles with working buttons: **A**, a slider centered on the start with − and + and a fill from the middle; **B**, a − / + stepper with no slider; **C**, today's slider with buttons added. I picked A, and asked for the handle to be blue so it stands out.

| Change | Why | Type |
|---|---|---|
| **Every slider starts in the middle, at its starting value,** marked by a line, with an even range either side and "Fewer · Start · More" (or Shorter / Longer, Lower / Higher) under it. Events run −30% to +30% (minus for quieter days, such as a holiday), fraud & dispute calls −50% to +50%, handle time −20% to +20%, the target 65% to 95% around 80%, and shrinkage 15 points either side of last month's measured value | "No change" is always in the same place, and either direction is a click away | Usability |
| **− and + buttons** either side move one notch, and dim at the end of the range; the track fills from the middle, purple for more and blue for less, and the value reads "+10%", "−10%", "75% (−5 pts)" or "80% (start)" in the same color | Shows how far from the start, and which way, in words as well as color | Usability |
| **A brand-blue handle** with a white ring | Stands out on the gray track, as I asked | Clarity |

Sentences now handle less as well as more: "With 10% fewer fraud & dispute calls…", "including −5% for events". The Style Guide has a new "What-if sliders" rule, and its site table now lists Forecasting & Staffing under Data. The footer version is now v1.6. The landing page picture starts below the step 3 slider, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: − and + on all five sliders, the values, colors and fills, the top bar, the link they write, and sentences with negative values; "Start" sits exactly under the center line; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-5"></a>

<details>
<summary><b>v1.5 &middot; Only methods you can use</b> &nbsp;(2 changes)</summary>

**What I noticed:** after v1.4 labelled it clearly, "More advanced methods (not used on this page)" still listed ARIMA, Prophet or machine learning, and driver-based forecasting, with no way to pick any of them. On a page where everything else can be changed, it read like a menu with no buttons, and added nothing to the walk-through.

| Change | Why | Type |
|---|---|---|
| **Removed the section,** with its closing line. "Every method should beat same day last week" is still said when that button is picked | Everything on the page is something the reader can use or change | Usability |
| **The events slider's hint now ends "This is the simplest form of a driver-based forecast: calls = rate × driver, such as 12 calls per 1,000 letters mailed."** | Keeps the one idea that mattered beside the control that already works that way | Clarity |

The v1.4 wording that names the method in use stays on the half-hour chart. The footer version is now v1.5. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser: no section under the half-hour chart, the new hint under the events slider, the sentence with +8% for events; no console errors.

</details>

<a name="forecast-v1-4"></a>

<details>
<summary><b>v1.4 &middot; Which forecast method is in use</b> &nbsp;(3 changes)</summary>

**What I noticed:** opening "More advanced forecasting methods" under the half-hour chart listed ARIMA, Prophet and driver-based forecasting, right below a chart that didn't say which method it used. It read as though one of those might be behind the numbers.

| Change | Why | Type |
|---|---|---|
| **The half-hour chart's subtitle and the sentence below it name the method,** e.g. "This is the “Holt-Winters (exponential smoothing)” forecast for Monday, Sep 14, 2026…", and include any extra calls added for events | The numbers that feed the next steps say where they came from, and follow the method buttons | Clarity |
| **The section is now "More advanced methods (not used on this page)"** and opens with "The charts above use the method you picked: “Same day last week”, one of the four buttons above the daily chart. The methods below aren’t built into this page…" | Separates the four methods the page runs from the ones it only describes | Clarity |
| **The top bar fits on one row at medium widths** (about 770 to 1,240 pixels): the boxes share the row, their labels wrap, the arrows hide and "from start" is shortened, so Copy link no longer drops to a second row | Found while checking the change in a narrower window | Fixes & polish |

The footer version is now v1.4. The landing page picture shows step 3 at full width, so it didn't change.

**How it was checked:** in the browser: the method name follows the buttons (Same day last week, Holt-Winters) in the subtitle, the sentence and the section; the top bar's height at 800, 1,024 and 1,300 pixels wide; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-3"></a>

<details>
<summary><b>v1.3 &middot; The picked day says what it is</b> &nbsp;(3 changes)</summary>

**What I noticed:** a black box sat over one day of the daily chart as soon as the page opened, with nothing saying why. It marks the day the steps below staff (the busiest forecast day, until another is clicked), but only the subtitle's "Click a day to staff it" hinted at that. It also reached down to the date marks, next to "10/4/26", so it seemed to belong to that Sunday.

| Change | Why | Type |
|---|---|---|
| **A label over the box:** "Staffing Mon, Oct 5 (busiest day)", or "(your pick)" after a click, kept inside the chart at either edge | The box explains itself, and says whether the page or the reader chose the day | Clarity |
| **The box stops at the bottom of the plot,** clear of the date marks, and **the key has a box: "The day the steps below staff. Click another day to change it."** | It no longer looks attached to a date mark, and the key says what to do with it | Clarity |
| **On a phone, the 1st of the month has no date mark when the first Sunday is too close,** so "10/1/26" and "10/4/26" no longer overlap | Found while checking the label at phone width | Fixes & polish |

The footer version is now v1.3. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: the label for the busiest day and after clicking Oct 29, the label kept inside the chart, the date marks at both widths; no sideways scrolling and no console errors.

</details>

<a name="forecast-v1-2"></a>

<details>
<summary><b>v1.2 &middot; The top bar reads as the result of the inputs</b> &nbsp;(3 changes)</summary>

**What I noticed:** the five boxes in the top bar (calls in the half hour through agents to schedule) walk through the chain well, but nothing said they were the outcome of the sliders and buttons further down. They looked like fixed figures.

| Change | Why | Type |
|---|---|---|
| **"Live result: Updates as you change the inputs below"** at the start of the bar, with a green dot | The bar names what it is before the reader reaches the numbers | Clarity |
| **Each box carries the number of the step that sets it** (1 for calls, 2 for handle time, 3 for workload and agents on the phones, 4 for agents to schedule), in the same blue circle as the step headings, and **flashes blue when an input changes its value** | Ties each number to its inputs, and shows the link at the moment it happens. With reduced motion turned on, there is no flash; the "from start" change still shows | Clarity |
| **"↑ Changing these updates the live result in the bar at the top of the page."** under the inputs of steps 1 to 4 | Points from the inputs back to the bar, for a reader who starts lower on the page | Clarity |

On a phone, Reset and Copy link now share the "Live result" line, so the bar is no taller than before. The footer version is now v1.2. The landing page picture starts below the new line in step 3, so it didn't change.

**How it was checked:** in the browser at desktop and phone width: the label and step numbers show, the boxes whose values change flash after a slider moves and the others don't, the number links go to their steps; no sideways scrolling on a phone and no console errors.

</details>

<a name="forecast-v1-1"></a>

<details>
<summary><b>v1.1 &middot; The daily chart keeps its width after the table</b> &nbsp;(1 change)</summary>

**What I noticed:** in step 1, clicking "View as table" and then "View as chart" brought the daily chart back smaller than its card, centered with empty space either side.

| Change | Why | Type |
|---|---|---|
| **The chart is shown before it is drawn.** It used to be drawn while still hidden, when it has no width, so it fell back to a guessed 800 pixels and was then scaled to fit | A chart is drawn at its real width, so its text and lines stay the same size whichever view came before | Fixes & polish |

The footer version is now v1.1. The landing page picture shows step 3, so it didn't change.

**How it was checked:** in the browser at 1,600 pixels wide: the chart's width matched its card (1,190 pixels) before and after switching to the table and back; no console errors.

</details>

<a name="forecast-v1-0"></a>

<details>
<summary><b>v1.0 &middot; First version</b> &nbsp;(8 changes)</summary>

**What prompted it:** forecasting and staffing is a chain, and a service level miss can come from any link in it. I wanted a page that walks through the chain step by step, says why each input matters and shows what changing it does to the answer. I gave a long list of methods and terms and asked for only the most important ones, to keep it simple.

| Change | Why | Type |
|---|---|---|
| **A chain in the sticky bar:** calls in the half hour → average handle time → workload in Erlangs → agents on the phones → agents to schedule, each with how far it moved from the start | The inputs are linked; the reader sees every link move at once, wherever they are on the page | Clarity |
| **Step 1, forecast the calls:** four methods from simplest to most advanced (same day last week, average of the last 4 weeks, same day last year plus growth, Holt-Winters), each run on real daily phone calls using only the days before the chosen month, then scored on WAPE, MAPE and bias. A slider adds calls for planned events | Shows that every method must beat the simplest one, and that bias matters more than the size of the error. In Oct 2026, "same day last week" (3.7%) beat Holt-Winters (4.1%) | Insight |
| **The day split into half hours** using each weekday's usual pattern from the 2 months before; click a day, then a half hour, to staff it (the busiest are picked at first) | Planners forecast the day, then staff each half hour; the next steps need one half hour's calls | Insight |
| **Step 2, handle time by reason for calling,** largest share first, with sliders for more fraud & dispute calls and a change in handle time | A shift in the mix changes the average: fraud calls take about 10.5 minutes, card calls about 6 | Insight |
| **Step 3, Erlang C:** workload, agents needed, service level, average wait and occupancy, with the service level curve and its labels 4 agents either side, as in my interview notes | Shows the curve is steep: in the busiest half hour of Oct 5, 4 agents fewer (−6%) drops service level from 83.2% to 54.0% | Insight |
| **Step 4, shrinkage,** starting at phone agents' real shrinkage for the month before (21.6% for Sep 2026), with a bar of agents on the phones and away | Agents to schedule = agents on the phones ÷ (1 − shrinkage); the note explains why this dataset is lower than the usual 30–35% (paid time off isn't in scheduled time) | Clarity |
| **Step 5, what-ifs:** 10% more calls, calls 10% longer or shorter, shrinkage 5 points higher, a higher target; the change in agents to schedule as bars from zero, and the service level if they aren't added | Every input multiplies the others; 10% more calls than planned drops that half hour to about 19% if no one is added | Insight |
| **Step 6 and "more to know":** where to look when service level misses, in order, and the levers during the day; Erlang C's assumptions, Erlang A and B, Little's Law and a pooling table, in sections that open on click | Keeps the page short while the fuller explanation is one click away | Clarity |

The page is in the Data menu, has a card and picture on the landing page (tools/home-previews.mjs has its framing), a README row and the short links happendemo.com/forecast and /staffing. The footer version is v1.0. The Erlang C code was checked against the worked example in my notes: 300 calls, 5-minute handle time, 80% in 30 seconds gives 56 agents at 83.0%, 52 agents at 42.7% with a 105-second wait, 61 agents at a 5:30 handle time, and 84 to schedule at 33% shrinkage.

**How it was checked:** in the browser at desktop and phone width: every slider, method button, day and half-hour click, month change, Reset and a shared link; no console errors and no sideways scrolling on a phone.

</details>

---
← [Performance Driver Explorer](3b-Iteration-Log-Performance-Driver-Explorer) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Process Stability Monitor](3b-Iteration-Log-Process-Stability-Monitor) →
