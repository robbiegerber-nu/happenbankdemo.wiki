# 4a — AI-Assisted Development: How I Worked

[Home](Home) › 4 — How I worked › **4a — AI-Assisted Development**

**On this page:** [Who did what](#who-did-what) · [How I prompted](#how-i-prompted) · [How I reviewed](#how-i-reviewed) · [How the output was verified](#how-the-output-was-verified) · [What the assistant got wrong](#what-the-assistant-got-wrong) · [Guardrails](#guardrails) · [What I'd tell someone starting](#what-id-tell-someone-starting)

I built this project with **Claude**, an AI assistant, working on my own computer with access to my local PostgreSQL server and this repository. The assistant wrote the code, the SQL and first drafts of these pages. I set the goals, made the decisions, challenged the results and approved what was published. This page shows how that worked, with real examples, including what went wrong.

## Who did what

| Step | Me | The AI assistant |
|---|---|---|
| **Goal** | Said what I wanted and who it was for | Asked questions, recommended options |
| **Plan** | Read it, changed it, approved it | Wrote the plan or spec before any code |
| **Build** | Answered questions as they came up | Wrote the SQL, scripts, pages and tests |
| **Check** | Looked at the result as a business user would | Compared numbers with direct queries, tested filters, phones, dark mode and keyboard |
| **Publish** | Said yes, or not yet | Stopped and waited; then published and checked the live page |

## How I prompted

**1. Ask for a recommendation before any work.** Most pieces started with a question, not an order.
> "Tell me what you think before executing."

Asking for the data discovery plan this way let me add to it before anything ran.

**2. Ask to see the prompt or the plan.** For the dataset, I asked for a full prompt I could review. Reading it, I extended the period and added agent names, queue waits, [adherence](Glossary#user-content-adherence) and [wrap-up](Glossary#user-content-wrap-up) time, all before a row was generated ([the story](1a-Building-the-Dataset)).

**3. Say what not to change.** A small request can grow into a redesign.
> "Don't make any other changes."

**4. Check we mean the same thing.** For a fiddly change I asked for the interpretation first.
> "Let me know how you interpret this before you execute."

**5. Ask for plain language.** The tooltips came from asking for explanations that regular business users would understand, with a worked example where I couldn't follow the calculation myself.

**6. One decision at a time.** When the dashboard style questions arrived as one long list, I asked to take them one by one, starting with brand and color ([the result](Dashboard-Style-Guide)).

## How I reviewed

The most useful reviews weren't about code. They were questions a business user would ask:

| What I asked | What it led to |
|---|---|
| "How is this calculated?" (the [health score](Glossary#user-content-health-score)) | Plain-language explanations on every score, warning and failure |
| "What specifically changed from the previous run?" | The "what changed" panel shows the records affected, before and after (v2.4) |
| "Why are these rules warnings every day? That seems unhelpful." | A review of all 99 checks; 31 were refined, so a clean day now scores 100 (v3.2) |
| Fifteen days of test files instead of five | [Incidents](Glossary#user-content-incident) that open, stay open, get partly fixed and close, not just single failures (v3.1) |
| Are you storing enough to explain what went wrong and how it was fixed? | Every incident stores its cause, its fix and the file that fixed it |
| Why are runs 1 to 5 all dated the same day? | Every run is labelled by the date its data runs through |

I also said no. One change to the Iteration Log added too much white space, so I had it scrapped.

## How the output was verified

Running without errors isn't the same as being right. These are the checks that caught real problems:

| Check | What it caught |
|---|---|
| **Compare with how real contact centers behave** | The first dataset had adherence near 98% for everyone and [NPS](Glossary#user-content-nps) near −5. Both were recalibrated |
| **[Reconcile](Glossary#user-content-reconcile) totals** | Interval totals were off by one contact: a callback requested while the center was closed |
| **Profile the data, not just the rules** | A close-date field that was always empty, which no rule had caught |
| **Rehearse on a copy of the database** | Three issues and a slow query in the refined checks, before any real alert was raised |
| **Compare with a second source** | Scheduled staff counted in the wrong 15 minutes, up to 16.3 people off in one slot, while all 100 checks passed ([the fix](2a-Data-Discovery#user-content-r02)) |
| **Compare dashboards with each other** | One staffing event shown with two names and two date ranges |
| **Check the live page after publishing** | Confirms the published files are the ones that were tested |

The staffing error is the one I'd point to. It was an AI-written script, it passed every AI-written check, and the daily totals were right. It was found only because a new dashboard worked the same number out a different way. Now there's a check for it.

## What the assistant got wrong

| What happened | What caught it | What changed |
|---|---|---|
| Plausible but unrealistic data on the first build | Comparing with industry benchmarks | Realism checks before building on data |
| Alert titles named a symptom, not the cause | A dry run with alerts off | Problems are grouped by cause; the headline names the bad data |
| A chart's meaning relied on color alone | An accessibility review | Shapes, words and hatching beside every color |
| A long list of questions all at once | Me | One question at a time |
| The first draft of the [dashboard design page](3a-Dashboard-Design) gave me credit for ranking the dashboards | The assistant listed the claims about me; I asked for more context before confirming | The page says the assistant recommended and I decided |

## Guardrails

- **Nothing was published without my yes.** Each dashboard, fix and wiki page was shown or described to me first.
- **Nothing was deleted without being asked.** The rehearsal database was removed only after I was told exactly what would go and that it couldn't be undone. When two more temporary folders turned up, I was asked again.
- **What wasn't tested is said.** Every report lists what was checked and what wasn't. A screen-reader test of the dashboards is still on that list.
- **All data is [synthetic](Glossary#user-content-synthetic),** and every dashboard says so.
- **No logo or brand assets** were used without permission.
- **AI help is credited.** Commit messages credit the assistant from v3.2 of the Data Quality Dashboard on; earlier ones don't.

## What I'd tell someone starting

1. **Ask for the plan first.** It's cheaper to fix a sentence than a database.
2. **Decide what "right" looks like before you build:** targets, realistic ranges, who it's for.
3. **Ask the questions your users will ask.** They find more than reading the code does.
4. **Get the same number two ways.** Checks written with the code share its blind spots.
5. **Keep the decisions yours.** The assistant is quick to recommend; someone still has to own the answer.

---
← [3c — AI Chat in the Dashboard](3c-AI-Chat) · [Home](Home) · **Next:** [5a — Lessons Learned & Next Steps](5a-Lessons-Learned) →
