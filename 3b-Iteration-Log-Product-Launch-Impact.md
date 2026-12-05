# Iteration Log — Product Launch Impact

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Product Launch Impact**

**4 iterations · 16 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/launch.html)

What happens after a launch, and for how long: 16 launches, weekly from 8 weeks before to week 12, with volume against expected (seasons removed), handle time, resolution, satisfaction, repeats and service level, mix effects and overlapping launches, and planned impact against what happened.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.6**](#user-content-launch-v1-6) | It wasn't clear which launch was shown (AI Chat Assistant), or that you could pick another: the name was only in a gray line under a general title, and the menu was a small "Launch" box | The launch name is in the page title, in blue; a timeline of all 16 launches with the shown one filled and named, a click on any other opens it, and Earlier and Later buttons; the menu is labelled "Launch shown". Chosen from four mockups (Option C) | 4 |
| [**v1.7**](#user-content-launch-v1-7) | "Who contacted about it, and how" was three plain tables you had to read cell by cell to see whether the launch reached the customers it was aimed at | A three-line headline (who, how, complaints); for each persona and channel, an arrow from its usual share to its share of the launch's contacts, blue for more and teal for less; target personas tagged; the tables one click away. Chosen from four mockups (Option A, with arrows) | 5 |
| [**v1.8**](#user-content-launch-v1-8) | "Planned impact against what happened" was a chart of unnamed dots: you had to hover each one to know which launch it was, and nothing said whether the plan had been right | A two-line headline (how many launches peaked in line with their plan, and the surprises); one card per planned level with its typical peak, range, a strip of dots and its launches named and clickable; surprises in purple. Chosen from four mockups (Option D) and four headline wordings (1) | 4 |
| [**v1.9**](#user-content-launch-v1-9) | It wasn't clear that clicking a card charts it below: the only hint was the end of a gray note, and the blue outline didn't say what it meant | A line above the cards ("Click a card to chart it below. Charting … now."); the charted card is tinted, with an arrow pointing down at the chart, which has a matching blue top edge and a "Charted" label; other cards lift when you point at them. Chosen from four mockups (Option C, with Option A's line) | 3 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 to 1.5 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards): Sort by, Zoomed trends, Status ranges, Low volume and No statistics terms, so this dashboard's own changes start at v1.6.

## Details

<a name="launch-v1-9"></a>

<details>
<summary><b>v1.9 &middot; Cards that say they chart the measure below</b> &nbsp;(3 changes)</summary>

**What I noticed:** the six cards under the summary each chart their measure in the card below when clicked, but the only hint was the last sentence of the gray note under them ("Select a tile to chart it"), and the blue outline on the picked card didn't say what it meant. I asked for mockups and chose Option C, the picked card joined to the chart like a tab, with Option A's line above the cards (the others were a "Chart it" button in each card and a "Charted" chip in the sticky bar).

| Change | Why | Type |
|---|---|---|
| **A line above the cards:** "**Click a card to chart it below.** Charting contacts against expected now." It names the charted measure and changes with each click. The note on which weeks the cards cover moved up under it, without "Select a tile to chart it" | Says what clicking does before anyone has to guess, and the chart's measure is named where the reader is looking | Discoverability |
| **The charted card joins the chart like a tab:** it's tinted blue with a small blue arrow pointing down; the chart card below has a matching blue top edge, a "Charted" label above its title, and a subtitle that starts "Click another card above to chart it instead". On phones, where the cards are in two columns, the arrow is left out | Ties the card to the chart it drives, so the outline has an obvious meaning | Clarity |
| **Other cards lift slightly when you point at them** (not for people who've asked their system for less motion) | Behaves like a button, so it looks clickable | Discoverability |

**How it was checked:** in the browser: clicking each card updates the line, the tint, the arrow and the chart title; light and dark mode; phone width (no arrow, two columns); no console errors. The Home page picture starts at the cards, so it was regenerated and shows the tinted card, arrow and blue chart edge.

The footer version is now v1.9.

</details>

<a name="launch-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Planned impact against what happened, told as a story</b> &nbsp;(4 changes)</summary>

**What I noticed:** the card plotted each launch's peak week in a row for its planned impact (Low, Medium, High, Very High), but the dots had no names, so you had to hover each one to know which launch it was. Nothing said whether the planned impact had been a good guide, or which launches had surprised us. I asked for mockups and chose Option D, one card per planned level (the others were today's rows with names and ranges, all launches ranked by peak, and a grid of planned against how each launch behaved), with headline 1 of four wordings.

| Change | Why | Type |
|---|---|---|
| **A two-line headline,** written from the figures: "**The plan was a good guide:** 14 of 16 launches peaked in line with the impact planned for them. Typical peaks: low +46%, medium +119%, high +179%, very high +193%." and "**Surprises:** Fee Schedule Change (planned high) peaked like a very high launch (+230%); Small Business Digital Onboarding (planned medium) peaked like a low launch (+66%)." | The reader gets the answer first. It updates as launches are added | Storytelling |
| **One card per planned level,** Low to Very High: the number of launches, the typical peak in big numbers, the range, and a small strip of the launches' peaks on the same 0% to +250% scale in every card. The level with one launch says "peak of its one launch" instead of a range | Answers "what should we expect if we plan a launch at this level?" | Storytelling |
| **Every launch is named in its card,** largest peak first, with its peak. Clicking a name or a dot opens that launch; the shown launch is in bold and ringed on its strip; pointing to a dot gives its date, planned impact and peak week | No more hovering to find out which dot is which, and names are keyboard buttons | Clarity |
| **Surprises are purple,** in the list ("· like very high") and on the strip, and a note under the cards explains the rule in plain words: typical is the middle launch's peak for its level, and a launch "peaked like" another level when its peak is closer to that level's typical peak than to its own | Makes the launches that didn't behave as planned stand out, and says how they were picked | Clarity |

**How it was checked:** in the browser: clicking names and dots opens the launch and updates the bold name and ring; hover notes; light and dark mode; no console errors. The figures match the All launches table. The Home page picture stops above this card, so it didn't change.

The footer version is now v1.8.

</details>

<a name="launch-v1-7"></a>

<details>
<summary><b>v1.7 &middot; Who contacted about each launch, told as a story</b> &nbsp;(5 changes)</summary>

**What I noticed:** "Who contacted about it, and how" was three tables: persona, channel and complaints, each with contacts, share, usual share and difference. The story was there, for example that Small Business Owners made a third of the Business Rewards Credit Card's contacts against 9% usually, but you had to find it in the numbers. I asked for mockups and chose Option A, a usual dot and a launch dot on each row (the others were "× usual" bars, before-and-after stacked bars, and big numbers above the tables). I then asked for the launch dot to be an arrow, so it shows which way the share moved, and for the less-than-usual arrow to be a different color from the gray dot. I chose teal from light blue, teal and orange.

| Change | Why | Type |
|---|---|---|
| **A three-line headline,** written from the figures for each launch. For the Business Rewards Credit Card: "**Who:** Small Business Owners, who it was aimed at, made 1 in 3 of its contacts (33%), 3.6× their usual share." "**How:** More by email (19% against 8%) and secure message (6% against 3%), and less by chat (31% against 45%)." "**Complaints:** 10 complaints, all about account opening." Channels count as more or less at 3 points or more. Launches aimed at all customers get their own "Who" sentence, and high severity is given only for 30 complaints or more | The reader gets the answer before the chart. Each line is a whole sentence, ready for translation | Storytelling |
| **Arrows from the usual share to the launch's share** for every persona and channel: a gray dot at the usual share, and an arrow to the share of the launch's contacts, blue for more than usual and teal for less. Under 1 point, a small tick at the dot instead. Rows stay in order of launch contacts, largest first; the difference is at the end of each row, bold at 3 points or more | The length and direction of each arrow show how far and which way each group moved, without reading the numbers. Teal is clearly different from the gray dot and the blue arrows, and isn't a status color, since fewer contacts from a group isn't good or bad in itself | Storytelling |
| **Target personas are tagged** "TARGET" in purple beside their names, with a key below the charts (not for the launch aimed at all customers) | Shows at once whether the launch reached who it was meant for | Clarity |
| **Pointing to a row shows its figures:** the share of the launch's contacts and the count, the usual share and the difference | The exact numbers are there without crowding the chart | Clarity |
| **"View as table" shows the previous tables,** including complaints by category and high severity; the CSV is unchanged | Every number is still one click away, and the chart has a text alternative | Consistency |

**How it was checked:** in the browser for all 16 launches, including those with one, two and three target personas and the one aimed at all customers; the table view and back, the hover notes, light and dark mode; no console errors. The figures match the table view. The Home page picture stops above this card, so it didn't change.

The footer version is now v1.7.

</details>

<a name="launch-v1-6"></a>

<details>
<summary><b>v1.6 &middot; Which launch is shown, and how to open another</b> &nbsp;(4 changes)</summary>

**What I noticed:** the page opened on AI Chat Assistant (In-App), but nothing made that stand out. The title was a general "Product launch impact", the launch's name was only in the small gray line beneath it, and the menu that picks it was a small box labelled "Launch" in the sticky bar. Nothing said there were 16 launches to choose from. I asked for mockups and chose Option C, a timeline of launches (the others were the name as the title with a "Change launch" button, a bigger picker with ‹ › buttons, and a "Launch picked" chip).

| Change | Why | Type |
|---|---|---|
| **The page title names the launch,** in blue: "Product launch impact: AI Chat Assistant (In-App)". The line beneath gives its type, launch date and the weeks shown | The launch shown is the first thing you read | Clarity |
| **A timeline of all 16 launches** above the summary, 2024 to 2026: each launch is a dot, and the shown one is filled blue and named with its date. Pointing to a dot shows its name, date, type, planned impact and peak week; clicking it opens that launch. With the keyboard, the shown dot is one tab stop, and the left and right arrow keys open the earlier or later launch | You can see that there are other launches and when they were, and open any of them in one click | Discoverability |
| **"‹ Earlier" and "Later ›" buttons** above the timeline step through the launches in date order; each is greyed out at the end of the list | Lets you walk through the launches without aiming at a dot | Discoverability |
| **The sticky menu is labelled "Launch shown"** | Says what the menu holds, and it's still there after you scroll down. On phones the timeline is hidden and this menu is the way to change the launch | Clarity |

**How it was checked:** in the browser: clicking dots, Earlier and Later (disabled at the first and newest launch), arrow keys (focus moves to the new dot), the menu, Reset and the saved link (?l=). No focus box is left on a dot after a mouse click. Light and dark mode, desktop and phone widths; no console errors. The Home page picture starts at the tiles, below the timeline, so it didn't change.

The footer version is now v1.6.

</details>

---
← [Customer & Persona Insights](3b-Iteration-Log-Customer-and-Persona-Insights) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Operational dashboards](3b-Iteration-Log-Operational-Dashboards) →
