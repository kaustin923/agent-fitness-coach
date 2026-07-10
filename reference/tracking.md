# Tracking

How real-world activities become verified plan progress: matching, pace math, grading, fitness computation, adherence, streaks, completion stats, and goals. These rules are consumed by the strava-sync, healthkit-import, daily-checkin, weekly-review, and dashboard skills. All state lives in `athlete/log.json` (`done` map, `activities` map, `fitness` block), in the `actual`/`status` fields of `athlete/plan.json`, and — for macro adherence and the logging streak — in `athlete/food-log/` and `athlete/macros.md`. Weigh-ins live in `athlete/weight-log.csv`; the weight-trend math is canonical in `reference/formulas.md` (`## Weight trend math`), not here.

Compute everything here in python. Two constants recur everywhere: 1 mile = 1609.34 m, and pace always uses **moving time**, not elapsed time.

## Activity matching

### Runs, date-keyed (the Strava pipeline)

1. **Key by local calendar date.** An activity's `start_date_local` (or `start_local`) is local wall-clock time with no timezone suffix — take the date with `[:10]` and never parse it as UTC or convert timezones, or evening runs land on the wrong plan day.
2. **Filter to runs.** `sport_type == "Run"` exactly. `VirtualRun` and `TrailRun` are excluded by default; include them only as a deliberate, recorded choice.
3. **Longest run wins.** If multiple runs share a date, keep the one with the most raw meters. (Doubles collapse to one entry — the shakeout's miles vanish from the match map; mention doubles in the sync digest rather than silently dropping them.)
4. **Record the match** in `log.json` `activities`: `{date: {dist_mi, pace, name, id, source}}` — distance in miles to 1 decimal, pace as `M:SS` per mile (`"--"` when distance is 0), `source` `"strava"` (or `"healthkit"`, `"manual"`).
5. **Auto-check completed days.** For each matched date where the plan day has planned miles > 0, set `done[date] = true` and fill the plan day's `actual` (`distance_mi`, `pace`, `source`, `grade`, `activity_id`), status `completed`. A run on a rest day checks nothing. For athletes with a connected source, the athlete never manually logs a run their device already proved — Strava confirms, the athlete doesn't log; for `data_source: none` athletes, chat reports *are* the record.
6. **Past run days with no match** get a gentle "not yet synced" note, never a failure state — ask whether the run was missed or the watch just didn't upload.

### Any workout type, scored (the HealthKit pipeline)

For lifts, cross-training, and runs matched from a health export, score each same-calendar-day candidate (normalize both sides to date strings; keep date-only values out of timezone math):

| Factor | Weight | Rule |
|---|---|---|
| Type match | 0.50 | Always counted in the denominator. Planned run matches an activity type containing `run`/`running`; lift matches `strength`/`weight`/`lifting`; cross-train matches `cross`/`cycling`/`swimming`/`rowing`/`elliptical`; active recovery matches `walk`/`yoga`/`stretch`; rest never matches anything. |
| Duration | 0.25 | Counted whenever the planned day has a duration. `ratio = min/max` of planned vs actual minutes; credit `0.25 × ratio` only when ratio ≥ 0.6. |
| Distance | 0.25 | Runs only, both distances present. Same ratio rule, threshold 0.6. |

`score = credited points ÷ counted weights`; the best candidate wins if score ≥ 0.5.

Guards that keep matching honest:

- **One activity, one slot.** Each imported activity may satisfy at most one planned workout. Track consumed activity IDs during a matching pass, seeded with IDs already recorded in the plan — two same-day planned sessions must not both claim the same watch workout.
- **Un-matching frees the activity.** If the athlete un-completes a wrongly matched day, clear the activity id and both actual fields, or the orphaned ID hogs the sample forever.
- **Zero-duration samples have no pace.** A 0-second sample computes pace 0 — "infinitely fast" — and falsely grades as a hit. Copy distance, skip pace.
- **Cross-source dedupe.** When the same session arrives from two sources (e.g. Strava and a health export), treat activities starting within ±3 minutes with the same mapped type as one workout and keep a single copy. Dedupe at read/match time; never by deleting data.

## Pace math

- Miles: `mi = meters / 1609.34`. Kilometers: `meters / 1000`.
- Pace in seconds per mile: `ps = round((moving_seconds / mi))` — equivalently `round(((sec/60)/mi) * 60)`. Round to integer seconds **first**, then format.
- Format: `f"{ps//60}:{ps%60:02d}"`. Because rounding happens before splitting, `:60` can never appear (539.7 s → 540 → `9:00`, never `8:60`). The same applies to any `M:SS` you print — a pace or duration ending in `:60` is always a formatting bug.
- Parse `M:SS` back with `M*60 + SS`; a range like `9:15-9:45` parses to `[555, 585]`; its midpoint is the mean.
- Distance 0 → pace is `"--"`, never a division by zero and never `0:00`.
- Never sum or average rows in your head — totals, weighted averages, and deltas are computed in python from the raw numbers.

## Run grading

Three graders, used for different jobs. All verdict language is neutral — states, not judgments. Walk days carry no grade by design — the done check is the outcome.

### Zone grade (simple, per-zone check)

Map the day type to its zone via `reference/pace-zones.md` (Easy→easy, Recovery→recovery, Shakeout→easy, Long→easy, Tempo→tempo, Interval→interval, Marathon-Pace→marathon, Race→marathon), parse the zone's `M:SS-M:SS` bounds to sec/mi, then with tolerance **±6 s/mi** beyond the bounds:

- actual < lo − 6 → `faster` ("Faster than target")
- actual > hi + 6 → `slower` ("Slower than target")
- otherwise → `on` ("On target")

Use this only for single-pace runs or quick spot checks. It is unfair to structured workouts — which is why the next grader exists.

### Blended session grade (the one to display)

A structured run's average pace covers the warm-up, the recovery jogs, and the cool-down — all easy — plus the hard work. Compare the actual average against a mileage-weighted blend, not against rep pace alone:

1. If the day has no planned miles → no grade.
2. `easy` = midpoint of the easy zone; `rec` = midpoint of recovery (fall back to easy).
3. Continuous run (no warm-up segment): expected = midpoint of the day's zone range.
4. Long run with a fast finish — the workout text matches `…, last M mi @ {pace}`: `time = (total_miles − M) × easy + M × finish_pace`. Convention: `total_miles` is **inclusive** of the finish segment — an "18 mi @ easy, last 6 mi @ 8:34" day blends 12 mi easy with 6 mi at 8:34, not 18 + 6.
5. Structured run: `time += warmup_mi × easy + cooldown_mi × easy` (parse miles from the `X mi @ ...` strings). Let `block = wo_miles`. If the workout text matches the interval template `R x D mi @ range ... J mi jog`: `rep_mi = R × D` at the rep-range midpoint, `jog_mi = max(0, block − rep_mi)` at `rec`. Otherwise the whole block runs at the midpoint of the pace range in the workout text (fall back to zone midpoint, then easy).
6. Remainder: if `total_miles − accounted > 0.05`, add the remainder at easy (the 0.05 guard absorbs float noise).
7. `expected = time / total_miles`. Grade with tolerance **±15 s/mi**: below → faster, above → slower, else on target.

Store the result in the plan day's `actual.grade` as `on | faster | slower`. Note the two intentional tolerances: ±6 s/mi for a pace against its own zone, ±15 s/mi for a whole-session average against the blend.

### Verdict ladder (distance + pace, generic workouts)

For planned workouts with a distance and target pace (used by weekly reviews and generic-plan grading; pace deltas in min/km):

| Verdict | Condition | Label |
|---|---|---|
| hit | distance ratio ≥ 0.95 AND pace delta ≤ 0.25 min/km (~15 s/km) | "On target" |
| close-but-counted | distance ratio ≥ 0.80 AND pace delta ≤ 0.5 min/km (~30 s/km) | "Close enough" |
| underperformed | completed but below the above | "Off target" |
| skipped | explicitly skipped | "Skipped" |

Where `distance ratio = actual ÷ max(planned, 0.001)` and `pace delta = actual pace − target pace`. A missing pace (no target, or no measured pace) passes the pace check by design. A day completed manually with no measured actuals gets **no** verdict — absence of data is not underperformance.

## Current fitness

A trailing-28-day picture of what the athlete is actually doing, recomputed on every sync and stored as the `fitness` block in `log.json`:

| Field | Definition |
|---|---|
| `weeklyMiles` | Miles in the last 7 days (1 decimal) |
| `runs7` | Run count, last 7 days |
| `avgPace` | Duration-weighted 28-day average: `fmt(total_seconds_28d / total_miles_28d)`, `"--"` if no miles |
| `longest` | Longest single run in the last 28 days (miles, 1 decimal) |
| `totalRuns28` / `totalMiles28` | 28-day totals |
| `weekly` | Four 7-day buckets of miles, **oldest → newest** (index 3 = the current 7 days) |
| `syncedDate` | The date this block was computed |
| `lastRun` | `{name, dist, pace, date}` of the most recent run |

Windows are day-offsets from today: bucket k covers days `[7k, 7(k+1))` back from today, so `weekly = [days 22–28, 15–21, 8–14, 0–7]`.

**Trend**: `baseline_per_week = (totalMiles28 − weeklyMiles) / 3`; `ratio = weeklyMiles / baseline_per_week`.

- ratio ≥ 110% → **ramping up** (check against the ≤~15% growth guardrail in `reference/training-rules.md`; sustained ramping plus poor recovery signals is an overtraining flag — see `reference/safety.md`)
- ratio ≤ 80% → **backing off** (tapering, illness, or life — worth one gentle question, not an alarm)
- otherwise → steady

Three conventions that keep the picture honest:

- **Widen the sync window 35 days before plan start.** Fitness computed only from plan-period runs misses the base the athlete brought into week 1; syncs fetch from `plan start − 35 days` through race/end date.
- **Always surface `syncedDate`.** The window is relative to today, so a stale block quietly rots; "Synced from Strava · 2026-07-04" makes staleness visible. When live sync is unavailable, show the last-synced data with that provenance label — never empty stats.
- **Cold start: unknown is not zero.** When logging began after the window start (e.g. a chat-only athlete with no pre-plan history), the earlier buckets are unknown, not empty — render them as "—" and suppress the trend ratio and label entirely. A 194% "ramping up" computed against empty pre-plan weeks is an artifact of missing data, not a trend.

### Duration-based plans (walking)

For walking-first plans the fitness block uses minutes as the currency — weekly minute buckets, longest walk (minutes), and sessions per week — with no pace field. The window math and the conventions above carry over unchanged.

## Adherence and streaks

**Training adherence** is completion: the ring, the weekly percentage, and the plan-vs-actual math in `## Completion stats` below are the training-adherence numbers — there is no separate metric on the training side.

**Macro adherence** counts, over the last 30 days, the days whose totals land within the adherence bands defined in `reference/formulas.md` (±10% of the calorie target, ±15% for macros). Procedure: for each day, total the food log **scaled by servings** (per-serving values × servings — forgetting the multiplier is the single most common tracking bug), compare against the current targets in `athlete/macros.md`, count the day if within both bands. No calorie target set → adherence is 0, not an error.

Two streaks coexist, and they are never interchangeable — any file or skill that mentions a streak must name which one it means:

**Logging streak** (food log — the streak that earns the milestone celebrations): if today has at least one logged item, start counting at today; otherwise start at yesterday — an empty today never breaks the streak, because the day isn't over. Walk backward while each day has a log; cap at 365.

**Training streak** (a dashboard and weekly-review stat — it earns no milestone ceremonies): consecutive planned training days completed. Only days that count toward the completion denominator participate — planned miles > 0, a standalone Lift, or a planned Walk session; Rest, Cross-Train, and active-recovery days neither extend the streak nor break it. Walk plan days with date ≤ today, newest first: done → streak +1; not done and the day is today → skip without breaking (the day isn't over — they may still train tonight); not done and in the past → stop. A skipped planned day breaks the streak; a rest day is invisible to it. Cap at 365.

**Milestones**: both milestone ladders — in-chat and proactive — belong to the **logging streak** and are canonical in `reference/insight-rules.md` (`## Celebrations`), along with the copy and dedupe rules; compute the streak here, look up the milestones there. The training streak never triggers a milestone ceremony — it is reported as a stat and nothing more. Streaks celebrate presence; their absence is never mentioned — no guilt-trips over zeros.

## Completion stats

**Completion ring** (this definition is canonical): denominator = plan days with planned miles > 0, plus standalone Lift days and planned Walk sessions; Rest, Cross-Train, and active-recovery days are excluded. `done` = those marked done; `pct = round(done / denominator × 100)`, 0 when the plan has no countable days yet.

**Weekly completion %**: denominator = the **full Monday–Sunday schedule** of the current week, never week-to-date (a shrinking denominator shows a fake 100% on Wednesday). Count only actionable days — exclude `Rest` and active-recovery/`Cross-Train` recovery days from every completion denominator and every "did they train" check; planned `Walk` sessions are actionable — and scope to the single active plan. No active plan, or no actionable days → the stat is hidden, not 0%. Week boundaries: weeks run Mon–Sun, and on a Sunday the "last completed week" ends today.

**Miles credited per day** (`loggedMi`): not done → 0; done with a parseable synced distance → the actual distance; done with no synced activity → the planned miles (credit generously — a manually confirmed run without a watch still counts). This feeds every mileage stat below.

**Miles logged / miles to go**: `logged = Σ loggedMi over all days` (whole number); `to_go = max(0, round(plan total − logged))`.

**Ahead/behind plan** — compare date-to-date, not week totals: `planned_to_date = Σ planned miles over run days (excluding Race) with date ≤ today`; `actual_to_date = Σ loggedMi with date ≤ today`; `diff = round(actual − planned)` → "N mi ahead of plan" / "N mi behind plan", or "plan not started" when actual is 0.

**Cumulative chart convention** (dashboard): both cumulative lines start from a week-0 origin of 0; the actual line is plotted only through the current week.

**No plan, but trained anyway**: when a week has no planned workouts but the athlete's device shows real sessions (duration ≥ 60 s, to exclude accidental starts), report the raw count as their training. Never render "0/0 workouts, 0% completion", and never say they skipped — there was nothing to skip.

## Goals

`athlete/goals.md` holds the athlete's measurable goals, one row each:

| Field | Values |
|---|---|
| `id` | Short stable slug, e.g. `run-100-miles` |
| `title` | Athlete-facing name |
| `type` | `logging_streak` \| `training_streak` \| `workout_count` \| `macro_adherence_days` \| `weight_target` \| `distance_target` |
| `target` | The number to reach |
| `current` | Latest computed progress, in the target's units |
| `end_date` | Deadline, `YYYY-MM-DD` |
| `status` | `active` \| `completed` \| `abandoned` |

Lifecycle:

- **Created on demand by any skill** the moment the athlete states a measurable goal ("I want to run 100 miles this quarter", "I want a 30-day logging streak") — there is no dedicated goal-setup flow.
- **Refreshed weekly**: the weekly-review skill recomputes `current` from the definitions in this file (streaks, workout counts, macro-adherence days, distance totals) and, for weight targets, the trend math in `reference/formulas.md` (`## Weight trend math`).
- **Completed**: when `current` reaches `target`, flip `status` to `completed` — this triggers the goal-completed celebration in `reference/insight-rules.md`.
- **Cancelled**: cancelling a goal is destructive — confirm per `reference/safety.md`, then set `status` to `abandoned` rather than deleting the row.
