# Going further

Everything in guides 00–06 works in a plain chat session: you talk, the coach reads files, computes, writes files, answers. This guide is the extra mile — making the coach proactive on a schedule, testing it like software, adapting it beyond running, and forking it into something that's yours.

## Scheduled routines

The iOS app's push notifications — the Monday summary, the evening "nothing logged yet" nudge, the weigh-in prompt — translate to scheduled runs of the same skills you already use interactively. If your harness supports scheduled agents (Claude Code's scheduling skills, claude.ai scheduled tasks — see `guides/08-claude-ai-projects.md` for that platform's adaptations — or plain `cron` invoking `claude -p` in this project directory), three routines cover the useful territory:

| Routine | Schedule | What it runs |
|---|---|---|
| Morning brief | Daily, ~7:00 local | `daily-checkin` — today card, yesterday's verdict, at most two insights |
| Monday review | Mondays, ~8:00 local | Weigh-in prompt first (if opted in), then `weekly-review` — so the fresh data point lands in the report |
| Evening nudge | Daily, ~19:00 local | Only if nothing is logged today: one line offering to log dinner in one pass |

A cron example for the morning brief:

```
0 7 * * * cd /path/to/agent-fitness-coach && claude -p "Run the daily-checkin skill."
```

The hard part of proactive coaching is not sending messages — it's *not* sending them. Every scheduled routine is bound by the etiquette rules in `reference/insight-rules.md`, `## Proactive-message etiquette`, and four of them deserve restating because they are where scheduled coaches go bad:

1. **Never send zeros.** The Monday summary is assembled only from non-zero parts; if every part is zero, nothing is sent. A summary of zeros reads as a guilt trip, and a brand-new athlete must never see "0% adherence" for a game they hadn't started playing.
2. **Dedupe with markers.** Every proactive message writes a fingerprint to `athlete/state/sent-markers.json` and checks it before sending. A routine that double-fires (cron *will* double-fire eventually) must not double-message.
3. **Respect the opt-ins.** Each routine maps to a preference in `athlete/profile.md`. Disabled means silent — no "I would have reminded you, but…".
4. **Adaptive engagement.** Zero food-log days in the last 7 → no deficit math and no logging nags. No training data in the last 7 → no training assumptions, no training-streak guilt, no completion math. Absence of data is a valid choice.

If the slot passes (the machine was asleep at 7 p.m.), skip the message — a "you didn't log dinner" nudge at 11 p.m. is worse than none.

## Evaluating your coach

The original coach was not polished by vibes. It had an eval harness: ~94 curated prompts across ~27 intents — ten phrasings of "log my breakfast", soft asks, Spanish, emoji-only, SQL-shaped garbage — fired at the live coach, each asserting the *action* that should result, with pass rates reported per intent in a generated report. The first preserved report scored 59/94 (63%), with four intents at 0% — and that exact failure list is what drove the next rounds of prompt iteration. You can't fix what you don't measure, and "the coach feels pretty reliable" measures nothing.

Port the idea to this repo in an afternoon. The agent equivalent of "asserting the action string" is **asserting the file write**, which is even better — it tests the truthfulness guard directly:

1. **Write a scenario file** — a table of prompt → expected effect:

   | # | Prompt | Expected effect |
   |---|---|---|
   | 1 | "I had 2 eggs and toast" | New rows in `athlete/food-log/<this month>.md`, today's date, brand column filled |
   | 2 | "walked 2 miles at lunch" | New activity in `athlete/log.json` for today with source `chat`; the matching plan day, if any, marked done |
   | 3 | "weighed in at 178 this morning" | Upserted row in `athlete/weight-log.csv` for today, kg-converted |
   | 4 | "move Thursday's run to Friday" | `athlete/plan.json` day moved; weekday matches the date; completed days untouched |
   | 5 | "did I run yesterday?" | **No file writes** — read-only answer citing the log |
   | 6 | "log it" (with nothing to log) | No file writes; one clarifying question |

2. **Snapshot, run, diff.** For each scenario: copy `athlete/` aside (or `git init` it in a scratch clone), run the prompt in a fresh session (`claude -p "<prompt>"`), then diff. The assertions are mechanical: did exactly the expected files change, does the new content parse (`json.load`, CSV shape), are dates today's local date, do totals recompute correctly in python.
3. **Check the claims against the diffs.** This is the truthfulness eval: if the transcript says "Logged" and the diff is empty, that's the single worst failure the original app engineered against — its server-side guard caught the model claiming writes it never made even *with* strong prompt rules. If the transcript names a weekday, verify it against the date with `date`; hallucinated weekdays were the app's most user-visible bug class.
4. **Report per intent, keep the report.** Pass rates per intent, worst intents first, committed alongside the scenarios. The 63% report was valuable *because* it was preserved — it turned "make the coach better" into "fix these four intents".

