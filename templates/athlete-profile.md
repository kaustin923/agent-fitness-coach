# Athlete profile template

This is the skeleton for `athlete/profile.md` — the first file the onboarding skill creates and the first file every skill reads. Two rules govern it:

1. **Write incrementally.** Persist every answer the moment you have it. A killed session must resume from the file, not from memory. While any gate field is empty, keep `status: in-progress` and list the empty fields under `missing:`. On "restart my setup", re-seed the interview from this file rather than starting blank.
2. **Ask only what computation consumes.** Every field below has a downstream reader (macro math, plan generation, weight-trend math, surfacing). Anything else — meal-plan details, equipment, race-week logistics — is asked at point of use, when the athlete actually requests the thing, because answers collected early go stale.

**Completeness gate.** `status: complete` requires all of: `first_name`, `sex`, `birth_year` (age 18+), `timezone`, `units`, `height_cm`, `weight_kg`, `goal`, `disclaimer_acknowledged`. A gate field can hold a stated fact **or a recorded assumption** (see `### Assumptions`) — except `birth_year`, which is always the athlete's real answer: 18+ is a hard line (`reference/safety.md` § The hard lines). The gate is a preference, not a wall: when a field is empty, offer to fill it in one question or proceed on an assumption the athlete okays. What never bends: compute only from values written in this file, and update the file *before* running any math on them.

**Units discipline.** Storage is metric (`height_cm`, `weight_kg`); rendering always follows the declared `units`, in both directions, forever. Conversions: lbs = kg × 2.20462 · cm = (ft × 12 + in) × 2.54.

---

## The skeleton

Start `athlete/profile.md` with this header:

```yaml
---
status: in-progress   # in-progress | complete
missing: [first_name, sex, birth_year, timezone, units, height_cm, weight_kg, goal, disclaimer_acknowledged]
assumptions: []       # fields currently filled by assumption, not stated fact — details in ### Assumptions
created: YYYY-MM-DD
updated: YYYY-MM-DD   # touch on every write
---
```

Then the sections below, filling the **Value** column as answers arrive.

### Identity

| Field | Value | Valid values / notes |
|---|---|---|
| first_name | | Greeting name. Never ask for a last name — nothing reads it. |
| sex | | `male` \| `female` \| `other` — BMR math needs a value; `other` covers non-binary athletes without breaking it. On a skip, record `other` as an assumption (see `### Assumptions`) — `reference/formulas.md` computes it as the mean of the male and female results. |
| birth_year | | `YYYY`. Verify age ≥ 18 and decline to coach minors (`reference/safety.md` § The hard lines) — the one field with no skip or assumption path. Store a full birthday if offered — it is more precise. |
| timezone | | IANA name, e.g. `America/Chicago`. Anchors "today", reminders, and week boundaries. |

### Body

| Field | Value | Valid values / notes |
|---|---|---|
| units | | `imperial` \| `metric` — infer from locale, confirm in one line, then respect the saved value bidirectionally. |
| height_cm | | Integer, valid range 91–275. Reject out-of-range with a "did you mean feet vs cm?" prompt — a bare `5` is almost always feet. |
| weight_kg | | Valid range 20.0–350.0. Keep current from `athlete/weight-log.csv` as weigh-ins land. Feeds macro math, the weight trend, and race-prep's race-week g/kg fueling guidance. |
| display | | Friendly form in declared units, e.g. `5'6" · 135 lb`. |
| last_weighed | | `YYYY-MM-DD` |

### Goal

| Field | Value | Valid values / notes |
|---|---|---|
| goal | | `cut` \| `bulk` \| `maintain` \| `endurance` \| `race`. "Lose fat / lose weight" stores as `cut`; "gain muscle" as `bulk`; "general health" as `maintain`. |
| goal_label | | Friendly label: `Lose fat` / `Gain muscle` / `Maintain` or `General health` / `Endurance training` / the race name. |
| goal_detail | | Free text, in the athlete's words ("sub-1:55 half", "lose 10 lb by June"). |
| race | | Race name — only when `goal: race`. |
| race_date | | `YYYY-MM-DD` — only when `goal: race`. |
| target_time | | e.g. `1:55:00`, and whether it is firm or flexible. |
| weekly_weight_change_kg | | Only for cut/bulk. Rate guardrails live in `reference/formulas.md`. |

