# Intake and preferences

The first conversation with your coach is an interview. It is short on purpose. This guide explains what gets asked, what deliberately doesn't, where the answers go, and how the preference model shapes every conversation after it. The executable version of this interview is the `onboarding` skill; this is the reasoning behind it.

## The philosophy: ask only what computation consumes

The iOS app this repo is distilled from originally opened with a long questionnaire — preferred activities, feature intentions, diet and training-plan details, coaching style. Three successive audits deleted almost all of it, by applying one test to every question: *does any downstream computation actually read this answer?* The guiding user feedback, quoted in the codebase: "what is actually used in the app?"

This repo applied the same test one more time when nutrition coaching was cut from its scope: sex, height, and activity level only ever fed the metabolic formulas, so they left the interview with them. The surviving questions ask only for inputs that plans and trend math consume — the weight that seeds your trend line, the goal that picks your plan and handoffs, the preferences that shape how the coach reports back. Everything else is gathered at *point of use*: when you ask for a training plan, plan-builder asks about your race and your schedule; when race week arrives, race-prep asks about the course. There are two reasons this is better than a thorough day-one interview, and the second matters more than the first:

1. **Cold-start cost.** The deleted training-plan section alone was eight-plus questions and roughly seven minutes before the user saw any value.
2. **Staleness.** Answers given at plan-generation time reflect current truth; answers given at onboarding rot. As the audit notes put it: a user who said "5+ runs per week" nine months ago and now runs zero is *worse off* for having answered — the system confidently treats them as a 5+ runner.

So the intake is minimal, and the option vocabularies for everything deferred (race distances, lifting days, equipment) live with the skills that use them.

## The question inventory

The `onboarding` skill asks these, in this order. Each answer is validated on arrival and written to `athlete/profile.md` immediately (see resumability, below).

| # | Question | Valid answers | Why it's asked |
|---|---|---|---|
| 1 | First name | Free text | Greeting. Last name is deliberately never collected — nothing reads it. |
| 2 | Birth year | Age ≥ 18 | An eligibility gate, nothing more. Your coach refuses to coach minors (`reference/safety.md` § The disclaimer), and the year alone is enough — no formula consumes your exact birthday. |
| 3 | Weight, plus units | Weight 20–350 kg (44–772 lbs); units imperial or metric, inferred from locale with an offer to switch | Weight seeds the weight-trend line (`reference/tracking.md` § Weight trend) and the per-kilogram race-week fueling guidance in race-prep; units drive every number the coach renders. Bounds exist because of a real bug in the source app: a value typed in the wrong unit sailed past a naive `> 0` check and produced confident garbage downstream. Out-of-range values get a "pounds or kilos?" prompt, not silent acceptance. |
| 4 | Primary goal | Race prep (a named race with a date) / Endurance (run more, no race) / General fitness (healthy habits — walking and light strength count) / Strength / Lose weight — plus a free-text "anything specific you're aiming for?" | Picks the plan plan-builder proposes, the weigh-in default, and the closing handoff. Stored canonically as `race` / `endurance` / `general_fitness` / `strength` / `lose_weight` with a friendly label. For `lose_weight` the coach states its lane on day one: it coaches training and tracks your weight trend — it does not prescribe calorie or macro targets, and it refers diet questions to a registered dietitian (`reference/safety.md` § Nutrition is out of scope). |
| 5 | Timezone | IANA timezone, inferred and confirmed | Every date in the system anchors to *your* local calendar day. The app learned the hard way that server-UTC "today" breaks evening logging and makes goals expire a day early west of UTC. |
| 6 | Data sources | Strava MCP connected? Apple Health export available? Both? Neither? | Real activity data beats self-reported. "Neither" is fully supported — the coach says it plainly: *just tell me what you did in chat and I'll track it.* Chat reports land in the same log as everything else. |
| 7 | Surfacing preferences | See the preference model below | How, how often, and how proactively your coach reports back. |
| 8 | Disclaimer acknowledgment | Explicit affirmative | The coaching disclaimer (`reference/safety.md` § The disclaimer), with the acknowledgment date recorded in the profile. |

Note what's deliberately absent: schedule constraints. Run days, long-run day, and rest days feel like stable calendar facts, but they drift with life — so plan-builder gathers them at plan time, right alongside the plan details ("marathon or 10K?", "what target time?"). Answers collected months early are worse than no answers.

## The do-not-ask list

The first four of these existed in the original product and were removed after audits proved their answers had zero readers or went stale; the last three left when this repo dropped nutrition coaching from its scope. Your coach does not ask them at intake, and if you fork this repo, resist adding them back:

| Deleted question | Why |
|---|---|
| Preferred workout activities | No downstream consumer existed. Pure ceremony. |
| "What do you want help with?" (feature intent) | Pre-commitment to features is meaningless; usage reveals intent. |
| Training-plan details (race distance/date, weekly volume, long-run day preference for a plan, lifting days, equipment, cardio preference) | Eight-plus questions and ~7 minutes of cold start; answers are stale by the time a plan is generated. Asked at point of use by `plan-builder`. |
| Coaching style / progress focus | Style emerges from conversation; nothing computed from these. |
| Sex and height | Only ever fed the source apps' metabolic formulas; nothing downstream consumes them anymore. |
| Activity level (workouts-per-week brackets) | Scaled the same deleted math — and real data replaced it anyway: Strava, Apple Health, or your own chat reports show what you actually do. |
| Diet questions (foods you like, meals per day, restrictions) | Nutrition coaching is out of scope for this coach entirely; diet questions get a referral to a registered dietitian (`reference/safety.md` § Nutrition is out of scope). |

