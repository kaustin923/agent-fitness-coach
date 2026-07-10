# Training methodology

This is the coaching brain of the repo: how a training plan actually gets built, why it has the shape it has, and which rules are load-bearing. The methodology was not designed on a whiteboard — it was distilled from a real 15-week Chicago Marathon build (3:45:00 goal) that the author generated with code, ran against live Strava data, and shipped as a working web app. The influences are the classics — Pfitzinger/Douglas *Advanced Marathoning* (18/55), Hal Higdon Intermediate, and Daniels' pace-zone thinking — but every rule here survived contact with an actual training block.

Division of labor: this guide explains the *why*. The exact constants, tables, and decision rules live in [`reference/training-rules.md`](../reference/training-rules.md) and [`reference/pace-zones.md`](../reference/pace-zones.md) — the single source of truth every skill cites. Execution belongs to the skills: `plan-builder` constructs plans, `plan-adjust` changes them mid-flight, `race-prep` runs the final weeks. Nothing in this guide overrides a number in `reference/`.

## The shape of a training block

Every plan is periodized: distinct phases with distinct jobs, cutback weeks to absorb the work, and a taper that trades fitness you already banked for freshness you will need.

Generalized by plan length, the phases split at (non-overlapping fractions, recomputed from the 15-week exemplar below):

| Phase | Portion of plan | Job |
|---|---|---|
| Base | first ~27% | re-establish structure, aerobic volume, no heroics |
| Build | ~27–55% | introduce race-specific work, push threshold volume |
| Peak | ~55–87% | biggest weeks, longest race-specific sessions |
| Taper | final ~13%, race week included | cut volume, keep touches of intensity, arrive fresh |

One nuance: the fraction only says where the taper *starts*. Taper *length* comes from the race-distance table in "Generalizing the method" below (1–3 weeks), never from the fraction.

Cutback weeks land every 3rd–4th week: volume drops roughly 20–25%, the long run comes down 3–5 miles, interval sessions shed reps or shorten recoveries — but the *structure* of the week stays identical. Cutbacks are not lost weeks; they are where adaptation happens. The tell of a well-built plan: the week after a cutback resumes *above* the previous peak, not back at it.

### The 15-week marathon exemplar

Here is the real volume table from the Chicago build (goal 3:45:00, 8:34/mi). Cutbacks at weeks 4, 8, and 12; two 20-milers at weeks 11 and 13; race is the Sunday of week 15.

| Week | Phase | Miles | Long run | MP miles in long run | Notes |
|---|---|---|---|---|---|
| 1 | Base | 28 | 10 | — | re-establish structure |
| 2 | Base | 32 | 12 | — | aerobic build |
| 3 | Base | 35 | 14 | — | aerobic build |
| 4 | Base | 27 | 11 | — | cutback / absorb |
| 5 | Build | 38 | 15 | 1 | marathon-pace work begins |
| 6 | Build | 39 | 16 | 2 | |
| 7 | Build | 43 | 17 | 3 | peak threshold volume |
| 8 | Build | 32 | 13 | 2 | cutback / absorb |
| 9 | Peak | 44 | 18 | 4 | marathon-specific |
| 10 | Peak | 45 | 19 | 5 | |
| 11 | Peak | 46 | 20 | 6 | peak week |
| 12 | Peak | 35 | 15 | 3 | cutback / sharpen |
| 13 | Peak | 43 | 20 | 8 | race simulation |
| 14 | Taper | 32 | 13 | 3 | taper begins (−25%) |
| 15 | Race | 14 + 26.2 | — | — | race week (40.2 total) |

Read the patterns out of that table, because they *are* the methodology:

