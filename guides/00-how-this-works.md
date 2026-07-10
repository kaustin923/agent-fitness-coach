# How this works

This repo is what's left of two shipped fitness products after you delete the apps.

The first was an iOS coaching app: a streaming AI coach with about 40 tools, a macro engine, food logging by text, photo, and barcode, workout plan generation and mid-flight adjustment, HealthKit sync, weekly summaries, and insight rules. The second was a marathon-training web app — a single self-contained HTML file backed by a Python plan generator and a live Strava sync — built by the author for his own Chicago Marathon 2026 build (3:45 goal). Both worked. And both, eventually, taught the same lesson: the app was never the product. The coaching logic was.

That logic — the formulas, the decision tables, the plan construction rules, the hard-won behavioral guardrails — turns out to be expressible as plain files. Once it is, any capable agent can run it. Files are the database. Skills are the features. The agent is the app.

## The translation

Every piece of app infrastructure has a file-and-agent equivalent. This table is the whole architecture:

| The apps had | This repo has |
|---|---|
| Supabase Postgres tables (`profiles`, `food_log_entries`, `weight_logs`, `planned_workouts`, …) | Plain files in `athlete/` (`profile.md`, `food-log/`, `weight-log.csv`, `plan.json`, `log.json`) |
| ~40 edge-function tools behind a streaming chat | Twelve skills in `.claude/skills/` — explicit, numbered procedures |
| An 8,800-line coach edge function with a per-turn "live context" assembly pipeline | `CLAUDE.md` + `COACH.md` + a session-start ritual that reads the same context from files |
| Push notifications (morning brief, evening food nudge, Monday summary, weigh-in prompts) | Optional scheduled routines that run the same skills on a cadence |
| HealthKit sync and a Strava webhook pipeline | The Strava MCP connector, or an Apple Health export you drop in |
| SwiftUI dashboard screens and a deployed web dashboard | A generated single-file `athlete/dashboard.html`, and an optional real deployment |
| Server-side clamps on every model-emitted number | "Compute with python, never in your head" rules throughout `reference/` |
| A paywall | Deleted |

Nothing essential was lost in the translation. Several things were gained: you can read your own database, diff your own training history, and fork your own coach.

## Files are the database

All of your data lives in `athlete/`. The repo ships only `athlete/README.md`; the skills create everything else at runtime, and the repo's `.gitignore` keeps it out of version control by default.

| File | Contents | Written by |
|---|---|---|
| `athlete/profile.md` | Identity (first name, sex male/female/other, birth year, timezone), body (height_cm, weight_kg, units imperial/metric), goal (cut/bulk/maintain/endurance/race + friendly label), constraints & schedule (run days, long-run day, rest day, strength days), preferences (surfacing prefs, check-in cadence, notification opt-ins), derived zones/paces, disclaimer acknowledgment date, `status: in-progress\|complete` + `missing:` list | onboarding, updated by all |
| `athlete/plan.json` | Canonical machine-readable training plan (schema: `templates/plan.schema.json`) | plan-builder, plan-adjust |
| `athlete/PLAN.md` | Human view rendered from plan.json — derived, never hand-edited | plan-builder, plan-adjust |
| `athlete/log.json` | `done` map (date → true), `activities` map (date → distance, pace, name, id, source), computed `fitness` block (7d/28d windows, weekly buckets, synced date) | strava-sync, healthkit-import, daily-checkin |
| `athlete/macros.md` | Current macro targets (calories/protein/carbs/fat), method + rationale, effective date, history | nutrition-setup |
| `athlete/food-log/YYYY-MM.md` | One table per day: meal, food, brand, servings, per-serving cal/P/C/F | food-log |
| `athlete/saved-meals.md` | Reusable meal templates for one-line logging (format: `reference/food-logging.md`) | food-log |
| `athlete/meal-plan.md` | Meal plan — created on demand | nutrition flows (nutrition-setup, food-log) |
| `athlete/grocery-list.md` | Grocery list — created on demand | nutrition flows (nutrition-setup, food-log) |
| `athlete/weight-log.csv` | `date,weight_kg,source` (upsert by date; source is one of `chat, checkin, healthkit, manual`) | onboarding, daily-checkin, food-log, healthkit-import |
| `athlete/health/daily.csv` | `date,active_kcal,steps,distance_m,exercise_min,stand_hours,weight_kg` | healthkit-import |
| `athlete/health/workouts.csv` | `id,date,start,end,duration_min,type,kcal,distance_km,source` | healthkit-import, strava-sync |
| `athlete/goals.md` | Active goals: id, title, type, target, current, end date, status | any skill — created on demand |
| `athlete/reviews/YYYY-Www.md` | Weekly review reports | weekly-review |
| `athlete/state/*.json` | Insight cooldowns, daily-insight log, sent markers | daily-checkin, weekly-review |
| `athlete/dashboard.html` | Generated single-file dashboard | dashboard |

