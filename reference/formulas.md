# Energy and macro formulas

Every calorie and macro number in this project comes from this file. Skills cite these sections by heading; no other file may restate these values differently.

**Compute, don't estimate.** In the shipped app this repo is distilled from, the model was never trusted with arithmetic: after every macro calculation, the server recomputed each number deterministically and overwrote the model's output, flagging an override whenever calories drifted by more than 10, protein or fat by more than 5 g, or carbs by more than 10 g. Give yourself the same treatment — run every formula below in python (or another real calculator), then narrate the result. Mental math is how coaching numbers drift.

Storage is metric (kg, cm). Convert for display only, using exactly: lbs = kg × 2.20462; kg = lb × 0.45359237; cm = (ft×12+in) × 2.54.

Inputs come from `athlete/profile.md` (sex, birth year, height_cm, weight_kg, goal, activity level) and `athlete/health/daily.csv` (active energy). If a field is missing, fill it in one question — or proceed on a recorded assumption per the onboarding skill's `## Skips and assumptions`, disclosed in one line — never a silent default.

## BMR (Mifflin-St Jeor)

Basal metabolic rate — what the body burns at complete rest.

```
male:   BMR = 10×weight_kg + 6.25×height_cm − 5×age + 5
female: BMR = 10×weight_kg + 6.25×height_cm − 5×age − 161
other / prefer not to say: mean of the male and female results
age = current_year − birth_year
```

Why: Mifflin-St Jeor is the best-validated resting-energy equation for the general population, and it needs only four profile fields.

Worked example — male, born 1992 (age 34 in 2026), 178 cm, 82 kg:
`10×82 + 6.25×178 − 5×34 + 5 = 820 + 1112.5 − 170 + 5 = 1767.5 ≈ 1768 kcal/day`.

For comparison — female, age 29, 165 cm, 63 kg:
`10×63 + 6.25×165 − 5×29 − 161 = 1355.25 ≈ 1355 kcal/day`.

## Maintenance calories (TDEE)

Total daily energy expenditure — the calorie level at which weight holds steady. Two estimation paths; always prefer real data.