## The preference model

The profile's preferences section controls the coach's behavior between and during conversations. It has three dials.

**How information is surfaced.** Pick a default mode; you can always ask for any of them ad hoc (each is shown with examples in `guides/05-surfacing.md`):

- *chat brief* — short in-conversation summaries; the default.
- *markdown report* — written artifacts like the weekly review file in `athlete/reviews/`.
- *dashboard* — a regenerated `athlete/dashboard.html` after every sync or plan change.

Plus a brevity preference. The coach defaults to short — one to three sentences for simple asks, per `COACH.md` — but you can ask for more or less detail as a standing preference.

**Check-in cadence.** Whether you want a morning daily check-in (the today card), the Monday weekly review, and a weigh-in prompt. The weigh-in prompt has a smart default: **on** if your goal is `lose_weight` (a weight goal needs weekly trend data to calibrate — `reference/tracking.md` § Weight trend), **off** for every other goal. Everyone can override.

**Proactivity level.** The app had six notification categories; the agent equivalent is a set of opt-ins for proactive behaviors, each of which maps to a scheduled routine if your harness supports them (see `guides/06-going-further.md`). If yours doesn't, the coach says so at intake rather than promising ghosts: reminders can't fire on their own, so the manual equivalent is *say "good morning" and I'll run your check-in*.

| Opt-in | Behavior |
|---|---|
| Weekly summary | Monday morning review message or report |
| Weigh-in prompt | Monday morning, before the summary, so the fresh data point lands in it |
| Workout-day reminders | Morning-of note for planned sessions |
| Celebrations | Training-streak milestones and completed goals (`reference/insight-rules.md` § Celebrations) |

Two etiquette rules govern all of it. First, disabled categories are skipped *silently* — no "I would have reminded you, but…". Second, the misleading-zero doctrine: the coach never sends a summary that reads as a guilt trip of zeros. If a week contains no workouts and no active streak, the Monday summary is suppressed entirely, and a brand-new athlete is never shown "0% adherence" as if they'd failed at something they hadn't started (the full rules live in `reference/insight-rules.md` § Proactive-message etiquette).

## Resumability

Real intakes get interrupted. The interview is built for it:

- **Incremental writes.** Every answer is written to `athlete/profile.md` as it's given — never held in conversation memory until the end. The file carries `status: in-progress` and a `missing:` list of what's still needed.
- **Graceful resume.** Next session, the coach re-reads the profile, greets you with what it already knows, and asks only the gaps. It never restarts from question 1.
- **Explicit restart.** "Restart my setup" re-seeds the interview from the existing file — you confirm or change each known value rather than retyping it.

The incremental-write rule isn't just convenience. The original app once ran its calculations against a *default* profile (age 36, 70 kg) because answers hadn't been persisted before the calculation ran. Which leads to the gate.

## Completeness gates

Before plan-builder generates a training plan — or any skill computes against the profile — it checks the same completeness predicate the interview enforces: first name, birth year (age ≥ 18), weight, units, goal, timezone, and a disclaimer acknowledgment date all present, with `status: complete`. If anything is missing, the skill asks for it — it never computes with defaults, and it never computes from unsaved conversation state. The ordering is always: update `athlete/profile.md` first, *then* run the math against what the file says.

A corollary from the same bug family: missing values are omitted, never zeroed. A trend line fed weight = 0 produces confident nonsense; a prompt with the weight field absent produces a question. Absence is information.

## Bootstrapping from Strava

If you connect the Strava MCP connector (setup in `guides/02-getting-your-data.md`), the interview shrinks further, because observed data replaces asked questions:

- `get_athlete_profile` supplies your current weight (always in kg on the wire, regardless of your display preference).
- `get_athlete_zones` supplies heart-rate zones for the profile's derived-zones section.
- `list_activities` over the recent past supplies your *actual* weekly volume and frequency — recorded as observed training, which later grounds plan generation.

The standing rule, here and everywhere: trust observed data over stated data. Athletes routinely misremember their own volume in both directions; the log doesn't.

## The disclaimer

Intake ends with the coaching disclaimer, stated plainly: this is an AI coach, not a medical professional; it's for adults 18 and over; consult a doctor before major changes to your training. The exact text and the rules it anchors (injury referrals, overtraining red flags) live in `reference/safety.md`. Your acknowledgment date — and the disclaimer version you acknowledged — are recorded in `athlete/profile.md`; if the disclaimer ever changes in a future version of this repo, the coach surfaces it again rather than assuming consent carries over.

## What the interview produces

One file: `athlete/profile.md`, with sections for identity, body, goal, constraints and schedule, preferences, derived zones and paces, and the disclaimer acknowledgment — the full skeleton with every field and its valid values is in `templates/athlete-profile.md`. (The constraints-and-schedule and derived-zones sections start blank: plan-builder fills them at plan time.) Every downstream skill reads this file first. It is the closest thing this system has to a soul: correct it freely, and your coach believes the correction.

## What happens next

The interview's last act is a handoff, keyed to your goal: race and endurance athletes are offered a plan and a Strava history pull; general-fitness athletes a gentle week structure where walking counts; strength athletes a lifting plan; weight-loss athletes a plan plus the weekly weigh-in cadence. And every athlete gets the same one-breath routine, because the routine is the product: say "good morning" each morning for your check-in, tell the coach what you did (or sync), and ask "how was my week?" on Monday.
