# Coaching from a claude.ai Project

Everything in this repo runs happily in Claude Code — but nothing about the coaching logic actually requires a terminal. The files are markdown, the skills are procedures, and claude.ai Projects can hold both. This guide is the no-terminal path: get the files, build the Project, learn the four browser-mode adaptations, and practice the one habit that replaces the filesystem.

Expect trade-offs, stated honestly below. What you keep is the whole point of the repo: the same coach, the same rules, the same files — readable, portable, yours.

## Step 1 — get the files (no git required)

1. Open the repo on GitHub in your browser.
2. Click the green **Code** button → **Download ZIP**.
3. Unzip it anywhere. You now have every file this guide mentions, no clone, no terminal.

That's the entire installation.

## Step 2 — build the Project

On claude.ai, create a new Project (call it whatever your coach should be called). Then place the repo's pieces where a Project can use them:

| Repo piece | Where it goes | Why |
|---|---|---|
| `CLAUDE.md` | Paste into the Project's **instructions** | The boot sequence, file map, and rules — including the "No shell or filesystem?" block written for exactly this mode |
| `COACH.md` | Upload to **project knowledge** (or paste after `CLAUDE.md` if it fits) | The persona and operating manual; the boot sequence reads it first |
| `skills-for-projects.md` (repo root) | Upload to **project knowledge** | All twelve skills concatenated into one file, because a Project can't hold a `.claude/skills/` directory tree. Generated from the same skill files Claude Code uses — same procedures, one document |
| `reference/` — all seven files | Upload to **project knowledge** | Every formula, threshold, and decision table; the skills cite these constantly |
| `templates/` — `plan.schema.json` plus the markdown templates | Upload to **project knowledge** | The plan schema and the worked examples skills render from |
| `guides/` | Skip, or keep for yourself | Written for humans; the coach doesn't need them to operate |
| `athlete/` | Nothing to upload on day one | Your data doesn't exist yet — the coach creates it in chat, and you save it back (Step 4) |

Two mechanics worth knowing before you start:

- **Instructions are always read; knowledge is consulted.** The Project's instructions travel with every message, which is why `CLAUDE.md` — the boot sequence and the binding rules — goes there rather than into knowledge. Everything else (skills, references, your athlete files) is material the coach pulls in when a task calls for it, which matches exactly how Claude Code reads those same files off disk.
- **Document names are load-bearing.** Name every uploaded document by its repo path — `reference/tracking.md`, `athlete/profile.md` — not a prettified title. The skills cite files by path ("the math is in `reference/formulas.md`, `## Weight trend math`"), and those citations only resolve if the names match.

Start a conversation in the Project and say "set me up." Onboarding runs exactly as it would in a terminal.

## Step 3 — the four browser-mode adaptations

The skills assume a shell and a filesystem. On claude.ai neither exists, so four substitutions apply — the same ones `CLAUDE.md`'s browser block enforces:

1. **Dates come from context, and the coach says so.** There is no `date +%F` to run. claude.ai supplies the current date in the conversation context; the coach works from that and announces it ("Working from today being Wed Jul 8 — tell me if that's wrong") instead of silently guessing. The weekday↔date table still gets built and every weekday still pairs with its date; only the source of "today" changes.
2. **Project knowledge is the filesystem.** "Read `athlete/profile.md`" becomes "find the document named `athlete/profile.md` in project knowledge." Keep the repo-style paths as the document names when you save files back — every citation in the skills and references keeps working verbatim.
3. **Compute in the analysis tool, not in the model's head.** The compute-don't-guess rule survives the move: claude.ai can run code in-chat, and totals, paces, trend lines, and unit conversions go through it. If a conversation somehow has no code tool, ask the coach to show its arithmetic step by step — never accept a mentally-summed total.
4. **The dashboard becomes an artifact.** There's no local `athlete/dashboard.html` to open, so the `dashboard` skill renders the same single-file HTML as a claude.ai artifact instead. Same three tabs, same design tokens, a shareable link instead of a local file.

The Strava connector, notably, is *not* a trade-off — it's native here. **Settings → Connectors → Strava → Connect** and Path A from `guides/02-getting-your-data.md` works exactly as written.

## Step 4 — the save-back loop (the one habit)

In Claude Code, every data change is a file write and memory is automatic. In a Project, chats are ephemeral but project knowledge persists — so **you** are the write step. The loop:

1. You say something that changes data: a weigh-in, a completed run, a plan tweak.
2. The coach makes the change and then renders the **complete updated file**, with its exact path as the heading.
3. The coach ends with: *"save this back to project knowledge, replacing the old copy."*
4. You copy the block into project knowledge under that same document name, replacing the previous version. Thirty seconds, and your coach's memory is durable again.

A real exchange looks like this:

> **You:** weighed in at 79.4 this morning
>
> **Coach:** Noted — 79.4 kg for Wed Jul 8, trend is down 0.3 kg over two weeks. Here's the updated file:
>
> `athlete/weight-log.csv`
> ```csv
> date,weight_kg,source
> 2026-06-24,80.1,chat
> 2026-07-01,79.7,checkin
> 2026-07-08,79.4,chat
> ```
> Save this back to project knowledge, replacing the old copy.

