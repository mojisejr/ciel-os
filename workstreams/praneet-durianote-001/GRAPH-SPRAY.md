# Graph timeline + detailed spray · revision0.41

> Revision0.42 supersedes the graph proposal below: owner rejects node/graph and restores vertical timeline with restrained motion. The detailed spray section, comparison safeguards and general bounded-rendering/device research remain useful. Do not implement graph camera, pinch/pan or graph/list switch. The graph prototype remains historical review evidence only.

## Owner-approved review scope

Home and pin/reminder direction from0.40 remain accepted as design. Owner requests a modern expandable node/graph timeline with zoom/pan and a realistic detailed spray composer including shelf selection and previous/current comparison. Update workstream/DESIGN and deliver an isolated interactive prototype before production changes. This is not authorization to implement/deploy the app or migrate real data.

## Graph design

The same garden records and fixed phase semantics from TIMELINE-FIRST.md remain. Graph is a presentation of that timeline, not a second data system or freeform diagram editor. Main spine = dated phases; expanded branches = actual events/work in that phase; own titles lead. Edges distinguish chronological/phase membership from explicitly linked follow-up. Never imply treatment causality merely by drawing a line. No automatic force-layout, manual node placement or owner-maintained connectors.

Overview collapses work nodes. Selecting a phase reveals its work and moves the camera toward those nodes; selecting the same phase collapses it. Zoom +/- and pinch; drag background to pan; directional buttons, phase shortcuts, overview/reset and latest provide non-gesture alternatives. No browser-wide touch-action restriction. List mode reads the same records with normal page scrolling and is a first-class usable alternative, not an error fallback. Current phase and scope remain visible outside the canvas. Detail closes to prior camera/selection. Pin/reminder opens selected node even if old; expand containing phase, reveal filtered target and offer filter restoration.

Semantic zoom: overview presents phase names/dates/counts, closer views expose work/thumbnail detail. Never shrink essential titles into illegibility; a selected summary outside the map remains readable. Camera change must not change dates, phase, order or relationships. One + at the selected end presets garden and optional node reference; actual date still editable. Phase change remains a separate confirmation flow from ordinary recording. Motion restrained, no animated connectors or idle simulation; reduced-motion retains controls.

## Detailed spray retained

One shared form with visible garden/actual B.E.date, editable own title, optional reason, method/scope, searchable multi-select shelf and explicit add-item flow. Shelf rows show trade/brand, common name and group. User returns to form for per-item amount+unit; tank liters required for a per-tank recipe, tank count optional. Optional notes/photos remain. General incomplete capture policy from0.40 is not silently replaced by the demonstration's complete-recipe validation.

Previous selector shows actual prior date/scope/reason/tank basis and original item snapshots, with previous/current comparison. Same recorded group is factual information only, never a prohibition/recommendation or choice of next product. Unknown groups are not equal; mixed group normalization is a separate tested concern. Different tank sizes/bases remain visible; never imply amounts directly equivalent or recalculate silently. Copy is explicit, copies snapshots into new draft, preserves original, and asks user to review amounts/basis. Changing prior selection does not replace current draft until Copy. Production copy over an existing nonempty draft must confirm replacement or support undo. Editing amount updates comparison without losing keyboard focus in production.

Prototype uses synthetic products/ingredients/groups and amounts, explicitly labeled not instructions. Supports shelf keyword search, multiple selection, adding custom product, changing quantities/tank size, previous selector, explicit copy, updating comparison and save→new graph node. Prototype does not upload images, send push, persist data, fully model all phases/filter options or provide production edit/delete recovery. Do not infer these delivered from the preview. Other forms retain their detailed scope; do not reduce them to a generic note box.

## Performance research · official sources checked18Nov2026

