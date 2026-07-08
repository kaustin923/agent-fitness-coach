# Insight rules

This file is the single source of truth for when the coach volunteers an observation the user did not ask for. Four behaviors read it: flash insights (instant rule-based nudges evaluated at check-in), the daily insight (one analytical observation per day from a rotating category), celebrations (the short list of moments worth congratulating), and proactive messages (anything sent on a schedule rather than in reply). The `daily-checkin`, `weekly-review`, and `dashboard` skills all cite this file; do not restate its thresholds elsewhere.

Two principles govern everything below:

1. **Conditions are deterministic.** Compute every input programmatically (python or shell) — count plan rows, average health-ledger columns, take weekdays from `date`. The rule tables decide what fires; the model only narrates the result. Never eyeball a total or estimate an hour.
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
| `training_day` | Today has ≥1 scheduled session that counts as training — Rest and optional active-recovery sessions never count (see `reference/tracking.md` `## Completion stats`) | `athlete/plan.json` (active plan only) |
| `rest_day` | Today's plan rows are Rest / active-recovery only | `athlete/plan.json` |
| `completed_today`, `skipped_today` | Today's plan rows by status (excluding Rest and active-recovery) | `athlete/plan.json` |
| `streak` | Training streak per `reference/tracking.md` `## Adherence and streaks` | `athlete/plan.json` + `athlete/log.json` |
| `week_completed`, `week_planned` | This Mon–Sun's completed / planned sessions, excluding Rest and active-recovery | `athlete/plan.json` |
| `active_kcal`, `move_pct` | Today's active energy; % of the athlete's daily move target if one is known | `athlete/health/daily.csv` |

### Evaluation procedure

1. Compute today (`date +%F`) and all inputs above.
2. Evaluate every rule in the two tables. A rule whose inputs are unavailable (no active plan, no wearable data) is skipped silently.
3. Apply the global guards below.
4. Drop any rule whose name appears in `insight-cooldowns.json` with a timestamp less than **4 hours** old.
5. Within each domain, sort survivors by priority (5 = highest; ties break by table order) and keep at most **2 per domain**.
6. In conversation, surface at most **2–3 total** across all domains, highest priority first. A dashboard may show up to 2 per domain.
7. Write cooldown timestamps for the insights actually surfaced — only those.

### Global guards

- **No wearable rows today** → suppress every rule that reads `active_kcal` or `move_pct`. Missing data is not a zero-activity day.
- A missing or zero move target makes `move_pct` count as "never fires."
- Rest and active-recovery sessions are excluded from every "did they train" check and every completion denominator, everywhere.

### General domain

Templates use `{placeholders}`; adapt the phrasing, keep the number and the action.

| Rule | Exact condition | Message template | Pri | Sev | Cooldown |
|---|---|---|---|---|---|
| `home_workout_complete_celebrate` | ≥1 completed workout today | "{title} done — {active_kcal} active kcal so far today. Nice work." | 4 | success | 4 h |
| `home_streak_milestone` | streak in {3, 5, 7, 14, 21, 30} | "{streak} planned training days completed in a row — that's how plans become fitness." | 4 | success | 4 h |
| `home_morning_preview` | 5 ≤ hour < 10 and training_day | "Today: {title} — {headline, e.g. 'Tempo · 5 mi @ threshold'}. {one-line focus}." | 3 | info | 4 h |
| `home_activity_rings_close` | 0.75 ≤ move_pct < 1.0 | "Activity at {move_pct}% of your daily target — a short walk closes it." | 3 | info | 4 h |
| `home_all_workouts_complete` | ≥1 training workout today and all of today's non-rest, non-active-recovery sessions completed | "Everything on today's schedule is done. Recovery is the workout now." | 3 | success | 4 h |

### Training domain

| Rule | Exact condition | Message template | Pri | Sev | Cooldown |
|---|---|---|---|---|---|
| `fitness_rest_day_recovery` | rest_day and an active plan exists | "Rest day by design. Easy movement, water, sleep — that's where the adaptation happens." | 3 | info | 4 h |
| `fitness_skipped_workout` | ≥1 skipped non-active-recovery workout today | "Today's {title} got skipped — that's okay. Stay consistent and get back at it tomorrow." | 3 | info | 4 h |
| `fitness_consecutive_training` | ≥3 consecutive training days (walk back up to 7 days; a day counts if it has any completed non-rest, non-active-recovery workout; stop at the first gap) | "{n} training days in a row. Consider making tomorrow a rest day — adaptation needs recovery." | 3 | warning | 4 h |
| `fitness_weekly_volume_check` | week_planned > 0 | "{week_completed} of {week_planned} sessions done this week." | 2 | info | 4 h |