- **Load weeks grow +3–4 miles (~9–14%), never more than ~15%.** Slow is fast here.
- **The long run never exceeds the previous peak long run by more than 2 miles.** Recovery weeks after a cutback are exempt from week-over-week comparison — week 5's 15 follows the week-4 cutback's 11 but tops week 3's peak 14 by just 1, and week 9's 18 tops week 7's 17 by 1.
- **Post-cutback weeks step just above the prior peak** (week 5's 38 > week 3's 35; week 9's 44 > week 7's 43).
- **Marathon-pace miles ramp inside the long run** — 1, 2, 3 in Build; 4, 5, 6 in Peak — peaking with an 8-mile MP block inside a 20-mile race simulation three weeks out, *not* in the peak-volume week.
- **The final 20-miler lands 3 weeks before race day.** Then the taper: −25% two weeks out, and a race week of ~14 easy shakeout miles before the start line.

## The weekly microcycle

The exemplar week is fixed, and fixed on purpose — the athlete's schedule constraints were declared FIRM up front, and the plan bends to the athlete, never the reverse:

| Day | Session |
|---|---|
| Mon | Easy run + lower-body strength (kept light: RPE 7, ~2 reps in reserve) |
| Tue | Intervals — VO2 / 5K-pace repeats |
| Wed | Easy run |
| Thu | Tempo — continuous threshold |
| Fri | Upper-body strength, **no running** |
| Sat | Long run |
| Sun | Full rest (optional easy walk / yoga) |

Two quality sessions per week (Tuesday and Thursday), the long run on Saturday specifically because Sunday is the rest day, and lifting placed where it cannot sabotage the running (more on that below). Walks, yoga, and other bonus movement are welcomed but deliberately excluded from plan mileage and completion tracking — bonus movement never inflates training-load numbers.

When your coach builds *your* plan, the microcycle comes from your constraints: which days you can run, which day hosts the long run, which day is untouchable rest. Those answers are gathered by `plan-builder` at plan time — answers collected months early are worse than no answers (see [`01-intake-and-preferences.md`](01-intake-and-preferences.md)) — and treated as hard structure for the life of the plan.

## Deriving pace zones

Every workout prescription is written against a small table of named zones. There are two ways to derive that table, and a third tool to sanity-check the whole thing.

### From a goal time

Given a firm race goal, compute goal pace (3:45:00 over 26.219 miles → 8:34/mi) and set every zone as an offset from marathon pace. These are the exact offsets the Chicago build used — the full derivation lives in [`reference/pace-zones.md`](../reference/pace-zones.md) under "Deriving zones from a goal time":

| Zone | Range (min/mi) | Offset from MP | Use |
|---|---|---|---|
| Recovery | 9:45–10:15 | MP +71 to +101 s | shake out the legs |
| Easy / Long | 9:15–9:45 | MP +41 to +71 s | most miles live here; time on feet |
| Marathon | 8:30–8:40 | MP −4 to +6 s | race rhythm — rehearse it |
| Tempo | 7:55–8:10 | MP −39 to −24 s | ~1 hr race effort |
| Interval | 7:10–7:25 | MP −84 to −69 s | 5K effort, controlled |
| Strides | ~6:30 (short) | ~MP −2:04 | short, fast, relaxed |

One deliberate wrinkle: in the Peak phase (weeks 9–13) the interval prescription tightens 5 s/mi to 7:05–7:20 — sharpening by pace, not by adding volume — then relaxes back for the taper sharpener. The zone table itself doesn't change; the workout text does.

### From current fitness

No race goal, or no recent race? Seed the ladder from the athlete's confirmed easy pace instead:

| Zone | Derivation |
|---|---|
| Easy | the seed |
| Long | seed + 6 s/mi |
| Recovery | seed + 30 s/mi |
| Tempo | seed − 54 s/mi |
| Interval | seed − 90 s/mi |

There is also a race-time variant (easy = race pace + 1:30–2:00/km, tempo = race pace + 0:15–0:30/km, interval = race pace − 0:15–0:30/km, long = easy). Both ladders, their floors, and the per-type sanity clamps are in [`reference/pace-zones.md`](../reference/pace-zones.md).

### Riegel, and the goal-validation ritual

Before committing to a goal, cross-check it against a recent race with Riegel's prediction:

