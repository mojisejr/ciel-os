# Engine audit of the ปีชง 2570 page

**Rule (owner, 2026-11-20):** before anything goes on this page, check whether the bazi engine already provides it, and whether we take it out correctly.

**How this audit was done.** The audit covers each fact the page shows on 2026-11-20 (mootech-fe `feat/taisui-he-combos` at `21477bf`). Each fact was traced to its source in bazi-sft-dataset `origin/pdf-dev`.

Status key:
- **engine:** taken from the engine and checked.
- **re-done:** computed again outside the engine; same idea, a second copy.
- **not engine:** an agent rule or agent content where the engine has something better or different.
- **bug:** wrong.

| # | What the page shows | Source today | Engine has | Status |
|---|---|---|---|---|
| 1 | Four pillars | `calculateBaziStructuralState` | same | engine. Checked on staging for 2522-10-08 13:30 and 2535-01-20 23:30 (pre-Lichun year; 23:00 hour from the Sinse's sheet rule) |
| 2 | Year 丁未, Lichun | `annualGanzhi`, `buildGregorianYearSolarTerms` | same | engine |
| 3 | Unknown birth time | bazi drops the hour; the page passes the middle of a picked ยาม | — | engine for the pillars; the midpoint is our choice |
| 4 | ชง, ไห่, ผั่ว pairs, stem clash, stem combine | `symbolic-engine.constants` tables | same | engine |
| 5 | The Sinse's twelve เฮ้ง pairs, ผั่ว groups, ซำเฮ้ง groups | new `src/features/taisui/sinse-tables.ts` | not in the engine | not engine. Taken from the Sinse's documents (`SINSE-REACTIONS.md`) |
| 6 | ภาคีครึ่งชุด (半三合) with the year | `branchHalfSanHe` from `hour-rectification/domain/interaction-tables` | `symbolic-engine.interactions` reads half triads with its own tables and the 12-stage rule | re-done, from a different table set than #4. 亥 with 未 is not counted, but the page's element table lists 亥 |
| 7 | Partner relation (red packet) and month states | `branchRelations` over the hour-rectification tables | — | re-done, again from the other table set |
| 8 | ผั่ว on a bottom character | the year's character is sent as 未 | — | bug in bazi (`year-reactions.ts` sends the year branch). mootech-fe works around it at `48ce454` |
| 9 | Whether a ฮะ transforms | the page always says it does | `resolveStemCombinationOutcomes` / `resolveBranchCombinationOutcomes` (12-stage route); `topic-knowledge.ts` (season of the month branch) | not engine. The engine decides, and has two rules |
| 10 | The element a ฮะ makes | a hard-coded table in `readings.ts` | `transformElement` on each relation | re-done |
| 11 | The year's fire, and a ฮะ element, to the day master (five roles) | `elementRole` in bazi and `roleOfElement` in the page | the ten-god routine `resolveTenGodForStem` | re-done twice; same logic |
| 12 | Good or careful for this person | the page's tone table, plus the five roles | `favorableElements` (用神) and `avoidFavorableElements` (忌神), by day-master strength | not engine. The engine knows whether fire or wood helps this chart; the page does not ask it |
| 13 | The year's strength for this day master (十二長生) | not shown | `liuNianSeries[].twelveQiDisplay` | not used |
| 14 | The current 10-year luck (วัยจร) meeting the year | not shown | `daYun` in the state | not used |
| 15 | Good and careful months | an agent rule (`monthState`) | none found yet | not engine; already open for the Sinse |
| 16 | The year's fire on each pillar's stem | `elementFlow` over the engine's `GENERATES` / `CONTROLS` | — | engine tables, correct |
| 17 | Day-master pictures (ขุนเขา …) | page content, from the reference | the engine lexicon is not checked yet | content |
| 18 | Member count | the real database | — | real |

## What to fix, in order

1. **#12 用神.** Whether the year or a ฮะ element helps this person should come from `favorableElements`, not from a fixed tone. This is the biggest gap: the page now says "ส่งเสริมดิถี … มีคนสนับสนุน" to everyone whose day master the fire feeds, even when the engine says fire is not this chart's favourable element.
2. **#9 and #10 ฮะ.** Use the engine's transform outcome and its `transformElement`. That leaves the Sinse one narrow question: which of the engine's two rules applies to a year that comes in.
3. **#8 ผั่ว.** Fix the year character in bazi; the page's workaround can then go.
4. **#6 and #7 one table set.** Use the symbolic-engine tables for every relation on the page, and ask the Sinse about 亥 with 未.
5. **#11.** Keep one copy of the five roles, in bazi, and send it to the page.
6. **#13 and #14.** Offer them to the owner as extra knowledge; they are not on the page today.
