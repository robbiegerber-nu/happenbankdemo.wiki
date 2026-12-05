# Iteration Log — Process Stability Monitor

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Process Stability Monitor**

**5 iterations · 12 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/stability.html)

Tells a real change from normal variation: control charts for 17 KPIs, with limits from 1.0 to 3.0 sigma, run rules, small panels by queue or other dimension, and weekly or daily points.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.8**](#user-content-stability-v1-8) | I asked whether "3σ" in the chart title meant 3 standard deviations, whether that's the industry standard, and whether readers could change it. They could, with the Limits slider, but nothing near the chart said so | A line under the subtitle says what the setting means in words and how often a stable process crosses it by chance, with a "Change the limits ↑" button that takes you to the slider | 2 |
| [**v1.9**](#user-content-stability-v1-9) | I asked why the upper and lower limits on phone service level weren't straight lines. Nothing on the chart said they follow each week's call volume, and the calls behind each week weren't shown | A line under the chart explains why the limits step in and out; the hover and the table show each point's calls (or chats, surveys…) | 3 |
| [**v1.10**](#user-content-stability-v1-10) | The baseline was shaded gray, but nothing said how many weeks it held. Adding the count showed 25 weeks in a band that held 26 points: the week of Apr 26 was shaded but not used | The band, subtitle and key give the baseline's length, and a week that starts before the period now counts in the baseline | 2 |
| [**v1.11**](#user-content-stability-v1-11) | A queue panel said "3 outside", but I could see 5 red diamonds. I guessed the baseline points weren't counted, and asked for the count to show which points it meant | Baseline signals are drawn hollow and named in the key; hovering any count lists its points, enlarges them on the chart and says what it leaves out | 3 |
| [**v1.12**](#user-content-stability-v1-12) | I asked whether run rules were using baseline weeks: 2 of the 23 counted signals came from a run that started in the baseline. Then I noticed "on one side" didn't say above or below | Runs that reach back into the baseline still count, and say so ("including 3 baseline weeks"); every signal says which way it points ("8 in a row above the center line") | 2 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 to 1.7 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards), among them Zoomed trends, Dates on axes, Complete periods, Page help and Picked from a list, so this dashboard's own changes start at v1.8.

## Details

<a name="stability-v1-12"></a>

<details>
<summary><b>v1.12 &middot; Signals that say which way, and where they started</b> &nbsp;(2 changes)</summary>

**What I noticed:** on phone service level, the run rules seemed to include baseline weeks. Checking showed two things. The hollow rings in the gray band were baseline signals, which v1.11 already leaves uncounted. But the rules read every point in order, so a pattern could start in the baseline and finish in the period: May 31 and Jun 7, 2026 were flagged "8 in a row" because service level had been above the center since the week of Apr 12. Counting period weeks only would give 21 run-rule signals instead of 23. While looking at these, I also noticed "8 in a row on one side" didn't say whether the weeks were above or below the center line.

**What I weighed:** cutting runs at the start of the period, or keeping them. Applying the rules to the unbroken sequence against the same center line is the usual practice, and cutting the run would hide a shift that was already under way until 8 period weeks had passed. I chose to keep them and say so.

| Change | Why | Type |
|---|---|---|
| **A period signal whose pattern reaches back into the baseline says how far:** "8 in a row above the center line, including 3 baseline weeks" (May 31), "…including 2 baseline weeks" (Jun 7), "2 of 3 beyond 2σ above the center line, including 1 baseline week" (May 3). For "2 of 3", only the baseline weeks the pattern needs are counted. It shows in the point hover, the table, the count notes and the summary line; the page help explains it. The count stays at 23 | The reader can see why a week early in the period completes an 8-week run, without the rule changing | Clarity |
| **Every signal says which way it points:** "Above the upper limit" or "Below the lower limit" instead of "Outside the limits"; "8 in a row above (or below) the center line" instead of "on one side"; "6 in a row rising (or falling)"; "2 of 3 beyond 2σ above (or below) the center line". Multiple rules are separated by semicolons. The page help's rule list uses the same words | Whether a metric shifted up or down is the first thing a reader needs; for handle time, "below the lower limit" means faster calls | Clarity |

The footer version is now v1.12. The landing page picture shows the summary line, so it was regenerated.

**How it was checked:** in the browser: phone service level's table and notes (May 3, May 10, May 31, Jun 7 and Jun 14, 2026; baseline weeks rising, falling and below the lower limit); handle time ("below the lower limit; 8 in a row below the center line"); the count stays 23 and the outside count 2; no console errors. A cached copy of the page first hid the change, so the page was reloaded fresh before checking.

</details>

<a name="stability-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Counts that show what they count</b> &nbsp;(3 changes)</summary>

**What I noticed:** on the "by queue" panels, Phone – General Servicing said "3 outside", but I could see 5 red diamonds: 2 in the gray baseline and 3 after it. I suspected the baseline points weren't counted, and that was right: the counts cover only the period, but signals in the baseline were drawn the same way as the ones counted. The main chart had the same mismatch ("2 weeks outside the limits", 4 diamonds).

| Change | Why | Type |
|---|---|---|
| **Signals in the baseline are drawn hollow:** an outlined diamond for outside the limits, an outlined amber ring for a run rule, with a key entry "Signal in the baseline (not counted)". Their hover adds "in the baseline, not counted" | Filled marks are the ones counted, so the counts match what you see. Baseline signals stay visible, because they're still worth knowing about when trusting the limits | Clarity |
| **Hovering or tabbing to a count explains it:** the "3 outside" and "22 run rules" chips on each panel, and the "2 weeks outside the limits" and "23 run-rule signals" phrases on the main chart (now dotted-underlined). The note lists the weeks and values, oldest first (the latest 6, with the rule for run rules), and ends "Not counted: 2 weeks in the baseline, drawn hollow." It sits above the count, so the chart stays in view | The count names its points, and what it leaves out, where the question comes up | Clarity |
| **The points a count refers to are enlarged** with a dark outline while its note is open, and the other points fade. The page help now says counts cover the period only | You can see which marks the count means without reading dates | Clarity |

The footer version is now v1.11. The landing page picture shows the main chart, so it was regenerated.

**How it was checked:** in the browser: the General Servicing chip lists May 3, 10 and 17, 2026 and the 2 baseline weeks it leaves out; Lending & Mortgage's 21 run rules list the latest 6 and "15 earlier weeks not listed"; the main chart's phrases and key; the enlarged points and faded others; dark mode; phone width (panels hidden as before, main chart phrases still work); no console errors.

</details>

<a name="stability-v1-10"></a>

<details>
<summary><b>v1.10 &middot; How long the baseline is</b> &nbsp;(2 changes)</summary>

**What I noticed:** the baseline was shaded gray, and the subtitle gave its dates, but I wanted to know how many weeks it held without counting points.

**What I weighed:** a label on the band itself, a hover note, a bracket under the axis, or a count in the summary line. I chose the label on the band, where the eye already goes, repeated in the subtitle and the key for anyone reading the text.

**What building it turned up:** the label first read "25 weeks", but the band held 26 points. The week of Apr 26 (Sunday Apr 26 to Saturday May 2) crosses from the baseline months into the period. Only weeks wholly inside Nov 1 – Apr 30 were used for the limits, so it was drawn in the band and labelled "(baseline)" in the table, but wasn't in the baseline or the period. I asked whether to include it, and whether that would change the baseline.

| Change | Why | Type |
|---|---|---|
| **The baseline's length is on the chart:** "Baseline · 26 weeks" at the top left of the gray band, with "(26 weeks)" in the subtitle and "Baseline (26 weeks)" in the key. Daily charts count days with data ("152 days"); if low-volume points are left out, it reads "26 weeks, 24 used". The label shortens to "Baseline" on a narrow band, and there's no band or label when the baseline is the period itself | The reader sees how much history the limits come from without counting points | Clarity |
| **A week that starts before the period counts in the baseline,** even if it ends inside the period, so every point in the band is used. The subtitle names the weeks actually used: "baseline Nov 2, 2025 – May 2, 2026 (26 weeks)". The page help says so. On phone service level, the center line moved from 73.0% to 73.4%, and the latest week's 3σ limits from 56.1%–89.9% to 56.9%–90.0%; still 2 weeks outside the limits and 23 run-rule signals | What's drawn as baseline is what the limits use. The change is small, because one week out of 26 moved | Correctness |

The footer version is now v1.10. The landing page picture shows this chart, so it was regenerated.

**How it was checked:** in the browser: phone service level weekly (label, subtitle, key, center and limits before and after, signal counts, table rows); daily (unchanged, 152 days); a 3-month baseline that has to be extended back ("Jun 15 – Nov 1, 2025 (20 weeks)", with the extension note); the period itself as baseline (no band or label); phone width; no console errors.

</details>

<a name="stability-v1-9"></a>

<details>
<summary><b>v1.9 &middot; Why the limits step in and out</b> &nbsp;(3 changes)</summary>

**What I noticed:** on phone service level, the dashed upper and lower limits stepped up and down from week to week instead of running straight. I had to ask why. The reason is that a percentage from fewer calls swings more by chance, so a Laney p′ chart widens each week's limits when there are fewer calls. The widest weeks were holiday weeks: the week of Jun 28, 2026 (July 4) had 12,907 calls against 16,722 the week before, and its 3σ limits ran from 53.4% to 92.6%. The only explanation was one line in the page help at the bottom of the page, and the hover gave the volume as "n = 20,432".

| Change | Why | Type |
|---|---|---|
| **A line under the limits line explains the steps,** on every percentage chart: "Why the limits step in and out: each week's limits come from that week's number of calls. Fewer calls make the percentage swing more by chance, so the limits widen, as in holiday weeks. Hover over a point to see its calls." The daily version mentions weekends and holidays. Each metric names its own volume: chats, surveys, IVR sessions and so on. Charts whose limits are straight (times, counts, NPS, adherence, occupancy) don't show it | The reader sees the reason at the chart, in words, without opening the page help | Clarity |
| **The hover names the volume in words:** "20,432 calls" instead of "n = 20,432" | "n" is a statistics term; the Style Guide keeps those off the dashboards | Clarity |
| **The table has a volume column** ("Calls", "Surveys", "Answered calls"…) between the metric and the center line, on every metric that has one. The page help now says the limits step with each week's or day's volume | The numbers behind each week's limits can be read without hovering | Clarity |

The footer version is now v1.9. The landing page picture starts at this chart's card, so it was regenerated.

**How it was checked:** in the browser: phone service level weekly (line shown, hover "20,432 calls", Calls column, the July 4 week at 12,907); CSAT daily (the daily wording with "surveys", Surveys column); handle time (line hidden, Answered calls column); contacts (line hidden, no volume column); no console errors.

</details>

<a name="stability-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Limits that explain themselves</b> &nbsp;(2 changes)</summary>

**What I noticed:** the chart title read "Phone service level, weekly, 3σ limits". I had to ask whether 3σ meant 3 standard deviations, whether 3 was the industry standard, and whether a reader could change it to suit their tolerance. The Limits slider was already in the filter bar (1σ to 3σ in half steps), but nothing on the chart pointed to it, and the explanation was in the page help at the bottom of the page.

| Change | Why | Type |
|---|---|---|
| **A line under the subtitle explains the setting in words,** and changes with the slider. At 3σ: "3σ limits (the industry standard): 3 standard deviations either side of the center line. On a stable process, only about 3 points in 1,000 fall outside by chance." At 2σ, about 1 point in 20, "often used as an early warning"; at 1σ, about 1 in 3, "so most signals at this setting are false alarms". The page help now says 3σ, the default, is the industry standard | A reader sees what the symbol means and what the trade-off is, at the chart, whatever setting they pick | Clarity |
| **A "Change the limits ↑" button** after the line moves focus to the Limits slider and briefly highlights it. The slider now reads "3 standard deviations" to screen readers instead of "3". On phones, where the filters are hidden, the button is hidden too | The control is easy to find from where the question comes up | Clarity |

The σ symbol stays in the title, the limit labels and the key, which are short and now explained. The footer version is now v1.8. The landing page picture starts at this chart's card, so it was regenerated.

**How it was checked:** in the browser: the line at each setting; the button moves focus to the slider, which then changes with the arrow keys and updates the title, line and link; one line under the subtitle at 1600 pixels, with the buttons still on the right; phone width in dark mode, with the button hidden; no console errors.

</details>

---
← [Forecasting & Staffing](3b-Iteration-Log-Forecasting-and-Staffing) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Customer Experience](3b-Iteration-Log-Customer-Experience) →
