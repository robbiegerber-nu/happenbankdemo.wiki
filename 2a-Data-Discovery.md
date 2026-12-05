# 2a — Data Discovery

[Home](Home) › 2 — Data quality › **2a — Data Discovery**

**On this page:** [Approach: wide to narrow, then automate](#approach-wide-to-narrow-then-automate) · [What profiling showed](#what-profiling-showed) · [Findings and fixes, run by run](#findings-and-fixes-run-by-run) · [Where it stands now](#where-it-stands-now) · [How to run it](#how-to-run-it) · [Lessons learned](#lessons-learned)

**Goal:** understand every table, and decide whether the data can be trusted, *before* building any business dashboard. A dashboard built on bad data is worse than no dashboard.

> **Live result:** the [Data Quality Dashboard](https://robbiegerber-nu.github.io/happenbankdemo/quality.html) shows the outcome of every discovery run.

## Approach: wide to narrow, then automate

I didn't want a pile of one-off queries. I wanted a **repeatable toolkit** that could run against any table, keep its results, and feed a dashboard:

1. **Inventory:** every table's rows, size, keys and date coverage.
2. **Profile every column:** [NULL](Glossary#user-content-null) %, distinct values, min/max, percentiles, zeros, negatives, empty strings, top values.
3. **Run rules:** business and integrity checks, each tagged with a data quality dimension, a severity and pass/warn/fail thresholds.
4. **Watch volume over time:** daily record counts compared with the same weekday over the previous four weeks, with outlier days flagged.
5. **Score it:** a severity-weighted [health score](Glossary#user-content-health-score) per table × dimension, overall, and **per run**, so improvements are measurable.

### The six data quality dimensions

| Dimension | Question | Example rule |
|---|---|---|
| **Completeness** | Is anything missing? | Answered contacts must have an agent; no open days without contacts |
| **Uniqueness** | Are there duplicates? | Primary keys unique; at most one survey per contact |
| **Validity** | Are values allowed and sensible? | Timestamps in order; [CSAT](Glossary#user-content-csat) 1–5; contacts only offered in opening hours |
| **Consistency** | Do tables agree? | 15-minute summary totals = contact detail; agents never overlap contacts |
| **Volume** | Is the amount of data normal? | Days with volume more than 35% from the recent same-weekday median |
| **Timeliness** | Is it current? | Latest record vs. the end of the reporting period |

### Rules are data, not code
Every rule is one row in `discovery.dq_rule`: a SQL measure that returns one number, thresholds, a severity and a plain-English description. For example:

| rule_id | table | dimension | rule | measure | warn above | fail above | severity |
|---|---|---|---|---|---|---|---|
| CMP-007 | customer | Completeness | Income band captured | % of customers with no income band | 3% | 5% | Medium |

Adding a check means adding a row. The dashboard shows each rule's description and "expected" note automatically. **101 rules** are in place today.

### The toolkit
| File | Purpose |
|---|---|
| [`D00_setup.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/discovery/D00_setup.sql) | `discovery` schema: runs, catalog, column profile, distributions, rules, results, daily volume, scorecard |
| [`D01_functions.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/discovery/D01_functions.sql) | The engine: `build_catalog`, `profile_table`, `build_daily_volume`, `run_checks`, `build_scorecard` |
| [`D02_rules.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/discovery/D02_rules.sql) | All rules, with descriptions and thresholds |
| [`D07_refinements.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/discovery/D07_refinements.sql) | Rules refined after the daily loads (explained findings, latest-day checks) and the newest rules, CMP-019 and CON-018 |
| [`run_discovery.ps1`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/discovery/run_discovery.ps1) | Runs everything as a new numbered run (about 6 minutes), then exports [JSON](Glossary#user-content-json) for the dashboard |

## What profiling showed

[Profiling](Glossary#user-content-profiling) 255 columns across 24 tables and about 19 million rows took about 4 minutes. Highlights:

- **212 of 255 columns have no NULLs.** The other 43 are mostly NULL **by design**, which is why the [Data Dictionary](Data-Dictionary#nulls-what-they-mean) documents what each NULL means:
  - `answered_ts`, `agent_id` and [wrap-up](Glossary#user-content-wrap-up) are empty for the 4.5% of contacts that were abandoned.
  - `customer_id` is empty for 6.4% of contacts: anonymous callers.
  - `closed_ts` is empty for the 0.7% of complaints still open.
- **Genuinely missing:** `income_band` (1.9%) and `gender` (2.0%). Dashboards should show these as "Unknown" rather than silently dropping customers.
- **Percentiles warn you to segment.** Across all channels, queue wait has a median of 15 seconds but a 99th percentile of 17.5 hours, because email waits are measured in hours. Any service-level visual must be split by channel.
- **Customer segments:** Mass 73%, Mass Affluent 15%, Small Business 8%, Private 3%.
- **Two columns that should vary didn't.** See finding 4. Profiling caught a defect that none of the row-level rules did.

## Findings and fixes, run by run

| Run | Health | Fail | What happened |
|---|---|---|---|
| 1 | 96.8 | 2 | Baseline. 6,039 phone/chat contacts offered before opening; a noisy agent-activity volume rule |
| 2 | 97.2 | 1 | Pre-opening contacts removed and fixed at source; two rules refined. The refined rule caught the mirror case: 8 contacts offered just after closing |
| 3 | 98.4 | 0 | After-closing contacts fixed. **But** profiling showed `customer_product.close_date` 100% empty and `status` constant |
| 4 | 95.3 | 3 | New profile-driven rules added: score drops because they correctly fail on the existing data |
| 5 | 98.4 | 0 | Product holdings regenerated with the fix: all three new rules pass, 94 of 99 checks pass, and the 5 remaining warnings are explained |

### Finding 1: contacts offered while the phones were closed
- **Detected by:** VAL-005, 5,519 contacts answered outside opening hours.
- **Investigation:** 99.7% were answered in the 2½ minutes *before* opening, with a one-second wait. Agents who logged in early were being given calls the bank couldn't have received yet. Abandoned calls were then generated in the same pre-opening window, so 6,039 contacts were affected in total (0.10%).
- **Fixed in two places:**
  - **At the source:** [`05_demand.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/05_demand.sql) clips agents' available time to opening hours, so a rebuild doesn't recreate the problem.
  - **In the data:** [`R01_remove_out_of_hours_contacts.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/remediation/R01_remove_out_of_hours_contacts.sql) is a documented, re-runnable script. It removed the contacts and their dependent [IVR](Glossary#user-content-ivr), survey and complaint rows, then the summaries were rebuilt.
- **The rule itself was refined.** The real business rule is "customers can only *join the queue* during opening hours", so VAL-005 now checks `offered_ts`. A new rule, VAL-023, allows calls already waiting at closing to be answered, but within 15 minutes.
- **Run 2's refined rule found the mirror case:** 8 contacts offered just after closing to agents who logged out late. They were fixed the same way.

### Finding 2: a rule that measured the wrong thing
VOL-013 counted agent **state records** per day and flagged 58 "unusual" days. Investigation showed the swings came from coaching days, launch training and break patterns, not from missing data. I changed it to count **agents logged in per day**. That flags 6 days, all in early September 2025, when the post-freeze hiring classes finished training and headcount genuinely jumped 35–47%. A good rule flags real events; this one now does.

### Finding 3: a check that took 2½ hours
The rule "contacts happen only while the agent is logged in" ran for 2½ hours before I stopped it. The lookup didn't limit itself to the contact's day, so each of 4.6 million contacts scanned the agent's whole 34-month history. Adding the date condition brought **all 96 rules down to about 60 seconds**. Lesson: on large tables, always check that a correlated lookup can use an index.

### Finding 4: profiling caught what the rules couldn't
The run 3 profile showed `customer_product.close_date` **100% empty** and `status` with **one value**. No customer had ever closed a product, so the fee-change story I'd built into the data was missing. Digging further:
- every customer of a [persona](Glossary#user-content-persona) held the identical product set (for example, 100% of Established Professionals had High-Yield Savings);
- P2P Payments accounts opened on only 4 distinct days.

**Root cause:** the generator drew its random numbers in a SQL subquery that didn't reference the row it was joined to. PostgreSQL evaluates that once and reuses the same "random" values for every row.

**Response:**
1. **Made the lesson permanent.** Added three profile-driven rules:
   - CMP-018, no unexpectedly empty columns
   - VAL-024, no unexpectedly constant columns
   - VAL-025, launch-product openings spread over time
2. **Proved the rules work.** Run 4 failed on the existing data: 95.3, the score *went down* because the rules are stricter.
3. **Fixed the generator and regenerated product holdings** with [`07b_customer_products.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/07b_customer_products.sql). The result is realistic:
   - about 7 products per customer (down from 11.3)
   - 217K closures and 77K dormant accounts
   - High-Yield Savings held by 40% of Affluent Investors but 3% of Credit Builders
   - fee-change closures jump from about 450 a month to 9,085 in March 2025

**Known limitation:** the same pattern affected one step of the agent [adherence](Glossary#user-content-adherence) simulation (`06c_adherence_refine.sql`). It's fixed for future rebuilds, but the current activity data can't be regenerated in place without rebuilding the workforce data. Adherence results remain realistic (typical agents around 92–93%), just less varied than they will be after a rebuild.

### Finding 5: an insight, not a defect
The two-day online banking outage (7–8 April 2026) is **not** flagged as a volume outlier: contacts rose only 31%. But on the first day, phone [service level](Glossary#user-content-service-level) fell to **32%** and abandoned contacts were about six times the usual number for those weekdays in the two weeks before; on the second day, phone service level was 73%. In a capacity-limited contact center, [incidents](Glossary#user-content-incident) show up in waiting and abandonment, not in handled volume. That shapes the business dashboard: alert on service level and [abandon rate](Glossary#user-content-abandon), not volume alone.

### Collateral damage, and what I changed
Re-running the summary script on its own failed partway through, *after* it had already cleared the agent-day table, so the sampled quality scores were lost. I rebuilt them from each agent's actual first-contact-resolution rate, the same underlying skill that drove them originally. Then I made the script fully self-contained, and it now **preserves existing quality scores** on any re-run.

## Where it stands now

**Run 5: 98.4 / 100, 0 failures.** The remaining warnings are all reviewed and explained:

| Warning | Explanation |
|---|---|
| 4 unusual contact-volume days | Post-Labor Day surges (+38–40%) and two Christmas Eves (−47%) |
| 2 unusual IVR days | Follow contact volume on the same days |
| 6 unusual agents-logged-in days | September 2025 hiring surge after the freeze |
| 23 unusual complaint days | Small daily counts swing more; fee change and re-platform raise complaints |
| 1 duplicate contact event | Same customer, channel and second on two contacts: coincidental, kept as a watch item |

*This is how run 5 stood. Since v3.2, explained and reviewed findings no longer warn ([details](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-2)).*

<a name="r02"></a>

### Found later: scheduled staff counted in the wrong 15 minutes
- **Detected by:** building the Workforce Management dashboard, which takes staffing from the schedule to the minute. No check compared `interval_volume.scheduled_fte` with the schedule.
- **Cause:** shifts were cut into 15-minute pieces from the shift's own start, not the quarter hour. A 15:05–15:20 piece counted whole at 15:00. Daily totals were right; single phone slots were off by 1.5 [FTE](Glossary#user-content-fte) on average and 16.3 at most.
- **Fixed in three places:** at the source in [`08_aggregates.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/08_aggregates.sql); in the data by [`R02_align_scheduled_fte.sql`](https://github.com/robbiegerber-nu/happenbankdemo/blob/main/sql/remediation/R02_align_scheduled_fte.sql), which corrected 389,010 of 846,070 rows and kept the old values; and in the November feed files, so reloading keeps the fix. A full rebuild on a copy matched within 0.02 FTE.
- **New rule CON-018** fails on any slot more than 0.1 FTE from the schedule. Run 22 passed all 101 checks and scored 100.

All 24 original validation checks in `sql/99_validate.sql` still pass.

## How to run it
```powershell
powershell -File sql\discovery\run_discovery.ps1 -Notes "why this run"
```
Every run is kept. The dashboard data is refreshed automatically: the latest run in `docs/data/`, and every run in its own folder `docs/data/runs/<run>/`, which is what the dashboard's run picker reads. Re-export without re-running checks with `-ExportOnly`; add `-AllRuns` to rewrite every earlier run's folder too.

## Lessons learned
- **Profile before you trust rules.** Rules only check what you thought of; profiling shows what you didn't.
- **Fix the source *and* the data**, keep the [remediation](Glossary#user-content-remediation) script, and re-run to prove the fix.
- **Tune rules like code.** A rule that cries wolf (58 false alarms) gets ignored.
- **Watch performance on large tables.** One missing date condition turned 60 seconds into 2½ hours.
- **Make scripts safe to re-run on their own**, and never clear a table before the work that rebuilds it can succeed.

---
← [1a — Building the Dataset](1a-Building-the-Dataset) · [Home](Home) · **Next:** [2b — Data Quality Pipeline](2b-Data-Quality-Pipeline) →
