# 0a — Goals & Business Questions

[Home](Home) › 0 — Plan › **0a — Goals & Business Questions**

**On this page:** [Audiences](#audiences) · [The business questions](#the-business-questions) · [KPIs and targets](#kpis-and-targets) · [What "good" looks like for the dashboard](#what-good-looks-like-for-the-dashboard)

Before touching any data, I wrote down **who** the dashboard is for and **what questions** it has to answer. Every table, chart and filter later in the project traces back to this page. If a chart doesn't help answer one of these questions, it doesn't belong on the dashboard.

## Audiences

| Audience | What they need | How often they look |
|---|---|---|
| **Executives** (Head of Customer Service, COO) | Are we serving customers well? Is it getting better or worse? What is driving it? | Weekly / monthly |
| **Contact center operations managers & supervisors** | Which queues, teams and agents need attention today and this week? | Daily |
| **Workforce management ([WFM](Glossary#user-content-wfm))** | Did we forecast and staff correctly? Are agents following their schedules? | Intraday / daily |
| **Product & marketing teams** | What does a launch do to customer contact volume and experience? | Around each launch |

## The business questions

**Service and access**
1. Are we meeting our **[service level](Glossary#user-content-service-level)** targets on each channel (phone, chat, email), and where and when are we missing?
2. How long do customers **wait**, how many **give up** (abandon), and when are the worst intervals of the day and week?

**Efficiency and quality**

3. How long do contacts take (**[handle time](Glossary#user-content-aht)**), how much of that is **[wrap-up](Glossary#user-content-wrap-up)** after the customer leaves, and how does it vary by contact reason, channel and agent tenure?
4. Are we **resolving issues on the first contact**, and what drives repeat contacts?

**Workforce**

5. Are agents **following their schedules** ([adherence](Glossary#user-content-adherence)), and is non-adherence hurting service level?
6. Did we have the **right number of people** at the right time (forecast vs. actual, scheduled vs. required staff)? What did the summer 2025 staffing gap cost us?
7. Which **agents and teams** need coaching, and on what: schedule, handle time, resolution or customer satisfaction?

**Customers and products**

8. What happens to contact volume, handle time and satisfaction when we **launch a product** or change pricing, and how long does the effect last?
9. Which **customer [personas](Glossary#user-content-persona) and demographics** contact us most, through which channels, and which have the worst experience?
10. Is **self-service** ([IVR containment](Glossary#user-content-containment), digital channels) absorbing demand over time?

## KPIs and targets

| KPI | Definition | Target used in this demo |
|---|---|---|
| **Service level** | % of contacts answered within the threshold (excluding abandons under 5 seconds) | Phone 80% in 30 s (Fraud 80% in 20 s) · Chat 85% in 60 s · Email & secure message 90% in 24 h · Callback 80% in 2 h |
| **[Average speed of answer](Glossary#user-content-asa) (ASA)** | Average queue wait of answered contacts | Phone ≤ 30 s · Chat ≤ 60 s |
| **[Abandon rate](Glossary#user-content-abandon)** | Abandoned ÷ offered (phone and chat) | ≤ 5% |
| **Average handle time (AHT)** | Talk + hold + wrap-up | Trend and compare; no fixed target (it varies by reason) |
| **Average wrap-up time** | Agent work after the customer disconnects | Trend and compare |
| **[First contact resolution](Glossary#user-content-fcr) (FCR)** | Resolved on the first contact ÷ answered | ≥ 75% |
| **Schedule adherence** | Minutes in the scheduled activity ÷ scheduled minutes | ≥ 90% |
| **[Occupancy](Glossary#user-content-occupancy)** | Time handling contacts ÷ time available | 75–85% (above 85% risks burnout) |
| **[CSAT](Glossary#user-content-csat)** | % of surveys scoring 4 or 5 out of 5 | ≥ 80% |
| **[NPS](Glossary#user-content-nps)** | % promoters (9–10) − % detractors (0–6) | ≥ +30 |
| **[IVR](Glossary#user-content-ivr) containment** | Calls fully handled by self-service ÷ all IVR calls | Rising over time |

> These targets are common industry benchmarks chosen for the demo, not Happen Bank's actual targets.

## What "good" looks like for the dashboard
- **Answers the questions above** in as few clicks as possible: summary first, detail on demand.
- **Shows every KPI against its target**, so a reader instantly knows whether a number is good or bad.
- **Explains movement**, not just shows it: product launches, the staffing gap and the outage are annotated on the timeline.
- **Trustworthy**: definitions are one click away, ratios are calculated correctly (from totals, never by averaging percentages), and the data source and refresh date are visible.
- **Accessible and readable on a phone.**
- **Lets users ask their own questions** through a built-in AI assistant when a chart doesn't answer them ([3c — AI Chat](3c-AI-Chat)).

---
[Home](Home) · **Next:** [1a — Building the Dataset](1a-Building-the-Dataset) →