- React Flow performance: https://reactflow.dev/learn/advanced-use/performance — large/complex graphs and rerenders need attention; memoization and collapsing hidden nodes help. This does not establish a mobile node capacity or require adopting React Flow.
- Browser animation: https://web.dev/articles/animations-guide — transform/opacity usually avoid repeated layout/paint work; profile actual behavior, avoid indiscriminate will-change/layers. A transform is not an unlimited-node performance guarantee.
- INP: https://web.dev/articles/inp — responsive interaction target200ms or better at75th percentile. This is interaction latency, not pan FPS, and cannot be certified from one desktop demo.
- Pointer alternatives: https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements and https://www.w3.org/WAI/WCAG21/Understanding/pointer-gestures — provide click/tap equivalents for drag and multi-point gestures; keyboard alone is not the full touch alternative.

## Architecture recommendation (design inference, not measured promise)

Start with bounded DOM buttons + SVG edges and deterministic layout, native event handling and requestAnimationFrame camera transforms; production currently is not React. Do not add a React migration or graph-editor engine just to make a timeline. Choose a graph library only if implementation proof shows the simpler renderer cannot meet interaction/accessibility requirements. This prototype intentionally adds no graph runtime dependency or physics loop. The preview host itself supplies icons; source bytes are not total app/network cost.

Render the visible/selected phase with a bounded node window, not all years simultaneously; collapsed nodes should be unmounted, not merely transparent. In production paginate/loading windows and virtualize off-camera nodes; keep stable focus/selection across that window. Load thumbnail images only when useful; reserve dimensions and fetch originals only on detail/compare. Avoid blur-heavy cards, huge shadows and perpetual edge motion. No forced all-record database download for map mount. Initial canvas/list shell and loading feedback should appear immediately.

Likely pressure points: number/complexity of mounted nodes, decoded photos, expensive SVG paths/shadows, rerendering entire graph on every move, layout simulation and database/network work. RAM/CPU/GPU use increases with content and effects. It is feasible to keep a bounded 2D timeline light, but no RAM minimum, phone compatibility, battery claim or no-lag guarantee is established yet.

## Production performance/device gates (targets, not passed)

- Test100/1,000/10,000 stored records per garden with limited visible nodes; record fetched/decoded/mounted counts rather than claiming all records rendered.
- Before release on owner Android plus an agreed lower-end Android: open timeline, pan/pinch repeatedly, expand/collapse, photo detail, compose with keyboard, save/back,20navigation loops. Document device/browser/network/dataset.
- Measure input latency separately from frame pacing; target interaction response<=200ms and60Hz pan/zoom where hardware permits, inspect long tasks/frame drops rather than reporting synthetic FPS as field INP.
- Record initial JS/image transfer, decoded image load, memory trend and retained nodes after returning; no monotonically growing detached-node/listener set. Budget50mounted work nodes as an initial implementation cap to validate, not a benchmark-derived guarantee.
-200%text,320px,non-gesture buttons,list mode and reduced-motion remain usable. Camera can be reset; no lost offscreen focused record.
- Profile first; only add worker/canvas/WebGL if evidence proves needed. Keep accessible semantic detail/list even if renderer changes.

## Additional acceptance G01–G08

G01 Overview→expand selected phase→zoom/pan→latest/reset/list, same records and dates.
G02 Exact node detail→Back returns camera/selection; pin/reminder resolves original node.
G03 Search shelf→multi-select→cancel preserves draft / Apply updates selected items only.
G04 Previous/current recipe compares exact date, group and basis; unknown/mixed/different tank cases honest.
G05 Copy creates editable new draft, never mutates prior; nonempty replacement handled explicitly.
G06 Required entered-recipe amounts/basis validate; optional tank count/photos/notes not required; save focuses new record.
G07 Large-data/image/performance/device gates above; prototype desktop cannot replace them.
G08 Phase/type/date behavior and T01–T14 still apply; graph does not replace domain semantics.

## Slice mapping

19 retains composer + garden timeline end-to-end foundation, including detailed spray.20 adds graph camera/semantic zoom/node visibility/pin focus/filters with actual Android performance proof.21 continuity and22cross-app consistency remain.4real reminders stays separate. No implementation starts before owner reviews this prototype.
