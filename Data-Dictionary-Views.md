# Data Dictionary — Dashboard Views

Ready-to-use views that join the facts to their descriptions. Point a BI tool at these instead of the raw tables.

> *Generated from the database catalog by `tools/generate_data_dictionary.ps1` on 2026-11-21. Edit descriptions in `sql/12_column_comments.sql`, not here.*

**Tables on this page:** [v_agent_adherence](#v_agent_adherence) · [v_agent_scorecard](#v_agent_scorecard) · [v_contact_detail](#v_contact_detail) · [v_handle_time](#v_handle_time) · [v_launch_impact](#v_launch_impact) · [v_persona_kpis](#v_persona_kpis) · [v_service_level_daily](#v_service_level_daily) · [v_service_level_interval](#v_service_level_interval)

### `v_agent_adherence`

Daily schedule adherence, conformance, occupancy and shrinkage per agent with team, site and supervisor. Use weighted averages: sum(in_adherence_min)/sum(scheduled_min).

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `agent_id` | integer |  |  |  |
| `agent_name` | text |  |  |  |
| `employee_number` | text |  |  |  |
| `role` | text |  |  |  |
| `team_name` | text |  |  |  |
| `site_name` | text |  |  |  |
| `is_outsourced` | boolean |  |  |  |
| `supervisor_name` | text |  |  |  |
| `primary_channel` | text |  |  |  |
| `date_key` | integer |  |  |  |
| `full_date` | date |  |  |  |
| `day_name` | text |  |  |  |
| `week_start` | date |  |  |  |
| `year_month` | text |  |  |  |
| `tenure_days` | integer |  |  |  |
| `is_pto` | boolean |  |  |  |
| `is_absent` | boolean |  |  |  |
| `is_training_day` | boolean |  |  |  |
| `scheduled_min` | integer |  |  |  |
| `logged_in_min` | numeric(7,1) |  |  |  |
| `in_adherence_min` | numeric(7,1) |  |  |  |
| `adherence_pct` | numeric(5,2) |  |  |  |
| `conformance_pct` | numeric(6,2) |  |  |  |
| `late_login_min` | numeric(6,1) |  |  |  |
| `early_logout_min` | numeric(6,1) |  |  |  |
| `extended_break_min` | numeric(6,1) |  |  |  |
| `unplanned_aux_min` | numeric(6,1) |  |  |  |
| `available_min` | numeric(7,1) |  |  |  |
| `handle_min` | numeric(7,1) |  |  |  |
| `occupancy_pct` | numeric(5,2) |  |  |  |
| `shrinkage_break_min` | numeric(6,1) |  |  |  |
| `shrinkage_lunch_min` | numeric(6,1) |  |  |  |
| `shrinkage_training_min` | numeric(6,1) |  |  |  |
| `shrinkage_coaching_min` | numeric(6,1) |  |  |  |
| `shrinkage_meeting_min` | numeric(6,1) |  |  |  |
| `shrinkage_absence_min` | numeric(6,1) |  |  |  |
| `contacts_handled` | integer |  |  |  |

[↑ Back to top](#)

### `v_agent_scorecard`

Monthly agent scorecard: volume, AHT, wrap, FCR, transfers, CSAT, NPS, adherence, occupancy, quality.

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `agent_id` | integer |  |  |  |
| `agent_name` | text |  |  |  |
| `role` | text |  |  |  |
| `team_name` | text |  |  |  |
| `site_name` | text |  |  |  |
| `supervisor_name` | text |  |  |  |
| `primary_channel` | text |  |  |  |
| `year_month` | text |  |  |  |
| `contacts_handled` | bigint |  |  |  |
| `aht_sec` | numeric |  |  |  |
| `avg_wrap_sec` | numeric |  |  |  |
| `fcr_pct` | numeric |  |  |  |
| `transfer_pct` | numeric |  |  |  |
| `surveys` | bigint |  |  |  |
| `csat_pct` | numeric |  |  |  |
| `nps` | numeric |  |  |  |
| `adherence_pct` | numeric |  |  |  |
| `occupancy_pct` | numeric |  |  |  |
| `quality_score` | numeric |  |  |  |
| `absent_days` | bigint |  |  |  |

[↑ Back to top](#)

### `v_contact_detail`

One row per contact with every descriptive attribute (agent name, team, site, supervisor, persona, demographics, launch) and all durations.

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `contact_id` | bigint |  |  |  |
| `date_key` | integer |  |  |  |
| `full_date` | date |  |  |  |
| `day_name` | text |  |  |  |
| `week_start` | date |  |  |  |
| `year_month` | text |  |  |  |
| `year_num` | smallint |  |  |  |
| `quarter_num` | smallint |  |  |  |
| `interval_id` | smallint |  |  |  |
| `interval_label` | text |  |  |  |
| `hour_of_day` | smallint |  |  |  |
| `daypart` | text |  |  |  |
| `channel_name` | text |  |  |  |
| `queue_name` | text |  |  |  |
| `skill` | text |  |  |  |
| `sl_threshold_sec` | integer |  |  |  |
| `sl_target_pct` | numeric(5,2) |  |  |  |
| `agent_id` | integer |  |  |  |
| `agent_name` | text |  |  |  |
| `agent_role` | text |  |  |  |
| `agent_hire_date` | date |  |  |  |
| `agent_tenure_days` | integer |  |  |  |
| `team_name` | text |  |  |  |
| `site_name` | text |  |  |  |
| `is_outsourced` | boolean |  |  |  |
| `supervisor_name` | text |  |  |  |
| `reason` | text |  |  |  |
| `reason_group` | text |  |  |  |
| `launch_name` | text |  |  |  |
| `launch_type` | text |  |  |  |
| `customer_id` | integer |  |  |  |
| `persona_name` | text |  |  |  |
| `age` | smallint |  |  |  |
| `age_band` | text |  |  |  |
| `gender` | text |  |  |  |
| `income_band` | text |  |  |  |
| `segment` | text |  |  |  |
| `digital_enrolled` | boolean |  |  |  |
| `preferred_language` | text |  |  |  |
| `state_code` | character(2) |  |  |  |
| `metro` | text |  |  |  |
| `area_type` | text |  |  |  |
| `offered_ts` | timestamp with time zone |  |  |  |
| `answered_ts` | timestamp with time zone |  |  |  |
| `abandoned_ts` | timestamp with time zone |  |  |  |
| `customer_end_ts` | timestamp with time zone |  |  |  |
| `wrap_end_ts` | timestamp with time zone |  |  |  |
| `queue_wait_sec` | integer |  |  |  |
| `talk_sec` | integer |  |  |  |
| `hold_sec` | integer |  |  |  |
| `hold_count` | smallint |  |  |  |
| `wrap_sec` | integer |  |  |  |
| `handle_sec` | integer |  |  |  |
| `answered` | boolean |  |  |  |
| `abandoned` | boolean |  |  |  |
| `short_abandon` | boolean |  |  |  |
| `is_sl_eligible` | boolean |  |  |  |
| `met_service_level` | boolean |  |  |  |
| `transferred` | boolean |  |  |  |
| `transfer_count` | smallint |  |  |  |
| `first_contact_resolved` | boolean |  |  |  |
| `repeat_within_7d` | boolean |  |  |  |
| `escalated` | boolean |  |  |  |
| `sentiment_score` | numeric(4,3) |  |  |  |
| `concurrent_chats` | smallint |  |  |  |
| `reply_count` | smallint |  |  |  |
| `csat` | smallint |  |  |  |
| `nps` | smallint |  |  |  |
| `ces` | smallint |  |  |  |

[↑ Back to top](#)

### `v_handle_time`

Monthly talk, hold, wrap and handle time by channel, agent, team, site and reason.

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `year_month` | text |  |  |  |
| `channel_name` | text |  |  |  |
| `team_name` | text |  |  |  |
| `site_name` | text |  |  |  |
| `agent_id` | integer |  |  |  |
| `agent_name` | text |  |  |  |
| `reason_group` | text |  |  |  |
| `reason` | text |  |  |  |
| `contacts_handled` | bigint |  |  |  |
| `avg_talk_sec` | numeric |  |  |  |
| `avg_hold_sec` | numeric |  |  |  |
| `avg_wrap_sec` | numeric |  |  |  |
| `aht_sec` | numeric |  |  |  |
| `p90_handle_sec` | numeric |  |  |  |

[↑ Back to top](#)

### `v_launch_impact`

Each launch from 8 weeks before to 12 weeks after: daily volume of related reasons vs same-weekday pre-launch baseline (index 100 = baseline), AHT, FCR, CSAT, sentiment.

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `launch_id` | smallint |  |  |  |
| `launch_name` | text |  |  |  |
| `launch_type` | text |  |  |  |
| `launch_date` | date |  |  |  |
| `target_personas` | text |  |  |  |
| `full_date` | date |  |  |  |
| `days_from_launch` | integer |  |  |  |
| `weeks_from_launch` | integer |  |  |  |
| `all_contacts` | bigint |  |  |  |
| `related_reason_contacts` | bigint |  |  |  |
| `launch_tagged_contacts` | bigint |  |  |  |
| `aht_sec` | numeric |  |  |  |
| `fcr_pct` | numeric |  |  |  |
| `csat_pct` | numeric |  |  |  |
| `sentiment` | numeric |  |  |  |
| `baseline_related_contacts` | numeric |  |  |  |
| `related_volume_index` | numeric |  |  |  |
| `baseline_fcr_pct` | numeric |  |  |  |
| `baseline_aht_sec` | numeric |  |  |  |

[↑ Back to top](#)

### `v_persona_kpis`

Monthly KPIs by persona, age band, income band, gender, segment, state, area type and channel (identified customers only).

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `year_month` | text |  |  |  |
| `persona_name` | text |  |  |  |
| `age_band` | text |  |  |  |
| `income_band` | text |  |  |  |
| `gender` | text |  |  |  |
| `segment` | text |  |  |  |
| `state_code` | character(2) |  |  |  |
| `area_type` | text |  |  |  |
| `channel_name` | text |  |  |  |
| `contacts` | bigint |  |  |  |
| `customers_contacting` | bigint |  |  |  |
| `abandon_pct` | numeric |  |  |  |
| `asa_sec` | numeric |  |  |  |
| `aht_sec` | numeric |  |  |  |
| `fcr_pct` | numeric |  |  |  |
| `repeat_7d_pct` | numeric |  |  |  |
| `transfer_pct` | numeric |  |  |  |
| `avg_sentiment` | numeric |  |  |  |
| `surveys` | bigint |  |  |  |
| `csat_pct` | numeric |  |  |  |
| `nps` | numeric |  |  |  |

[↑ Back to top](#)

### `v_service_level_daily`

Daily service level %, ASA, longest wait, abandon % and AHT by channel and queue.

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `date_key` | integer |  |  |  |
| `full_date` | date |  |  |  |
| `day_name` | text |  |  |  |
| `week_start` | date |  |  |  |
| `year_month` | text |  |  |  |
| `channel_name` | text |  |  |  |
| `queue_name` | text |  |  |  |
| `sl_threshold_sec` | integer |  |  |  |
| `sl_target_pct` | numeric(5,2) |  |  |  |
| `offered` | bigint |  |  |  |
| `answered` | bigint |  |  |  |
| `abandoned` | bigint |  |  |  |
| `short_abandoned` | bigint |  |  |  |
| `answered_within_sl` | bigint |  |  |  |
| `service_level_pct` | numeric |  |  |  |
| `asa_sec` | numeric |  |  |  |
| `longest_wait_sec` | integer |  |  |  |
| `abandon_pct` | numeric |  |  |  |
| `aht_sec` | numeric |  |  |  |

[↑ Back to top](#)

### `v_service_level_interval`

15-minute service level, ASA, abandon %, forecast vs actual and staffing by queue.

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `interval_ts` | timestamp with time zone |  |  |  |
| `date_key` | integer |  |  |  |
| `full_date` | date |  |  |  |
| `day_name` | text |  |  |  |
| `interval_id` | smallint |  |  |  |
| `interval_label` | text |  |  |  |
| `daypart` | text |  |  |  |
| `channel_name` | text |  |  |  |
| `queue_name` | text |  |  |  |
| `sl_threshold_sec` | integer |  |  |  |
| `sl_target_pct` | numeric(5,2) |  |  |  |
| `forecast_contacts` | numeric(8,2) |  |  |  |
| `offered` | integer |  |  |  |
| `answered` | integer |  |  |  |
| `answered_within_sl` | integer |  |  |  |
| `abandoned` | integer |  |  |  |
| `short_abandoned` | integer |  |  |  |
| `service_level_pct` | numeric(5,2) |  |  |  |
| `abandon_pct` | numeric(5,2) |  |  |  |
| `asa_sec` | numeric(10,1) |  |  |  |
| `forecast_aht_sec` | numeric(8,1) |  |  |  |
| `actual_aht_sec` | numeric(8,1) |  |  |  |
| `scheduled_fte` | numeric(7,2) |  |  |  |
| `required_fte` | numeric(7,2) |  |  |  |
| `staffing_gap_fte` | numeric |  |  |  |
| `forecast_error_pct` | numeric |  |  |  |

[↑ Back to top](#)

---
← [Data Dictionary overview](Data-Dictionary)
