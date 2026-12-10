# Home camera monitor — upstairs work notifications

**Workstream:** `home-camera-monitor-001`
**State:** paused
**Execution lane:** single
**Plan revision:** 0.1
**Execution phase:** none
**Execution state:** idle
**Parallelism:** none

## Objective and owner agreement

The owner works upstairs on his Mac while the existing CCTV monitor is downstairs.
He wants to know promptly when a person, motorcycle, or car arrives, click a
notification, and see all cameras in a dashboard with an expandable camera view.
The first trial may run on his work Mac only while he works.

On 2026-11-27 the owner requested a prototype without opening a workstream.
He then explicitly requested opening this workstream now and deferring requirements
and further work until the next conversation, intended for 2026-11-28.
This revision authorizes preservation of context only, not further implementation.

## Project links

| Project ID | Role | Local binding |
|---|---|---|
| `ciel-os` | plan and evidence only | `.` |

The application is a separate machine-local experiment, not CIEL runtime code.
A product repository and project identity are undecided; do not create them yet.

## Constraints and non-goals

- Existing Dahua equipment stays operational; do not change recorder settings.
- No work resumes automatically because a date passes. Wait for the owner.
- No cloud deployment, purchases, external image uploads, or permanent background service.
- No face identification, license-plate recognition, or automated access control in the initial scope.
- Credentials and private camera footage never enter HQ records or Git.
- Real workload and notification reliability must be measured, not inferred from a small model.

## Slices

- [1. Align requirements and define the next proof](slices/1.md)
