# MuMate — a customer table on bdash and a notice for each new member

**Workstream:** `mumate-customer-table-001`
**State:** active
**Execution lane:** single
**Plan revision:** 0.2
**Execution phase:** none
**Execution state:** idle
**Parallelism:** none

## Objective and owner intent

The business team asked in the bug inbox (report 9) for a CRM: who signed up
today, with a notice; how much each customer uses the app; when a package ends;
which free users could become customers; who is about to leave or has left.

## Current agreement

The business team chose, and the owner passed on, on 2026-12-31:

- One table inside bdash, not a ready-made CRM: no customer data leaves our
  system for a CRM vendor.
- A Discord line at once for every new member, with the name.
- "Gone" is 30 days without use. Opening the app counts as use.
- The table shows the login used and where the member came from. We keep the
  source ourselves at sign-up from utm tags, not from Google Analytics.
- Everyone who can open bdash may see every member's name. Email, phone and
  member id stay out.
- The phone menu of bdash was crowded. The agent decides its design.

Added on 2026-12-31 (revision 0.2):

- The business team asked for the CRM use to be named in the consent. The
  policy says it, and every member is asked to accept it once.
- The source and the app opens are recorded only after a member has accepted
  that policy, and not for one who switched analytics off.
- A deleted account leaves the table, and its two records are purged with it.

## Project links

| Project ID | Role | Local binding |
|---|---|---|
| `bazi-sft-dataset` | the table and the bdash menu | `/Users/non/ghq/github.com/mojisejr/bazi-sft-dataset` |
| `mootech-fe` | the notice, the source and the app opens | `/Users/non/ghq/github.com/mojisejr/mootech-fe` |
| `ciel-os` | this plan and its events | `.` |

## Slices

- [1. The table, the phone menu and the new-member notice](slices/1.md)
- [2. Turn on the source and the app opens](slices/2.md)

## Boundaries

- The table is read only.
- Out of scope: notes on who was contacted, messages to members, and any
  ready-made CRM.
- The webhook address is put in place by the owner and never read by an agent.
