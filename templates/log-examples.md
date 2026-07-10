# Log file examples

Worked examples of every data file the skills write under `athlete/`, so you can see the exact shape before the first real entry exists. All data belongs to Alex Rivera, a fictional athlete mid-way through a 12-week half-marathon build (snapshot date: Wednesday 2026-08-26). Earlier entries are trimmed for brevity — real files accumulate.

## athlete/log.json — training log

Written by strava-sync, healthkit-import, and daily-checkin. Three top-level keys: `done` (date → completion), `activities` (date → matched activity), `fitness` (rolling summary recomputed on every sync).

```json
{
  "done": {
    "2026-08-20": true,
    "2026-08-22": true,
    "2026-08-24": true,
    "2026-08-25": true
  },
  "activities": {
    "2026-08-20": { "dist_mi": 6.1, "pace": "8:51", "name": "Tempo Thursday", "id": 99000000001, "source": "strava" },
    "2026-08-22": { "dist_mi": 10.1, "pace": "9:47", "name": "Lakefront long run", "id": 99000000002, "source": "strava" },
    "2026-08-24": { "dist_mi": 4.0, "pace": "9:58", "name": "Easy Monday", "id": 99000000003, "source": "strava" },
    "2026-08-25": { "dist_mi": 7.1, "pace": "9:12", "name": "5 x 800s before work", "id": 99000000004, "source": "strava" }
  },
  "fitness": {
    "weeklyMiles": 27.3,
    "runs7": 4,
    "avgPace": "9:37",
    "longest": 10.1,
    "totalRuns28": 15,
    "totalMiles28": 91.6,
    "weekly": [22.0, 20.1, 22.2, 27.3],
    "lastRun": { "name": "5 x 800s before work", "dist": "7.1", "pace": "9:12", "date": "2026-08-25" },
    "syncedDate": "2026-08-26"
  }
}
```

Conventions (full rules in `reference/tracking.md`):

- Activities key by **local** date; when two runs land on one date, the longest wins the slot.
- A matched run on a planned run day auto-sets `done` for that date — never for rest or lift days.
- A manual "done" with no matched activity is legal: the date appears in `done` but not `activities`, and mileage math credits the planned distance.
- `pace` is mm:ss per mile — round total seconds first so `:60` can never appear.
- `fitness.weekly` holds four rolling 7-day mileage buckets, oldest → newest (not calendar weeks). Sync windows start 35 days before the plan so week 1 already has 28-day data.

## athlete/food-log/YYYY-MM.md — food log

One file per month (this example: `athlete/food-log/2026-08.md`), one table per day, one row per food. Columns after Servings are **per-serving** values; day totals are always recomputed programmatically as Σ servings × per-serving — never summed by eye. Full conventions in `reference/food-logging.md`.

```markdown
## 2026-08-25 (Tue)

| Meal | Food | Brand | Servings | Cal | P | C | F |
|---|---|---|---|---|---|---|---|
| breakfast | Greek yogurt, plain nonfat | Fage | 1.5 | 90 | 16 | 5 | 0 |
| breakfast | Blueberries (1 cup) | Generic | 1 | 85 | 1 | 21 | 0.5 |
| breakfast | Granola | Purely Elizabeth | 0.5 | 130 | 3 | 16 | 6 |
| lunch | Chicken burrito bowl | Chipotle | 1 | 665 | 45 | 62 | 24 |
| snack | Banana | Generic | 1 | 105 | 1 | 27 | 0.5 |
| snack | Peanut butter (2 tbsp) | Jif | 1 | 190 | 7 | 8 | 16 |
| dinner | Grilled salmon (6 oz) | Generic | 1 | 350 | 34 | 0 | 22 |
| dinner | White rice, cooked (1 cup) | Generic | 2 | 205 | 4 | 45 | 0.5 |
| dinner | Roasted broccoli w/ olive oil | Generic | 1 | 80 | 3 | 6 | 5 |
```

- Day totals are recomputed programmatically at read time, never stored in the file — a stored Total row goes stale the moment another food lands.
- Brand is always attributed; `Generic` is the fallback, never blank.
- Add-ons worth more than ~30 cal (dressing, oil, cheese) get their own row.
- Quantity scales through Servings, not by editing per-serving values.

## athlete/saved-meals.md — saved meals

Reusable multi-item templates for the meals the athlete eats on repeat, created by the food-log skill from already-logged rows ("save that as my usual dinner"). One section per meal; re-logging writes one food-log row per item. Full conventions in `reference/food-logging.md` (`## Saved meals`).

