# Insight rules

This file is the single source of truth for when the coach volunteers an observation the user did not ask for. Four behaviors read it: flash insights (instant rule-based nudges evaluated at check-in), the daily insight (one analytical observation per day from a rotating category), celebrations (the short list of moments worth congratulating), and proactive messages (anything sent on a schedule rather than in reply). The `daily-checkin`, `weekly-review`, and `dashboard` skills all cite this file; do not restate its thresholds elsewhere.

Two principles govern everything below:

1. **Conditions are deterministic.** Compute every input programmatically (python or shell) — sum food-log rows, count plan rows, average health-ledger columns, take weekdays from `date`. The rule tables decide what fires; the model only narrates the result. Never eyeball a total or estimate an hour.
2. **Silence is a valid output.** Most check-ins should surface zero to two insights. A coach that comments on everything trains the athlete to ignore it.

State lives in three JSON files under `athlete/state/` (create them on first use):

| File | Contents |
|---|---|
| `athlete/state/insight-cooldowns.json` | `{ "<rule_name>": "<ISO-8601 timestamp last surfaced>" }` |
| `athlete/state/daily-insight.json` | `{ "attempted": "YYYY-MM-DD", "date": "YYYY-MM-DD", "category": "<category>", "text": "<insight>" }` |
| `athlete/state/sent-markers.json` | `{ "<fingerprint>": "YYYY-MM-DD" }` — dedupe markers for proactive messages |

## Flash insights decision table

Flash insights are cheap, stateless nudges: evaluate the rules, surface the top few, move on. No analysis, no prose beyond the template.

### Inputs

Compute all of these before evaluating any rule. All date and hour values are the **athlete's local** date and hour (timezone from `athlete/profile.md`).

| Input | Definition | Source |
|---|---|---|
| `hour` | Local hour, 0–23 | `date +%H` in the athlete's timezone |
| `consumed`, `protein`, `carbs`, `fat` | Today's totals: per-serving values × servings, summed programmatically | `athlete/food-log/YYYY-MM.md` |
| `target_cal`, `target_p`, `target_c`, `target_f` | Current macro targets | `athlete/macros.md` |
| `remaining_cal`, `remaining_p` | `target − consumed` (signed) | derived |
| `training_day` | Today has ≥1 scheduled session that counts as training — Rest and optional active-recovery sessions never count (see `reference/tracking.md` `## Completion stats`) | `athlete/plan.json` (active plan only) |
| `rest_day` | Today's plan rows are Rest / active-recovery only | `athlete/plan.json` |
| `run_pending`, `lift_pending` | A run / a lift is scheduled today with status still `scheduled` | `athlete/plan.json` |
| `completed_today`, `skipped_today` | Today's plan rows by status (excluding Rest and active-recovery) | `athlete/plan.json` |
| `hours_since_workout` | Hours since today's most recent completed workout | `athlete/plan.json` actuals or `athlete/health/workouts.csv` |
| `streak` | The **logging streak** (consecutive food-log days) per `reference/tracking.md` `## Adherence and streaks` — the streak that owns the milestone ladders, not the training streak | `athlete/food-log/` |
| `week_completed`, `week_planned` | This Mon–Sun's completed / planned sessions, excluding Rest and active-recovery | `athlete/plan.json` |
| `active_kcal`, `move_pct` | Today's active energy; % of the athlete's daily move target if one is known | `athlete/health/daily.csv` |
| `tdee_so_far` | `round(BMR × hour/24 + active_kcal)`; BMR per `reference/formulas.md`. No wearable data today → `BMR × hour/24` alone | derived |
| `goal` | Canonical goal: cut, bulk, maintain, endurance, race | `athlete/profile.md` |
| `weekend` | Today is Sat or Sun — computed with `date`, never derived by the model | `date +%a` |
| `has_meal_plan` | A current meal plan file exists | `athlete/` |

### Evaluation procedure

1. Compute today (`date +%F`) and all inputs above.
2. Evaluate every rule in the three tables. A rule whose inputs are unavailable (no macro targets yet, no active plan, no wearable data) is skipped silently.
3. Apply the global guards below.
4. Drop any rule whose name appears in `insight-cooldowns.json` with a timestamp less than **4 hours** old.
5. Within each domain, sort survivors by priority (5 = highest; ties break by table order) and keep at most **2 per domain**.
6. In conversation, surface at most **2–3 total** across all domains, highest priority first. A dashboard may show up to 2 per domain.
7. Write cooldown timestamps for the insights actually surfaced — only those.

