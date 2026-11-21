# Data Dictionary — Lookup Tables

Descriptive tables that facts join to: calendar, time of day, channels, queues, sites, teams, agents, regions, personas, products, launches and contact reasons.

> *Generated from the database catalog by `tools/generate_data_dictionary.ps1` on 2026-11-21. Edit descriptions in `sql/12_column_comments.sql`, not here.*

**Tables on this page:** [dataset_info](#dataset_info) · [dim_date](#dim_date) · [dim_time_interval](#dim_time_interval) · [dim_channel](#dim_channel) · [dim_queue](#dim_queue) · [dim_site](#dim_site) · [dim_team](#dim_team) · [dim_agent](#dim_agent) · [dim_region](#dim_region) · [dim_persona](#dim_persona) · [dim_product](#dim_product) · [product_launch](#product_launch) · [launch_reason_impact](#launch_reason_impact) · [dim_contact_reason](#dim_contact_reason)

### `dataset_info`

Metadata. This dataset is 100% synthetic demo data, not real Happen Bank data.

**Rows:** 6

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `info_key` | text | PK | No | Metadata item name. |
| `info_value` | text |  | No | Metadata item value. |

[↑ Back to top](#)

### `dim_date`

Calendar 2024-01-01..2026-10-31 with holidays, closures, paydays.

**Rows:** 1,035

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `date_key` | integer | PK | No | Primary key. Date as an integer yyyymmdd (e.g. 20250314). |
| `full_date` | date |  | No | Calendar date. |
| `day_name` | text |  | No | Day of week name (Monday..Sunday). |
| `day_of_week` | smallint |  | No | ISO day of week: 1 = Monday .. 7 = Sunday. |
| `is_weekend` | boolean |  | No | True on Saturday and Sunday. |
| `is_holiday` | boolean |  | No | True on US federal holidays. |
| `holiday_name` | text |  | Yes | Holiday name; null on non-holidays. |
| `is_center_closed` | boolean |  | No | True when phone and chat are closed (Sundays and six major holidays). Email still arrives. |
| `week_start` | date |  | No | Monday of the week containing this date. |
| `month_num` | smallint |  | No | Month number 1-12. |
| `month_name` | text |  | No | Month name. |
| `quarter_num` | smallint |  | No | Calendar quarter 1-4. |
| `year_num` | smallint |  | No | Calendar year. |
| `year_month` | text |  | No | Year and month as text yyyy-mm (sortable). |
| `fiscal_period` | text |  | No | Fiscal period label (fiscal year = calendar year), e.g. FY2025-P03. |
| `is_month_start_window` | boolean |  | No | True on days 1-3 of the month (typically busier). |
| `is_payday` | boolean |  | No | True on the 1st and 15th, moved back to the previous weekday. |

[↑ Back to top](#)

### `dim_time_interval`

96 fifteen-minute intervals of the day (local time, America/Chicago).

**Rows:** 96

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `interval_id` | smallint | PK | No | Primary key 0-95: 15-minute slot of the day (0 = 00:00, 28 = 07:00, 84 = 21:00). |
| `interval_start` | time without time zone |  | No | Local start time of the slot. |
| `interval_end` | time without time zone |  | No | Local end time of the slot. |
| `hour_of_day` | smallint |  | No | Hour 0-23. |
| `daypart` | text |  | No | Morning (07-10), Midday (10-14), Afternoon (14-17), Evening (17-21), After hours. |
| `interval_label` | text |  | No | Start time as HH:MM text. |

[↑ Back to top](#)

### `dim_channel`

Contact channels and their service level targets.

**Rows:** 5

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `channel_id` | smallint | PK | No | Primary key. |
| `channel_name` | text |  | No | Phone, Chat, Email, Callback or Secure Message. |
| `is_real_time` | boolean |  | No | True for live channels (phone, chat) where customers wait on the line. |
| `sl_target_pct` | numeric(5,2) |  | No | Default service level target (% of contacts within threshold). |
| `sl_threshold_sec` | integer |  | No | Default service level threshold in seconds (86,400 = 24 hours). |
| `sl_label` | text |  | No | Service level target in words. |

[↑ Back to top](#)

### `dim_queue`

Routing queues. Each belongs to one channel; service level threshold may differ from the channel default.

**Rows:** 14

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `queue_id` | smallint | PK | No | Primary key. |
| `queue_name` | text |  | No | Queue display name, prefixed with its channel. |
| `channel_id` | smallint | FK → `dim_channel` | No | Channel the queue belongs to (dim_channel). |
| `skill` | text |  | No | Skill required to handle the queue. |
| `priority` | smallint |  | No | Routing priority, 1 = highest. |
| `sl_target_pct` | numeric(5,2) |  | No | Service level target for this queue (%). |
| `sl_threshold_sec` | integer |  | No | Service level threshold for this queue in seconds; used by contact.met_service_level. |

[↑ Back to top](#)

### `dim_site`

Contact center sites (one outsourced partner).

**Rows:** 3

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `site_id` | smallint | PK | No | Primary key. |
| `site_name` | text |  | No | Site name. |
| `city` | text |  | No | City. |
| `state_code` | character(2) |  | No | Two-letter state code. |
| `is_outsourced` | boolean |  | No | True for the outsourced partner site. |
| `timezone` | text |  | No | Site time zone (all America/Chicago). |

[↑ Back to top](#)

### `dim_team`

Agent teams with their supervisor.

**Rows:** 12

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `team_id` | smallint | PK | No | Primary key. |
| `team_name` | text |  | No | Team name, prefixed with its channel. |
| `site_id` | smallint | FK → `dim_site` | No | Site the team works at (dim_site). |
| `supervisor_id` | integer | FK → `dim_agent` | Yes | Team supervisor (dim_agent with role Supervisor). |
| `primary_channel_id` | smallint | FK → `dim_channel` | No | Channel the team handles (dim_channel). |

[↑ Back to top](#)

### `dim_agent`

Agents and supervisors. Names are fictional. term_date null = still employed at 2026-10-31.

**Rows:** 374

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `agent_id` | integer | PK | No | Primary key. |
| `employee_number` | text |  | No | Employee number (E + 5 digits). Unique. |
| `first_name` | text |  | No | First name (fictional). |
| `last_name` | text |  | No | Last name (fictional). |
| `display_name` | text |  | No | First and last name, for reports. |
| `team_id` | smallint | FK → `dim_team` | No | Team (dim_team). |
| `role` | text |  | No | Agent, Senior Agent or Supervisor. Supervisors do not handle contacts. |
| `hire_date` | date |  | No | Hire date. Agents hired in-period spend their first 15 working days in training. |
| `term_date` | date |  | Yes | Last day employed + 1; null = still employed on 2026-10-31. |
| `hire_class_id` | integer |  | Yes | Hiring class start date as yyyymmdd; null for agents hired before 2024. |
| `primary_channel_id` | smallint | FK → `dim_channel` | No | Channel the agent works (dim_channel). |
| `channels_certified` | text |  | No | Channels the agent is trained on (comma-separated). |
| `employment_type` | text |  | No | Full-time or Part-time. |
| `shift_pattern` | text |  | Yes | Working days pattern, e.g. Mon-Fri, Mon-Thu + Sat. |
| `shift_start` | time without time zone |  | Yes | Usual weekday shift start time (Saturday shifts start 08:00 or 08:30). |
| `max_concurrent_chats` | smallint |  | Yes | Chat agents only: maximum chats at once (2 or 3; new hires limited to 2). |

[↑ Back to top](#)

### `dim_region`

Customer geography.

**Rows:** 40

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `region_id` | smallint | PK | No | Primary key. |
| `state_code` | character(2) |  | No | Two-letter state code. |
| `state_name` | text |  | No | State name. |
| `metro` | text |  | No | Metro area (or "Rural <state>"). |
| `area_type` | text |  | No | Urban, Suburban or Rural. |

[↑ Back to top](#)

### `dim_persona`

Customer personas used for segmentation.

**Rows:** 8

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `persona_id` | smallint | PK | No | Primary key. |
| `persona_name` | text |  | No | Persona name. |
| `description` | text |  | No | Short description of the persona. |
| `preferred_channel` | text |  | No | Channel this persona favours. |
| `digital_affinity` | smallint |  | No | Comfort with digital channels, 1 (low) to 5 (high). |
| `price_sensitivity` | text |  | No | Low, Medium or High sensitivity to fees and rates. |
| `typical_age_band` | text |  | No | Typical age range. |

[↑ Back to top](#)

### `dim_product`

Bank products (generic names).

**Rows:** 28

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `product_id` | smallint | PK | No | Primary key. |
| `product_name` | text |  | No | Product name (generic). |
| `category` | text |  | No | Deposit, Card, Lending, Mortgage, Digital or Business. |
| `launch_id` | smallint | FK → `product_launch` | Yes | Most significant launch for this product during the period (product_launch); null if none. |
| `is_new_in_period` | boolean |  | No | True if the product was introduced during 2024-2026. |
| `introduced_date` | date |  | Yes | Date the product was introduced. |

[↑ Back to top](#)

### `product_launch`

Product launches, migrations and pricing changes during the period.

**Rows:** 16

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `launch_id` | smallint | PK | No | Primary key. |
| `launch_name` | text |  | No | Launch name. |
| `launch_date` | date |  | No | Go-live date. |
| `product_id` | smallint | FK → `dim_product` | No | Product launched or changed (dim_product). |
| `launch_type` | text |  | No | New Product, Feature, Migration or Pricing Change. |
| `target_personas` | text |  | No | Personas the launch targets (comma-separated), or All customers. |
| `expected_contact_impact` | text |  | No | Planned contact center impact: Low, Medium, High or Very High. |
| `marketing_spend_band` | text |  | No | Marketing spend: None, Low, Medium or High. |
| `description` | text |  | No | What changed for customers. |

[↑ Back to top](#)

### `launch_reason_impact`

Which contact reasons each launch drives, and the modelled peak lift (2.0 = +200% at peak).

**Rows:** 46

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `launch_id` | smallint | PK · FK → `product_launch` | No | Launch (product_launch). |
| `reason_id` | smallint | PK · FK → `dim_contact_reason` | No | Contact reason the launch drives (dim_contact_reason). |
| `peak_lift` | numeric(5,2) |  | No | Modelled lift in that reason's volume at the launch peak (2.0 = +200%). |

[↑ Back to top](#)

### `dim_contact_reason`

Contact reasons grouped into reason groups.

**Rows:** 38

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `reason_id` | smallint | PK | No | Primary key. |
| `reason` | text |  | No | Contact reason (agent disposition / IVR selection). |
| `reason_group` | text |  | No | Account Servicing, Card, Fraud/Dispute, Digital Access, Lending, Product Inquiry or Complaint. |
| `is_launch_related_possible` | boolean |  | No | True if at least one launch drives this reason. |

[↑ Back to top](#)

---
← [Data Dictionary overview](Data-Dictionary)
