# MuMate — home v3

**Workstream:** `mumate-home-v3-001`
**State:** active
**Execution lane:** home-v3
**Plan revision:** 2.12
**Execution phase:** 24
**Execution state:** executing
**Parallelism:** proposed

## Goal and owner agreement

The team meeting of 2026-11-24 (item 1) asked for the home page of the Figma file "Mumate app V3" (frame Home v3 55755:915, with the FOMO page 55755:7253, the Add Shortcut flow 55755:5168 and the Limited time popup 55755:3390). A teammate built round 1 in mootech-fe PR 980. On 2026-11-29 the owner asked to review home against the meeting and the design, then to go through it one component at a time, and then to give it its own workstream so its progress is tracked: "ผมว่าเราต้องเปิด workstream จะได้ตามงานและ บันทึกความคืบหน้าได้ต่เนื่องหน่อย ... ถ้าโอเคเปิด workstream ใหม่เลย".

The goal is a home page that matches the design, built one component at a time, each one checkable on staging before the next starts.

What is done and what is missing is recorded in `memory/events/2026/11/29/20261129T163645_mumate_taisui_2570_home_v3_gap_review.yaml`. Each component's class is recorded in `memory/events/2026/11/29/20261129T192347_mumate_taisui_2570_home_v3_component_map.yaml`: A builds on home alone, B reads data another page already serves, C waits on other work.

## Project links

| Project ID | Role |
|---|---|
| `mootech-fe` | Home screen, its shared fortune card, the home API routes |
| `bazi-sft-dataset` | Engine reads a FOMO slice needs (revision 1.1) |
| `ciel-os` | Plan, decisions and closeouts |

## Boundaries

- Home slices stay on home; another page is read from, never changed. A FOMO slice (revision 1.0) may change the page its message sits on and add the engine read it needs. The one shared part is `DailyFortuneCard`, which ปฏิทินดวง also uses: home changes stay in its `home` variant, and each slice that touches it checks that the calendar is unchanged.
- Prices, offer codes, packages, member-facing copy and who sees paid data are the owner's decisions.
- UI is shown as a rendered sample on the real page before its pull request; samples are never committed.
- Production releases are pressed by the owner, once, after all of home is done on staging.
- The teammate's round-1 work stays as built unless a slice names the change.

## Revision 0.2 (owner, 2026-11-29)

The owner asked whether the plan was cut as vertical slices. It was not fully: slices 1–4 of revision 0.1 stopped at staging and waited for a release slice at the end, the fortune card was split by layer into its look and its colours, and four FOMO items with different data sources shared one slice. He told the agent to recut it: "ปรับเป็ฯ vertical slice แล้ว สรุปอีกรอบ".

A promote carries all of mootech-fe main, including other people's unfinished work. The owner settled how that is handled: "การ promote production เราจะ ทำแบบนั้นแหละ แต่ถ้าเราไม่พร้อมจริงๆ เราค่อยมาปิด อันที่ไม่พร้อม หรือ เลี่ยง หรือใช้อันเดิมอะไรก็ว่าไปที่หลังครับ". So before the promote the agent lists what else it carries, and anything not ready is switched off, avoided or kept at its old version, chosen by the owner at that time.

## Revision 0.3 (owner, 2026-11-29)

Revision 0.2 sent each slice to production on its own. That misread the owner. He corrected it: "เราจะไม่จบที่ prod ที่ละอย่างนะ แต่เราจะ ทุกอย่าง ให้เสร็๗บน staging ก่อนแล้ว prod ที่เดียวถ้าเป้นไปได้ มันจะต้องเป็ฯแบบนั้น".

Each slice is still vertical: one component built end to end (screen, data, tests) and checked by the owner on staging. Production waits until every slice is done on staging. Then home is released in one promote (the last slice). The rule from revision 0.2 for that promote stands: anything not ready is switched off, avoided or kept at its old version, as the owner decides then. Revision 0.2's slice cut also stands: the fortune card is one slice, and the FOMO items are split by data source.

