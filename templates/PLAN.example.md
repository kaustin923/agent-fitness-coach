# PLAN.md example

> This file shows what `athlete/PLAN.md` looks like: the human-readable projection the plan-builder and plan-adjust skills render **from** `athlete/plan.json` (schema: `templates/plan.schema.json`). The JSON is canonical; this markdown is derived and never hand-edited. The example plan belongs to Alex Rivera, a fictional athlete on a 12-week half-marathon build — two weeks are shown, the rest are trimmed. A real PLAN.md renders every week.

---

# Alex — Lakefront Half Marathon Training Plan

**Goal:** 1:55:00 (8:46/mi) · **Race:** 2026-10-04 (Sunday) · 12 weeks, generated 2026-07-12

| Zone | Pace (/mi) | Use |
|---|---|---|
| Recovery | 10:20-10:50 | shake out the legs |
| Easy | 9:50-10:20 | most miles live here; long runs too |
| HMP (race) | 8:42-8:52 | race rhythm — rehearse it |
| Tempo | 8:30-8:45 | ~1 hr race effort |
| Interval | 7:45-8:00 | 5K effort, controlled |
| Strides | ~7:05 | short, fast, relaxed |

**Schedule:** Mon easy + lower-body strength · Tue intervals · Wed rest · Thu tempo · Fri upper-body lift (no run) · Sat long · Sun rest

## Week 1 — Base · 20 mi

_Re-establish structure · begins 07-13_

| Day | Date | Type | Warm-up | Workout | Cool-down | Mi |
|---|---|---|---|---|---|---|
| Mon | 07-13 | Easy | | 3 mi @ 9:50-10:20 | | 3 |
| | | | | _Strength: lower body — back squats, Romanian deadlifts, walking lunges, calf raises, core. RPE 7, ~2 reps in reserve._ | | |
| Tue | 07-14 | Interval | 1.5 mi @ Easy | 4 x 0.5 mi @ 7:45-8:00 w/ 0.5 mi jog (3.5 mi) | 1 mi @ Easy | 6 |
| Wed | 07-15 | Rest | | Full rest day (optional easy walk / yoga) | | — |
| Thu | 07-16 | Tempo | 1 mi @ Easy | 2 mi @ 8:30-8:45 | 1 mi @ Easy | 4 |
| Fri | 07-17 | Lift | | Upper body — bench press / push-ups, pull-ups, overhead press, dumbbell rows, planks. No running today. | | — |
| Sat | 07-18 | Long | | 7 mi steady @ 9:50-10:20 | | 7 |
| Sun | 07-19 | Rest | | Full rest day (optional easy walk / yoga) | | — |

_…weeks 2–6 trimmed from this example…_

## Week 7 — Build · 28 mi

_Biggest week yet — the HMP finish grows · begins 08-24_

| Day | Date | Type | Warm-up | Workout | Cool-down | Mi |
|---|---|---|---|---|---|---|
| Mon | 08-24 | Easy | | 4 mi @ 9:50-10:20 | | 4 |
| | | | | _Strength: lower body — trap-bar deadlifts, Bulgarian split squats, glute bridges, calf raises, core. RPE 7._ | | |
| Tue | 08-25 | Interval | 1.5 mi @ Easy | 5 x 0.5 mi @ 7:45-8:00 w/ 0.5 mi jog (4.5 mi) | 1 mi @ Easy | 7 |
| Wed | 08-26 | Rest | | Full rest day (optional easy walk / yoga) | | — |
| Thu | 08-27 | Tempo | 1 mi @ Easy | 4 mi @ 8:30-8:45 | 1 mi @ Easy | 6 |
| Fri | 08-28 | Lift | | Upper body — weighted dips, lat pulldowns, landmine press, cable rows, Pallof press. No running today. | | — |
| Sat | 08-29 | Long | | 11 mi @ 9:50-10:20, last 2 mi @ HMP 8:46 | | 11 |
| Sun | 08-30 | Rest | | Full rest day (optional easy walk / yoga) | | — |

_…weeks 8–12 trimmed from this example…_

---

## Rendering conventions

These are the exact projection rules the plan-builder and plan-adjust skills follow when regenerating PLAN.md from plan.json. Template documentation — not part of the rendered file.

- **Header:** `# {athlete} — {goal} Training Plan`, then a bold goal line: target time, goal pace, race date with its weekday in parentheses (computed, never guessed), week count, and the `generated` date.
- **Paces table first**, straight from `plan.json.paces`, so every `@ range` in workout text stays consistent with a single source. Add the one-line use hints shown above.
- **One-line schedule legend** summarizing the weekly microcycle.
- **Week heading:** `## Week {index} — {phase} · {weekly_miles} mi`, followed by an italic `_{focus} · begins {MM-DD}_` line. Cutback weeks say so in the focus text.
- **Seven-column day table:** `Day | Date | Type | Warm-up | Workout | Cool-down | Mi`, always 7 rows, Monday first — rest days are rows too.
- **Dates render as MM-DD** (strip the year); the year lives in plan.json.
- **Null/absent fields render empty**, not as "null" or "-".
- **Zero-mile days render `—`** (em-dash) in the Mi column, never `0`.
- **Sidecar strength renders as an italic sub-row** directly under its run day: `_Strength: …_` in the Workout column, all other cells empty.
- **Lift days** put the exercise summary in the Workout column and `—` in Mi; the structured `lift_details` stay in plan.json.
- **Pipe characters in workout text are replaced with `/`** so they cannot break the table.
- **Completed days may append the actual** as a trailing line in the Workout cell (e.g. `✓ 10.1 mi @ 9:47 — on target`) once sync evidence exists; keep the planned text intact above it.
