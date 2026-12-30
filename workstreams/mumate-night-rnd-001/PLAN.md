# MuMate — a nightly, unattended R&D round that plays the app on staging, reviews code, leaves a morning report, ships small safe changes by itself and leaves the rest as draft pull requests

**Workstream:** `mumate-night-rnd-001`
**State:** active
**Execution lane:** single
**Plan revision:** 0.11
**Execution phase:** none
**Execution state:** idle
**Parallelism:** none

## Objective and owner intent

**The two aims (owner, 2026-12-25, revision 0.7).** The night's work exists
to find chances to earn more and chances to make the application better.
Playing the app, reviewing code and trying changes are ways to those two
aims, not aims themselves. A topic that serves neither is not worked.

The owner (2026-12-24) wants an R&D team that works while he is away: every
night after midnight a session wakes by itself, plays the MuMate app in
different ways on staging with his own account, reviews code, traces bugs,
tries UX/UI changes, and leaves a report he reads in the morning. Anything
that works and is worth his look arrives as a pull request that nobody merges
before he has checked it. Each night keeps a record, keeps what can be reused,
and plans the next night, so the app gets better a little every day.

Agreed on 2026-12-24:

- Small every night, never big. The machine is small (8 GB) and there is time
  every day; unfinished work is carried to the next night.
- Few items a night. An item that has not passed within 10 turns is stopped,
  written down with what was tried, and carried over. Token use is a hard
  constraint: the owner needs his limits during the day.
- The account is the owner's own. The LINE sign-in already held by the app's
  browser on staging is his and is used as it is.
- Pushing with `--no-verify` is allowed for this work. Merging was not until
  revision 0.10, which opens it for small work only.
- Where reports live is the agent's call, as long as everything can be read
  back in full and the work can continue from it.
- The pilot ran one hour a night until 2026-12-28, and up to three hours since.
- Production is never touched (until revision 0.10, for small work only).

Added on 2026-12-25 (revision 0.2), after the first night was read:

- The owner and his team get one place to report a bug they meet: a note, the
  page it happened on, and up to five pictures. The nightly round takes its
  work from that inbox before any free play, fixes what it can, and opens one
  draft pull request per bug. The owner checks in the morning and says which
  to merge and deploy.
- The inbox is a dev back room. It lives on the staging machine only, at
  `bugs.staging.mumate.co`, and never on production.
- This work may run beside the other active MuMate workstreams that touch
  `mootech-fe` and `bazi-sft-dataset` (owner, 2026-12-25).

Changed the same day (revision 0.3), after the first report was filed:

- Reported bugs get a round of their own in the afternoon, 15:00 to 20:00,
  apart from the night's free experimenting. The night no longer takes work
  from the inbox.
- The round works one report at a time, the most important open one first.
  Finished: update the status and open the pull request. Hard, unfinished, or
  waiting on a decision: write where it stands, stop, and go on to the next
  most important.
- A round need not finish a report. It must always be possible to continue
  from where the last round stopped.
- The owner reads the afternoon's and the night's results together the next
  morning.

Changed the same evening (revision 0.4), before the second night:

- One topic a night, worked as far as it goes. Many small things in one night
  left work half done and the owner with several decisions each morning.
- The agent picks the topic itself. It may be playing one part of the app,
  fixing a bug the night finds, making one feature better, thinking a change
  through and showing it as a private page for the owner to look at, or
  reading the numbers and proposing a way to earn more.
- An unfinished topic comes before a new one. What a night meets beside its
  topic is written down in one line and left alone.
- The owner reads one thing in the morning and decides one thing.

Opened the same evening (revision 0.5):

- A night about the numbers may read production's database, read only,
  through the one query tool that exists for it. Counts and totals only; no
  member's content and no member id leaves the machine. Everything else about
  production stays closed to the night.

Measured and changed the same evening (revision 0.6):

- The first night took four minutes and 23 model calls, and read about 3.5
  million tokens: each call re-reads the whole context, which starts near
  94,000 tokens. What a run costs is its calls times its context, not its
  hour. A run is steered by that: few full calls, no whole files, and a
  warning line on context size after which it writes up and carries over.
- A run carries its own rules in its prompt and reads the plan only in doubt.
- The owner answers a run's report in his main session, not in the run's own
  session, whose context is already large.

Aimed the same evening (revision 0.7):

- Every night says which of the two aims its topic serves, what it expects to
  gain, and how that would be seen afterwards.
- The first night under this rule draws a map of chances from the real
  numbers. Later nights take their topics from that map, one at a time, and
  about once a week a night goes back to see whether what was shipped moved
  the numbers.