A few conventions hold everything together:

- **Storage is metric; display is yours.** Weight is stored in kilograms and height in centimeters, always. But everything is rendered in the units declared in your profile (lbs = kg × 2.20462; cm = (ft×12 + in) × 2.54; 1 mile = 1609.34 m). Running pace zones are the one deliberate exception — they are stored and displayed in your declared units, because a pace table you have to convert mid-run is useless.
- **`plan.json` is the single source of truth for the plan.** `PLAN.md` and `dashboard.html` are projections rendered from it. If they ever disagree, the JSON wins and the projections get regenerated.
- **Each file has one owner shape.** Tables for logs, CSV for time series, JSON where a machine consumes the data, markdown where a human reads it.

## Why files beat a database (for an agent)

The iOS app spent thousands of lines keeping Postgres, a client cache, and the UI in agreement. An agent doesn't have that problem, because for an agent the three layers collapse into one: reading and writing text is the thing it is natively good at.

Concretely, plain files buy you:

- **Transparency.** Your coach's entire memory is inspectable. Open `athlete/profile.md` and you can see exactly what it believes about you — and correct it by editing the file.
- **Diffability.** Every plan adjustment, macro change, logged meal, weigh-in, and synced run is a line-level diff. Version the `athlete/` directory in a private fork and you get a complete audit trail of your training for free.
- **Portability.** No accounts, no migrations, no vendor. The same folder works in Claude Code, in a claude.ai project, or pasted into any agent that can read markdown.
- **Durability.** An app that loses its backend is a brick. A folder of markdown is readable in fifty years.
- **Zero impedance mismatch.** The app needed an ORM, JSON serializers, and prompt-assembly code to move data between storage and the model. Here, storage *is* the prompt-ready representation.

The one place structure matters is the plan. Training plans are consumed by code — grading, matching, dashboard rendering — so the plan is JSON validated against a schema (`templates/plan.schema.json`), and the human-readable `PLAN.md` is generated from it, never the other way around.

## Skills are the features

Each app feature became a skill: a self-contained procedure in `.claude/skills/` that says exactly which files to read, what to ask, what to compute (and how), and which files to write.

| Skill | Replaces |
|---|---|
| `onboarding` | The setup flow — a deliberately minimal, resumable intake interview |
| `nutrition-setup` | The macro engine and its conversational setup |
| `food-log` | Text, photo, and barcode food logging |
| `plan-builder` | AI plan generation with deterministic invariant checks |
| `plan-adjust` | Mid-flight plan modification with structural safeguards |
| `race-prep` | Taper, race week, pacing strategy, and post-race mode |
| `strava-sync` | The Strava pipeline — pull, match, grade, recompute fitness |
| `healthkit-import` | HealthKit sync via Apple Health export |
| `daily-checkin` | The morning today-card, yesterday's verdict, flash insights, the energy check — and chat-reported activities ("I walked 2 miles") and weigh-ins landing in the right log |
| `weekly-review` | The Monday summary — computed numbers, then narrative |
| `dashboard` | The web app's Today/Plan/Stats dashboard, as one generated HTML file |
| `deploy-webapp` | The optional path to a real deployed website |