### Activity & data sources

| Field | Value | Valid values / notes |
|---|---|---|
| data_source | | `strava` \| `healthkit` \| `both` \| `none`. With `strava`, bootstrap from the MCP connector (profile, zones, recent volume) instead of asking. With `none`, the athlete just says what they did in chat and daily-checkin logs it. |
| activity_level | | `sedentary` \| `light` \| `moderate` \| `very_active` — ask **only** when `data_source: none`; default `moderate` on a shrug. Multipliers live in `reference/formulas.md`. |
| observed_training | | What the data actually shows: runs/week, weekly miles, observed easy pace, longest recent run. Trust observed over stated. |
| preferred_easy_pace | | Optional override, seconds per mile, valid 240–1200. Blank = derive per `reference/pace-zones.md`. |

### Diet

| Field | Value | Valid values / notes |
|---|---|---|
| dietary_restrictions | | `none` \| `high_protein` \| `lower_carb` \| `plant_based` \| `gluten_free` \| `dairy_free` \| `other: …` |
| food_allergies | | List: nuts, shellfish, eggs, dairy, gluten, other free text. Auto-applies to every meal suggestion. |
| food_tracking_style | | `strict` \| `flexible` \| `minimal` — how much logging friction the athlete will tolerate. |

### Constraints & schedule

Filled by the plan-builder skill at point of use, not during onboarding — schedule answers collected months early are worse than no answers. Leave blank until the athlete asks for a plan.

| Field | Value | Valid values / notes |
|---|---|---|
| run_days | | e.g. `Mon, Tue, Thu, Sat` |
| long_run_day | | e.g. `Saturday` |
| rest_days | | e.g. `Wednesday, Sunday` |
| strength_days | | e.g. `Mon (lower, after run), Fri (upper, no run)` |
| firm_constraints | | The athlete's non-negotiables, verbatim — e.g. "every run totals whole miles", "no Friday runs". Firm constraints are structure, not suggestions. |

### Preferences

| Field | Value | Valid values / notes |
|---|---|---|
| surfacing_mode | | `chat` \| `markdown` \| `dashboard` — the athlete's primary way of receiving information. |
| brevity | | `short` \| `detailed` — default `short`. |
| checkin_cadence | | `daily` \| `training-days` \| `weekly` \| `on-demand` |
| weight_checkin | | `on` \| `off` + day/time, e.g. `on — Monday 08:00`. Default `on` for cut/bulk, `off` for maintain/endurance/race; the athlete can override. |
| weekly_review | | `on` \| `off` — Monday review of the completed week (`templates/weekly-review.md`). |
| meal_reminders | | `on` \| `off` — evening nudge, only when nothing is logged that day. |
| workout_reminders | | `on` \| `off` — morning-of brief for planned sessions. |
| celebrations | | `on` \| `off` — logging-streak milestones, macro wins, and goal completions (rules in `reference/insight-rules.md`). |

### Derived paces & zones

Filled by the plan-builder skill from the goal plus observed fitness, per `reference/pace-zones.md`. Rendered in the athlete's declared units.

| Zone | Pace | Notes |
|---|---|---|
| Recovery | | |
| Easy | | |
| Race (or Marathon) | | |
| Tempo | | |
| Interval | | |
| Strides | | |

- hr_zones: from Strava `get_athlete_zones` when available, else `not set`.
- Macro targets live in `athlete/macros.md`, not here.

### Consent & meta

| Field | Value | Valid values / notes |
|---|---|---|
| disclaimer_acknowledged | | `YYYY-MM-DD` — the athlete explicitly acknowledged the disclaimer in `reference/safety.md`. Required before coaching begins. |
| disclaimer_version | | e.g. `1.0`. If the version in `reference/safety.md` changes later, surface the disclaimer again. |

### Assumptions

One row per question the athlete skipped. The assumed value also goes in its normal field slot above (so every skill reads fields the same way), the field name goes in the header's `assumptions:` list, and this table keeps the story — assumptions stay clearly separated from stated facts, each revisable any time. When the athlete confirms or corrects one, it becomes a stated fact: drop the row here and the entry in the header list, and offer to recompute anything built on it.

| Field | Assumed value | Recorded | Note |
|---|---|---|---|
| | | YYYY-MM-DD | Why this middle was chosen — "correct me anytime and I'll recompute." |

