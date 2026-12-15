# MuMate FE — recover stalled database connections safely

**Workstream:** `mumate-fe-db-resilience-001`
**State:** paused
**Execution lane:** fe-db-resilience
**Plan revision:** 0.5
**Execution phase:** 3
**Execution state:** idle
**Parallelism:** proposed


## Revision 0.5: paused (owner, 2026-12-15)

The owner: "อนุมัติ 1 - 3"

Paused so mumate-home-v3-001 runs alone on mootech-fe and bazi-sft-dataset (point 3 of the owner's approval). The slice 7 closeout that classifies the production stall lines was due from 2026-11-18 and was never written; resuming starts there. Nothing here is withdrawn; an owner decision reopens it.

## Goal and owner agreement

On 2026-11-16 the owner authorized opening this workstream, implementing the researched FE resilience repair, and proving it on staging before production. Money, QI and customer data safety are acceptance gates, not inferred from a green health check. The initial staging-only boundary was superseded by the owner's later direction to release the FE bugfix first, after the QI defect and four existing architecture-gate failures were disclosed. The later explicit answer "ขยายแก้ QI ด้วย ก่อน production", reaffirmed by "ทำต่อเลยครับขออภัย", supersedes FE-first production release: repair and prove paid QI grant atomicity before any production deployment.

Existing FE sessions stalled while a fresh postgres-js client in the same container returned SELECT 1 in 242 ms. Bazi already has a stall guard and recorded twelve read retries around this incident. The initiating driver/network/pooler cause remains unknown. This work bounds and contains the failure without claiming that its origin is fixed.

## Project links

| Project ID | Role |
|---|---|
| `mootech-fe` | Guarded SQL facade, tests and staging image |
| `mumate-infra` | Existing staging and controlled production release tools |
| `bazi-sft-dataset` | Atomic idempotent paid QI grants and first-purchase bonus |
| `ciel-os` | Plan, decision and closeout |

## Boundaries

Use the existing postgres 3.4.9 first; no major upgrade or pool-size increase without a demonstrated need. Never replay writes or transactions automatically after an ambiguous outcome. Retry only explicitly audited safe reads. A timed-out transaction callback must not dispatch subsequent writes or escape onto a new pool. Log bounded metadata, never SQL parameters or personal data.

Agents may work in parallel on disjoint implementation, proof and review paths in this workstream. Other open MuMate lanes are not authorized for execution here; preserve their files and do not modify unrelated Bazi engine paths. The owner authorizes the QI paid-grant seam and any necessary additive invariant; no historical balance correction. The FE work uses an isolated topic worktree. Root alone manages staging and integrations.

Staging proof uses disposable synthetic-only databases/containers. The ordinary staging database contains restored customer records and staging Beam credentials can be live: never use those records or invoke external payment/message providers in fault tests. Record staging hold, baseline image and restoration. No real destructive command in tests, fixtures or examples; clean only individually named disposable resources created by this proof.

## Release agreement (revision 0.3)

Owner now requires QI repair before production. Keep FE production on its current SHA until the QI proof passes. Prepare a narrow Bazi patch based on the deployed revision, merging through pdf-dev while avoiding deployment of unrelated newer Bazi changes. Use environment-specific images and existing release gates. Stage synthetic fault/concurrency proofs and rehearse the writer drain/cutover before production. A necessary additive schema invariant is in scope; never repair existing customer balances implicitly. Preserve rollback to the pre-release FE SHA. The existing four architecture violations are an explicitly disclosed baseline exception for this emergency release, not passing checks; run all other applicable publication checks. No new lint/test/build/secret/workflow error is waived. The agent interprets the direct release instruction after disclosure as authorization to publish this narrowly scoped fix without unrelated UI changes. The subsequent QI expansion is separately authorized below.

## Repair agreement (revision 0.4, proposed)

On 2026-11-17 the owner asked for a repair plan after the root-cause investigation (memory/events/2026/11/17/20261117T072809_mumate_incident_root_cause_investigation.yaml) and said he would decide afterwards. Slices 5 to 8 are that proposal. None is authorized until an owner decision names it.

The investigation separates four things. The traffic was real visitors from one social post. The service worker turned each visitor into about 1,300 image requests. The outages came from the old FE losing its five database connections one at a time with no timeout, which the 22:50 release contained. What makes a single established connection stop answering is still not pinned. Separately, the referral code space is full and members are failing now.

Order: the live customer defect first (5), the request amplifier second (6), evidence for the unpinned cause third (7), and the repair of that cause last (8), because its scope depends on what slice 7 shows. Slices 5, 6 and 7 touch disjoint code and may be prepared in parallel; each is released on its own.

Every change is proven on staging before production and released by the normal workflow on the owner's word. The boundaries above still hold. A larger database or host is a spending decision and stays with the owner. No slice claims the stall cause is fixed before slice 7's evidence says what it is.

## Prior evidence

- 20260925T110012 driver-default correction; connect_timeout/max_lifetime already exist and do not bound queued queries.
- 20260925T234801 nested-acquire fix; 20260928T060940 pool-five and transaction audit.
- 20261010T060929 Bazi guard proof and its unresolved duplicate-write retry risk.
- memory/events/2026/11/16/20261116T114516_mumate_fe_incident_recovery.yaml.

## Slices

- [1. Implement and prove on isolated staging](slices/1.md)
- [2. Release the FE mitigation first](slices/2.md)

- [3. Repair and prove atomic paid QI grants](slices/3.md)
- [4. Release the proven FE and QI fixes](slices/4.md)

- [5. Widen the referral code space](slices/5.md)
- [6. Stop precaching the whole public folder](slices/6.md)
- [7. Record connection state at each stall](slices/7.md)
- [8. Repair the pinned cause and harden recovery](slices/8.md)
