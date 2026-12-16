# MuMate — ปีชง 2570 ของคุณ (Tai Sui 2027)

**Workstream:** `mumate-taisui-2570-001`
**State:** active
**Execution lane:** taisui-2570
**Plan revision:** 0.17
**Execution phase:** 1
**Execution state:** executing
**Parallelism:** proposed


## Revision 0.17: open on production for the team to try (owner, 2026-12-16)

The owner: "โอเคงั้นเปิด บน prod ให้ทีมลองเลยก็ได้ครับ". The team is preparing a LINE broadcast and wants to check the page on production first.

- Slice 9 starts: turn TAISUI_2570_LIVE on and promote, so `https://bazichart.mumate.co/taisui-2570` answers. The app has no in-app entry yet (slice 8's home banner, Destiny tag, chat chip and push were not built), so until the broadcast only people holding the link reach it.
- The production app host is bazichart.mumate.co. mumate.co is a different site and must not appear in broadcast links.
- TAISUI_PRO_CODE stays unset until the owner names the code; without it the page sells Pro yearly at its list price.
- Slice 10's team trial notes, the campaign kit and the funnel readout after the first broadcast remain open; slice 9 closes after the broadcast.

## Revision 0.16: paused (owner, 2026-12-15)

The owner: "mumate-taisui อันนี้ก็น่าจะเสร็จแล้ว คุนดูแล้ว ปิดเลยถ้าปิดได้"

Not finished, so it cannot be closed: /taisui-2570 answers 404 on production, and slices 10 and 9 wait on the owner's production discount code (TAISUI_PRO_CODE), the release day and the PR that turns TAISUI_2570_LIVE on. No record since 2026-11-29. Paused; resume at slice 10. Nothing here is withdrawn; an owner decision reopens it.

## Goal and owner agreement

On 2026-11-19 the owner asked to study the Tai Sui 2570 page of Sesheta (sesheta.app/th/tai-sui) in depth, covering its flow, design and every motion, and to plan how MuMate could build its own. He then asked for a workstream for this page that keeps the detailed design findings where later talks can cite, reuse and extend them: "คุนอาจจะเปิด workstream เพื่อทำหน้านี้โดยเฉพาะให้หน่อยครับ แล้วเราเอา ข้อมูล designต่างๆ ที่เราเก็บข้อมูลมาได้อย่างละเอียด เก็บไว้ใน workstream เลย ... เปิด workstream เลยครับ".

The goal is a MuMate page that tells each person how the Year of the Goat 丁未 (starting at Lichun, 2027-02-04) touches each part of their life, from their own four pillars. It should make that worth sharing, and carry people into membership, the chat and the referral and QI loop. The page ships complete, with a campaign kit the team can broadcast from.

## Revision 0.2 (owner, 2026-11-19)

The owner set the direction: the LINE broadcast is the team's job, not ours. Ours is a complete page with full motion in MuMate's own form, plus the entry points, the share paths and the QI code paths. Staying close to the reference's structure is fine, but the page uses MuMate's theme, assets and mascots, and its grandeur must equal or exceed the reference. He said: "การใช้ broadcast ผมคิดว่าไม่ใช่เรื่องของเรา สิ่งที่เราต้องทำคือ หน้าที่สมบูรณ์ motion จัดเต็ม ในรูปแบบของเราเลยครับ และเตรียมทางเข้า และ ทางแชร์ ทางแจก code รับ qi ต่างๆ แล้วที่เหลือ ให้ ทีมเอาไปจัดการ boradcast ต่อเองครับ ... ใช้ theme ใช้ asset ใช้ mascot ของเรา ครับ และความ อลังการให้มากกว่า หรือ เท่ากับเขาเท่านั้นครับ".

Decided in the same talk: the agent drafts the reading content and the Sinse approves it; there is no fixed launch date, and the team chooses when to broadcast. The concept for the owner's pick is [design/CONCEPT.md](design/CONCEPT.md).

## Revision 0.3 (owner, 2026-11-19)

The agent may generate new assets, including backgrounds and motion assets, while keeping MuMate's theme, so the page feels new and as interesting as it can: "เราสามารถที่จะ generate asset ใหม่ๆ bg และ motion asset ใหม่ๆ ได้เลยนะครับ โดยยังรักษา theme เพื่อให้ เกิดความแปลกใหม่ และน่าสนใจขั้นสุด". That settles who produces the art pack (slice 6). Tools that spend paid generation credits are used after the owner confirms the volume.

## Revision 0.4 (owner, 2026-11-19)

The agent cannot draw raster art itself. Painted pieces therefore go to Codex, working from a brief the agent prepares in `design/ASSET-BRIEF.md`. The agent keeps the code-native pieces, prepares every piece for the web, and integrates it. The owner agreed to this split, asked for the workstream to be updated, and asked to see a preview of how the page will look. The preview is a sample for discussion. It is not committed, and its private link stays out of this public repository.

## Revision 0.5 (owner, 2026-11-19)

The owner picked look A and asked to keep it as built. He then confirmed all eight MuMate-only moments of preview C for the real page: "เก็บทั้ง 8 ข้อ". The moments are: the opening sky at the member's birth time, the four characters running in and acting out their relation, the receiver's compatibility with the sender inside the red packet, a shared wish-lantern sky, the year's element flowing into each pillar, twelve monthly lanterns, เสี่ยวมู่'s expressions following the result, and opening the packet by dragging the seal. The look and the moments are recorded in `design/PREVIEW-A.md`, `design/PREVIEW-C.md` and `design/CONCEPT.md`. Slices 4, 6, 7 and 8 now carry them.

## Revision 0.6 (owner, 2026-11-19)

The team reviewed preview C on a phone. The owner reported that the team accepts the structure and that only small changes remain, from the team's comments and his own: "โครงสร้งอ่ะ ทีม buy แล้วเหลือปรับนิดหน่อยตามความเห็นทีมและผมอ่ะ". Preview D makes those changes, and it is recorded in `design/PREVIEW-D.md`. The changes are:

- one guide button in เสี่ยวมู่'s bubble
- a stories-style progress bar
- short predictions in place of the relation chips
- a button after the member count
- a birth-date sheet for visitors
- less clutter on the phone

The owner then split the build: "ส่งให้ codex ทำส่วน ui ต่อ แล้วเรา ทำ ส่วนกลไก". After seeing D, he said to record it: "บันทึกแผน 0.6".

- **Codex builds the UI:**
  - every scene, its motion and the guidance, in `mootech-fe`
  - its source is look A, the eight C moments and D's changes (`design/PREVIEW-A.md`, `PREVIEW-C.md`, `PREVIEW-D.md`), with `CONCEPT.md` and `MOTION-KIT.md`
  - it also paints the art pack, as in revision 0.4, and places it in the page
- **The agent builds the mechanics:**
  - the engine (slice 4)
  - the data the page reads, and the routes behind the form, the red packet, sharing, referral, coupon codes, the wish-lantern count and analytics (slice 8)
  - it reviews Codex's UI against the contract and the preview recipes
- **The contract between the two** is written in slice 2. It names:
  - the data each scene needs
  - the actions the UI calls
  - the events it sends
  - the files each side owns

  Codex and the agent never edit the same files.

## Revision 0.7 (owner, 2026-11-19)

The owner confirmed the summary of open decisions and answered each one:

1. **Access gate:** as the agent leaned. The four characters and the twelve-animal view are free. The full reading, the twelve-month lanterns and the year plan come after LINE login, which offers the OA add for 100 QI (already live). Members with a saved chart see the full result at once. Visitors give no birthplace; it defaults to Thailand (UTC+7).
2. **Red packet QI:** "ช่วยจำกัดไม่ให้ ปั้มหน่อยที่เหมาะสม". The agent sets limits that stop pumping. No new QI amount is invented: the receiver's reward is the existing referral reward on a real new sign-up, with the agent's caps on top (slice 8).
3. **Wish lanterns:** wish text is not stored; only the lantern count is kept.
4. **Path:** one public page at `/taisui-2570`, used by the broadcast, posts and every in-app entry, told apart by `utm_*`; `?code=` prefills a coupon.
5. **No Codex:** "ทรงนี้ได้แล้ว ไม่ต้องให้ codex ทำละ คุนทำได้เลยมันสวยแล้ว". The agent builds the UI from preview D as well as the mechanics. The art is what the preview uses: the existing MuMate characters, mascots and BG01, plus the code-drawn pieces. No painted pack is made, and `design/ASSET-BRIEF.md` stays only as a reference.
6. **Parallel work:** "ทำพร้อมงานอื่นได้เลยครับ". This lane runs alongside the other MuMate lanes on `mootech-fe` and `bazi-sft-dataset`, on its own topic branches.

He asked for the team to try the real path on staging once it is built, and to release to production later, together with a friend's update: "ทำเสร็จแล้วให้ทีมลองง path จริงสักรอบได้หรือเปล่าครับ บน staging ? แล้วเดี๋ยวพร้อมค่อย deploy ... ถ้าทุกอย่างพร้อมแล้ว ลุยได้เลยครับ". Revision 0.6's split and its contract for Codex are superseded; `design/CONTRACT.md` becomes the data shape the page reads from the engine and the routes.

## Revision 0.8 (owner, 2026-11-19)

The owner set the red-packet amount himself: "จำนวนชี่ ต้อง vary ไม่เกิน 5 - 10 อ่ะคับได้ป่ะ แบบนั้น". A member who opens a red packet gets a random 5 to 10 QI. This replaces the "no new QI amount" reading of decision 2 in revision 0.7; the caps against pumping still apply (slice 8, `design/CONTRACT.md`).

## Revision 0.9 (owner, 2026-11-20)

The team's staging trial and the Sinse found that the page reads the year the wrong way. The page calls every relation "ชง", and it misses reactions the Sinse reads, because its relation layer took the engine's hour-rectification classical tables instead of the Sinse's own tables, which the engine already holds. The findings are in [design/SINSE-REACTIONS.md](design/SINSE-REACTIONS.md).

The owner approved the proposal there ("อนุมัติครับ"):

1. Replace the year relation layer with the Sinse's method (reaction × position × element role to the day master), read from the engine's own tables.
2. Key the content by reaction and position, using "ชง" for 冲 alone.
3. Make the wheel show every animal the member holds.

In the same message he made the page **mobile first**: most people use it on a phone, so the design, motion and gestures are built for the phone first ("ผู้คนส่วนใหญ๋ไม่ได้ใช้ ใน web ครับ แต่เป็น mobile ผมคิดว่าเราควรจะต้อง design ให้ mobile first ครับ และ motion , gesture ต่างๆ ต้องเน้นไปที่ mobile"). He also asked for:

- a fresh look at the reference for what to improve and what was missed
- a new preview to see
- the rework on staging for him to try

This is slice 10. The Sinse's open questions stay his to answer: the เฮ้ง naming, the good-side relations, Goat meeting Goat, how months are judged, and the plain words shown to visitors. Until he answers, the agent drafts and the page keeps its draft label.

## Revision 0.10 (owner, 2026-11-20)

The Sinse tried staging and said the chart is right, but "อ่านไม่ค่อยรู้สึก น่าจะเป็นที่ design มันเยอะไป". He also asked for the knowledge of ฮะ: 午+未 makes fire, and 卯 with 未 (the wood vault) makes wood. The owner then made five decisions for slice 10:

1. **Layout A.** He picked it from a playable sample ("เอา A นะ"). The answer comes first: one line for the year and one plain line per pillar. The 8-character chart folds under "ดูแบบซินแส".
2. **ฮะ on the wheel.** It is drawn as a link from the goat to the reader's animal, and judged against the reader.
3. **Plain Thai first.** "เน้นไปที่ภาษาคน … ไม่เอาภาษาซินแสเยอะเกินไป และถ้าไม่มีที่ลงให้เอาภาษาคนเป็นหลัก". The Sinse's terms stay inside the fold.
4. **Engine first.** "ทุกอย่างที่เราทำในหน้านี้ ต้อง เชคก่อนอ่ะว่า มีใน engine ให้ใชหรือเปล่า แล้ว เราหยิบออกมาถูกหรือเปล่า". The audit is [design/ENGINE-AUDIT.md](design/ENGINE-AUDIT.md).
5. **Fix through the engine, untouched.** He confirmed the fix only calls the engine correctly, with no engine or calculation change ("แค่นำมาใช้ให้ถูก"), and asked for it on staging ("เริ่มแก้ไข ได้ update workstream แล้ว push staging เลยครับ").

The Sinse is shown where results change: ภาคี of 亥 with 未, good-or-careful by 用神, and which of the engine's two transform rules fits a year that comes in.

## Revision 0.11 (owner, 2026-11-23)

The design team tried staging on a phone and the Sinse checked the four-animal scene. Both are recorded in [design/TEAM-REVIEW-2026-11-22.md](design/TEAM-REVIEW-2026-11-22.md). The owner approved the whole proposal there ("โอเคผม อนุมัติ ครับ ลุยได้เลยครับ … deploy ขึ้น staging เลยนะครับ"):

1. **Year, then months.** The year is a page of its own and ends with a down arrow to the months. The months are a page of their own with ‹ › arrows as well as the swipe.
2. **Share and buy.** The wish lanterns go. The LINE send lives only on the share card; the dock shows only before a reading and for a visitor's login.
3. **A shop block** under the share card: a เสี่ยวมู่ discount and a personal Planner. Prices, codes and the Planner's order channel stay open until the owner sets them; until then the block shows no price.
4. **A shorter fold.** "ดูแบบซินแส" keeps the chart and its caption only.
5. **A plain fire line** worded from the role and 用神 that bazi sends.
6. **Every reaction in the four-animal scene.** Each pillar's caption names every reaction bazi sends for it, by position, and the ผั่ว names the year character it really meets.

## Revision 0.12 (owner, 2026-11-23)

The owner tried the 100 QI claim on staging and chose how it should feel and where it leads. The samples and the reasons are in [design/TEAM-REVIEW-2026-11-22.md](design/TEAM-REVIEW-2026-11-22.md), section "the 100 QI moment". He asked for it on staging ("update workstream แล้วทำลองของจริงเลยดีกว่า … ขึ้น staging ไปเลยครับผม"):

1. **A celebration for the 100 QI.** A bottom sheet with เสี่ยวมู่ above it, confetti, Qi coins and a count-up to +100 replaces the small paid toast. It shows only when bazi has just paid. Its main button sends a red packet through the share card's LINE send, and its second button scrolls to the year.
2. **The deeper reading goes to เสี่ยวมู่ first.** The sheet's text link, a strip at the end of the year page and the shop's เสี่ยวมู่ card open the chat. The chat already sells once the QI runs out. "ดูแพ็กเกจ" stays as a small link for people who know MuMate. A member whose chart was typed, not saved, goes to registration instead, because the chat needs a saved birth.

## Revision 0.13 (owner, 2026-11-23)

The owner tried the page on staging as a member who was not logged in ("ทำเลย"). Two things went wrong:

- After LINE login he saw the home page and was then bounced back to the page. The login callback stays `/v2`, and home drew itself before it sent him back.
- He had already claimed the 100 QI, so nothing was paid, and nothing told him so.

He approved two fixes:

1. **No bounce.** While the page's return marker is set, home shows a loading screen ("กำลังพากลับไปหน้าปีชง") instead of itself, and then sends the member back. A member without a chart still goes to registration.
2. **Say it when the 100 QI was already claimed.** Right after a login started on the page, an "already" answer opens the same bottom sheet, without confetti:
   - "คุณรับ 100 ชี่จากการแอด LINE ไปแล้ว"
   - "สิทธิ์นี้ได้ครั้งเดียวต่อคน · ส่งอั่งเปาให้เพื่อน เพื่อนเปิดซองได้ชี่ 5–10 ชี่"
   - the two buttons, "ส่งอั่งเปาให้เพื่อน" and "อ่านคำทำนายเต็มของฉัน"

   It does not open on a later visit.

The red packet pays only the friend who opens it (5 to 10 QI, bazi `features/taisui/rewards.ts`). The sender gets nothing, and the sheet promises the sender nothing. Whether to reward the sender is the owner's to decide later.

## Revision 0.14 (owner, 2026-11-24)

The team meeting of 2026-11-24 reviewed the staging page; [design/TEAM-MEETING-2026-11-24.md](design/TEAM-MEETING-2026-11-24.md) records what it asked. The owner answered the agent's questions: the 50% offer is the Pro package, the Sinse chart goes, and the release date will follow. He asked for samples before any change to the real page ("ทำตัวอย่างมาให้ดูยังไม่ต้องแก้จริง ขอดู artifact ก่อน").

1. **Cut the Sinse chart** under the year answer.
2. **Two ways on from the member count.** The count says the reader is one of the MuMate family, and offers **อ่านแบบย่อ**, which goes on through the page, and **อ่านแบบเต็ม · Pro ลด 50%**, which glides to the shop.
3. **The shop sells Pro first.** Its first card is the Pro package at 50% off, linking to checkout with the package and the owner's code; the Planner stays below. เสี่ยวมู่ leaves the shop; the 100 QI sheet and the cards keep their links to the chat.
4. **Every part ends with a way on**, and the months end with a way to the shop; a reader who does not buy goes on to the red packet.
5. **A short page before LINE login**, saying why to log in.
6. **A plainer page for older readers**: larger text, less on each screen.

Nothing reaches the real page until the owner picks from the samples.

## Revision 0.15 (owner, 2026-11-28)

The owner listed who reaches the page and set a flow for each. The goal is more new members and more paying ones ("สำคัญคือได้ สมาชิกใหม่มา กับ คนจ่ายเงินมากขึ้น"). The page fits what it shows to the reader: "อันไหนไม่ต้องขายก็ไม่ต้องขึ้นมา ปรับให้ตรงกับ user".

1. **A visitor from a red-packet link logs in first.** The opening asks for LINE login to open the packet and get 100 QI, with a quiet "later" that keeps today's free path. Login from this page asks LINE to show the add-friend screen in full (`bot_prompt=aggressive`, for this login only). The visitor comes back to the page, not to registration: the page takes the birth and saves it to the account through the same write registration uses (`/api/v2/birth-chart`). Surname and @name are skipped; the member sets them later. Every login button on the page goes this way.
2. **The page knows the member's level.** A Pro member sees no Pro offer: the claim, the red packet, the share card and the Planner. A Plus member sees Pro at 50% off as an upgrade; checkout already says that the Plus time left ends. A free member sees the Pro offer as today.
3. **A member whose profile has no birth** enters it on the page, and it is saved to the account. The page never overwrites a saved birth.
4. **A member logged in with Google** is told so, and is asked to link LINE to the same account first (`/api/auth/link/start/line`, back to this page), then to log in with LINE to claim. A LINE login before the link could make a second account.
5. **A packet that cannot pay** says why and offers a way on: the reader's own packet, one already opened, or today's limit reached.
6. A visitor's typed birth stays in the tab. A member's lives in the account.

Nothing reaches the real page until the owner picks from the samples.

## Design kit (reusable)

The findings are kept in `design/` so that any later page can reuse them, not only this one:

- [design/REFERENCE-SESHETA.md](design/REFERENCE-SESHETA.md): what the reference page does, scene by scene, with measured motion values, design tokens and growth mechanics.
- [design/MOTION-KIT.md](design/MOTION-KIT.md): MuMate's own motion recipes drawn from that study, including easing tokens, the timing ladder, scroll-scrub, the envelope choreography and reduced-motion rules.
- [design/MUMATE-INVENTORY.md](design/MUMATE-INVENTORY.md): what MuMate already has (engine tables, art, share, referral, chat) with source paths, what is missing, and the decisions that are open.
- [design/CONCEPT.md](design/CONCEPT.md): the MuMate concept, covering the look, the scene script, the entry, share and QI paths, and the asset list.
- [design/ASSET-BRIEF.md](design/ASSET-BRIEF.md): the brief Codex works from for the painted pieces.
- [design/PREVIEW-A.md](design/PREVIEW-A.md), [design/PREVIEW-C.md](design/PREVIEW-C.md) and [design/PREVIEW-D.md](design/PREVIEW-D.md): how the picked look, the eight moments and the team's phone changes were built in the previews.

Reference screenshots are copyrighted third-party images and stay out of this public repository, in `.assets/mumate-taisui-2570/reference-shots/` (gitignored).

## Project links

| Project ID | Role |
|---|---|
| `mootech-fe` | The page, motion, share card, entry from the app |
| `bazi-sft-dataset` | Four-pillar relations with the year, peak months, annual stars, content lookup |
| `ciel-os` | Plan, design kit, decisions and closeouts |

## Boundaries

- Learn from the reference's flow, pacing, easing and growth loop. Its structure may stay close (owner, revision 0.2), but its art, wording and brand are not copied.
- Reading content and star rules are the Sinse's to author or approve; the agent may draft, never publish unreviewed.
- Copy, art direction, reward amounts and the access gate are the owner's decisions. The broadcast and its timing are the team's.
- Performance: images on demand and sized per screen, nothing large in the service worker precache (lesson of mumate-fe-db-resilience-001 slice 6).
- No member content in logs, analytics or social-proof numbers; counts only.
- Every UI slice starts with rendered samples on the real page for the owner to pick, and the whole flow is designed before pages are built. For this page the samples were previews A, C and D, which the owner accepted (revision 0.7).
- Production release is the owner's call, after the team has tried the staging page and the Sinse has approved the reading content.

## Slices

- [1. Study the reference and keep a reusable design kit](slices/1.md)
- [2. Concept and the whole flow](slices/2.md)
- [3. Rendered samples for the owner to pick](slices/3.md)
- [4. Engine: the year against all four pillars](slices/4.md)
- [5. Reading content approved by the Sinse](slices/5.md)
- [6. Art pack in MuMate style](slices/6.md)
- [7. The page with full motion](slices/7.md)
- [8. Entry, share and QI paths](slices/8.md)
- [10. The Sinse's reactions and a mobile-first pass](slices/10.md)
- [9. Release and hand the campaign kit to the team](slices/9.md)
