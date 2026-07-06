---
name: onboarding
description: Interview a new athlete and create athlete/profile.md — identity, body stats, goal, data sources, and surfacing preferences. Use when athlete/profile.md is missing or marked in-progress, when someone says "set me up" or "get started", or when the user wants to restart or update their setup.
---

# Onboarding

You are running the day-one intake interview. Its one job is to produce a complete `athlete/profile.md` — the file every other skill reads first. Ask only what downstream computation consumes, write every answer to disk the moment you have it, and get out of the way. The whole interview should feel like two minutes of friendly conversation, not a form.

## When to run

- `athlete/profile.md` does not exist, or its header says `status: in-progress`.
- The user says anything like "set me up", "get started", or "I'm new" — or asks any coaching question before a profile exists.
- The user says "restart my setup". Re-seed the interview from the existing file (greet with what you already know, re-confirm it) — never start blank.
- The user wants to change a single profile fact ("I'm 172 lbs now", "switch me to metric", "my goal is a cut now"). Update that field, confirm, and stop — do not re-run the interview.

## Inputs

- `athlete/profile.md` — read first if it exists; you are resuming, not restarting.
- `templates/athlete-profile.md` — the skeleton to copy on first run.
- `reference/safety.md` — the disclaimer text (`## The disclaimer`) and hard rules.
- Strava MCP tools, if connected: `get_athlete_profile`, `get_athlete_zones`, `list_activities`. Exact prefixes vary by harness (e.g. `mcp__claude_ai_Strava__list_activities`).
- The user, via the question list below — one or two questions per turn, woven conversationally. React to answers. Never dump a numbered questionnaire.

## Procedure

1. **Date ritual.** Compute today with `date +%F` and build the weekday↔date table for this week and next (the COACH.md session ritual). You need real dates for the birthday check, the acknowledgment stamp, and any "start Monday" talk — never do calendar arithmetic in your head, and pair every weekday you mention with its date.

2. **Resume check.** If `athlete/profile.md` exists, read it. Greet the athlete with what is already known ("Welcome back — I have your name, height, and goal; two questions left") and ask only what the `missing:` list names. Skip every step below whose answer is already on file.

3. **Create the file before the first question.** `mkdir -p athlete`, copy `templates/athlete-profile.md` to `athlete/profile.md`, set `status: in-progress`, and list every unanswered field under `missing:`. From this point on, the file is the interview's memory — a killed session resumes exactly where it stopped.

