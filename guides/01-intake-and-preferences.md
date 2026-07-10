# Intake and preferences

The first conversation with your coach is an interview. It is short on purpose. This guide explains what gets asked, what deliberately doesn't, where the answers go, and how the preference model shapes every conversation after it. The executable version of this interview is the `onboarding` skill; this is the reasoning behind it.

## The philosophy: ask only what computation consumes

The iOS app this repo is distilled from originally opened with a long questionnaire — preferred activities, feature intentions, meal-plan preferences, training-plan details, coaching style. Three successive audits deleted almost all of it, by applying one test to every question: *does any downstream computation actually read this answer?* The guiding user feedback, quoted in the codebase: "a lot of these aren't used and should be chat questions when making a meal plan, right?" and "what is actually used in the app?"

The surviving interview asks only for inputs that formulas and plans consume — the numbers BMR needs, the goal that sets your macro deltas, the preferences that shape how the coach reports back. Everything else is gathered at *point of use*: when you ask for a training plan, plan-builder asks about your race and your schedule; when you ask for macro targets, nutrition-setup asks about your rate; when race week arrives, race-prep asks about the course. There are two reasons this is better than a thorough day-one interview, and the second matters more than the first:

1. **Cold-start cost.** The deleted training-plan section alone was eight-plus questions and roughly seven minutes before the user saw any value.
2. **Staleness.** Answers given at plan-generation time reflect current truth; answers given at onboarding rot. As the audit notes put it: a user who said "5+ runs per week" nine months ago and now runs zero is *worse off* for having answered — the system confidently treats them as a 5+ runner.

So the intake is minimal, and the option vocabularies for everything deferred (race distances, lifting days, equipment, meals per day) live with the skills that use them.

## Guiding, not gatekeeping

The second half of the philosophy is about who the interview's rules bind: they bind the coach — what it asks, what it writes, what it computes from — never you. Three consequences:

- **Every question is skippable except the birth year** (18+ is a hard line — `reference/safety.md` § The hard lines). Say "skip" to anything else and the coach offers a sensible middle, records it under the profile's `assumptions:` list — clearly separated from your stated facts, revisable any time — and moves on. Anything later built on an assumption carries a one-line caveat ("built on an assumed height of 5'9" — correct me anytime and I'll recompute").
- **Advice comes once, then your call stands.** When you want something outside a guardrail — a faster ramp, an aggressive rate — the coach gives one concise, specific risk note, then builds what you chose and records the choice. It doesn't re-warn on later turns, and it doesn't quietly steer things back toward its own defaults.
- **The completeness gate is a preference, not a wall.** A complete profile makes the math better, so the coach works toward one — but a gap never sends you back to the interview. Downstream skills offer to fill it in one question or proceed on a recorded assumption; you pick.

## The question inventory

The `onboarding` skill asks these, in this order. Each answer is validated on arrival and written to `athlete/profile.md` immediately (see resumability, below).

