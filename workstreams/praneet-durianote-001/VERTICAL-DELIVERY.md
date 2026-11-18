# Vertical delivery · revision0.39

## Agreement

Whole-app design follows CONTEXT-FEED.md and DESIGN.md: private feed, context-first composer, own-word titles, same-subject continuity without mandatory crop setup. Deliver one useful end-to-end path at a time. Owner mobile feedback is a delivery gate, not replaced by tests or build success. Complete fixes in the same slice; do not begin the next until accepted. Slice18 is authorized now. Future slices state intent only. Existing16/16U deliveries remain history; remaining UI work is redistributed here, not claimed complete.17/export and4/reminders remain later separately scoped work; mandatory close-crop UI in old17 is superseded by21.

## Whole-app sequence

| Slice | User-visible outcome | What the owner tries |
|---|---|---|
|18|Home per-plot latest work from all records, new feed visual, record/detail/edit round trip|Record untracked watering yesterday; Home says1day; edit date; reopen; correct plot and elapsed|
|19|One full-page composer, semantic shortcuts and personal text, visible same/new/unsure context|Write own title; start new leaf without cycle; enter from existing subject with no repeated chooser|
|20|Text-first phase chapter + inner work timeline, expand/collapse and filters|Read pollination age without image, expand jobs, filter one/all phases and date range, return same state|
|21|Flower/pollination/fruit/harvest continuity with explicit unusual transition confirmation|Two concurrent subjects, multiple harvests, close one only; new leaf leaves old fruit/disease intact|
|22|Consistent History/settings/detail/navigation and exceptional states across app|Search/calendar to subject, edit/back preserves filters, keyboard/200%text/long and empty collections|

Each slice includes only needed data behavior, UI, meaningful regression tests, dev release, observed browser flow and owner acceptance checklist. No horizontal 'database only' or 'CSS only' release as a completed feature. Reuse current save/outbox/photo/date/context primitives; change schema only where required and explicitly scoped. Preserve all owner records. Test with isolated demo, never seed/clear real journal.

## Text-first timeline direction added by owner

A phase chapter has own name, actual anchor date, elapsed today, latest summary, optional image and expand control. No-image chapters remain complete: strong title and number, no empty photo hole. Expanded inner timeline shows real dates, works and explicit interval from anchor. Filter all/one phase, work type and date range; preserve anchor date outside filtered window. Latest summary does not infer a whole-garden stage. A highlight is visual emphasis not a semantic transition. Use existing pin where adequate; avoid arbitrary rich-text styling.

Forward ordering is default only within selected subject. Explicitly moving same subject backward prompts confirmation and preserves old events. New parallel leaves, retrospective entries and observations within a fruit subject do not silently move its current phase or trigger repetitive warnings. Prompt offers new subject / observation here / choose another when genuinely ambiguous. Exact phase persistence/model mapping belongs to19–21, not18.

## Common done/owner gate

Agent reports: deployed URL+revision, what works, what remains, checks actually performed, exact mobile scenario. A deployed slice is 'ready to try', not owner-accepted. Record acceptance only from owner's actual result. No new slice automatically started in the same closeout. Known photo/offline/retention/security/migration/rollback limitations remain; UI age is evidence from recorded dates, not agronomic instruction. Paid value and yield improvement unproven.
