# Training rules

The methodology for building and adjusting training plans. It was distilled from a real marathon build (Pfitzinger/Douglas 18/55, Hal Higdon Intermediate, and Daniels informed the structure) and from a shipped plan-generation product; the 15-week marathon plan below is the worked exemplar that everything generalizes from. Paces come from `reference/pace-zones.md`; plan-vs-actual reconciliation lives in `reference/tracking.md`; the plan itself is stored per `templates/plan.schema.json`.

Two ground rules before anything else:

- **The athlete's constraints — and wishes — are firm.** Which days they can run, which day hosts the long run, which day is full rest, formatting preferences like whole-mile totals — the plan bends to the athlete's life, never the reverse. Encode constraints as hard structure, not suggestions. The same deference extends to wishes that cut against this file's defaults (a faster ramp, 7 days a week, a longer long run): advise once, concretely, then build what they chose and record it in `meta.methodology` — never re-warn on later turns, never quietly steer the plan back toward the default.
- **Every check in this file is executable.** Run the invariant checklist programmatically (python) before presenting any plan. Arithmetic violations (sums, dates, calendar agreement) are always fixed before presenting; preference-rule deviations the athlete chose are recorded, not refused.

## Periodization

Split any race build into four phases by fraction of total plan length (non-overlapping, recomputed from the 15-week exemplar below):

| Phase | Portion of plan | Focus |
|---|---|---|
| Base | first ~27% | Re-establish structure, aerobic volume |
| Build | ~27–55% | Introduce race-pace work, threshold blocks |
| Peak | ~55–87% | Race-specific work, biggest weeks |
| Taper | final ~13%, race week included | Shed fatigue, keep sharpness |

Taper **length** comes from the by-distance table in `## Taper and race week` (1–3 weeks), never from the fraction — the fraction only says where the taper starts in a plan the exemplar's size.

Cutback (recovery) weeks land every 3rd–4th week: cut weekly volume 20–25%, shorten the long run 3–5 mi, reduce interval reps and/or recovery, keep the weekly structure identical. The week after a cutback resumes just **above** the previous peak.

The marathon exemplar (15 weeks, race on the Sunday of week 15):

| Weeks | Phase | Notes |
|---|---|---|
| 1–4 | Base | Cutback at week 4 |
| 5–8 | Build | MP work enters the long run at week 5; cutback at week 8 |
| 9–13 | Peak | Two 20-milers (weeks 11 and 13); cutback at week 12 |
| 14 | Taper | −25% volume, sharpener interval session |
| 15 | Race | ~14 easy shakeout miles + 26.2 |

Every week runs Monday–Sunday, and the exemplar's fixed microcycle (a firm athlete constraint, reused as a sensible default) is: Mon easy + lower-body strength, Tue intervals, Wed easy, Thu tempo, Fri upper-body strength (no running), Sat long run, Sun full rest. Two quality sessions per week; the long run sits the day before the rest day.

Plan length: weeks from start to race, clamped to roughly 10–18 for a race build (4–24 for general plans). Taper length comes from the by-distance taper table below (1–3 weeks).

## Weekly volume progression

Guardrails, in order of precedence:

1. Weekly volume grows at most ~15% in load weeks (the exemplar runs +3–4 mi, about 9–14%).
2. The long run never exceeds the previous **peak** long run by more than 2 mi (+1–2 mi per load week, with cutbacks every 3rd–4th week); recovery weeks after a cutback are exempt from week-over-week comparison.
3. Cutback weeks drop 20–25% from the prior week; the next load week resumes just above the old peak.
4. Peak long run arrives at least 2 weeks before taper; for the marathon, the final 20-miler sits 3 weeks out.

The exemplar's full ladder (run miles only; the race is included in week 15's total):

| Week | Phase | Miles | Long run | MP miles in LR | Notes |
|---|---|---|---|---|---|
| 1 | Base | 28 | 10 | — | Re-establish structure |
| 2 | Base | 32 | 12 | — | |
| 3 | Base | 35 | 14 | — | |
| 4 | Base | 27 | 11 | — | Cutback / absorb |
| 5 | Build | 38 | 15 | 1 | MP intro |
| 6 | Build | 39 | 16 | 2 | |
| 7 | Build | 43 | 17 | 3 | Peak threshold volume begins |
| 8 | Build | 32 | 13 | 2 | Cutback / absorb |
| 9 | Peak | 44 | 18 | 4 | Marathon-specific |
| 10 | Peak | 45 | 19 | 5 | |
| 11 | Peak | 46 | 20 | 6 | Peak week |
| 12 | Peak | 35 | 15 | 3 | Cutback / sharpen |
| 13 | Peak | 43 | 20 | 8 | Race simulation |
| 14 | Taper | 32 | 13 | 3 | Taper begins (−25%) |
| 15 | Race | 40.2 | 26.2 | — | 14 shakeout miles + race |

