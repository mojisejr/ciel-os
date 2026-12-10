# Timeline-first journal · revision 0.43

## Vertical presentation restored · revision0.42

Owner rejects0.41 graph after trying it. Restore the vertical two-layer timeline: phases as outer chapters and dated events/work inside; current phase expanded, older phases collapsed. No canvas, camera, zoom/pan, diagram editor or alternate graph mode. Detailed spray/previous-current comparison remains as specified in GRAPH-SPRAY.md. Home, explicit phase editor, original-record pins/reminders and ordinary recording semantics stay unchanged.

Motion supports reading: expand/collapse200–240ms; reveal content with a small<=6px movement/opacity; preserve the clicked chapter's viewport position. On collapse, return focus to its header. Detail enter180ms/exit140ms with focus return; edit/save returns to the affected node and briefly highlights it once, without pulsing. A pin/reminder expands its containing chapter, scrolls the original node into view once and restores previous filters when requested. No autoplay, bounce or constant movement. Reduced-motion performs the same state changes immediately. One page scroll owner; no fixed-height inner list. Test long chapters, image loading, rapid toggles,200%text and Android keyboard/back. Timing targets do not certify smoothness until rendered/device checks.

## Owner decision and boundary

The garden timeline is the core product: see past work, understand the recorded present, decide the next step. Home answers last performed spray/water/fertilizer and the explicitly recorded current main garden phase. Pins and reminders return to original timeline nodes, not containers with another timeline. Revision0.43 authorizes implementation and dev deployment in slices19–22 using the accepted vertical prototype. Keep each slice independently tested and deployable. Real reminder scheduling remains outside these slices.

Owner permits a fresh architecture and UI: remove unused/duplicated menus, forms, tracking-box interfaces and implementation when replaced. Do not maintain obsolete interfaces or compatibility wrappers merely to preserve earlier effort. This overrides earlier reuse-first and legacy-UI retention constraints. Real-data migration/deletion is a separate implementation decision with an explicit affected-data inventory; retain existing real records and their photos; new normal records use the explicit phase/relation model. No destructive data cutover is authorized. Prior code remains reconstructable in Git.

## One information model

Garden → dated phase chapters → dated work/observations. One original record; optional explicit relation to another record/cohort/tree. A pin points to an original record. A reminder points to an original record and owner-selected time/text. Tags classify/search; they do not imply pin, reminder, relationship or phase. Ordinary recording never requires any of these extras or a crop/round setup.

Stable phase keys and grower-facing names:

| Key | Name | Events within the phase, not mandatory steps |
|---|---|---|
| leaf | บำรุงต้น / ทำใบ | หลังตัด, ใบชุด 1/2/3…; each recorded leaf-set start can have its own age |
| preparation | เตรียมออกดอก | สะสมอาหาร, ทำสาร if actually done, กักโศก, อัดน้ำ |
| flower | ดูแลดอก | เห็นตาดอก, flower observations, ปัดดอก as a dated counting anchor |
| fruit | ดูแลผล | Explicit observation/confirmation of fruit, developments and care |
| harvest | เก็บเกี่ยว | Multiple cuts; optional kg per cut, no mandatory fruit count |

These are product navigation categories, not a prescribed agronomic schedule. Pollination does not prove fruit set. Chapter titles can add the owner's wording, but free text never silently changes the stable phase key. No phase shown when none recorded. Stage subtitle says ระยะที่จดไว้; one confirmed main-management phase does not assert all trees or cohorts have the same biology. Parallel cohort/tree context remains optional and explicit. Leaf age, phase age and last-work age are different clocks with labeled anchors.

## Home and navigation

Home: greeting/date/settings → compact quick-record actions and search → per-garden cards → ปักไว้ / นัดกลับมาดู. Each garden shows phase if recorded, actual anchor, e.g. เตรียมออกดอก · 7 วันแล้ว; three latest-performed metrics including date. No-action data reads ยังไม่ได้จด, never zero. Mixed-scope work shows its actual tree/plot scope.

