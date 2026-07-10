# Weekly review template

This is the skeleton the weekly-review skill fills every Monday (or on demand) for the last completed Monday–Sunday week, written to `athlete/reviews/{YYYY-Www}.md` (ISO week of the reviewed week's Monday, e.g. `2026-W34.md`).

Three rules govern it:

1. **Compute first, narrate second.** Every value in "The numbers" and "Run by run" is computed programmatically (python) from `athlete/plan.json`, `athlete/log.json`, the food log, `athlete/weight-log.csv`, and `athlete/goals.md` before a single sentence is written. Narrative wraps around fixed numbers; it never adjusts one.
2. **Grades are three-valued.** `On target` / `Faster than target` / `Slower than target`, per `reference/tracking.md` — no failure language, and slower is a caution, not a verdict on the athlete.
3. **Adjustments are triggered, not vibes.** Suggest changes only when a trigger in `reference/training-rules.md` ("Plan adjustment rules") fires — at most 3, each with a reason and a specific action. At ≥80% completion, suggest nothing.

---

## The skeleton

```markdown
# Weekly review — {YYYY-Www}

**Week {n} of {total} — {phase} phase** · {MM-DD} – {MM-DD} · written {YYYY-MM-DD}

> {One-line verdict, e.g. "Strong week — every quality session landed."}

## The numbers

- **Runs:** {done}/{planned} completed ({pct}%)
- **Lifts:** {done}/{planned}
- **Miles:** {actual} of {planned} planned ({+/-x} this week)
- **Plan to date:** {actual} of {planned} mi ({x} mi {ahead|behind})
- **Training streak:** {n} days (consecutive planned training days completed, per reference/tracking.md)
- **Logging streak:** {n} days · **Macro adherence:** {n}/7 days
- **Weight:** {start} → {end} {units} ({+/-x}/wk trend)
- **4-week volume (actual):** {w-3} → {w-2} → {w-1} → {this} mi

## Run by run

| Day | Date | Planned | Actual | Avg pace | Grade |
|---|---|---|---|---|---|
| {Ddd} | {MM-DD} | {title} | {x mi | — missed} | {m:ss} | {grade | —} |

## Nutrition

{Adherent days, average calories vs target, protein average vs target — computed
from the food log month file(s). One or two observations, no guilt over zeros:
if nothing was logged all week, say the data is missing, not that the athlete failed.}

**Energy balance:** {average daily net vs TDEE and its band, per reference/formulas.md
("Energy balance bands") — directional, never precise. Omit the line when no health data exists.}

## Weight

{Weigh-ins this week and the smoothed trend vs goal, per reference/formulas.md
("Weight trend math"). Omit the section when weight tracking is off.}

## Goals

{One line per goal in athlete/goals.md: title, current/target, and whether the pace
reaches the end_date. Celebrate completions once — never re-celebrate. Omit the
section when no goals exist.}

## What went well

- {2–4 concrete, earned observations — cite the numbers above}

## What to watch

- {1–3 forward-looking cautions: near-miss triggers, fatigue signs, pace drift}

## Adjustments

| Trigger (reference/training-rules.md) | This week | Fired |
|---|---|---|
| Completion < 60% → reduce run frequency | {pct}% | {Yes/No} |
| Same weekday skipped in consecutive weeks → move that session | {…} | {Yes/No} |
| Fatigue-cited misses → reduce volume | {…} | {Yes/No} |

{If fired: numbered suggestions, max 3, each "because {reason} → {specific action}",
and offer to run plan-adjust. If none fired: "No structural changes this week."}

## Next week

**Week {n+1} — {phase} · {miles} mi{, cutback}.** Key sessions:

- {Ddd MM-DD}: {title}
- {Ddd MM-DD}: {title}
- {Ddd MM-DD}: {title}
```

---

## Filled example

<details>
<summary>athlete/reviews/2026-W34.md — Alex Rivera, week 6 of 12 (fictional)</summary>

# Weekly review — 2026-W34

**Week 6 of 12 — Build phase** · 08-17 – 08-23 · written 2026-08-24

> Solid week: all three quality sessions landed, one easy run missed.

## The numbers

- **Runs:** 3/4 completed (75%)
- **Lifts:** 2/2
- **Miles:** 23.2 of 26 planned (−2.8 this week)
- **Plan to date:** 132.8 of 135.0 mi (2.2 mi behind)
- **Training streak:** 4 days (reset by Monday's miss, rebuilt Tuesday through Saturday)
- **Logging streak:** 12 days · **Macro adherence:** 5/7 days
- **Weight:** 61.3 → 61.2 kg (135 lb; −0.1 kg/wk trend)
- **4-week volume (actual):** 24.0 → 18.0 → 25.3 → 23.2 mi

## Run by run

| Day | Date | Planned | Actual | Avg pace | Grade |
|---|---|---|---|---|---|
| Mon | 08-17 | Easy · 3 mi | — missed | — | — |
| Tue | 08-18 | Intervals · 5 x 0.5 mi @ 7:45-8:00 | 7.0 mi | 9:16 | On target |
| Thu | 08-20 | Tempo · 4 mi @ threshold | 6.1 mi | 8:51 | Faster than target |
| Sat | 08-22 | Long · 10 mi, last 2 @ HMP | 10.1 mi | 9:47 | On target |

## Nutrition

Adherent 5 of 7 days. Averages: 2,010 cal vs the 2,050 target, protein 118 g vs 120 g — right where a race build should sit. Both misses were low-carb days before quality sessions; front-load carbs on Monday and Wednesday evenings instead.

**Energy balance:** averaged roughly +100 kcal/day net vs TDEE — on target band; fueling is keeping pace with the build.

## Weight

Two Monday weigh-ins: 61.3 kg (08-17), 61.2 kg (08-24). Trend is flat (−0.1 kg/wk) — exactly right while training load climbs. Fueling is working.

## Goals

- **Complete 40 planned runs before race day** — 23/40 with six weeks to race day; on pace.
- **Run 100 miles in August** — 72.4 of 100 mi with a 28-mile week ahead; on pace.

## What went well

- Every quality session graded `On target` or better — the second consecutive week of clean HMP segments in the long run, which is the evidence the week-8 goal decision needs.
- The long run hit 10.1 mi at 9:47 with the final 2 mi at race rhythm — the single most race-specific session so far.
- Both lifts landed on schedule — the strength work is holding up through the biggest run weeks of the build.
- 12-day logging streak; the nutrition picture is trustworthy because the data is complete.

## What to watch

- Thursday's tempo came in 16 s/mi fast. One is fine; a pattern means the threshold range needs re-deriving — or that easy days are being raced. Keep tempo honest.
- Monday's easy run was skipped once (travel). One skip is noise; a second consecutive Monday miss fires the move-that-session trigger.

## Adjustments

| Trigger (reference/training-rules.md) | This week | Fired |
|---|---|---|
| Completion < 60% → reduce run frequency | 75% | No |
| Same weekday skipped in consecutive weeks → move that session | Mon skipped ×1 | No |
| Fatigue-cited misses → reduce volume | none cited | No |

No structural changes this week.

## Next week

**Week 7 — Build · 28 mi.** Biggest week of the build so far. Key sessions:

- Tue 08-25: Intervals · 5 x 0.5 mi @ 7:45-8:00 w/ 0.5 mi jog (4.5 mi)
- Thu 08-27: Tempo · 4 mi @ 8:30-8:45
- Sat 08-29: Long · 11 mi, last 2 @ HMP 8:46

</details>