Skills cite the reference files rather than restating them. Every constant, formula, threshold, and decision table lives exactly once, in `reference/` — pace zone derivations in `reference/pace-zones.md`, plan construction rules in `reference/training-rules.md`, grading and fitness math in `reference/tracking.md`, energy and weight-trend formulas in `reference/formulas.md`, the food-logging grammar in `reference/food-logging.md`, insight triggers in `reference/insight-rules.md`, hard limits in `reference/safety.md`. If two documents ever seem to disagree about a number, the reference file is right.

## The session lifecycle

A coaching relationship is a loop, and each conversation runs one turn of it.

**1. Boot.** When a session starts, `CLAUDE.md` puts the agent through a short ritual: read `COACH.md` (the persona and operating manual); run `date +%F` and build a weekday↔date table for this week and next; read the profile — and if it's missing or marked incomplete, run the onboarding skill first; then load current macros, today's food log and what remains of today's targets, this week's and next week's plan rows, the last 14 days of weight entries, active goals, and recent training from the log. This is a faithful port of the app's "live context" block, which was reassembled from 13 parallel database queries on every single message. Same idea, no database: the files are read fresh, so the coach starts every conversation already knowing where you stand.

**2. Conversation.** You talk to your coach. Requests route to skills; simple questions get short answers (`COACH.md` is emphatic about brevity).

**3. File writes.** Every action lands as a file edit — a food-log row, a weigh-in, a plan.json update, a new weekly review. Confirmations narrate from what was actually written, not from what the model intended to write.

**4. Memory, for free.** The next session boots from the same files. There is no context to lose, no sync to run, no session state to reconstruct. Close the laptop mid-conversation and nothing is forgotten.

## The trust rules

The most valuable thing distilled from the original apps isn't a formula — it's a set of guardrails learned from watching a production LLM coach fail in specific, repeatable ways. Four of them are load-bearing enough to state here; the full set lives in `COACH.md` and `reference/safety.md`.

**Deterministic math beats model math.** In the shipped app, every number the model emitted was recomputed and clamped server-side, because the chat model reliably botched running sums, divisions, and unit conversions (it once inverted an entire training trend by dividing the wrong way). The file equivalent: the agent computes totals, averages, paces, and calendar offsets with python or shell — never in its head — and quotes the computed result verbatim. It never sums the rows itself.

**The truthfulness guard.** The app literally ran a regex over its own model's replies to catch fake "Done — logged it" claims made without a matching database write, then forced a correction. The file version is a rule with teeth: never say "Logged", "Done", or "Updated" unless the corresponding file edit happened *this turn*. If the edit didn't happen, the claim doesn't get made.

**The calendar rule.** Weekday arithmetic is the single most common LLM failure mode this system encountered — models get "next Monday" wrong often enough that no date may ever be derived by the model. Dates are computed with `date` or python, every session starts with the weekday↔date table, and every weekday mentioned in conversation is paired with its date ("Tue Jul 7"). Boring, and it works.

**Believe the user, verify the data.** When you dispute what the coach says about your own history, it doesn't argue — it apologizes, re-reads the files, and answers from what they actually say. Related: wearable data beats memory. If Strava shows three runs this week, the coach never claims you haven't trained.

## Where to go next

- `guides/01-intake-and-preferences.md` — what your coach asks on day one, what it deliberately doesn't, and how preferences shape everything downstream.
- `guides/02-getting-your-data.md` — the four ways to feed real training data in, from the Strava connector to plain chat.
- `guides/03-training-methodology.md` — how plans are actually built: periodization, pace zones, and invariants-as-code.
- `guides/04-tracking-progress.md` — matching, grading, fitness signals, and the weekly review loop.
- `guides/05-nutrition-coaching.md` — macros from first principles and food logging that sticks.
- `guides/06-surfacing.md` — the five ways your coach reports back, from a one-liner to a deployed website.
- `guides/07-going-further.md` — scheduled routines, evaluating your coach, and making this repo yours.
- `guides/08-claude-ai-projects.md` — running the whole coach in a claude.ai Project, no terminal required.

Or skip all of it: clone the repo, open Claude, and say "set me up." The coach knows the way from there.