## Revision 0.4 (owner, 2026-11-29)

The owner settled slice 1's open points and told the agent to start it: "ใต้กล่อง เริ่มเลย". New members see empty slots. The pin list is the design's seven features, followed by the older shortcut items so nobody loses what they pinned. Pinning happens only on home and only from that list; feature pages get no pin button. The ใหม่ tag and the slots stay as designed. Icons are exported from the Figma file. เสี่ยงเซียมซี opens เซียมซีโป๊ยเซียน. The newcomer guide card stays and moves below the favourites box. He added reordering by drag, as he described it: a long press lifts the icon over an overlay, the other icons move aside as it is dragged, and releasing drops it into that slot.

## Revision 0.5 (owner, 2026-11-30)

Slice 1 was accepted on staging. Before slice 2 the owner asked whether the card's แชร์ให้เพื่อน button would work yet and how the date strip at the top of the card changes the card. Neither is in slice 2. The owner took the agent's proposal: "เอาตามนั้น".

- Slice 2 leaves out แชร์ให้เพื่อน until sharing is built, and ดูดวงฉันแบบเต็ม spans the row.
- The seven-day strip becomes slice 5. Paid members tap a day to switch the card. Free members see the strip with only today open and the other six days locked. The change of day uses framer-motion.
- The release becomes slice 6.

## Revision 0.6 (owner, 2026-11-30)

Slice 2 was accepted on staging, and the owner chose slice 5 next. Before building it, the agent found that revision 0.5 rested on a wrong statement of its own. It had said the calendar's per-day data was paid-only. It is not: since 2026-10-20 the calendar opens today and the next six days to free members (`lib/v2/entitlement.ts`, `FREE_CALENDAR_WINDOW_DAYS = 7`), through both its month and its day routes. Locking six days on home would have closed days the calendar gives away. The owner chose to open the whole strip to every member: "เปิดครบทุกคน".

- The strip shows today and the next six days, open to every member. No day is locked, so no lock destination is needed.
- The card's header becomes month-only, as designed, once the strip carries the day numbers.

## Revision 0.7 (owner, 2026-11-30)

Slices 1, 2, 3 and 5 were accepted on staging. Before slice 4 the agent found that revision 0.6's slice 4 misnamed one design item. The design's FOMO 02 is a count of today's opens ("วันนี้มี 12,450 คนเปิดดวงแล้ว"), for which no data exists. The free-use message belongs to FOMO 01's strip under the greeting, whose main text is "เซียมซีฟรีของวันนี้ยังไม่ได้เสี่ยง · หมดเที่ยงคืน". The engine's free daily use is one pool for a FREE member: one use a day across the cards, เซียมซี and the phone reading, reset on the Thai day. PLUS has ten a day and PRO no limit. The owner took the agent's proposal: "โอเค เอาตาม ก ข ค เริ่มเลย".

- Slice 4 builds the orange เซียมซี message on FOMO 01's strip and FOMO 12's ฟรีวันนี้ badge, both from the free-use pool, for FREE members only.
- The strip shows one message at a time: the orange time-limited one before the green check-in one, as the design ranks them. It does not rotate.
- FOMO 02 leaves slice 4 and joins FOMO 03 below, waiting on a count of today's opens.

## Revision 0.8 (owner, 2026-11-30)

Slices 1 to 5 were accepted on staging. The owner chose not to release yet: home is finished first and then released once ("ยังยังไม่ไป prod , เราจะทำให้เสร็จก่อนแล้วค่อยไปทีเดียวครับ"). What home still lacks is recorded in `memory/events/2026/11/30/20261130T115234_mumate_home_v3_remaining_scope.yaml`. The owner took the agent's proposal to go through four of those items one at a time, starting with แชร์ให้เพื่อน. The agent found that the app already has the share card, the friend's page and the referral link. The entry under "Not yet sliced" was wrong to say they were missing. The owner took the agent's five points for the share ("เอาตามนั้น").

