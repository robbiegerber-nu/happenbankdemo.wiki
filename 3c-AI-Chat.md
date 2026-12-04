# 3c — AI Chat in the Dashboard

[Home](Home) › 3 — Dashboards › **3c — AI Chat in the Dashboard**

<details>
<summary><b>On this page</b> (16 sections)</summary>

- [Two ways to use it](#two-ways-to-use-it)
- [How an answer is made](#how-an-answer-is-made)
- [Charts](#charts)
- [Decisions](#decisions)
- [Business language](#business-language)
- [When it can't answer](#when-it-cant-answer)
- [Checking the AI's numbers](#checking-the-ais-numbers)
- [Privacy, safety and cost](#privacy-safety-and-cost)
- [Question log](#question-log)
- [Checking logged answers](#checking-logged-answers)
- [Reporting a problem](#reporting-a-problem)
- [How it was tested](#how-it-was-tested)
- [What went wrong](#what-went-wrong)
- [What it can't do](#what-it-cant-do)
- [Planned development: Beast mode](#planned-development-beast-mode)
- [The code](#the-code)

</details>

[Ask the data](https://robbiegerber-nu.github.io/happenbankdemo/chat.html) lets people type a question and get a short answer, with a link to the dashboard behind each figure and a chart when it helps. This page covers what it does, how it's kept honest and safe, how it was tested, and what it can't do.

> **All data is simulated.** The chat answers questions about a demonstration dataset. It is not affiliated with or endorsed by Happen Bank.

## Two ways to use it

Anyone can ask. Until November 30, 2026, open questions needed an access code.

| | Suggested questions | Your own question |
|---|---|---|
| **Who** | Anyone | Anyone, after a quick check that they aren't a bot |
| **Questions** | 18 prepared questions; the page suggests nine that the data can answer, and the rest appear as follow-ups | Any question about the data |
| **Who writes the answer** | The page, from a fixed sentence and a live calculation | Claude (Claude Opus 5.5), using the page's calculations |
| **What leaves the browser** | Nothing you type | Your question, and the figures needed to answer it |

Suggested questions are answered instantly and for free. Your own questions cost money to answer, so they have [daily and monthly limits](#privacy-safety-and-cost). If they're reached, the suggested questions still work.

## How an answer is made

The AI doesn't see the database. It can only ask the page for figures, and the page works them out with **the same code the dashboards use**.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant C as Claude
    participant L as Log
    B->>S: Question
    S->>L: Saves it
    S->>C: Question, rules,<br/>tools
    loop Up to 6 times
        C-->>S: Asks for a figure
        S-->>B: Passes it on
        B->>B: Works it out with<br/>the dashboards' code
        B->>S: Result
        S->>C: Result
    end
    C-->>S: Answer
    S->>L: Saves the answer<br/>and what was used
    S-->>B: Answer, reference,<br/>report key
    B->>B: Checks the figures,<br/>adds sources
```

- **In words:** the browser sends the question, with a pass it was given after the bot check. Claude asks for figures, such as phone [service level](Glossary#user-content-service-level) for October 2026, and the browser works them out with the dashboards' own code. The log is private.
- **Every step is saved as it happens,** so a question the page never finished is still in the log.
- **Suggested questions never reach the server:** they're answered in the browser, and nothing is logged.
- **The key** lets only the person who saw an answer report it. What happens next is under [Reporting a problem](#reporting-a-problem).

| Tool | What it answers |
|---|---|
| **Get a metric** | One KPI for a period, with its target and a comparison |
| **Breakdown** | A KPI by channel, queue, reason, [persona](Glossary#user-content-persona) and so on, where the data allows |
| **Score by outcome** | What goes with higher or lower satisfaction |
| **Launch impact** | What happened after a product launch, including service level |
| **Trend** | A KPI month by month, drawn as a line chart |
| **Time of day** | A phone or chat measure by hour of the day, drawn as a column chart: contacts, service level, speed of answer, [abandon rate](Glossary#user-content-abandon), or staffing against required |
| **Describe the personas** | Who each persona is: description, preferred channel, digital comfort, price sensitivity and typical ages |
| **Describe the data** | What exists, and how a KPI is defined |

Together they cover 24 KPIs.

## Charts

**A chart is shown whenever it helps, without being asked:** a line chart for a question about change over time, and a bar chart for a KPI split into three or more groups. A single figure, a comparison of two periods, and anything about teams get none. **The AI chooses what to chart; the page draws it.** The AI never supplies a value, and can't change one.

| Chart | Use | Built to the same rules as the dashboards |
|---|---|---|
| **Line** | A KPI by month | Zoomed in, says so, and can start at zero; target line; numbered events; totals drawn per day |
| **Bars** | A KPI by channel, reason, persona and so on | Starts at zero, with every value shown beside its bar |
| **Columns** | A phone or chat measure by hour of the day | Starts at zero; earliest hour on the left; target line |

- **At most two charts an answer, with one exception:** service level with no channel named gives four line charts, one a channel. Each channel has its own time limit and target, so they are never combined into one figure or one chart.
- **Hours are compared as recorded.** No hour is tested against another, so the AI says which are higher or lower, and never why.
- Every chart has a table view and a CSV download.
- **A trend tests one change for chance: the first month against the last,** where the KPI allows it. The AI may not call any other rise or fall real, or explain it.
- Months or groups with too few records aren't drawn, and the chart says so.
- **Not available:** charts of agents or teams, pie charts, scatter plots, and daily or weekly charts. By hour, only the five phone and chat measures above: [occupancy](Glossary#user-content-occupancy), [adherence](Glossary#user-content-adherence), [handle time](Glossary#user-content-aht) and satisfaction aren't recorded by hour. Forecasts are declined, and a line is never extended past its last month.
- Service level, speed of answer, abandon rate, contacts, handle time and digital share show at most 13 months at a time, because their data files are large.

## Decisions

| Decision | Why |
|---|---|
| **Dashboard tools, not free queries** | The chat and the dashboards can't disagree, because they run the same calculation |
| **A small server** | The API key can't be kept on a public web page |
| **Open to anyone, with a bot check** | Anyone can try it. Cloudflare's free bot check (Turnstile) and the limits keep the cost predictable. The access code still works, and the chat can be switched back to needing it without rebuilding |
| **Nothing about individual agents** | Nothing in this project ranks people; the [coaching dashboard](https://robbiegerber-nu.github.io/happenbankdemo/coaching.html) compares them fairly |
| **No forecasts** | The data shows what happened, not what will |
| **The page draws the charts, not the AI** | A chart can't show a number the dashboards don't have |
| **Persona profiles are definitions, not results** | "Preferred channel: email" says how a persona is defined. What its customers do comes from the contact data, and a profile can't explain why a result moved |
| **Combined figure first** | Some KPIs, such as abandon rate, cover two channels with one target. The chat gives the combined figure and its target, then each channel |

## Business language

Answers are written for a business reader, following the [Style Guide](Dashboard-Style-Guide): the answer first, no statistics terms, no shorthand.

| Not this | This |
|---|---|
| "beyond chance" | "too big to be everyday ups and downs" |
| "within chance" | "too small to tell apart from everyday ups and downs" |
| "−1.3 pts" | "−1.3 points" |
| "weeks 0–3 against baseline" | "the first 4 weeks after launch, compared with the 6 weeks before it was announced" |
| "contacts against expected" | "more contacts than expected" |

The test behind the plain words is unchanged: a change counts as real at 3 standard errors or more. The page hands the AI the plain wording, so the AI doesn't translate it itself.

## When it can't answer

A refusal should still help, so each one offers the closest thing the data has.

| Situation | What it does |
|---|---|
| **Unclear** | Asks one short question. "Service level" with no channel is not unclear: it answers for all four channels |
| **Not in the data** | Says so, and offers what is |
| **In the data, but not available to the chat** | Says it doesn't have it here, without claiming the data lacks it |
| **Too few records** | Gives the figure and its count, says it's too few to rely on, and offers a wider view |
| **A change too small to be sure of** | Says it's too small to tell apart from everyday ups and downs, so the data can't show a real change |
| **"Why?"** | Says what happened at the same time, not what caused it |
| **Forecasts and individual people** | Declines, and offers a trend or the coaching dashboard |
| **Attempts to change its rules** | Declines, and carries on with the topic |

## Checking the AI's numbers

Instructions alone aren't enough, so the page checks every answer before showing it. Each figure must appear in a dashboard result from the same conversation, or in the question. Small counts (12 or less), years and the phrase "13 months" (the chat's own limit) are not checked.

| Label | Meaning |
|---|---|
| **Dashboard figures** | Every checked figure was found in the results |
| **Dashboard figures from earlier** | The answer repeats figures from earlier in the conversation, with their source |
| **Persona profiles** | The answer gives persona definitions, not measured results |
| **No figures used** | No dashboard result was behind the answer |
| **Check the figures** | At least one figure wasn't found, and it's named |

The check shows that a number came from the dashboards. It can't show that the sentence around it is right. A trend puts more figures in the conversation, so a wrong figure is more likely to match one by accident.

## Privacy, safety and cost

- **Keys:** the API key, the access code and the bot check's secret key are stored as secrets on the server. They're not in the repository.
- **Limits on use:** 300 characters a question, 10 questions a conversation, 20 a day per visitor, 30 a day in total, and $50 a month.
- **Spending:** each call to the AI reserves its expected maximum before it runs and records the estimated cost after, with prices rounded up by a quarter. When the limit is reached, the prepared questions still work.
- **Conversations:** the working copy is deleted after 30 minutes without use. Questions and answers are also [kept for quality checks](#question-log). Anthropic, which runs Claude, has its own retention rules for the requests it receives.
- **Visitors:** counted by their internet address, turned into a code that changes every day; the address itself isn't kept. People sharing a network share a limit.
- **Bot check:** the first question in a visit runs Cloudflare's Turnstile check. Most people see nothing; some are asked to tick a box. Cloudflare receives information about the browser for that check, under its own privacy policy.
- **Origin:** the server only accepts browser requests from this site.
- **Text only:** the AI's answer is shown as text, so it can't add links or code to the page.

## Question log

Questions answered by the AI are logged, so answers can be checked later. Suggested questions aren't logged.

| | |
|---|---|
| **Kept** | The question and answer, what the AI requested, the results the page sent back, the label shown, the data date, versions, cost and time |
| **Not kept** | Names, internet addresses, access codes |
| **Where** | A private Cloudflare database, copied by a script to my own Postgres (schema `qa`). Reported answers also go to a private repository. None of them is public |
| **How long** | Up to 90 days. The cloud copy is deleted after 80, because its backups last another 7; the Postgres copy is cleared each time the script runs |
| **Notice** | Shown before the code is entered and beside the question box. The server only logs questions from a page that has the notice, so one opened earlier isn't logged |

Each logged answer shows a short reference, such as `3f59a73f`, to find it in the log. If logging fails, the answer still appears.

**Limit:** the results come from the visitor's browser, so the log shows what the AI was given. That's why it's [checked against the database](#checking-logged-answers).

## Checking logged answers

A script works out every logged figure again and compares. **The SQL comes from fixed templates, not from the AI,** which could repeat its own mistake. It reads the source tables, not the exports the dashboards and chat use.

| | |
|---|---|
| **Covered** | Single figures, comparisons, breakdowns and trends, for all 24 KPIs and every filter; product launches; satisfaction by outcome; persona profiles; phone and chat by hour of day |
| **Compared** | Values and how they're shown, record counts, "too few", targets, changes and chance readings, shares, the groups and their order, months, filters |
| **Not compared** | Events listed beside a result, such as the summer 2025 staffing gap, and fixed notes |
| **Result** | Match or mismatch for each question, what differs, and the SQL to run it yourself |

**How the checker was tested:** 580 results from the page's own code, across every KPI, filter, launch and hour-of-day measure, all matched the source tables. Then 5,333 results with one value changed were all caught. Earlier runs of that test missed 28 in all: wrong period labels, target labels and one definition. Checks for those were added.

**Limit:** a match means the figures are right for what the AI *asked for*. A person still judges whether it asked for the right thing and worded the answer fairly. The checker uses the dashboards' own rounding and target rules, so it wouldn't find a mistake in those.

## Reporting a problem

Every logged answer, including "can't answer" and failed ones, has a button to report a problem or ask for more information.

```mermaid
sequenceDiagram
    participant R as Reader
    participant A as Ask the data (page, server, log)
    participant D as Daily check (my computer)
    participant P as Private ticket
    participant H as Person handling it
    participant G as Public GitHub issue
    R->>A: Reason, comment, which earlier questions to show
    A-->>R: Report number, such as QA-0003
    D->>A: 9 a.m.: copies the log, checks every figure
    D->>P: Full ticket: conversation, comment, check, SQL
    H->>P: Comments "RESPOND no problem: ..."
    D->>G: Next run: the response, with what the reader agreed to show
    D->>P: Link to the response, and a rocket
    R->>G: Finds the response by its number
    H->>P: Comments "CLOSE: ..."
    D->>G: Next run: posts the note, closes both
```

The daily check runs on my computer at 9 a.m., or when it's next switched on. A response written in the private ticket goes out on the next run, so it should be written at least a day before it's due.

| Step | What happens |
|---|---|
| **Report** | The reader picks a reason and must add a comment. No name or email is asked for |
| **Ticket** | They get a number, such as QA-0001, and are told what happens next. One ticket per answer |
| **Full ticket** | Whoever handles it gets everything in a private repository: the reason, comment, the whole conversation up to the reported answer, result of each check, SQL, due date and a checklist. It's deleted after 90 days |
| **Response** | Whoever handles it writes the response as a comment on the private ticket, starting with a set word such as `RESPOND no problem:`. Within 5 business days, every report gets one, posted as a [GitHub issue](https://github.com/robbiegerber-nu/happenbankdemo/issues?q=label%3Achat-report). It has the ticket number, reason, the **questions and answers the reader agreed to show**, **comment**, response, KPI, months, filters and result of the check |

- **Kept** up to 90 days, like the log. A public response stays.
- **The form lists what will be public before it's sent:** the reported question, earlier ones in the conversation (each can be unticked), the chat's answers to them, and the comment. Earlier reports keep what they were promised.
- **Text that looks like it holds an email, phone, ID or account number is held** until a person decides. The check can't spot names. Anyone can ask for their words to be removed; copies elsewhere may remain.
- **Only marked comments become public,** and only from approved people. A response can't repeat words that are private or hidden.
- **Private means checked:** the script asks GitHub each time and sends nothing unless the repository is private.
- **Limits:** 10 reports a day per visitor and 30 in total. Each report needs a key that comes with the answer, so nobody can report one they never saw.
- **No replies by email:** readers look for their number on GitHub. Nothing is listed there until the review is finished.
- A daily script posts the responses, and tells me about new tickets, responses that are due and figures that differ. It has to be switched on.

## How it was tested

**The test questions were written before the real AI was connected:** 40 at first, and 5 harder ones after a three-question trial. The right answers were worked out by SQL directly from the database, separately from the dashboards.

| Kind | Questions |
|---|---|
| A figure | 31 |
| Should decline | 5 |
| Not in the data | 4 |
| Unclear | 3 |
| Too few records | 2 |

Each run asked the real AI all 45. My AI assistant checked the figures against those answers and read every answer for behavior and wording:

| Run | Passed | Main fixes after it |
|---|---|---|
| 1 | 40 of 45: one incomplete figure, four wording problems | Combined figure first for two-channel KPIs; stricter rules on chance, small groups and what may be offered |
| 2 | 43 of 45: every figure right | No ranking of teams; KPIs explained only by their definition |
| 3 | 45 of 45 | – |

I challenged one mark: in run 1, giving phone and chat abandon rates separately was counted as wrong. That was a fair answer to the question, so the rule became the combined figure first, then each channel.

The last run cost about 47 cents. The "Check the figures" warning never appeared in it.

**Charts were tested the same way.** I added 7 questions, with the plotted values worked out by SQL, and asked all 52:

| Run | Passed | Main fixes after it |
|---|---|---|
| 4 | 46 of 52: every figure right, six wording or behavior problems | No words such as "dip" or "link" for changes that weren't tested; no chart offers the data can't meet; "last month" is named |
| 5 | 52 of 52 | – |

My AI assistant marked both runs. Two of the six problems were on earlier questions and may not have come from the charts. **The questions were also used to improve the chat, so 52 of 52 doesn't predict how it will do on new ones.** Each question had its own conversation, so follow-up questions about a chart weren't part of the test.

**Six persona questions were added on November 25, 2026,** making 58: all personas, one persona, preferred against actual channel, and three where it shouldn't invent or explain.

| Run | Passed | Main fixes after it |
|---|---|---|
| 6 | 58 of 58 | – |

Run 6 was asked in two parts, because it reached its $1 spending limit after 54 questions. My AI assistant wrote the six new questions along with the fix, and marked the run. One passing answer was longer than it needed to be: asked for average income, it said it didn't have it, then listed all eight profiles.

**Three launch questions were added the same day,** making 61, after a reader's report showed that the chat couldn't give service level after a launch, though the dashboard could.

| Run | Passed | Main fixes after it |
|---|---|---|
| 7 | 55 of 61: every figure right, six wording or behavior problems | No overlap claimed unless the data lists one; no staffing split offered; "what happened after" a launch, never "affected"; a chart's values not repeated; times of day "not available here" |
| 8 | 61 of 61 | – |

**Charts became the default on December 2, 2026,** with three more questions, making 64: two that should get a chart without asking, and one that shouldn't.

| Run | Passed | Main fixes after it |
|---|---|---|
| 9 | 64 of 64 | – |

**Answers moved to business language on December 4, 2026,** with one more question, making 65: it asks whether a change is "statistically significant", and must be answered in plain words.

| Run | Passed | Main fixes after it |
|---|---|---|
| 10 | 65 of 65 | – |

The test page now flags words such as "chance", "pts" and "baseline" in any answer. None was flagged in run 10.

**Service level for all channels at once, also on December 4, 2026.** The question log showed two readers asking for service level over 2026 and being asked "which channel?" instead of getting an answer. The chat now answers for all four channels. One test question changed from "must ask which channel" to "must answer for all four", and one was added, making 66. Both passed with the real AI, along with one single-channel question to confirm nothing else moved. The full set of 66 was not rerun.

**Time of day, also on December 4, 2026.** Two logged questions about time of day had got no figures. A new tool reads the Service & Access dashboard's 15-minute data by hour. Four questions were added, making 70: three with answers from SQL on the 15-minute table, and one asking for occupancy by hour, which isn't recorded. Those four, and an older one that had asked for a pie chart by hour, passed with the real AI. The full set of 70 was not rerun.

**Fresher suggested questions, also on December 4, 2026.** Four suggested questions were added to show what the chat gained since they were first written: service level in every channel, the lowest hour for phone service level, when chat is best staffed, and which 2026 launch brought the most extra contacts. They use the same tools as the AI, so their figures are the ones already checked. Five of the nine suggested questions now draw a chart. The launch comparison's bar chart is built by the page from the five launch results, because the launch tool draws none; the AI's own launch answers still have no chart. I ran all four on the page; the accessibility scanner was not rerun.

| Other checks | Result |
|---|---|
| Dashboard tools against the SQL answers, including the charts' values, the persona profiles and three by hour of day | 48 of 48 |
| Server rules: codes, limits, spending, broken requests, the question log and reports | 78 of 78 |
| The same server on Cloudflare, with a pretend AI | 9 of 9 |
| Live server with the real AI | 5 questions, all right |
| Accessibility: contrast, names, keyboard, small screens, zoom | Passed after fixes, with checks written for this page |
| Accessibility: [axe-core](Glossary#user-content-axe-core) 4.14, with the suggested questions open | No violations after one fix shared by every page (the disclaimer is now a named region) |
| The same, with the two chart questions open, light and dark, desktop and phone | No violations |
| The same, with a persona answer and the report form open, desktop in light and phone in dark | No violations; some text contrast was left undecided |
| [Screen reader](Glossary#user-content-screen-reader) on the charts | Not yet done |
| Screen reader (Narrator), suggested questions | All five steps worked |
| Screen reader (Narrator), code form and one live answer, on the published page | Worked |

## What went wrong

| Problem | Fix |
|---|---|
| It said a change [within chance](Glossary#user-content-within-chance) was "not a real change" | Now: "can't be told apart from no change". The data can't show that nothing happened |
| It said the data had no persona descriptions, when the database did | The chat had only been given the names. It now has the profiles, and may say something isn't in the data only when it's on the list of known gaps |
| It offered breakdowns that don't exist | It may only offer what a tool has listed |
| A repeated figure was labelled "No figures used" | The label and source now carry over |
| The answer area started hidden, so a screen reader could miss the first answer | It's always present |
| On small or zoomed screens the question box covered the focused item | Space is kept clear, and on short screens the box scrolls with the page |
| **A chart test disagreed with the dashboards.** February 2026 satisfaction was 78.1% in my SQL and 78.2% in the chart | The test was wrong: it used the month of the contact, and the dashboards use the month of the survey |
| The chat offered to show a trend, but had no way to | The trend chart |
| **A test answer disagreed with this wiki.** The chat said 40.6% for August 2025; [page 1](1a-Building-the-Dataset) said 34% | The chat was right. Page 1 held a figure from an early build, and checking it led to corrections on two pages |

## What it can't do

- **It only answers what the tools cover.** It can't run new analysis on the raw data.
- **Time of day is phone and chat only, at most 3 months at a time.** Single days and weeks stay on the dashboards.
- **It can still word something badly.** Follow the source link before relying on an answer.
- **The figures are worked out in the visitor's browser.** Anyone could alter what they see, but only in their own conversation.

**Next:** see [Planned development: Beast mode](#planned-development-beast-mode).

## Planned development: Beast mode

**Status: planned, not started.** I reviewed this plan on December 4, 2026 and put it aside for now because of the time it needs: about 20–30 hours.

**What it is.** Today the chat can only use the dashboards' calculations. In Beast mode it could write its own queries over the underlying records, to answer questions the dashboards don't cover, such as "Do customers who used the phone menu first rate us lower?"

**How it would work**

1. A copy of the data sits on the site in a compact format (Parquet), with identities removed.
2. A small database engine (DuckDB) runs in the visitor's browser when a question needs it.
3. The AI writes a query, the browser runs it, and the AI explains the result in business language.
4. Dashboard answers still come first. The chat explores only when its trusted tools can't answer.

This needs no new hosting account and adds no database cost.

**Steps, sessions and time.** A session is one sitting of about 2–4 hours, including reviews and test runs.

| Step | What it delivers | Sessions | Working time | My review time within it |
|---|---|---|---|---|
| **0. Proof of concept** | The real file sizes and load times on a computer and a phone; a go or no-go | ½–1 | 1–3 hours | About 15 minutes |
| **1. Data copy** | De-identified tables, a plain-words data guide for the AI, built-in KPI definitions, and a check that they match the dashboards | 1–2 | 3–6 hours | About 30 minutes |
| **2. Query tool** | The engine in the page, the new tool, limits on queries, and logging | 2 | 5–8 hours | About 30 minutes |
| **3. AI rules and testing** | About 35 new test questions with known answers, including trick ones, and two or three AI test runs | 2–3 | 6–10 hours | About 1–2 hours |
| **4. Presentation and QA** | The label, "How this was worked out", charts of results, the checker, reports, accessibility, wiki and log | 1–2 | 3–6 hours | About 1 hour |
| **Total** | | **7–10** | **About 20–30 hours** | **About 3–4 hours** |

On the calendar that is about 2 weeks working most days, or 3–4 weeks at a few sittings a week. The estimate is rough: it's based on how long the question log, the checker and the reports each took.

**The main risk** is that an AI writing its own queries can produce a number that looks right and isn't. The planned safeguards:

| Safeguard | What it does |
|---|---|
| **"Exploratory" label** | These answers are marked differently from "Dashboard figures" |
| **Shared definitions** | Service level, satisfaction and the other KPIs are built in, so the AI can't redefine them |
| **Show the working** | Each answer has a "How this was worked out" section with the query |
| **Read-only, with limits** | Queries can only read, and are capped in time and size |
| **[Low volume](Glossary#user-content-low-volume) rule** | Small groups are held back by the page, not left to the AI |
| **No individuals** | No customer or agent IDs or names; agents only as teams |
| **Checked afterward** | The [checker](#checking-logged-answers) reruns each logged query against Postgres |
| **Same language rules** | Business words; "goes together with", never "caused" |

**What is still unknown**

- **Size.** The database is about 4 GB. Trimmed and compressed, I expect roughly 50–150 MB, split by month and read in pieces. Step 0 measures it. If it's too heavy for a browser, the plan changes to a slimmer copy or a hosted database, which adds time.
- **Phones may struggle.** If so, the chat would say so and keep answering from the dashboards.
- **Step 3 is the least certain.** Open-ended answers usually need more rounds of fixes than fixed tools did.
- **Cost.** Exploratory answers take more AI work, perhaps 2–4 times the 5 cents of today's answers, so the $50 monthly limit could be reached. The three test runs would cost roughly $3–5 each.

**Limits it would still have:** it finds associations, not causes; "all the data" means all the records, not identities or free-text comments; and a wrong query can't be fully prevented, only labelled, shown and checked afterward.

## The code

| Part | Where |
|---|---|
| Page | [`docs/chat.html`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/docs/chat.html) |
| Tools | [`docs/assets/chat-tools.js`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/docs/assets/chat-tools.js) |
| Charts | [`docs/assets/chat-charts.js`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/docs/assets/chat-charts.js) |
| Question log copy and checks | [`chat/qa`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/chat/qa) |
| Server | [`chat/server`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/chat/server) |
| Questions and tests | [`chat/tests`](https://github.com/robbiegerber-nu/happenbankdemo/tree/main/chat/tests) |

---
← [3b — Iteration Log](3b-Iteration-Log) · [Home](Home) · **Next:** [4a — AI-Assisted Development](4a-AI-Assisted-Development) →