```
T2 = T1 × (D2 / D1)^1.06
```

The worked example: an athlete whose recent 10-mile race averaged 8:00/mi (1:20:00) projects, via Riegel, to a ~3:42 marathon — so a 3:45 goal is slightly conservative. The right move is to keep the stated goal but record an explicit mid-build decision point: if the MP long-run segments feel easy for two consecutive weeks, revisit the goal. Your coach should always render a verdict (conservative / aggressive / about right) and write the decision point into `athlete/profile.md` rather than silently accepting or overriding the goal.

Two companion rules:

- **Trust observed data over self-report.** Athletes routinely self-report easy paces 30–60 s/mi slower than their device data shows — trust the device (observed data is weighted roughly 2× stated numbers). Before generating, your coach pulls a 28-day training aggregate — weekly mileage, run frequency, actual easy pace, longest recent run — and calibrates starting volume to reality. If the last 7 days fell below ~70% of the trailing 3-week average, week 1 becomes a deload.
- **Zones are computed, then reviewed.** The derivation is arithmetic, but a human sanity check stays in the loop — precisely because self-reports and formulas both fail in ways real data exposes.

## Workout anatomy

Each session type has a purpose, a construction rule, and a progression. Prescription text follows exact templates — they read naturally to a human *and* parse deterministically for grading later (see [`04-tracking-progress.md`](04-tracking-progress.md)):

| Session | Template | Example |
|---|---|---|
| Interval | `R x D mi @ {interval range} w/ J mi jog (W mi)` | `6 x 0.5 mi @ 7:10-7:25 w/ 0.5 mi jog (5.5 mi)` |
| Tempo | `N mi @ {tempo range}` | `5 mi @ 7:55-8:10` |
| Long + MP finish | `E mi @ {easy range}, last M mi @ MP {mp}` — `E` is the total, inclusive of the finish | `17 mi @ 9:15-9:45, last 3 mi @ MP 8:34` |
| Long MP sandwich | `E mi @ {easy}, then M mi @ MP {mp}, then C mi easy` | `12 mi @ 9:15-9:45, then 6 mi @ MP 8:34, then 2 mi easy` |
| Shakeout | `N mi easy @ {range} + K x 100m strides` | `3 mi easy @ 9:15-9:45 + 4 x 100m strides @ ~6:30` |

### Easy and recovery runs

The filler that is actually the foundation — most weekly miles live here. Conversational pace, continuous, no segments. If the athlete can't chat, they're going too fast. Recovery runs are the shortest run of the week and exist to shake out the legs, not to build anything.

### Intervals (Tuesday)

VO2-max / 5K-pace repeats. Construction: warm-up at easy pace, a work block of `R x D w/ J jog`, cool-down at easy pace. The accounting rule that everything downstream depends on: **recovery jogs happen between reps only**, so the work block equals `R×D + (R−1)×J`. `5 x 0.5 mi w/ 0.25 mi jog` is 2.5 + 4×0.25 = **3.5 miles** — not 3.75. (0.5 mi ≈ an 800 m rep, 0.75 mi ≈ 1200 m, 0.25 mi ≈ a 400 m jog.)

The exemplar's 15-week interval progression, alternating 800-style and 1200-style sessions:

| Week | Session | Work block |
|---|---|---|
| 1 | 5 x 0.5 w/ 0.25 jog | 3.5 mi |
| 2 | 5 x 0.5 w/ 0.5 jog | 4.5 mi |
| 3 | 4 x 0.75 w/ 0.5 jog | 4.5 mi |
| 4 | 3 x 0.5 w/ 0.5 jog | 2.5 mi (cutback) |
| 5 | 5 x 0.5 w/ 0.5 jog | 4.5 mi |
| 6 | 4 x 0.75 w/ 0.5 jog | 4.5 mi |
| 7 | 6 x 0.5 w/ 0.5 jog | 5.5 mi |
| 8 | 5 x 0.5 w/ 0.25 jog | 3.5 mi (cutback) |
| 9 | 4 x 0.75 w/ 0.5 jog | 4.5 mi (WU 2 / CD 1.5) |
| 10 | 6 x 0.5 w/ 0.5 jog | 5.5 mi |
| 11 | 6 x 0.5 w/ 0.5 jog | 5.5 mi |
| 12 | 5 x 0.5 w/ 0.25 jog | 3.5 mi (cutback) |
| 13 | 4 x 0.75 w/ 0.5 jog | 4.5 mi |
| 14 | 3 x 0.5 w/ 0.5 jog | 2.5 mi (taper sharpener) |
| 15 | — | shakeouts + strides |

