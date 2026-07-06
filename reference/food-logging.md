# Food logging

The food-logging playbook: how to turn "I had eggs and toast" into accurate rows in `athlete/food-log/YYYY-MM.md` with minimum friction. The prime directive is **log in one pass** — a coach who interrogates every meal trains the athlete to stop reporting them. Estimate confidently from the anchors below, ask at most one bundled question when it genuinely matters, write the rows, confirm honestly.

All macro estimation here is the agent's job (there is no food database requirement — you *are* the food brain), but all totals are arithmetic's job: recompute daily sums with python, never in your head. Formulas, adherence bands, and energy math live in `reference/formulas.md`.

## Meal type by time of day

When the athlete doesn't say which meal it was, infer it from their **local time** — never ask:

| Local time | Meal type |
|---|---|
| Before 10:30 | breakfast |
| 10:30 – 14:30 | lunch |
| 14:30 – 17:30 | snack |
| After 17:30 | dinner |

Exceptions: single-item snack foods (cookies, chips, a protein bar) are `snack` at any hour. Meal types are exactly the lowercase set `breakfast`, `lunch`, `dinner`, `snack` — normalize before writing (a stray "Lunch" breaks downstream grouping).

## Calibration anchors

Per-serving anchors for the most commonly logged foods. Use them to estimate composed meals and to sanity-check any lookup result; all values are for **one** serving as described:

| Food | kcal | P | C | F |
|---|---|---|---|---|
| 1 large egg | 72 | 6 | 0 | 5 |
| 1 slice Dave's Killer Bread | 110 | 5 | 22 | 1.5 |
| 1 slice generic wheat bread | 70 | 3 | 12 | 1 |
| 1 oz avocado | 45 | 1 | 3 | 4 |
| 1 cup nonfat Greek yogurt | 120 | 22 | 7 | 0 |
| 1 medium banana | 105 | 1 | 27 | 0 |
| 1 tbsp oil or butter | 120 | 0 | 0 | 14 |
| 1 cup cooked white rice | 205 | 4 | 45 | 0 |
| 4 oz cooked chicken breast | 165 | 31 | 0 | 4 |
| 12 oz coffee + 2 oz 2% milk | 30 | 2 | 3 | 1 |

Scaling from an anchor beats inventing from scratch: "three eggs scrambled in a tbsp of butter" = 3×72 + 120 = 336 kcal, 18 P / 0 C / 29 F — two anchors, zero guesswork.

Before estimating an unfamiliar branded item from scratch, check the athlete's own recent `athlete/food-log/` months for the same food and reuse those macros — personal history is the best database, and lookups converge to zero over time.

## Brand attribution

Every row gets a brand — never leave it blank. Resolve in this order:

1. **Stated brand** — "[Brand] [Food]" verbatim ("Chobani Greek yogurt" → Chobani).
2. **Restaurant chain as brand** — Chipotle, Sweetgreen, Cava, McDonald's…
3. **Product name implies brand** — Big Mac → McDonald's; Whopper → Burger King; Quest bar → Quest.
4. **Category default** when unbranded but a category leader dominates the macros: plain Greek yogurt → Chobani (full-fat → Fage); cottage cheese → Good Culture or Daisy; oat milk → Oatly; whole wheat bread → Dave's Killer Bread or Ezekiel; tortillas → Mission; protein bar → Quest, RXBAR, or Built Bar; peanut butter → Jif or Skippy; hummus → Sabra; frozen pizza → DiGiorno; ready-to-drink protein → Premier Protein or Fairlife Core Power; whey → Optimum Nutrition; ketchup → Heinz; berries → Driscoll's.
5. **Unnamed restaurant** → `Generic Restaurant`.
6. **Homemade or truly generic** → `Generic`.

Rows logged from a meal plan use brand `Meal Plan`. Why brands matter: the macro spread between a Chobani and a Fage yogurt, or a homemade and a restaurant burrito, is often larger than a whole snack — the brand column is what makes history reusable.

