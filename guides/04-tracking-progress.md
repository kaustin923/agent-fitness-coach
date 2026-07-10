# Tracking progress

A plan is a hypothesis; training data is the experiment. This guide covers the second half of coaching — verifying what actually happened, grading it honestly, and feeding the evidence back into the plan. The operating thesis comes straight from the shipped marathon app's footer copy: *"Check off runs as you go — Strava confirms them automatically."* The athlete never has to prove they trained; the coach checks the record.

As with the methodology guide, prose lives here and constants live in [`reference/tracking.md`](../reference/tracking.md) — the single source of truth for every threshold below. Execution belongs to the skills: `strava-sync` and `healthkit-import` ingest the data, `daily-checkin` verifies yesterday, `weekly-review` closes each week, and `dashboard` renders the whole picture. How to get the data flowing in the first place is [`02-getting-your-data.md`](02-getting-your-data.md).

## The evidence pipeline

Everything downstream depends on one operation: matching *planned* sessions to *actual* activities. Two matching strategies exist, chosen by data source.

### Date-keyed matching (Strava runs)

For a running plan synced against Strava, matching is deliberately simple:

1. **Filter to runs.** Only activities whose `sport_type` is exactly `Run` count — walks, rides, yoga, and golf are bonus movement, deliberately excluded so they never inflate training-load numbers. (Decide explicitly whether `TrailRun`/`VirtualRun` should count for your athlete; by default they don't.)
2. **Key by local calendar date.** Take the first ten characters of the activity's local start time, as a string. Never parse it as UTC and never convert timezones — an evening run re-bucketed through UTC lands on the wrong plan day for most of the world.
3. **Longest run wins.** If two runs share a date (a shakeout plus the main session), the one with more raw meters becomes the day's match — otherwise a 1-mile shakeout can overwrite the 20-miler.
4. **Auto-check completion.** Any plan day with planned miles greater than zero that has a matched run is marked done automatically. Days with no planned miles never auto-check — a run logged on a rest day is noted, not credited against a slot that doesn't exist.

### Scored matching (imported workouts)

Mixed run+lift plans fed by an Apple Health export need something smarter, because a calendar day can hold a run, a lift, and a dog walk. Candidates are same-local-day workouts, scored by a weighted rubric:

| Factor | Weight | Rule |
|---|---|---|
| Type match | 0.50 | planned type's keywords appear in the actual workout type (run ↔ running; lift ↔ strength/weights; cross-train ↔ cycling/swimming/rowing; active recovery ↔ walk/yoga/stretch; rest never matches) |
| Duration | 0.25 | ratio = min/max of planned vs actual minutes; contributes 0.25 × ratio when the ratio is ≥ 0.6 |
| Distance (runs) | 0.25 | same ratio construction over planned vs actual distance |

The score is normalized by the factors that were actually applicable, and the best candidate wins **only if the normalized score reaches 0.5**. Two more rules keep it honest: each actual workout can satisfy at most *one* planned slot (a used-ID set enforces it), and un-matching a wrongly matched workout must clear the stored actuals so the freed sample can match elsewhere. Guard the degenerate cases: a zero-second sample must not compute a pace (0 min/km reads as infinitely fast and would falsely grade a workout as a hit).

### Crediting the athlete

Completion has three doors: automatic matching, the athlete telling the coach "done", and manual check-off. All of them count. The crediting rule (`reference/tracking.md`, "Completion stats"): a completed day credits the **actual** matched distance when one exists, and falls back to the **planned** distance for a manually confirmed day with no device evidence. Believe the athlete — a run without a watch still happened. What the coach *never* does is claim a session was logged when no file was written; evidence and honesty run in both directions.

## Grading runs honestly

### Two graders, one philosophy

The simple grader compares a run's average pace against the day's pace zone with a ±6 s/mi tolerance beyond the zone bounds. It's fine for continuous easy runs and nearly slander for everything else — which is why the grader that actually ships is the *blended* one.

A structured workout's Strava average covers the warm-up, the recovery jogs, and the cool-down — all easy running — plus the hard work. Comparing that average against the rep pace guarantees every interval day reads "slower than target," which is both wrong and demoralizing. So the coach computes an **expected whole-session average**: a mileage-weighted blend of warm-up and cool-down at the Easy-zone midpoint, reps at the rep-range midpoint, recovery jogs at the Recovery midpoint, and any unaccounted remainder at easy. The actual average is graded against that blend with a **±15 s/mi** tolerance. Continuous runs (no warm-up segment) grade against their zone midpoint.

A concrete blend, using the marathon exemplar's week-7 interval day — 1.5 mi warm-up, `6 x 0.5 mi @ 7:10-7:25 w/ 0.5 mi jog (5.5 mi)`, 1 mi cool-down, 8 miles total:

| Segment | Miles | Pace (midpoint) | Seconds |
|---|---|---|---|
| Warm-up + cool-down | 2.5 | 9:30 (Easy) | 1425.0 |
| Reps (6 × 0.5) | 3.0 | 7:17.5 (Interval) | 1312.5 |
| Recovery jogs | 2.5 | 10:00 (Recovery) | 1500.0 |
| **Whole session** | **8.0** | **≈ 8:50 expected** | **4237.5** |

An athlete who averages 8:46 for that session was *on target* — not 90 seconds per mile slow.

Pace arithmetic has its own discipline (`reference/tracking.md`, "Pace math"): miles are meters ÷ 1609.34, pace uses moving time, and formatting rounds *total seconds* before splitting into minutes and seconds — naive minute/second math happily renders "9:60".

### Did it count?

Separate from the pace grade, each matched workout gets a completion verdict — the question here is "does this session count toward the plan?", answered from distance ratio and pace delta against the planned target: **hit** (≥ 95% of planned distance, pace within 0.25 min/km of target), **close-but-counted** (≥ 80% and within 0.5 min/km), **underperformed**, or **skipped**. Missing data passes rather than fails — a manual completion with no device pace is not penalized for having no pace. Exact thresholds: `reference/tracking.md`, "Run grading".

### Language matters

Grades come in exactly three neutral flavors — **Faster than target**, **On target**, **Slower than target** — and "slower" renders in caution-amber, never failure-red, in every surface that shows a grade. Verdict language stays factual and generous: "you ran 4.8 of 5.0 mi at 9:15 — 96% of planned, 5 s/mi slower than target." A past run day with no match gets a gentle "Not yet on Strava" nudge (was the run missed, or did the watch not upload?), never a failure mark.

## Fitness signals

Matching answers "did today happen?"; fitness signals answer "what shape is the athlete in?" After every sync the coach recomputes a current-fitness block over rolling windows (`reference/tracking.md`, "Current fitness"):

- **Last 7 days:** miles and run count — the "this week" picture.
- **Last 28 days:** total miles and runs, the **duration-weighted** average pace (total moving seconds ÷ total miles — not a mean of per-run paces), and the longest single run.
- **Four weekly buckets**, oldest to newest — a four-week mileage trend at a glance.
- **The latest run**, and the **sync date** stamped on everything.

Three habits make these numbers trustworthy. First, **widen the window**: sync from 35 days before the plan starts, so week 1 already has a real 28-day picture instead of an empty card. Second, **label provenance**: every fitness figure carries "Synced from Strava · date" — stale data must look stale, and window math computed against a long-gone "today" is worse than no data. Third, **read the trend**: a last-7-days total far above the trailing baseline flags *ramping* — cross-check against the safety rules, because ramping plus poor recovery signals is the overtraining pattern [`reference/safety.md`](../reference/safety.md) exists to catch — while a total far below flags *backing off*, which might be a taper or might be a problem. Exact trend thresholds live in `reference/tracking.md`. These same aggregates feed plan generation: when 28 days of observed training contradict what the athlete typed into the intake, the plan trusts the data (roughly double weight), and a sharp recent drop turns week 1 into a deload.

## Adherence and streaks

### Completion math that doesn't lie

Completion percentages are only motivating when they're true, and there are four classic ways to make them false. The countermeasures are conventions in `reference/tracking.md`:

- **Exclude rest and active-recovery from every denominator.** Counting them produces "6 of 5 workouts", tanks completion for perfectly on-plan athletes, and generates guilt-trippy skip messages about recovery walks nobody ticked.
- **Full-week denominators, never week-to-date.** Completion measured against "scheduled so far" shows a fake 100% every Wednesday.
- **Scope to the active plan.** Archived plans' ghosts must not haunt the numbers.
- **No plan, no zero-shaming.** When the athlete has no active plan but device workouts exist, show the real workout count and hide the completion stat — never report "0/0 workouts, you didn't train" to someone who trained five times.

Progress against volume uses the ahead/behind delta, computed **date-to-date**: planned run miles due *by today* (race day excluded) versus miles actually credited by today. Comparing whole-week totals mid-week always reads "behind"; date-to-date is honest on a Wednesday.

### Macro adherence

Nutrition adherence follows the same philosophy with different bands (canonical in [`reference/formulas.md`](../reference/formulas.md), "Macro adherence bands"): a day is adherent when calories land within ±10% of target and protein within ±15% — always computed from servings-scaled totals, always programmatically, counted over the last 30 days. The feedback loop between adherence, weight trend, and macro recalculation is [`05-nutrition-coaching.md`](05-nutrition-coaching.md)'s territory.

### The weight trend

Weigh-ins land in `athlete/weight-log.csv` from any source — a chat mention, a check-in prompt, a Health import. Single weigh-ins are noise (hydration alone swings a kilogram day to day), so the coach reports a *smoothed trend*, never the raw scale reading; the math is canonical in [`reference/formulas.md`](../reference/formulas.md), "Weight trend math". Trend over weeks is signal; any single morning is not — which is why the trend, never one scale reading, is what drives macro recalculation, always inside the hard floors of `reference/safety.md`.

### Streaks and the psychology of celebration

Two streaks exist, and they are deliberately not the same thing: the **training streak** counts consecutive *planned training days* completed, while the **logging streak** counts consecutive days with at least one food log. Streaks work because they reward showing up, so the mechanics must never punish someone who is, in fact, showing up:

- **What counts.** The training streak counts completed planned days — run, lift, and Walk sessions alike. Rest and cross-train days neither extend it nor break it; a skipped planned day breaks it. The logging streak asks for just one food entry a day. Exact rules: [`reference/tracking.md`](../reference/tracking.md), "Adherence and streaks".
- **Today gets grace.** An unchecked *today* never breaks the training streak — the athlete may train tonight. Only a missed *past* planned day resets it. The logging streak gets the same courtesy, walking back from today, or from yesterday when today has no entries yet. Both cap at 365.
- **Celebrate on schedule, not on repeat.** Milestone celebrations belong to the *logging* streak, and — like "macros on point" — fire at most once per day, with defined milestone ladders; the tables live in [`reference/insight-rules.md`](../reference/insight-rules.md), "Celebrations". The training streak is a dashboard and review stat, reported but never thrown a party: one set of ceremonies is a ritual, two is noise.
- **Never send zeros.** A weekly recap of "0 workouts, 0 calories logged" is a guilt-trip wearing a party hat. Zero-valued lines are dropped; if every stat is zero, the message is not sent at all.
- **Match the athlete's engagement.** Someone who hasn't logged food in a week gets a gentle on-ramp, not deficit-nagging about targets they aren't tracking; someone with no training data in a week gets a gentle question, not a lecture about consistency. Skipped workouts get "what happened?" and encouragement — never shame. The full etiquette is in `reference/insight-rules.md`, "Proactive-message etiquette".

## The weekly review loop

Once a week — Monday, over the last completed Monday-through-Sunday — the evidence gets synthesized into a review (`weekly-review` skill, report written to `athlete/reviews/YYYY-Www.md`). The cardinal rule, learned the hard way from language models fudging arithmetic: **compute first, narrate second.** Completion percentage, planned-vs-actual miles, the per-run grade table, macro adherence days, weight trend, training streak, and the 4-week trend are all computed programmatically before a single sentence is written, and the narrative wraps around those fixed numbers. Prose never changes a number.

The review is also where plan adjustment triggers fire (`reference/training-rules.md`, "Plan adjustment rules"):

| Signal | Suggestion |
|---|---|
| Completion < 60% | reduce training frequency |
| Same weekday skipped repeatedly | move that workout to a different day |
| Skips citing fatigue | reduce volume |
| Completion ≥ 80% | **no suggestions** — don't fix what's working |

At most three suggestions, each with a reason and a specific action ("Move Thursday's lift to Saturday" — not "consider rebalancing"). Between reviews, one more tripwire runs continuously: three or more *consecutive* missed training days (rest and recovery-only days count neither for nor against) triggers an offer to reconfigure the plan — suppressed for seven days if the athlete waves it off. Accepted suggestions flow into the `plan-adjust` skill, which edits `plan.json` under the adjustment constraints and re-verifies before narrating.

## A week in the life

Here is the full loop on one week — week 7 of the 15-week marathon exemplar from [`03-training-methodology.md`](03-training-methodology.md), 43 planned miles, athlete entering the week 2.4 miles ahead of plan.

**The plan** (paces from the 3:45 goal: Easy 9:15–9:45, Tempo 7:55–8:10, Interval 7:10–7:25, MP 8:34):

| Day | Session | Miles |
|---|---|---|
| Mon | Easy + lower-body strength (light) | 5 |
| Tue | 6 x 0.5 mi @ 7:10-7:25 w/ 0.5 mi jog (5.5 mi), WU 1.5 / CD 1 | 8 |
| Wed | Easy | 5 |
| Thu | Tempo · 5 mi @ 7:55-8:10, WU 2 / CD 1 | 8 |
| Fri | Upper-body strength, no running | — |
| Sat | Long · 14 mi @ 9:15-9:45, last 3 mi @ MP 8:34 | 17 |
| Sun | Rest | — |

**The week happens.** Monday and Tuesday go to plan. Wednesday dissolves into a work emergency — no run. Thursday is 88°F and humid. Saturday is perfect.

**Sunday sync.** `strava-sync` pulls the week's activities, matches four runs by date, auto-checks their days, grades each against its expected blend, recomputes fitness, and prints the digest:

> Synced 4 runs from Strava.
> Week 7: 38.4 of 43 planned miles · 4 of 5 runs.
>
> | Day | Planned | Actual | Expected avg | Grade |
> |---|---|---|---|---|
> | Mon | Easy 5 | 5.0 mi @ 9:25 | 9:30 | On target |
> | Tue | Intervals 8 | 8.05 mi @ 8:46 | ≈ 8:50 | On target |
> | Wed | Easy 5 | — | — | Not yet on Strava |
> | Thu | Tempo 8 | 8.1 mi @ 8:52 | ≈ 8:35 | Slower than target |
> | Sat | Long 17 (3 @ MP) | 17.2 mi @ 9:22 | 9:30 | On target |
>
> Season: 2 mi behind plan · training streak 2 · 97% of run days completed.

Notice the grading doing its job. Tuesday's 8:46 average would look disastrous against the 7:10–7:25 rep pace; against the blended 8:50 expectation it's dead on. Thursday's 8:52 is honestly outside the +15 s/mi tolerance of its 8:35 blend — but the session still *counts* (101% of planned distance), and the coach's note reads: "Tempo ran 17 s/mi warm on an 88°F day — heat, not fitness. Effort was right." The streak is 2, not 6: Saturday and Thursday are the most recent consecutive completed planned days — Friday's strength day is a cross-train slot, which neither extends the streak nor breaks it, and Sunday's rest day likewise — while Wednesday's missed run broke the chain behind them.

**Monday review.** Computed numbers first: 4/5 runs (80%), 38.4 vs 43 miles, one heat-flagged grade, 4-week trend 39 → 32 → 43 → 38.4 (the week-8 cutback is next, so the dip is by design). Verdict: at 80% completion, **no restructuring is suggested** — one missed easy run is a data point, not a trend. The review says exactly that, celebrates the long run's MP finish, and previews the cutback week. Had this been the *third* straight Wednesday miss, the review would have proposed the specific fix — "move Wednesday's easy run to Friday morning" — and offered to apply it via `plan-adjust`.

That's the whole system: evidence in, honest grades out, adjustments only when the data earns them.

## Where the numbers live

| Question | File |
|---|---|
| Matching rubric, pace math, grading tolerances, fitness windows, streak and completion rules | [`reference/tracking.md`](../reference/tracking.md) |
| Macro adherence bands, weight-trend math, energy bands | [`reference/formulas.md`](../reference/formulas.md) |
| Adjustment triggers and constraints, volume guardrails | [`reference/training-rules.md`](../reference/training-rules.md) |
| Celebration ladders, proactive-message etiquette, insight cooldowns | [`reference/insight-rules.md`](../reference/insight-rules.md) |
| Overtraining red flags, injury triggers | [`reference/safety.md`](../reference/safety.md) |

And the machinery that runs it: `strava-sync` and `healthkit-import` (ingest + match), `daily-checkin` (verify yesterday, brief today), `weekly-review` (close the week), `dashboard` (see it all at once — [`06-surfacing.md`](06-surfacing.md)).
