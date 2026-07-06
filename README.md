# agent-fitness-coach

**Your fitness coach is a folder. Clone it, open Claude, start training.**

No app, no account, no backend. This repo turns any Claude agent into a personal fitness coach: plain files are the database, agent skills are the features, and the agent is the app. It is distilled from two real, shipped products — an iOS AI coaching app and a deployed marathon-training web app — rewritten as markdown any agent (or human) can execute.

## What you get

- **A coach, not a chatbot.** Short replies, real file edits, outcome-first. The coach never says "Logged" unless the file actually changed this turn, never does calendar math in its head, and computes every number with code instead of guessing.
- **An onboarding interview** that asks only what the math consumes — name, goal, units — and writes a resumable `athlete/profile.md`. It can bootstrap most of it from Strava instead of asking.
- **Real training plans.** Periodized (Base → Build → Peak → Taper), pace-zoned, grounded in your last 28 days of actual training, and invariant-checked programmatically before you ever see them. The reference implementation is a 15-week marathon build; the methodology generalizes by race distance and to strength-only goals.
- **Your actual data.** Strava sync over MCP, Apple Health export import. Runs are matched to plan days by date, graded against target paces (with honest tolerances), and rolled into a 28-day fitness picture.
- **Nutrition coaching.** Macro targets from Mifflin-St Jeor BMR plus real wearable energy data when available, with hard safety floors. Food logging by plain text, photo, or barcode; daily totals recomputed programmatically, never estimated.
- **A cadence.** A morning check-in with a today card and yesterday's verified result; a Monday review where every number is computed first and the narrative is written around fixed numbers, with concrete plan-adjustment triggers.
- **Surfaces you choose.** Chat, markdown reports, a generated single-file dashboard, or — if you want the full experience — a deployed website with live Strava sync.

## Quickstart

### Path 1 — Claude Code (recommended)

```bash
git clone https://github.com/kaustin923/agent-fitness-coach.git && cd agent-fitness-coach
claude
```

Then say: **"set me up"**.

Claude reads `CLAUDE.md`, sees that `athlete/profile.md` doesn't exist yet, and runs the onboarding interview. A few minutes later you have a profile, and the coach offers next steps: macro targets, a training plan, connecting your data. Everything it learns is written to `athlete/` — the next session picks up exactly where you left off.

