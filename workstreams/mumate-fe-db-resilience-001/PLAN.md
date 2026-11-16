# MuMate FE — recover stalled database connections safely

**Workstream:** `mumate-fe-db-resilience-001`
**State:** active
**Execution lane:** fe-db-resilience
**Plan revision:** 0.2
**Execution phase:** 2
**Execution state:** executing
**Parallelism:** proposed

## Goal and owner agreement

On 2026-11-16 the owner authorized opening this workstream, implementing the researched FE resilience repair, and proving it on staging before production. Money, QI and customer data safety are acceptance gates, not inferred from a green health check. The initial staging-only boundary was superseded by the owner's later direction to release the FE bugfix first, after the QI defect and four existing architecture-gate failures were disclosed. Slice 2 releases only FE; Bazi/schema remediation remains deferred and is not presented as fixed.

Existing FE sessions stalled while a fresh postgres-js client in the same container returned SELECT 1 in 242 ms. Bazi already has a stall guard and recorded twelve read retries around this incident. The initiating driver/network/pooler cause remains unknown. This work bounds and contains the failure without claiming that its origin is fixed.

## Project links

| Project ID | Role |
|---|---|
| `mootech-fe` | Guarded SQL facade, tests and staging image |
| `mumate-infra` | Existing staging release tools; no production change |
| `ciel-os` | Plan, decision and closeout |

## Boundaries

Use the existing postgres 3.4.9 first; no major upgrade or pool-size increase without a demonstrated need. Never replay writes or transactions automatically after an ambiguous outcome. Retry only explicitly audited safe reads. A timed-out transaction callback must not dispatch subsequent writes or escape onto a new pool. Log bounded metadata, never SQL parameters or personal data.

Agents may work in parallel on disjoint implementation, proof and review paths in this workstream. Other open MuMate lanes are not authorized for execution here; preserve their files and do not modify bazi-sft-dataset. The FE work uses an isolated topic worktree. Root alone manages staging and integrations.

Staging proof uses disposable synthetic-only databases/containers. The ordinary staging database contains restored customer records and staging Beam credentials can be live: never use those records or invoke external payment/message providers in fault tests. Record staging hold, baseline image and restoration. No real destructive command in tests, fixtures or examples; clean only individually named disposable resources created by this proof.

## Release agreement (revision 0.2)

Owner statement: "คุน release ตัวแก้บัคขึ้นไปก่อน". Proceed through a reviewed draft PR and merge, environment-specific image builds, shared staging proof, then a named production release preserving the current Bazi SHA. Preserve rollback to the pre-release FE SHA. The existing four architecture violations are an explicitly disclosed baseline exception for this emergency release, not passing checks; run all other applicable publication checks. No new lint/test/build/secret/workflow error is waived. The agent interprets the direct release instruction after disclosure as authorization to publish this narrowly scoped fix without unrelated UI or Bazi changes.

## Prior evidence

- 20260925T110012 driver-default correction; connect_timeout/max_lifetime already exist and do not bound queued queries.
- 20260925T234801 nested-acquire fix; 20260928T060940 pool-five and transaction audit.
- 20261010T060929 Bazi guard proof and its unresolved duplicate-write retry risk.
- memory/events/2026/11/16/20261116T114516_mumate_fe_incident_recovery.yaml.

## Slices

- [1. Implement and prove on isolated staging](slices/1.md)
- [2. Release the FE mitigation first](slices/2.md)
