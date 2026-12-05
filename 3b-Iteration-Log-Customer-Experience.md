# Iteration Log — Customer Experience

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Customer Experience**

**12 iterations · 31 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/cx.html)

How customers feel, and what drives it: satisfaction, NPS, first contact resolution and four more measures over 13 months, each group's pull on the overall result, what goes with higher scores, comment themes, and complaints by category, cause and severity.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.10**](#user-content-cx-v1-10) | I found three columns of the "by contact reason" table hard to read for business users: "Reading", "Pull on overall" and "n" | The gap and whether it's clear share one column; "Effect on overall CSAT" is in points, with a hover sentence and a key; a takeaway line names the biggest drag; "n" is "Surveys" or "Contacts" | 4 |
| [**v1.11**](#user-content-cx-v1-11) | Every row in the "vs prior month" column said "within chance". I asked why, and whether it meant anything | Changes that aren't clear are gray with no label; clear ones keep "Improved" or "Slipped"; the note says how big a change a typical group needs | 2 |
| [**v1.12**](#user-content-cx-v1-12) | I found the note's sentence on "No clear difference" confusing: "…that it could be" left the reader to work out what "it" was | The sentence says it outright: the gap could just be everyday ups and downs, because it is small or based on few surveys | 1 |
| [**v1.13**](#user-content-cx-v1-13) | I liked the story in "What goes with higher scores", but "Share that did not" and "Overall if all matched" were hard to follow, and I asked for a clarity check of the whole table | Rows name the problem; columns read how often → score when it happened and when it didn't → gap → effect on overall, as in the table above; a takeaway line; a note that the effects overlap; a full CSV | 5 |
| [**v1.14**](#user-content-cx-v1-14) | I found the new note under "What goes with lower scores" confusing and asked for plain business language | Four short sentences: where problems are counted, what the effect means, don't add the rows up, and problems that go with lower scores don't always cause them | 1 |
| [**v1.15**](#user-content-cx-v1-15) | The "mix of answers" chart looked the same every month, and the table under it was hard to follow. I asked what story the card should tell | "Who isn't satisfied?": a takeaway line, a chart of only the customers who weren't satisfied on a scale that shows change, and a Sep → Oct → change table | 4 |
| [**v1.16**](#user-content-cx-v1-16) | I found the new takeaway line on "Who isn't satisfied?" confusing | It leads with "About 1 in 6 customers", says "most of them" and "of all customers" so the numbers are clear, and drops the repeated "(no clear change)" | 1 |
| [**v1.17**](#user-content-cx-v1-17) | "What customers said" had no headline or story, its CSAT column was always 100% or 0%, and I didn't know what CES stood for | Themes grouped under satisfied, neutral and dissatisfied, with a takeaway line; the CSAT column removed; "Effort score (CES)" explained; unclear changes gray | 4 |
| [**v1.18**](#user-content-cx-v1-18) | I hadn't known what CES stood for. The tiles gave full names and the tables gave short ones, with nothing tying them together | The tiles show each short name ("CSAT · Target ≥ 80.0%"); table headings with a short name show the full name under it; the "What goes with" title spells it out | 3 |
| [**v1.19**](#user-content-cx-v1-19) | When I scrolled "What customers said", the answer-group row slid under the column headers and the two overlapped | Group rows now scroll with the table, and the headers stay clean | 1 |
| [**v1.20**](#user-content-cx-v1-20) | "Complaints by category" said "within chance" on every row and had no headline. I asked what the story was | A takeaway line: where complaints come from, which are most serious, which are slowest to close, and whether any changed clearly. Unclear changes are gray, with no "within chance" line; the note says what high severity means | 4 |
| [**v1.21**](#user-content-cx-v1-21) | I asked what "Regulatory" meant on the complaints card. The note said "flagged as a regulatory matter", which didn't explain it | The note says "Regulatory is the share the bank must report to a regulator." | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 to 1.9 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards), among them Month clicks, Temporary month clicks, Picked dates, No statistics terms and Picked from a list, so this dashboard's own changes start at v1.10.

## Details

<a name="cx-v1-21"></a>

<details>
<summary><b>v1.21 &middot; What "Regulatory" means</b> &nbsp;(1 change)</summary>

**What I noticed:** after v1.20 explained severity, I asked what the Regulatory column meant. The note said "the share flagged as a regulatory matter", which repeats the word instead of explaining it.

| Change | Why | Type |
|---|---|---|
| **The note now reads "Regulatory is the share the bank must report to a regulator."** This is the data dictionary's definition ("True if reportable to a regulator") in plain words | Readers can tell it apart from the Regulator Referral row under "Received through", which counts complaints that came in through a regulator | Clarity |

The footer version is now v1.21. The landing page picture doesn't show this card, so it didn't change.

**How it was checked:** in the browser, the complaints note reads the new sentence; no console errors.

</details>

<a name="cx-v1-20"></a>

<details>
<summary><b>v1.20 &middot; Complaints, with a story</b> &nbsp;(4 changes)</summary>

**What I noticed:** every row of "vs prior month" on "Complaints by category" said "within chance", the same problem v1.11 fixed in the by-group table. The card also had ten columns and no headline, so I asked what its story was.

**What the data says (Oct 2026):** three categories make up 84% of complaints, and Fees & Charges alone is about 2 in 5. Fraud & Disputes complaints are the most serious: 22% are high severity, about twice the 10% average. Cards & Payments complaints are the slowest to close: 56% closed within 7 days, against 65% overall. No category changed clearly from Sep 2026.

| Change | Why | Type |
|---|---|---|
| **A takeaway line above the table** that tells that story for whichever view is picked. By category, root cause or channel: the three largest and their share, the biggest one as a plain fraction, the most serious (if its high-severity share is at least 1.5 times the average), the slowest to close (if it is at least 7 points behind overall), and any clear change. By severity: how many complaints were high severity, and how much longer they take to close. Groups with fewer than 30 complaints are left out of "most serious" and "slowest" | The reader gets the point before reading ten columns | Clarity |
| **Unclear changes are gray**, with no "within chance" line under them, as in the by-group table since v1.11. Clear changes keep "Improved" or "Slipped". The column heading says what is compared: "change in per 1,000" | Only real changes stand out | Clarity |
| **The note says what gray means:** "Gray changes are too small to tell apart from everyday ups and downs." | The same words as the other cards | Clarity |
| **The note says what severity means:** "Severity is how serious the complaint is: High means the customer lost money, couldn't get to their account, or the bank faces legal risk." I asked what high severity meant; the data only labels each complaint Low, Medium or High, so this is the usual meaning at a bank | The takeaway and a column lean on "high severity", and nothing on the page said what it was | Clarity |

Compared with the same month last year, the line names the clear changes, for example "Chat rose clearly from Oct 2025 (+3.11 per 1,000 contacts)". The footer version is now v1.20. The landing page picture shows the tiles and the trend chart, so it didn't change.

**How it was checked:** in the browser, all four views (category, root cause, severity, channel), compared with both the prior month and the same month last year. This caught a severity sentence that named low severity instead of high, and a borderline "slowest to close" (Callback, 60% against 65%); both were fixed. No console errors.

</details>

<a name="cx-v1-19"></a>

<details>
<summary><b>v1.19 &middot; A clean header when scrolling</b> &nbsp;(1 change)</summary>

**What I noticed:** scrolling the themes table in "What customers said" made "Satisfied (4–5)" print over "Theme" and the other column headers.

| Change | Why | Type |
|---|---|---|
| **The answer-group rows (Satisfied, Neutral, Dissatisfied) scroll with the table** and have a solid background. Every table heading on this page stays at the top of its box when you scroll. The group rows are built as headings too, so they stuck at the top as well, and their see-through shading let the column headers show through | Only the column headers stay put, so the table reads cleanly at any scroll position | Fixes & polish |

The footer version is now v1.19. The landing page picture shows the tiles and the trend chart, so it didn't change.

**How it was checked:** in the browser, scrolled the themes table part way and confirmed the column headers stay clean and the group rows scroll under them; no console errors.

</details>

<a name="cx-v1-18"></a>

<details>
<summary><b>v1.18 &middot; Short names tied to full ones</b> &nbsp;(3 changes)</summary>

**What I noticed:** after v1.17 I asked for the same fix across the page. The tiles said "Customer effort score" and the tables said "CES", but nothing on the page connected the two. The same was true of CSAT, NPS and FCR.

| Change | Why | Type |
|---|---|---|
| **Each tile with a short name shows it on its target line:** "CSAT · Target ≥ 80.0%", "NPS · Target ≥ +30", "CES · No target", "FCR · Target ≥ 75.0%". Putting it after the tile's name made "Customer satisfaction (CSAT)" wrap to three lines and pushed that tile's number out of line, so it went on the target line instead | The tiles are where readers learn the measures, so that's where the short name is introduced | Clarity |
| **Table headings with a short name show the full name under it:** "CSAT / Customer satisfaction" in the by-group table, and "CSAT when it happened / Customer satisfaction" in "What goes with lower scores". Also "Complaints / 1K / Complaints per 1,000 contacts" and the other measures whose short name differs | A reader who lands on a table still sees what the column is | Clarity |
| **The "What goes with" title spells it out:** "What goes with lower scores: Customer satisfaction (CSAT)" | The card's title no longer depends on knowing the short name | Clarity |

"Effort score (CES)" on the themes card was already spelled out in v1.17. The footer version is now v1.18. The landing page picture shows the tiles, so it was regenerated (images ?v=2.26).

**How it was checked:** in the browser, every tile and both tables at desktop width, the tiles' numbers lined up, and the new landing picture on the Home page; no console errors.

</details>

<a name="cx-v1-17"></a>

<details>
<summary><b>v1.17 &middot; What customers said, and why</b> &nbsp;(4 changes)</summary>

**What I noticed:** "What customers said" listed 12 comment themes with Surveys, Share, vs prior month, CSAT and CES. It had no headline, the CSAT column read 100.0% or 0.0% on every row, and I didn't know what CES stood for (I guessed Customer Experience Score).

**What I found:** CES is the Customer Effort Score: how easy it was to get help, from 1 to 7, higher is easier. Each theme comes from one answer group: the four praise themes only from satisfied customers (4–5), "Took longer than expected" and "Okay experience" only from neutral ones (3), and the six complaints only from dissatisfied ones (1–2). That's why CSAT was always 100% or 0%. Grouped that way, the card tells the story behind the one above it: satisfied customers praise four things about equally, neutral customers, the ones easiest to win over, mostly say it took longer than expected (52%), and the few dissatisfied mostly say their issue wasn't resolved (48%). I mocked it up (docs/_mockup-cx-themes.html) and chose it.

| Change | Why | Type |
|---|---|---|
| **Themes are grouped under their answer:** "Satisfied (4–5) · 13,325 surveys, 83.4% of all", then Neutral (3) and Dissatisfied (1–2). A theme goes under the group most of its surveys answered in. "Share" is the share of that group (52% of neutral customers). The sort menu (Surveys, Effort score, Change in share) works inside each group | Shows why customers answered as they did, group by group | Clarity |
| **The title is "What customers said, in their own words", with a takeaway line:** "Satisfied customers spread their praise evenly across 4 themes. Neutral customers most often said 'Took longer than expected' (52% of them). The few dissatisfied customers most often said 'Issue not resolved' (48% of them)." It's worked out from the data each month | The story without reading the rows | Clarity |
| **The CSAT column is gone, and "CES" is "Effort score (CES)", "1–7, higher is easier".** A note under the table spells out Customer Effort Score | The group heading already says whether customers were satisfied; the effort score says what it measures and which way is better | Clarity |
| **Changes in share that aren't clear are gray**, using the same test as the other tables. In Feb 2026, six stand out, such as "Took longer than expected" +2.4 pts. The CSV adds the answer group, the share of the group and whether each change is clear | Consistent with the rest of the page; only real changes catch the eye | Consistency |

The footer version is now v1.17. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, Oct and Feb 2026, at desktop and phone widths, in light and dark mode; no console errors. The group headings first showed in plain type and were fixed before release.

</details>

<a name="cx-v1-16"></a>

<details>
<summary><b>v1.16 &middot; A takeaway line that reads at first glance</b> &nbsp;(1 change)</summary>

**What I noticed:** the v1.15 line read: "In Aug 2026, 16.8% of customers weren't satisfied, about 1 in 6. Almost all were neutral (15.6%); only 1.2% were dissatisfied. That's about the same as Jul 2026 (no clear change)." "Almost all were neutral" had no subject (almost all of whom?), so 15.6% looked like a share of the unhappy group rather than of all customers. The bold fell on "were neutral", and "about the same… (no clear change)" said the same thing twice.

| Change | Why | Type |
|---|---|---|
| **The line now reads:** "About 1 in 6 customers wasn't satisfied in Aug 2026 (16.8%). Most of them were neutral (15.6% of all customers); only 1.2% were dissatisfied. That's about the same as Jul 2026." Only "1 in 6" is bold. A clear change still says so: "That's up 5.3 pts from Jan 2026, a clear change." NPS: "About 1 in 2 customers wasn't a promoter… 32.3% were passives and 16.5% were detractors." | It leads with the plain fraction, says whom each number is a share of, and says each thing once | Clarity |

The footer version is now v1.16. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT for Aug and Feb 2026, NPS and effort score; no console errors.

</details>

<a name="cx-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Who isn't satisfied?</b> &nbsp;(4 changes)</summary>

**What I noticed:** "Customer satisfaction: mix of answers" looked the same every month, and the "What changed" table under it led with the change, then split two share columns and two survey columns. I asked what story the card was meant to tell.

**What I found:** the blue "Satisfied (4–5)" part of each bar is the CSAT score, so most of the chart repeated the trend above it and squeezed the rest into a sliver on a 0–100% scale. The story was in the sliver: about 1 in 6 customers isn't satisfied, and almost all of them are neutral (15.3% answered 3 in Oct 2026; 1.3% answered 1 or 2). That share rose from 16.5% in Jan to 21.8% in Feb 2026, the month of the mobile app re-platform, and took until May to settle. I mocked it up (docs/_mockup-cx-mix.html) and chose it.

| Change | Why | Type |
|---|---|---|
| **The card asks a question:** "Customer satisfaction: who isn't satisfied?" ("who isn't a promoter?" for NPS, "who didn't find it easy?" for effort). The subtitle says the rest were satisfied, which is the CSAT score | The card says what it's for, and how it relates to the score above | Clarity |
| **A takeaway line:** "In Oct 2026, 16.6% of customers weren't satisfied, about 1 in 6. Almost all were neutral (15.3%); only 1.3% were dissatisfied. That's about the same as Sep 2026 (no clear change)." In Feb 2026 it reads "That's up 5.3 pts from Jan 2026, a clear change." | The story in one sentence, with the month's numbers | Clarity |
| **The chart shows only the customers who weren't satisfied** (neutral and dissatisfied stacked), each month's total on top, on a scale from zero to a little above the highest month (0–30% for CSAT). The hover adds the satisfied share and the survey count | The Feb–Mar rise is easy to see; bars still start at zero | Accuracy |
| **The table is "Compared with Sep 2026":** Not satisfied (1–3), Neutral, Dissatisfied, and Satisfied: the CSAT score, each Sep → Oct → Change, in time order. Changes that aren't clear are gray; clear ones say Improved or Slipped. Survey counts moved to the hover and the CSV. A note explains neutral answers ("usually the easiest to win over") and gray changes | Reads left to right like the rest of the page, and only real changes stand out | Clarity |

"View as table" lists the not-satisfied share first, then each answer. The footer version is now v1.15. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT for Oct and Feb 2026, NPS and effort score, at desktop and phone widths, in light and dark mode; no console errors.

</details>

<a name="cx-v1-14"></a>

<details>
<summary><b>v1.14 &middot; The note in plain business language</b> &nbsp;(1 change)</summary>

**What I noticed:** the v1.13 note was accurate but hard going: "Effect on overall is how much lower (or higher) overall CSAT is because these surveys scored differently: how often it happened times the gap. The effects overlap…" It explained the arithmetic and used analyst words ("overlap", "what causes what").

| Change | Why | Type |
|---|---|---|
| **The note now reads:** "Problems are counted on the surveyed contact or in the 7 days after it. Effect on overall is how much each problem lowers overall CSAT. Don't add the rows up: one contact can have several problems, such as not being resolved and then a repeat contact. And a problem that goes with lower scores doesn't always cause them: difficult issues get transferred more and score lower anyway, so fixing a problem may win back less than its effect." | Each sentence makes one point, in words a manager would use, and the warnings say what to do ("don't add the rows up") | Clarity |

The footer version is now v1.14. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, the note on CSAT and effort score; no console errors.

</details>

<a name="cx-v1-13"></a>

<details>
<summary><b>v1.13 &middot; What goes with lower scores, in plain words</b> &nbsp;(5 changes)</summary>

**What I noticed:** two columns, "Share that did not" and "Overall if all matched", were hard to understand, so I asked for a check of the whole table. It found seven problems:
- Row names mixed good outcomes ("Resolved on first contact") with missing bad ones ("Not transferred"), so "When it did not" on "Not transferred" meant *was* transferred.
- "Share that did not" didn't say what didn't happen.
- "Overall if all matched" was the same idea as "Effect on overall" in the table above (how often × the gap: 23.9% × 34.6 = 8.3 pts), under another name.
- The five "+" figures added to 14 pts, which would put CSAT at 97%. They overlap, and nothing said so.
- How often and what it costs were at the far right.
- "Difference" still said "within chance".
- The CSV left out the share and overall columns.

I mocked up a fix (docs/_mockup-cx-goeswith.html) and chose it.

| Change | Why | Type |
|---|---|---|
| **Rows name what went wrong:** Not resolved on first contact · Contacted us again within 7 days · Answered after the service level · Transferred · Escalated. The title is "What goes with lower scores: CSAT" ("a harder experience" for effort) | "When it happened" always means the problem: no double negatives | Clarity |
| **Columns read as the story:** How often (share of surveys) → CSAT when it happened → When it didn't → Gap (−34.6 pts) → Effect on overall CSAT. Sorted by how often, most first, as the [sorting rule](Dashboard-Style-Guide) asks, and the subtitle says so | The two facts a reader needs first are no longer at the far right, and the order is easy to see | Clarity |
| **"Overall if all matched" is "Effect on overall CSAT"** (−8.3 pts), with the same bar, key and hover as the table above: "Surveys where this happened take 8.3 pts off overall CSAT. If they had scored like the rest, overall would be 91.7%." Gaps that aren't clear say "No clear difference" | One name and one look for one idea across the page | Consistency |
| **A takeaway line above the table:** "Not resolved on first contact goes with the biggest drop: it happened on 23.9% of surveys, which scored 34.6 pts lower, taking 8.3 pts off overall CSAT." It names the largest clear effect | The main point without reading the columns | Clarity |
| **The note says the effects overlap and can't be added up**, and that fixing a problem may not win back all of its effect, because they show what goes together, not causes. The CSV now has every column: share, both scores and counts, gap, effect and whether the gap is clear | Stops readers adding the effects or reading them as a promise; the download matches the table | Accuracy |

Also fixed: the subtitle on non-survey measures said "because fcr isn't a survey score"; it now keeps short names in capitals ("FCR"). The footer version is now v1.13. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT, NPS, effort score, and FCR and repeat contacts (which show CSAT), with the hover, at desktop and phone widths, in light and dark mode; no console errors.

</details>

<a name="cx-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A plainer note on "No clear difference"</b> &nbsp;(1 change)</summary>

**What I noticed:** the note under the by-group table said: "'No clear difference' means the gap is small enough, or based on few enough surveys, that it could be." The sentence ended on "it could be", which only made sense by reading back to the sentence before.

| Change | Why | Type |
|---|---|---|
| **The sentence now reads:** "'No clear difference' means the gap could just be everyday ups and downs, because it is small or based on few surveys." ("contacts" for the measures counted by contact) | It says what it means first, then why, without leaning on the sentence before | Clarity |

The footer version is now v1.12. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, the note on CSAT by contact reason; no console errors.

</details>

<a name="cx-v1-11"></a>

<details>
<summary><b>v1.11 &middot; Only clear changes stand out</b> &nbsp;(2 changes)</summary>

**What I noticed:** in October every contact reason's change against the prior month said "within chance", even −8.7 pts on P2P Payments Help. I asked why, and whether the label was worth showing.

**What I found:** the test was right; one reason in one month just has too few surveys. P2P Payments Help has about 200 a month, so a change needs to be about 13 pts to clear 3 standard errors. Across all 34 months and every contact reason, 11 of 1,254 month-to-month changes were clear, and a typical reason needed about 9 pts. Overall CSAT, with about 16,000 surveys, shows clear changes often (−5.4 pts in Feb 2026). A looser test (2 standard errors) would flag 93, about 2 reasons a month by chance alone among roughly 38, so I kept the test and changed how the column shows it. The bold numbers made noise look important, and a "within chance" line on every row said nothing.

| Change | Why | Type |
|---|---|---|
| **Changes that aren't clear are gray and plain, with no label.** Clear ones keep their color and "Improved" or "Slipped". Feb 2026 now shows two slips (Mobile App Error −7.4 pts, Password Reset / Locked Out −8.2 pts) among 36 gray rows. A clear change on response rate, which has no better direction, is tagged "Clear change" | The column points to the few changes worth acting on | Clarity |
| **The note under the table says how big a change needs to be:** "Changes against the prior month in gray are too small to tell apart from everyday ups and downs: a typical contact reason here needs to change by about 8 pts to be clear." It's worked out from the groups in the table, in the measure's unit (pts, effort score, or per 1,000 contacts) | Readers know why most rows are gray, and what would count | Clarity |

The footer version is now v1.11. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, CSAT for Oct, Feb and Mar 2026, effort score for Feb 2026 (12 clear slips), response rate and complaints; no console errors.

</details>

<a name="cx-v1-10"></a>

<details>
<summary><b>v1.10 &middot; A results table business users can read</b> &nbsp;(4 changes)</summary>

**What I noticed:** on "Customer satisfaction by contact reason", three columns only made sense after reading the footnote. "Reading" said "less favorable than the rest" or "within chance", which repeated the gap beside it in statistics language. "Pull on overall" was a number with no unit (−0.24 of what?) and no plain meaning. "n" was shorthand.

**What I weighed:** I mocked up two options. Both merge the gap and its reading, and rename "n". They differ in the pull column. Option A shows the effect in points ("−0.24 pts"). Option B shows what overall CSAT would be if the group matched the average ("83.6%"). B is easier to grasp on its own, but for groups above average it shows a lower overall, which can look like bad news, and its bar is harder to place. I chose A, with B's sentence in the hover.

| Change | Why | Type |
|---|---|---|
| **"vs all" and "Reading" are one column, "vs average"** (the overall result under the heading). The gap is the number; under it, **Clearly lower** or **Clearly higher** (green when favorable, red when not, bold and uncolored for response rate, which has no better direction) or *No clear difference*. Low volume shows there too | One column less, and the chance test sits under the number it tests, in plain words. I first wrote "could be chance", but it still sounded technical; "No clear difference" is the plain opposite of "Clearly lower" | Clarity |
| **"Pull on overall" is "Effect on overall CSAT"**, with its unit ("−0.24 pts"; per 1,000 contacts for complaints) and a line under the heading, "points it adds or takes". Hovering or tabbing to a value says it in a sentence: "If Dispute a Charge matched the average, overall CSAT would be 0.24 pts higher (83.7% instead of 83.4%)." A key names the bar colors: "Holds overall back" and "Helps overall". The footnote explains why a large group a little off the average can matter more than a small one far off, and that "No clear difference" means the gap is small enough, or based on few enough surveys, that it could be everyday ups and downs. The sort is now "Effect on overall, largest downside first" | The number says what it is and what it means for the result a manager reports | Clarity |
| **A takeaway line above the table** names the group that holds the overall back the most, and what matching the average is worth: "Fee Complaint takes the most off overall CSAT: 0.71 pts. If it matched the 83.4% average, overall would be 84.1%." It's hidden for response rate, and whenever no group holds the result back | A reader gets the point without reading the columns | Clarity |
| **"n" is "Surveys"** for satisfaction, NPS and effort, **"Contacts"** for resolution, repeats, complaints and response rate, in the column, the "most first" sort and the CSV | Says what's counted | Clarity |

The CSV columns are now `effect_on_overall`, `clearly_different` and `surveys` or `contacts`. "Within chance" under the "vs prior month" changes, and elsewhere on the site, is unchanged for now; the footnote ties the two together. The footer version is now v1.10. The landing page picture shows only the tiles, so it didn't need regenerating.

**How it was checked:** in the browser, all seven measures by contact reason: CSAT, NPS (whole points), effort (three decimals, no unit), FCR, repeat contacts and complaints (lower is better, so "adds the most to"), and response rate (no takeaway, no key). Hover by mouse; desktop and phone widths; light and dark mode; no console errors. A name clash with an existing variable stopped the page on the first load and was fixed before release.

</details>

---
← [Process Stability Monitor](3b-Iteration-Log-Process-Stability-Monitor) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Customer & Persona Insights](3b-Iteration-Log-Customer-and-Persona-Insights) →