Long-run ladder: 10, 12, 14, 11, 15, 16, 17, 13, 18, 19, 20, 15, 20, 13 — never more than 2 mi above the prior peak (the 11→15, 13→18, and 15→20 steps are post-cutback recoveries, exempt from week-over-week comparison), two 20s at three and five weeks out.

Starting volume and frequency by running background (for athletes without an exemplar-sized base):

| Background | Runs/week | Character |
|---|---|---|
| new_to_running | 2–3 | Run/walk intervals (e.g. run 1 min / walk 2 min), 15–20 min total; consistency over intensity |
| some_experience | 3–4 | Easy continuous running, ≤10% weekly mileage increase |
| solid_base | 4–5 | Tempo + intervals allowed, moderate volume increases |
| experienced | 5–6 | Full periodization and advanced workouts from the start |

Distance defaults for general plans: easy runs 3–5 km for beginners (not 5+ miles), 5–8 km intermediate, 8–13 km experienced; the long run is ~1.5× the longest easy run of that week; the recovery run is the shortest run of the week, minimum 2 km.

## Walking and general-health progression

For general-health athletes whose base modality is walking (usually paired with light strength), the run ladder's logic carries over with minutes as the currency:

- **Prescribe by duration, not distance.** Walk sessions are `type: "Walk"` days with `duration_min` set; they carry no run miles, so `weekly_miles` stays a running-only number and the whole-mile rule doesn't apply. Unlike bonus Cross-Train movement, planned Walk sessions count toward completion and the training streak (`reference/tracking.md`, `## Completion stats`).
- **Weekly minutes grow at most ~10–15% in load weeks** — the same guardrail as run mileage. A sensible cold start is 3 × 20–30 min; someone already walking daily starts from their observed volume, exactly like runners.
- **One long walk per week**, growing toward 60–90 min and never more than 10–15 min above the previous peak — the walking analogue of the 2-mile long-run cap.
- **Cutback weeks land every 3rd–4th week**: weekly minutes drop 20–25%, structure unchanged, same as the run ladder.
- **Intensity cue: brisk.** You can talk, but you couldn't sing — purposeful enough to raise the breathing without ending the conversation. Once the base is comfortable, one or two walks a week may add pickups (3–5 × 2–3 min at a deliberately quicker clip).
- **Optional light-strength pairing**: 2 short full-body sessions per week using the beginner structure in `## Strength programming` (RPE 7, ~2 reps in reserve), placed away from the long walk.

## Workout construction

Prescription text is part of the contract — graders parse it (see `reference/tracking.md`), so use these exact templates. Pace ranges come from the plan's `paces` table; `{easy}`, `{tempo}`, `{interval}`, `{mp}` below are ranges like `9:15-9:45`.

**Intervals** (VO2max, one per week, e.g. Tuesday):

```
{R} x {D} mi @ {interval} w/ {J} mi jog ({W} mi)
```

- Work block `W = R×D + (R−1)×J` — recovery jogs happen only **between** reps, never after the last one. `5 x 0.5 mi w/ 0.25 mi jog` is 3.5 mi, not 3.75.
- Reps in 0.25 / 0.5 / 0.75-mi increments (≈ 400 m / 800 m / 1200 m); jogs 0.25 or 0.5 mi.
- Warm-up 1.5 mi @ easy, cool-down 1 mi @ easy by default (2 / 1.5 for a bigger session), sized so the session total lands on a whole mile.
- Alternate 800 m-rep and 1200 m-rep sessions week to week; the work block peaks at 5.5 mi. Cutback weeks cut reps and/or shorten the jog to 0.25 mi.

Exemplar interval progression (WU 1.5 / CD 1 unless noted):