- Slice 6 puts แชร์ให้เพื่อน on the fortune card with the existing share system.
- The release becomes slice 7.

## Revision 0.9 (owner, 2026-11-30)

Slice 6 was accepted on staging. The next item the owner took up was FOMO 01's five-element goal message ("อีกแค่ 1 ธาตุก็ครบ 5 รับ 1,000 QI"). The agent found that the engine's missions board already carries the goal (`/api/missions` `goals.element`). It counts friends who signed up through the member's invite, by each friend's own element, and pays +1,000 QI once at five. The owner took the agent's four points: when it shows, the wording, its colour and place in the strip, and where it leads ("เอาตามนั้น").

- Slice 7 adds the goal message to FOMO 01's strip.
- The release becomes slice 8.

## Revision 1.0 (owner, 2026-12-01)

The owner held production until every FOMO position in the design is covered, because FOMO sits on pages besides home ("ยังขึ้น prod ไม่ได้หรอก ... เรามี ข้อความ FOMO หลายตำแหน่ง นอกจาก หน้าแรก"). `design/FOMO-INVENTORY.md` maps the design's sixteen positions to the code. The owner parked the shop (09) and the chat timer (14) and chose to walk one set at a time ("เคาะทั้งหมดไว้ก่อนละ แต่เราจะเดินทีละ ชุดงาน").

- Each set is one slice, tested on staging with the owner's own account only, the push too.
- 05 shows to paid members only. 02 shows the real count. 03 and 16 are built to work first and adjusted after the team decides: 03's friend activity and 16's reward amount.
- Production waits until the sets are done and the team has tested on staging. The release becomes slice 13.

## Revision 1.1 (owner, 2026-12-01)

Slice 8 was accepted on staging. The owner took the agent's four points for slice 9, now in its file ("เอาตามนั้น เริ่มเลย"), and `bazi-sft-dataset` joins for its engine read.

## Revision 1.2 (owner, 2026-12-01)

Slice 9 was accepted on staging. The owner took the agent's five points for slice 10 and chose which days get the push's avoid line, now in its file ("เอาตามนั้น เริ่มเลย").

## Revision 1.3 (owner, 2026-12-01)

The owner gave the friend link to the agent and took its four points for slice 11, now in its file ("เอาตามนั้น เริ่มเลย").

## Revision 1.4 (owner, 2026-12-02)

Slices 11 and 12 were accepted on staging; production stays held ("ยังไม่ปล่อย prod"). The agent audited all work against the 2026-11-24 meeting and the Figma file (`memory/events/2026/12/02/20261202T121521_mumate_home_v3_meeting_and_figma_audit.yaml`) and listed seven items it can build without the team. The owner took them all and asked for them finished with tests, using computer use and Figma as needed ("ทำ 1 - 7", "ของส่วนที่ไม่ต้องรอใครก่อนให้เสร็จ พร้อม test เลย").

- Slices 14 to 18 are those items, each checked on staging. The seventh, the staging check of 03 and 13's positive cases, closes slice 11's unresolved item and is not a slice.
- The release stays the last slice.

## Revision 1.5 (owner, 2026-12-02)

Slices 14 to 18 were merged and checked on staging. The owner asked why the Figma Friends page (meeting item 3) could not be finished, and the agent listed what needs no team and what needed his word. He settled the four open points, all on the agent's recommendation, and told the agent to build it ("เดี๋ยวผมเคาะแล้ว ผมจะให้คุนทำเลย"):

- The friend page's love and work pair-reading buttons use the existing pair-reading quota and prices; no new 10 QI price.
- Reading a friend's own chart (meeting item 2): 30 QI once per friend, after which it opens again for free. Free members get 0 friends included, Plus 3 and Pro 10. A friend who signed up through the member's link is free for both and not counted (Q9, Q10).
- In-app friends see each other's element, birth day and month, and match by default. Birth time and the chart are never shown. Each member can hide their reading from one friend, and that friend then sees ส่วนตัว. There is no accept/decline friend request yet.
- รายงานพฤติกรรม is stored in the database for the team to review in bdash; the other side is not told.

