# Data Dictionary — KPI Definitions

How each contact center KPI is calculated from the tables, with the exact columns to use. For plain-language meanings, see the [Glossary](Glossary).

> **Golden rule:** always calculate a ratio from its totals, e.g. `sum(answered_within_sl) / sum(answered + abandoned − short_abandoned)`. **Never average daily or interval percentages.** A quiet interval would count as much as a busy one.

## Service and access

| KPI | Formula | Columns | Target (demo) |
|---|---|---|---|
| **Service level %** | contacts answered within threshold ÷ (answered + abandoned − short abandons) | `contact.met_service_level`, `answered`, `abandoned`, `short_abandon` · or `interval_volume.answered_within_sl`, `answered`, `abandoned`, `short_abandoned` | Phone 80% in 30 s (Fraud 80/20) · Chat 85% in 60 s · Email & secure message 90% in 24 h · Callback 80% in 2 h |
| **Average speed of answer (ASA)** | average queue wait of **answered** contacts | `contact.queue_wait_sec` where `answered` | Phone ≤ 30 s · Chat ≤ 60 s |
| **Longest wait** | maximum queue wait | `contact.queue_wait_sec` | — |
| **Abandon rate %** | abandoned ÷ offered | `contact.abandoned` | ≤ 5% |
| **Short abandon** | gave up within 5 seconds (excluded from service level) | `contact.short_abandon` | — |

Service level thresholds come from `dim_queue.sl_threshold_sec`. The Fraud queue is stricter than the phone default.

## Efficiency

| KPI | Formula | Columns |
|---|---|---|
| **Average handle time (AHT)** | average of talk + hold + wrap of answered contacts | `contact.handle_sec` |
| **Average talk / hold / wrap** | averages of each part | `talk_sec`, `hold_sec`, `wrap_sec` |
| **Wrap-up time** | agent work after the customer disconnects | `wrap_sec` = `wrap_end_ts − customer_end_ts` |
| **Transfer rate %** | transferred ÷ answered | `contact.transferred` |
| **Concurrency (chat)** | average chats open at once | `contact.concurrent_chats` |

## Resolution and experience

| KPI | Formula | Columns | Target (demo) |
|---|---|---|---|
| **First contact resolution (FCR) %** | resolved first time ÷ answered | `contact.first_contact_resolved` | ≥ 75% |
| **Repeat contact rate %** | contacts followed by another from the same customer within 7 days ÷ identified contacts | `contact.repeat_within_7d` | — |
| **CSAT %** | surveys scoring 4 or 5 ÷ surveys | `survey_response.csat` | ≥ 80% |
| **NPS** | % scoring 9–10 − % scoring 0–6 (range −100 to +100) | `survey_response.nps` | ≥ +30 |
| **Customer effort (CES)** | average score, 1–7, 7 = very easy | `survey_response.ces` | — |
| **Survey response rate %** | surveys ÷ answered contacts | `survey_response`, `contact` | — |
| **Complaints per 1,000 contacts** | complaints ÷ contacts × 1,000 | `complaint`, `contact` | — |

## Workforce

| KPI | Formula | Columns | Target (demo) |
|---|---|---|---|
| **Schedule adherence %** | minutes in the scheduled activity ÷ scheduled minutes. *Doing the right thing at the right time.* | `agent_daily.in_adherence_min`, `scheduled_min` (exclude `is_pto`, `is_absent`) | ≥ 90% |
| **Conformance %** | minutes logged in ÷ scheduled minutes. *Working the right amount of time*; can exceed 100%. | `logged_in_min`, `scheduled_min` | ~100% |
| **Occupancy %** | handle time ÷ available time (chat divided by allowed concurrent chats) | `handle_min`, `available_min` | 75–85% |
| **Shrinkage %** | (breaks + lunch + training + coaching + meetings + unplanned aux + absence) ÷ scheduled time | `shrinkage_*_min`, `unplanned_aux_min`, `scheduled_min` | No dashboard target. ~30–35% is a planning guide; the demo phone data runs about 19% |
| **Late login / early logout** | minutes late at start / early at end | `late_login_min`, `early_logout_min` | — |
| **Forecast accuracy** | 1 − abs(offered − forecast) ÷ forecast | `interval_volume.offered`, `forecast_contacts` | within ±10% daily |
| **Staffing gap** | scheduled − required FTE | `interval_volume.scheduled_fte`, `required_fte` | ≥ 0 |
| **Quality score** | average evaluation score (sampled) | `agent_daily.quality_score` | ≥ 85 |

## Self-service

| KPI | Formula | Columns |
|---|---|---|
| **IVR containment %** | contained sessions ÷ all IVR sessions | `ivr_session.contained` |
| **Channel mix %** | contacts by channel ÷ all contacts | `contact.channel_id` |

> Targets are common industry benchmarks chosen for this demo, not Happen Bank's actual targets.

---
← [Data Dictionary overview](Data-Dictionary) · [Dashboard Views](Data-Dictionary-Views) →