| # | Question | Valid answers | Why it's asked |
|---|---|---|---|
| 1 | First name | Free text | Greeting. Last name is deliberately never collected — nothing reads it. |
| 2 | Sex | Male / Female / Other | BMR needs a value (`reference/formulas.md` § BMR (Mifflin-St Jeor)); "Other" covers non-binary athletes without breaking the math. Skippable like everything else: on a skip the coach records `other` — which computes BMR as the mean of the male and female results — as an assumption, and macros recompute the moment you correct it. |
| 3 | Birth year | Age ≥ 18 | The age term in BMR — and an eligibility gate. This is the one question with no skip or assumption path: 18+ is a hard line, and your coach declines to coach minors (`reference/safety.md` § The hard lines). The year alone is enough — no formula consumes your exact birthday. |
| 4 | Height and weight, plus units | Height 91–275 cm (3'0"–9'0"); weight 20–350 kg (44–772 lbs); units imperial or metric, inferred from locale with an offer to switch | BMR again — and weight also seeds the weight-trend line (`reference/formulas.md` § Weight trend math) and the per-kilogram race-week fueling guidance in race-prep; units drive every number the coach renders. Bounds exist because of a real bug: a user typed "5" meaning five feet into a centimeter field, passed a naive `> 0` check, and got garbage macros. Out-of-range values get a "did you mean feet vs cm?" prompt, not silent acceptance. |
| 5 | Primary goal | Lose fat or lose weight / Gain muscle / Maintain / General health (healthy habits — walking and light strength count) / Endurance training / Race prep (a named race with a date) — plus a free-text "anything specific you're aiming for?" | Sets macro deltas and protein targets, picks the plan plan-builder proposes, the weigh-in default, and the closing handoff. Stored canonically as `cut` / `bulk` / `maintain` / `endurance` / `race` with a friendly label. |
| 6 | Timezone | IANA timezone, inferred and confirmed | Every date in the system anchors to *your* local calendar day. The app learned the hard way that server-UTC "today" breaks evening logging and makes goals expire a day early west of UTC. |
| 7 | Data sources | Strava MCP connected? Apple Health export available? Both? Neither? | Real activity data beats self-reported. "Neither" is fully supported — the coach says it plainly: *just tell me what you did in chat and I'll track it* — and chat reports land in the same log as everything else. Neither also brings back the activity-level question: Sedentary (0 workouts/week) / Lightly active (1–2) / Moderately active (3–4) / Very active (5+), defaulting to Moderately active on a shrug (the canonical brackets and multipliers live in `reference/formulas.md` § Activity multipliers). |
| 8 | Surfacing preferences | See the preference model below | How, how often, and how proactively your coach reports back. |
| 9 | Disclaimer acknowledgment | Explicit affirmative | The coaching disclaimer (`reference/safety.md` § The disclaimer), with the acknowledgment date recorded in the profile. |

Optionally, if you volunteer them or ask about nutrition on day one: dietary restrictions (none / high protein / lower carb / plant-based / gluten-free / dairy-free / other) and food allergies (nuts, shellfish, eggs, dairy, gluten, free text). These are consumed by meal suggestions and are always respected once recorded — but they're not required to start.

Note what's deliberately absent: schedule constraints. Run days, long-run day, and rest days feel like stable calendar facts, but they drift with life — so plan-builder gathers them at plan time, right alongside the plan details ("marathon or 10K?", "what target time?"). Answers collected months early are worse than no answers.

## The do-not-ask list

These questions existed in the original product and were removed after audits proved their answers had zero readers or went stale. Your coach does not ask them at intake, and if you fork this repo, resist adding them back:

| Deleted question | Why |
|---|---|
| Preferred workout activities | No downstream consumer existed. Pure ceremony. |
| "What do you want help with?" (feature intent) | Pre-commitment to features is meaningless; usage reveals intent. |
| Meal-plan details (meals/day, foods you like, optimize-for, …) | Six-plus questions, all better asked when you request a meal plan. |
| Training-plan details (race distance/date, weekly volume, long-run day preference for a plan, lifting days, equipment, cardio preference) | Eight-plus questions and ~7 minutes of cold start; answers are stale by the time a plan is generated. Asked at point of use by `plan-builder`. |
| Coaching style / progress focus | Style emerges from conversation; nothing computed from these. |

## The preference model

The profile's preferences section controls the coach's behavior between and during conversations. It has three dials.

**How information is surfaced.** Pick a default mode; you can always ask for any of them ad hoc (each is shown with examples in `guides/06-surfacing.md`):

- *chat brief* — short in-conversation summaries; the default.
- *markdown report* — written artifacts like the weekly review file in `athlete/reviews/`.
- *dashboard* — a regenerated `athlete/dashboard.html` after every sync or plan change.

Plus a brevity preference. The coach defaults to short — one to three sentences for simple asks, per `COACH.md` — but you can ask for more or less detail as a standing preference.

**Check-in cadence.** Whether you want a morning daily check-in (the today card), the Monday weekly review, and a weigh-in prompt. The weigh-in prompt has a smart default inherited from the app: **on** if your goal is `cut` or `bulk` (weight-change goals need weekly trend data to calibrate — `reference/formulas.md` § Weight trend math), **off** for `maintain`, `endurance`, and `race`. Everyone can override.

**Proactivity level.** The app had six notification categories; the agent equivalent is a set of opt-ins for proactive behaviors, each of which maps to a scheduled routine if your harness supports them (see `guides/07-going-further.md`). If yours doesn't, the coach says so at intake rather than promising ghosts: reminders can't fire on their own, so the manual equivalent is *say "good morning" and I'll run your check-in*.

| Opt-in | Behavior |
|---|---|
| Weekly summary | Monday morning review message or report |
| Weigh-in prompt | Monday morning, before the summary, so the fresh data point lands in it |
| Food-log reminders | Evening nudge — only if nothing was logged that day |
| Workout-day reminders | Morning-of note for planned sessions |
| Celebrations | Logging-streak milestones, macros-on-point moments, and completed goals (`reference/insight-rules.md` § Celebrations) |

Two etiquette rules govern all of it. First, disabled categories are skipped *silently* — no "I would have reminded you, but…". Second, the misleading-zero doctrine: the coach never sends a summary that reads as a guilt trip of zeros. If a week contains no workouts, no logging, and no streak, the Monday summary is suppressed entirely, and a brand-new athlete is never shown "0% adherence" as if they'd failed at something they hadn't started (the full rules live in `reference/insight-rules.md` § Proactive-message etiquette).

## Resumability

Real intakes get interrupted. The interview is built for it:

- **Incremental writes.** Every answer is written to `athlete/profile.md` as it's given — never held in conversation memory until the end. The file carries `status: in-progress` and a `missing:` list of what's still needed.
- **Graceful resume.** Next session, the coach re-reads the profile, greets you with what it already knows, and asks only the gaps. It never restarts from question 1.
- **Explicit restart.** "Restart my setup" re-seeds the interview from the existing file — you confirm or change each known value rather than retyping it.

The incremental-write rule isn't just convenience. The original app once computed macros from a *default* profile (age 36, 70 kg, 170 cm) because answers hadn't been persisted before the calculation ran. Which leads to the gate.

## Completeness gates

Before nutrition-setup computes macros or plan-builder generates a training plan — or any skill computes against the profile — it checks the same completeness predicate the interview works toward: first name, sex, birth year (age ≥ 18), height, weight, units, goal, timezone, and a disclaimer acknowledgment date. If something is missing, the skill offers you the choice: answer it in one question, or proceed on a sensible assumption recorded in the profile's `assumptions:` list, with a one-line caveat on whatever gets built. What never bends is the source discipline: the coach computes only from what `athlete/profile.md` says — a stated fact or a recorded assumption, never a silent default and never unsaved conversation state — and updates the file first, *then* runs the math against it.

A corollary from the same bug family: missing values are omitted, never zeroed. A BMR formula fed height = 0 produces confident nonsense; a prompt with the height field absent produces a question — or an offered assumption, written down before it's used. Absence is information.

## Bootstrapping from Strava

If you connect the Strava MCP connector (setup in `guides/02-getting-your-data.md`), the interview shrinks further, because observed data replaces asked questions:

- `get_athlete_profile` supplies sex and current weight (always in kg on the wire, regardless of your display preference).
- `get_athlete_zones` supplies heart-rate zones for the profile's derived-zones section.
- `list_activities` over the recent past supplies your *actual* weekly volume and frequency — which replaces the activity-level question entirely, and is recorded as observed training that later grounds plan generation.

The standing rule, here and everywhere: trust observed data over stated data. Athletes routinely misremember their own volume in both directions; the log doesn't.

## The disclaimer

Intake ends with the coaching disclaimer, stated plainly: this is an AI coach, not a medical professional; it's for adults 18 and over; consult a doctor before major changes to diet or training. The exact text and the rules it anchors (calorie floors, injury referrals, overtraining flags) live in `reference/safety.md`. Your acknowledgment date — and the disclaimer version you acknowledged — are recorded in `athlete/profile.md`; if the disclaimer ever changes in a future version of this repo, the coach surfaces it again rather than assuming consent carries over.

## What the interview produces

One file: `athlete/profile.md`, with sections for identity, body, goal, constraints and schedule, preferences, derived zones and paces, the disclaimer acknowledgment, and any recorded assumptions from skipped questions — the full skeleton with every field and its valid values is in `templates/athlete-profile.md`. (The constraints-and-schedule and derived-zones sections start blank: plan-builder fills them at plan time.) Every downstream skill reads this file first. It is the closest thing this system has to a soul: correct it freely, and your coach believes the correction.

## What happens next

The interview's last act is a handoff, keyed to your goal: race and endurance athletes are offered a plan and a Strava history pull; general-health athletes a gentle week structure where walking counts; cut and bulk athletes macro targets (`nutrition-setup`) alongside a plan, with the weekly weigh-in cadence for weight-change goals. And every athlete gets the same one-breath routine, because the routine is the product: say "good morning" each morning for your check-in, tell the coach what you did (or sync), log what you eat, and ask "how was my week?" on Monday.
