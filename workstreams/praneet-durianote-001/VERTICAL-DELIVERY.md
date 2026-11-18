# Vertical delivery · revision0.43

## Agreement

TIMELINE-FIRST.md (vertical timeline/motion), GRAPH-SPRAY.md (detailed spray only) and product DESIGN.md are the current product contract. Each slice is an end-to-end owner-testable flow. Owner now authorizes implementation and dev deployments19–22 sequentially, with a tested release checkpoint per slice and no overnight feedback wait. Previous18 delivery still needs explicit acceptance closure. Do not force replacement UI into obsolete tracking-box architecture; owner allows removal/replacement of unused code and menus. Data cutover/deletion is separately reviewed, not implied by UI replacement.

## Whole-app sequence

| Slice | User-visible outcome | What owner tries |
|---|---|---|
|18|Existing Home all-record recency and record/detail/edit round trip|Close remaining mobile feedback; no new features implicitly accepted|
|19|Home current recorded phase → garden timeline → ordinary full-page recording → saved node; explicit phase editor|Unknown phase; preparation11Nov; retrospective work; confirm/cancel phase; own title, no boxes|
|20|Find/focus the past: vertical phase chapters, restrained expand/collapse motion, filters, pins, shared detail/photo/edit/delete return|Pin node, Home→exact node, filtered target reveal/restore, recover deleted entry, same scroll|
|21|Continuity where needed without setup burden|Explicit node links, parallel leaves/cohorts/tree disease, pollination anchor, multiple cuts and optional kg|
|22|Whole-app consistency after new flow|History/calendar/settings/catalog; one Back; remove replaced menus/forms; long/empty/error/keyboard/text|
|17|Optional long-range history/export|Separately refine scope; no mandatory close-crop prerequisite|
|4|Owner appointments and real notification→original node|Persist/reschedule/cancel, future vs done, permission denied, closed-app Android push exact destination|

Each slice includes only necessary data behavior, UI, tests, dev release, browser evidence and owner mobile checklist. No silent schema rewrite. Cross-cutting design is specified now, delivered by user journey. Reminder UI shown in prototype is simulation only; there is no fake production scheduling action before Slice4 persistence/delivery exists.

## Common acceptance gate

G03–G06 spray comparison checks in GRAPH-SPRAY.md plus T01–T14 in TIMELINE-FIRST.md override conflicting older K/J/S flows. Owner can review every released slice; the latest decision permits continuing19–22 without waiting. Stop affected work for unresolved owner decisions. Report actual tests/device gaps and immutable release. Preserve date truth, photo recovery and permission boundaries; no evidence of paid value or yield improvement yet.