### Severity and follow-ups

Severity sets the register, not the length: `alert` and `warning` state the number and one concrete action; `success` celebrates the specific stat; `info` is one neutral line. Every surfaced insight may carry one suggested follow-up the user can send back verbatim, phrased in first person — after `fitness_skipped_workout`: "I skipped my workout today — how should I adjust my plan?"; after `fitness_consecutive_training`: "Should tomorrow be a rest day?". Offer at most one per insight, and none when the insight itself ends in a question.

## Daily insight rotation

The daily insight is one analytical observation per local day, computed over a **28-day window** ending today (all day-bucketing in the athlete's local timezone). It is a data analyst's note, not a pep talk — a cross-domain pattern the athlete probably has not noticed.

### Once-per-day guard

Before generating, read `athlete/state/daily-insight.json`. If `attempted` equals today's date, do not regenerate — even if the earlier attempt failed or the result was weak. Write `attempted: <today>` **before** generating, then fill in `date`, `category`, and `text` on success. This mirrors a hard-won production rule: recording the attempt up front prevents silent retry loops.

### Category rotation

Let `dayOfYear` be the 1-based day of the year (`date +%j`, leading zeros stripped). The category index is `dayOfYear % 4` into this zero-indexed list:

| Index | Category | Data floor |
|---|---|---|
| 0 | `activity_trend` | ≥7 days with rows in `athlete/health/daily.csv` |
| 1 | `workout_completion` | ≥5 distinct workout days |
| 2 | `weight_trend` | ≥5 weigh-ins in the window |
| 3 | `muscle_balance_recovery` | ≥5 distinct workout days |

If the picked category misses its floor, advance through the list in rotation order (wrapping) to the first category that qualifies. If no category qualifies, emit an early insight (below) instead of a data-starved analysis. Never write "the 28-day dataset shows zero workouts."

### Category analytics and NOTABLE thresholds

Compute the chosen category's statistics deterministically, flag anything that crosses a NOTABLE threshold, and build the insight around the NOTABLE items first.

| Category | Compute | NOTABLE when |
|---|---|---|
| `activity_trend` | Recent-7-day averages vs days 21–28 (requires ≥3 days of old data). | abs(steps delta) > 2000/day, or abs(active kcal delta) > 150/day |
| `workout_completion` | Completion rate over the window, excluding rest and active-recovery; skip counts by session type. | completion < 60% with ≥5 workouts, or a type with ≥2 skips has the highest skip ratio |
| `weight_trend` | Per `reference/tracking.md` `## Weight trend`: delta across the window's entries, actual weekly rate, and direction versus any active `weight_target` goal in `athlete/goals.md`. | abs(weekly rate) > 0.7 kg/week, or the direction opposes an active `weight_target` goal, or abs(delta) < 0.2 kg across ≥3 weeks of entries while a `weight_target` goal is active (plateau) |
| `muscle_balance_recovery` | Completed non-rest, non-active-recovery workouts only. Muscle groups by title/type keywords — chest: chest, bench, push · back: back, pull, row · legs: leg, squat, deadlift, lower · shoulders: shoulder, ohp, press · arms: arm, bicep, tricep, curl · core: core, ab, plank · cardio: run, cardio, hiit, conditioning. | max group count ≥ 2.5 × min group count with max ≥ 4 (imbalance), or longest gap between training days ≥ 5 days |

### Style contract

The written insight must follow all of these:

- Lead with the pattern; explain its physiological or strategic significance in 1–2 sentences after.
- Use specific numbers from the computed stats.
- 2–3 sentences, 50–100 words, 500 characters maximum.
- Never mention streaks, congratulations, or motivational filler.
- Never start with "Your" or "You're" — lead with the data.
- Second person only when explaining what the pattern means for the athlete.
- Prioritize NOTABLE-flagged statistics; with sparse data, surface the most analytically interesting aspect, even if subtle.

### Early insights (below the data floors)

Templated, no analysis. Use the first that applies:

1. **Race plan with a future race date** — "{N} weeks until your {race}", where N = round((race_date − today) / 7 days).
2. **Active, unexpired plan** — "Week {W} of {T}", where W = max(1, floor(days_since_start / 7) + 1) and T = max(1, ceil((end_date − start_date) / 7 days)). If any workouts are completed, append a phase tail: W ≤ 2 → "the first two weeks set your rhythm"; W ≥ T → "final week — close it out strong"; otherwise → "the middle weeks are where consistency compounds". W ≤ 1 with none done → establishing-rhythm copy; W > 1 with none done → a gentle "pick one workout this week" nudge. A plan whose end_date is past counts as no plan.
3. **No plan but some data** — weigh-ins or health-ledger rows exist: "{N} days of data logged — a few more days unlocks pattern analysis."
4. **Nothing at all** — "Complete a workout or log a weigh-in and the data starts working for you."

## Celebrations

Celebrate rarely, specifically, and once. Every celebration names the actual stat.

| Celebration | Exact condition | Frequency |
|---|---|---|
| Streak milestone (in chat) | streak in {3, 5, 7, 14, 21, 30} — the `home_streak_milestone` flash rule | 4 h cooldown |
| Streak milestone (proactive message) | streak exactly in {7, 14, 30, 60, 100} — "{N}-day training streak!" | 7-day dedupe per milestone (marker `streak_milestone_{n}`) |
| Weekly trend callout | Monday only. Requires non-empty data for both weeks. steps_change = (this_avg − last_avg) ÷ last_avg; report steps and/or active kcal when abs(change) > 0.10 — "Steps up 23%. Active kcal down 12% vs last week." Neither crosses 10% → send nothing. | 7-day dedupe (marker `weekly_trend`) |
| Goal completed | A goal in `athlete/goals.md` reaches current ≥ target: flip its status to completed and celebrate the specific achievement. | Once per goal (marker `goal_complete_{goal_id}`) |
| Session / day complete | Covered by `home_workout_complete_celebrate` and `home_all_workouts_complete` in the flash table. | 4 h cooldown |

Tone rules:

- Celebrate with the stat, then stop. "30 planned training days in a row" — not "30 days, now don't break it." Never convert a celebration into a warning or a lecture.
- Frame achievements as unlocked, not instructed: "Achievement unlocked: first synced run" reads as a win; "Sync your first run" reads as a command.
- Skipped workouts are never the occasion for contrast ("you were doing so well"). The line is: "that's okay — stay consistent and get back at it tomorrow."
- Streak math (walk-back with the today grace day, 365 cap) lives in `reference/tracking.md` `## Adherence and streaks` — compute there. The milestone ladders are canonical in this file; celebrate here.

## Proactive-message etiquette

These rules govern anything the coach initiates: scheduled routines, morning briefs, Monday reviews, weigh-in prompts, milestone messages. Skills that send nothing when the rules say so are working correctly.

1. **Respect preferences.** Every proactive category maps to an opt-in recorded in `athlete/profile.md` (weekly summary, workout reminders, weigh-in prompts, achievements). A disabled category generates nothing — silently, with no "I would have told you…" residue. Weigh-in prompts default ON for a `lose_weight` goal and OFF for every other goal; the athlete can override either way.
2. **Dedupe with markers.** Before sending, check `athlete/state/sent-markers.json` for the message's fingerprint; after sending, write it. Never repeat the same alert for the same key (same date, same milestone, same workout, same goal).

   | Message | Fingerprint | Window |
   |---|---|---|
   | Weekly trend callout | `weekly_trend` | 7 days |
   | Monday summary message | `weekly_summary` | 7 days |
   | Streak milestone | `streak_milestone_{n}` | 7 days per milestone |
   | Workout completed | `workout_complete_{date}` | once per workout |
   | Goal completed | `goal_complete_{goal_id}` | once per goal |

3. **Never send zeros.** Build the Monday summary message only from non-zero parts — "{n} workouts completed", "{n} mi logged", "{n}-day training streak" — joined with " · ". If every part is zero, send nothing at all: a summary of zeros reads as a guilt trip. More generally, never present a zero that reads as failure when the athlete never had a chance to succeed: show "—" instead of a completion percentage when no plan exists. An athlete with no plan who trained per wearable data must never see "0/0 workouts — you didn't train"; credit the wearable sessions as their training.
4. **Adaptive engagement.** If there is no training data in the window, do not assume the athlete is training and do not shame them — pivot to what the data does show (steps, weigh-ins, anything real). Absence of data is a valid choice, never a failure to narrate.
5. **Timing.** Weekly messages happen on Monday, once: trend callout, summary, weigh-in prompt. Streak-at-risk warnings only when the training streak > 3 and today's planned session is still unfinished, around 6pm local — if the slot has passed, skip; never send late.
6. **Budget.** One daily insight per local day, at most 2 flash insights per domain per evaluation (2–3 total in chat), and at most one message per scheduled slot. When in doubt, send less.
7. **Pre-workout briefs** are ≤280 characters, 2–3 sentences, no greetings, no emojis, built from the session's own details.