Slices 19 and 20 carry them, before the release.

## Revision 1.6 (owner, 2026-12-03)

Slices 19 and 20 were accepted on staging. The owner answered the agent's eleven points on slices 14 to 18, item by item:

- He kept the Figma choices: no shop link on the expired popup, and the good-day push on by default for every member with a device.
- Course-finished screen: ใช้เวลา and สิ่งที่ปลดล็อก stay out.
- Friends list: the match is from the newest love reading only, until the team says otherwise.
- Not seen on staging: the expired popup is accepted from tests.
- The agent finishes a course on staging so the course-finished screen is seen for real.
- Three fixes go into slices 17 and 18:
  - the caution push is skipped on a day the morning push already carried the avoid line;
  - the caution push shows only a teaser on the lock screen;
  - a blocked member no longer shows in the notification centre.

Once those are checked, the five slices pass ("ทำเลย", "แก้ไปเลยครับ แล้วให้ผ่านไปเลย").

He added one more item: the popup artwork no longer waits for the artist. The agent exports it from Figma and builds it, where it needs no decision of his ("ภาพที่รอเซิน ทำไม่ต้องรอแล้ว คุน export จาก figma มาแล้วเอามาใช้ และ implement ได้เลยถ้าไม่มีอะไรที่ผมต้องตัดสินใจแล้ว"). Slice 21 carries it, before the release.

## Revision 1.7 (owner, 2026-12-03)

Slices 14 to 21 were accepted on staging. The owner then turned to the ถามซินแส chat. Its bubble prints the AI's answer as raw text, so markdown such as `* **ช่วงบ่าย:**` shows on screen. He chose to fix it on the screen only and to leave the engine alone ("ทำฝั่งหน้าจออย่างเดียว"). Of four rendered designs he picked D, a full-width answer card ("แบบ D ok เลย"). He then reviewed it across every scenario and accepted it, together with the mascot collapsing once a chat has turns ("ผ่านแหละ เอาตามนี้"). He asked for it on staging before the release. Slice 22 carries it, before the release.

## Revision 1.8 (owner, 2026-12-05)

The owner passed the release decisions D1 to D8 to the team. He told the agent to fix the three chat findings and to put them on staging ("แก้ทั้งสามข้อ ... ขึ้น staging ไปเลยครับ"). The findings are:
- the engine's phone extractor misses 10-digit mobile numbers;
- triage routes a good-day question to the card reading;
- the reminder chips show for any question that says "มงคล".

He also reported that profile photo uploads fail on production even for small pictures, and asked the agent to find the cause, fix it and put it on staging ("ถ้า research แล้วหาเจอ แก้ไปเลยนะ ... ขึ้น staging ไปเลย"). Slice 23 carries the chat fixes and slice 24 the upload, both before the release, which carries them to production.

## Revision 1.9 (owner, 2026-12-07)

The team asked, through the owner, for home's blue fortune card to fit the first screen on most phones. They suggested removing the seven-day strip and shrinking the grade box. The agent measured the card on staging: those two changes alone fit large phones only. It rendered samples A to C on the real page. The owner then proposed D:
- the team's two changes;
- the suitable and avoid lines stay where they are;
- the header and text sizes follow the screen width;
- on a narrow screen "สวัสดีคุณ" is dropped and "ธาตุของคุณคือ" shortens to "คุณธาตุ";
- a wide screen keeps today's header.

He picked it after seeing it rendered ("เอาแบบ D"). Slice 25 carries it, before the release. It removes slice 5's strip from home.

## Revision 2.0 (owner, 2026-12-08)

The owner answered most of the release decisions himself on the agent's lean (record 20261208T084637), and told the agent to start the code they need ("เริ่มเลย"). Slice 26 carries two of them before the release:
- D1: an in-app friend's reading drops the engine's ดิถี line, which names the day stem, a piece of the chart that in-app friends do not see. A friend the member typed in keeps the line, shown bold, without raw ** marks.
- D5: the Limited time popup names the package it sells, as a small line under its headline.

