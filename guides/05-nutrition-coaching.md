# Nutrition coaching

Training tells your body what to adapt to; food decides whether it can. This guide explains how the coach handles the nutrition half of the job — where your macro targets come from, how food logging stays painless enough to actually happen, and how weigh-ins close the loop back to the targets.

Everything here was battle-tested in the iOS app this repo is distilled from, and one architectural rule from that app governs all of it: **the model converses, the arithmetic decides.** In the app, every macro number the LLM produced was recomputed deterministically on the server and overwritten before saving — the model was never trusted with math. The agent version keeps that discipline: the coach runs every formula in python and narrates the result. The formulas themselves live in one place, `reference/formulas.md`; this guide walks them, but that file is the source of truth.

## Macro targets from first principles

The whole calculation is five steps, each of which exists for a reason you can explain to a skeptical friend.

**1. Basal metabolic rate.** Mifflin-St Jeor, the best-validated resting-energy equation for the general population, from four profile fields — sex, age, height, weight (`reference/formulas.md`, `## BMR (Mifflin-St Jeor)`).

**2. Maintenance (TDEE).** BMR is what you'd burn in a coma; maintenance adds your actual life. Two paths, and this is where this coach differs from a calculator website: if at least 7 of your last 28 days have wearable active-energy data in `athlete/health/daily.csv`, maintenance = BMR + your *measured* mean active energy. Only without that data does it fall back to the classic activity multipliers (`## Maintenance calories (TDEE)`, `## Activity multipliers`). The two paths can disagree by hundreds of calories; measured wins. The coach always tells you which method it used and how many days of data backed it — transparency about estimation is required output, not optional color.

**3. Goal delta.** You pick a weekly rate; the coach converts it to a daily calorie delta at roughly 7700 kcal per kg of body weight and labels the menu honestly — 0.5 lb/week is "Recommended", 2.0 is "Aggressive". Endurance and race goals get a flat +200 kcal over maintenance for training carbohydrate instead of a rate (`## Goal deltas and guardrails`).

**4. Guardrails.** The requested delta is clamped — deficits capped at min(1000, 25% of maintenance), surpluses at min(500, 15%) — and the result is floored at max(1200 kcal, 12 kcal per kg). When a clamp engages, the coach reports both the requested and applied numbers and says why. Hard floors and refusal conditions are in `reference/safety.md`.

**5. Macro split.** Protein and fat are set from body weight (protein by goal, 1.6–1.8 g/kg; fat 0.8 g/kg with a 50 g floor), and carbs absorb whatever calories remain. Then — the subtle step — **final calories are recomputed from the macros** at 4/4/9, and that recomputed number is what gets saved, so the grams and the calorie target can never disagree (`## Macro split`).

Here is the whole pipeline for a concrete athlete — a 30-year-old female, 168 cm, 70 kg, cutting at 1.0 lb/week, with 12 of the last 28 days carrying wearable data averaging 430 active kcal:

```
BMR         = 10×70 + 6.25×168 − 5×30 − 161            = 1439 kcal
maintenance = 1439 + 430 (wearable path, 12 days)       = 1869 kcal
requested   = −499 kcal/day (1.0 lb/week)
deficit cap = min(1000, floor(0.25 × 1869)) = 467  →  applied = −467 (clamped)
base        = max(1200, floor(1869 − 467))              = 1402 kcal
protein     = floor(70 × 1.8) = 126 g     fat = max(50, floor(70 × 0.8)) = 56 g
carbs       = floor((1402 − 126×4 − 56×9) / 4)          = 98 g
final       = 126×4 + 98×4 + 56×9                       = 1400 kcal
```

Note two things a naive calculator gets wrong. The requested 499-kcal deficit was *clamped* to 467 because it exceeded 25% of her measured maintenance — she finds out, with the reason, instead of silently getting a harsher target. And the saved calorie figure is 1400, not 1402, because it was re-derived from the grams she'll actually eat. The rationale saved alongside the targets in `athlete/macros.md` covers exactly three things: which maintenance method was used, how the weekly rate became a daily delta (called an approximation, because it is one), and whether the guardrails intervened.

## The setup interview

Targets are set by the `nutrition-setup` skill in a short conversation ported from the app's macro-setup chat — five phases, two of which are just confirmation:

1. **Goal.** Lose fat / build muscle / maintain / endurance training. Internally the coach classifies goals by pattern, never by exact string — two production bugs in the app came from exact-matching goal labels.
2. **Rate.** Only for weight-change goals: the 0.5–2.0 lb/week menu for a cut, lean (+200) vs standard (+400 kcal/day) for a bulk.
3. **Profile confirmation.** Height, weight, age, sex, activity level, read back from `athlete/profile.md` — "does this look right?" — never re-asked from scratch, never computed from unsaved conversation state.
4. **Compute.** All of the math above, in python.
5. **Present and confirm-save.** The numbers only — four lines, no lecture — and nothing is written to `athlete/macros.md` until you say save. Targets are always adjustable later, and the coach says so.

Two ordering rules from hard experience. First, *goal change comes first*: if you say "recalculate for a cut" while your stored goal is maintain, the coach updates the profile's goal before recomputing — never recalc-then-discover-the-goal-was-wrong. Second, a recalculation is always confirmed before it runs; replacing your targets is a destructive act (`reference/safety.md`, `## Confirm-before-destructive`).

## Food logging that sticks

The food log is the highest-churn file in the system, which means the enemy is friction. The prime directive, straight from the app's food brain: **log in one pass.** A coach that interrogates every meal trains the athlete to stop reporting meals — and no formula survives an empty log.

The complete playbook is `reference/food-logging.md`; these are the load-bearing rules:

- **You are the food database.** The coach estimates macros directly, calibrated against a table of per-serving anchors (a large egg is 72 kcal, a tablespoon of oil 120, four ounces of chicken breast 165 — `## Calibration anchors`). Scaling from anchors beats inventing numbers, and your own logging history beats both: before estimating a food from scratch, the coach checks whether you've logged it before.
- **One clarifying question, ever.** Before logging, the coach scans for ambiguities that would swing the estimate by at least 30 kcal or 5 g of a macro — milk type, cooking fat, dressing, portion. If anything qualifies, it asks *one bundled question* covering every gap; if the answer is "idk, whatever," it logs with typical defaults. Below the threshold it doesn't ask at all. There is no second round (`## Clarification budget`).
- **One row per food, brands always.** "Burger, fries, and a Coke" is three rows written in the same turn; add-ons over 30 kcal (the avocado on the toast) get their own row; every row gets a brand, resolved through a stated-brand → chain → category-default → `Generic` ladder (`## Brand attribution`). Meal type is inferred from your local clock, never asked (`## Meal type by time of day`).
- **Confirmations disclose assumptions.** "Logged breakfast — 2 large scrambled eggs (no butter), 2 slices wheat toast (no butter), 12 oz coffee with 2 oz 2% milk. ~315 cal." Every guess you didn't state is itemized so a wrong one is visible and correctable in five seconds. And the truthfulness guard applies with full force: the coach never says "Logged" unless the file edit happened that turn.
- **Totals are computed, not remembered.** Daily sums are per-serving values × servings, recomputed programmatically every time they're reported. The app's model once drifted 9 g of protein running a mental total; this coach doesn't run mental totals.

### Photos and barcodes

Send a meal photo and the coach analyzes it directly — itemizing every component, reading brands off packaging, estimating portions from visible reference objects (a dinner plate is 10–11 inches; your palm is roughly 3–4 oz of cooked protein) and saying which reference it used. Confidence is rated honestly: the meal's confidence is its *least* certain item, and because photos carry more uncertainty than text, the coach shows the itemized estimate for a quick confirmation before writing rows.

Barcodes are looked up on OpenFoodFacts after a shape check (6–14 digits), with a guard the app learned the hard way: any product whose calories and all three macros are zero gets rejected — the barcode database contains pet food and household goods that would otherwise log as nutrition-free "meals". The full protocol, including the search endpoints, is in `reference/food-logging.md`, `## Photo and barcode logging`.

### Saved meals

Most people eat the same 5–10 meals most of the time, which makes saved meals the single biggest friction cut in the system. "Save that as my usual breakfast" snapshots the logged rows into a named template in `athlete/saved-meals.md`; from then on "log my usual" is the entire interaction, with per-item tweaks applied on the fly ("my usual but just one egg"). Conventions — snapshot semantics, recomputed totals, duplicate-name checks — are in `reference/food-logging.md`, `## Saved meals`.

## The feedback loop: adherence and weight trend

Targets without feedback are decoration. Two loops keep them honest.