| Week | Session | Work block |
|---|---|---|
| 1 | 5 x 0.5 w/ 0.25 jog | 3.5 |
| 2 | 5 x 0.5 w/ 0.5 jog | 4.5 |
| 3 | 4 x 0.75 w/ 0.5 jog | 4.5 |
| 4 | 3 x 0.5 w/ 0.5 jog | 2.5 (cutback) |
| 5 | 5 x 0.5 w/ 0.5 jog | 4.5 |
| 6 | 4 x 0.75 w/ 0.5 jog | 4.5 |
| 7 | 6 x 0.5 w/ 0.5 jog | 5.5 |
| 8 | 5 x 0.5 w/ 0.25 jog | 3.5 (cutback) |
| 9 | 4 x 0.75 w/ 0.5 jog | 4.5 (WU 2 / CD 1.5) |
| 10 | 6 x 0.5 w/ 0.5 jog | 5.5 |
| 11 | 6 x 0.5 w/ 0.5 jog | 5.5 |
| 12 | 5 x 0.5 w/ 0.25 jog | 3.5 (cutback) |
| 13 | 4 x 0.75 w/ 0.5 jog | 4.5 |
| 14 | 3 x 0.5 w/ 0.5 jog | 2.5 (taper sharpener) |
| 15 | shakeouts + strides only | — |

**Tempo** (threshold, one per week, e.g. Thursday) — continuous, so the distance is unambiguous:

```
{N} mi @ {tempo}
```

Warm-up/cool-down at easy pace. Exemplar arc (WU/tempo/CD): 1/2/1 → 1/3/1 ×2 → 1/2/1 (cutback) → 1/4/1 ×2 → 2/5/1 → 1/3/1 (cutback) → 2/5/1 → 1/6/1 ×2 → 1/4/1 (cutback) → 1/4/1 — tempo volume peaks at 6 mi in weeks 10–11. In the taper the tempo slot converts to marathon rhythm: `4 mi @ MP {mp} (race rhythm)`, typed `Marathon-Pace`, not `Tempo`.

**Long runs** — steady early, then marathon-pace finishes from the start of Build:

```
{N} mi steady @ {easy}                                (Base)
{E} mi @ {easy}, last {M} mi @ MP {mp}                (MP finish)
{E} mi @ {easy}, then {M} mi @ MP {mp}                (MP finish, larger block)
12 mi @ {easy}, then 6 mi @ MP {mp}, then 2 mi easy   (peak-week sandwich)
Race simulation: 12 mi @ {easy}, then 8 mi @ MP {mp}  (race sim, 3 weeks out)
```

Distance convention (graders parse it — see `reference/tracking.md` `## Run grading`): in the `last {M} mi` form, `{E}` is the session **total**, inclusive of the MP finish — week 7's 17-miler with a 3-mile MP finish reads `17 mi @ {easy}, last 3 mi @ MP {mp}`, and the day's title and `total_miles` carry that same inclusive total. The `then` forms are additive segments that sum to the total (12 + 6 + 2 = the 20-mi sandwich).

MP-mile ramp across the exemplar: 0,0,0,0 → 1, 2, 3, 2 (cutback) → 4, 5, 6, 3 (cutback) → 8 (race sim) → 3 (taper). Rules of thumb: the easy portion caps around 14 mi while the MP finish grows; the biggest MP block (8 mi) belongs to the race-simulation week, not the peak-volume week.

**Strides and shakeouts**:

```
{N} mi easy @ {easy} + {K} x 100m strides @ ~{strides}
```

Strides are 4–6 × 100 m after easy runs, twice a week from Build onward; race week uses 4×, 4×, 3× on its three shakeout days.

**Formatting conventions** (imperial plans): warm-ups and cool-downs round to the nearest 0.25 mi (typically 0.5–1 mi, rendered as `1.5 mi @ {easy}`); work segments ≤5 mi round to 0.5 mi, above 5 mi to whole miles; render whole numbers bare (`1`, not `1.0`). Metric plans round to 0.5 km. Narrative paces use the athlete's units; structured `plan.json` fields keep the conventions in `templates/plan.schema.json`. Day titles follow `Type · headline` (`Tempo · 5 mi @ threshold`).

**Descriptions**: every workout carries 2–3 personalized coaching sentences — what the session is for, how it fits the week, one practical tip. Never generic filler, and title, type, and details must all describe the same discipline (no "Swimming" title over a leg circuit). Rest-day text explains what today's rest is recovering from.

**Duration estimates** for sessions without one: long run 90 min, interval 60, other runs 45; lifts `max(30, exercises×8 + 15)`; cross-train 45; active recovery 30. Clamp all non-rest durations to 5–360 min. Rest days always carry duration null — never 0, never a floor value.

