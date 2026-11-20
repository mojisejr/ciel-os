# How the Sinse reads a year against a chart

**Status:** findings, not a decision. They come from the team's staging trial feedback of 2026-11-20. Nothing in the plan changes until the owner decides; the proposal at the end is for that decision.

**Sources**

- The Sinse's five reaction documents (ชง, เฮ้ง, ไห่, ผั่ว, ซำเฮ้ง), shared in the team chat on 2026-11-20. They are private, so the links are kept outside this public repository.
- The Sinse's explanation in the same chat, with a hand-annotated chart.
- bazi-sft-dataset `origin/pdf-dev`:
  - `src/lib/bazi/symbolic-engine.constants.ts`
  - `src/lib/bazi/symbolic-engine.interactions.ts`
  - commit `baf408a`, "expand ซำเฮ้ง trios + add intra-pillar ผั่ว"
- The shipped page: bazi `bedb7ab` and mootech-fe `bce4432`, tried on staging.

## 1. The method, as the Sinse states it

The year's pillar (2570 = 丁未) reacts with each of the eight characters in a person's chart: four stems on top and four branches below. A reading has three parts:

1. **Reaction:** which reaction fires. This is one of ชง, เฮ้ง, ไห่, ผั่ว or ซำเฮ้ง, or none.
2. **Position:** where it lands. That is which pillar (year, month, day or hour) and whether it hits the top character (stem, ราศีบน) or the bottom one (branch, ราศีล่าง). The pillar tells who and where; the reaction tells what kind of event.
3. **Element role:** what the year's element is to the day master (ดิถี). There are five roles:
   - คู่ธาตุ: same element, 比劫
   - ดิถีถ่ายเท: the day master feeds it, 食傷
   - โชคลาภ: the day master controls it, 財
   - พิฆาตดิถี: it controls the day master, 官殺
   - ส่งเสริมดิถี: it feeds the day master, 印

There is no score. The output is a story: what happens, with whom, and where.

The Sinse added several points in the same chat:

- **ชง is neutral.** It is a clash and a sudden change; whether that is good or bad is a separate question.
- **เฮ้ง can go either way.** There is a good เฮ้ง and a bad เฮ้ง.
- **Same method, every scale.** If the method is built correctly, the campaign can be reused every year, and the same reactions can drive the yearly, monthly and daily readings.
- **Not the matching system.** This method differs from the person-to-day matching system, which scores with 12 เชี่ยงแซ and 12 สี่ซิ้ง.

## 2. The reaction tables

| Reaction | What it means (summary) | Rule | Hits for the year 丁未 |
|---|---|---|---|
| ชง 冲 | clash, a sudden change; good or bad is a separate question | 子午 丑未 寅申 卯酉 辰戌 巳亥 | a 丑 in the chart |
| เฮ้ง 刑 | a burden that wears both sides down, overstepping, lawsuits | 寅亥 午卯 戌未 卯子 未辰 亥申 辰丑 申巳 子酉 巳寅 酉午 丑戌 | a 戌 or a 辰 in the chart |
| ไห่ 害 | being wronged behind your back, gossip, hidden conflict | 子未 丑午 寅巳 卯辰 申亥 酉戌 | a 子 in the chart |
| ผั่ว 破 | a crack from inside, a slow leak; **one pillar's own stem sitting on its own branch** | the pillars 甲午 乙巳 丙辰 庚子 (drains away), 丁卯 庚戌 壬申 (help with poison inside), 戊寅 己亥 癸未 (fighting itself), 己丑 辛酉 (like with like, a leak) | the year stem 丁 over a 卯 in the chart makes 丁卯; a 癸 stem in the chart over the year branch 未 makes 癸未 |
| ซำเฮ้ง 三刑 | the heaviest เฮ้ง | any three of one group of four: 寅巳申亥 (พาหะ), 子卯午酉 (แม่ธาตุ), 辰未戌丑 (ขุนคลัง) | the year's 未 plus two of 辰 戌 丑 in the chart |

The Sinse gave a worked example for 2570: the 丁 on top sits over 卯. Whoever has a 卯 anywhere in the chart gets ผั่ว at that pillar.

## 3. What the engine already has

The main engine already encodes the Sinse's school. Its source note cites `docs/Mootech AI/ตารางชงเฮ้งไห่ผั่ว.docx`.

