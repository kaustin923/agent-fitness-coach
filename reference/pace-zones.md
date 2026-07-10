# Pace zones

How training paces are defined, derived, and sanity-checked. Every pace a plan prescribes comes from this file. Zones are stored in `athlete/plan.json` under `paces` and displayed in the athlete's declared units (the marathon methodology works in min/mi; the general tables below also give min/km). Convert with 1 mile = 1.60934 km, and always do the arithmetic in python — never in your head.

## Zone definitions

The canonical zone set matches the `paces` keys in `templates/plan.schema.json`. Long runs live in the easy zone; strides are a cue, not a zone you spend miles in.

| Zone key | Effort | What it is for |
|---|---|---|
| `recovery` | Very easy, almost embarrassingly slow | Shake out the legs the day after hard work |
| `easy` | Conversational — if you can't chat, slow down | Most miles live here; also the long-run pace (time on feet) |
| `marathon` | Goal race rhythm, controlled | Race rhythm — rehearse it in long-run finishes |
| `tempo` | Comfortably hard, ~1 hr race effort | Threshold work; continuous blocks |
| `interval` | 5K effort, controlled | VO2max repeats (800 m / 1200 m style) |
| `strides` | Short, fast, relaxed | 100 m bursts of turnover after easy runs; never a sustained pace |

Day types map onto zones like this (used by run grading in `reference/tracking.md`):

| Day type | Zone |
|---|---|
| Easy | easy |
| Recovery | recovery |
| Shakeout | easy |
| Long | easy |
| Marathon-Pace | marathon |
| Tempo | tempo |
| Interval | interval |
| Race | marathon |

## Deriving zones from a goal time

For a race plan with a firm goal, every zone is an offset from marathon pace (MP), Daniels-style. Compute MP = goal time in seconds ÷ race distance in miles (26.22 for the marathon), then apply:

| Zone | Offset from MP (sec/mi) |
|---|---|
| marathon | MP − 4 to MP + 6 |
| easy (and long) | MP + 41 to MP + 71 |
| recovery | MP + 71 to MP + 101 |
| tempo | MP − 39 to MP − 24 |
| interval | MP − 84 to MP − 69 |
| strides | ~MP − 2:04 (short bursts only) |

Worked example — a 3:45:00 marathon goal: 13,500 s ÷ 26.22 mi ≈ 514.9 s; the exemplar anchors at MP = 8:34/mi (514 s) and every offset below is exact from that anchor:

| Zone | Pace (min/mi) |
|---|---|
| recovery | 9:45–10:15 |
| easy / long | 9:15–9:45 |
| marathon | 8:30–8:40 |
| tempo | 7:55–8:10 |
| interval | 7:10–7:25 (peak phase: 7:05–7:20) |
| strides | ~6:30 |

Two intentional wrinkles, both easy to lose when regenerating:

- **Peak-phase sharpening.** In the Peak phase the interval prescription text tightens 5 s/mi (7:10–7:25 → 7:05–7:20) while the zone table keeps the base range. Write the sharpened range into the workout text; do not update the `paces` table.
- **Race-week drift.** Race-week shakeouts are prescribed slower than the easy zone (9:30–10:00, or "very easy"). Regenerating race week from the zone table alone makes the shakeouts too fast.

These offsets were hand-derived for an athlete around 8:30–8:40 MP. They hold well for goal paces roughly between 7:00 and 10:00/mi; outside that band, cross-check with a fitness-derived ladder below and keep a human-review step — always validate the goal itself with Riegel before trusting the zones built on it.

For a **non-marathon goal race** (5K, 10K, half), the same ladder applies via a marathon-equivalent conversion:

1. Riegel-convert the goal time to its marathon equivalent (see "Riegel race-time prediction" below).
2. MP = equivalent time in seconds ÷ 26.22 mi.
3. Apply the offset table above to that MP.
4. Add the race-specific zone as an extra `paces` key — e.g. `half` — set to the goal pace itself (banded −4/+6 s like the marathon zone), so race-rhythm workouts have a home.
5. Cross-check the derived easy zone against the athlete's observed easy pace and prefer the slower of the two.

Worked example — Alex Rivera's 1:55:00 half: goal pace (HMP) = 115 min ÷ 13.11 mi ≈ 8:46/mi. Marathon equivalent = 115 × 2^1.06 ≈ 239.7 min ≈ 3:59:45, so MP ≈ 9:09/mi. The offsets give easy 9:50–10:20 and tempo 8:30–8:45, and the extra `half` key holds 8:42–8:52 (the goal pace with the race-rhythm band) — exactly the zones in the `templates/athlete-profile.md` example.

## Deriving zones from current fitness

When there is no goal time (general fitness, base building) or you want to sanity-check one, derive the ladder from evidence, in this priority order:

1. **Confirmed easy-pace seed** — if the athlete has a known, verified easy pace (from recent Strava data or a confirmed answer), derive the entire ladder from it and ignore everything else. Seed must be 240–1200 sec/mi (4:00–20:00/mi) to be valid; reject anything outside that band as a data error.

   | Zone | Offset from easy seed (sec/mi) |
   |---|---|
   | easy | seed |
   | long | seed + 6 |
   | recovery | seed + 30 |
   | tempo | seed − 54 |
   | interval | seed − 90 |

2. **Recent race time** — convert race pace (min/km) with these offsets, overriding the defaults table below:

   | Zone | Offset from race pace (min/km) |
   |---|---|
   | easy (and long) | race pace + 1:30 to + 2:00 |
   | tempo | race pace + 0:15 to + 0:30 |
   | interval | race pace − 0:15 to − 0:30 |

   If the recent race is a different distance than the plan's target, translate it first with Riegel (below). Jack Daniels' VDOT tables are an acceptable substitute when you have a clean recent race result.

