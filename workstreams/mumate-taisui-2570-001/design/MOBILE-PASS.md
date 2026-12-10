# Mobile-first pass: a second look at the reference

**When and how:** 2026-11-20, in the desktop app's browser at 375×812. Both pages were given the Sinse's annotated chart: 8 Oct 2522 (1979), 13:30, male, Thailand, which is 己未 戊申 癸酉 己未. The owner made the page mobile first in revision 0.9, so this pass looks for what serves a thumb on a phone. It adds to `REFERENCE-SESHETA.md` and does not replace it.

## What the reference reads for this chart, and where MuMate can go deeper

- **Same flat answer.** The reference also says the chart has "no direct relation" to the Goat year, apart from the two Goat pillars.
- **Element prose without a reaction.** Its per-pillar text does add the element: "the year's fire presses the metal of your month animal". But it names no reaction.
- **It misses the Sinse's two findings on the month pillar.** Those are ผั่ว 癸未 and the 丁癸 stem clash.
- **Our edge.** The Sinse's method, with reaction × position × element role to the day master (`SINSE-REACTIONS.md`), is MuMate's real difference. The page should show it plainly rather than hide it.
- **It states its stance.** It says out loud that it counts only the opposite animal as ชง, not your own animal. It also tells the reader the "ชงกี่เปอร์เซ็นต์" (400%, 75%, 50%, 25%) numbers seen elsewhere are myths. MuMate can state its own method the same way, in the Sinse's words.

## What the reference does on a phone that we lack or do weaker

1. **Bottom dock CTA.** A fixed bottom bar, "เปิดคำทำนายของคุณ · ฟรี", sits in the thumb zone the whole way down. Our CTA sits mid-screen and competes with เสี่ยวมู่'s bubble.
2. **Spotlight focus.** When one pillar is explained, the other three dim and shrink, and the focused one grows, with a big caption below. Ours lights a pillar but leaves the rest at full strength.
3. **Day-master card.** "ธาตุประจำตัวของคุณคือดินหยาง" shows the ten day-master types as pictures: tree, flower vine, sun, candle flame, mountain, garden soil, steel, jewel, ocean and dew. It adds "丁 = fire, the candle flame, reacts with each element differently". This is the Sinse's element role to the day master, and we do not show it at all.
4. **Unknown birth time with a bracket.** After ticking "don't know the time", the reader can still pick a two-hour ยาม bracket. Ours drops the hour pillar entirely.
5. **Send to people of that animal.** Each pillar reading ends with "send this to people born in the year of X via LINE". It is a share hook placed exactly where the content is.
6. **Save the year plan as an image.** Ours shows the card only.
7. **A name on the share.** A name field feeds the red packet, as "from <name>".
8. **Twelve-animal grid and FAQ.** These sit below the story and include tap-to-open detail. Ours (scene 12) is still unbuilt.

## Where ours is already stronger, and stays

- **Real member counts and real members.** ชี่ from the packet, LINE login with the OA, and the monthly lanterns.
- **เสี่ยวมู่ guides each step.** It is MuMate's own mascot and voice.
- **Drag-to-open seal.** We have it; the reference's envelope is hidden from its normal path.

## Mobile-first rules for slice 10

- **Thumb zone first.**
  - The main action lives in a bottom dock above the safe area, and เสี่ยวมู่'s bubble sits just above it.
  - Nothing important goes in the top third once the page is scrolled.
  - Tap targets are at least 44 px.
- **One idea per screen.** The four pillar readings become cards in a horizontal swipe row (scroll-snap) with dots. That replaces one long column, and a tap on a pillar coin jumps to its card.
- **Gestures.**
  - Swipe moves between pillar cards.
  - Drag opens the seal.
  - The month row is flick-scrolled with snap.
  - Haptic ticks (Android `vibrate`) mark a reveal, a seal opening and a lantern release.
  - A gesture never blocks the plain tap path.
- **Motion budget.** Use transforms and opacity only, with no layout animation. Below 380 px or on reduced motion, use fewer particles. Reduced motion gives a still frame of every scene.
- **Widths.** 360, 390 and 412 px, plus a short phone (360×640). Desktop is the phone column centred.