## The whole-mile rule and other invariants

The whole-mile rule is the exemplar athlete's firm preference and a good default — a preference rule, in force unless the current athlete waives it: **every run session totals a whole number of miles.** Warm-up + work + cool-down are chosen so the sum is an integer — a work block ending in .5 gets a 1.5-mi warm-up to absorb it. The invariant applies to the session **total**, not each segment (a 4.5-mi work block is legal). Race day's 26.2 is the sole intentional exception.

Before presenting any plan (new or adjusted), run this checklist in python. Two kinds of check live here: **arithmetic and structural integrity** (every item below except 2 and 5) always binds — fix violations before presenting, no exceptions; **preference and methodology rules** (2, whole miles; 5, the progression guardrails) are on by default but bend to the athlete's informed choice — a deviation they chose after one concrete risk note is recorded in `meta.methodology` and exempted from the check, never "fixed" behind their back. The original generator exits with `"Plan has fractional miles — fix before shipping."` — hold that bar for every check that's in force:

1. For every quality day: `warmup + wo_miles + cooldown == total_miles`.
2. For every run day: `total_miles` is an integer. Exempt types: `Walk`, `Cross-Train`, `Rest`, `Race` (26.2), `Lift`, `Shakeout` only if the athlete waives the rule for shakeouts (the exemplar keeps them whole).
3. For every interval day: the work block equals `R×D + (R−1)×J` and matches the parenthetical in the prescription text.
4. For every week: `weekly_miles == round(sum of total_miles over run days, 1)` — race day included, Walk/Cross-Train/Rest/Lift excluded.
5. The long run never exceeds the previous peak long run by more than 2 mi (post-cutback recovery weeks are exempt from week-over-week comparison); load-week growth ≤ ~15%; cutbacks present every 3rd–4th week.
6. Race-date alignment: the final week's `Race` day date equals `meta.race_date`, and the plan start is anchored so `start_date + (weeks−1)×7 + 6 days` lands on the race weekday. Verify the race date's weekday with python (`date.strftime('%A')`) and print it.
7. Every day's `date` falls inside `[meta.start_date, meta.end_date]`; a generated day outside the window is a bug, not a bonus (the source app silently dropped such days — log them instead).
8. Every declared rest weekday is actually `Rest` (or `Cross-Train`/active recovery) on **every** occurrence, including partial first and last weeks. Compute the literal list of matching dates in python; never trust date→weekday reasoning done in your head.
9. Every `weekday` field matches its `date` (computed, not assumed), and every week has exactly 7 day rows Monday–Sunday — the race entry **replaces** the final Sunday rest row, never appends an 8th day.
10. Rest days: `total_miles` 0, `duration_min` null.
11. Type/title/description/details all agree on discipline; paces fall inside the clamps in `reference/pace-zones.md`.
12. Structural clamps on generated numbers: interval repeat counts 1–50; a rep's meters never exceed the session's total distance ×1.05 (cap 60 km); rep duration ≤ 7200 s; recovery ≤ 1800 s or ≤ 5000 m; lift sets 1–20 (default 3); rest between sets 0–600 s; reps free text ≤ 24 chars (default "8-12"); exercise names ≤ 100 chars.

On success — with the whole-mile rule in force — say so the way the generator did: `Whole-mile check: OK (all runs are whole miles).`

## Taper and race week

Taper length and peak long run scale with race distance:

| Race | Taper | Peak long run |
|---|---|---|
| 5K / 10K | 1–2 weeks | 8–10 mi |
| Half marathon | 2–3 weeks | 10–12 mi (up to 14 for experienced) |
| Marathon | 3 weeks | 20–22 mi (≈80–85% of race distance; never beyond 22 mi) |
| Ultra | 2–3 weeks | Back-to-back long weekends instead of one peak run |

The marathon exemplar's taper: final 20-miler 3 weeks out; −25% volume 2 weeks out with a short `3 x 0.5 mi` sharpener and the tempo slot converted to `4 mi @ MP (race rhythm)`; race week is ~14 easy miles of shakeouts with strides (4×, 4×, 3× 100 m), prescribed **slower** than the easy zone (9:30–10:00, "very easy"), with the Friday upper-body session retained unchanged.

