# MuMate — a nightly, unattended R&D round that plays the app on staging, reviews code, and leaves a morning report with draft pull requests

**Workstream:** `mumate-night-rnd-001`
**State:** active
**Execution lane:** single
**Plan revision:** 0.1
**Execution phase:** none
**Execution state:** idle
**Parallelism:** none

## Objective and owner intent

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
- Pushing with `--no-verify` is allowed for this work. Merging is not: every
  pull request waits for the owner.
- Where reports live is the agent's call, as long as everything can be read
  back in full and the work can continue from it.
- The pilot runs one hour a night.
- Production is never touched.

## Project links

| Project ID | Role | Local binding |
|---|---|---|
| `mootech-fe` | the member app (front of house) | `/Users/non/ghq/github.com/mojisejr/mootech-fe` |
| `bazi-sft-dataset` | the engine, `/ops` backstage and `/bdash` | `/Users/non/ghq/github.com/mojisejr/bazi-sft-dataset` |
| `mumate-infra` | read only: how staging is laid out | `/Users/non/ghq/github.com/mojisejr/mumate-infra` |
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
- HQ events: one closeout when the owner reviews a stretch of nights, not one
  per night.
- The timer that wakes the session belongs to the host machine, not to CIEL.

## Slices

- [1. Pilot: one hour a night](slices/1.md)
- [2. Standing nightly round](slices/2.md)

## Boundaries

- No production read, write, deploy, promote or env change, on any night.
- Staging is played as it runs. No deploy of trial code to staging, no change
  to its env files, compose files or Caddy, and nothing under
  `~/planner-worker` on the staging machine: that builder serves production's
  Planner queue.
- No payment is pressed and no message is sent to a real person.
- No merge, by any route, of any pull request this work opens.
- No new service, machine or paid tool.
- Each slice needs its own owner decision.