Server care added the next morning (owner, 2026-12-26, revision 0.8), as
preventive maintenance that looks and plans but does not act:

- Every night's start runs one read-only check of the staging and production
  machines. A quiet check is one line; a fact past its line opens the
  morning report.
- The night after Sunday is the server night: its one topic is the two
  machines. It leaves a list ordered by importance and urgency, with a
  recommendation and a ready plan for each item, and changes nothing. The
  owner decides in the morning and the work is done attended, in the daytime.
- For this the night may look at the production machine, read only.

A longer night (owner, 2026-12-28, revision 0.9). Four nights had each ended
within six minutes: what stopped them was the context warning line, not the
clock. The owner widened the night to three hours and allowed more tokens,
with two limits in his words: never so much that the account hits its limit,
about two to five percent of the weekly limit a night at most, and the work
must have quality and be worth the tokens.

- Still one topic a night. The time is for depth and for finishing properly.
- The night steers by the account's weekly percent, which it can read.
- Heavy pieces go through one helper at a time so the main session stays small.
- Each report says what the tokens bought.

Small work ships by itself (owner, 2026-12-29, revision 0.10), after one night
in which it was allowed and went well:

- Every night may merge and release a small change to production without
  waiting for the owner, whether he asked for it or the night thought of it.
- Never when it touches money or the database. What counts as small, what
  always waits, and how a release is made are in slice 1.
- Everything else is as before: one topic a night, and a draft pull request
  that waits for the owner.

Two standing jobs added (owner, 2026-12-30, revision 0.11), both allowed to
reach production when nothing in them needs his decision:

- The afternoon round first looks for new work from the teammate, checks it,
  finishes what is small and missing, merges it and releases it. Then it works
  the bug inbox as before. The rules are in slice 3.
- The night first reads the errors production had that day, finds what caused
  them, and fixes and releases what it can. Then it works its one topic. The
  rules are in slice 1.

## Project links

| Project ID | Role | Local binding |
|---|---|---|
| `mootech-fe` | the member app (front of house) | `/Users/non/ghq/github.com/mojisejr/mootech-fe` |
| `bazi-sft-dataset` | the engine, `/ops` backstage and `/bdash` | `/Users/non/ghq/github.com/mojisejr/bazi-sft-dataset` |
| `mumate-infra` | how staging is laid out; holds the bug inbox service (slice 3) | `/Users/non/ghq/github.com/mojisejr/mumate-infra` |
| `ciel-os` | this plan and its events | `.` |

## Where each thing lives

- This plan and its slices: the standing rules of a night. Changed only on an
  owner decision.
- `.assets/mumate-night-rnd/` in the HQ checkout (ignored by Git, this machine
  only, not backed up): `reports/YYYY-MM-DD.md` one per night, `backlog.md`
  the carried list, `next.md` the plan for the next night, `kit/` scripts and
  notes that can be run again. Security findings and screenshots stay here and
  never enter a public repository or a pull request.
- Child repositories: one draft pull request per change worth the owner's look.
- Bug reports and their pictures: on the staging machine's disk, inside the
  inbox service. Pictures are deleted when a report is closed; what was wrong
  and how it was fixed is kept.
- HQ events: one closeout when the owner reviews a stretch of nights, not one
  per night.
- The timers that wake the night session and the afternoon bug round belong
  to the host machine, not to CIEL.

## Slices

- [1. Pilot: one topic a night, up to three hours](slices/1.md)
- [3. Bug inbox on staging](slices/3.md)
- [2. Standing nightly round](slices/2.md)

## Boundaries

- A night changes production in one way only: the release of a small change or
  an error's fix under slice 1. The afternoon round changes it in one way
  only: the release of the teammate's checked work under slice 3. No data write, migration, env change,
  switch or restart. The production reads a night may make are that release's
  own checks, the read-only query of slice 1's
  numbers topic, the read-only server check of slice 1's server watch and the
  masked error summary of slice 1's error check.
- Staging is played as it runs. No deploy of trial code to staging, no change
  to its env files, compose files or Caddy, and nothing under
  `~/planner-worker` on the staging machine: that builder serves production's
  Planner queue.
- No payment is pressed and no message is sent to a real person.
- No merge of any pull request this work opens, except a night's small change
  under slice 1. The afternoon round merges the teammate's pull requests under
  slice 3, never its own bug fixes.
- No new service, machine or paid tool, with one exception: the bug inbox of
  slice 3, built and deployed in the daytime on the owner's word. A night
  round never deploys or changes it; the afternoon bug round only uses the
  inbox's own commands to read reports and to write their status and notes.
- Each slice needs its own owner decision.