1. **Wearable path** (preferred). If at least 7 of the last 28 days have active-energy data in `athlete/health/daily.csv` (window anchored to the athlete's local calendar date):

   ```
   maintenance = BMR + mean(active_kcal over the days that have data)
   ```

2. **Multiplier fallback.** Fewer than 7 days of data:

   ```
   maintenance = BMR × activity_multiplier   (see Activity multipliers)
   ```

Why: an activity multiplier is a guess about lifestyle; measured active energy is the athlete's actual output. The two can disagree by hundreds of kcal — when they do, the measured number wins.

Always record which method was used (and how many days of data backed it) when saving targets to `athlete/macros.md`. Transparency about the estimation method is required output, not optional color.

Worked example — the 82 kg male above (BMR 1767.5), 16 days of wearable data averaging 520 active kcal/day:
`maintenance = 1767.5 + 520 = 2287.5 ≈ 2288 kcal/day`.
The multiplier fallback at "moderately active" would have said `1767.5 × 1.55 ≈ 2740` — a 450 kcal overshoot versus his measured reality. This is why the wearable path is preferred.

A related but distinct quantity: **today's TDEE** for the daily energy check is `BMR + today's active kcal` (no multiplier, no 28-day mean) — see Energy balance bands.

## Activity multipliers

| Level | Multiplier | Meaning |
|---|---|---|
| Sedentary | 1.2 | 0 workouts/week |
| Lightly active | 1.375 | 1–2 workouts/week |
| Moderately active | 1.55 | 3–4 workouts/week |
| Very active | 1.725 | 5+ workouts/week |

These brackets are canonical — the onboarding question quotes them verbatim.

Normalize whatever the athlete said ("light", "pretty active", "Light (1–2/wk)") to one of these four levels *before* multiplying. The app once silently defaulted unmatched strings to 1.55 — overshooting a sedentary user's maintenance by roughly 29%. If the stated level doesn't map cleanly, ask.

Deriving the level from data instead of asking:

- From wearable mean active kcal/day over the last 28 days: `<200` → Sedentary; `200–400` → Lightly active; `400–600` → Moderately active; `≥600` → Very active.
- From the training plan's days/week: 1–2 → Lightly active; 3–4 → Moderately active; 5+ → Very active.

## Goal deltas and guardrails

**Classify the goal by pattern, never by exact string.** Two production bugs came from exact-matching goal labels. Lowercase the goal, replace underscores with spaces, then:

- lose ⇔ matches `lose|cut|lean|deficit|fat loss`
- gain ⇔ matches `gain|build|bulk|muscle|strength|mass`
- otherwise maintain (this also covers "general health")
- endurance/race goals are their own case (below)

**Rate menu.** The athlete picks a weekly rate; label the ends honestly:

| Goal | Options | Notes |
|---|---|---|
| Lose | 0.5 ("Recommended") / 1.0 / 1.5 / 2.0 ("Aggressive") lb/week | Default 1.0 if unstated |
| Gain | Lean bulk +200 kcal/day (default) / Standard bulk +400 kcal/day | As daily surplus; rate default 0.5 lb/week |
| Endurance / race | Flat +200 kcal/day over maintenance | Extra carbohydrate for training |
| Maintain | 0 | — |

**Rate → daily delta.** One kg of body weight ≈ 7700 kcal:

```
requested_delta_kcal_per_day = round(rate_lb_per_week × 0.45359237 × 7700 / 7)
```

That is ≈ rate × 499 — effectively identical to the classic 3500 kcal/lb model (rate × 500). Either constant is fine; never mix the two inside one calculation. Negative for losing, positive for gaining. This translation is an approximation of biology, not a law — say so when presenting.

**Guardrail caps.** Clamp the requested delta:

```
deficit_cap  = min(1000, floor(0.25 × maintenance))
surplus_cap  = min(500,  floor(0.15 × maintenance))
applied_delta = clamp(requested_delta, −deficit_cap, +surplus_cap)
```

**Calorie floors.** Then floor the result:

```
base_calories = max( max(1200, floor(12 × weight_kg)), floor(maintenance + applied_delta) )
```

Never present a target below 1200 kcal/day or 12 kcal per kg of body weight, whichever is higher — see `reference/safety.md` for the hard floors and when to refuse entirely. When the applied delta differs from the requested one, report both and say why ("you asked for 2 lb/week; I capped the deficit at 25% of maintenance so training and recovery don't collapse").

Worked example — 82 kg male, maintenance 2288, lose at 1.0 lb/week:
requested = −499; deficit_cap = min(1000, floor(0.25×2288)) = 572, so applied = −499 (not clamped); floors: max(1200, floor(12×82)=984) = 1200; base_calories = max(1200, floor(2288−499)) = **1789 kcal**.

Clamped example — 52 kg sedentary female, 160 cm, age 45 (BMR 1134, maintenance 1361), requesting 2.0 lb/week:
requested = −998; deficit_cap = min(1000, floor(0.25×1361)) = 340 → applied = −340 (clamped, report it); base_calories = max(max(1200, 624), floor(1361−340)=1021) = **1200 kcal** (floor engaged, report that too).

## Macro split

Protein and fat are set from body weight; carbs absorb the remaining calories. Energy per gram: **protein 4, carbs 4, fat 9**.

Protein by goal (g per kg of body weight):

| Goal | g/kg |
|---|---|
| Lose fat | 1.8 |
| Gain muscle | 1.8 |
| Maintain / general health | 1.7 |
| Endurance / race prep / unknown | 1.6 |
| Emergency minimum (cascade only) | 1.4 |

```
protein_g = floor(weight_kg × g_per_kg)
fat_g     = max(50, floor(weight_kg × 0.8))
carbs_g   = floor((base_calories − protein_g×4 − fat_g×9) / 4)
```

**Negative-carb cascade** (very light athletes on aggressive deficits): if carbs_g comes out negative, degrade gracefully — (1) drop fat to the 50 g floor and recompute carbs; (2) if still negative, drop protein to 1.4 g/kg and recompute; (3) if still negative, set carbs to 0.

**Clamps:** protein 80–350 g, carbs 0–800 g, fat 40–250 g.

**Final calories are recomputed FROM the macros** — `calories = protein_g×4 + carbs_g×4 + fat_g×9` — and that recomputed value is what gets saved, not the earlier calorie target. Why: after floors and clamps, the grams are what the athlete will actually eat; displayed calories must agree with them. Rounding guard: because grams are floored, the recomputed total can land a few kcal under a binding calorie floor — when it does, add carb grams (4 kcal each) until the recomputed total clears the floor.

Worked example — continuing the 82 kg lose-fat athlete at base 1789 kcal:
protein = floor(82×1.8) = 147 g; fat = max(50, floor(82×0.8)) = 65 g; carbs = floor((1789 − 588 − 585)/4) = 154 g; final calories = 147×4 + 154×4 + 65×9 = **1789 kcal** (happens to match exactly here).

Cascade example — 110 kg athlete somehow held to 1200 kcal (illustrative only): protein = floor(110×1.7) = 187 g, fat = floor(110×0.8) = 88 g → carbs = floor((1200 − 748 − 792)/4) = −85 g. Step 1: fat → 50 g, carbs = floor((1200 − 748 − 450)/4) = 0 g. Recomputed calories = 187×4 + 0 + 50×9 = 1198 kcal — 2 kcal under the binding 1200 floor, so the rounding guard adds 1 g carbs → final 1202 kcal. (In practice the guardrail caps prevent a 110 kg athlete from ever landing at 1200.)

When saving to `athlete/macros.md`, include a short rationale covering: which maintenance method was used (wearable vs multiplier, and how many days of data), how the weekly rate translated to kcal/day (call it an approximation), and whether the delta was clamped by the guardrails and why.

## Macro adherence bands

A logged day counts as **adherent** when, using totals computed as per-serving values × servings (see `reference/food-logging.md`):

```
|day_calories − target_calories| ≤ 0.10 × target_calories
AND |day_protein − target_protein| ≤ 0.15 × target_protein
```

**Adherence count** = number of adherent days in the last 30, judged against the current targets in `athlete/macros.md`.

**"Macros on point"** (the daily celebration condition, fired at most once per day): calories within ±10% *and* each of protein, carbs, and fat within ±15% of target. Celebration cadence and etiquette live in `reference/insight-rules.md`.

Why bands, not exact numbers: food logging is estimation. ±10% calories / ±15% macros rewards consistent behavior without demanding false precision — a coach who calls 1730 kcal a "miss" against a 1789 target teaches the athlete to stop logging.

Worked example — targets 1789 kcal / 147 g protein. Bands: calories 1789 ± 179 (1610–1968), protein 147 ± 22 (125–169). A day totaling 1730 kcal and 131 g protein is adherent; a day at 1730 kcal and 118 g protein is not.

## Weight trend math

Storage: `athlete/weight-log.csv`, columns `date,weight_kg,source` — one row per local calendar date, upsert by date (a same-day re-log overwrites). `source` enum (this list is canonical): `chat`, `checkin`, `healthkit`, `manual`.

- Convert on entry: kg = lb × 0.45359237, rounded to 2 decimals. Sanity range 20–350 kg (44–771 lb); refuse values outside it.
- Backfill window: 30 days back to 1 day forward. **Reject** malformed or out-of-window dates for weight — never coerce them to today, because a coerced backfill silently overwrites today's real weigh-in.
- A weigh-in logged for *today* also updates `weight_kg` in `athlete/profile.md` (it feeds future BMR calculations); backfilled entries don't.

**Trend** = latest − earliest over the last 14 days of entries, reported in the athlete's declared units (lb = kg × 2.20462). When discussing progress, show up to the last 5 entries and the delta. Actual weekly rate = (delta_kg ÷ days spanned) × 7; compare it against the target rate from `athlete/macros.md`, or — when a `weight_target` goal is active in `athlete/goals.md` — against the pace that goal implies.

**Recalculation trigger:** when today's weigh-in differs from the previous logged entry by **≥ 2 kg** and macro targets already exist, offer — never auto-run — a macro recalculation. Don't nudge on smaller moves; daily fluctuation nudges erode trust. If there's been no weigh-in for 14 days, ask gently during progress conversations only — never as a standalone nag.

Worked example — entries over the last 14 days: 83.1 → 82.8 → 82.5 → 82.4 → 82.2 kg. Trend = −0.9 kg (−2.0 lb) over 14 days ≈ 0.45 kg/week, against a 1.0 lb/week (0.45 kg/week) target: on pace, say so with the numbers.

## Energy balance bands

Daily reconciliation of intake against expenditure:

```
today_TDEE = BMR + today_active_kcal        (from athlete/health/daily.csv)
net        = calories_consumed − round(today_TDEE)
```

Compute this **only when at least one food row is logged today**. Consumed = 0 is the universal 6 a.m. state, not an 800-kcal deficit — treating it as literal produces fake crisis warnings.

| Net (kcal) | Band |
|---|---|
| net > +500 | Large surplus |
| +200 ≤ net ≤ +500 | Mild surplus |
| −200 ≤ net < +200 | On target |
| −500 ≤ net < −200 | Mild deficit |
| −800 ≤ net < −500 | Moderate deficit |
| net < −800 | Severe deficit |

Framing rule (non-negotiable): TDEE is an estimate built from a wearable plus BMR, and food calories are the athlete's estimates. Present net balance as a **directional trend signal, never a precise deficit or surplus**. Only bring up an imbalance beyond 500 kcal when it's directly relevant to what the athlete asked. On days with no food logged, skip deficit math entirely (see also the adaptive-engagement rules in `reference/insight-rules.md`).

**Weekly fueling risk** — over the last 7 daily nets, with severe days = count(net < −800) and deficit days = count(net < −500):

| Condition | Risk |
|---|---|
| severe days ≥ 2 | High |
| deficit days ≥ 4 | High |
| deficit days ≥ 2 | Moderate |
| deficit days ≥ 1 | Low |
| otherwise | None |

At week grain the surplus side collapses: classify the weekly average as one of surplus / balanced / mild deficit / moderate deficit / severe deficit.

Worked example — BMR 1768, active energy today 610 → today_TDEE = 2378; consumed 1810 → net = −568 → moderate deficit. Coach voice: "You're trending around 550–600 under today — fine on a cut, but it's a tempo day tomorrow, so don't skimp at dinner."

## Energy score

A weekly 0–100 composite: **40 points balance, 30 protein, 30 training completion.** Compute over the last completed Monday–Sunday week.

```
balance_score    = (days with |net| ≤ 300) / days_in_week × 40
protein_score    = min( mean over days-with-a-target of (protein_consumed / protein_target), 1.0 ) × 30
completion_score = (workouts_completed / workouts_planned) × 30
energy_score     = min(100, round(balance_score + protein_score + completion_score))
```

Rules and edge cases:

- Exclude rest and active-recovery sessions from both completion counts — the counting conventions live in `reference/tracking.md`.
- No protein data for the week → assume a ratio of 0.5 (15 points), not zero.
- A week with no data at all scores a neutral 50, not 0.
- A plan-free week has no completion denominator: score only the balance and protein components and say the score is partial — don't fabricate a completion term.
- Companion metric, **consistency score** = round(days with any calories logged ÷ 7 × 100).

Why these three: eating near the appropriate target, hitting protein, and doing the planned training are the three levers this coach actually manages — the score is a one-glance summary of all three, not a judgment.

Worked example — 4 of 7 days within ±300 net (22.9), mean protein ratio 0.86 (25.8), 4 of 5 planned workouts done (24.0): energy score = round(72.7) = **73**. Consistency: 6 of 7 days logged → 86.
