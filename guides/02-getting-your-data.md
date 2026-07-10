# Getting your data

Coaching quality scales with evidence. A coach that can see your actual runs grades them against your plan, computes your real training load, and grounds every recommendation in what you did rather than what you remember doing. This guide covers the four ways to get real data in front of your coach, from best to most universal — and the exact formats, commands, and gotchas for each.

## The decision tree

Work down this list and stop at the first yes:

1. **Can you connect the Strava MCP connector?** (claude.ai, or Claude Code with the connector configured.) Do it — this is the best path: live activity data, zero maintenance. → Path A
2. **Do you have an iPhone?** The Apple Health export is the *richest* source — it adds active energy, steps, and weight history, giving your coach a daily-movement picture, a weight trend, and the measured burn that powers the nutrition side (TDEE) in a way activity data alone can't. → Path B. Paths A and B together are the full-fidelity setup.
3. **Do you want an always-on deployed dashboard that syncs itself?** You'll need your own Strava API credentials and a tiny serverless proxy. → Path C
4. **None of the above?** Tell your coach what you did, in plain language. This path always works and is never wrong to use. → Path D

Whatever the source, everything is normalized into the same files: matched activities and the computed fitness block land in `athlete/log.json`, plan-day actuals land in `athlete/plan.json`, and workout/daily health rows land in `athlete/health/`. The skills that do the work are `strava-sync` and `healthkit-import`; this guide is about getting them something to read.

## Path A — the Strava MCP connector

**Setup.** In claude.ai: **Settings → Connectors → Strava → Connect**, then approve access in the Strava window that opens. In Claude Code, the same account's connectors surface as MCP tools named `mcp__claude_ai_Strava__*` — verify with `/mcp`, or just ask the coach whether it can see its Strava tools. If they don't appear (exact mechanics vary by version), you can instead add any Strava MCP server directly with `claude mcp add`. Either way, that's the whole setup — OAuth, token refresh, and rate limiting are the connector's problem, not yours. And you don't have to get this right up front: if you say "sync my Strava" with no connector present, the `strava-sync` skill walks you through these steps before it ever falls back to Path C's manual cookbook.

**What your coach gets.** The connector exposes these tools (short names; the exact prefix varies by harness — for example `mcp__claude_ai_Strava__list_activities`):

| Tool | Used for |
|---|---|
| `list_activities` | The workhorse: activities over a date range, with distance, moving time, and pace |
| `get_athlete_profile` | Sex, weight (always kg on the wire), measurement preference — bootstraps intake |
| `get_athlete_zones` | Heart-rate zones for the profile |
| `get_activity_streams` | Per-second streams (pace, HR) for deep-dives on a single run |
| `get_activity_performance` | Performance summaries for an activity |
| `get_training_plan` | Strava's own plan data, if you use it |
| `get_gear` | Shoe mileage, if you track it |

**How it's used.** The `strava-sync` skill pulls activities from 35 days *before* your plan's start date through your race or end date — the pre-plan window matters because your base training feeds the "current fitness" picture — then matches runs to plan days by local calendar date, auto-confirms completed days, grades each run, and recomputes the fitness block. The matching and grading rules live in `reference/tracking.md`; you never trigger any of this manually beyond saying "sync my Strava."

## Path B — the Apple Health export

Apple Health is the union of everything your devices know: every workout from every app, plus daily active energy, steps, distance, and weight history. It arrives as a file you export, so it's periodic rather than live — a weekly export keeps everything current.

**Getting the export.**

1. On your iPhone, open the Health app.
2. Tap your profile picture (top right) → **Export All Health Data** → Export.
3. Wait (it can take a few minutes), then share the resulting `export.zip` to your computer — AirDrop, Files, or email to yourself.
4. Drop it into your project folder and tell your coach it's there.

**What's inside.** The zip contains `export.xml`, which is frequently hundreds of megabytes — the `healthkit-import` skill parses it as a stream rather than loading it whole. The records it consumes:

| HealthKit type | Becomes |
|---|---|
| `HKQuantityTypeIdentifierActiveEnergyBurned` | `active_kcal` in `athlete/health/daily.csv`, summed per local day |
| `HKQuantityTypeIdentifierStepCount` | `steps`, summed per local day |
| `HKQuantityTypeIdentifierDistanceWalkingRunning` | `distance_m`, summed per local day |
| Body mass records | `weight_kg` in `daily.csv` and `athlete/weight-log.csv` |
| `HKWorkout` records (type, duration, kcal, distance) | Rows in `athlete/health/workouts.csv`, then matched to plan days per `reference/tracking.md` |

The active-energy column is the quiet star: once at least 7 of the last 28 days have energy data, your maintenance calories are computed from *measured* burn instead of an activity multiplier (`reference/formulas.md` § Maintenance calories (TDEE)). The same columns feed the weekly activity-trend callouts in your Monday review (`reference/insight-rules.md`), and the weight history feeds the smoothed weight trend (`reference/formulas.md`, `## Weight trend math`) without you ever typing a number.