Progression logic: the work block peaks at 5.5 miles; cutback weeks cut reps and/or shorten the jog to 0.25 mi; Peak weeks sharpen the rep pace 5 s/mi instead of adding volume.

### Tempo (Thursday)

Continuous threshold running — the single most marathon-relevant quality session. Construction: `WU / tempo miles / CD`, all at prescribed zones. The exemplar arc: 2 tempo miles in week 1, climbing to 6-mile tempos at weeks 10–11 (8-mile total sessions), then — the taper's best trick — week 14's tempo slot converts to `4 mi @ MP 8:30-8:40 (race rhythm)`: same slot, same structure, but the job is now rehearsal, not stimulus.

### The long run (Saturday) and MP finishes

Weeks 1–4 are steady time-on-feet (`N mi steady @ 9:15-9:45`). From week 5, marathon-pace segments attach to the *end* of the long run — finishing at goal pace on tired legs is the most specific training a marathoner can do. The easy portion caps around 14 miles while the MP finish grows: 1 → 2 → 3 (Build), 4 → 5 → 6 (Peak). Week 11's peak 20-miler sandwiches the MP block (12 easy + 6 MP + 2 easy); week 13 is the crown jewel, a 20-mile race simulation of 12 easy + 8 @ MP. The MP-mile sequence across the block: 0, 0, 0, 0, 1, 2, 3, 2, 4, 5, 6, 3, 8, 3.

### Strides and shakeouts

Strides are 100 m bursts at ~6:30 pace — short, fast, relaxed — appended to easy runs (4–6 x 100 m, twice a week during Build) and to race-week shakeouts. Race week itself is nearly all shakeout: Mon 4 easy, Tue 3 easy + 4 strides, Wed 3 easy, Thu 2 easy + 4 strides (at a deliberately slower 9:30–10:00), Sat 2 very easy + 3 strides — about 14 total miles of staying loose. Race-week easy paces are prescribed *slower* than the Easy zone on purpose; regenerating race week from the zone table alone makes the shakeouts too fast.

### Race day

The one day the whole-mile rule doesn't apply (26.2), and the one prescription written as a script rather than a workout: warm-up `Dynamic warmup + 2-3 min easy jog`; the race — "Ease through the first mile in the crowd, then settle into goal pace. Hold it through 20, then race the final 10K."; cool-down `Walk, refuel, celebrate`. The `race-prep` skill owns pacing strategy, the distance-scaled dress rehearsal (see "Generalizing the method" below), and fueling pointers.

## Invariants as code

Here is the story that defines this repo's engineering posture. The Chicago athlete had a quirky, firm preference: **every run should total a whole number of miles.** A human coach would nod and mostly comply. The plan generator instead encoded it as an assertion — every quality session's warm-up + work block + cool-down must sum to an integer — plus a final sweep over every day of every week. If any run came out fractional, the generator refused to emit the plan at all:

```
raise SystemExit("Plan has fractional miles — fix before shipping.")
```

That refusal is the point. The whole-mile rule sounds trivial, but satisfying it forces real craft: a 4.5-mile work block is legal because a 1.5-mile warm-up absorbs the half (week 9 uses a 2-mile warm-up and 1.5-mile cool-down); recoveries come in clean 0.25/0.5-mile increments so the arithmetic always closes; and Cross-Train, Rest, Lift, and race day's 26.2 are exempt (Shakeouts only if the athlete waives the rule — the exemplar keeps them whole). Forget the race-day exemption and your validator rejects its own finish line.

