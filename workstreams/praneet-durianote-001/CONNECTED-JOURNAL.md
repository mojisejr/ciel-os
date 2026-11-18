> Current authority: revision0.38 [CONTEXT-FEED.md](CONTEXT-FEED.md). Context-first semantic actions, grower-owned names and no required cycle setup supersede conflicting earlier proposals. UI concepts await owner review.

> Current authority: TIMELINE-FIRST.md revision0.40 supersedes conflicting box, phase, linking, navigation and legacy-preservation rules here. This document retains prior design rationale only.

# Connected journal · revision0.37

18Nov2026 · owner-confirmed product direction, design/prototype review scope. This is intent and acceptance, not a progress log. Product contract: checkouts/praneet-durianote/DESIGN.md. No changes to production application/database/auth/deployment in this checkpoint.

## Confirmed shared understanding

Owners care for gardens and direct workers themselves; record only important work, often retrospectively. Before deciding, they need each plot's last recorded work/date/elapsed and multiple prior spray rounds including groups and reasons. To learn from their own actions, they revisit symptoms/development/photos over time and choose follow-up dates themselves. No medication choice, fixed agronomy plan, automatic stage advancement or yield/effectiveness guarantee.

The first useful record must create first useful answer. Headline events in grower language, category underneath. Use standard plot/date/type/identity in data without forcing users to understand internal boxes/cycles/cohorts. Connection is visible during capture via recognizable photo/date/own words, not the abstract instruction “จดต่อจากเรื่องเดิม”.

## Scope / proposed UI

- Today answers per-plot latest recorded spray/fertilizer/water, sourced from all entries; exact work date, honest unknown/scope. Plot search/favorites/load-more for scale, no autoplay.
- Proposed main nav Today/History/Record; plot details accessed from summaries, settings holds administration. This IA is offered for visual review, not deployed.
- One recording form: presets, actual date/B.E., plot, human text; optional image/note/recipe. No required setup of round, story, shelf or tag. Date/plot/type+meaningful known content can be saved even without recipe; explicitly revise/test former required-per-tank rule during implementation. Rich recipe entered voluntarily still validated.
- Linking known observation context: candidate image/date/position/title; explicit same/new/unsure; show connection interval before saving; ordinary watering doesn't need this step. Date-coincident garden work must be marked as such, not inferred relationship.
- Timeline: human milestones visually stronger, intervening work compact; oldest-first narrative, latest summary/jump; reverse chronological general History; one dataset and shared work details. Earlier long stretches expand/collapse with count/range, no time-distance implication from pixel spacing.
- Disease/leaf/flower evolution can be recorded as ordinary observed events. Large cycle/cohort/season management no longer primary v1 obligations; preserve existing data/advanced access. Cannot auto-identify concurrent cohorts from date alone.
- Medicine manual3fields + optional category; unknown allowed; snapshots stable; scan later with human confirmation/rescan, absent fields blank. Read-only prior-spray review exists before new product choice.
- Self-authored follow-up optional; in-app due list even without permission. Notification opens exact story, not Home. Opened != completed. Future actual server scheduler, subscription, deep links and device proof required.

## Research and design synthesis

Sources checked18Nov2026, not all published in2026. No universal “2026 design” standard asserted.

| Primary source | Finding | Product decision |
|---|---|---|
| https://www.w3.org/WAI/WCAG22/Understanding/reflow.html | Content must reflow rather than lose information at narrow/zoomed widths |320px and200% text matrix; wrap long Thai, no fixed card heights |
| https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum | Sticky content must not fully obscure focus | Measured footer/safe area/keyboard clearance; device check |
| https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html | AA minimum24px with exceptions; larger targets useful | Product44px minimum,48preferred; do not mislabel as AA48 |
| https://developer.android.com/design/ui/mobile/guides/foundations/accessibility | Scalable text, contrast, semantic labels, multiple cues |17px Thai body,14support, icon+text, meaningful labels |
| https://developer.apple.com/design/human-interface-guidelines/entering-data | Make accurate input economical | Defaults from known context, optional details, reuse prior data explicitly |
| https://www.w3.org/WAI/ARIA/apg/patterns/combobox/ | Editable search with manual selection and keyboard contract | No commit-on-blur or guessed pick; correct labels/state |
| https://www.nngroup.com/articles/recognition-and-recall/ | Recognition benefits from contextual cues | Candidate image+date+grower words, not taxonomy |
| https://www.nngroup.com/articles/progressive-disclosure/ | Prioritize common actions, expose advanced capability on demand | Keep main recording simple, preserve richer legacy details |
| https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/ | Installed Home Screen web app and user gesture requirements on supported iOS | Permission at explicit follow-up intent, no universal delivery guarantee |

Visual interpretation: warm editorial orchard journal, actual brand retained; fewer borders, no nested card frames, meaningful typographic hierarchy, compact supporting actions, opaque outdoor-friendly surfaces. No glass/bounce/autoplay as a substitute for clarity. Source principles constrain usability, not aesthetic taste. Material3 page returned JavaScript-only; not used as inspected evidence.

## Current code evidence / drift

At product42d3510, Home selector reads pinned active boxes rather than all plot work; isolated one-unlinked-record fixture yielded0Home items. Current spray validator requires items+quantities/tank basis; thus quick partial capture needs domain validation changes, not CSS hiding. Current group-string parser cannot reliably normalize mixed groups/bare numbers; display raw known facts before computed group-use claims. Existing medicine snapshots preserve old usage. History query projection does not include every group/symptom field. Demo is behind auth and authorized journal. Service worker caches shell; no full push pipeline. Current navigation in-memory state isn't a cold-start story link. Existing form/detail/date/photo/navigation/domain modules are reuse foundations, not obsolete work to discard.

## Prototype and component deliverables

Prototype must use fictional data frozen18Nov2569, no real DB or network writes. Main path: Home → record → two prior observation candidates → preview → saved timeline. Secondary sample: previous spray rounds; state sheet: buttons, field, empty, loading/error, local pending, long text. Photo slots clearly labeled illustrative placeholders. Main app footer behavior specified but inline prototype may use normal-flow footer; don't claim actual Android keyboard proof from it. Existing logo/Lucide/colors; actual rendered screenshots preferred to generated images that cannot expose layout defects.

Component contract lives in DESIGN.md: PlotSummary, EventComposer, ContextCandidate, ConnectionPreview, StoryMilestone, WorkInterlude, shared date/search/buttons/photos/status/detail/follow-up. Token source remains existing journal.css until implementation. Strict schema validates contract shape/files, not rendered compliance.

## Acceptance / next boundary

Review SCENARIOS J01–J12; core viewport and primary-interaction prototype checks. Owner should understand meaning without coaching and see how personal words map to standard fields. Prototype review is not16U completion. Implementation work must migrate shared primitives and all consumers, preserve old data, then pass production regression and real Android keyboard/text/back/photo plus notification-specific tests where included.

Pricing/payment and improved-yield claims remain unproven. First evidence is demo comprehension → one real record → return before next work → revisit outcome → eventual actual paid choice. Daily streak not a success criterion. No pricing or paywall change here.

Out of immediate version: label OCR, team dispatch, prescription engine, mandatory full-season/crop/cohort administration and large reports. Keep old work accessible, no silent deletion. Slice17 whole-round/export and Slice4 real reminder delivery require separately scoped implementation. Existing operational/photo/retention/security/migration/rollback unknowns remain.