Primary navigation: วันนี้ / ประวัติ / จดงาน. Garden cards are the entrance to that garden's timeline; remove competing cycle-centered garden door. History is cross-garden search/calendar, not a competing detail design. Settings owns catalog/garden management. Subpages replace the main navigation with one contextual toolbar. One visible Back only, outlined, returns origin state; browser Back equivalent.

## Garden timeline

Header: garden, current recorded phase and elapsed; main current chapter expanded, older chapters collapsed. Sequence oldest→latest, latest summary above, explicit ไปงานล่าสุด. Chapter header has phase/title/anchor/age and expand. Within it: own-word title first, date and elapsed, category secondary, one-line summary, optional real photo. No blank picture placeholders in real use. Spacing indicates sequence, never a proportional graph. Same-day order stable. Chronological co-location means งานในสวนช่วงนี้, never causality or a cohort link.

The latest end carries + จดในสวนนี้; phase change is a separate secondary action เปลี่ยนระยะสวน. Detail/photos are shared overlays; closing returns the exact node, scroll, expanded chapters and filters. Edit/save returns to updated node. Delete has confirmation, recoverable removal and explicit reminder cancellation; undo restores record but does not silently reschedule a cancelled reminder. If source is deleted/unavailable, pin/deep link shows a recover/return path, never another record.

Filters: one/all phases, type, keyword and inclusive from/to B.E. dates. Changing a filter never alters anchor or current phase. Opening a pin/reminder outside active filters temporarily reveals the exact node with a visible กลับตัวกรองเดิม action, rather than silently losing filters. Expand its chapter and focus/highlight briefly; no autoplay, no continuous pulse.

## Record and phase flows

One full-page form: inherited editable garden + actual day/month/B.E.year → chosen work/observation → own title → optional photos/notes/structured medicine/amount. Type-specific shortcuts preset this same form. A general record needs garden, date, type and known meaningful content; no compulsory box or relationship step. Current chapter is context visible to the user; backdated entries are grouped by actual performed date and confirmed chapter boundaries. Entries earlier than any phase remain ก่อนระยะที่จดไว้, not guessed. No historical chapter fabricated.

จดต่อจากบันทึกนี้ is available from a concrete node/detail and displays the original title/date/tree/cohort. User can remove the relation. It is not a compulsory abstract prompt in all forms. A newly linked work remains one normal record in the garden timeline. Generic type/date overlap never auto-links it as treatment.

Separate phase editor: current phase → selected phase → actual start date → preview explaining where the new chapter appears and which existing entries fall inside. Confirm before save. Backward/same-phase/new leaf while fruit ongoing asks whether correcting date, starting another chapter, or observing alongside current phase; no hard block or automatic crop reset. Future phase intentions do not change current recorded phase. Editing/deleting a boundary previews regrouping and does not orphan works. Same-day boundary ambiguity requires explicit chapter assignment or preserves existing assignment rather than guessing intra-day order. Initial phase may have an unknown start; show ไม่ระบุวัน and allow correction.

Saving today/retrospective performed work updates latest-performed recency by actual date, not insertion time. Future intent is explicitly นัดไว้ / ยังไม่ได้ทำ; never updates completed metrics. Confirm ทำแล้ว with actual date creates/converts the performed record without duplication. Prototype uses simulated appointments; durable planned-work behavior needs the slice acceptance below, no claim delivered yet.

## Pins and reminders

A record detail offers independent ปักไว้ and เตือนฉัน. No new tracking box, name setup or inner timeline. Home pin shows own title, garden, actual event date/elapsed. Unpin removes shortcut only. Reschedule/cancel does not delete record or affect pin. Tag does neither. Renaming a record updates shortcut label; ID stays stable.