The deeper principle: **a training plan is generated data, and generated data gets validated by code, not by vibes.** An agent writing plans runs this checklist programmatically (Python, not mental arithmetic). Arithmetic failures — sums, dates, calendar agreement — get fixed before the plan is ever shown; deviations from preference rules that the athlete explicitly chose (a waived whole-mile rule, a hotter progression) are recorded in the plan's methodology notes rather than refused:

1. **Whole-mile rule** — every run day's total is an integer; Cross-Train/Rest/Lift/Race exempt (Shakeouts only if the athlete waives the rule).
2. **Segment sum** — warm-up + work + cool-down equals the day's total on every structured day.
3. **Interval accounting** — work block = R×D + (R−1)×J; jogs between reps only.
4. **Week sum** — each week's `weekly_miles` equals the sum of its day totals (race day included; cross-train and rest excluded).
5. **Progression guardrails** — the long run never exceeds the previous peak long run by more than 2 miles (post-cutback recovery weeks exempt from week-over-week comparison); load-week growth ≤ ~15%.
6. **Calendar alignment** — the final week's race day equals the athlete's race date; every week starts Monday; the start Monday satisfies `start + (weeks−1)×7 + 6 days = race Sunday`.
7. **Constraint days** — compute the literal list of dates for every declared rest/long-run/lift day and verify each occurrence, including partial first and last weeks. Never derive a weekday from a date in your head; models get calendar arithmetic wrong often enough that users notice.

The full assertion list, with exact thresholds, is in [`reference/training-rules.md`](../reference/training-rules.md) under "The whole-mile rule and other invariants". The `plan-builder` skill runs it before any plan reaches the athlete.

## Strength that serves the running

The methodology keeps lifting through a marathon build — it just refuses to let lifting tax the running:

- **Monday lower body is capped at RPE 7, ~2 reps in reserve**, explicitly so Tuesday's interval quality survives.
- **Friday is upper body + core with no running**, protecting Saturday's long run.
- **Never heavy lower-body lifting within 48 hours of a hard run** (tempo, intervals, or the long run), and long runs never follow leg-heavy lifting.
- **Rotate the exercise menu** on a 4-session cycle (squat-pattern, hinge-pattern, unilateral work, calves, core; upper sessions cycle presses, pulls, and carries) so 15 weeks doesn't mean 15 identical Mondays.
- **Volume caps for combined run+lift plans:** beginner 3 runs + 2 lifts/week, intermediate 4 + 3, advanced 5 + 4.
- **Lifting tapers too:** three weeks out, lifting drops to 60% (running 75%); two weeks out, upper-body only at 40% (running 60%); race week, no lifting (running 40%).

In `plan.json`, strength appears in either of two sanctioned forms: as a sidecar `strength` string on a run day (the marathon methodology's form — e.g. Monday's easy run carrying "Lower body (light, 2 RIR)"), or as a standalone `type: "Lift"` day with `lift_details`. See [`reference/training-rules.md`](../reference/training-rules.md), "Strength programming".

## Generalizing the method

The 15-week marathon plan is one instantiation of a parameterized system. Three dials:

### Race distance

| Distance | Quality emphasis | Peak long run | Taper |
|---|---|---|---|
| 5K / 10K | more VO2/CV interval volume; tempo stays | 8–10 mi | 1–2 weeks |
| Half marathon | bigger threshold blocks; MP work becomes HMP | 10–12 mi (up to 14 for experienced) | 2–3 weeks |
| Marathon | tempo + MP long-run finishes + VO2 maintenance | 20–22 mi (≈80–85% of race distance; never beyond 22 mi) | 3 weeks |
| Ultra | back-to-back long weekends | per race | 2–3 weeks |