| Sinse's rule | Engine constant | Matches? |
|---|---|---|
| ชง | `CLASH_PAIRS` | yes |
| ไห่ | `HARM_PAIRS` | yes |
| ผั่ว (pillar list) | `STEM_BRANCH_DESTRUCTION_PAIRS` | yes, all 12 pillars. It is used only inside a chart (`intraPillarDestructions`). |
| ซำเฮ้ง | `PUNISHMENT_TRIOS` (12 trios in 3 groups) | yes |
| เฮ้ง (12 pairs) | `DESTRUCTION_PAIRS` (the 6 pairs 子酉 卯午 辰丑 未戌 寅亥 巳申) plus `PUNISHMENT_PAIR_KEYS` (子卯) | **only partly.** The engine files these 6 pairs as 破, but the Sinse's เฮ้ง document lists them as เฮ้ง. The other pairs (未辰 亥申 巳寅 酉午 丑戌) are not engine pairs, and the engine also calls 子卯 刑 while the document lists 卯子 as เฮ้ง. **This naming conflict is the Sinse's to settle.** |
| stem reactions | `STEM_CLASH_PAIRS` (includes 丁癸), `STEM_COMBINATION_TRANSFORMS` (includes 丁壬) | yes, and the year reading does not use them yet |
| element role to the day master | Thai labels already used in the engine's reading chapters (ส่งเสริม, คู่ธาตุ, ถ่ายเท, โชคลาภ, พิฆาต) | yes, as vocabulary |

## 4. What the shipped page does differently

1. **Wrong table set.**
   - `src/features/taisui/year-relations.ts` takes its branch relations from `hour-rectification/domain/interaction-tables.ts`. That module deliberately overrides the Sinse's trios with the classical 寅巳申 and 丑戌未. Its own comment says so.
   - So 未辰 never fires. ผั่ว between the year and the chart is missing (丁卯, 癸未), and so are the stem reactions.
   - The page does not use a new calculation system, but it does use the wrong source inside the engine.
2. **The element flow is measured against each pillar's stem, not the day master.** The Sinse's five roles are measured against the day master.
3. **"Positive" kinds that the Sinse's method does not list.** These are six, half3 and season (六合, 半三合, 三會). Whether they stay is a question for the Sinse.
4. **Month states are the agent's own rule.**
   - care = a clash with the year or day branch; peak = 三合 or 六合.
   - The Sinse's method would run the same reactions with each month's pillar.
5. **Wording.**
   - The content uses "ชง" as an umbrella word for everything: same = "ชงตรง", 刑 = "ชงกระทบ", 害 = "ชงให้โทษ", nothing = "ไม่ชง".
   - The team caught it: "จอ … ชงกระทบกับปีมะแม" should say เฮ้ง. A chart with no 冲 was told it ชง.
   - The Sinse reserves ชง for 冲 alone.

## 5. Worked example: the Sinse's annotated chart

The chart is 己未 hour, 戊申 day, 癸酉 month, 己未 year; day master 戊 earth. It was reproduced with the birth date 1979-10-08 13:30 and tried on staging.

| Pillar | What the page says now | What the Sinse's method finds |
|---|---|---|
| hour 己未 | same animal (伏吟) | same animal. The Sinse's note asks for a good reading for a Goat meeting the Goat year. |
| day 戊申 | nothing | 丁 fire feeds 戊 → **ส่งเสริมดิถี** for the whole year |
| month 癸酉 | nothing ("งานเรียบๆ") | **ผั่ว 癸未** (fighting itself: a heavy burden of debt) and **stem clash 丁癸** on the top character |
| year 己未 | same animal (伏吟) | same animal |

Other findings from the trial:

- **Wheel highlight:** a member's own animals are marked by a faint ring only. The Goat itself is the centre medallion, so a Goat-born member never sees their Goat marked. The team said "ของพี่มี 3 ตัว ดูไม่ออก" and asked for stronger light or colour.
- **The 100 QI reward:** the page calls the existing reward route, and it returns 502 on staging. No `line_oa_add` claim has ever been recorded there. This is separate from the reading.

## 6. Proposal for the owner's decision

Replace the relation layer, not the engine.

- **A reaction layer that only reads the engine.** One function, `yearReactions(chart, yearPillar)`, that uses the engine's own tables and returns the five reactions with their position (pillar, top or bottom) plus the year's element role to the day master. The same function can then serve the month and day pillars later, which is the Sinse's "every year, every month, every day".
- **เฮ้ง pairs.** The Sinse confirms the 12-pair list against the engine's naming (section 3). If the list is confirmed, it becomes a new engine constant and no existing one is changed.
- **Content keyed by reaction × position.** For example, ผั่ว on the month pillar's top character. This replaces relation × pillar. The Sinse writes or approves the lines, and "ชง" is used for 冲 alone.
- **Wheel.** Light every animal the member holds clearly, including a Goat shown on the centre medallion.

**Open for the Sinse:**

- the เฮ้ง naming conflict
- whether 六合, 三合 and 三會 stay as the good side, given that เฮ้ง "has a good side too"
- the reading for Goat meeting Goat (伏吟)
- how months are judged
- the plain-word names shown to visitors (the team asked for words that are "ไม่จีนจ๋า")