Reminder form explicitly shows target title/garden, B.E.date, local time Asia/Bangkok and editable reminder text. On save show confirmation and an optional ลองเปิดจุดที่เตือน preview. Real notification tap restores garden+chapter+record after login, including cold start; open is not completion. User can record follow-up, reschedule or mark appointment done. Permission denied/offline/reminder delivery failure must not look scheduled-successfully on device. In-app appointments still visible. Permission requested only after intent. Sender, push support and physical Android delivery are Slice4, not prototype behavior.

## Visual and motion contract

Familiar private feed: neutral #f2f3ef, white #ffffff cards, forest text #143d34 and green #126750, pale sage #dee7c8. Real brand logo and Lucide in implementation. No social likes/comments/feed ranking. User titles left-aligned; phase and age dominate over task labels. Body17px, secondary14px, line-height1.6; max app column560px. Controls44px minimum/48preferred, no giant right-aligned picker strips. Buttons icon+visible label; destructive actions secondary in detail management.

Current chapter accent; older chapters full readable contrast, quieter structure. No excessive nested cards. Expansion220ms, overlay180/140ms, press100ms; preserve focused node and scroll, reduced-motion immediate. One scroll owner; footer measured clearance + safe-area; keyboard never hides last field/save. Prototype footer is in normal flow and does not prove physical keyboard behavior.

## Acceptance scenarios · T01–T14

- T01 New garden/no phase: record water yesterday without box/round; Home says1day, phase absent.
- T02 Main phase preparation since11Nov at18Nov:7days; historical water leaves this unchanged. Leaf-set18days labels its own anchor.
- T03 Home→garden→spray detail/photo→close: same node, chapter, filter and scroll.
- T04 + at latest→record own title→save: added node visible; no duplicate; correct Home recency.
- T05 Phase confirm/cancel/backdate/same-day ambiguity: preview correct; cancel no write; no hidden automatic change.
- T06 Pin ordinary entry; open Home shortcut expands correct chapter/focus; unpin leaves entry intact.
- T07 Set reminder without pin; edit/cancel independent; simulated open lands exact node. Real delivery separately4.
- T08 Filter excludes pin target: reveal target temporarily and restore original filters on request.
- T09 Record future intent: no last-performed update; mark done actual date exactly once.
- T10 Concurrent cohorts/tree disease: links explicit, no date/keyword/phase inference, photo comparison retains originals.
- T11 Edit/delete/recover original: projections update consistently, deleted reminder targets handled honestly.
- T12 Long Thai/no photo/100gardens/many entries,320–1024px,200%text,keyboard,reduced-motion and empty/error/offline.
- T13 Pollination anchor stays through fruit; several harvests don't auto-close; new leaf doesn't discard fruit records.
- T14 From History/calendar search→same detail→garden node→Back returns exact day/query/filters.

## Research and known boundaries

Phase vocabulary is a product simplification of owner workflow, consistent with DOA durian production manual sections on postharvest/leaf preparation, flowering and fruit development, not an official required five-stage taxonomy. Source reviewed18Nov2026: https://www.doa.go.th/hort/wp-content/uploads/2024/12/KM-การจัดการทุเรียนเพื่อการส่งออกตลอดห่วง.pdf . UI constraints retain W3C reflow/focus/target and Android accessibility sources in DESIGN.md. No new agronomy claims or prescriptions.

Outstanding: previous18 Android/text/keyboard acceptance not formally closed;16/16U delivery not globally closed. Photo outbox/recovery/retention/security and migration/rollback validation remain. Real reminders, OCR, export, billing and evidence of paid value/yield improvement are not delivered. New design is allowed to replace old UI/code; exact data cutover must be reviewed before migration.

## Photo boundary · revision0.43

Offer new photos only for useful observations, symptoms and development, not every routine work form. New uploads and thumbnails must be encoded as WebP before saving, with bounded dimensions and useful visual clarity. On failure, retain the local source/draft for retry. Older attachments remain readable; removed photos stay recoverable without automatic purge. Physical camera quality requires Android acceptance.
