# 2b — Data Quality Pipeline

How a day of data arrives, gets checked, and how every problem is **explained, tracked and closed**, so anyone can answer *"what went wrong, which records, why, and how was it fixed?"* without asking the data team.

> **Status:** the checking, scoring and dashboard parts are built (Data Quality Dashboard v1–v3). The daily loads, incident tracking and alerts are being added in **v3.1**. In the diagrams below, dashed boxes and tables marked *v3.1* are part of that build.

## The questions every run must be able to answer

The rule I hold the pipeline to: **if a business user can ask it, the answer is stored at the time it happens.** Nothing is reconstructed later from memory.

| A user asks… | Where the answer is stored | Status |
|---|---|---|
| What data arrived today, and was any of it missing? | `dq_load`: one row per file, with rows received vs. the rows the sender said they sent | v3.1 |
| Which checks passed, warned or failed? | `dq_check_result`: one row per check per run | Built |
| What exactly was wrong, and which records? | `dq_check_result.evidence`: the specific items, counts and sample record IDs | Built for 10 checks; **all checks in v3.1** |
| What does that mean, in plain words? | `dq_rule.problem_plain` | Built for 15 checks; **all checks in v3.1** |
| What caused it? | `dq_incident.cause`, taken from the sender's correction notice | v3.1 |
| How was it fixed, when, and by which file? | `dq_incident.fix`, `fix_load_id`, `resolved_run_id` | v3.1 |
| Did the fix actually work? | The resolving run's check result (back to Pass) and the rows the correction replaced or removed (`dq_load`) | v3.1 |
| How did it look day by day while it was open? | `dq_incident_update`: one row per incident per run | v3.1 |
| Who was told? | `dq_incident.github_issue`: the alert raised for it | v3.1 |
| What happened in this run overall? | `dq_run.summary`, written from that run's loads and incidents | Built (written by hand); **generated in v3.1** |

## Workflow

```mermaid
flowchart TD
    subgraph SRC["1 · Daily feed arrives"]
        F["Folder per business day<br/>data/daily_loads/2026-11-DD/<br/>contact.csv · ivr_session.csv · agent_activity.csv · …<br/>+ manifest.json (file list and row counts)"]
        CF["Correction folder (when needed)<br/>replacement or delete files<br/>+ manifest.json with the cause and the fix"]
    end

    subgraph LOAD["2 · Load (load_day.ps1)"]
        M{"Manifest check<br/>all files present?<br/>row counts match?"}
        ST["Stage each file<br/>(stage schema)"]
        MG["Merge into cc tables<br/>new rows inserted · corrections replace by ID"]
        LG[("dq_load<br/>one row per file")]
    end

    subgraph CHECK["3 · Check (run_discovery.ps1)"]
        R["Run 99 rules<br/>period end = latest loaded day"]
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
        EX["Export JSON for the run"]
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
    GI --> EX --> RV --> PUB

    classDef planned stroke-dasharray: 6 4
    class F,CF,M,ST,MG,LG,CMP,NEW,UPD,RES,GI planned
```

**Design choices**
- **A missing or short file doesn't stop the load.** The gap is logged and the checks report it. Stopping would hide the problem from the dashboard.
- **Corrections are files, not hand edits.** Every fix arrives through the same loader, so it's logged like any other load, with the sender's own explanation.
- **Runs one day at a time, on request.** There is no scheduler in the demo, and nothing is published automatically; a person reviews each run first.
- **Nothing is overwritten.** Every run, load and incident update is kept, so the dashboard can show any day as it looked at the time.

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
        date business_date
        text feed "contact, ivr_session, ..."
        text file_name
        text load_kind "Daily, Late or Correction"
        int expected_rows "from the manifest"
        int rows_received
        int rows_inserted
        int rows_replaced
        int rows_deleted
        text reason "sender's note, for late or correction files"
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
        text rule_id FK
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
        numeric measured_value
        jsonb evidence
        text note "e.g. late file arrived, 60% recovered"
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

## Example: one incident from start to finish

How the planned 2 November duplicate-contacts problem will be recorded. *(Illustrative: the numbers come from the real run once v3.1 is built.)*

| Day | What happens | What gets stored |
|---|---|---|
| **2 Nov** | The contact file is sent twice inside one feed | `dq_load`: 1 contact file, rows received **double** the manifest count · `dq_check_result`: UNQ-012 **Fail**, evidence lists the duplicated contacts with sample IDs · `dq_incident` opened: *"Contacts for 2 Nov loaded twice"*, impact in records · GitHub Issue opened |
| **3 Nov** | The sender's correction file removes the duplicates | `dq_load`: correction file, `rows_deleted`, and the sender's reason from its manifest · UNQ-012 back to **Pass** · `dq_incident` resolved: cause, fix, `fix_load_id`, `resolved_run_id` · `dq_incident_update` for each day it was open · Issue commented and closed |
| **Dashboard** | "What changed" shows **Fixed**, with before and now; the volume timeline marks 2 Nov as a data incident | Everything above, exported with the run |

A correction folder's manifest carries the explanation in the sender's own words, so the cause is recorded when the fix arrives:

```json
{
  "business_date": "2026-11-02",
  "kind": "Correction",
  "files": [{ "feed": "contact", "file": "contact_delete.csv", "action": "delete", "rows": 0 }],
  "cause": "The 2 Nov contact extract was sent twice after a retry in the sender's job.",
  "fix": "Delete file removes the second copy of each contact."
}
```

**What an alert looks like** (the GitHub Issue opened on 2 November):

> **[Data quality] Fail · 2 Nov 2026 · Duplicate contact events found (UNQ-012)**
> Customer contacts: the same contact was recorded twice. *N* records affected; examples: contact IDs …
> Opened by run #*N*. This issue closes automatically when a later run passes this check.

---
← [2 — Data Discovery](2-Data-Discovery) · **Next:** [3b — Iteration Log](3b-Iteration-Log) →
