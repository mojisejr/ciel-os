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
