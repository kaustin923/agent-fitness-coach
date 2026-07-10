# Surfacing

A coach's value dies in delivery. The right adjustment, surfaced as a wall of text at the wrong moment, is worse than no adjustment — so this project treats *how information reaches the athlete* as a designed system, not an afterthought. The system was distilled from two shipped surfaces: the iOS app's insight and summary machinery, and the marathon web app's three-tab dashboard.

There are five surfacing modes, from lightest to heaviest. Your default lives in `athlete/profile.md` (set during intake — `guides/01-intake-and-preferences.md`); any mode can be requested ad hoc.

| Mode | What it is | When it fits | Produced by |
|---|---|---|---|
| Morning today card | A few chat lines: today's session, yesterday's verdict, at most two insights | Every training day; the default heartbeat | `daily-checkin` |
| Post-run one-liner | A single graded sentence after a synced activity | Immediately after a workout lands | `strava-sync`, `daily-checkin` |
| Weekly markdown review | A written report with frozen numbers and a grade table | Monday mornings; any "how was my week?" | `weekly-review` |
| Living dashboard | A regenerated single-file HTML app, three tabs | Visual people; mid-block "how am I tracking?" | `dashboard` |
| Deployed website | The dashboard as a real URL on your phone's home screen | Race builds you check daily; sharing with a human coach | `deploy-webapp` |

## Mode 1: the morning today card

The today card answers three questions in under thirty seconds of reading: what happened yesterday, what's on today, anything worth knowing right now. In chat it looks like this:

> **Today's session — Tue, Aug 11**
> Tempo · 5 mi @ threshold
> Warm-up 1 mi easy · 5 mi @ 7:55–8:10 · cool-down 1 mi easy — 7 mi total.
>
> Yesterday's easy 5: Strava · 5.2 mi @ 9:22 — on target.
> You're at 3 of 4 sessions this week with the long run still to come.

The conventions are exact, ported from the web app's hero card. The lead line is "Today's session" when today has a workout, "Up next" with the weekday *and date* when the next session is later, a "your 15-week build starts `<date>`" preview before the plan begins, a countdown in race week, and pure celebration after the race. The headline uses the day's authored `title` verbatim ("Tempo · 5 mi @ threshold"); structured runs get warm-up/workout/cool-down lines, continuous runs get a single target-pace line, walking days get a duration line ("Walk · 40 min (brisk)"), and a strength sidecar gets its own callout. Rest days are framed as productive — "Nothing to log — rest is training too" — because a rest day has nothing to fail.

Special states matter more than the happy path. Pre-plan, race-day, and post-race mornings each have explicit branches; the generic "next upcoming day" fallback misframes all three.

## Mode 2: the post-run one-liner

When a synced activity matches a planned run, the athlete gets one sentence with the actuals and a grade:

> Tempo done — 7.1 mi @ 8:38 against an expected 8:41 for the whole session. On target.

Two things make this line trustworthy. First, the grade compares your average against a **blended expected pace** for the entire session — warm-up and cool-down at easy pace, recovery jogs at recovery pace, reps at rep pace — never against the rep pace alone, which would make every interval day read "slower than target" (the tolerance is ±15 s/mi around the blend; the full algorithm is `reference/tracking.md`, `## Run grading`). Second, the grade vocabulary is neutral and three-valued, always: *Faster than target / On target / Slower than target*. Slower renders amber, not red — caution, never failure. That palette decision is deliberate and repo-wide.

Walk days verify more simply. A synced walk covering at least 60% of the planned duration marks the day done, and its one-liner reports duration and distance with no pace grade — walks are graded by showing up, not by speed.

## Mode 3: the weekly markdown review

The heaviest written mode: a Monday report over the last completed Monday–Sunday, saved to `athlete/reviews/YYYY-Www.md` and summarized in chat. Its discipline is that every number is computed first, in python, and the prose is written around the frozen numbers — never the reverse. An excerpt:

