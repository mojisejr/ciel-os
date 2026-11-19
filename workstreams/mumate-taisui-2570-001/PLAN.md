# MuMate — ปีชง 2570 ของคุณ (Tai Sui 2027)

**Workstream:** `mumate-taisui-2570-001`
**State:** active
**Execution lane:** taisui-2570
**Plan revision:** 0.1
**Execution phase:** 1
**Execution state:** executing
**Parallelism:** proposed

## Goal and owner agreement

On 2026-11-19 the owner asked to study the Tai Sui 2570 page of Sesheta (sesheta.app/th/tai-sui) in depth, covering its flow, design and every motion, and to plan how MuMate could build its own. He then asked for a workstream for this page that keeps the detailed design findings where later talks can cite, reuse and extend them: "คุนอาจจะเปิด workstream เพื่อทำหน้านี้โดยเฉพาะให้หน่อยครับ แล้วเราเอา ข้อมูล designต่างๆ ที่เราเก็บข้อมูลมาได้อย่างละเอียด เก็บไว้ใน workstream เลย ... เปิด workstream เลยครับ".

The goal is a MuMate page that tells each member, from their own four pillars, how the Year of the Goat 丁未 (starting at Lichun, 2027-02-04) touches each part of life. It should make that worth sharing, carry members into the chat and the referral loop, and ship before Chinese New Year 2027.

## Design kit (reusable)

The findings are kept in `design/` so that any later page can reuse them, not only this one:

- [design/REFERENCE-SESHETA.md](design/REFERENCE-SESHETA.md): what the reference page does, scene by scene, with measured motion values, design tokens and growth mechanics.
- [design/MOTION-KIT.md](design/MOTION-KIT.md): MuMate's own motion recipes drawn from that study, including easing tokens, the timing ladder, scroll-scrub, the envelope choreography and reduced-motion rules.
- [design/MUMATE-INVENTORY.md](design/MUMATE-INVENTORY.md): what MuMate already has (engine tables, art, share, referral, chat) with source paths, what is missing, and the decisions that are open.

Reference screenshots are copyrighted third-party images and stay out of this public repository, in `.assets/mumate-taisui-2570/reference-shots/` (gitignored).

## Project links

| Project ID | Role |
|---|---|
| `mootech-fe` | The page, motion, share card, entry from the app |
| `bazi-sft-dataset` | Four-pillar relations with the year, peak months, annual stars, content lookup |
| `ciel-os` | Plan, design kit, decisions and closeouts |

## Boundaries

- Learn the principles of the reference: flow, pacing, easing and growth loop. Do not copy its art, wording, scene order one to one, or brand.
- Reading content and star rules are the Sinse's to author or approve; the agent may draft, never publish unreviewed.
- Copy, art direction, price or reward amounts, and whether the page is public are the owner's decisions.
- Performance: images on demand and sized per screen, nothing large in the service worker precache (lesson of mumate-fe-db-resilience-001 slice 6).
- No member content in logs, analytics or social-proof numbers; counts only.
- Every UI slice starts with rendered samples on the real page for the owner to pick, and the whole flow is designed before pages are built.

## Slices

- [1. Study the reference and keep a reusable design kit](slices/1.md)
- [2. Sync up and design the whole flow](slices/2.md)
- [3. Rendered samples for the owner to pick](slices/3.md)
- [4. Engine: the year against all four pillars](slices/4.md)
- [5. Reading content approved by the Sinse](slices/5.md)
- [6. Result page without motion](slices/6.md)
- [7. Motion scenes](slices/7.md)
- [8. Red-packet share and referral](slices/8.md)
- [9. Release before Chinese New Year](slices/9.md)
