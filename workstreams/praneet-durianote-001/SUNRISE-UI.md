# Sunrise reference implementation · revision0.47

## Scope and acceptance

Match selected Home/timeline reference in real HTML: self-host a legible Noto Sans Thai variable font, bold meaningful headings, warm white surfaces with soft border/shadow, sparse peach invitations/orange focus, one garden card and a flat inner timeline. Preserve original logo and Lucide; do not reproduce generated fake logo or inaccurate plant imagery. Verify real screenshots at390px against the reference; also320px, enlarged text, long labels and empty states.

Home: wordmark + gear; full-width keyword search; prominent B.E.date; optional manually swiped portrait pin cards; filters; garden feed. Green/peach/sage pin tones are decorative, not urgency. Garden card has title, explicit phase, three care metrics with restrained category icons, relevant phase rows and compact peach +จด footer. No nested card for each metric, no automatic phase inference.

Timeline: current chapter first, older chapters below collapsed; latest work first inside each chapter. This is presentation ordering, not changed chronology/identity. Small phase summary includes change-phase action. Compact search/filter and latest route. One phase surface with a slim line and flat event rows; meaningful title dominates, date/elapsed secondary, latest/revealed node peach. No repeated event boxes. Existing private photos can show one bounded thumbnail only where a photo exists; no placeholder image or fictitious observation. Preserve original detail, edit, remove, pin and return paths. Footer: outlined Back, green Record, quiet Filters. No competing top Back.

## Color and type contract

Green #174F40 brand; primary action #126750; text #143D34; muted #526459; surface #FFFFFF; paper #F2F3EF. Orange #E78A4D decoration, peach #FFF0E3 interactive background paired with dark orange #8A3D12. Water icon #267684; fertilizer #87611E. Ordinary text at least16px target17; supporting labels at least14px. Headings24–28px; phase24px; pin title22px and age30px. Font400–800 self-hosted WOFF2, normal Thai tracking, line-height1.4–1.6. Color never sole information. Verify actual text pairs >=4.5:1 and essential icons >=3:1.

## Motion contract and frame sheet

No autoplay/bounce/perpetual pulse. Press0→100ms subtle color feedback, no moving labels. Page0ms opacity0/translateY4px →100ms readable →180ms settled. Chapter0ms existing measured state →120ms smooth height/intermediate opacity →240ms settled; header anchor does not jump, rapid reversal starts from current state, collapse returns focus to its header. Detail enter180/exit140ms. Reveal saved/pinned original node once; orange highlight700ms, no repeated pulse. Reduced-motion immediate states, visible static outline. Reuse native CSS/grid/WAAPI without new runtime. Verify computed timing and in-flight animations; final screenshot alone is not motion proof. Photos reserve aspect ratio, only visible chapter previews load, revoke local blob URLs and reject stale loads.

## Four staged garden scenarios

Add separate gardens สวนบ้าน (leaf work only, no stress/flower marker), สวนริมคลอง (flower before pollination), สวนเนิน (two explicit pollination dates/cohort names/colors), สวนท้ายไร่ (fruit, pollinated about100days ago, owner's target120days, not marked ready to harvest). About8–12 entries each; only important work/observations, not forced daily journal. Use own-language titles with simple water, fertilizer, observation and spray records. No prescriptions or claim that elapsed days prove maturity. Stable prefixed IDs and local manifest retain exactly what was added for later removal. No visible จำลอง tag; never overwrite owner's two existing gardens or17 entries.

Research basis: Department of Agricultural Extension Phang Nga production knowledge covers leaf sets, preparation, flower development, pollination and fruit observations. หางแย้ follows flowering/pollination, so do not reproduce the generated image's botanical error. Date intervals here are constructed for UI review, not a universal agronomy schedule. Drug choice/dose is not generated as advice; incomplete historical spray detail must remain honestly incomplete.
- https://www.doae.go.th/wp-content/uploads/2026/04/การผลิตทุเรียนคุณภาพ-พังงา_66.pdf
- https://tpqinet-api.tpqi.go.th/qualifications/unitinfo/32816
- https://m3.material.io/styles/color/the-color-system/
- https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- https://fonts.google.com/noto/specimen/Noto+Sans+Thai

## Proof and exclusions

Roundtrip records through existing guarded journal writer, inspect readback, original-record hashes/counts unchanged, no duplicate batch. Domain tests prove four phases/two cohorts/100-day anchor. Browser checks Home, all four gardens, chapter expand/collapse/reversal, search, detail/return, filters and contextual record. Build/design checks, immutable dev deployment, real screenshots. Physical Android remains separate. No actual push, OCR, billing, export, database migration or photo purge.

## Interval tool · revision0.48

Add a labeled วัดระยะห่าง tool to garden timeline. Enter selection mode, tap two dated original records in the same garden (including phase-start nodes and across chapters); display both titles/dates and absolute elapsed calendar days, not inclusive date counting. Same day is0days; selection order does not change answer. Unknown dates/deleted records cannot be measured. Selection is ephemeral, never changes entries, cleared on tool exit or entering another garden. Selected nodes carry a numbered marker and outline, not color alone. User can deselect or replace the second choice; show instructions and live result while scrolling. Exit returns normal detail tapping, preserves filters/chapter state/scroll. Keep controls reachable on mobile and reduced-motion behavior.

Replace ดูวันเริ่มระยะ with an original-record node tagged จุดเริ่มต้น and named เริ่ม + phase title at the oldest end of each phase track. Unknown start dates explicitly unknown. Remove inline จดในสวนนี้ and empty-phase duplicate record CTA; retain only contextual bottom Record action. While measuring use bottom เสร็จ instead of Record. Test date reversal, leap/month/year edges, same-day, unknown/deleted/cross-garden rejection and UI selection/exit/filter preservation. No changes to Home, stored phase identity or original data.

## Interval polish · revision0.49

Remove dashed phase-start divider. Selected nodes:16px padding,14px rounded corners,10px vertical gap, pale peach and restrained warm border; original track/dot retained. Result: compact white sticky surface with day count and เลือกใหม่; selected titles/dates are available through ดูบันทึกที่เลือก disclosure. No permanent large peach overlay. Only bottom Done exits. Preserve date math, records and Home.

## History adoption · revision0.50

Adopt the owner-reviewed real-code History preview through the normal menu. Use full-width search, compact list/calendar switch, hidden filters, Buddhist month/year and compact calendar with garden-grouped day results. Preserve shared details and return context; remember view preference; keep Home unchanged. Verify empty/day results, search, filters, mobile width and dev deployment. Keep the previous preview URL useful. No database changes or new date-range filtering.