> **Week of Aug 3–9 — 6 of 7 sessions · 86%**
> Miles: 27.4 actual vs 26 planned (+1.4).
>
> | Day | Session | Plan mi | Actual | Pace | Grade |
> |---|---|---|---|---|---|
> | Tue 08-04 | Tempo · 5 mi @ threshold | 7 | 7.1 | 8:02 | On target |
> | Thu 08-06 | Easy · 5 mi | 5 | — | — | Skipped |
> | Sat 08-08 | Long run · 10 mi | 10 | 10.2 | 9:18 | On target |
>
> Nutrition: 5 of 7 days logged, 3 adherent. Weight: −0.4 kg this week, on pace for your target rate.
> Thursday was the second skipped Thursday this month — want me to move that session to Friday permanently?

Adjustment suggestions appear only when the triggers fire (completion under 60%, repeated same-weekday skips, fatigue-cited skips), max three, each with a reason and a specific action — and at 80% completion or better the review says so and suggests *nothing*. The full procedure is the `weekly-review` skill; the trigger table is `reference/training-rules.md`, `## Plan adjustment rules`.

## Mode 4: the living dashboard

For athletes who think visually, the `dashboard` skill renders `athlete/plan.json` and `athlete/log.json` into a single self-contained HTML file — inline CSS, inline JS, inline SVG, data embedded as constants, zero external requests — and publishes it as an artifact (redeploying to the same path so the URL stays stable) or opens it locally. It is a pure projection: never hand-edited, regenerated after every sync and plan change.

Three tabs, straight from the shipped web app:

- **Today** — the hero card: lead line, type badge, headline, segment grid for structured runs, strength callout, and an evidence chip ("Strava · 7.2 mi @ 8:41" with a grade pill) once a run is verified. Below it, a tappable seven-day week strip.
- **Plan** — a phase timeline (segments sized by weeks per phase, a TODAY marker, the future faded) over per-week accordion cards: focus line, progress bar, one row per day with workout text, verified actuals, and planned miles.
- **Stats** — the completion ring (planned Walk sessions count toward it) with stat tiles (runs done, miles logged, miles to go, training streak), the current-fitness card (7- and 28-day windows, four-week sparkline), a cumulative actual-vs-plan line chart, weekly mileage bars with completion fill, and the training-paces table with a one-line purpose per zone.

### The design system

The dashboard's visual identity is fixed — carry these tokens verbatim (the `dashboard` skill embeds the same set):

```css
:root {
  --bg:#eef0f4; --surface:#ffffff; --surface-2:#f7f8fa;
  --ink:#0d1117; --ink-2:#39424e; --muted:#566071; --faint:#697483;
  --line:#e7e9ef; --line-2:#eef0f4;
  --accent:#4f46e5; --accent-ink:#3b34c4; --accent-tint:#e8e7fc; --accent-2:#7c6cf6;
  --flame:#ea580c; --flame-tint:#ffece0; --green:#0f7a4a; --green-tint:#e6f6ee;
  --amber:#855600; --amber-tint:#fbf1d8; --rose:#be123c; --rose-tint:#fce8ec;
  --violet:#6d28d9; --violet-tint:#f0eafe; --teal:#0e7490; --teal-tint:#e2f4f8;
  --hero-grad:linear-gradient(135deg,#1b1e3d 0%,#2a2467 52%,#4f46e5 130%);
  --radius:18px; --radius-sm:13px;
}
```

Every workout type has a color, an icon, and a short label; badges pair the tint background with the saturated ink foreground:

| Type | Color | Icon | Strip label |
|---|---|---|---|
| Easy, Recovery, Shakeout | accent | route | Easy / Easy / Shake |
| Tempo | amber | gauge | Tempo |
| Interval | rose | zap | Interval |
| Long | green | map | Long |
| Marathon-Pace | violet | flag | MP |
| Cross-Train, Lift | teal | dumbbell | Lift |
| Walk | teal | route | Walk |
| Rest | faint | moon | Rest |
| Race | flame | trophy | Race |