D3 keeps the popup as built: once per app open. D4 is not in slice 26. The agent's lean, a source on the checkout link kept with the purchase, turned out larger than it said: no payment row has a source field and the payment pages carry no analytics, so it needs a migration and a change in the payment lane. Purchases already record their discount code, so a code used only by the popup counts the popup's sales without new code. The owner chooses.

## Revision 2.1 (owner, 2026-12-10)

The owner settled the rest of the release decisions (records 20261210T051929 and 20261210T052129, and "เอาตามคุน ... นอกนั้นเอาตามคุน"):
- D8: friend reading opens with the release at 30 QI a reading, as the code already charges.
- D2: the Limited time popup sells Mumate Pro monthly (V2_PRO_MONTHLY, ฿199) at ฿99. The code takes a flat ฿100 off that package only, is good for 14 days from the release, and once per member. The owner may move its end date later; that is one change to the code's end date on production, on his word, with no code change.
- D4: the popup's sales are counted by that code, which only the popup carries. No source field and no change in the payment lane.
- In-app friends: the agent found on staging that the engine also writes chart labels in Thai only, such as "มะโรง×จอ". The owner took the agent's lean: an in-app friend's reading drops every bold label, not only those naming a stem or ดิถี. Slice 27 carries it, before the release.

## Revision 2.2 (owner, 2026-12-10)

The owner wants GA in place before the release ("ก่อนขึ้นผมอยากจะติด tag GA ให้เสร็จเรียบร้อยเลยแล้ว เราค่อยขึ้น"). The agent read the 24 November minutes (item 4), the live GTM container and GA4 (record 20261210T055909): GTM forwards only login, sign_up and consent_update; "(not set)" is the page title, missing on six pages; home v3's new parts send nothing. The owner took every lean ("เอาตามคุนทั้งหมด"). Slice 28 carries it, before the release:
- GA counts the popup's views and buy taps; purchases are counted from the popup's discount code in the database, not in GA. No payment-lane change.
- GA only; an advertising pixel is not in scope.
- Key events: sign_up, promo_offer_buy and friend_reading_open.
- The agent works in the owner's GTM and GA through his browser, and asks before each GTM publish.

## Revision 2.3 (owner, 2026-12-10)

Before the release the owner asked for a code review of everything a promote would ship ("ทำ code review เพื่อสรุปว่า ณ implement ปัจจุบัน ของ staging ถ้าขึ้น prod แล้วจะไม่มี bug ที่ไม่คาดคิด"). Four reviewers read it and the agent checked each finding. The owner took the first step of the agent's proposal ("เอางี้ทำ 1 ก่อนแล้ว สรุปรายงาน อีกครั้ง"): fix the four defects that would reach members with the promote whatever the switches say, and five smaller ones, and put them on staging together with slice 28. Slice 29 carries it, before the release. The defects that only matter once the popup, friend reading or a push is switched on wait for his next decision.

## Revision 2.4 (owner, 2026-12-10)

The owner answered the five release questions. GTM is published now. The team staging test is dropped: neither the team nor he can do it, so member feedback after the release takes its place ("คนทดสอบ ผมว่าข้ามไปเลยดีกว่า ... เดี๋ยวรอ user feedback ละกัน"). The promote goes first with the popup, friend reading and the new pushes closed, and anything else that can be closed, checked on production and opened after is closed too ("ส่วนอื่นๆ ด้วยก็ได้นะ ถ้าปิด แล้ว ทดสอบ on prod แล้วค่อยเปิดได้ก็จะดีเหมือนกัน"). The checkout's plan length is corrected and the members with gender OTHER are counted before the release. What can wait waits. Slice 30 carries it and ends with the agent saying whether production is ready; the promote stays the owner's.

## Revision 2.5 (owner, 2026-12-10)