Three notes that keep the loop light:

- **Only a handful of files change often.** `athlete/food-log/YYYY-MM.md` (if you log meals) and `athlete/log.json` do most of the work, with `athlete/weight-log.csv` and occasionally `athlete/plan.json`, `athlete/macros.md`, and `athlete/goals.md` behind them. For food days, one save at day's end beats one per meal. `athlete/profile.md` changes rarely after onboarding; weekly reviews are new documents you add once a week.
- **Plan changes save two files.** `athlete/plan.json` is canonical and `athlete/PLAN.md` is the human view rendered from it — after any plan build or adjustment the coach renders both, and both go back to project knowledge. If they ever disagree, the JSON wins and the coach regenerates the view; never hand-edit `PLAN.md`.
- **If you forget, say so.** The next session boots from whatever project knowledge holds. If you skipped a save, tell the coach what happened since ("I saved nothing since Thursday — I ran 5 on Friday and weighed 79.2 Saturday") and it reconciles and re-renders the files. The habit is cheaper than the repair, but the repair always works.

## What transfers, and what honestly doesn't

| Capability | In a claude.ai Project |
|---|---|
| Onboarding, plan building, plan adjustment, race prep | Full — pure conversation plus the save-back loop |
| Strava sync (Path A) | Full, and native — the connector lives in claude.ai settings |
| Chat logging of activities and weigh-ins (Path D) | Full |
| Food logging and macro coaching | Full — plain-text meals, and meal *photos* attach natively in the chat; daily totals via the analysis tool |
| Daily check-in, weekly review, goals | Full — dates from context, numbers via the analysis tool |
| Dashboard | As an artifact instead of a local file — same design, shareable link |
| Apple Health export (Path B) | **Not practical.** `export.xml` runs to hundreds of megabytes; upload limits stop it long before parsing does. Use Strava plus chat logging instead |
| Deployed website (Path C, `deploy-webapp`) | **Needs a terminal.** Do that one step from Claude Code if you want it, or skip it — the artifact dashboard covers most of the value |
| Scheduled routines (`guides/07-going-further.md`) | No cron. If your claude.ai plan has scheduled tasks, the same etiquette rules apply; otherwise *you* are the scheduler — "good morning" runs the check-in, "how was my week?" runs the review |

## Where your data lives now

One honest difference from the terminal path. In Claude Code, `athlete/` sits on your disk and the repo's `.gitignore` keeps it out of version control; in a Project, your athlete files live in project knowledge — that is, in your claude.ai account. Same files, different custodian. Two consequences:

- **Keep a local copy anyway.** Durability is the whole point of plain files, so every few weeks paste your athlete documents into a folder on your machine. They're small, and the save-back loop means the latest version of every file is always right there on screen to copy.
- **Switching back is copying, not migrating.** The two modes read identical formats. Drop your saved documents into `athlete/` in a clone of the repo and Claude Code boots from them as if it had written every line — and the reverse move works the same way. Nothing about this path locks you in.

## When something drifts

The browser mode has three characteristic failure smells, each with a one-line fix:

- **The coach answers before booting.** If a fresh conversation dives straight into an answer without reading your profile and plan, say "boot up first" — the boot sequence in the instructions runs, and the answer that follows is grounded in your files instead of thin air.
- **The date is wrong.** If the coach names a weekday that doesn't match your calendar, correct it plainly ("today is Thursday the 9th"). The coach must restate the corrected date, rebuild its weekday↔date table from it, and redo any date math it already did — weekday arithmetic is the single most common failure mode this system was built to catch, and that's no less true in a browser.
- **Two copies of one file.** If a save-back added a document instead of replacing it, project knowledge now holds two `athlete/log.json`s and the coach may read the stale one. Delete the older copy, then ask the coach to re-read and confirm which version it sees ("what's my last logged run?"). When in doubt, the newest save you made is the truth.

And a habit that prevents most drift outright: work from the claude.ai app on your phone if that's where mornings happen. "Good morning" from the trailhead runs the same check-in as a laptop would — the Project, its knowledge, and the connector all travel with your account.

## Your first week, browser edition

Identical to the terminal version, plus the save habit:

- **Day 1:** say "set me up." Onboarding runs; at the end, save `athlete/profile.md` (and anything else the coach rendered) back to project knowledge.
- **Every morning:** say "good morning." Most days the today card changes nothing — nothing to save. If you report a weigh-in or yesterday's run in the same breath, save what the coach renders.
- **After a run:** "sync my Strava," or just say what you did. Save the updated `athlete/log.json` back.
- **If you track food:** tell the coach what you ate (photos work), and save the day's `athlete/food-log/` document once, at day's end.
- **Monday:** "how was my week?" Save the review as a new `athlete/reviews/` document, plus `athlete/log.json` if it changed.

One more browser-specific rhythm: start a fresh conversation every few days rather than growing one forever. Each new chat boots clean from project knowledge — that's the whole design. A conversation is a session; the Project is the coach.