Phase colors: Base → accent, Build → teal, Peak → rose, Taper → violet, Race → flame. Grade pills: on-target → green tint, faster → accent tint, slower → amber tint — **deliberately no red anywhere in the grading palette**. Iconography is inline 24×24 SVG, stroke-width 1.9, `currentColor`, round caps and joins — no emoji, no icon fonts. Every numeric figure gets `font-variant-numeric: tabular-nums` so columns of paces and miles align. The original app was light-only; the agent version must also style dark mode (via `prefers-color-scheme` plus `data-theme` overrides), keeping the accent hues and converting tints to translucent versions.

The design brief behind all of it: calm, data-forward, nothing that shames. The athlete should *want* to open this file every morning of a sixteen-week build.

## Mode 5: the deployed website

The dashboard file is already a complete web app, so the last step is small: put it behind a real URL with a serverless proxy for live Strava sync, and it becomes a site you add to your phone's home screen and check from the trailhead. This is how the author ran his own Chicago Marathon 2026 build.

The `deploy-webapp` skill covers the mechanics — Strava API app, one-time refresh-token exchange, Vercel deployment with a `/api/strava` proxy that keeps the client secret and refresh token server-side and edge-caches responses. It fits when you want the dashboard without opening a chat, or want to hand a URL to a human coach or training partner. One honesty note carried over from the original: a client-side passcode gate on such a site is *privacy from shoulder-surfers, not security* — the real security rule is that OAuth secrets never appear in front-end code. Setup details and API-compliance notes live in `guides/02-getting-your-data.md`.

## Respecting the athlete's preferences

The profile's surfacing preference is binding, not advisory. If it says *chat brief*, the coach doesn't volunteer artifacts; if it says *dashboard*, the coach regenerates the file after every sync instead of narrating stats; if it says *markdown report*, the weekly review is the centerpiece and chat stays terse. Three further rules keep the modes from becoming noise:

- **Brevity floors everything.** Per `COACH.md`, simple questions get 1–3 sentences regardless of mode. A surfacing mode is a ceiling on ceremony, never a mandate for it.
- **Proactive surfaces obey the etiquette rules** — dedupe markers, never-send-zeros, silence for disabled categories — in `reference/insight-rules.md`, `## Proactive-message etiquette`. A Monday summary composed entirely of zeros is not sent at all.
- **Any mode on request.** A chat-brief athlete can say "show me the dashboard" and get it; a one-off request never rewrites the stored preference — only an explicit "from now on…" does.

## QA: the screenshot loop

The original dashboard was polished by a method worth stealing: never judge UI from the code — judge it from device-sized screenshots of *seeded* builds. The web repo pinned "today" to a mid-build Wednesday, marked six weeks of fake runs done at realistic per-type paces, disabled all animations, then captured every tab headlessly at 390 px (phone) and 1180 px (desktop) after every change. The screenshots directory became a visual changelog; a diagnostic build even outlined any element whose right edge escaped the viewport, turning layout overflow — the classic phone-width bug — into a searchable list.

The agent translation is built into the `dashboard` skill's verification checklist: the generated file carries a `TODAY_OVERRIDE` seam, so before publishing, the coach renders it at five pinned dates — pre-plan, mid-build, taper, race day, post-race — and confirms each special state appears (plus a `grep` proving no `:60` pace strings survived). If browser tooling is available, it screenshots at 390 and 1180 px, because most real layout bugs only show at phone width. One platform trap: on macOS, headless Chrome won't size a window below ~500 CSS px, so `--window-size=390,...` silently captures a 500px layout that hides exactly those bugs — get a true 390px viewport from a 390px iframe harness or CDP device emulation instead. Two habits generalize to any artifact this project produces: **pin the date** (an artifact that renders differently tomorrow can't be reviewed today) and **seed realistic data** (empty states hide overflow, real-looking data exposes it).

---

Five modes, one voice. Whatever the medium — three chat lines, a markdown table, a completion ring — the numbers come from the same files, computed the same way, graded in the same neutral vocabulary. Surfacing is presentation; `athlete/` is always the truth.
