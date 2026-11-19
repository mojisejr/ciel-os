# Garden feed cards · revision0.44

## Authority and boundary

Owner confirms an information-first feed: one card per garden, useful facts for its explicitly recorded phase visible immediately, access to all phases in its timeline, and unobtrusive contextual recording. This checkpoint authorizes this plan and a visual proposal only. It does not authorize app edits, deployment, new data migration or claims of mobile acceptance. DESIGN.md implementation contract will be reconciled with the selected rendered design before implementation.

## Information hierarchy

Compact brand/search/settings header and date, garden selector with keyword search, optional compact view tabs. Remove the oversized Home title/help/composer/three shortcuts and duplicate full-width garden-search block from the proposed first viewport. The first garden card should begin in the initial mobile viewport. Social-feed inspiration means readable hierarchy and restrained separators, not likes/comments or a chronological stream of every record.

One card per garden. Heading names the garden and links to its all-phase timeline. Show the explicitly recorded current phase and elapsed age when its start is known; omit the phase if none is recorded. Never infer a biological state for every tree from a recent generic task. Three compact data cells/rows show actual latest spray, fertilizer and watering dates/elapsed time and link to original details. Missing data says ยังไม่ได้จด in a small neutral treatment, not a large empty panel or zero days.

## Phase-specific section inside the same card

- Leaf: relevant recorded leaf sets and their distinct start/age anchors.
- Preparation: recorded stress/water-return/flower observations, with actual dates; no prescribed agronomic sequence.
- Flower/fruit: pollination cohorts with their own name/date/age, optional marker color/name, and owner-set harvest target only when present. Multiple cohorts must not create separate Home cards for the same garden.
- Harvest: individual cut dates and optional kg; no inferred season reset or required fruit count.

Default to at most two relevant subrows per garden, with ดูอีก N รุ่น/รายการ inline expansion and collapse. No nested scroll container, carousel autoplay or another timeline inside the Home card. Expanding must preserve reading position. Full history remains in the garden timeline. Do not silently omit ongoing overlapping cohorts solely because a main phase changed; retain a concise visible count/route to those still-active records. Exact grouping must use explicit stored identity, never title/color matching. Existing legacy/new pollination data needs an inventory before implementation; no claim that color identity already exists.

Marker color/name is optional identification, not phase meaning or the relation key. Pair color with readable text; rename/recolor preserves original IDs and linked work. Never require a color to record pollination. Preview uses illustrative colors, not deployed capability.

## Actions and interaction

A single quiet footer: เปิดไทม์ไลน์สวน → at left and a compact pale-sage rounded-rectangle ＋ จด at right, at least44px touch targets. No repeated full-width outlined action stack. Header and footer timeline entrances share the same destination; this redundancy is a review choice, not a second flow. Avoid making the entire card one button because the inner work/cohort rows are independently interactive. Icons use the existing Lucide standard and app logo, not generated variations.

Contextual ＋ จด presets this garden in the existing full-page composer; it does not assume cohort, phase change or task type. Global bottom จดงาน starts without a garden context. Opening work/cohort details and closing or editing returns to original card/filter/scroll, not the top of Home. Phase changes remain explicit and separately confirmed. No extra spray/water/fertilizer action buttons on each card.

## Density and review cases

Review0,1,3,20 gardens; no phase; absent work; unknown start; long Thai names;2 and10 cohorts; multiple ongoing phases; large text;320–430px phone widths. Search must cover all gardens independent of visible count. Proposed progressive display does not establish database pagination. Ordering/pinned-garden preferences remain undecided; do not invent an agronomic priority score. Preserve prior WebP/photo eligibility boundaries and no-auto-purge recovery.

## Visual acceptance before implementation

Show phase-specific example cards and a complete first viewport with real touch proportions. Check name, phase, elapsed time and contextual controls at a glance. Confirm the selected composition with owner before modifying the app. Generated image is a design example, not evidence of responsive layout, motion or device performance.