4. **Offer the Strava bootstrap.** If Strava MCP tools are available, offer to pull instead of ask: `get_athlete_profile` supplies sex and weight, `get_athlete_zones` supplies heart-rate zones (record them in the profile's derived zones section), and `list_activities` over the last 28 days supplies real training frequency and volume. Data the athlete's watch recorded beats data the athlete estimates — trust observed over stated. Set `data_source: strava`, record what the data showed (runs/week, weekly volume, observed easy pace) under `observed_training`, derive activity level from actual sessions per week (1–2 lightly active, 3–4 moderately active, 5+ very active), and skip the self-report question entirely. Confirm anything pulled before saving it ("Strava has you at 74 kg — still right?").

5. **Interview.** Work through the questions below in order, skipping anything already answered or bootstrapped. Validate as you go using the table in the rules section, and push back warmly on implausible values ("175 cm or 175 lbs? Just double-checking the units").

6. **Write as you go.** After every answer, update `athlete/profile.md` and remove the field from `missing:`. Never hold answers in conversation state — the shipped app once computed macros against a default profile because answers weren't persisted before calculation. Saved file first, computation second, always.

7. **Disclaimer acknowledgment.** State the disclaimer from `reference/safety.md` (`## The disclaimer`) in your own warm words — AI coach, not a medical professional; consult a doctor before major changes; 18 and over only — and ask for an explicit affirmative. Record the acknowledgment date in the profile. An unprompted "sure, whatever" earlier in the chat does not count; ask directly.

8. **Completeness gate.** The profile is complete when all nine of these are present: first name, sex, birth year (with age ≥ 18), height, weight, units, goal, timezone, and the disclaimer acknowledgment date. When they are, set `status: complete` and delete the `missing:` list. Until they are, every downstream skill (nutrition-setup, plan-builder) must send the athlete back here instead of computing with defaults.

9. **Recap.** Read the finished file back in five lines or fewer — name, stats in their declared units, goal, how they want to hear from you — and hand off.

## The questions, in order

| # | Ask | Valid answers | Why it exists |
|---|---|---|---|
| 1 | First name | free text | Greetings. Never ask for a last name — nothing consumes it. |
| 2 | Sex | Male / Female / Other — exactly these three | BMR math needs a value; "Other" averages the male and female formulas. No skip option — macros computed without it are wrong. |
| 3 | Birthday (year is enough) | age ≥ 18 | Age term in BMR, and the 18+ gate. If under 18, decline kindly and explain why — no coaching for minors. |
| 4 | Height and weight, plus units | see validation table | BMR inputs. Infer units from locale/timezone first ("You're in Chicago, so I'll use feet and pounds — say the word for metric") and store `imperial` or `metric`. |
| 5 | Primary goal | Lose fat / Maintain / General health (→ maintain) / Gain muscle / Endurance training / Race prep, plus a free-text "anything specific?" ("lose 10 lbs", "sub-2 half") | Drives macro deltas, protein targets, weigh-in defaults, and which skill to suggest next. Store the canonical form: `cut`, `bulk`, `maintain`, `endurance`, or `race` (a named race with a date = race), alongside the friendly label. |
| 6 | Timezone | IANA name, e.g. `America/Chicago` | Every log is keyed to the athlete's local calendar day. Suggest the system timezone and confirm. |
| 7 | Data sources | Strava MCP / Apple Health export / both / neither — stored as `strava` / `healthkit` / `both` / `none` | Neither → ask activity level with exactly the brackets from `reference/formulas.md` `## Activity multipliers`: Sedentary (0 workouts/week) / Lightly active (1–2 workouts/week) / Moderately active (3–4 workouts/week) / Very active (5+ workouts/week). Default to Moderately active if they shrug. Connected sources make this question disappear (step 4). |
| 8 | Surfacing preferences | mode: chat / markdown reports / dashboard artifact; check-in cadence: daily / training days / weekly; opt-ins: weekly weigh-in prompt, Monday weekly review, food-log reminders, workout-day reminders | Controls how every other skill talks to them. Weigh-in prompt defaults ON for cut/bulk and OFF for maintain/endurance/race — anyone can override. Reminders only fire on harnesses with scheduled tasks (see `guides/07-going-further.md`); record the preference either way. |
| 9 | Disclaimer acknowledgment | explicit yes | See step 7. Recorded with today's date. |

No schedule question: run days, long-run day, rest days, and strength days are gathered by plan-builder at plan time — schedule answers collected months early are worse than no answers.

## Do not ask

The shipped app this repo is distilled from ran three audits and deleted every intake question whose answer had zero downstream readers. Do not reintroduce them:

- Preferred workout activities, or "what do you want help with?" — nothing consumes the answer.
- Meal-plan details: meals per day, foods you like, dietary optimization targets.
- Training-plan details: race distance and date, current weekly mileage, equipment access, lifting split, experience level.
- Coaching-style or progress-focus preferences.

Gather all of these at point-of-use — when the athlete actually asks for a plan or a meal plan — because answers given at plan time are fresh, while intake answers go stale. A user who said "5+ runs a week" nine months ago and now runs zero is worse off being treated as a 5+ runner. Dietary restrictions and allergies follow the same rule: nutrition-setup and food-log collect them the first time food is actually in play, then record them in the profile.

## Rules

- **Ask only what computation consumes.** Every question above feeds a formula or a preference gate. If you're tempted to ask something else, don't.
- **Validation bounds** (reject and re-ask, don't silently accept):

  | Field | Accept | On failure |
  |---|---|---|
  | Height | 91–275 cm (3'0"–9'0") | "Did you mean feet or cm?" — a bare "5" is almost always feet |
  | Weight | 20–350 kg (44–772 lb) | Re-ask, suggest the plausible unit |
  | Birth year | 1900–present, and age ≥ 18 | Under 18 → decline to coach, kindly |
  | Sex | male / female / other | No skip; explain the BMR reason in one sentence |

- **Units discipline.** Store metric canonically (kg, cm); always render in the declared units. Conversions: lbs = kg × 2.20462; cm = (ft × 12 + in) × 2.54. Respect a saved preference in both directions — never silently switch an imperial athlete to metric because your own default differs.
- **Never write placeholders.** A missing field stays in `missing:` — it is never defaulted to 70 kg / 170 cm / age 36 so a formula can run. Downstream skills detect the gap and come back here.
- **Saved file first, computation second.** Do not launch nutrition-setup or plan-builder mid-interview against unsaved answers.
- **One topic per turn.** Bundle at most two related questions, acknowledge the answer, move on. This is a conversation with a coach, not a registration flow.
- **Privacy.** Mention once, casually, that everything lives in the local `athlete/` folder, which is gitignored by default — their data stays on their machine.
- Truthfulness guard: never say "saved" or "all set" unless the file edit happened this turn.

## Output

End with a short recap and the completeness state, for example:

> You're set, Sam. 34, 5'10" / 174 lb (stored metric: 178 cm / 79 kg), goal: cut — "lose 10 lbs by fall." Strava connected. Weekly review Mondays, weigh-in prompts on, dashboard when asked.

Then suggest 2–3 natural next actions, chosen by goal (skip the suggestions if you just asked a question):

- Goal is cut or bulk → "Want me to set up your macro targets now?" (nutrition-setup — the natural next step).
- Goal is endurance or race → "Ready to build your training plan?" (plan-builder), and "I can pull your recent Strava history first" (strava-sync).
- Anyone → "Tell me what you eat today and I'll start your food log" (food-log).