Home v3 is released (slice 13). The parts slice 30 keeps closed had no slice of their own, and the plan would have ended with them still closed. The owner added one: "เพิ่มเลย". It is slice 31, and it comes after slice 13, so it is now the last. It starts on the owner's word.

## Revision 2.6 (owner, 2026-12-10)

The team met three faults on production: the back button on the day page, the sliding banner on home, and home not scrolling to its end just after it opens. The owner put them ahead of slice 31: "จัดการกับ 3 cases นี้ก่อน แล้วค่อย ทำเพิ่ม หรือ เปิด feature". Slice 32 carries them to staging and, if nothing serious is found, to production; if something is, the agent tells the owner why first. Slice 31 stays the last.

## Revision 2.7 (owner, 2026-12-11)

The owner answered the questions that were left after the release (records 20261211T044627 and this revision's):
- D9, friend requests: build it now, review and test it, and let the next release carry it closed, so no time is lost; he may try it on staging first. Slice 33. Figma had drawn it already (page Notifications 55717:177576): signing up with a member's code raises the request, and accepting it means choosing what that friend sees.
- D10, reports of behaviour: a simple table in bdash, which one person the owner names reads each week. Slice 35.
- D14, the "อัพเกรด -50%" pill: it leads to the popup's ฿99 offer. Slice 34.
- D11 stays 30 QI, D12 stays love only, and D13 (FOMO 09 and 14) is cut.
- Friends in the app may open without telling members first, and the popup's 14 days count from the day it opens.
- The Manifest push and the morning push both stay; they do different work.
- The new-year page is the teammate's to finish. The ปีชง page waits for the planner.

Slice 33 starts now. Slices 34 and 35 follow it, and slice 31 stays the last.

## Revision 2.8 (owner, 2026-12-13)

Slices 33 and 34 were accepted on staging. The owner asked why the parts that work on staging are not opened at once. The agent answered that the review before the release found defects in each of them that only reach members once a part opens, and that slice 31 fixes each before it opens. The owner then said: "promote แล้วเริ่ม 31 ได้".
- The promote carries slices 33 and 34 to production closed.
- Slice 31 starts now, with the Limited time popup and the pill first. Slice 35 waits until the owner names who reads the reports, and may be done while slice 31 runs. Slice 31 stays the last.

## Revision 2.9 (owner, 2026-12-14)

Friend reading was opened on production for the owner's account only. He saw that the friend page does not look like Figma: it is the teammate's earlier page, with slice 20's price added. The agent rendered three samples on the real page, using real engine output for an invented friend. The owner chose design C for the state before a reading is opened: "C".
- Slice 36 rebuilds the friend page as in Figma, with design C before opening.
- Friend reading and the offer open to everyone only after slice 36 is on production. Opening them stays in slice 31, and slice 31 stays the last.

## Revision 2.10 (owner, 2026-12-14)

Friend reading and the offer are open to everyone. Before opening friends in the app, the agent found that slice 31's data step for going back a version no longer guards anything. It was written when going back would have reached the app from before 2026-12-10, which shows an in-app friend's birth. The rollback now goes back one step only, to a version that hides it, and every version on production since 2026-12-10 hides it. The owner dropped the step: "ตัดออก เปิดให้ผมก่อน".
- Friends in the app opens for the owner's account first, then for everyone on his word, like the other parts.
- Deploying an app older than 2026-12-10 by hand would show that birth again; that is recorded as a risk, not built.

## Revision 2.11 (owner, 2026-12-14)

The owner has no second account, so friends in the app cannot be seen with a real friend on his account. He asked to rely on code review and tests and release. The review found that opening it while friend requests stay closed makes every invite-code pair friends without asking either side, for good, and that the friend routes still leak a deleted friend's birth and every friend's birth province. The agent proposed one set and the owner approved all of it: "อนุมัติทั้งชุด".
- Friends in the app opens together with friend requests, after one fe change fixes the leaks, builds the two D9 rules and adds the remove sheet's line that a used free reading is not given back.
- For friends in the app and friend requests, review and tests stand in for seeing them on the owner's account.
- Approved ahead: migration 0047 on production while that change is a draft, its promote, IN_APP_FRIENDS_OPEN and FRIEND_REQUESTS_OPEN set to on, and pushing fe with --no-verify this round.
- The narrow double-charge window is accepted and watched. The pair cards keep no price; the staging test code stays.
- Part 4 follows: the host has no schedule for the morning fortune, good-day and caution-day pushes yet.

## Revision 2.12 (owner, 2026-12-15)

Every part of slice 31 is open on production. Before slice 35 the owner approved three points: "อนุมัติ 1 - 3".
- Slice 35's readers are the ones he named on 2026-12-13 (D10): he and the team members who can open bdash, not one named person. Slice 35 starts now.
- The workstream closes after slice 35: the closeout that delivers slice 31, still the last slice, is recorded once slice 35 is done.
- mumate-fe-db-resilience-001 and mumate-pay-signals-001, which overlap this lane on mootech-fe and bazi-sft-dataset, are paused, so this lane runs alone.

## Not yet sliced

These wait on new backend work, the teammate's work, or an owner decision. Each becomes a slice only on an owner decision.

- โหมดเซียน with the Sinse blocks, hidden by the team on 2026-11-09.

## Slices

- [1. Favourites box and the pin sheet](slices/1.md)
- [2. The fortune card as designed](slices/2.md)
- [3. FOMO from QI and check-in](slices/3.md)
- [4. FOMO from the free daily use](slices/4.md)
- [5. The seven-day strip on the fortune card](slices/5.md)
- [6. แชร์ให้เพื่อน on the fortune card](slices/6.md)
- [7. FOMO 01's five-element goal message](slices/7.md)
- [8. FOMO set 1: the check-in card header and the เซียมซี button](slices/8.md)
- [9. FOMO set 2: the rare เซียมซี stick and the calendar's golden day](slices/9.md)
- [10. FOMO set 3: today's open count and the morning push](slices/10.md)
- [11. FOMO set 4: friends in the app](slices/11.md)
- [12. FOMO set 5: course progress](slices/12.md)
- [14. Favourites saved to the account, and the popup's expired state](slices/14.md)
- [15. The course-finished screen](slices/15.md)
- [16. The friends list: element filter, private badge and match](slices/16.md)
- [17. Good-day and caution-day pushes](slices/17.md)
- [18. The notification centre](slices/18.md)
- [19. The Friends page as in Figma](slices/19.md)
- [20. Reading a friend's chart: allowance and price](slices/20.md)
- [21. The Limited time popup's artwork from Figma](slices/21.md)
- [22. ถามซินแส answers as a formatted card (design D)](slices/22.md)
- [23. Chat fixes: phone numbers, good-day routing, reminder chips](slices/23.md)
- [24. Profile photo upload accepts HEIC and converts before sending](slices/24.md)
- [25. The fortune card fits the first screen (design D)](slices/25.md)
- [26. Release fixes D1 and D5: no ดิถี line for in-app friends, the package on the popup](slices/26.md)
- [27. In-app friends: no bold chart labels at all](slices/27.md)
- [28. GA before the release: every app event reaches GA, page titles, home taps](slices/28.md)
- [29. Fixes from the review before the release](slices/29.md)
- [30. Ready for production: what stays closed, the checkout's plan length, GTM live](slices/30.md)
- [13. Release home v3 and FOMO to production in one promote](slices/13.md)
- [32. Three faults met on production: the day page's back button, the sliding banner, home's scroll](slices/32.md)
- [33. Friend requests, and choosing what a friend sees (built, kept closed)](slices/33.md)
- [34. The อัพเกรด -50% pill on home](slices/34.md)
- [35. Reports of behaviour in bdash](slices/35.md)
- [36. The friend page as in Figma (design C)](slices/36.md)
- [31. Open the closed parts on production, one at a time](slices/31.md)