**The Strava→Health relay.** If your runs live on Strava but you want them flowing into Health (and from there into your exports), turn on Strava's own relay: in the Strava app, **Settings → Applications, Services, and Devices → Health → connect → enable "Send workouts to Health."** From then on, Strava workouts arrive as HealthKit data — one pipeline, and notably the pipeline Strava itself sanctions for downstream use (see the compliance section below). If you run both Path A and Path B, the import skill dedupes: a Strava activity and a Health workout starting within 3 minutes of each other with the same type count once.

## Path C — your own Strava API app (the OAuth cookbook)

This is the path for the `deploy-webapp` skill — a deployed dashboard needs its own server-side Strava access. It's a one-time, ~10-minute bootstrap, exactly as the original marathon web app did it.

**Step 1 — create the API app.** Go to `https://www.strava.com/settings/api` and create an application. Set **Authorization Callback Domain** to `localhost`. Copy the **Client ID** and **Client Secret**.

**Step 2 — authorize in a browser.** Open this URL (with your client ID substituted):

```
https://www.strava.com/oauth/authorize?client_id=CLIENT_ID&response_type=code&redirect_uri=http://localhost/exchange&approval_prompt=force&scope=activity:read_all
```

Approve access. Your browser will redirect to `http://localhost/exchange?code=THE_CODE&...` — the page won't load, and that's fine. Copy the `code` value from the address bar.

**Step 3 — exchange the code for a refresh token.** Read the secret with `read -s` first — pasting it directly into a command line would leave it in your shell history:

```bash
read -s STRAVA_CLIENT_SECRET   # paste the client secret at the silent prompt
curl -X POST https://www.strava.com/oauth/token \
  -d client_id=CLIENT_ID \
  -d client_secret="$STRAVA_CLIENT_SECRET" \
  -d code=THE_CODE \
  -d grant_type=authorization_code
```

The response contains an `access_token` (short-lived) and a `refresh_token` (long-lived). The refresh token is the prize — keep it.