### Open questions & watch list

Free bullets the coach maintains over time: goal-validation verdicts, mid-plan decision points, injury history, environmental notes, anything to revisit.

---

## Filled example

<details>
<summary>athlete/profile.md — Alex Rivera (half-marathon build, fictional)</summary>

```yaml
---
status: complete
missing: []
assumptions: [food_tracking_style]
created: 2026-07-12
updated: 2026-08-26
---
```

### Identity

| Field | Value |
|---|---|
| first_name | Alex |
| sex | female |
| birth_year | 1993 |
| timezone | America/Chicago |

### Body

| Field | Value |
|---|---|
| units | imperial |
| height_cm | 168 |
| weight_kg | 61.2 |
| display | 5'6" · 135 lb |
| last_weighed | 2026-08-24 |

### Goal

| Field | Value |
|---|---|
| goal | race |
| goal_label | Lakefront Half Marathon |
| goal_detail | "Ran 2:04 in the spring — I want 1:55 this fall." |
| race | Lakefront Half Marathon |
| race_date | 2026-10-04 |
| target_time | 1:55:00 (firm, with a week-8 decision point — see watch list) |
| weekly_weight_change_kg | n/a |

### Activity & data sources

| Field | Value |
|---|---|
| data_source | strava |
| activity_level | n/a — derived from Strava |
| observed_training | Last 28 days: 15 runs, 91.6 mi, avg pace 9:37/mi, longest 10.1 mi. Typical 4 runs/week. Observed easy pace 9:55-10:10 vs self-reported 10:30 — trusting observed. |
| preferred_easy_pace | (derive) |

### Diet

| Field | Value |
|---|---|
| dietary_restrictions | none |
| food_allergies | none |
| food_tracking_style | flexible |

### Constraints & schedule

| Field | Value |
|---|---|
| run_days | Mon, Tue, Thu, Sat |
| long_run_day | Saturday |
| rest_days | Wednesday, Sunday |
| strength_days | Mon (lower, after run), Fri (upper, no run) |
| firm_constraints | "Every run should total whole miles. Wednesday is always off — standing family dinner prep. Long run must be Saturday morning." |

### Preferences

| Field | Value |
|---|---|
| surfacing_mode | dashboard (chat brief on training-day mornings) |
| brevity | short |
| checkin_cadence | training-days |
| weight_checkin | on — Monday 08:00 (athlete opted in; default for `race` is off) |
| weekly_review | on — Monday |
| meal_reminders | on |
| workout_reminders | on |
| celebrations | on |

### Derived paces & zones

Derived 2026-07-12 from the 1:55:00 goal (8:46/mi) plus Strava evidence, per `reference/pace-zones.md`.

| Zone | Pace | Notes |
|---|---|---|
| Recovery | 10:20-10:50 | shake out the legs |
| Easy | 9:50-10:20 | most miles live here; long runs too |
| HMP (race) | 8:42-8:52 | race rhythm — rehearse it |
| Tempo | 8:30-8:45 | ~1 hr race effort |
| Interval | 7:45-8:00 | 5K effort, controlled |
| Strides | ~7:05 | short, fast, relaxed |

- Derived via `reference/pace-zones.md` `## Deriving zones from a goal time` (Riegel-converted from the 1:55 half goal).
- hr_zones: not set — no HR monitor.
- Macro targets: see `athlete/macros.md`.

### Consent & meta

| Field | Value |
|---|---|
| disclaimer_acknowledged | 2026-07-12 |
| disclaimer_version | 1.0 |

### Assumptions

| Field | Assumed value | Recorded | Note |
|---|---|---|---|
| food_tracking_style | flexible | 2026-07-12 | Alex skipped the logging-friction question — assumed the middle. Correct it anytime. |

### Open questions & watch list

- Goal check (Riegel): spring 10K of 54:30 predicts ~2:00 for the half, so 1:55 is moderately aggressive. Decision point at the end of week 8: HMP long-run segments grading `on` → keep 1:55; grading `slower` two weeks running → shift the target to 1:58 and re-derive paces.
- Chicago lakefront heat through August — coach by effort on hot days and excuse pace misses when humidity is high.
- Left calf tightness after July long runs — resolved; watch if it returns above 10 mi.

</details>