**Adherence.** A logged day counts as adherent when calories land within ±10% of target and protein within ±15% (`reference/formulas.md`, `## Macro adherence bands`). Bands, not bullseyes, because food logging is estimation — a coach that calls 1730 kcal a "miss" against a 1789 target teaches you to stop logging. The adherence count over the last 30 days feeds the weekly review, goal progress, and the once-a-day "macros on point" celebration (calories within 10% *and* every macro within 15% — `reference/insight-rules.md`, `## Celebrations`).

**Weight trend.** Weigh-ins go to `athlete/weight-log.csv`, one row per date, upserted — and a weigh-in logged for today also updates the profile weight that feeds every future BMR calculation. The coach reads the last 14 days as a trend, converts the delta to an actual weekly rate, and compares it against the target rate from `athlete/macros.md` (`## Weight trend math`). Day-to-day fluctuation is noise and gets treated as noise: the one recalculation trigger is a move of **2 kg or more** against your previous entry, at which point the coach *offers* — never auto-runs — a fresh calculation. No weigh-in for 14 days earns one gentle prompt during progress conversations, nothing more.

Daily energy balance rounds out the picture: on days you've logged food, the coach reconciles intake against BMR plus measured active energy and classifies the net into six bands from large surplus to severe deficit (`## Energy balance bands`). The framing rule is non-negotiable — TDEE is an estimate and food calories are your estimates, so net balance is presented as a **directional trend signal, never a precise deficit**. And on days with nothing logged, there is no deficit math at all: an empty log is missing data, not a zero-calorie day.

## Meal planning and groceries

Ask for a meal plan and the coach generates one — 1 to 14 days, 3 to 5 meals per day (3 is breakfast/lunch/dinner; 4 adds a snack; 5 is breakfast, snack, lunch, snack, dinner) — against your targets, your dietary restrictions (which are absolute, no exceptions), and your training schedule from `athlete/plan.json`. It writes the plan to `athlete/meal-plan.md` with an ingredient table and computed totals per meal and per day.

The app's most instructive meal-planning bug is baked into the procedure: language models systematically undershoot calories, producing sensible-looking days that sum to 70–85% of target. The fix that worked has two halves — instruct the generation to sum each day and enlarge portions until it lands within **95–105% of calories and 90–110% of protein**, and then *verify those sums in python anyway*, because meal and day totals are always sums of ingredients, never the model's claimed numbers. Training days get +15–20% carbs and about +10% calories; rest days hold protein and trim carbs.

From the plan, the grocery list is pure aggregation: sum ingredient quantities across days grouped by name and unit, categorize by keyword into store sections (Protein, Produce, Dairy, Grains, Oils & Condiments, Beverages, Other), and write `athlete/grocery-list.md` with checkboxes. Any planned meal can be logged to the food diary as written — one row per ingredient, brand `Meal Plan` — which is what the "your meal plan has lunch queued — want me to log it as written?" nudge offers.

## Fueling endurance training

Endurance athletes get the same machinery with different emphases:

- **The target itself** uses endurance protein (1.6 g/kg) and the flat +200 kcal training allowance rather than a deficit — and if you're cutting *while* training for a race, the guardrail caps matter more, not less.
- **Carbs move with the schedule.** The legacy iOS engine periodized by day type — +45 g carbs (+180 kcal) on run days, +90 g (+360 kcal) on long-run days over the rest-day baseline — and that remains the right instinct even with a single daily target: the coach steers carbs toward training days, both in meal plans and in nudges like the pre-run check (fewer than 30 g of carbs on board with a run pending earns "grab a banana or toast 30–60 min out" — `reference/insight-rules.md`).
- **Underfueling is watched, politely.** The training-day low-energy alert fires only when today is a training day, you've logged at least one food item, and consumption is under 40% of TDEE; the stricter pre-workout flag requires intake below 30% of BMR with something already logged. Both thresholds carry the guard the app learned at 6 a.m.: an empty log before breakfast is the universal morning state, not a crisis, and the coach never scolds it. Week-level, two severe-deficit days (or four moderate ones) flag high fueling risk (`reference/formulas.md`, `## Energy balance bands`).
- **Post-session, one window matters:** 20–40 g of protein within two hours of finishing, surfaced once via the post-workout flash rule and then dropped.

The point of all of it — the formulas, the bands, the one-question budget — is a nutrition coach you'll still be talking to in month three. Precision that kills the logging habit is worthless; a slightly fuzzy log that never misses a day is what the math actually needs.

Where next: the interview that sets all this up is `guides/01-intake-and-preferences.md`; how the numbers surface day-to-day is `guides/06-surfacing.md`; the safety rails around every calorie decision are `reference/safety.md`.