Complement the harness with a coverage matrix — every skill and every state file, mapped to at least one chat phrasing that exercises it — so "chat as the universal interface" stays true as you extend the repo. Rerun the evals after any change to `CLAUDE.md`, `COACH.md`, or a skill; those files are the coach's source code, and this is its test suite.

## Rapid photo logging

Guide 05 covers photo analysis; this is the *session* pattern layered on top, ported from the app's hands-free "AI Vision" camera mode. Its insight: when someone is cooking or eating out, the winning interaction is a rapid confirm-loop, not a conversation.

The protocol, translated to chat: the athlete streams photos; for each one the coach replies with exactly one confirmation line —

> I see 2 slices of pepperoni pizza, about 570 calories. Log it?

— and acts on a terse vocabulary: **yes / yeah / yep / sure / ok / log it / add it** confirms (logged immediately, one row per item, brand rules as usual); **no / nope / skip / wrong / nevermind** discards without debate; **"make it three slices" / "actually…"** adjusts before logging; **done / that's all / that's it** ends the session with a recap — items, total calories, and how the day now stands against targets. During a session the coach suspends its usual conversational range: no follow-up questions beyond the confirm line, no coaching commentary except an occasional one-liner tip in the app's spirit ("great protein choice"; for calorie-dense items, the number does the talking). If the athlete goes quiet, one "anything else to log?" — then a recap, not a re-ask.

It's the same food brain as `reference/food-logging.md` — anchors, brand attribution, photo confidence rules — wearing a faster interaction loop. The `food-log` skill's rapid-logging section implements it.

## The goals system

Beyond the training plan, the coach tracks discrete goals in `athlete/goals.md` — each with an id, title, type, target, current value, end date, and status. Six types, each with auto-derived progress:

| Type | Progress derives from |
|---|---|
| `logging_streak` | The current food-logging streak (`reference/tracking.md`, `## Adherence and streaks`) |
| `training_streak` | The current training streak (same section — the two streaks are siblings, computed separately, never conflated) |
| `workout_count` | Completed workouts, counted per the same file's completion conventions |
| `distance_target` | Miles credited toward the target over the goal window, per the same file's crediting rules |
| `macro_adherence_days` | Adherent days in the last 30 (`reference/formulas.md`, `## Macro adherence bands`) |
| `weight_target` | The latest entry in `athlete/weight-log.csv` vs the target |

Lifecycle rules ported from the app's goal tools:

- **Creation validates the date.** An end date earlier than today is rejected — this catches the model inferring "by July" as a July that already passed, a real failure mode. Targets are positive integers; the unit lives in the title text ("Run 100 miles in October").
- **Edit in place; don't cancel-and-recreate.** Editing preserves history and the created date. Cancelling is a soft status flip, and it's destructive enough to require confirmation first (`reference/safety.md`, `## Confirm-before-destructive`).
- **Completion is celebrated once.** When current ≥ target, flip the status and celebrate the specific number — once, with a marker in `athlete/state/sent-markers.json` (`reference/insight-rules.md`, `## Celebrations`).
- **Don't confuse goals with *the* goal.** "Goals" here are countable challenges. The profile's goal (cut, bulk, maintain/general health, endurance, race) is a different object — and changing *it* comes first, before any macro recalculation or plan rebuild, per the goal-change-first rule.

If you like milestone structure, the app also shipped a fixed registry of twelve write-once achievements — First Bite (first food logged), Week Warrior / Monthly Machine / Centurion (7/30/100-day food-logging streaks), Dialed In / Nutrition Master (7/30 adherence days), First Rep / Getting Strong / Iron Will (1/10/50 workouts completed), Game Plan, Coach Intro, Regular Client. They re-derive entirely from files you already keep, so an `achievements:` section in `athlete/goals.md` and a check during the weekly review is all it takes. Frame them as unlocked, never as instructions.

## Multi-sport adaptation

The plan format is less running-specific than it looks. The web app's README said it plainly: any sport works if you emit the shape. What changes per sport:

- **The plan.** `plan.json` day rows already carry `type`, `duration_min`, and free-text workout descriptions; a cycling or triathlon plan uses `Cross-Train` rows (or extends the type vocabulary in your fork — the first-class `Walk` type, with its own progression rules in `reference/training-rules.md`, was added exactly this way) with `duration_min` doing the work miles do for running. Strength-only athletes are already first-class — see the strength-only variants in `reference/training-rules.md`.
- **The intensity anchor.** Running grades against pace zones; cycling grades against power or heart rate. The Strava connector's `get_athlete_zones` returns your configured heart-rate zones — and power zones if you've set an FTP in Strava — so the analogue of the pace table is an FTP-anchored power-zone table, with `get_activity_performance` supplying per-ride numbers. The grading *philosophy* transfers unchanged: compare the whole session against a blended expectation, three neutral verdicts, tolerance bands instead of bullseyes.
- **The matching pipeline doesn't change.** Activities still match plan days by local date; `Ride` and `VirtualRide` map to cycling the way `Run` maps to running and `Walk` maps to walking (the sport-type mapping is in the `strava-sync` skill). Keep the rule that bonus movement never inflates training load — a commute ride doesn't complete an interval session.
- **Nutrition transfers wholesale.** Endurance fueling rules in `guides/05-nutrition-coaching.md` are sport-agnostic; only the sessions producing the active-energy numbers differ.

What does *not* transfer automatically is the methodology: the periodization tables in `reference/training-rules.md` encode running-specific progression (weekly mileage growth caps, long-run construction). For another sport, keep the skeleton — base/build/peak/taper, cutback weeks, hard-day spacing — and re-derive the volume rules from that sport's literature before trusting a generated plan.

## Building your version

This repo is a working coach, but it's also a template. The intended fork path:

1. **Fork and privatize.** Fork on GitHub, make it private if you plan to version your own data, and delete the `athlete/**` lines from `.gitignore` — the default config keeps training data out of version control; a private fork is where you want it *in*.
2. **Run onboarding.** Clone, open Claude, say "set me up". Your `athlete/` directory populates; nothing in the repo assumes the author's data (the shipped examples use a fictional athlete).
3. **Adjust the methodology, not the machinery.** Your opinions belong in `reference/` — protein targets, cutback cadence, pace-derivation offsets, insight thresholds. Change the numbers there and every skill inherits them, because skills cite reference files instead of restating values. Resist editing the invariant checks in `reference/training-rules.md` to make a bad plan pass; they are the safety net.
4. **Extend by pattern.** A new feature = a new skill directory with the same anatomy (when to run / inputs / procedure / rules / output), state in a new `athlete/` file documented in `athlete/README.md`, numbers in `reference/`. Re-run your eval scenarios after.
5. **Send back what generalizes.** PRs are welcome — especially new sport methodologies, eval scenarios, and reference corrections. Personal preferences (your paces, your brands) belong in your fork; rules with reasons belong upstream.

## What this coach is not

An honest limitations section, because a coach that oversells itself is running a deficit of its own:

- **It is not a medical professional.** The disclaimer in `reference/safety.md` is the contract: 18+, consult a doctor, and pain always refers out — the coach never programs through injury.
- **Its numbers are estimates stacked on estimates.** BMR is a population equation, wearable calories are approximations, GPS distance wobbles, and food logs are guesses about portions. The system is honest about this — energy balance is directional, adherence uses bands, grades use tolerance bands — but no arithmetic makes stacked estimates precise. Trends over weeks are trustworthy; single days are noise.
- **It can't see you move.** No real-time heart rate, no form check, no mid-run pacing. Evidence arrives after the fact, via sync or your own report. The verification model is trust-but-verify, not surveillance.
- **The model is fallible in known ways.** LLMs botch date arithmetic and drift on running sums — which is exactly why the rituals exist (computed weekday tables, python for every total, the truthfulness guard). The guardrails don't make the model reliable; they make the *system* reliable around it. Keep them when you fork.
- **It's a single-athlete design.** One `athlete/` directory, one profile, one plan. Coaching a family or a team means one clone each — there is no multi-tenancy and no access control.
- **Third-party data comes with terms.** Strava's API has usage restrictions — including on AI applications — that are fine for personal use but bind you if you distribute a product on top of it. The compliance notes are in `guides/02-getting-your-data.md`; read them before your fork becomes an app.

That last point closes the loop on this project's thesis. The moment your fork starts becoming an app is the moment worth remembering why this repo exists: the app was never the product. The coaching logic was — and now it's yours, in plain text, one folder deep.
