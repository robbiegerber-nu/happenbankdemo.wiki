# Iteration Log — Customer & Persona Insights

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Customer & Persona Insights**

**15 iterations · 45 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/personas.html)

Who contacts us most, how, and who has the worst experience: eight measures by persona, segment, age band and digital enrollment, each group against the rest, with the reasons behind each gap.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**v1.7**](#user-content-personas-v1-7) | Many column names were familiar, but a newer reader might not know what Reach or FCR meant, what each persona stood for, or what the segments were | Hover or tap notes on every column heading and on each persona, segment and digital-enrollment name: what it means, who is in it, and for segments what the name usually means at a bank | 5 |
| [**v1.8**](#user-content-personas-v1-8) | I found the last sentence of the segment notes, "Happen Bank's data doesn't record its own definition", unnecessary | The sentence is gone; "In banking, … usually means" already says it's the usual meaning | 1 |
| [**v1.9**](#user-content-personas-v1-9) | I didn't think it was clear what the group table compared each value with | One comparison in plain words: "compared with all customers" in the title, a short description, the All customers row moved to the top and shaded, and a hover note on each small number | 4 |
| [**v1.10**](#user-content-personas-v1-10) | On the small trend charts, a segment sat above the "All shown" line. I couldn't see how a group could be higher than all of them | The gray line is "All customers together", the subtitle says it's the same line in every chart and that groups above it raise the overall figure, and "All shown" is "All customers" everywhere on the page | 3 |
| [**v1.11**](#user-content-personas-v1-11) | I still didn't think the two sentences above and below the group table told an everyday business user how to read it. I asked for options and chose a short key | A "How to read this table" key in four bullets; the gap columns renamed "due to what they contact us about" and "due to how it went"; the note below explains both in plain words | 4 |
| [**v1.12**](#user-content-personas-v1-12) | After I clicked Reset, the Customer satisfaction tile was still outlined as selected. I wanted the default view clear of all selections | No tile is selected at first or after Reset; the cards below show customer satisfaction until a tile is clicked, and clicking the selected tile again clears it | 2 |
| [**v1.13**](#user-content-personas-v1-13) | Nothing said the cards at the top could be clicked to change the tables and charts below, and nothing in the sticky bar showed when a measure was picked | A line above the cards says what clicking one does; a picked measure gets a "Measure picked" chip in the sticky bar, beside any picked persona or segment | 2 |
| [**v1.14**](#user-content-personas-v1-14) | I picked "Customers who contacted", but the trend charts showed contacts per 100 customers. The card and the chart didn't match | The trend charts show the picked measure for every card: reach by quarter, the rest by month | 1 |
| [**v1.15**](#user-content-personas-v1-15) | Two cards were named differently from their table columns: "Customers who contacted" (Reach) and "Contacts per 100 customers a month" (Contact rate) | "Customers who contacted (reach)" and "Contact rate", with the full meaning of contact rate in its ⓘ popover and column note | 2 |
| [**v1.16**](#user-content-personas-v1-16) | On "How each group contacts", I didn't know how Phone and Callback differed, and the preferred-channel line under the chart was hard to read | Hover notes on each channel in the key; each persona's preferred channel beside its bar ("Prefers chat"); a note that the preference is a definition and the bars show what they actually used | 4 |
| [**v1.17**](#user-content-personas-v1-17) | The "Prefers" labels disappeared when the chart was shown by segment | Every grouping gets a "Prefers" label: for segments, age bands and digital groups, it's the channel most of their customers' personas are defined as preferring | 2 |
| [**v1.18**](#user-content-personas-v1-18) | The labels beside the bars didn't match the bars: 35–44 said "Prefers phone" though chat was its biggest share, and Mass said phone though half its contacts were chat | The label is now "Most used: chat", taken from the bar itself, so it always matches and changes with every filter and quarter; a persona's defined preference moved to its hover notes | 3 |
| [**v1.19**](#user-content-personas-v1-19) | "What customers contact about" was a plain grid of numbers that didn't tell a story, and its rate column wasn't called contact rate | Ranked bars of the top 10 reasons by contact rate, a one-sentence headline, "Fix first" tags, red CSAT and FCR cells below the all-customer average, and an all-customers bar with "× usual" when a group is picked; chosen from three mockups (Option A, with Option C's red cells) | 6 |
| [**v1.20**](#user-content-personas-v1-20) | "How often customers contact" was another plain grid that didn't tell its story | Stacked bars of each group's customers by number of contacts, ranked by the share contacting 4 or more times, with all customers on top and a plain-sentence headline; chosen from three mockups (Option A) and five headline wordings (4) | 5 |
| [**v1.21**](#user-content-personas-v1-21) | The headline on "What customers contact about" read awkwardly: long reason names in two bold runs | Labelled bullets, one fact per line ("Most common:", "More than usual:" when filtered, "Fix first:"), with the most common reason's share as a percentage too; chosen from five wordings (2) | 1 |

The first version is described with the [other dashboards](3b-Iteration-Log-Operational-Dashboards#user-content-ops-0). Versions 1.1 to 1.6 came from the shared rounds under [Operational dashboards](3b-Iteration-Log-Operational-Dashboards): Sort by, Zoomed trends, Persona line, Dates on axes, Status ranges, Low volume and Picked from a list, so this dashboard's own changes start at v1.7.

## Details

<a name="personas-v1-21"></a>

<details>
<summary><b>v1.21 &middot; A clearer headline for contact reasons</b> &nbsp;(1 change)</summary>

**What I noticed:** the v1.19 headline ran the long reason names together in two bold phrases ("Balance & Transaction Inquiry drives the most contacts (1 in 11). Password Reset / Locked Out, Mobile App Error and Online Banking Navigation are common and go worst: …"), which read awkwardly. I chose from five wordings: two labelled bullets. I also asked for the most common reason's share as a percentage, as well as "1 in 11".

| Change | Why | Type |
|---|---|---|
| **The headline is now labelled bullets, one fact per line.** For all customers in Q3 2026: "**Most common:** Balance & Transaction Inquiry, 1 in 11 contacts (9.1%)." and "**Fix first:** Password Reset / Locked Out, Mobile App Error and Online Banking Navigation. They're common and below average on both satisfaction and first-contact resolution." With a group picked, a middle line says "**More than usual:**" with the reasons it contacts about much more than all customers, for example Credit Builder: Fraud Alert Verification (1.73×), Dispute a Charge (1.72×) and Overdraft & Fee Question (1.62×). When nothing qualifies, the line says "none" and why | The labels make the long names easy to pick out, "Fix first" matches the tags on the bars, and the percentage gives the exact share beside "1 in 11". Each line is a whole sentence, ready for translation | Clarity |

**How it was checked:** in the browser for all customers, Credit Builder, Private (no "more than usual" and no "fix first" reasons), and a selection with no contacts. No console errors.

The footer version is now v1.21.

</details>

<a name="personas-v1-20"></a>

<details>
<summary><b>v1.20 &middot; How often customers contact, told as a story</b> &nbsp;(5 changes)</summary>

**What I noticed:** like the contact reasons card before v1.19, this card was a grid: customers, then the share with no contacts, 1, 2–3 and 4 or more, and the share of contacts from the 4 or more. Its story is that a small group of frequent contacters makes a big share of contacts, and some groups have far more of them than others. You had to work that out from the numbers. I asked for mockups and chose Option A, stacked bars (the others were "few customers, many contacts" bars and a highlighted table). Its first headline was hard to read, so I chose from five wordings: "one plain sentence, story first".

| Change | Why | Type |
|---|---|---|
| **The card is now stacked bars:** each bar is 100% of a group's customers, split into no contacts, 1, 2–3 and 4 or more. The 4-or-more part is purple, at the right end. Its figure sits inside the bar, or just after it when the part is too thin. All customers (or "All shown") is the first row, shaded | Each group's split can be compared at a glance, and the frequent contacters stand out | Storytelling |
| **Groups are ranked by the share contacting 4 or more times,** largest first, and the subtitle says so | The ranking is the story: which groups have the most frequent contacters. This is an exception to the usual "largest count first" order, and the subtitle names it | Storytelling |
| **"Contacts made by the 4 or more" is at the right of each row,** in bold when above all customers | Shows how much of each group's contacts the frequent contacters make | Clarity |
| **A one-sentence headline, story first,** written from the figures for each grouping and filter. For all customers in Q3 2026: "A few customers make many of our contacts: the 5% who contacted us 4 or more times made 19% of all contacts. Credit Builders and Small Business Owners have the most of these customers." Each grouping has its own whole sentence (segments, age bands, digital enrollment), ready for translation | The reader gets the point before the numbers. I chose this wording over percentages only, bullets, big numbers and a title with one line | Storytelling |
| **"View as table" shows the full figures** in the same order, with all customers first. Group names keep their hover notes, and pointing to a bar shows its figures | Every number is still one click away | Consistency |

**How it was checked:** in the browser by persona, segment, age band and digital enrollment, with persona, segment and age filters, an earlier quarter (Q1 2025), and a selection with no customers. Also the table view, hover notes, and light and dark mode. No console errors. The figures match the mockup.

The footer version is now v1.20. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-19"></a>

<details>
<summary><b>v1.19 &middot; What customers contact about, told as a story</b> &nbsp;(6 changes)</summary>

**What I noticed:** the card was a grid of the top 15 reasons with contacts, share, a rate, CSAT and FCR. It answered "why do customers contact us, and how well do we handle each reason?", but left the reader to find the answer in the numbers. The comparison with all customers only appeared after filtering. The rate column was called "Per 100 customers a month" rather than contact rate. I asked for a more compelling way to tell the story and was shown three mockups: ranked bars with "Fix first" flags (A), a "where to act" chart (B) and a table with highlights (C). I chose A with C's red cells, and asked for bold, easier-to-see column headings.

| Change | Why | Type |
|---|---|---|
| **The card is now ranked bars of the top 10 reasons by contact rate,** biggest first, with CSAT and FCR beside each bar under bold column headings. Point to a reason for its contacts, share, CSAT, FCR and the meaning of contact rate | The biggest drivers stand out at a glance, and each reason's results sit on the same line | Storytelling |
| **A one-sentence headline above the bars says what matters,** written from the figures. For all customers in Q3 2026: "Balance & Transaction Inquiry drives the most contacts (1 in 11). Password Reset / Locked Out, Mobile App Error and Online Banking Navigation are common and go worst: below average on both satisfaction and first-contact resolution." | The reader gets the story before reading any numbers | Storytelling |
| **"Fix first" tags** mark reasons in the top 10 that are below the all-customer average on both CSAT and FCR | Shows where improvement would help the most customers | Storytelling |
| **CSAT and FCR cells are shaded red when below the all-customer average** for the quarter (83.7% and 77.0% in Q3 2026), in the chart and the table. Low-volume figures say "low volume" and aren't shaded | Weak results are easy to spot without comparing numbers | Clarity |
| **When a group is picked, each reason gets a second, lighter bar for all customers, and "× usual"** (bold at 1.5× or more). The small line under CSAT and FCR is the difference from all customers for the same reason. The headline names the reasons the group contacts about much more than usual, for example Credit Builders: fraud alert verification (1.73×), disputes (1.72×) and overdraft and fees (1.62×). The title names the group ("What Private customers contact about") | The comparison with all customers is the most useful part, and it now shows in the picture and the headline, not only in a table column | Storytelling |
| **"View as table" lists all 38 reasons,** with Sort by, contacts and share. The column is now **Contact rate**, with its meaning on hover, and the red cells are there too | Every reason is still available, and the column name matches the card above | Consistency |

**How it was checked:** in the browser for all customers, Credit Builder, Private, ages 18–24, not enrolled in digital banking, two filters at once, and a selection with no contacts (the headline says so, and the key and note are hidden). Also the table view and its sorting, hover notes, low-volume figures, and light and dark mode. No console errors. The figures match the mockup.

The footer version is now v1.19. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-18"></a>

<details>
<summary><b>v1.18 &middot; The label beside each bar matches the bar</b> &nbsp;(3 changes)</summary>

**What I noticed:** the "Prefers" labels from v1.16 and v1.17 didn't match the bars. By age band, 35–44 said "Prefers phone" though chat was its biggest share (48% against 40%). By segment, Mass said phone though half its contacts were chat. The labels came from how each group's personas are defined, not from what the group did. They also ignored the other filters. What I wanted was the channel each group uses most.

| Change | Why | Type |
|---|---|---|
| **The label beside each bar is now "Most used: chat" (or phone, email…),** the longest part of that bar. It comes from the same numbers as the bar, so it changes with the quarter, the grouping and every filter | The label and the bar always agree | Accuracy |
| **A persona's defined preference is in its hover notes,** not beside the bar. Its name and its bar both say "Defined as preferring phone". The table view has a "Most used" column for every grouping, plus "Defined as preferring" for personas | The definition is still there for anyone who wants it, but isn't mistaken for what the persona did. The v1.17 estimate for segments and other groups is removed | Clarity |
| **The note under the chart says what the label means:** "'Most used' is the channel each age band contacted us through most in Q3 2026, the longest part of its bar." By persona it adds that pointing to a name shows its defined preference. On narrow screens it says to point to or tap a bar | People know where the label comes from | Clarity |

**How it was checked:** in the browser, by checking each label against its bar's figures for 9 views: every grouping, with segment, age, digital and persona filters, and an earlier quarter (Q1 2025). Every label matched (48 bars). No console errors.

The footer version is now v1.18. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-17"></a>

<details>
<summary><b>v1.17 &middot; "Prefers" for every grouping</b> &nbsp;(2 changes)</summary>

**What I noticed:** after v1.16, "Prefers chat" and the other labels showed beside each persona's bar, but disappeared when the chart was shown by segment, age band or digital enrollment.

| Change | Why | Type |
|---|---|---|
| **Every group's bar has a "Prefers" label,** in the chart, its hover note and the table view. For a segment, age band or digital group, it's the preferred channel shared by most of its customers' personas, for the picked quarter. The hover note gives the share, for example Mass: "Prefers phone: 58% of its customers belong to personas defined as preferring phone" | The labels work the same way whichever grouping is picked. Only personas have a defined preference, so other groups take theirs from the personas their customers belong to. Mass customers mostly prefer phone but used chat most in Q3 2026 (50% against 41%) | Consistency |
| **The note under the chart explains it for each grouping:** "'Prefers' is the channel most customers in each segment are expected to prefer, based on the personas they belong to. It is not a measured result. The bars show the channels they actually used." On narrow screens, it says to point to or tap a bar | People can see where the label comes from without opening a hover note | Clarity |

**How it was checked:** in the browser by persona, segment, age band and digital enrollment (a label beside every bar), the hover notes and the note under the chart. No new console errors.

The footer version is now v1.17. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-16"></a>

<details>
<summary><b>v1.16 &middot; What each channel is, and each persona's preference</b> &nbsp;(4 changes)</summary>

**What I noticed:** the channel chart's key listed Phone, Callback, Chat, Email and Secure Message with no explanation, and I didn't know how Phone and Callback differed. Under the chart, one long line ran all eight preferred channels together ("Digital Native Starter chat · Busy Young Family chat · …"), which was hard to read and easy to take for the most-used channel.

| Change | Why | Type |
|---|---|---|
| **Each channel in the key has a hover note,** with the same dotted underline as elsewhere. Phone: "The customer called us and waited in the phone queue to speak to an agent." Callback: "The customer asked us to call them back instead of waiting on hold, and an agent called them." Chat, Email and Secure Message are explained too | Every channel is explained the same way, including the ones most readers know. The data dictionary says how each channel starts and is answered; Secure Message is described with its usual banking meaning (sent from inside online or mobile banking) | Clarity |
| **Each persona's preferred channel sits at the end of its bar:** "Prefers chat", "Prefers phone". The bar's hover note says it too | Each preference is beside the bar it belongs to, so it can be read across a row and compared with what the persona actually used | Usability |
| **The note under the chart is one plain sentence:** "'Prefers' is the channel each persona is defined as preferring, not a measured result. The bars show the channels they actually used." On screens too narrow for the labels, it says to point to or tap a persona's name instead | It replaces the long list, and says the preference is part of the persona's definition. For example, Credit Builders prefer phone but used chat a little more in Q3 2026 (47% against 44%) | Clarity |
| **The table view has a Prefers column,** and its channel headings have the same hover notes | The table says the same as the chart | Consistency |

**How it was checked:** in the browser, by persona at desktop and tablet widths (labels beside every bar, light and dark mode), by segment (no labels or note, because only personas have a preference), the table view, and every hover note. On phones this card is hidden, as before. While testing, an apostrophe in the narrow-screen note stopped the page loading; it was fixed and checked before logging. No console errors.

The footer version is now v1.16. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-15"></a>

<details>
<summary><b>v1.15 &middot; Card names that match the table</b> &nbsp;(2 changes)</summary>

**What I noticed:** the card called "Customers who contacted" is the group table's "Reach" column, and "Contacts per 100 customers a month" is its "Contact rate" column. Nothing tied them together.

| Change | Why | Type |
|---|---|---|
| **The card reads "Customers who contacted (reach)".** The same name is used in the "Measure picked" chip, the line above the cards, the trend title and the ⓘ popover | Readers can match the card to the Reach column in the table | Clarity |
| **"Contacts per 100 customers a month" is now "Contact rate"** on the card, chip, line above the cards and trend title. Its ⓘ popover and column note keep the full meaning: "Contacts per 100 customers a month: how many times identified customers contacted us, for every 100 customers on the books. No target; it shows who needs help most often." | The card matches the table column and is short, and the long name is one click or hover away | Clarity |

**How it was checked:** in the browser, with reach and then contact rate picked: card, chip, line above the cards, trend title, popover and column note. On a desktop-width screen "Customers who contacted (reach)" fits on one line; on narrower ones it wraps to two. No console errors.

The footer version is now v1.15. The landing page picture doesn't show the cards, so it didn't change.

</details>

<a name="personas-v1-14"></a>

<details>
<summary><b>v1.14 &middot; The chart always shows the picked card</b> &nbsp;(1 change)</summary>

**What I noticed:** with "Customers who contacted" picked, the trend card showed "Contacts per 100 customers a month by persona", with only a note at the end of the subtitle saying why. Reach is counted per quarter, so it had no monthly trend, and the card quietly showed a different measure.

| Change | Why | Type |
|---|---|---|
| **Reach has its own trend, by quarter:** "Customers who contacted by persona, 5 quarters", Q3 2025 to Q3 2026, about the same span as the 13 months the other measures show. The subtitle says "Reach is counted per quarter, so this chart is by quarter"; the table view and CSV are by quarter too | The picked card, the highlighted table column and the trend charts now always show the same measure | Correctness |

**How it was checked:** in the browser, all eight cards in turn: the highlighted column in the group table and the trend title matched the card each time, and the latest point for all customers matched the card's value (reach: 66.5%). Also reach with a persona picked and by segment (card, chart and table all 76.6%), and the table view. No console errors.

The footer version is now v1.14. The landing page picture shows the customer satisfaction trend, which didn't change.

</details>

<a name="personas-v1-13"></a>

<details>
<summary><b>v1.13 &middot; Picking a measure, made visible</b> &nbsp;(2 changes)</summary>

**What I noticed:** the eight cards at the top change the group table and the trend charts, but nothing said so. Once a card was picked, only its outline showed it, and the outline scrolls out of view. Other dashboards show anything picked as a chip in the sticky bar.

| Change | Why | Type |
|---|---|---|
| **A line above the cards says what clicking one does:** "Click a card to show that measure in the group table and trend charts below. Until you do, they show customer satisfaction." Once one is picked: "Showing net promoter score in the group table and trend charts below. Click another card to change it." | Readers learn the cards are controls, and which parts of the page they change. Channels, contact reasons and "How often" don't change, so the line names only the two that do | Usability |
| **A picked measure gets a chip in the sticky bar:** "Measure picked: Net promoter score ×", with "Click × to go back to customer satisfaction" (or "Click × to clear it" for customer satisfaction). It sits beside any persona, segment, age band or digital enrollment picked, so with two picks both chips show | It stays in view while scrolling, and works like the other "… picked" chips on every dashboard | Consistency |

**How it was checked:** in the browser: page open, click NPS, pick Credit Builder from the table (two chips), × on the measure chip, click Customer satisfaction, Reset; and a link with a persona, a segment and a measure (three chips). The line, chips and link matched each time; the spoken label says only the table and trend charts change. No console errors.

The footer version is now v1.13. The landing page picture doesn't show the cards, so it didn't change.

</details>

<a name="personas-v1-12"></a>

<details>
<summary><b>v1.12 &middot; A clear default view</b> &nbsp;(2 changes)</summary>

**What I noticed:** after Reset, the Customer satisfaction tile still had a blue outline, so the page looked as if something was still picked. It was the default measure for the cards below, shown as a selection.

| Change | Why | Type |
|---|---|---|
| **No tile is selected when the page opens or after Reset.** The cards below still show customer satisfaction, and their titles and column names say so | The default view looks clear, so Reset visibly clears everything | Usability |
| **Clicking the selected tile again clears it,** returning to the default. A link with a picked measure keeps it | One click undoes a tile choice, as it does for a picked row | Usability |

**How it was checked:** in the browser: page open, click NPS, click NPS again, click FCR, Reset, click Customer satisfaction. Each time the outline, the trend title, the gap column names and the link matched. No console errors.

The footer version is now v1.12. The landing page picture doesn't show the tiles, so it didn't change.

</details>

<a name="personas-v1-11"></a>

<details>
<summary><b>v1.11 &middot; How to read the group table</b> &nbsp;(4 changes)</summary>

**What I noticed:** after v1.9, the group table's description was still one dense sentence about the comparison, and the note under it ("From what they ask is the gap you would expect from the group's channels and contact reasons alone, at everyone's results") explained the method, not how to read the table. I asked for options in everyday business language. Option A was a short key; option B a worked example using one row. I chose A.

| Change | Why | Type |
|---|---|---|
| **A "How to read this table" key in four bullets:** the top row is all customers and every persona is compared with it; the big number is the result and the small number how far above or below all customers it is; ▲ clearly better, ◆ clearly worse, no mark too small to call; click a persona to see the whole page for just those customers | A list can be scanned, and each bullet answers one question a reader has. The marks are shown in their table colors | Clarity |
| **The gap columns are renamed** "CSAT gap due to what they contact us about" and "CSAT gap due to how it went" (for whichever measure is picked), with wider columns so each name fits on two lines. Their hover notes say the same in a sentence | "From what they ask" and "The rest of the gap" didn't say what either part was | Clarity |
| **The note below explains the split in plain words:** "The last two columns split each persona's CSAT gap in two. What they contact us about: some reasons and channels have lower CSAT for every customer, so a group that uses them more has lower CSAT too. How it went: how this group's contacts turned out compared with other customers who contacted us about the same things. The two parts add up to the gap." For repeat contacts it says "higher" | The old note described the calculation | Clarity |
| **Measures with no split say how to see one:** "To see why each group is above or below all customers, pick CSAT, NPS, FCR or repeat contacts in the tiles at the top." | Replaces "have no mix split", an analyst term | Clarity |

**How it was checked:** in the browser, CSAT, repeat contacts and contact rate, by persona and by segment, on desktop and at phone width in dark mode. No console errors.

The footer version is now v1.11. The landing page picture doesn't show this card, so it didn't change.

</details>

<a name="personas-v1-10"></a>

<details>
<summary><b>v1.10 &middot; What the gray line is</b> &nbsp;(3 changes)</summary>

**What I noticed:** on "Repeat contact rate by segment, 13 months", Small Business ran above the "All shown" line. "All shown" read like a total, and a part can't be bigger than its total. The line is the rate for all customers together, a weighted average, so some groups sit above it and some below.

| Change | Why | Type |
|---|---|---|
| **The subtitle explains the lines:** "Blue is each segment; gray is all customers together, the same line in every chart. A segment above the gray line raises the overall figure, and one below lowers it." It's in short sentences, and the notes on reach and contact rate are sentences too | Says outright that the gray line is an overall figure groups can be above or below | Clarity |
| **The key says "Segment" (or Persona, Age band, Group) and "All customers together",** not "Group" and "All shown" | Names both lines in the reader's terms | Clarity |
| **"All shown" is "All customers" everywhere on the page** when no other filter is on: the trend table, chart hover notes, spoken labels and "How often customers contact". With another filter on, it stays "All shown" | Matches the "All customers" row added in v1.9, so one name means one thing | Consistency |

**How it was checked:** in the browser, repeat contacts by segment: subtitle, key, hover and spoken labels, and the "How often" table. No console errors.

The footer version is now v1.10. The landing page picture shows the trend charts' key, so it was regenerated.

</details>

<a name="personas-v1-9"></a>

<details>
<summary><b>v1.9 &middot; What each group is compared with</b> &nbsp;(4 changes)</summary>

**What I noticed:** in "Each group against the rest", I couldn't tell what the numbers were compared with. The table made two comparisons without saying which was which: the small number under each value was the difference from the "All shown" row at the bottom, but the ◆ and ▲ marks tested each group against everyone else, which is what the title's "the rest" meant. The two always point the same way, so readers only need one idea: compared with all customers.

| Change | Why | Type |
|---|---|---|
| **The title says what the comparison is:** "Each segment compared with all customers" (or persona, age band, or "Enrolled and not enrolled customers"). With other filters on, it ends "compared with all customers shown" | "Against the rest" named a comparison the small numbers didn't use | Clarity |
| **The description is short sentences:** "The small number under each value is the gap to All customers, the first row. ▲ clearly better, ◆ clearly worse; no mark means the gap could be everyday ups and downs. Sorted by customers, most first. Click a row to filter the page." | It replaces a long line joined by dots, and drops "the rest" and "beyond chance". The "clearly" wording matches Customer Experience | Clarity |
| **The comparison row is first, shaded, and called "All customers"** ("All shown" with other filters on). It was the last row | Readers see what everything is compared with before they read the groups, and it no longer scrolls out of view below them | Usability |
| **Each small number has a hover note,** for example "Mass, CSAT: 83.4%, against 83.7% for all customers (−0.3 pts). Clearly worse than everyone else (84.6%)." Unmarked gaps say "No clear difference." There is no underline, so the table looks the same | A small gap can still be clear for a large group: Mass is 73% of customers, so it pulls the overall figure toward itself. Giving everyone else's figure shows why | Clarity |

**How it was checked:** in the browser, by segment with no filters and with a persona picked (title, description and "All shown"), every hover note on the Mass row, light and dark mode, and phone width. The test behind the marks didn't change. No console errors.

The footer version is now v1.9. The landing page picture shows the trend charts, not this table, so it didn't change.

</details>

<a name="personas-v1-8"></a>

<details>
<summary><b>v1.8 &middot; Shorter segment notes</b> &nbsp;(1 change)</summary>

**What I noticed:** each segment note in v1.7 ended with "Happen Bank's data doesn't record its own definition." I didn't think readers needed it.

| Change | Why | Type |
|---|---|---|
| **The sentence is removed from the Mass, Mass Affluent, Private and Small Business notes.** They now end with the usual meaning, for example "In banking, Mass Affluent usually means customers with roughly $100K to $1M to invest." | "In banking, … usually means" already says it's the usual meaning, so the note is shorter with nothing lost | Clarity |

**How it was checked:** in the browser, all four segment notes, and nowhere else on the page uses the sentence.

The footer version is now v1.8. The landing page picture doesn't show the notes, so it didn't change.

</details>

<a name="personas-v1-7"></a>

<details>
<summary><b>v1.7 &middot; What each column, persona and segment means</b> &nbsp;(5 changes)</summary>

**What I noticed:** in "Each group against the rest", most column names are familiar, but a newer reader might not know what Reach, FCR or "The rest of the gap" meant. Persona names hint at who they are, but the description only appeared after filtering to one persona. When the table is switched from Persona to Segment, nothing said what Mass, Mass Affluent, Private or Small Business meant. I asked for hover notes with the context a business user would want, without making the page harder to use.

| Change | Why | Type |
|---|---|---|
| **Every column heading has a note.** The dotted underline used for "Low volume" marks it; hover, tap or tab to it. CSAT, NPS and FCR give the full name first, and each note says whether higher or lower is better, or that there is no target. The two gap columns repeat the note under the table in short | The definitions were only in the tile ⓘ buttons, away from the table. There are no new icons, and nothing in the table moves or wraps | Clarity |
| **Each persona name has a note:** its description, preferred channel and typical ages, and that this is how the persona is defined, not a measured result | Readers can see who each persona is without filtering the page to it | Clarity |
| **Each segment name has a note:** its share of customers in the quarter, which personas it is made of, and what the name usually means at a bank. For example: "Mass Affluent: 15% of customers in Q3 2026. Who's in it: Established Professional 41%, Affluent Investor 31%, Pre-Retiree Planner 28%. In banking, Mass Affluent usually means customers with roughly $100K to $1M to invest. Happen Bank's data doesn't record its own definition." | The data records only the segment names. The share and the personas come from the data. The usual meaning is labelled as such, at my request, so readers don't take it for Happen Bank's own rule | Clarity |
| **Enrolled and Not enrolled have a note:** signed up for online or mobile banking or not, with the share of customers. Age bands have none, as they need no explanation | The data dictionary's meaning, in plain words | Clarity |
| **The same notes are on the group names elsewhere:** the small trend charts, the channel chart labels and "How often customers contact" | A name means the same thing on every card | Consistency |

**How it was checked:** in the browser, all four "By" choices (persona, segment, age band, digital enrollment): every note's text, hover with the mouse, keyboard focus on a heading and on a row name, and a tap on a phone-width screen in dark mode. Clicking a row still filters the page and shows the "… picked" chip. No console errors.

The footer version is now v1.7. The landing page picture shows the small trend charts, whose names now have the dotted underline, so it was regenerated.

</details>

---
← [Customer Experience](3b-Iteration-Log-Customer-Experience) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Product Launch Impact](3b-Iteration-Log-Product-Launch-Impact) →