**Step 4 — store the secrets.** Locally, put them in a `.env` file (the repo's `.gitignore` already excludes `.env*`); for a deployment, set them as server-side environment variables:

```
STRAVA_CLIENT_ID
STRAVA_CLIENT_SECRET
STRAVA_REFRESH_TOKEN
```

These three values must never appear in front-end code, committed files, or chat transcripts.

**Step 5 — the refresh cycle.** Access tokens live about 6 hours, so every sync starts by refreshing:

```bash
curl -X POST https://www.strava.com/oauth/token \
  -d client_id=$STRAVA_CLIENT_ID \
  -d client_secret=$STRAVA_CLIENT_SECRET \
  -d grant_type=refresh_token \
  -d refresh_token=$STRAVA_REFRESH_TOKEN
```

**Step 6 — pull activities.**

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" \
  "https://www.strava.com/api/v3/athlete/activities?after=EPOCH_SECONDS&per_page=100"
```

Four gotchas, each of which has bitten someone:

- `after` is epoch **seconds**, not milliseconds and not an ISO date. The original app used a 75-day window: `now − 75 × 86400`.
- **Verify the granted scope.** The consent screen lets users uncheck boxes; check that the token response's `scope` field actually contains `activity:read_all` (or at minimum `activity:read`) rather than trusting what you requested.
- **Refresh-token rotation.** Strava sometimes returns a *new* refresh token on refresh. A single-athlete setup with the token in an env var usually survives this, but persist the returned value whenever you can — a stale refresh token bricks the connection silently.
- **Rate limits are per application**: 200 reads per 15 minutes, 2,000 per day. On a 429, read the `X-ReadRateLimit-Usage` header and back off to the next quarter-hour window (:00/:15/:30/:45). The deployed pattern in `deploy-webapp` sidesteps this entirely with a 10-minute edge cache (`s-maxage=600`) in front of the proxy.

One forward-compatibility note: Strava is migrating to the base URL `https://www.api-v3.strava.com` with mandatory `Authorization: Bearer` headers by June 2027. The commands above work today; new code should target the new base.

## Path D — plain chat logging

No connector, no exports, no tokens. Just tell your coach:

> "Ran 5.2 miles this morning, about 9:10 pace, felt easy."
> "Did the Tuesday tempo but cut it to 4 miles — legs were dead."
> "Lifted at lunch, 45 minutes, upper body."

The `daily-checkin` skill records it in `athlete/log.json` and marks the plan day complete. Two rules keep this path honest and pleasant. The coach credits generously: a manually confirmed day without a measured distance counts at its planned distance (`reference/tracking.md` § Completion stats). And the coach never nags a gap — a missing day is a question at most ("did Thursday's run happen, or should we move it?"), never a scolding.

Chat logging also backstops every other path: a treadmill run that never hit Strava, a watch that died mid-run — say the word and it's logged.

Food takes the same path — in fact it's the *only* path food takes, because there is no food connector to configure. "Two eggs and toast, black coffee," a photo of the plate, or a barcode number all route to the `food-log` skill, which parses the meal into the day's table in `athlete/food-log/`; a chat weigh-in ("184.2 this morning") lands in `athlete/weight-log.csv` the same way. The grammar and portion heuristics live in `reference/food-logging.md`, and the whole nutrition loop is [`05-nutrition-coaching.md`](05-nutrition-coaching.md).

## The wearables bridge — which path does your watch take?

You don't need any particular watch, and you don't need this coach to speak your watch's protocol — you need your watch's data to reach Strava or Apple Health, and nearly every device made in the last decade does one or both:

| Device | Route in | Notes |
|---|---|---|
| Garmin, Coros, Polar, Suunto, Wahoo | Native auto-sync to Strava → Path A | Every one of these vendors ships a "connect to Strava" toggle in its companion app or web settings. Flip it once; new activities appear on Strava within minutes of saving. |
| Whoop | Strava or Apple Health sync → Path A or B | Workouts arrive fine. Whoop's headline numbers — HRV, sleep, strain — are **not** modeled by this coach; they stay behind, and pretending otherwise would be dishonest. |
| Apple Watch | Apple Health export → Path B | Workouts, active energy, steps, and weigh-ins all ride the same export. |
| Fitbit | No clean path | Fitbit-to-Strava bridges are third-party and flaky. Chat logging (Path D) works and is honest. |

The upshot: this coach works with any watch that syncs to Strava or Apple Health — which is nearly all of them.

## What each path yields

| Data | A: Strava MCP | B: Health export | C: Manual API | D: Chat |
|---|---|---|---|---|
| Runs with distance and pace | Yes, live | Yes, per export | Yes, live | As reported |
| Auto-confirmation of plan days | Yes | Yes | Yes | Manual |
| Run grading vs plan | Yes | Yes | Yes | If pace given |
| Heart-rate zones / HR data | Zones + activity HR | Workout HR | Summary HR when present | No |
| Active energy + steps (daily movement, feeds TDEE) | No | **Yes** | No | Self-reported |
| Weight history | Current weight only | Yes | No | Weigh-ins in chat |
| Per-second streams / splits | Yes (`get_activity_streams`) | No | Per-activity calls | No |
| Freshness | On demand | As often as you export | On demand | Live |
| Maintenance burden | None | An export a week | Tokens + proxy | None |

## The wire format

Every path is normalized into one canonical activity shape before matching — this is the contract the `strava-sync` skill (and anything you build on top) works against:

```json
{
  "sport_type": "Run",
  "start_local": "2026-07-04T07:12:00",
  "id": 123456789,
  "name": "Morning Run",
  "summary": { "distance": 9656.1, "moving_time": 3120 }
}
```

| Field | Type / units | Notes |
|---|---|---|
| `sport_type` | string | Fall back to the legacy `type` field (`sport_type ?? type`) on older-shaped responses. Run matching uses the exact string `"Run"` — `VirtualRun` and `TrailRun` are excluded unless you opt them in deliberately. |
| `start_local` | `YYYY-MM-DDTHH:MM:SS` | Local wall-clock time with **no timezone suffix**. Take the date key with the first 10 characters; never parse it as UTC or convert timezones, or evening runs land on the wrong plan day. |
| `id` | number | Strava activity id — kept for links and dedupe. |
| `name` | string | As titled on Strava. |
| `summary.distance` | meters | Divide by exactly 1609.34 for miles. |
| `summary.moving_time` | seconds | Pace math uses moving time, never `elapsed_time`. |

The MCP connector returns a superset (elapsed time, elevation gain in meters, average/max speed in m/s, and a `total_calories` field the raw REST list endpoint does *not* have — don't assume field parity between MCP and raw API). Average and max heart rate appear on the summary when the device recorded them.

Downstream of this shape, the pipeline is deterministic and fully specified in `reference/tracking.md`: date-keyed matching with longest-run-wins, grading against a blended expected pace, and the 7/28-day fitness computation.

## Privacy and compliance

**Your data stays local.** Everything the skills write lives in `athlete/`, which the repo's `.gitignore` excludes from version control by default. Nothing is uploaded anywhere except the API calls you explicitly configure. If you want your training history versioned, that's a one-line `.gitignore` edit in a *private* fork — a deliberate act, not a default.

**Strava's AI restriction.** Strava's API policy (effective June 2026, §5.3) prohibits using Strava API data in connection with the development, training, evaluation, or operation of AI applications — explicitly including retrieval-augmented setups. Pulling your own data, with your own credentials, for your own personal coaching workflow is a different situation from shipping a product on the Strava API — but this repo isn't legal advice, and if you build anything *distributed* on top of these skills, take the policy seriously: the sanctioned pattern is the Strava→Health relay from Path B, where the user routes their own workouts through Apple Health and the data enters as HealthKit data under Apple's terms. That is exactly why the relay exists as a first-class path here. Distributed apps face further constraints (7-day caching limits, display-only usage, per-athlete authorization caps) that personal use never touches.

**Secrets hygiene.** Client secrets and refresh tokens exist only in `.env` files and server-side environment variables. Never paste them into chat, never commit them, never put them in front-end code — the entire proxy pattern in `deploy-webapp` exists so a deployed page can sync without shipping a secret to the browser.