```markdown
### Usual dinner
default meal type: dinner · last used: 2026-08-25 · favorite: yes

| food | brand | servings | cal | P | C | F |
|---|---|---|---|---|---|---|
| Grilled salmon (6 oz) | Generic | 1 | 350 | 34 | 0 | 22 |
| White rice, cooked (1 cup) | Generic | 2 | 205 | 4 | 45 | 0.5 |
| Roasted broccoli w/ olive oil | Generic | 1 | 80 | 3 | 6 | 5 |

totals: 840 cal · 45 P · 96 C · 28 F
```

- The template owns snapshot copies of its rows — later edits to the food log never rewrite a saved meal.
- The `totals` line is derived (per-serving × servings, summed) and recomputed programmatically whenever items change — never edited by hand.
- Most-recently-used meals sort first; check for an existing name before appending, or every future "log my usual" doubles its rows.

## athlete/weight-log.csv — weigh-ins

Upsert by date (one row per day, latest value wins). Stored in kg regardless of display units.

```csv
date,weight_kg,source
2026-08-03,61.6,checkin
2026-08-10,61.4,checkin
2026-08-17,61.3,checkin
2026-08-24,61.2,checkin
```

- `source`: `chat` (athlete mentioned it) · `checkin` (weigh-in prompt) · `healthkit` (imported) · `manual` (hand-entered correction or backfill) — canonical enum in `reference/formulas.md` (`## Weight trend math`).
- A jump of ≥2 kg from the last entry triggers a "did you mean…?" check before writing, then an offer to recalculate macros.

## athlete/health/daily.csv — daily activity (HealthKit import)

One row per day. `weight_kg` stays empty unless a weigh-in synced that day.

```csv
date,active_kcal,steps,distance_m,exercise_min,stand_hours,weight_kg
2026-08-22,1041,24680,21140,101,14,
2026-08-23,187,6120,4890,0,10,
2026-08-24,596,13480,11020,74,12,61.2
2026-08-25,812,18960,15870,66,13,
```

- `active_kcal` feeds maintenance-calorie estimation once ≥7 of the last 28 days have energy data (`reference/formulas.md`); with `steps`, it also feeds the weekly activity-trend callouts (`reference/insight-rules.md`) and the weekly review.
- Distances are meters for the whole day (walking + running), not just workouts.

## athlete/health/workouts.csv — workout sessions

Merged from HealthKit import and Strava sync; deduped so one real workout satisfies at most one planned slot.

```csv
id,date,start,end,duration_min,type,kcal,distance_km,source
hk-c81f20,2026-08-20,2026-08-20T06:12:00,2026-08-20T07:06:00,54,running,571,9.8,healthkit
hk-2ab994,2026-08-21,2026-08-21T17:35:00,2026-08-21T18:22:00,47,strength,214,,healthkit
strava-99000000002,2026-08-22,2026-08-22T07:31:00,2026-08-22T09:10:00,99,running,918,16.3,strava
hk-77d1e5,2026-08-24,2026-08-24T06:45:00,2026-08-24T07:25:00,40,running,382,6.4,healthkit
```

- `id` is prefixed by origin (`hk-`, `strava-`) so the same session arriving from both sources dedupes deterministically.
- `type` is normalized (`running`, `strength`, `cycling`, …) from the raw HealthKit activity identifiers during import.
- `distance_km` is empty for non-distance work. Matching workouts to plan days uses the scoring rubric in `reference/tracking.md`.

## athlete/goals.md — goals

Any skill may read this; goals are created and edited in chat. `current` is recomputed from live stats (training streak, logging streak, workout count, adherent days, mileage, weight trend) whenever the coach reads the file — it is a projection, not a hand-maintained counter.

```markdown
# Goals

| id | title | type | target | current | end_date | status |
|---|---|---|---|---|---|---|
| g-2026-07-13-01 | Complete the first 7 planned sessions in a row | training_streak | 7 | 7 | 2026-07-26 | completed |
| g-2026-07-13-02 | Log food every day of week 1 | logging_streak | 7 | 7 | 2026-07-19 | completed |
| g-2026-07-20-01 | Complete 40 planned runs before race day | workout_count | 40 | 25 | 2026-10-04 | active |
| g-2026-08-01-01 | Run 100 miles in August | distance_target | 100 | 83.5 | 2026-08-31 | active |
| g-2026-08-01-02 | Hit macros 20 days in August | macro_adherence_days | 20 | 14 | 2026-08-31 | active |
```

- `type`: `training_streak` · `logging_streak` · `workout_count` · `macro_adherence_days` · `weight_target` · `distance_target`.
- `status`: `active` · `completed` (current ≥ target — celebrate once) · `abandoned` (past end_date without completion, or dropped by the athlete). Canonical row format and lifecycle in `reference/tracking.md` (`## Goals`).
- Reject an `end_date` earlier than the athlete's local today at creation — it is usually a date-inference mistake.
- Prefer editing a goal in place over abandon-and-recreate (history survives); abandoning requires confirmation per `reference/safety.md`.
