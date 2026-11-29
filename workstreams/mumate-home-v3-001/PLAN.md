# MuMate — home v3

**Workstream:** `mumate-home-v3-001`
**State:** active
**Execution lane:** home-v3
**Plan revision:** 0.1
**Execution phase:** none
**Execution state:** idle
**Parallelism:** proposed

## Goal and owner agreement

The team meeting of 2026-11-24 (item 1) asked for the home page of the Figma file "Mumate app V3" (frame Home v3 55755:915, with the FOMO page 55755:7253, the Add Shortcut flow 55755:5168 and the Limited time popup 55755:3390). A teammate built round 1 in mootech-fe PR 980. On 2026-11-29 the owner asked to review home against the meeting and the design, then to go through it one component at a time, and then to give it its own workstream so its progress is tracked: "ผมว่าเราต้องเปิด workstream จะได้ตามงานและ บันทึกความคืบหน้าได้ต่เนื่องหน่อย ... ถ้าโอเคเปิด workstream ใหม่เลย".

The goal is a home page that matches the design, built one component at a time, each one checkable on staging before the next starts.

What is done and what is missing is recorded in `memory/events/2026/11/29/20261129T163645_mumate_taisui_2570_home_v3_gap_review.yaml`. Each component's class is recorded in `memory/events/2026/11/29/20261129T192347_mumate_taisui_2570_home_v3_component_map.yaml`: A builds on home alone, B reads data another page already serves, C waits on other work.

## Project links

| Project ID | Role |
|---|---|
| `mootech-fe` | Home screen, its shared fortune card, the home API routes |
| `ciel-os` | Plan, decisions and closeouts |

## Boundaries

- Work stays on home. Another page is read from, never changed. The one shared part is `DailyFortuneCard`, which ปฏิทินดวง also uses: home changes stay in its `home` variant, and each slice that touches it checks that the calendar is unchanged.
- Prices, offer codes, packages, member-facing copy and who sees paid data are the owner's decisions.
- UI is shown as a rendered sample on the real page before its pull request; samples are never committed.
- Production releases are pressed by the owner.
- The teammate's round-1 work stays as built unless a slice names the change.

## Not yet sliced

These wait on new backend work, the teammate's work, or an owner decision. Each becomes a slice only on an owner decision, placed before the release slice.

- Seven-day strip: the per-day data is the paid calendar's; whether free members see it is the owner's call.
- อัพเกรด pill with -50%: needs the offer's package and code.
- แชร์ให้เพื่อน: needs a share image and a landing page for the friend.
- FOMO 03 and friends who opened today: no such count exists yet.
- FOMO 04, a friend's compatibility result: waits on the teammate's friend reading.
- Limited time popup: waits on the artwork, its timing (meeting Q8) and a source on its checkout link.
- Favourites synced across devices, and โหมดเซียน with the Sinse blocks.

## Slices

- [1. Favourites box and the pin sheet](slices/1.md)
- [2. Fortune card look and the full-reading button](slices/2.md)
- [3. Today's lucky colours and the chart's colours](slices/3.md)
- [4. FOMO lines from data that already exists](slices/4.md)
- [5. Release home v3 to production](slices/5.md)