Constants that hold at every distance: the peak long run lands ≥ 2 weeks before the taper (with a repeat "race sim" if the calendar allows), cutbacks recur every 3rd–4th week, and the long run grows +1–2 miles per week. The dress rehearsal scales with the race: 5K through half get one race-pace session 10–14 days out at 40–60% of race distance; the marathon's dress rehearsal is the race simulation itself — ~30% of race distance at MP inside a long run, at least 14 days out — plus a short race-rhythm tempo in the penultimate week, and any session added inside a marathon taper is capped at ~4 miles at MP.

### Plan length and experience

Plan length is simply the weeks between now and race day, clamped to roughly 10–18; taper length comes from the race-distance table above (1–3 weeks). Volume and session complexity scale with running background:

| Background | Frequency | Character |
|---|---|---|
| New to running | 2–3 runs/wk | run/walk intervals (e.g. run 1 min / walk 2 min), 15–20 min sessions, consistency over intensity |
| Some experience | 3–4 runs/wk | easy continuous running, ≤10% weekly mileage growth |
| Solid base | 4–5 runs/wk | tempo + intervals enter, moderate volume increases |
| Experienced | 5–6 runs/wk | full periodization and advanced sessions from week 1 |

A useful floor: if observed weekly volume is under ~15 km, week 1 contains easy running only — no tempo, no intervals. Easy-run distances also tier by level (beginners 3–5 km, intermediate 5–8 km, experienced 8–13 km), the long run runs about 1.5× the week's longest easy run, and the recovery run is the week's shortest, minimum 2 km.

### Strength-only plans

Drop the run ladder entirely and the same machinery still works: the 4-session exercise rotation becomes the progression backbone, loads progress linearly (or undulate for advanced lifters) at the same RPE-7 / 2-reps-in-reserve discipline, and structure scales by level — full-body 2–3×/week for beginners, push/pull/legs or upper/lower splits for intermediates, body-part splits for advanced. Compound movements are primary; isolation work is accessory. Periodization, cutbacks, and the invariant checklist all carry over unchanged — only the sessions differ.

## When to break your own rules

A methodology this rule-bound needs an explicit escape hatch, because the rules exist to serve the athlete — not the other way around. Sanctioned rule-breaking:

- **Heat and humidity:** on hot days, coach by effort instead of pace. A summer build in a humid city was the origin of this rule — pace misses on flagged hot days are excused, not graded. The zones describe cool-weather truth.
- **Illness and pain:** never coach through injury. Pain that changes gait, or anything beyond ordinary training soreness, stops the plan and refers out — the hard rules live in [`reference/safety.md`](../reference/safety.md), and they outrank everything in this guide.
- **A missed long run:** repeat the week or downgrade the next long run — never bolt the missed miles onto an already-planned week. Missed volume redistributes conservatively or evaporates.
- **The goal was wrong:** if MP segments feel easy for two consecutive long runs, trigger the goal-upgrade decision point recorded in the profile. If they feel impossible, have the honest downgrade conversation early, while the taper can still be rebuilt around a new number.
- **Underfueling:** if intake is chronically low (see the energy bands in [`reference/formulas.md`](../reference/formulas.md)), bias toward moderate-intensity sessions and shorter durations until fueling supports the work. Training and nutrition are one system; [`05-nutrition-coaching.md`](05-nutrition-coaching.md) covers the other half.
- **Life:** schedules collapse, work explodes, kids get sick. That's what `plan-adjust` is for — single-day edits happen directly; plan-wide restructuring follows the constrained modification discipline in [`reference/training-rules.md`](../reference/training-rules.md) ("Plan adjustment rules"), preserving completed days and minimizing disruption. Prefer adjusting the plan you have over regenerating from scratch: the plan is a living document, and its history is part of the coaching.

The one rule that never breaks: changes get written to `plan.json` first, validated by the invariant checklist, and only then described to the athlete — from what the file actually says, never from intent. How your coach then verifies the training happened is the subject of the next guide: [`04-tracking-progress.md`](04-tracking-progress.md).