**Dress rehearsal** — scaled by race distance. For 5K through half marathon: one race-pace session 10–14 days out covering 40–60% of race distance, in race kit and shoes, practicing race-day fueling. For the marathon: the dress rehearsal **is** the race simulation — ~30% of race distance @ MP inside a long run, at least 14 days out (the exemplar's 8 mi within the week-13 20-miler: 12 mi easy + 8 mi @ MP) — plus a short race-rhythm tempo in the penultimate week (the week-14 `4 mi @ MP (race rhythm)`). Any session **added** inside a marathon taper is capped at ~4 mi @ MP.

**Combined run+lift taper**: week −3 lifting at 60% / running at 75%; week −2 upper-body lifting only at 40% / running 60%; week −1 no lifting, running ~40%.

**Race day**, verbatim from the exemplar (adapt names and paces):

- Warm-up: `Dynamic warmup + 2-3 min easy jog`
- Workout: `CHICAGO MARATHON 26.2 mi — target 3:45 (8:34/mi). Ease through the first mile in the crowd, then settle into goal pace. Hold it through 20, then race the final 10K.`
- Cool-down: `Walk, refuel, celebrate`

## Strength programming

Strength survives a race build but is subordinated to running quality:

- Lower-body lifting is capped at **RPE 7, ~2 reps in reserve**, and placed so the next day's quality run isn't compromised.
- **Never heavy lower-body lifting within 48 hours of a hard run** (tempo, interval, or long) — in either direction. Long runs never follow leg-heavy lifting.
- Upper-body sessions go on no-run days; easy runs may share a day with upper-body lifting.
- Rotate exercise selection on a 4-session cycle (`week_index % 4`) so 15 weeks aren't 15 identical sessions.

The exemplar's rotations, verbatim:

| # | Lower body (Monday) | Upper body (Friday, no running) |
|---|---|---|
| 1 | back squats, Romanian deadlifts, walking lunges, calf raises, core. RPE 7, ~2 reps in reserve. | bench press / push-ups, pull-ups, overhead press, dumbbell rows, planks. |
| 2 | front squats, hip thrusts, step-ups, single-leg calf raises, planks. RPE 7, leave 2 in reserve. | incline DB press, chin-ups, Arnold press, face pulls, hanging knee raises. |
| 3 | trap-bar deadlifts, Bulgarian split squats, glute bridges, calf raises, core. RPE 7. | weighted dips, lat pulldowns, landmine press, cable rows, Pallof press. |
| 4 | goblet squats, single-leg RDLs, reverse lunges, calf raises, anti-rotation core. RPE 7. | flat DB press, pull-ups, lateral raises, seated rows, ab-wheel rollouts. |

Both plan shapes from `templates/plan.schema.json` are allowed: strength as a sidecar string on a run day (`"strength": "Lower body (light, 2 RIR)"` — the marathon methodology's form) or a full `type: "Lift"` day with `lift_details` (exercises with name, sets, reps, rest_s). Structure by level: beginners full-body 2–3×/week; intermediate push/pull/legs or upper/lower; advanced body-part splits or advanced periodization. Compound movements primary, isolation as accessory. Equipment filters honestly: full gym = everything; home gym = dumbbells, bench, pull-up bar; minimal = bodyweight and bands.

Combined run+lift weekly caps: beginner 3 runs + 2 lifts; intermediate 4 + 3; advanced 5 + 4.

Strength-only plans: drop the run ladder entirely and progress the 4-session rotation linearly (add load or a rep week to week at RPE 7 / 2 RIR), with a lighter cutback week every 4th week — the same periodization skeleton, different currency.

Injuries override everything: completely avoid exercises that stress a listed injured area, and treat free-text notes ("avoid lunges") with the same force as structured injury fields — "knee injury" bans lunges, deep squats, plyometrics, and high-impact interval running, not just the named movement.

## Plan adjustment rules

Two tiers, mirroring the shipped products:

- **Single-day edits** (move one workout, tweak sets/reps or distance, change a title or description, mark a day rest): edit that day directly in `plan.json`, re-run the invariant checklist, re-render `PLAN.md`.
- **Plan-wide changes** (reschedule pattern, volume up/down, frequency change, skip-and-adapt after missed sessions, reprioritization): read **all** future days, produce a structured modification set (summary + per-day updates/deletes/inserts), apply it, then **re-read the file and narrate only from what it now says** — never from what you intended to write.

The 13 constraints for any plan-wide adjustment:

1. Minimize disruption — modify only what's necessary to honor the request.
2. Keep the overall plan structure (phases, cutbacks, quality-day cadence) intact.
3. Rescheduling keeps workout types and details; only dates move.
4. Volume reductions cut run distance or lift sets/duration by the requested percentage — don't silently delete sessions instead.
5. Priority changes mark the prioritized discipline's sessions as protected and record the preference in `meta.user_preferences`.
6. Skip-and-adapt redistributes missed volume across coming weeks without overloading any single week (progression guardrails still apply).
7. Frequency changes apply to **every** remaining week, not just the next one.
8. Never schedule heavy lower-body lifting within 48 hours of a hard run.
9. A field change keeps the day's identity — same slot, edited in place. Don't delete-and-recreate what is merely modified.
10. Inserts are only for genuinely new sessions; deletes only for genuine removals.
11. Retyping a day in place is allowed only toward `Rest`/`Cross-Train`; converting a day to (or between) run and lift types means replacing the day wholesale with a complete new definition — a run day needs its run fields, a lift day needs full `lift_details`. Clear stale fields (a day converted to rest keeps no miles, no exercises, `duration_min` null).
12. Set `duration_min` explicitly on any type change or insert (null for rest).
13. End with a clear summary of exactly what changed.

These constraints bind the coach's editing discipline. When the athlete explicitly requests something a training guardrail here (like #8) would block, the advise-once rule from the top of this file applies: one concrete risk note, then their way, recorded in `meta.user_preferences` — never refused, never silently unwound.

Plus three standing rules: never modify completed or skipped days (past days are history, not material); plan identity (`meta.goal`, race info, start date) is untouchable — an adjustment may move only `end_date` and `user_preferences`; and if you only examined part of the plan, say so — never claim plan-wide changes you didn't verify plan-wide.

**Weekly-review adjustment triggers** (computed by the weekly review, offered — never imposed):

| Signal | Suggestion |
|---|---|
| Completion < 60% | Reduce training frequency |
| Same weekday consistently skipped | Move that workout to a different day |
| Skips citing fatigue | Reduce volume |
| Completion ≥ 80% | No suggestions — don't fix what works |

At most 3 suggestions, each with a one-sentence reason and a specific actionable change. Separately, 3+ consecutive missed training days (days whose only sessions are rest or active recovery count neither way) warrant a gentle offer to reconfigure the plan — and if the athlete declines, don't offer again for 7 days.

Prefer adjusting an existing plan over regenerating from scratch: regeneration loses completed-day history and the athlete's accumulated tweaks.

## Grounding a plan in real data

Never build a plan from self-report alone. Before generating, pull the last 28 days of activities (Strava MCP `list_activities`, or the athlete's health files) and aggregate:

- Bucket: last 7 days = "this week"; days 8–28 = trailing 3-week baseline (divide totals by 3 for per-week figures).
- Compute: run count, total miles (meters ÷ 1609.34), average pace (total seconds ÷ total miles), longest recent run, days since last run and last lift, lifts per week, average daily active kcal (movement burn from the health files).
- Trend: this-week miles ÷ baseline per-week miles, using the bands in `reference/tracking.md` (≥110% ramping up, ≤80% backing off, else steady).

Then apply these directives:

- **Trust observed over stated.** People overestimate volume and forget how fast they actually run: athletes routinely self-report easy paces 30–60 s/mi slower than their device data shows — trust the device. Weight observed pace about twice as heavily as user-typed race times.
- Calibrate starting volume to the athlete's actual state — never prescribe 5 mi/week to someone running 30, and never triple someone's observed volume because their goal is ambitious.
- If the last-7-day volume is below 0.7× the trailing 3-week average (or pace is slowing sharply vs baseline), build a deload into week 1. The 0.7× trigger is canonical here — skills cite it rather than restating it.
- If the athlete claims no recent running but the data shows runs (or vice versa), ask — data can be someone else's watch, and memories can be wrong. Believe the user, then verify.
- Validate the goal with Riegel (`reference/pace-zones.md`) and record a conservative/aggressive verdict plus a mid-build decision point in `athlete/profile.md` (e.g. "if MP long runs feel easy for 2+ consecutive weeks, revisit the 3:45 goal").
- Quote the calibration back when presenting the plan — "built around your current 25 mi/week base and 9:15 easy pace" — so the athlete can correct bad data before week 1, not after.
- Record environmental watch-items (summer heat, altitude, travel) in the profile and coach by effort, not pace, on the days they bite.