3. **No data at all** — use the experience-level defaults in the table further down.

Whichever ladder you use: **trust observed over stated.** Pull recent activities and compute the athlete's actual easy pace; athletes routinely self-report easy paces 30–60 s/mi slower than their device data shows — trust the device. Weight observed pace roughly twice as heavily as user-typed race times.

## Riegel race-time prediction

To translate a result at one distance into an equivalent at another:

```
T2 = T1 × (D2 / D1)^1.06
```

where T1 is the known finish time at distance D1 and T2 the predicted time at D2 (any consistent distance units).

Worked example: an athlete whose recent 10-mile race averaged 8:00/mi (1:20:00) projects, via Riegel, to

```
T2 = 80.0 min × (26.22 / 10)^1.06 ≈ 222 min ≈ 3:42
```

a ~3:42 marathon — so a 3:45 goal is **slightly conservative**: keep it, but record a mid-build decision point ("if MP long-run finishes feel easy for two consecutive weeks, consider converting to a stretch goal").

Use Riegel for: (a) validating a stated goal against a recent race and recording a conservative/aggressive verdict, and (b) seeding zones from a race at a different distance. The 1.06 exponent assumes the athlete is trained for the target distance; be skeptical of predictions across more than about a 2–3× distance jump (a 5K PR predicts a marathon poorly for a low-mileage runner).

## Heart-rate zones

Prefer real zones from the athlete's platform (the Strava MCP tool `get_athlete_zones`) over anything computed. When you must derive them, use the max-HR model with boundaries at approximately 63 / 78 / 86 / 93 % of max HR:

| Zone | % of max HR | Worked example (max ≈ 200) | Feel |
|---|---|---|---|
| Z1 | ≤ 63% | ≤ 125 | Recovery, very light |
| Z2 | 63–78% | 126–156 | Easy aerobic — easy and long runs live here |
| Z3 | 78–86% | 157–171 | Steady / marathon effort |
| Z4 | 86–93% | 172–186 | Threshold — tempo work |
| Z5 | ≥ 93% | 187+ | VO2max — interval repeats |

Estimate max HR from the highest value observed in recent hard efforts when available; 220 − age is a weak last resort (individual error is ±10–15 bpm). Pace-to-HR mapping: recovery/easy Z1–Z2, long Z2, marathon Z3, tempo Z3–Z4, interval Z4–Z5. On hot or humid days coach by effort and heart rate instead of pace — prescribed paces assume reasonable conditions.

## Default paces by experience level

When no seed, race time, or goal exists, start from these ranges (the default tables below are given in min/km with min/mi conversions; the plan's `paces` strings are stored in the athlete's declared units, and run distances are stored in miles as a storage convention — see `templates/plan.schema.json`):

| Run type | Default range (min/km) | Approx. (min/mi) | Note |
|---|---|---|---|
| Easy / Recovery | 5.9–7.0 | 9:30–11:15 | Conversational |
| Long run | 5.9–7.0 | 9:30–11:15 | Same as easy |
| Tempo | 4.6–5.2 | 7:24–8:22 | Comfortably hard |
| Interval (work) | 3.7–4.5 | 5:57–7:14 | |
| Interval (recovery jog) | 6.2–7.5 | 10:00–12:04 | |
| Fartlek | easy 6.2 / fast 4.3 | — | No single target pace |
| Hill repeats | effort-based | — | Set target pace to null |
| Progression | 6.2 → 5.0 | — | Record the average as the pace field |
| Race | from target time | — | Else use the tempo range |

Adjust within each range by experience:

- `new_to_running` — slow end of every range, then add a further +0.5 min/km; run/walk intervals, never continuous quality.
- `some_experience` — middle of the range.
- `solid_base` / `experienced` — fast end of the range.

Volume gate: if current weekly mileage is under 15 km, week 1 gets easy paces only — no tempo or interval work.

## Server-style sanity clamps

The source products learned to never trust a generated number's range, only its type — the model occasionally emitted 2:30/km easy runs and 1000 km marathons. Before presenting any plan, validate every pace deterministically (in python) against two independent checks:

1. **Relative check** — every derived zone must sit within ±20 s/mi of its documented ladder-derived value (the MP offsets, the easy-seed offsets, or the race-pace offsets above). A zone further off than that was not derived; it was invented.
2. **Absolute validity windows** (running plans) — wide bands that catch type-level nonsense:

   | Zone | Window (min/km) | Approx. (min/mi) |
   |---|---|---|
   | interval | 3.4–5.5 | 5:28–8:51 |
   | tempo | 3.7–6.0 | 5:57–9:39 |
   | easy | 4.5–7.5 | 7:14–12:04 |

   The slow edges are set so the MP-offset ladder's full validity window passes: at MP 10:00/mi the ladder yields interval 8:36–8:51 and tempo 9:21–9:36, both inside their windows.

One scope note: the MP-offset ladder is validated for marathon goal paces of roughly 7:00–10:00/mi. Outside that window, do not stretch the offsets — re-derive the zones from a recent race via Riegel instead.

Companion distance clamps: the 0.5–2.0 km warm-up/cool-down clamp (rounded to the nearest 0.5 km) applies **only** to metric general-fitness plans — whole-mile plans use 1–2 whole miles instead. A session's total distance clamps to 0.5–100 km (2 decimal places). Structural clamps for interval reps and lifts live with the generation invariants in `reference/training-rules.md`.

A value that fails either check is a symptom: re-derive the ladder rather than shipping a clamped number.