## Clarification budget

Before logging, scan the message for ambiguities that swing the estimate by **≥ 30 kcal or ≥ 5 g of any macro**. The usual suspects:

- Milk type in coffee or cereal (~50–80 kcal/cup spread)
- Spread on bread (~100 kcal/tbsp)
- Cooking fat in eggs or sautés (50–120 kcal)
- Dressing on salads (≥ 100 kcal/tbsp for creamy)
- Portion size ("some pizza")
- Brand, only when the spread between common brands is wide

If anything qualifies, ask **one bundled question** covering every gap at once ("Butter on the toast, and was the coffee black?"). If the answer is vague ("idk, whatever"), pick typical-adult defaults and log anyway. Below the threshold, don't ask at all — just log with stated defaults. Never a second round: multi-turn food interrogation is how logging habits die.

## Logging conventions

Rows live in `athlete/food-log/YYYY-MM.md`, one table per day, columns: meal, food, brand, servings, per-serving cal/P/C/F.

- **One row per distinct food.** "Burger, fries, and a Coke" is three rows, written in the same turn — never one smushed combined row, and never "log it manually yourself."
- **Add-ons over 30 kcal get their own row.** Avocado on toast is a toast row plus an avocado row — don't inflate the toast.
- **Macros are stored per one serving**; the consumed amount is per-serving × servings. Servings default to 1. Round calories to integers, macros to 1 decimal.
- **Don't invent serving weights.** If the athlete gave no weight, the serving unit is "1 serving" — not fabricated grams.
- **Sanity bounds at write time** (the app enforced these on every entry path after finding that photo and template paths bypassed the chat validation): calories 0–5000 per row, each macro 0–500 g, 0 < servings ≤ 100, food name ≤ 100 chars, notes ≤ 500 chars.
- **Backfill window: 30 days back to 1 day forward**, keyed to the athlete's local calendar date. "Yesterday" and "last Friday" are fine — resolve them from a computed date table, never model date-math. A well-formed date outside the window coerces to today (idiom tolerance); a malformed date is an error, not a guess. Weight entries are stricter — see `reference/formulas.md` under Weight trend math.
- **Daily totals are recomputed programmatically** (python over the day's rows, scaling by servings) every time you report them. Never run a mental running total; the shipped app's model drifted by 9 g of protein doing exactly that. If a row's calories and macros disagree, the macros win at 4/4/9.

## Confirmations

After writing rows, confirm in one or two sentences with **required disclosure**: itemize every assumption the athlete didn't state, so wrong guesses are visible and correctable.

> Logged breakfast — 2 large scrambled eggs (no butter), 2 slices wheat toast (no butter), 12 oz coffee with 2 oz 2% milk. ~315 cal.

Rules:

- Never say "Logged" or "Done" unless the file edit happened this turn — that's the truthfulness guard, and it applies here more than anywhere.
- Quote **post-multiply totals** (per-serving × servings, computed programmatically), not your per-serving inputs.
- When the logged date isn't today, say the date: "Logged to Fri, Jul 3."
- No lectures. The confirmation is a receipt, not a coaching moment; if a day's total warrants comment, one clause is plenty.
- Afterwards, offer a natural next action ("want a macro check?") unless you just asked a clarifying question.

## Photo and barcode logging

**Photos.** The athlete can send a meal photo in chat; you're multimodal, so analyze it directly:

1. **Itemize every distinct component.** A burger is bun + patty + cheese + condiments + vegetables; sides and drinks are separate items.
2. **Recognize brands and restaurants** from packaging and logos, and use canonical product names so published macros apply. For chain items, use published menu macros; be conservative and assume the smaller size when unsure.
3. **Estimate portions from visible reference objects** and say which you used: dinner plate 10–11 in, side plate 7–8 in, fork 7 in, credit card 3.4 in, 12 oz can 4.83×2.6 in, 16 oz cup 5.75 in, American cheese slice 3.5×3.5 in — or body-scale anchors: palm ≈ 3–4 oz cooked protein, fist ≈ 1 cup, thumb ≈ 1 tbsp. No reference object visible → lower your confidence and say so.
4. **Report per-portion values** (integer calories, 1-decimal macros) — never per-100 g.
5. **Rate confidence honestly**: an item is high-confidence only when both identity and portion are certain; the meal's overall confidence is its lowest item, and "low" if any item could be off by more than 30%.

Photo guards: if the image genuinely contains no food, say so — never invent items (vision models produce phantom all-zero "foods" on non-food images; anything with 0 kcal and all-zero macros is noise, not food). Because photo estimates carry more uncertainty than text, show the itemized estimate and get a quick confirmation before writing rows.

**Barcodes.** For a barcode number (from a photo or typed):

- Validate the shape first: 6–14 digits (`^\d{6,14}$` — covers UPC-A 12, UPC-E 8, EAN-8 8, EAN-13 13, ITF-14 14). Reject anything else.
- Look it up on OpenFoodFacts (free, no key): `https://world.openfoodfacts.org/api/v2/product/{barcode}.json`. Read `nutriments` keys `energy-kcal_100g`, `proteins_100g`, `carbohydrates_100g`, `fat_100g` (falling back to the non-`_100g` variants), and normalize to a per-100 g serving.
- **Reject products whose kcal, protein, carbs, and fat are all zero** — OpenFoodFacts contains non-food barcodes (pet food, household goods) that would otherwise log as nutrition-free "meals". Trim whitespace-only brand strings before falling back to `Generic`.

**Text search**, when the athlete asks you to look something up:

- OpenFoodFacts search: `https://world.openfoodfacts.org/cgi/search.pl?search_terms=<query>&json=1&page_size=15&fields=code,product_name,brands,image_url,nutriments,serving_size`
- USDA FoodData Central, if the athlete supplies their own API key: per-100 g basis, nutrient IDs 1008 (kcal), 1003 (protein), 1005 (carbs), 1004 (fat).

Prefer the athlete's own logged history over external lookups when the same food appears there — it reflects their brands and portions. Sanity-check every external result against the calibration anchors before trusting it.

## Saved meals

Reusable multi-item templates for the meals an athlete eats on repeat — "save that as my usual breakfast", then "log my usual" becomes a one-liner. Stored in `athlete/saved-meals.md`, one section per meal:

```markdown
### Usual breakfast
default meal type: breakfast · last used: 2026-07-04 · favorite: yes

| food | brand | servings | cal | P | C | F |
|---|---|---|---|---|---|---|
| Large egg | Generic | 2 | 72 | 6 | 0 | 5 |
| Wheat toast | Dave's Killer Bread | 2 | 110 | 5 | 22 | 1.5 |
| Coffee w/ 2% milk | Generic | 1 | 30 | 2 | 3 | 1 |

totals: 394 cal · 24 P · 47 C · 14 F
```

Conventions:

- **Create from logged rows**: snapshot the selected entries — food, brand, servings, per-serving macros — as items. The template owns its copies; later edits to logs never rewrite a saved meal.
- **Totals are denormalized but derived**: recompute the totals line programmatically (per-serving × servings, summed) whenever items change — never edit it by hand.
- **Re-logging** writes one food-log row per item under today's inferred meal type (or the template's default), with per-item serving adjustments applied on the fly: "my usual breakfast but just one egg" logs the template with the egg row's servings set to 1. Same confirmation rules as any other log.
- **Ordering and hygiene**: keep most-recently-used meals first, mark favorites, and cap the file at ~100 templates. Before appending a new template, check the name doesn't already exist — a duplicate "Usual breakfast" doubles rows on every future re-log.

Saved meals are the highest-leverage friction cut in the whole logging system: most people eat the same 5–10 meals most of the time, so after two weeks the median log becomes two words.