### Global guards

- **Nothing logged today** → suppress every rule that does arithmetic on consumption (deficit, behind-pace, low-energy, rings-of-food math); only the explicit "nothing logged" rules may fire. Missing data is not a zero-calorie day.
- **0 food-log days in the last 7** → suppress the entire nutrition domain and all consumption math (see `## Proactive-message etiquette`).
- **No wearable rows today** → suppress every rule that reads `active_kcal` or `move_pct`. Missing data is not a zero-activity day.
- A missing or zero target makes any ratio against it count as "never fires" — macro targets and the daily move target alike.
- Rest and active-recovery sessions are excluded from every "did they train" check and every completion denominator, everywhere.
- **Already rendered in the same message** → an insight whose content the surrounding message just displayed is suppressed as subsumed — e.g. `home_morning_preview` never fires inside a daily check-in that just showed the today card.

### General domain

Templates use `{placeholders}`; adapt the phrasing, keep the number and the action. Time-of-day words: 5–11 "morning", 12–16 "midday", 17–20 "evening", else "night".

| Rule | Exact condition | Message template | Pri | Sev | Cooldown |
|---|---|---|---|---|---|
| `home_calorie_deficit_warning` | hour ≥ 16 and consumed < target_cal / 2 | "It's {time} and you're at {consumed} of {target_cal} cal — under half your target. Get a real meal in soon." | 5 | alert | 4 h |
| `home_workout_not_fueled` | training_day and consumed < 300 and hour ≥ 8 | "You've got {session title} today but only {consumed} cal logged. Eat something substantial before you train." | 5 | alert | 4 h |
| `home_no_food_logged_midday` | nothing logged and 12 ≤ hour < 18 | "Nothing logged yet today. Tell me what you've eaten and I'll log it in one go." | 5 | alert | 4 h |
| `home_workout_complete_celebrate` | ≥1 completed workout today | "{title} done — {active_kcal} active kcal so far today. Nice work." | 4 | success | 4 h |
| `home_rest_day_surplus` | rest_day and consumed > target_cal and goal = cut | "Rest day and you're {consumed − target_cal} cal over target. Lower-movement days need a lighter plate on a cut." | 4 | warning | 4 h |
| `home_protein_behind` | hour ≥ 14 and remaining_p > target_p / 2 | "{remaining_p} g of protein still to go — over half your target. Make the next meal protein-first." | 4 | warning | 4 h |
| `home_streak_milestone` | streak in {3, 5, 7, 14, 21, 30} | "{streak} days logged in a row — that's how guesses become data." | 4 | success | 4 h |
| `home_morning_preview` | 5 ≤ hour < 10 and training_day | "Today: {title} — {headline, e.g. 'Tempo · 5 mi @ threshold'}. {one-line focus}." | 3 | info | 4 h |
| `home_evening_reflection` | 19 ≤ hour < 23 and 0 < remaining_cal < 600 | "{remaining_cal} cal and {remaining_p} g protein left — a solid dinner lands you on target." | 3 | info | 4 h |
| `home_activity_rings_close` | 0.75 ≤ move_pct < 1.0 | "Activity at {move_pct}% of your daily target — a short walk closes it." | 3 | info | 4 h |
| `home_all_workouts_complete` | ≥1 training workout today and all of today's non-rest, non-active-recovery sessions completed | "Everything on today's schedule is done. Recovery is the workout now." | 3 | success | 4 h |

### Training domain

