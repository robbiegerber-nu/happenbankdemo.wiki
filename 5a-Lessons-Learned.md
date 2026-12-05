# 5a — Lessons Learned & Next Steps

[Home](Home) › 5 — Wrap-up › **5a — Lessons Learned & Next Steps**

**On this page:** [Where it ended up](#where-it-ended-up) · [What worked](#what-worked) · [What I'd do differently](#what-id-do-differently) · [What it can't do yet](#what-it-cant-do-yet) · [What could come next](#what-could-come-next)

What worked, what I'd do differently, what the project can't do yet, and what could come next. Each lesson points to where it came from.

## Where it ended up

| | |
|---|---|
| **Data** | 34 months plus 15 daily loads: nearly 6 million contacts, with agents, schedules, surveys, complaints, customers and product launches, all simulated |
| **Data quality** | 101 checks, 15 daily loads with planted problems, 9 alerts raised and closed ([pipeline](2b-Data-Quality-Pipeline)) |
| **Dashboards** | 12 live: 10 operational dashboards, Forecasting & Staffing and Data Quality ([design](3a-Dashboard-Design)) |
| **AI chat** | [Ask the data](https://robbiegerber-nu.github.io/happenbankdemo/chat.html): suggested questions, or your own ([how it works](3c-AI-Chat)) |
| **Documentation** | This wiki, written alongside the work rather than at the end |

## What worked

| Lesson | Where it came from |
|---|---|
| **Write the questions before the data.** Every dashboard traces back to one | [Goals & business questions](0a-Goals-and-Business-Questions) |
| **Agree the design rules once.** Later dashboards reused the header, formats, status rules and KPI list instead of deciding them again | [Style guide](Dashboard-Style-Guide) |
| **Store totals, work out ratios last.** Any mix of filters gives the right answer | [Dashboard design](3a-Dashboard-Design) |
| **Make a warning mean something new.** Five checks warned on every run until the rules were reviewed | [Iteration log, v3.2](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-2) |
| **Rehearse on a copy.** Rule changes and daily loads were tested without touching live data or raising real alerts | [Pipeline](2b-Data-Quality-Pipeline) |
| **Keep bad data off the dashboards.** After a failed load they keep their last good data and say so | [Pipeline](2b-Data-Quality-Pipeline) |
| **Turn a fix into a rule.** If a problem could happen again, the fix becomes a rule or a check | [Iteration log](3b-Iteration-Log#user-content-rules) |
| **Say what isn't known.** "Within chance", "too few" and "the data doesn't record this" are results too | [Dashboard design](3a-Dashboard-Design) |

## What I'd do differently

1. **Set realistic ranges before generating data.** [Adherence](Glossary#user-content-adherence), [NPS](Glossary#user-content-nps) and [service level](Glossary#user-content-service-level) had to be recalibrated after the first build.
2. **Build one month first.** A small sample shows the shape of the data in minutes, not hours.
3. **Check summary tables against their source from the start.** The [scheduled staff error](2a-Data-Discovery#user-content-r02) sat in a summary table while every check passed, because nothing compared it with the schedules.
4. **Define shared events once.** The summer 2025 staffing gap was defined in two places, with two names and two sets of dates.
5. **Write the style guide before the first dashboard.** Data Quality came first and had to be restyled.
6. **Test accessibility with real tools early.** Keyboard, contrast and color-blindness checks were done; an automated checker was left until after the build, and found four kinds of problem. A screen-reader test of the dashboards is still to come.
7. **Record history in the data.** Agents and customers carry only their current team, [persona](Glossary#user-content-persona) and enrollment, which limits looking back.

## What it can't do yet

- **Accessibility isn't fully tested.** The 11 dashboards live in November 2026 and the chat page have been through an automated checker ([axe-core](Glossary#user-content-axe-core)), which finds only some kinds of problem. Forecasting & Staffing, added later, hasn't been checked yet. The chat page has been checked with one [screen reader](Glossary#user-content-screen-reader) (Narrator); the dashboards have not.
- **Nothing runs on a schedule.** Daily loads are started by hand and published after review, on purpose for a demo.
- **November 2026 is a replay** of October, so anything that should fade over time can't be read from it.
- **Some detail isn't in the data:** where in the phone menu a customer gave up, and earlier teams, personas and enrollment.
- **It's simulated.** The patterns were partly built in, so the findings show what the dashboards can detect, not how a real bank performs.

## What could come next

| Next step | Why |
|---|---|
| **Accessibility tests** | Finish the [WCAG](Glossary#user-content-wcag) 2.2 AA work with a screen-reader test of the dashboards |
| **A wider chat** | A searchable copy of the data in the browser, for questions the dashboards don't cover, labelled "Exploratory" ([3c](3c-AI-Chat)) |
| **Scheduled loads with automatic publishing** | Only after a clean run, with a person notified of every failure |
| **Real-time views** | Supervisors need today by the hour; these dashboards refresh once a day |
| **History for agents and customers** | Show teams, personas and enrollment as they were at the time |
| **User testing** | Watch people in each audience try to answer their own question |

---
← [4a — AI-Assisted Development](4a-AI-Assisted-Development) · [Home](Home)
