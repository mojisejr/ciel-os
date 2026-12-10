# Reference study — Sesheta "ปีชง 2570" (sesheta.app/th/tai-sui)

Studied 2026-11-19 in the desktop app's browser at 375×812 (phone), with one synthetic birth: 15 Mar 2533 (1990), 08:30, male, Thailand. Values below were read from the page's own stylesheets and inline script, not estimated from video. Screenshots (35, in capture order) are in `.assets/mumate-taisui-2570/reference-shots/`, gitignored and not for publication.

This file records what the reference does so MuMate can learn from it. It is not a spec to copy: art, wording, brand and the exact scene order stay theirs.

## 1. Flow, scene by scene

| # | Scene | What happens | Shots |
|---|---|---|---|
| 1 | Hero | Gold paper-cut goat before a full moon, red lanterns, clouds, drifting gold dust; one button "open your reading", note "free, birth date only" | 01–02, 13 |
| 2 | Scroll story | The screen stays pinned while scrolling: goat shrinks into a medallion, lanterns fly up and fade, a dark veil rises, the year's stem and branch 丁未 appear with "the year starts at Lichun 4 Feb 2570 08:46" | 14–15 |
| 3 | Form (bottom sheet) | Day / month / B.E. year, birth time, gender, birthplace (sets timezone: Thailand, Singapore, KL, Penang, JB, Kuching, KK, Hong Kong, Jakarta, Sydney, other), "don't know birth time" (then three animals) | 03–05 |
| 4 | Four-pillar reveal | Page glides back to "your four animals"; four "?" coins flip one by one; each pillar labelled with its life area (year: society and elders · month: work, business, parents · day: self and spouse · hour: children, staff, investment) | 06–09, 18 |
| 5 | Spotlight | Lines from the medallion to the four pillars; each pillar is lit in turn with a caption | 16 |
| 6 | Twelve-animal wheel | The twelve animals ring the year medallion; the member's animals pop out with a relation label (e.g. half three-harmony) | 17, 19–20, 22 |
| 7 | Social proof | "About 27% of 103,791 charts relate to the clash this year" (their claim; unverified); "your chart is not in this group" | 21 |
| 8 | Reading per pillar | Headline, opportunity, strengths with the relation name in Thai and Chinese, cautions with the star list, "do these 3", peak month for half three-harmony, LINE send to people of that animal, star glossary, sources, ask-the-goddess link | 10–12 |
| 9 | Year plan | Four focus lines (one per life area) and "save this plan as an image" | 23 |
| 10 | App funnel | Ask the goddess in the app; sign up free to see your element | — |
| 11 | Red packet share | Name field, preview card with the four medallions, send by LINE / share link / save image; link carries `from=<name>` and `s=<share code>` | 24–25 |
| 12 | Below | Twelve-animal grid (tap opens a detail overlay with deep link `#z-ox`), FAQ for search, "check the whole group, who clashes", family readings | 33–35 |
| — | Hidden path | Red envelope that opens on tap, then an Instagram-style story deck of 8 cards. The code is on the page but the normal submit path no longer calls it; it was opened locally to study the motion | 26–32 |

Submit path in their script: validate → compute → close sheet → `revealMine()` → glide and flip coins → story scenes. Visitors from a shared link are tracked as a chain (`s` parent code, an `open` and a `read` event per visitor).

## 2. Motion catalogue (measured)

No animation library: 18 CSS keyframes, CSS transitions, about 9 `requestAnimationFrame` sites, 3 IntersectionObservers and scroll listeners. Images are layered WebP. A global `prefers-reduced-motion: reduce` rule turns every animation and transition off, and a `still` flag in script skips glides and staggers.

### Ambient (loops, slow and small)

| Name | Effect | Duration / easing |
|---|---|---|
| glow | moon light opacity 0.75 ↔ 1 | 6 s ease-in-out, infinite |
| bob | hero animal floats 6 px | 5.5 s ease-in-out |
| sway | lanterns rotate ±0.8° | 7 s ease-in-out |
| dRise + dTw | 50 dust specks rise bottom to top with a ±6 px zigzag, plus a 2.83 s twinkle | 20–53 s each, linear, varied so nothing syncs |
| foil | gold gradient text slides back and forth | 7 s ease-in-out |
| sheen | light bar sweeps the gold button (moves only between 55% and 85% of the cycle) | 3.6 s |
| nudge | envelope button tilts −1.5° then 1.2° with 2% scale, only in the last 12% of the cycle | 4.5 s |
| cue | scroll arrow drops 6 px and pulses | 1.8 s |

### Scroll-scrubbed hero

