# FOMO page inventory (Figma g2tyfcBQNU7CNlHBxQr3PL, page 55755:7253), read 2026-12-01

Page rules (55755:8807): place each message next to what it talks about, tappable at once, at most 3 at a time. Priority: friend > running out > check-in streak > user counts.
Colour legend: ส้มอ่อน = runs out · ฟ้าอ่อน = about a friend · เขียวมะนาว = reward or nearly at a goal.
Section A "1. แนะนำให้ทำ" = test first. Section B "2. ตัวเลือกรอง" = after A is measured.

| # | Set | Screen | Position | Message | Shows when | Appears | Tap |
|---|---|---|---|---|---|---|---|
| 01 | A | Home | strip under greeting | เซียมซีฟรีของวันนี้ยังไม่ได้เสี่ยง · หมดเที่ยงคืน (rotates: streak, 5-element goal) | today's free use unused | – | – |
| 02 | A | Home | under main button, element mascot | วันนี้มี 12,450 คนเปิดดวงแล้ว | no friends, or no friend opened today | – | – |
| 03 | A | Home | under main button, friend photos | แพรวาและอีก 12,449 คนเปิดดวงแล้ว | ≥1 friend opened today and shares activity; max 3 photos | – | – |
| 04 | A | Home | compat section header | แพรวาดูดวงคู่กับคุณแล้ว ได้ 82% คุณยังไม่ได้เปิดดู | a friend ran compat with me, unopened | – | – |
| 05 | A | Calendar | row under month picker, above day grid | วันทองของคุณอีก 2 วัน ตั้งเตือนไว้ไหม | grade-A day within 3 days, no reminder set | row slides in after load | reminder button sets it; rest opens that day |
| 06 | A | Couple (choose person) | under latest-compat link | มี 2 คนดูดวงคู่กับคุณแล้ว คุณยังไม่ได้ดูกลับ | friends ran compat with me, unopened | row slides in | fills that friend into the picker |
| 07 | A | Siamsi (before shake) | shake button label | เสี่ยงฟรีวันนี้ (after use: เสี่ยงอีกครั้ง · 10 QI) | today's free use unused | text swap, no motion | shake at once, no QI |
| 08 | A | Profile / QI wallet | check-in card header | เช็คอิน 3 วันติด อย่าให้ขาดวันนี้ | streak ≥ 2, not checked in today | text swap | none (check-in button below) |
| 09 | A | Shop | product image corner | เหลือ 4 ชิ้น / 23 คนกำลังดูอยู่ | stock < 5 or > 10 concurrent viewers; system numbers only | small badge pop 0.2 s, once per app open | opens product |
| 10 | A | Push (lock screen) | morning push | วันนี้มี 1 เรื่องที่คุณไม่ควรทำเด็ดขาด | ≤1/day, 7–8 am, only days with a real avoid item, opted in | normal push | opens today's fortune card |
| 11 | B | Home | QI chip | +5 ฟรี; tap: QI ฟรี +5 รอคุณอยู่ | daily QI unclaimed | – | – |
| 12 | B | Home | favourite icon badge | ฟรีวันนี้ | feature has unused free use and strip not saying the same | – | – |
| 13 | B | Couple (result) | line under score verdict | แพรวายังไม่เห็นผลนี้ ส่งให้ดูไหม | grade ≥ B, in-app friend, friend hasn't opened | row slides in | send button opens send-to-friend |
| 14 | B | Mate AI chat | top timer red + pill above composer | รอบนี้เหลืออีก 2 นาที ถามต่อได้ไม่จำกัด | < 2 min left in session | timer red, slow blink; pill slides up, gone in 4 s | none |
| 15 | B | Siamsi (result) | badge above stick number | ใบนี้ออกแค่ 3% ของคนที่เสี่ยงวันนี้ | stick share of today's real draws < 5% | small badge pop 0.2 s | opens siamsi share |
| 16 | B | Learning course | progress card line | เรียนอีก 4 บทก็จบคอร์ส รับ 30 QI | started, not finished | row slides in | opens next lesson |

## Code on 2026-12-01 (fe origin/main ee88ad3, bazi origin/pdf-dev)

| # | Built? | Data the condition needs | Missing |
|---|---|---|---|
| 01, 11, 12 | yes, home slices 3, 4, 7 | wallet, catalog, quota | – |
| 02 | no | no count of today's opens | a daily open counter |
| 03 | no | friends are profile rows never linked to a member (`lib/v2/friend-store.ts` writes isMember false) | friend↔member link, activity consent, open counter |
| 04, 06, 13 | no | same: no link, no "opened" flag | friend↔member link, seen tracking; 13 also a send-to-friend screen |
| 05 | no | month grades exist (paid month route; free sees 7 days); reminders exist but per ยาม and paid-only (`pages/api/v2/reminders.ts`) | whole-day reminder, the A-grade-within-3-days check |
| 07 | no | quota exists (`/api/v2/card-quota` → bazi feature-check); sage page reads it only on tap | load quota on page open, swap both button labels (`pages/v2/fortune/sage.tsx:199`, `:260`) |
| 08 | no | streak and checked-in-today already computed (`AccountScreen.tsx:182`, `QiCheckinScreen.tsx:69`) | the header copy only |
| 09 | no | shop sells digital plans only; no stock column, no viewer tracking | stock, presence, physical product cards |
| 10 | partly: daily push sends | `pages/api/cron/daily-fortune.ts` sends a generic title at the member's chosen time (default 07:00), opt-out default on, link `/v2`; avoid data exists | avoid-day rule, new copy, 7–8 am window, deep link to the card |
| 14 | no | chat is billed per question (30 QI), no timed session in bazi | the timed-session model itself |
| 15 | no | `siamsi_history` holds every draw (latest 20 per member kept) | per-stick daily count endpoint; no siamsi share page (share goes through `/invite`) |
| 16 | no | no watch progress, no completion reward | progress tracking, reward, in-progress course page |