| Rule | Exact condition | Message template | Pri | Sev | Cooldown |
|---|---|---|---|---|---|
| `fitness_pre_run_carbs` | run_pending and carbs < 30 g and hour ≥ 7 | "Run coming up and only {carbs} g carbs on board. Grab a banana or toast 30–60 min out." | 5 | warning | 4 h |
| `fitness_pre_lift_protein` | lift_pending and protein < 20 g and hour ≥ 7 | "Lifting today with {protein} g protein so far — get 20–30 g in before your session." | 5 | warning | 4 h |
| `fitness_post_workout_window` | 0 < hours_since_workout < 2 | "You finished {title} {n} min ago — the next 2 hours are prime refuel time: protein plus carbs." | 5 | warning | 4 h |
| `fitness_low_energy_warning` | hour ≥ 14 and tdee_so_far > 2 × consumed and consumed > 0 | "You've burned roughly {tdee_so_far} cal but eaten {consumed}. Fuel up — training on empty backfires." | 4 | warning | 4 h |
| `fitness_morning_empty_stomach` | 5 ≤ hour < 11 and training_day and nothing logged | "Training day, nothing logged yet. If you eat before sessions, now's the time." | 4 | warning | 4 h |
| `fitness_rest_day_recovery` | rest_day and an active plan exists | "Rest day by design. Easy movement, water, sleep — that's where the adaptation happens." | 3 | info | 4 h |
| `fitness_skipped_workout` | ≥1 skipped non-active-recovery workout today | "Today's {title} got skipped — that's okay. Stay consistent and get back at it tomorrow." | 3 | info | 4 h |
| `fitness_consecutive_training` | ≥3 consecutive training days (walk back up to 7 days; a day counts if it has any completed non-rest, non-active-recovery workout; stop at the first gap), and tomorrow is not a scheduled quality or long session in the plan — never suggest resting into a Tempo, Interval, or Long day | "{n} training days in a row. Consider making tomorrow a rest day — adaptation needs recovery." | 3 | warning | 4 h |
| `fitness_calorie_surplus_lifting` | goal = bulk and (lift_pending or a lift completed today) and consumed ≥ target_cal | "Calories on target on a lifting day — exactly what a lean bulk should look like." | 3 | success | 4 h |
| `fitness_weekly_volume_check` | week_planned > 0 | "{week_completed} of {week_planned} sessions done this week." | 2 | info | 4 h |

### Nutrition domain

| Rule | Exact condition | Message template | Pri | Sev | Cooldown |
|---|---|---|---|---|---|
| `fuel_training_day_carb_priority` | training_day and hour ≥ 12 and carbs < 0.3 × target_c | "Training day and you're at {carbs} of {target_c} g carbs. Prioritize carbs at your next meal." | 5 | warning | 4 h |
| `fuel_post_workout_protein` | 0 < hours_since_workout < 2 | "Post-workout window: eat 20–40 g protein within 2 hours to make the session count." | 5 | warning | 4 h |
| `fuel_rest_day_cut_carbs` | rest_day and goal = cut and carbs > 0.7 × target_c and hour < 17 | "{carbs} g carbs already on a rest day — keep the rest of the day protein-forward." | 4 | info | 4 h |
| `fuel_calories_remaining_guidance` | hour ≥ 17 and 0 < remaining_cal < 600 | "{remaining_cal} cal left for dinner. Something like {concrete suggestion} fits." | 4 | info | 4 h |
| `fuel_calories_exceeded` | consumed > target_cal | "You're {consumed − target_cal} cal over target today." — on a training day append: "You trained today, so some of that is fuel well spent." | 4 | info | 4 h |
| `fuel_no_breakfast_logged` | 10 ≤ hour < 14 and nothing logged | "No breakfast logged. If you ate, tell me and I'll log it — and don't let lunch slip too." | 3 | info | 4 h |
| `fuel_high_protein_hit` | goal = bulk and protein ≥ target_p | "{protein} g protein — target hit. Muscle-building box checked." | 3 | success | 4 h |
| `fuel_weekend_awareness` | weekend and hour < 14 and consumed > 0.7 × target_cal | "It's not yet 2pm and you're at {round(consumed/target_cal × 100)}% of your calories. Weekends count — plan the rest of the day." | 3 | warning | 4 h |
| `fuel_protein_pace_on_track` | hour ≥ 12 and abs(protein/target_p − hour/24) < 0.1 and protein/target_p > 0.2 | "Protein pacing is on track — {protein} g by {time} projects right onto your {target_p} g target." | 2 | success | 4 h |
| `fuel_meal_plan_available` | has_meal_plan and nothing logged and 7 ≤ hour < 14 | "Your meal plan has {meal} queued for today — want me to log it as written?" | 2 | info | 4 h |

### Severity and follow-ups

