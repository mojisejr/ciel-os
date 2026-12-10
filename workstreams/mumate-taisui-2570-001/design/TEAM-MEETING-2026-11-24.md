# Team meeting, 2026-11-24: the ปีชง 2570 page

**Source.** The team met on 2026-11-24 from 14:06 to 15:18 and recorded the call. The agent transcribed the recording locally. The full minutes, which also cover pricing, the app v3 design and marketing, are the owner's document. They are kept outside this public repository, as are the recording and the transcript, which hold business figures. This file keeps only what concerns this workstream. Times are minutes into the recording.

The Sinse's name is **พี่นุ้ย**. Earlier records in this workstream spell it พี่น้อย; committed events stay as written.

## What the meeting asked for

The team walked the staging page on a 360 px phone view (37:00–48:00). Their main point was that people reach a point and don't know how to go on.

| # | Ask | Time | Staging today |
|---|---|---|---|
| 1 | Cut the Sinse chart ("ดูแบบซินแส: ปีมะแมโดนตัว…") under the year answer. The next part then fits the screen. | 38:00 | The fold is there, folded |
| 2 | Each part ends with a way to go on; people don't know to scroll | 38:00, 47:00 | Only the four-animal scene and the end of the year have a guide |
| 3 | A short page before LINE login ("ล็อกอินเพื่อดูปีของคุณ"), not a jump straight to LINE | 41:00 | Buttons go straight to LINE |
| 4 | After login: a loading screen, then back to the page with the +100 or "already claimed" sheet | 41:30 | Done (revisions 0.12 and 0.13) |
| 5 | The member-count page says "you are one of our family", with two ways on: **อ่านแบบย่อ** and **อ่านแบบเต็ม (Pro 50%)** | 42:00–46:30 | A count with one button, "อ่านคำทำนายเต็มของฉัน" |
| 6 | **อ่านแบบย่อ** scrolls on through the page; **อ่านแบบเต็ม** glides straight to the shop at the end | 45:00–45:30 | No such split |
| 7 | The shop's first card stops selling เสี่ยวมู่ and sells the **Pro package at 50% off**; the Planner stays below it ("ไม่ต้องมารู้จักเสี่ยวมู่แล้ว พาไปจ่ายตังเลย") | 45:30–46:30 | The first card is "ลองถามเสี่ยวมู่" (revision 0.12) |
| 8 | After the months, a way to the shop again; a reader who doesn't buy goes on to send a red packet | 47:00–47:30 | The months lead to the red packet and the share card |
| 9 | Older readers: the text is small and the page is busy; make it more minimal | 44:00 | Body text 13–16 px |
| 10 | A small game on the count page (balloons, a gift box) | 43:30 | An idea, not asked for |

The release is set for early December, alongside the Planner (48:00).

## The owner's answers, 2026-11-24

- "50% off" means the **Pro package**: the yearly `V2_PRO_YEARLY` at ฿1,590, so ฿795.
- Cut the chart; the Sinse already agreed, and needs no further notice.
- The release date comes later.
- Do what the meeting asked; show samples first, with no change to the real page.

## What the agent checked

- **How Pro is sold at a discount.** Checkout takes the package and a code in its link: `/v2/shop/checkout?package_code=V2_PRO_YEARLY&code=<code>` fills in the code and applies it at once. The app already sells a promotion this way (`DESTINY_PROMO_HREF` in `features/v2-shell/components/MemberLock.tsx`). Checkout also remembers the page for a reader who is not logged in, and returns them after login. The discount code itself lives in the discount table and is the owner's to create or name.
- **The two Sinse folds.** The page has two. One is the chart under the year answer (`taisui-motion.ts`, the `fold` details), which is decided. The other is "อ่านแบบซินแส · N จุด" inside each member card (the `sx` details). The recording shows both on screen around the cut, so the second one is a question.
- **The shop is members-only** (`data-full`). For อ่านแบบเต็ม to work for a visitor, the shop must show to visitors too. Checkout then handles the login.
- **Visitors and อ่านแบบย่อ.** A visitor sees the year answer and the four animals free; the cards and months need login. So for a visitor, อ่านแบบย่อ reaches the login page of ask 3.

## Open questions for the owner

1. The **discount code** for Pro at 50% off: its name, and the date it ends.
2. Cut the **"อ่านแบบซินแส" fold inside each card** too? The agent leans yes, for the minimal page asked at 44:00. Every reaction is already named in plain words on the card.
3. Show the **shop to visitors** as well as members? The agent leans yes. Otherwise อ่านแบบเต็ม has nowhere to go for a visitor.
4. The **release date**.

## Samples

Samples on the real page code, as with earlier rounds (a private link, kept in agent memory, not in this public repo).
