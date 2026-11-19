# Concept — "ปีมะแม 2570 กับเสี่ยวมู่" (draft for owner pick)

Owner direction, 2026-11-19: the page is ours to build in full, with the motion at full scale, MuMate's theme, assets and mascots, and grandeur equal to or greater than the reference. Entry points, share paths and QI code paths are ours too. The LINE broadcast is the team's. Staying close to the reference's structure is fine. Its art, wording and brand are not ours to copy.

## 1. What MuMate brings that the reference cannot

| Strength | Why it is grander |
|---|---|
| 60 chibi characters (12 animals × 5 elements) | Each of the member's four pillars appears as **their own character**: animal and element, for example เถาะ-ไม้. The reference shows one medallion per animal. |
| Fire goat already drawn: `characters/08_มะแม-ไฟ.webp` | The year 丁未 is a fire goat. Our hero is that character and needs no new species art. |
| เสี่ยวมู่ / เสี่ยวมี่ narrators | The member's chosen persona talks them through each scene, with speech bubbles and reactions. |
| Real AI chat | "Ask more" opens the chat with this year's context already loaded. |
| Saved profiles, family, compatibility | Members see results instantly, and can check the family without typing. |
| QI, referral, coupons, LINE OA reward | Opening, sharing and claiming all carry real rewards. |

## 2. Look

The world is MuMate's pastel sky (`bg/BG01.png`: soft sun, pink and lilac clouds). It turns into a **festival night** as the member scrolls. That transition is ours: the reference stays one red scene throughout.

- **Day (hero):** pastel sky, sun, three depths of clouds, the fire-goat chibi on a cloud, sparkles, and เสี่ยวมู่ peeking from the corner.
- **Dusk → night (scroll):** the sky gradient moves to deep sapphire `#1455A4` → navy `#0B305B`. Lanterns light up one by one. Lime `#E1FF00` sparks and fire red `#DC2727` mark the year.
- **Reveal moments:** gold foil and fire glow are used only at highlights (the year's glyph, the coin flip, the red packet), so festive red and gold stay special.
- **Type:** IBM Plex Sans Thai throughout, plus one display face for the year headline. The display face is to be chosen in samples.
- **Relations:** each relation has its own colour and line style. Clash: red, jagged. Harmony: lime and cyan, flowing. Harm or punishment: pumpkin, dashed.

Directions for samples (slice 3):

- **A. Pastel day → festival night.** This is the agent's lean: MuMate's world, with the contrast as the wow.
- **B. Red-gold festival in chibi style.** Closer to the reference, our characters on red and gold.
- **C. A hybrid,** if A and B each win different scenes.

## 3. Scene script

| # | Scene | Motion (see MOTION-KIT) | Beyond the reference |
|---|---|---|---|
| 1 | Hero: the fire goat on a cloud, the title "ปีมะแม 2570", one button | ambient layer: float, sway, breathe, particles, sheen, nudge | Mu peeks and waves; clouds at three parallax depths |
| 2 | Scroll: day → night, the goat shrinks into a 火 medallion, lanterns light, 丁未 appears with the Lichun time | scroll-scrub, sky gradient interpolation | Sky colour shift, lantern ignition sequence |
| 3 | Entry: members see their result instantly; visitors get a bottom-sheet form (date, time or "unknown", gender, place) | bottom sheet | Mu explains the form in one bubble |
| 4 | Four-pillar reveal: four "?" coins flip into the member's **own four characters** with life areas | glide, coin flip, thud, 230 ms stagger | Personalised characters, not generic medallions |
| 5 | Relation lines: from the 火 medallion to each pillar, coloured by relation, each lit in turn with Mu's line | line draw, spotlight | Relation colour language |
| 6 | Twelve-animal parade: twelve chibis circle the medallion; the member's animals jump out with their labels | orbit, pop | Characters, not coins |
| 7 | Social proof: "of N MuMate members, X% clash with this year" (counts only) | count-up | Our own members, no outside claim |
| 8 | Reading per pillar: opportunity, strengths, cautions, three actions, peak month, stars, "ask Mu more" | rise on enter, pills pop | Chat handoff with context |
| 9 | Year plan: four focus lines, save as image | card glow | ShareCard pipeline |
| 10 | Red packet: sender name, preview with four characters, send by LINE, link or image | medal pin, glow | QI gift tied to the referral code |
| 11 | Receiver: envelope with the Mu seal opens, QI coins burst, then their own reading | envelope choreography, coin burst | Real QI reward on open (owner sets amount) |
| 12 | Below: twelve-animal grid with detail overlay and deep links, FAQ, "check my family" | shared-element zoom, 3D turn | Family from saved profiles |
| — | In-app LINE browser | story-deck mode for short sessions | — |

## 4. Entry, share and QI paths

**Entry**

- Public URL `/v2/taisui-2570` (name to confirm), which keeps `utm_*` and `?code=`, and a per-share OG image.
- Inside the app: home banner, the clash tag on the Destiny screen, a chat suggestion chip, a push notification.
- A link for the team's LINE rich menu and broadcasts. We provide the link and the kit; they send.

**Access** (to confirm in slice 2): the agent's lean is a free teaser (four characters plus the year headline), with the full reading and plan after LINE login. LINE login offers the OA add with 100 QI, which already exists from team PR 956. Members skip straight to the full result.

**Share**

- **Red packet link:** `from=<name>`, plus the sender's referral code.
- **Images:** save the four-character card and the year plan.
- **Per pillar:** "send to people born in X".
- **Family check:** within the app.

**QI**

- Referral reward when the receiver signs up, using the existing rules.
- Campaign coupon codes. Ops makes batches of random codes with CSV export (Bazi PR 79). The page has a code field, and `?code=` fills it in. Claiming needs login, one use per member per code, through the existing `pages/api/coupon-redeem.ts`.
- Opening a friend's red packet: optional QI. This is a new rule; the amount and limits are the owner's numbers.
- LINE OA add: 100 QI, already live.

**Measure:** page open, form, result, login, OA add, code claim, share by channel, receiver open, receiver sign-up, joined by referral code and utm, with no member content.

## 5. Asset list

| Asset | Source |
|---|---|
| Fire-goat hero | existing `characters/08_มะแม-ไฟ.webp`, plus a cutout pose if needed |
| 60 characters for pillars and parade | existing `characters/` |
| Sky day and night, three cloud layers, sun, lanterns, 火 medallion, envelope with Mu seal, QI coin, sparkles | new, generated by the agent in MuMate's theme (owner, revision 0.3) |
| Mascot poses: wave, point, cheer | existing `mascot/` and `personas/`, plus a few new poses |
| OG images: page and per share | new, generated |

Motion assets (new, generated): lantern flame loops, sky shimmer, gold and lime spark textures, a coin-burst sprite and cloud drift layers. They are delivered as transparent sprite sheets, short WebP or WebM loops, or stills for CSS motion. Prompts and sources are kept with the pack so a piece can be regenerated in the same style.

Budget: every image WebP and sized per screen, loaded when needed, never precached.