Requirements: [Claude Code](https://claude.com/claude-code) and `python3` (skills use it for all arithmetic and date math).

### Path 2 — claude.ai Project

1. Create a Project on claude.ai.
2. Paste the contents of `CLAUDE.md` and `COACH.md` into the project's custom instructions.
3. Upload `guides/`, `reference/`, and `templates/` as project knowledge.
4. Optional: enable the **Strava connector** (Settings → Connectors) so the coach can read your activities directly.

One honest caveat: claude.ai can't silently persist files between conversations, so the coach will render your athlete files (profile, plan, logs) for you to save back into the project. Claude Code is the zero-friction path; this one works everywhere you have a browser.

### Path 3 — any agent, or no agent

Everything here is plain markdown and JSON. Point any file-capable agent at this folder and have it read `guides/00-how-this-works.md` — the whole system is specified in prose an LLM can follow. Or skip agents entirely: `guides/03-training-methodology.md` and `reference/` stand alone as a free, opinionated training and nutrition handbook.

## How it works

### Files are the database

All of your data lives in `athlete/`, created by skills at runtime and gitignored by default. The important ones:

| File | What it holds |
|---|---|
| `athlete/profile.md` | Who you are: identity, body stats, goal, schedule constraints (filled at plan time), preferences |
| `athlete/plan.json` | The canonical machine-readable training plan — single source of truth |
| `athlete/PLAN.md` | The human-readable plan, rendered from `plan.json`, never hand-edited |
| `athlete/log.json` | Done days, matched activities, computed fitness windows |
| `athlete/macros.md` | Current calorie/macro targets, method, rationale, history |
| `athlete/food-log/YYYY-MM.md` | One table per day: what you ate, with per-serving macros |
| `athlete/saved-meals.md` | Reusable meal templates for one-line logging |
| `athlete/weight-log.csv` | Date-keyed weigh-ins |
| `athlete/health/*.csv` | Apple Health daily totals and workouts |
| `athlete/reviews/YYYY-Www.md` | Weekly review reports |
| `athlete/dashboard.html` | A generated, self-contained dashboard |

The full state model is documented in `athlete/README.md`.

### Skills are the features

Each feature of the original apps became a skill — a self-sufficient procedure in `.claude/skills/` that the agent executes:

| Skill | What it does |
|---|---|
| `onboarding` | Runs the intake interview → `athlete/profile.md`; resumable, asks only what's needed |
| `nutrition-setup` | Computes macro targets from BMR/TDEE with safety caps → `athlete/macros.md` |
| `food-log` | Logs meals from text, photo, or barcode; recomputes daily totals programmatically |
| `plan-builder` | Builds a periodized plan → `plan.json` + `PLAN.md`, then runs the invariant checklist in code |
| `plan-adjust` | Single-day edits or plan-wide restructures, under 13 hard adjustment constraints |
| `race-prep` | Taper, race-week countdown, pacing strategy, post-race recovery |
| `strava-sync` | Pulls activities, matches them to plan days, grades each run, recomputes fitness |
| `healthkit-import` | Parses an Apple Health export into daily and workout CSVs |
| `daily-checkin` | Morning today card, yesterday's verified result, flash insights with cooldowns |
| `weekly-review` | Monday numbers-first review with concrete adjustment triggers |
| `dashboard` | Generates `athlete/dashboard.html` — one self-contained file, no build step |
| `deploy-webapp` | Optional: a real website with a serverless Strava proxy on Vercel |

Every constant, formula, threshold, and decision table lives in `reference/` — one source of truth, cited by skills and guides alike. The `guides/` directory explains the reasoning behind all of it.

### The agent is the app

A session has a lifecycle: the coach boots by computing today's date with `date +%F`, building a weekday↔date table (models are never trusted with calendar math), and reading your current state — profile, macros, today's food, this week's plan, recent weights. You talk; it acts; it writes files; it confirms only what it actually did. The next session reads the same files and remembers everything. Deterministic math beats model math throughout: totals, paces, adherence, and plan invariants are computed with Python, not recalled from the model's imagination.

## Where this came from

This repo is the distillation of two products built and shipped by the author:

**An iOS coaching app** (SwiftUI + Supabase + Claude) — a streaming AI coach with ~40 tools covering food and weight logging, a macro engine, photo and barcode food entry, HealthKit sync, workout plan generation and adjustment, weekly summaries, insights, and streaks. It contributed the coach persona and interaction rules, the nutrition formulas and safety guardrails, the insight decision tables, and the truthfulness architecture — the hard-won rules that keep an LLM coach honest.

**A marathon-training web app** (a single self-contained HTML file + Vercel + Strava) — athlete profile → Python plan generator → `plan.json` → a live dashboard with Strava sync, pace grading, and fitness computation. Built by the author for his own Chicago Marathon 2026 build (3:45 goal), it contributed the plan schema, the 15-week periodized methodology, the activity-matching and grading math, and the dashboard and deployment path.

Porting both into plain files made the thesis obvious: **the app was never the product — the coaching logic was.** The database was tables of the athlete's state: now files. The features were procedures over that state: now skills. The UI was a way to have a conversation about it: now the agent. Everything the apps did, a Claude agent with file access can do — and you can read every rule it follows.

## Repo map

```
agent-fitness-coach/
├── README.md              ← you are here
├── CLAUDE.md              ← agent boot instructions (identity, boot sequence, skill index)
├── COACH.md               ← the coach persona and operating manual
├── .claude/skills/        ← 12 skills: the features
├── guides/                ← 8 essays: how and why the system works
├── reference/             ← 7 files: every formula, threshold, and rule (single source of truth)
├── templates/             ← profile skeleton, plan.json schema, worked examples
└── athlete/               ← YOUR data (created at runtime, gitignored by default)
```

## Safety

This is an AI coach, not a medical professional. It is designed for healthy adults 18 and over; consult a doctor before starting a new training or nutrition program. The coach enforces hard floors it will not cross — never below 1200 kcal/day or 12 kcal/kg, capped deficits and surpluses, never eliminating a macro group, and never coaching through injury pain (it refers out instead). The full policy is in `reference/safety.md`, and onboarding records your acknowledgment of it.

## License

MIT — see [LICENSE](LICENSE). Fork it, rewrite the athlete, argue with the methodology, make it yours.