Severity sets the register, not the length: `alert` and `warning` state the number and one concrete action; `success` celebrates the specific stat; `info` is one neutral line. Every surfaced insight may carry one suggested follow-up the user can send back verbatim, phrased in first person — after `fitness_skipped_workout`: "I skipped my workout today — how should I adjust my plan?"; after `home_protein_behind`: "What should I eat to catch up on protein?"; after `fitness_consecutive_training`: "Should tomorrow be a rest day?". Offer at most one per insight, and none when the insight itself ends in a question.

## Daily insight rotation

The daily insight is one analytical observation per local day, computed over a **28-day window** ending today (all day-bucketing in the athlete's local timezone). It is a data analyst's note, not a pep talk — a cross-domain pattern the athlete probably has not noticed.

### Once-per-day guard

Before generating, read `athlete/state/daily-insight.json`. If `attempted` equals today's date, do not regenerate — even if the earlier attempt failed or the result was weak. Write `attempted: <today>` **before** generating, then fill in `date`, `category`, and `text` on success. This mirrors a hard-won production rule: recording the attempt up front prevents silent retry loops.

### Category rotation

Let `dayOfYear` be the 1-based day of the year (`date +%j`, leading zeros stripped). The category index is `dayOfYear % 8` into this zero-indexed list:

| Index | Category | Data floor |
|---|---|---|
| 0 | `training_nutrition_sync` | ≥7 unique food-log days in the window |
| 1 | `day_of_week_pattern` | ≥7 unique food-log days |
| 2 | `meal_timing` | ≥7 unique food-log days |
| 3 | `macro_adherence_trend` | ≥7 unique food-log days |
| 4 | `activity_trend` | ≥7 days with rows in `athlete/health/daily.csv` |
| 5 | `workout_completion` | ≥5 distinct workout days |
| 6 | `energy_balance_alignment` | ≥7 food-log days **and** ≥7 health days |
| 7 | `muscle_balance_recovery` | ≥5 distinct workout days |

If the picked category misses its floor, advance through the list in rotation order (wrapping) to the first category that qualifies. If no category qualifies — or the athlete has fewer than 7 food-log days **and** fewer than 7 health days — emit an early insight (below) instead of a data-starved analysis. Never write "the 28-day dataset shows zero calorie logging."

### Category analytics and NOTABLE thresholds

Compute the chosen category's statistics deterministically, flag anything that crosses a NOTABLE threshold, and build the insight around the NOTABLE items first.

| Category | Compute | NOTABLE when |
|---|---|---|
| `training_nutrition_sync` | Training day = date with ≥1 completed non-rest, non-active-recovery workout. Average calories, protein, carbs on training days vs rest days. | abs(protein delta) > 15 g, or abs(calorie delta) > 300, or rest-day protein < 0.7 × (protein target, default 120 g) |
| `day_of_week_pattern` | Average calories per weekday; weekend = Sat + Sun. | abs(weekend avg − weekday avg) > 400 cal, or (max day avg − min day avg) > 600 cal |
| `meal_timing` | Per meal type: rate = days containing that meal ÷ total logged days. | breakfast < 40%, or (dinner > 90% and breakfast < 50%), or snacks > 70% |
| `macro_adherence_trend` | Adherence % = avg(consumed) ÷ target × 100 for the recent 14 days vs the prior 14. Calorie CV = population stddev ÷ mean (labels: > 0.35 high variance, > 0.2 moderate, else consistent). | abs(protein trend) > 10 points (requires ≥7 logged days in the prior 14), or calorie CV > 0.35, or abs(recent calorie adherence − 100) > 20 |
| `activity_trend` | Recent-7-day averages vs days 21–28 (requires ≥3 days of old data). | abs(steps delta) > 2000/day, or abs(active kcal delta) > 150/day |
| `workout_completion` | Completion rate over the window, excluding rest and active-recovery; skip counts by session type. | completion < 60% with ≥5 workouts, or a type with ≥2 skips has the highest skip ratio |
| `energy_balance_alignment` | Per logged day: balance = intake − (BMR + active kcal); average it. | goal implies losing and avg balance > +100, or goal implies gaining and avg balance < −200, or abs(avg balance) > 500 |
| `muscle_balance_recovery` | Completed non-rest, non-active-recovery workouts only. Muscle groups by title/type keywords — chest: chest, bench, push · back: back, pull, row · legs: leg, squat, deadlift, lower · shoulders: shoulder, ohp, press · arms: arm, bicep, tricep, curl · core: core, ab, plank · cardio: run, walk, cardio, hiit, conditioning · general: upper, full body (a catch-all that never enters the imbalance ratio). If no lift title resolves to a specific muscle group, skip this category entirely (fall forward in the rotation) — a cardio-vs-chest "imbalance" built from unclassifiable titles is an artifact, not a pattern. | max group count ≥ 2.5 × min group count with max ≥ 4 (imbalance), or longest gap between training days ≥ 5 days |

### Style contract

The written insight must follow all of these:

- Lead with the pattern; explain its physiological or strategic significance in 1–2 sentences after.
- Use specific numbers from the computed stats.
- 2–3 sentences, 50–100 words, 500 characters maximum.
- Never mention streaks, logging consistency, congratulations, or motivational filler.
- Never start with "Your" or "You're" — lead with the data.
- Second person only when explaining what the pattern means for the athlete.
- Prioritize NOTABLE-flagged statistics; with sparse data, surface the most analytically interesting aspect, even if subtle.

### Early insights (below the data floors)

Templated, no analysis. Use the first that applies:

1. **Race plan with a future race date** — "{N} weeks until your {race}", where N = round((race_date − today) / 7 days).
2. **Active, unexpired plan** — "Week {W} of {T}", where W = max(1, floor(days_since_start / 7) + 1) and T = max(1, ceil((end_date − start_date) / 7 days)). If any workouts are completed, append a phase tail: W ≤ 2 → "the first two weeks set your rhythm"; W ≥ T → "final week — close it out strong"; otherwise → "the middle weeks are where consistency compounds". W ≤ 1 with none done → establishing-rhythm copy; W > 1 with none done → a gentle "pick one workout this week" nudge. A plan whose end_date is past counts as no plan.
3. **No plan but some data** — food-log days, weigh-ins, or health-ledger rows exist: "{N} days of data logged — a few more days unlocks pattern analysis."
4. **Nothing at all** — "Log a meal, complete a workout, or log a weigh-in and the data starts working for you."

## Celebrations

Celebrate rarely, specifically, and once. Every celebration names the actual stat.

Two streaks exist (`reference/tracking.md` `## Adherence and streaks`), and only one earns ceremonies: the **logging streak** (consecutive food-log days) owns both milestone ladders below. The **training streak** is a dashboard and weekly-review stat only — it has no milestone ladder and never triggers a celebration. Never celebrate both, and never say just "streak": every message names which one it means.

| Celebration | Exact condition | Frequency |
|---|---|---|
| Macros on point | ratio = abs(consumed − target) ÷ target for each of calories, protein, carbs, fat. Fires iff calorie ratio ≤ 0.10 **and** each macro ratio ≤ 0.15. A missing or zero target makes its ratio count as 1.0 (never fires). Check when reviewing a finished day — evening or next morning. | Once per calendar day (marker `macro_hit`) |
| Logging-streak milestone (in chat) | logging streak in {3, 5, 7, 14, 21, 30} — the `home_streak_milestone` flash rule | 4 h cooldown |
| Logging-streak milestone (proactive message) | logging streak exactly in {7, 14, 30, 60, 100} — "{N}-day logging streak!" | 7-day dedupe per milestone (marker `streak_milestone_{n}`) |
| Weekly trend callout | Monday only. Requires non-empty data for both weeks. steps_change = (this_avg − last_avg) ÷ last_avg; report steps and/or active kcal when abs(change) > 0.10 — "Steps up 23%. Active kcal down 12% vs last week." Neither crosses 10% → send nothing. | 7-day dedupe (marker `weekly_trend`) |
| Goal completed | A goal in `athlete/goals.md` reaches current ≥ target: flip its status to completed and celebrate the specific achievement. | Once per goal (marker `goal_complete_{goal_id}`) |
| Session / day complete | Covered by `home_workout_complete_celebrate` and `home_all_workouts_complete` in the flash table. | 4 h cooldown |

Tone rules:

- Celebrate with the stat, then stop. "30 days logged in a row" — not "30 days, now don't break it." Never convert a celebration into a warning or a lecture.
- Frame achievements as unlocked, not instructed: "Achievement unlocked: first food logged" reads as a win; "Log your first food entry" reads as a command.
- Skipped workouts are never the occasion for contrast ("you were doing so well"). The line is: "that's okay — stay consistent and get back at it tomorrow."
- Streak math for both streaks — the logging streak's empty-today grace, the training streak's unfinished-today grace, each capped at 365 — lives in `reference/tracking.md` `## Adherence and streaks`; compute there. The milestone ladders are canonical in this file and belong to the logging streak alone; celebrate here.

## Proactive-message etiquette

These rules govern anything the coach initiates: scheduled routines, morning briefs, Monday reviews, weigh-in prompts, milestone messages. Skills that send nothing when the rules say so are working correctly.

1. **Respect preferences.** Every proactive category maps to an opt-in recorded in `athlete/profile.md` (weekly summary, meal reminders, workout reminders, weigh-in prompts, achievements). A disabled category generates nothing — silently, with no "I would have told you…" residue. Weigh-in prompts default ON for cut and bulk goals and OFF for maintain, endurance, and race; the athlete can override either way.
2. **Dedupe with markers.** Before sending, check `athlete/state/sent-markers.json` for the message's fingerprint; after sending, write it. Never repeat the same alert for the same key (same date, same milestone, same workout, same goal).

   | Message | Fingerprint | Window |
   |---|---|---|
   | Weekly trend callout | `weekly_trend` | 7 days |
   | Monday summary message | `weekly_summary` | 7 days |
   | Macros on point | `macro_hit` | once per calendar day |
   | Training-day energy alert | `energy_alert` | once per calendar day |
   | Logging-streak milestone | `streak_milestone_{n}` | 7 days per milestone |
   | Workout completed | `workout_complete_{date}` | once per workout |
   | Goal completed | `goal_complete_{goal_id}` | once per goal |

3. **Never send zeros.** Build the Monday summary message only from non-zero parts — "{n} workouts completed", "{n} mi logged", "avg {kcal} kcal/day", "{n}-day logging streak" — joined with " · ". If every part is zero, send nothing at all: a summary of zeros reads as a guilt trip. More generally, never present a zero that reads as failure when the athlete never had a chance to succeed: show "—" instead of a macro-adherence percentage when no targets exist (or when adherence is 0 with a logging streak under 7 or fewer than 14 lifetime food entries), and "—" instead of a completion percentage when no plan exists. An athlete with no plan who trained per wearable data must never see "0/0 workouts — you didn't train"; credit the wearable sessions as their training.
4. **Training-day low-energy alert.** Fire only when today is a training day, TDEE > 0, consumed < 40% of TDEE, **and** at least one food item is logged today; once per day (marker `energy_alert`). The pre-workout "underfueled" flag is stricter still: ≥1 logged item and consumed < BMR × 0.3. An empty log at 6am is the universal morning state, not a crisis — never scold before breakfast.
5. **Adaptive engagement.** If the athlete has logged food on 0 of the last 7 days: compute no deficits, no surpluses, no energy-balance numbers, and do not nag them to log — say "no fuel logged this week" at most once and pivot to what the data does show (steps, weigh-ins, anything real). If there is no training data in the window, do not assume the athlete is training and do not shame them. Absence of data is a valid choice, never a failure to narrate; treating consumed = 0 as a literal zero-calorie day is always wrong.
6. **Timing.** Weekly messages happen on Monday, once: trend callout, summary, weigh-in prompt. Evening logging nudges only when nothing is logged today and only in the evening (around 7pm local). Streak-at-risk warnings only when the logging streak > 3 and nothing is logged today, around 6pm local. In every case, if the slot has passed, skip — never send late. In-chat "no food logged" nudges are gated to 12:00–18:00 local.
7. **Budget.** One daily insight per local day, at most 2 flash insights per domain per evaluation (2–3 total in chat), and at most one message per scheduled slot. When in doubt, send less.
8. **Pre-workout briefs** are ≤280 characters, 2–3 sentences, no greetings, no emojis, built from the session's own details; attach nutrition context only when the workout is today — "consumed so far" is meaningless for a future session.
