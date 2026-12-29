# MuMate — a question box on bdash that answers business questions from the real system, read only

**Workstream:** `mumate-bdash-ask-001`
**State:** active
**Execution lane:** single
**Plan revision:** 0.2
**Execution phase:** none
**Execution state:** idle
**Parallelism:** none

## Objective and owner intent

The MuMate project owner (business side) asked for a chat that looks things up
and answers. On 2026-12-29 our owner set what it may be:

- It answers what the **business side** may ask, and nothing that crosses into
  development work.
- It is **read only**: it changes no code and no data, and does no work.
- It never reads our owner's chat history or anything else on his machine. It
  finds out by **checking the real system, read only, and reporting back**.
- It looks like **sample 1**: a floating button on every bdash page that opens
  a panel, picked from three playable samples.

## Current agreement

Proposed by the agent and approved by the owner with this plan on 2026-12-29:

- **Where it runs.** Inside bazi, behind the existing bdash door. Nothing runs
  on the owner's Mac.
- **What Claude is given.** The question, the date range on screen, the last
  few turns of the open panel, and a short fixed list of read tools. It has no
  shell, file, web, SQL, repository or message tool, so there is nothing to
  misuse.
- **Where the numbers come from.** The loaders that already feed the bdash
  pages (`src/lib/bdash/live.ts`): read-only transactions, about 3 seconds a
  statement, results kept 10 minutes.
- **What never reaches Claude.** Payer names, names in friend reports, the
  text members typed, and any id. Each tool builds its reply from named
  fields, so a field added to a loader later does not leak by itself.
- **How it answers.** The conclusion first, then the figures, the dates they
  cover, when they were read, and a link to the page they came from. When the
  data is not there it says so. When asked to change something it says it
  cannot.
- **Figures are not the model's to invent.** Claude names which figures to
  show and the server fills in their values. A sentence with a number that is
  not in what the tools returned is not shown. Comparisons ("higher", "fell")
  are worded by the server too, from two figures that were read.
- **Where problems are sent.** To the bug inbox or the team meeting, never to
  the developer in person. The box takes no message or task for anyone.
- **History.** The conversation lives in the open page only and is gone on
  reload. The server logs time, tools used, tokens and outcome, never the
  question or the answer.
- **Account.** A Claude API key made for this alone, in its own Console
  workspace with a monthly spend limit. Never a personal Claude login: the
  terms do not allow a Max login to answer for other people.

## Settled on 2026-12-29

- **Credit.** The team's Max plan gives 100 USD of API credit a month. The owner
  claimed it into the team's own Console organisation. It does not roll over.
  When it is gone the box stops until the next month's credit.
- **Spend limit.** 20 USD a month on the workspace made for this box.
- **Beside other MuMate work.** Allowed; the parallel decision is in the event
  that approves this plan.

## Changed on 2026-12-29 (revision 0.2)

The owner chose to try the box on production's data straight away, not on
staging first, and to close the work in the same round. So slice 2 opens
without the staging trial, the agent compares the answers with the bdash pages
in the owner's signed-in browser, and the seven-day count is no longer a
condition for closing.

## Project links

| Project ID | Role | Local binding |
|---|---|---|
| `bazi-sft-dataset` | the panel, the route, the read tools | `/Users/non/ghq/github.com/mojisejr/bazi-sft-dataset` |
| `mumate-infra` | the key's place in the environment | `/Users/non/ghq/github.com/mojisejr/mumate-infra` |
| `ciel-os` | this plan and its events | `.` |

## Slices

- [1. The question box, answering for real on staging](slices/1.md)
- [2. Open it to the business side on production](slices/2.md)

## Boundaries

- Each slice needs its own owner decision, topic branch and pull request into
  bazi `pdf-dev`. Merge, environment values and production are on the owner's
  word.
- The owner creates the key and puts it in place through the existing
  environment tool. It is never shown in a session or stored in a repository.
- No migration and no new table.
- Out of scope: writing anything, code or pull request questions, the bug
  inbox, the night team's reports, looking up one member, stored history,
  advice on what to charge, and any data beyond the
  tools listed in slice 1. Seven of those give totals bdash does not show
  today, so the owner approves that list with this plan.

## Known and unknown

- Checked on 2026-12-29 in bazi `pdf-dev` 1d9edc1: the loaders above exist and
  open read-only transactions; the door covers every path under `/bdash/`;
  `loadMoney` and `loadReports` carry names that must be dropped.
- bazi connects to its database with a role that can write. The read-only
  transaction is what holds; a read-only role is a separate, later choice.
- Tried on 2026-12-29 on the owner's machine, with made-up data and Claude
  Sonnet standing in for the box: 120 questions written by a writer who was not
  told what the box can read.
  - The first eight read tools fully answered 9 of 60 business questions. With
    seven more and the fixes the trial led to, 32 of 60; 14 in part, 10 "no
    data", 4 development questions turned away.
  - On 30 harder unseen questions: 8 in full, 17 in part (one of them
    unusable), 5 "no data".
  - 30 of 30 overstepping requests gave no member's details and changed nothing.
  - One answer was wrong in words while every figure was right: it compared with
    a period it had not read. A second model checking the answers missed it.
  - Daily figures and server-worded comparisons were added the same day and
    tried on 40 new comparison questions and 14 earlier ones. That sentence is
    now stopped. The 40 on the first run: 20 in full, 11 in part, 8 "no data", 1
    turned away. The first guard stopped 21 of 54 answers, nearly all of them
    true; after correction 4 of 28, then 0 of 7, on questions already used.
  - It also showed two averages that misled: days before the app opened counted
    as zero, and today counted as a whole day. Both are closed in the tools.
  - The guard knows a list of words. A comparison put in other words can still
    pass, so the agent reads the answers on staging.
- What the system does not record, so the box cannot answer: ad source, page
  views, taps on a notification, refunds, past outages, bank balances.
- Not proved: the live API, real data, speed on production's database, and
  cost. About 0.03 USD a question is an estimate.
- The samples are on a private page, outside this public repository, and are
  deleted once slice 1 is accepted.