- `header.hero` is 7,146 px tall; inside it a `stage` the height of the screen (812 px) stays pinned. A scroll handler maps progress to segments (`seg(p, a, b)` → 0..1) and writes inline transforms per layer.
- Measured at scroll offsets: 0 → 700 px goat scale 1 → 0.54 and up 210 px, lanterns up 114 px and to opacity 0, veil to 0.96; by 1,400–2,100 px goat ≈ 0.23 as a medallion; around 3,600–5,200 px the twelve-animal wheel; around 6,300 px the stat block scales 0.92 → 1 and fades in while the medallion fades out.
- After the form: a hand-written easeInOutQuad glide scrolls to the reveal; any wheel, touch or key input cancels it. Coins flip one by one, 160 ms start plus 230 ms per coin, from the hour pillar to the year pillar.

### Interaction motion

| Element | Values | Feel |
|---|---|---|
| Bottom sheet | transform 0.45 s `cubic-bezier(.2,.8,.2,1)`; drag disables the transition | fast rise, soft landing |
| Scene enter | observer adds `.in`; children `rise` 18 px with fade, 0.7 s same curve | content surfaces |
| Coin hit `thud` | 0.5 s: down 6 px, scale 0.965, −0.7°, back past centre, settle | weight, a coin set on a table |
| Stamp / pill pop | 0.36 s `cubic-bezier(.3,1.4,.4,1)` with a `--d` delay | overshoot, playful |
| Animal detail overlay | shared element from the grid tile to centre 0.8 s; prev/next 3D `rotateY ±120°` 0.7 s; body fade 0.55 s | turning a coin |
| Medals into share card `medfly` | 0.72 s: from −140 px, scale 1.9, −14° → 0.92 and 3° at 68% → 1.03 at 84% → rest; staggered | pinning a medal |
| Share card `cardglow` | one gold ring pulse 1.1 s, starting at 1.5 s | "ready to share" |
| Toast | opacity and transform 0.25 s | — |

### Red envelope (hidden path)

1. Idle: the seal emits a ring (inset gold, ring grows 0 → 16 px and fades), 1.6 s loop.
2. Tap: seal pops away with a back-ease `cubic-bezier(.5,-.4,.6,1)` 0.35 s; the flap rotates open 0.75 s `cubic-bezier(.6,0,.25,1)` and swaps z-index at 0.38 s so it ends behind the card; the card slides up 1 s; light rays burst 1.6 s; 14 gold flakes fall 2.2 s, each with random left, x drift and rotation; `navigator.vibrate(25)`.
3. After 3 s the story deck opens by itself; a skip button is always there.
4. Deck: progress bars per card; tap right for next; a long card must be scrolled to its end first, and the bottom hint changes from "scroll for more" to "next".

### Easing and timing system

- One main curve `cubic-bezier(0.2, 0.8, 0.2, 1)` for almost everything.
- Overshoot `(.3, 1.4, .4, 1)` for small things that appear.
- Mechanical `(.6, 0, .25, 1)` for the flap: slow start like a real object.
- Ladder: micro 0.2–0.36 s · UI 0.45 s · scene 0.7–1.1 s · ambient 5–7 s · particles 20–53 s.

## 3. Visual design

- Colour tokens on `:root`: deep reds `#8c1b22` → `#5f0a10` → `#3b0609`; gold `#d9a65d`, high `#f3d39a`, low `#a8743a`; ivory `#f6ead6`; a six-stop foil gradient; an SVG fractal-noise grain over everything so it reads as paper.
- Type: Taviraj (Thai serif) for headings, IBM Plex Sans Thai Looped for text.
- Art: gold paper-cut with embossed relief. Hero in four layers (background 1080×1910, animal, lanterns, clouds); twelve animal medallions at 430 px, loaded when needed.
- Five height breakpoints (660–760 px) so the pinned hero fits short phones.

## 4. Growth mechanics

- Very low entry: free, no sign-up, unknown birth time allowed, regional timezones.
- Personal, not a generic year-animal forecast: four pillars mapped to four life areas, and the month when an effect peaks.
- Actionable advice: three actions per pillar; positioned as "know ahead and plan, no ritual needed".
- Three viral layers: send to people born in the same animal; red packet with the sender's name and a share chain code; check a whole group.
- Into the app: ask the goddess, sign up to see your element, gift of in-app currency.
- Search: twelve-animal grid with deep links and an FAQ.
- In-app browser detection (LINE, TikTok, WeChat) shapes the share path.
- Ad pixels for Meta, TikTok and OpenAI behind a consent banner (the study declined marketing cookies).

## 5. Limits of this study

- One synthetic chart; their calculation was not compared with MuMate's engine.
- Phone size only; desktop layout only glanced at.
- The envelope and deck were opened locally from their own code because the normal path does not call them.
- Nothing was saved, sent or downloaded from the page.
- The 103,791-chart figure is their claim.
