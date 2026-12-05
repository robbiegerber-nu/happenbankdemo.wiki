# 2b — Data Quality Pipeline

[Home](Home) › 2 — Data quality › **2b — Data Quality Pipeline**

**On this page:** [The questions every run must be able to answer](#the-questions-every-run-must-be-able-to-answer) · [Workflow](#workflow) · [How to run it](#how-to-run-it) · [Entity relationship diagram: the `discovery` schema](#entity-relationship-diagram-the-discovery-schema) · [Day by day: what happened](#day-by-day-what-happened) · [Since the daily loads](#since-the-daily-loads)

How a day of data arrives, gets checked, and how every problem is **explained, tracked and closed**, so anyone can answer *"what went wrong, which records, why, and how was it fixed?"* without asking the data team.

> **Status:** built and run for 15 daily loads, 1–15 November 2026 (**v3.1**). Each day's feed had a chance to go wrong; the [results](#day-by-day-what-happened) show every problem being caught, alerted and fixed. Tables and columns marked *v3.1* were added for daily loads.

## The questions every run must be able to answer

The rule I hold the pipeline to: **if a business user can ask it, the answer is stored at the time it happens.** Nothing is reconstructed later from memory.

| A user asks… | Where the answer is stored | Status |
|---|---|---|
| What data arrived today, and was any of it missing? | `dq_load`: one row per file, with rows received vs. the rows the sender declared, and rows held or released | v3.1 |
| Which checks passed, warned or failed? | `dq_check_result`: one row per check per run | v1 |
| What exactly was wrong, and which records? | `dq_check_result.evidence`: the affected days, record counts and sample IDs, for **every** check | v3.1 (10 checks before) |
| What does that mean, in plain words? | `dq_rule.problem_plain` | v3.1 (35 checks) |
| What caused it? | `dq_incident.cause`, taken from the sender's correction or late-file notice | v3.1 |
| How was it fixed, when, and by which file? | `dq_incident.fix`, `fix_load_id`, `resolved_run_id` | v3.1 |
| Did the fix actually work? | The [incident](Glossary#user-content-incident) resolves only when no affected records remain for its day; `dq_load` shows the rows the fix replaced, removed or added | v3.1 |
| How did it look day by day while it was open? | `dq_incident_update`: one row per incident per run, with the records still affected and a plain note | v3.1 |
| Who was told? | `dq_incident.github_issue`: the alert raised for it | v3.1 |
| What happened in this run overall? | `dq_run.summary`, generated from the run's loads and incidents | v3.1 (written by hand before) |

## Workflow

```mermaid
flowchart TD
    subgraph SRC["1 · Daily feed arrives"]
        F["Folder per business day<br/>data/daily_loads/2026-11-DD/<br/>8 CSV files: contacts, IVR calls, surveys, complaints,<br/>agent activity, schedules, agent-day and 15-minute summaries<br/>+ manifest.json (file list and row counts)"]
        CF["late/ and corrections/ subfolders (when needed)<br/>files for an earlier day: insert, replace or delete<br/>+ manifest.json with the cause and the fix"]
    end

    subgraph LOAD["2 · Load (load_day.ps1)"]
        M{"Manifest check<br/>all files present?<br/>row counts match?"}
        ST["Stage each file<br/>(pipeline schema)"]
        MG["Merge into cc tables<br/>insert · replace by ID · delete<br/>rows whose contact hasn't arrived are held"]
        LG[("dq_load<br/>one row per file")]
    end

    subgraph CHECK["3 · Check (run_discovery.ps1)"]
        R["Run 101 rules<br/>period end = latest loaded day"]
        EV["Capture evidence<br/>items · counts · sample IDs"]
        PR["Profile columns ·<br/>daily volume vs. normal"]
        SC["Score: table × dimension"]
    end

    subgraph TRACK["4 · Track"]
        CMP{"Compare with<br/>open incidents"}
        NEW["New problem<br/>open incident"]
        UPD["Still open<br/>add a daily update"]
        RES["Gone<br/>resolve it: record cause,<br/>fix and fixing file"]
        GI["GitHub Issue<br/>opened · commented · closed"]
    end

    subgraph SHOW["5 · Show"]
        EX["Export data quality JSON for the run"]
        OK{"Any check<br/>failed?"}
        OD["Export the operational dashboards"]
        KP["Keep their last good data"]
        RV["Review locally"]
        PUB["Publish to GitHub Pages<br/>(manual, after review)"]
    end

    F --> M
    CF --> M
    M -- "missing or short file:<br/>load what arrived, log the gap" --> ST
    M -- OK --> ST --> MG --> LG --> R
    R --> EV --> SC
    R --> PR --> SC
    SC --> CMP
    CMP --> NEW --> GI
    CMP --> UPD --> GI
    CMP --> RES --> GI
    GI --> EX --> OK
    OK -- no --> OD --> RV --> PUB
    OK -- yes --> KP --> RV
```

**Design choices**
- **A missing or short file doesn't stop the load.** The gap is logged and the checks report it. Stopping would hide the problem from the dashboard.
- **Corrections are files, not hand edits.** Every fix arrives through the same loader, so it's logged like any other load, with the sender's own explanation.
- **Runs one day at a time, on request.** There is no scheduler in the demo, and nothing is published automatically; a person reviews each run first.
- **Bad data stays off the operational dashboards.** They are refreshed only when a run ends in Pass or Warn. After a fail they keep their last good data, and the export replaces files only when every export worked. The Data Quality Dashboard always updates, because it shows the problem.
- **Nothing is overwritten.** Every run, load and incident update is kept, so the dashboard can show any day as it looked at the time.
- **One incident per bad day.** A single root cause usually trips several checks (duplicate contacts also break the 15-minute totals). The checks' evidence is dated, so everything wrong with one day's data is grouped into one incident and one alert, and the headline is the check that describes the data itself (duplicate, missing, invalid) rather than a symptom.
- **Explained isn't the same as fixed.** An unusual-volume warning on a holiday or known event is recorded as *Explained*, with no alert.
- **Rows wait for what they refer to.** A survey or [IVR](Glossary#user-content-ivr) call whose contact hasn't arrived is held, and loads automatically when the contact does.

**What each result means (v3.2).** After the 15 daily loads, every check was reviewed against this standard and 31 were refined. A rehearsal of all 15 days on a copy of the database confirmed it: the same 9 problems were caught, and every clean day scored 100 ([details](3b-Iteration-Log-Data-Quality-Dashboard#user-content-v3-2)). Every result is a prompt to record something, or nothing:

| Result | Means | What gets recorded |
|---|---|---|
| **Fail** | Records are wrong or missing, so numbers built on them would be wrong | An incident and a GitHub Issue, closed when a run confirms the fix |
| **Warning** | Something unusual that may be legitimate | A decision: explained by a rule (holiday, known event, product launch) or reviewed and accepted by a person, with the reason |
| **Pass** | Nothing new to record | Nothing. A clean day scores 100 |

Findings that are explained or reviewed stay listed in the check's details, but they don't warn again. So a warning always points at something new.

**Explanations have limits.** A holiday explains *lower* volume on the day or the day before, and *higher* volume in the three days after. A product launch explains *higher* volume for two weeks. A known event explains either. Nothing explains a day that lost 60% of its records or doubled: those look like a missing or duplicated file.

**Checks look at the latest day as well as all history.** Percentage checks (for example, anonymous callers) and volume checks measure the day just loaded. Over three years of history, a whole bad day moves a percentage by about 0.1 point, so a full-history percentage can't see one. Freshness checks count *open* days with no data, so a single missing day is caught.

**Checks that look across days.** Two checks compare data that arrives on different days. Agent-day totals count contacts by the day they were *answered*, and an email can be answered the day after it arrives. Both checks (CON-003 and CON-009) compare only up to the latest day loaded, so a normal next-day reply isn't reported as a problem. Customer and product data is a monthly snapshot, not a daily feed, so its freshness is measured against the snapshot date.

## How to run it

```powershell
powershell -File sql\pipeline\generate_feeds.ps1 -Rebuild
```
Builds the 15 daily folders (154 files, 33 MB) from `sql/pipeline/P01_generate_feeds.sql`, which also lists every planted problem and the file that fixes it. (The 12 November problem was originally going to be duplicate surveys, but the database's own constraints reject those before any check could see them, so it became surveys credited to the wrong agent.)

```powershell
powershell -File sql\pipeline\load_day.ps1 -Date 2026-11-02
```
Loads one day, runs the checks (about 5 minutes), tracks incidents and opens, comments on or closes GitHub Issues (`-NoAlerts` to test without them). If no check failed, it also refreshes the operational dashboards (about 7 minutes more, so a clean day takes about 12). Then review and publish by hand.

```powershell
powershell -File sql\dashboards\export_dashboards.ps1 -Only workforce
```
Refreshes one dashboard's data on its own (`executive`, `stability`, `drivers`, `service`, `workforce`, `coaching`, `cx`, `launch`, `personas` or `selfservice`); leave out `-Only` for all of them.

```powershell
powershell -File sql\pipeline\reset_pipeline.ps1
```
Puts the demo back to 31 October (data and runs 1–5) and refreshes the operational dashboards. GitHub Issues already raised are left alone.

**Rehearsing on a copy.** Set `HAPPEN_DB` (the database) and `HAPPEN_EXPORT` (the data folder) to run any of these scripts away from the live data. A restored copy doesn't keep the database's time zone, and checks can fail without it, so set it first: `ALTER DATABASE <copy> SET TimeZone = 'America/Chicago';`

**How the demo data is made.** Each November day replays the same weekday four weeks earlier (4–18 October) with new IDs, so weekly patterns stay realistic; Veterans Day keeps about 60% of a normal Wednesday. Two simplifications: each feed carries a record's final outcome (an email answered the next day arrives with its answer), and two agents who left in October stay on the roster four weeks longer, because their October work is replayed.

## Entity relationship diagram: the `discovery` schema

The contact center data itself (the `cc` schema) is in the [Data Dictionary](Data-Dictionary). The `discovery` schema is shown in two parts. Every table hangs off `dq_run`, so any run can be shown exactly as it was.

### Part 1: loads, checks and incidents

This is where the "what went wrong and how was it fixed" story lives.

```mermaid
erDiagram
    dq_run ||--o{ dq_load : "checks the files loaded before it"
    dq_run ||--o{ dq_check_result : "produces"
    dq_rule ||--o{ dq_check_result : "is measured in"
    dq_rule ||--o{ dq_incident : "raises"
    dq_run ||--o{ dq_incident : "opens"
    dq_incident ||--o{ dq_incident_update : "has daily updates"
    dq_run ||--o{ dq_incident_update : "records"
    dq_load |o--o{ dq_incident : "fixes"
    dq_incident |o--o| dq_event : "is annotated as"

    dq_run {
        int run_id PK
        date business_date "v3.1: latest day loaded"
        date period_end "v3.1: replaces the fixed 31 Oct 2026"
        timestamptz started_at
        timestamptz finished_at
        text notes
        text summary "what happened, in plain words"
    }
    dq_load {
        int load_id PK "v3.1"
        int run_id FK
        date arrived_on "folder it arrived in"
        date business_date "day the data is for"
        text feed "contact, ivr_session, ..."
        text file_name
        text load_kind "Daily, Late or Correction"
        text action "insert, upsert or delete"
        text status "Loaded, Count mismatch, Missing"
        int expected_rows "declared in the manifest"
        int rows_received
        int rows_inserted
        int rows_replaced
        int rows_deleted
        int rows_held "waiting for their contact"
        int rows_released "held rows loaded later"
        date fixes_date "day a late or correction file fixes"
        text reason "sender's cause or delay note"
        text fix "sender's description of the fix"
        timestamptz loaded_at
    }
    dq_rule {
        text rule_id PK "e.g. UNQ-012"
        text table_name
        text column_name
        text dimension
        text rule_name
        text description
        text problem_plain "the problem, in plain words"
        text check_sql "returns one number"
        text evidence_sql "returns the items behind it"
        numeric warn_above
        numeric fail_above
        text severity
        text expected_note
    }
    dq_check_result {
        int run_id PK
        text rule_id PK
        text status "Pass, Warn, Fail, Error"
        numeric measured_value
        jsonb evidence "items, counts, sample IDs"
        text rule_name "as worded in this run"
        text error_message
        int duration_ms
    }
    dq_incident {
        int incident_id PK "v3.1"
        text rule_id FK "headline check"
        jsonb checks "every check affected, with records"
        date business_date "day the problem appeared"
        text title
        text status "Open, Resolved, Accepted"
        int opened_run_id FK
        int resolved_run_id FK
        text impact "e.g. 412 contacts loaded twice"
        text cause "why it happened"
        text fix "what was done"
        int fix_load_id FK "the correction file"
        int github_issue "alert number"
        timestamptz opened_at
        timestamptz resolved_at
    }
    dq_incident_update {
        int incident_id PK "v3.1"
        int run_id PK
        text status
        jsonb checks "records still affected, per check"
        text note "plain note, e.g. late file arrived"
    }
    dq_setting {
        text key PK "v3.1: period_end"
        text value "latest business day loaded"
    }
    dq_event {
        int event_id PK
        date start_date
        date end_date
        text kind "Incident, Staffing, Launch, Holiday, Data"
        text title
        text description
        int incident_id FK "v3.1: data incidents on the timeline"
    }
```

### Part 2: profiling and scoring

What the Overview, Columns and Daily volume tabs read. Each is a snapshot taken in a run.

```mermaid
erDiagram
    dq_run ||--o{ dq_scorecard : "is scored in"
    dq_run ||--o{ dq_table_catalog : "catalogues"
    dq_run ||--o{ dq_column_profile : "profiles"
    dq_column_profile ||--o{ dq_distribution : "has top values"
    dq_run ||--o{ dq_daily_volume : "counts"

    dq_run {
        int run_id PK
    }
    dq_scorecard {
        int run_id PK
        text table_name PK
        text dimension PK
        numeric score
        text status
    }
    dq_column_profile {
        int run_id PK
        text table_name PK
        text column_name PK
        numeric null_pct
        bigint distinct_count
        text min_value
        text max_value
    }
    dq_distribution {
        int run_id PK
        text table_name PK
        text column_name PK
        int rank PK
        text value
        bigint row_count
    }
    dq_daily_volume {
        int run_id PK
        text table_name PK
        date day PK
        bigint row_count
        numeric baseline
        boolean is_outlier
    }
    dq_table_catalog {
        int run_id PK
        text table_name PK
        text table_type
        bigint row_count
        date min_date
        date max_date
    }
```

<a name="day-by-day-what-happened"></a>

## Day by day: what happened

15 daily loads (runs #6–#20), each about 7 minutes. **10 incidents: 9 alerted and fixed, 1 explained.** Every alert closed itself when a run confirmed the fix, and the last run scored **98.4, the same as before the daily loads began**, with every check back to its starting result.

| Incident | Data for | What was wrong | Checks affected | Fixed by | Open for |
|---|---|---|---|---|---|
| #1 · [Issue #1](https://github.com/robbiegerber-nu/happenbankdemo/issues/1) | Mon 2 Nov | 8,317 contacts recorded twice: the contact file was sent twice | 7 (UNQ-012 + totals, overlaps, volume) | `contact_delete.csv`, removed 8,926 copies | 1 run |
| #2 · [Issue #2](https://github.com/robbiegerber-nu/happenbankdemo/issues/2) | Tue 3 Nov | 773 answered contacts with no agent | CMP-002, CON-008, CON-009 | `contact_update.csv` | 1 run |
| #3 · [Issue #3](https://github.com/robbiegerber-nu/happenbankdemo/issues/3) | Wed 4 Nov | Agent activity file never arrived; 162 agent-days with no time logged in | CMP-014, CON-009, VOL-013 | Two late files: the morning (partial), then the afternoon plus a rebuilt summary | **2 runs** (partial recovery in between) |
| #4 · [Issue #4](https://github.com/robbiegerber-nu/happenbankdemo/issues/4) | Thu 5 Nov | 7,344 contacts with negative wait times: offered time written in UTC | 6 (VAL-001, VAL-002, VAL-004, VAL-005, CON-014, CON-015) | `contact_replace.csv` | 1 run |
| #5 · [Issue #5](https://github.com/robbiegerber-nu/happenbankdemo/issues/5) | Sat 7 Nov | 86 complaints closed before they opened: dates read as day/month | VAL-014 | `complaint_replace.csv` | 1 run |
| #6 · [Issue #6](https://github.com/robbiegerber-nu/happenbankdemo/issues/6) | Mon 9 Nov | Contact file never arrived; 4,012 IVR calls, surveys and complaints held | 7 (CMP-012 + totals, volume) | Late `contact.csv`; all 4,012 held rows released | 1 run |
| #7 · [Issue #7](https://github.com/robbiegerber-nu/happenbankdemo/issues/7) | Tue 10 Nov | 850 emails, messages and callbacks with no customer | CMP-006, CON-005, CON-012 | `contact_update.csv` | 1 run |
| #8 · *no alert* | Wed 11 Nov | Contact volume 40% below a normal Wednesday | VOL-011, VOL-012, VOL-014 | **Explained:** Veterans Day | — |
| #9 · [Issue #8](https://github.com/robbiegerber-nu/happenbankdemo/issues/8) | Thu 12 Nov | 627 surveys credited to the wrong agent | CON-004 | `survey_replace.csv` | 1 run |
| #10 · [Issue #9](https://github.com/robbiegerber-nu/happenbankdemo/issues/9) | Sat 14 Nov | 522 contacts assigned to agents who had left | VAL-017, CON-004, CON-008, CON-009 | `contact_update.csv` | 1 run |

Incident and Issue numbers differ from #9 on, because the Veterans Day finding raised no Issue.

**[Health score](Glossary#user-content-health-score) by run:** 98.4 → **91.1** (duplicates) → 93.8 → 96.1 → **88.8** (two open) → 98.4 → 97.3 → 98.4 → **92.6** (missing contacts) → 95.3 → 98.4 → 97.3 → 98.4 → 93.0 → 98.4. Each dip is a bad file, and each recovery is its fix.

**What this showed**
- **One root cause trips many checks.** Duplicated contacts failed 7 checks; grouping them by day gave one incident and one alert instead of seven.
- **Two layers catch problems.** The duplicated file was flagged at load time (17,852 rows received vs. 8,926 declared) and again by the checks.
- **Partial fixes stay open.** Incident #3 stayed open when the late morning file arrived, and its alert got a comment (CON-009: 7,449 → 4,475 records) instead of closing early.
- **A holiday isn't a defect.** Veterans Day was recorded and explained without waking anyone up.

A correction folder's manifest carries the explanation in the sender's own words, so the cause is recorded when the fix arrives:

```json
{
  "kind": "Correction",
  "arrived_on": "2026-11-03",
  "business_date": "2026-11-02",
  "cause": "The 2 Nov contact extract ran twice after a timeout, and both copies went out in one file. The second copy was given new contact IDs.",
  "fix": "Delete file removes the second copy of each 2 Nov contact (contact IDs from 15,000,000).",
  "files": [{ "feed": "contact", "file": "contact_delete.csv", "action": "delete", "rows": 8926 }]
}
```

**What an alert looks like:** [Issue #1](https://github.com/robbiegerber-nu/happenbankdemo/issues/1) opened with the affected checks and record counts, sample contact IDs and a link to the run, and closed with the cause, the fix and the fixing file.

## Since the daily loads

| Run | Score | Checks | What changed |
|---|---|---|---|
| #21 | 100 | 100 of 100 passed | Re-check with the refined rules |
| #22 | 100 | 101 of 101 passed | Re-check after scheduled staff were corrected ([R02](2a-Data-Discovery#user-content-r02)), with new check CON-018 comparing the 15-minute summary with agent schedules |

The data behind both runs is the same 15 November end date.

---
← [2a — Data Discovery](2a-Data-Discovery) · [Home](Home) · **Next:** [3a — Dashboard Design & First Version](3a-Dashboard-Design) →
