# Your data lives here

Everything the coach knows about you is a file in this directory. Skills create and update these files at runtime — the repo ships only this README. Delete a file and the coach forgets it; back up this folder and you've backed up your entire training history.

By default this directory is **gitignored** (see the top of `.gitignore`) so your training data never leaves your machine. Working in a private fork and want your data versioned? Delete those two lines.

## The state model

| File | Contents | Written by |
|---|---|---|
| `profile.md` | Identity (first name, sex, birth year, timezone), body (height_cm, weight_kg, units), goal, constraints & schedule, preferences, derived zones/paces, disclaimer acknowledgment, `status:` + `missing:` list | `onboarding`, updated by all |
| `plan.json` | Canonical machine-readable training plan (schema: `templates/plan.schema.json`) | `plan-builder`, `plan-adjust` |
| `PLAN.md` | Human view rendered from `plan.json` — derived, never hand-edited | `plan-builder`, `plan-adjust` |
| `log.json` | `done` map by date, matched `activities`, computed `fitness` block (7d/28d windows, weekly buckets) | `strava-sync`, `healthkit-import`, `daily-checkin` |
| `macros.md` | Current macro targets (calories/protein/carbs/fat), method + rationale, effective date, history | `nutrition-setup` |
| `food-log/YYYY-MM.md` | One table per day: meal, food, brand, servings, per-serving cal/P/C/F | `food-log` |
| `saved-meals.md` | Reusable meal templates for one-line logging (format: `reference/food-logging.md`) | `food-log` |
| `meal-plan.md` | Meal plan — created on demand | nutrition flows (`nutrition-setup`, `food-log`) |
| `grocery-list.md` | Grocery list — created on demand | nutrition flows (`nutrition-setup`, `food-log`) |
| `weight-log.csv` | `date,weight_kg,source` — one row per date, upserted; `source` is one of `chat`, `checkin`, `healthkit`, `manual` | `food-log`, `daily-checkin`, `healthkit-import` |
| `health/daily.csv` | `date,active_kcal,steps,distance_m,exercise_min,stand_hours,weight_kg` | `healthkit-import` |
| `health/workouts.csv` | `id,date,start,end,duration_min,type,kcal,distance_km,source` | `healthkit-import`, `strava-sync` |
| `goals.md` | Active goals: id, title, type, target, current, end_date, status | any skill — created on demand |
| `reviews/YYYY-Www.md` | Weekly review reports | `weekly-review` |
| `state/*.json` | Insight cooldowns, daily-insight log, sent markers | `daily-checkin`, `weekly-review` |
| `dashboard.html` | Generated single-file dashboard | `dashboard` |

Weigh-ins are optional. Report one whenever you like ("weighed in at 178 this morning") and the coach upserts it by date; if you opted into weigh-in prompts, the morning check-in will ask on your chosen cadence.

## House rules

- Storage is metric — kilograms for weight, centimeters for height, meters/kilometers for distance; everything is **displayed** in the units declared in `profile.md`. Running pace zones are stored and shown in your declared units.
- `plan.json` is the single source of truth for the plan. `PLAN.md` and `dashboard.html` are projections — edit the plan through the coach (`plan-adjust`), not by hand.
- These are plain markdown, JSON, and CSV files. You can read every one of them, and you should — it's your data.
