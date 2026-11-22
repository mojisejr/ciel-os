# Team design review, 2026-11-22

**Source.** The design team reviewed the staging page on a phone (mootech-fe `9a2172a`, bazi `0d54694`) and sent the owner five screenshots with notes; the owner forwarded them. This file records what they asked, what the agent proposes, and what is still the owner's to decide. It is a proposal: nothing here is approved until the owner decides, and the plan changes only then.

## What the team asked

| # | Where | The team said | The cause, as the agent reads it |
|---|---|---|---|
| 1 | The 12-month lanterns sit above the year answer | "พอมาถึงแน่ผมจะเริ่มงงครับว่าให้ทําอะไรต่อ … น่าจะออกปีขึ้นมาก่อนแล้วค่อยเป็นเดือน ทําเป็นแยกหน้ากัน ปีมีลูกศรให้เลื่อนลง เดือนมีลูกศรให้เลื่อนซ้ายขวา" | The months section comes before the year in the page order (`moSec` sits before the year section), so the reader meets months before the answer for the year. |
| 2 | The opened "ดูแบบซินแส" fold | "ส่วนนี้เยอะไปหน่อยครับ ถ้าออกได้จะดีครับ" | The fold holds the chart, a long legend, the day-master block, the role line again and the method note. |
| 3 | The member cards | "ตรงนี่โอเคเลยครับ" and the LINE send should be the last part, because a send button everywhere is "ซ้ำซ้อน" | The floating dock shows "ส่งอั่งเปาทาง LINE" on every screen for members. |
| 4 | "ปล่อยโคมขอพรปีมะแม" | "เอาออกได้ไหมครับ … จุดประสงค์อยากให้คนมาแชร์และซื้อ" | The lantern section is not part of share or buy. |
| 5 | Below the share card | Sell two things there: a เสี่ยวมู่ discount, and a personal "Planner ดวงปีหน้า" (the team's mock: a printed book with Bazi DNA, the Goat-year strategy in four areas, 12 months, good and careful days, and a notes page) | There is no shop block on the page. |

The agent found one more problem in the team's first screenshot. For a chart whose day master is strong, the answer line reads "ไฟของปีเป็นส่งเสริมดิถีของคุณ แต่ไม่ใช่ธาตุที่ช่วยคุณ". Both parts are true: fire feeds the day master, and the engine's 用神 still says fire is not this chart's helper. Together they read as a contradiction to anyone who doesn't know the chart.

## Proposed page order

1. Opening scene (unchanged)
2. **The year**, a page of its own:
   - the answer
   - four plain lines
   - the folded chart
   - the member cards
   - "ต่อไป: ดูทีละเดือน" with a down arrow
3. **The months**, a page of its own: the lanterns with ‹ › arrows as well as the swipe, and the tip for the month in view
4. The red packet (only when a friend's link opened the page)
5. **The share card and its one LINE button**, the only send place
6. **The shop**: the เสี่ยวมู่ discount and the Planner
7. The disclaimer, small, at the very end

Removed:
- the wish lanterns
- the dock's "ส่งอั่งเปาทาง LINE"

The dock stays only before a reading ("ดูดวงปีมะแมของฉัน · ฟรี") and for a visitor's login.

## Other changes

- **The fold.** Keep the chart and its caption only. Remove the legend paragraph, the day-master block, the repeated role line and the method note.
- **The fire line in plain words, by role and by 用神.**
  - "ไฟของปีหล่อเลี้ยงตัวคุณ และเป็นธาตุที่ช่วยคุณ"
  - "ไฟของปีหล่อเลี้ยงตัวคุณ แต่ดวงคุณมีพลังพออยู่แล้ว ไฟปีนี้จึงไม่ใช่ตัวช่วยหลัก"
  - "ไฟของปีเป็นแรงกดดันต่อตัวคุณ ใจเย็นแล้วผ่านได้", and so on for the other roles

  The engine-first rule still holds: the role and 用神 come from bazi, and the page only words them.

## For the owner to decide

The agent does not set any of these.

1. **เสี่ยวมู่ discount:**
   - which shop package it applies to (`features/v2-shop/packages.ts` lists `V2_PRO_YEARLY` at ฿1,590)
   - the discount and the code
   - whether visitors see it, or members only
2. **Planner:**
   - the price
   - how it is ordered: the shop's own checkout, the ManyChat flow of `mumate-manychat-ebook-001`, or a LINE chat
   - who makes each book and how long it takes
   - printed, PDF, or both
3. **Ad order:** which of the two goes first, and the call to action on each.
4. **The disclaimer:** keep it, small, at the end. The agent recommends this: the page gives life advice.

## Sample

A playable sample on the real page code (private link, kept in agent memory, not in this public repo), checked at 360×640 and 390×844 with no errors and no sideways scroll.

## Added 2026-11-23: the Sinse's check of the four-animal scene

**Source.** The Sinse sent two staging screenshots of the four-animal scene for a chart with year pillar 辛酉 and month pillar 辛卯. His note, as the owner forwarded it:

- "หลักเดือน ราศีบน ปะทะไฟปีราศีบน"
- "ราศีล่าง ผั่ว ไฟปี ราศีบน"
- "ราศีล่าง ฮะ ราศีล่าง ปี"

The page showed one thing for that month: "เกิดผั่วกับปีมะแม มีรอยรั่วข้างใน อุดก่อนจะลาม · ไฟของปีคุมราศีบนของเสานี้".

**What bazi sends (checked on `pdf-dev` `0d54694`).** All three reactions for the month pillar. Each comes from the engine's own tables:

| Position | bazi reaction | Engine table | The Sinse |
|---|---|---|---|
| top 辛 against the year's top 丁 | `stemClash` 天干冲 | `STEM_CLASH_PAIRS` holds `丁\|辛` | ปะทะ |
| bottom 卯 under the year's top 丁 | `phua` 破, pillar 丁卯, Sinse group `poison` | `STEM_BRANCH_DESTRUCTION_PAIRS` holds `丁\|卯` | ผั่ว with the year's top fire |
| bottom 卯 against the year's bottom 未 | `half3` 半三合, wood, `detected` | `SAN_HE_GROUPS` 亥卯未 | ฮะ |

The engine and the Sinse agree. Nothing in bazi needs changing.

**Where the page loses them.** The four-animal caption and the small preview under each animal are built from the pillar's single strongest reaction, and in this chart that is ผั่ว. The other two reach only the member card's detail list and the ฮะ links on the wheel. The caption then adds the element-flow line, "ไฟของปีคุมราศีบน". That line is true, since fire controls metal, but where a stem reaction is present it describes the same top pair a second time and under another name.

The words "เกิดผั่วกับปีมะแม" also name the wrong character. This ผั่ว is with the year's top, 丁, not with มะแม (未).

**How often.** Across 1,104 sample births from 1960 to 2005 (two dates a month, 10:00), 823 charts (75%) have at least one pillar whose caption hides a reaction. Over all their pillars, the hidden reactions are:

| Hidden reaction | Count |
|---|---|
| `stemClash` | 663 |
| `half3` | 402 |
| `stemCombine` | 217 |
| `heng` | 158 |
| `same` | 121 |
| `phua` | 119 |
| `samheng` | 80 |

**Proposed fix.** This is page wording only. It goes in the same FE change as the team's asks.

1. **The caption names every reaction on the pillar, by position.** Each one gets a short plain line:
   - which character: ราศีบน or ราศีล่าง;
   - which character of the year it meets: ไฟของปี for 丁, มะแม for 未, taken from the reaction's `year` field;
   - the Sinse's word for it;
   - what it means.

   For this chart:
   - ราศีบนปะทะไฟของปี: คิดก่อนพูด
   - ราศีล่างผั่วกับไฟของปี: มีรอยรั่วข้างใน อุดก่อนจะลาม
   - ราศีล่างฮะกับมะแม: มีคนรวมกลุ่ม ได้ธาตุไม้นิดหน่อย

   Show at most three lines. If a pillar has more, the last line points to the card.
2. **The flow line shows only when no stem reaction sits on that pillar's top.**
3. **The ผั่ว sentence names the year character it really meets.** The card's detail list already does (`whyOf`: "丁 ของปีมาเจอ 卯 ของคุณ"); only the caption's "เกิดผั่วกับปีมะแม" is wrong.
4. **A test runs on facts shaped as bazi sends them**, including this 辛卯 month. Every reaction bazi sends for a pillar must appear in that pillar's caption.
