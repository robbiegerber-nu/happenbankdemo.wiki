# Data Dictionary — Fact & Customer Tables

Event and measurement tables (largest first). Every one has more than 100,000 rows.

> *Generated from the database catalog by `tools/generate_data_dictionary.ps1` on 2026-11-21. Edit descriptions in `sql/12_column_comments.sql`, not here.*

**Tables on this page:** [contact](#contact) · [ivr_session](#ivr_session) · [customer_product](#customer_product) · [agent_activity](#agent_activity) · [interval_volume](#interval_volume) · [agent_schedule](#agent_schedule) · [survey_response](#survey_response) · [customer](#customer) · [complaint](#complaint) · [agent_daily](#agent_daily)

### `contact`

One row per contact offered to the contact center (phone, chat, email, callback, secure message), answered or abandoned.

**Rows:** 5,901,809

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `contact_id` | bigint | PK | No | Primary key, roughly in time order. |
| `customer_id` | integer | FK → `customer` | Yes | Customer (customer); null = anonymous / unauthenticated (~8% of phone and chat). |
| `channel_id` | smallint | FK → `dim_channel` | No | Channel (dim_channel). |
| `queue_id` | smallint | FK → `dim_queue` | No | Queue the contact was routed to (dim_queue). |
| `agent_id` | integer | FK → `dim_agent` | Yes | Agent who handled it (dim_agent); null when abandoned. |
| `reason_id` | smallint | FK → `dim_contact_reason` | No | Contact reason (dim_contact_reason). |
| `launch_id` | smallint | FK → `product_launch` | Yes | Set when the contact was driven by a product launch. |
| `date_key` | integer | FK → `dim_date` | No | Date the contact was offered (dim_date). |
| `interval_id` | smallint | FK → `dim_time_interval` | No | 15-minute interval the contact was offered in (dim_time_interval). |
| `offered_ts` | timestamp with time zone |  | No | Entered the queue (phone/chat), email/secure message received, or callback requested. |
| `answered_ts` | timestamp with time zone |  | Yes | Agent connected (phone/chat/callback) or agent opened the email/message. Null if abandoned. |
| `abandoned_ts` | timestamp with time zone |  | Yes | Customer hung up / left chat before an agent answered. |
| `customer_end_ts` | timestamp with time zone |  | Yes | Customer disconnected (or email reply sent). Wrap-up starts here. |
| `wrap_end_ts` | timestamp with time zone |  | Yes | Agent finished after-contact work (wrap-up). |
| `queue_wait_sec` | integer |  | No | Seconds waiting in queue: answered_ts - offered_ts (or abandoned_ts - offered_ts). |
| `talk_sec` | integer |  | No | Talk / chat / email work seconds (excludes hold). |
| `hold_sec` | integer |  | No | Seconds the customer was on hold. |
| `hold_count` | smallint |  | No | Number of times the customer was put on hold. |
| `wrap_sec` | integer |  | No | After-contact work seconds: wrap_end_ts - customer_end_ts. |
| `handle_sec` | integer |  | No | Handle time = talk_sec + hold_sec + wrap_sec. |
| `answered` | boolean |  | No | True if an agent answered/handled the contact. |
| `abandoned` | boolean |  | No | True if the customer gave up before an agent answered (phone and chat only). |
| `short_abandon` | boolean |  | No | Abandoned within 5 seconds; excluded from service level by convention. |
| `met_service_level` | boolean |  | No | Answered within the queue's service level threshold. |
| `transferred` | boolean |  | No | True if transferred to another agent or queue. |
| `transfer_count` | smallint |  | No | Number of transfers. |
| `first_contact_resolved` | boolean |  | Yes | Resolved on first contact (agent disposition). Null for abandoned. |
| `repeat_within_7d` | boolean |  | No | Same customer contacted again (any channel) within 7 days after this contact. |
| `escalated` | boolean |  | No | True if escalated to a supervisor or specialist team. |
| `sentiment_score` | numeric(4,3) |  | Yes | Speech/text analytics sentiment, -1 (negative) to +1 (positive). |
| `concurrent_chats` | smallint |  | Yes | Chats the agent had open when this chat was answered (including this one). |
| `reply_count` | smallint |  | Yes | Email / secure message only: number of replies sent; null for other channels. |

[↑ Back to top](#)

### `ivr_session`

IVR calls: contained self-service sessions and sessions that opted out to an agent (linked by contact_id).

**Rows:** 4,553,450

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `session_id` | bigint | PK | No | Primary key. |
| `customer_id` | integer | FK → `customer` | Yes | Customer (customer); null if the caller did not authenticate. |
| `start_ts` | timestamp with time zone |  | No | Call entered the IVR. |
| `end_ts` | timestamp with time zone |  | No | Call left the IVR (hung up, or transferred to the agent queue). |
| `duration_sec` | integer |  | No | Seconds in the IVR. |
| `date_key` | integer | FK → `dim_date` | No | Date of the session (dim_date). |
| `menu_path` | text |  | No | Menu path taken, e.g. Main > Cards > Card Activation. |
| `self_service_task` | text |  | Yes | Self-service task completed; null when the caller asked for an agent. |
| `contained` | boolean |  | No | True if fully handled by self-service (no agent needed). |
| `opt_out_to_agent` | boolean |  | No | True if the caller asked to speak to an agent. |
| `contact_id` | bigint | FK → `contact` | Yes | Resulting phone contact (contact) when the caller opted out; null if contained. |

[↑ Back to top](#)

### `customer_product`

Products each customer holds/held. opened_via_launch_id = opened within 90 days of that product's launch.

**Rows:** 2,782,378

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `customer_product_id` | bigint | PK | No | Primary key. |
| `customer_id` | integer | FK → `customer` | No | Customer (customer). |
| `product_id` | smallint | FK → `dim_product` | No | Product (dim_product). |
| `open_date` | date |  | No | Date opened / enrolled. |
| `close_date` | date |  | Yes | Date closed; null if still open. |
| `status` | text |  | No | Active, Dormant or Closed. |
| `opened_via_launch_id` | smallint | FK → `product_launch` | Yes | Launch (product_launch) if opened within 90 days of that product's launch; otherwise null. |

[↑ Back to top](#)

### `agent_activity`

ACTUAL agent states from the phone/chat platform (Available, Break, Lunch, Training, Coaching, Meeting, Unavailable). No row = logged out. Individual contact handling happens inside Available time and is in cc.contact.

**Rows:** 1,252,996

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `activity_id` | bigint | PK | No | Primary key. |
| `agent_id` | integer | FK → `dim_agent` | No | Agent (dim_agent). |
| `date_key` | integer | FK → `dim_date` | No | Work date (dim_date). |
| `state` | text |  | No | Available (logged in, ready or on a contact), Break, Lunch, Training, Coaching, Meeting or Unavailable (unplanned aux). |
| `state_start_ts` | timestamp with time zone |  | No | State began. |
| `state_end_ts` | timestamp with time zone |  | No | State ended. |
| `duration_sec` | integer |  | No | Seconds in the state. |

[↑ Back to top](#)

### `interval_volume`

15-minute x queue: forecast vs actual volume, handle time, staffing and service level. Aggregated from cc.contact and cc.agent_schedule.

**Rows:** 834,427

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `interval_ts` | timestamp with time zone | PK | No | Start of the 15-minute interval (part of primary key). |
| `date_key` | integer | FK → `dim_date` | No | Date (dim_date). |
| `interval_id` | smallint | FK → `dim_time_interval` | No | Interval of the day (dim_time_interval). |
| `queue_id` | smallint | PK · FK → `dim_queue` | No | Queue (dim_queue; part of primary key). |
| `forecast_contacts` | numeric(8,2) |  | No | Forecast = average offered in the same interval on the previous 4 same weekdays (open days). |
| `offered` | integer |  | No | Contacts offered in the interval. |
| `answered` | integer |  | No | Contacts answered. |
| `answered_within_sl` | integer |  | No | Contacts answered within the queue's service level threshold. |
| `abandoned` | integer |  | No | Contacts abandoned. |
| `short_abandoned` | integer |  | No | Abandoned within 5 seconds (excluded from service level). |
| `forecast_aht_sec` | numeric(8,1) |  | Yes | Forecast average handle time (previous 4 same weekdays). |
| `actual_aht_sec` | numeric(8,1) |  | Yes | Actual average handle time of answered contacts. |
| `asa_sec` | numeric(10,1) |  | Yes | Average speed of answer: mean queue wait of answered contacts. |
| `scheduled_fte` | numeric(7,2) |  | No | Planned Open Shift FTE for the channel group, allocated to queues by forecast share. |
| `required_fte` | numeric(7,2) |  | No | forecast x forecast AHT / (900 s x 85% occupancy); chat divided by 2.5 concurrent chats. |
| `service_level_pct` | numeric(5,2) |  | Yes | answered_within_sl / (answered + abandoned - short_abandoned) x 100. |
| `abandon_rate` | numeric(5,2) |  | Yes | Abandoned / offered x 100. |

[↑ Back to top](#)

### `agent_schedule`

PLANNED schedule: one row per scheduled activity block (Open Shift, Break, Lunch, Training, Coaching, Meeting, PTO).

**Rows:** 803,390

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `schedule_id` | bigint | PK | No | Primary key. |
| `agent_id` | integer | FK → `dim_agent` | No | Agent (dim_agent). |
| `date_key` | integer | FK → `dim_date` | No | Work date (dim_date). |
| `activity` | text |  | No | Open Shift (available for contacts), Break, Lunch, Training, Coaching, Meeting or PTO. |
| `scheduled_start_ts` | timestamp with time zone |  | No | Planned start. |
| `scheduled_end_ts` | timestamp with time zone |  | No | Planned end. |
| `scheduled_min` | integer |  | No | Planned minutes. |
| `is_productive` | boolean |  | No | True for Open Shift (time planned for handling contacts). |

[↑ Back to top](#)

### `survey_response`

Post-contact surveys (CSAT, NPS, CES).

**Rows:** 468,488

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `survey_id` | bigint | PK | No | Primary key. |
| `contact_id` | bigint | FK → `contact` | No | Contact surveyed (contact). One survey per contact at most. |
| `agent_id` | integer | FK → `dim_agent` | No | Agent who handled the contact (dim_agent). |
| `customer_id` | integer | FK → `customer` | No | Customer who responded (customer). |
| `survey_ts` | timestamp with time zone |  | No | Survey completed. |
| `date_key` | integer | FK → `dim_date` | No | Date the survey was completed (dim_date). |
| `csat` | smallint |  | No | Customer satisfaction 1-5; CSAT % = share of 4s and 5s. |
| `nps` | smallint |  | No | 0-10 likelihood to recommend; NPS = %9-10 minus %0-6. |
| `ces` | smallint |  | No | Customer effort 1-7, 7 = very easy. |
| `verbatim_theme` | text |  | No | Theme coded from the customer's free-text comment. |

[↑ Back to top](#)

### `customer`

Customers with persona and demographics (~2% missing income/gender by design).

**Rows:** 400,000

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `customer_id` | integer | PK | No | Primary key. |
| `persona_id` | smallint | FK → `dim_persona` | No | Customer persona (dim_persona). |
| `region_id` | smallint | FK → `dim_region` | No | Home region (dim_region). |
| `age` | smallint |  | No | Age in years at 2024-01-01. |
| `age_band` | text |  | No | Age band: 18-24, 25-34, 35-44, 45-54, 55-64, 65-74, 75+. |
| `gender` | text |  | Yes | Female, Male, Non-binary, Prefer not to say; null (~2%) = not captured. |
| `income_band` | text |  | Yes | Household income band; null (~2%) = not captured. |
| `customer_since` | date |  | No | Date the relationship began (always before the first contact). |
| `segment` | text |  | No | Mass, Mass Affluent, Private or Small Business. |
| `digital_enrolled` | boolean |  | No | True if enrolled in online/mobile banking. |
| `digital_enrolled_date` | date |  | Yes | Date of digital enrolment; null if not enrolled. |
| `preferred_language` | text |  | No | English, Spanish or Other. |
| `household_size` | smallint |  | No | Number of people in the household. |

[↑ Back to top](#)

### `complaint`

Customer complaints (from contacts, surveys, and outside the contact center).

**Rows:** 271,190

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `complaint_id` | bigint | PK | No | Primary key. |
| `customer_id` | integer | FK → `customer` | No | Customer (customer). |
| `contact_id` | bigint | FK → `contact` | Yes | Contact that raised it (contact); null if raised outside the contact center. |
| `opened_ts` | timestamp with time zone |  | No | Complaint logged. |
| `closed_ts` | timestamp with time zone |  | Yes | Complaint resolved; null while still open. |
| `date_key` | integer | FK → `dim_date` | No | Date opened (dim_date). |
| `days_to_close` | numeric(6,1) |  | Yes | Days from opened to closed; null while open. |
| `channel_received` | text |  | No | Where it was raised: a contact channel, Survey Follow-up, Branch, Web Form, Social Media or Regulator Referral. |
| `category` | text |  | No | Complaint category, e.g. Fees & Charges, Digital Banking, Service Quality. |
| `severity` | text |  | No | Low, Medium or High. |
| `regulatory_flag` | boolean |  | No | True if reportable to a regulator. |
| `root_cause` | text |  | No | Root cause assigned at closure. |
| `launch_id` | smallint | FK → `product_launch` | Yes | Launch the complaint relates to (product_launch); null if none. |
| `status` | text |  | No | Open or Closed. |

[↑ Back to top](#)

### `agent_daily`

Agent x scheduled workday summary: adherence, conformance, occupancy, shrinkage, productivity, quality.

**Rows:** 123,533

| Column | Type | Key | Nulls | Description |
|---|---|---|---|---|
| `agent_id` | integer | PK · FK → `dim_agent` | No | Agent (dim_agent; part of primary key). |
| `date_key` | integer | PK · FK → `dim_date` | No | Work date (dim_date; part of primary key). |
| `is_pto` | boolean |  | No | Planned paid time off day. |
| `is_absent` | boolean |  | No | Unplanned absence (scheduled but did not log in). |
| `is_training_day` | boolean |  | No | New-hire training day (first 15 working days). |
| `scheduled_min` | integer |  | No | Scheduled minutes excluding PTO. |
| `scheduled_productive_min` | integer |  | No | Scheduled Open Shift minutes. |
| `logged_in_min` | numeric(7,1) |  | No | Minutes logged in, in any state. |
| `in_adherence_min` | numeric(7,1) |  | No | Minutes where the actual state matched the scheduled activity. |
| `adherence_pct` | numeric(5,2) |  | Yes | Minutes where actual state matched the scheduled activity / scheduled minutes x 100. Null on PTO/absent days. |
| `conformance_pct` | numeric(6,2) |  | Yes | Logged-in minutes / scheduled minutes x 100 (can exceed 100). |
| `late_login_min` | numeric(6,1) |  | No | Minutes between scheduled start and first login (0 if on time or early). |
| `early_logout_min` | numeric(6,1) |  | No | Minutes between last logout and scheduled end (0 if on time or late). |
| `extended_break_min` | numeric(6,1) |  | No | Break and lunch minutes taken beyond the scheduled length. |
| `unplanned_aux_min` | numeric(6,1) |  | No | Minutes in the Unavailable state (not on the schedule). |
| `available_min` | numeric(7,1) |  | No | Minutes in the Available state. |
| `handle_min` | numeric(7,1) |  | No | Total handle minutes of contacts answered that day. |
| `occupancy_pct` | numeric(5,2) |  | Yes | Handle time / Available time x 100 (chat divided by allowed concurrent chats). |
| `shrinkage_break_min` | numeric(6,1) |  | No | Actual break minutes. |
| `shrinkage_lunch_min` | numeric(6,1) |  | No | Actual lunch minutes. |
| `shrinkage_training_min` | numeric(6,1) |  | No | Actual training minutes. |
| `shrinkage_coaching_min` | numeric(6,1) |  | No | Actual coaching minutes. |
| `shrinkage_meeting_min` | numeric(6,1) |  | No | Actual meeting minutes. |
| `shrinkage_absence_min` | numeric(6,1) |  | No | Scheduled minutes lost to unplanned absence. |
| `contacts_handled` | integer |  | No | Contacts answered, all channels. |
| `phone_contacts` | integer |  | No | Phone contacts answered. |
| `chat_contacts` | integer |  | No | Chats answered. |
| `email_contacts` | integer |  | No | Emails handled. |
| `callback_contacts` | integer |  | No | Callbacks made. |
| `secure_msg_contacts` | integer |  | No | Secure messages handled. |
| `avg_queue_wait_sec` | numeric(10,1) |  | Yes | Average queue wait of the contacts the agent answered. |
| `avg_talk_sec` | numeric(8,1) |  | Yes | Average talk seconds. |
| `avg_hold_sec` | numeric(8,1) |  | Yes | Average hold seconds. |
| `avg_wrap_sec` | numeric(8,1) |  | Yes | Average wrap-up seconds. |
| `avg_handle_sec` | numeric(8,1) |  | Yes | Average handle seconds (talk + hold + wrap). |
| `fcr_rate` | numeric(5,2) |  | Yes | First contact resolution % of contacts answered. |
| `quality_score` | smallint |  | Yes | Quality evaluation score 50-100 (sampled ~1 day in 5); null when not evaluated. |

[↑ Back to top](#)

---
← [Data Dictionary overview](Data-Dictionary)
