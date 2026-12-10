# Preview A — how it was built (keep)

On 2026-11-19 the owner picked direction A and said to keep it, because it is already beautiful: "จำของเดิมไว้ มันสวยแล้ว ว่าเราทำยังไง". The preview is a single private HTML page and is not committed. Its full source (version 4, with the A/B switch) and the screenshot scripts are in `.assets/mumate-taisui-2570/preview-ab-v4/`, which is gitignored. This file records the recipe, so the real page can be rebuilt from it even if that folder is gone.

## Assets used (all existing MuMate art)

- Sky: `public/images/v2/bg/BG01.png`, resized to 900 px JPEG, about 46 KB
- Hero: `public/images/v2/characters/08_มะแม-ไฟ.webp` (fire goat)
- Pillars, for a synthetic chart (15 Mar 1990, 08:30):
  - hour 戊辰: `05_มะโรง-ดิน`
  - day 己卯: `04_เถาะ-ดิน`
  - month 己卯: `04_เถาะ-ดิน`
  - year 庚午: `07_มะเมีย-ทอง`
- Wheel: the twelve `-ไฟ` characters
- Narrator: `mascot/personas/mu/greet.png` and `happy.png`
- Everything else is drawn in code: night sky gradient, three cloud layers (stacked radial-gradient blobs), lanterns, stars, sparks, the 火 medallion ring, envelope, QI coins and flakes.

## Structure

- `section.cine` is 620vh tall and holds a sticky stage of 100svh. One scroll handler computes `p` from 0 to 1 and, through `seg(p, a, b)`, drives every layer. It writes only transform, opacity and one CSS variable, `--n`, the night amount.
- After the stage come plain sections: the reading card, the red packet, the share card and a footer.

## Scroll timeline (`p` from 0 to 1)

| p | What moves |
|---|---|
| 0–0.06 | title and CTA fade out and rise 30 px |
| 0.03–0.20 | goat shrinks 1 → 0.3 and rises to the top (eased); the gold ring with 火 fades in behind it |
| 0.04–0.26 | `--n` 0 → 1: day image fades out and the night gradient fades in; sun fades; clouds dim |
| 0–0.30 | clouds sink at three speeds (12 / 22 / 36 vh) |
| 0.05–0.14 | lanterns fade in, then light one by one from 0.12 (+0.02 each) |
| 0.20–0.40 | 丁未 glyphs and year line in, then out |
| 0.40–0.64 | four pillars in; at 0.43 the coins flip (160 ms + 230 ms stagger, from hour to year) with a thud; relation lines draw 0.46–0.52; spotlight per pillar 0.52–0.62 with a caption |
| 0.62–0.70 | medallion moves to the centre (scale 0.36) |
| 0.64–0.88 | twelve-animal wheel: radius grows, rotation follows `p`; the member's animals scale to 1.28 after 0.72 |
| 0.88–1 | member count-up to 8,901 (cubic ease, 1.4 s) |

Mu's bubble changes text per range, with a 180 ms fade swap.

## Motion values

- **Ambient:**
  - float 6 px over 5.5 s
  - breathe 6 s
  - lantern sway ±0.8° over 7 s, with a flicker of 2.3 s when lit
  - star twinkle 2.8 s
  - sparks rise 18–48 s with a 6 px zigzag
  - CTA sheen 3.6 s and nudge 4.5 s
- **Coin:**
  - rotateY 0.7 s `cubic-bezier(.2,.8,.2,1)`
  - thud 0.5 s
  - name fades in after 0.45 s
  - chip pops 0.36 s `cubic-bezier(.3,1.4,.4,1)` with a 0.5 s delay
- **Red packet (version 4):**
  - seal pulse 1.6 s; on open the seal yanks away (`cubic-bezier(.5,-.4,.6,1)`, 0.35 s)
  - flap rotateX(178°) 0.75 s `cubic-bezier(.6,0,.25,1)`, with z-index swapped at 0.38 s
  - card keyframes 1.35 s: it rises out of the pocket (translateY −72%), then at 49% its z-index jumps above the envelope and it comes forward to translateY(−6%) scale(1.1) with a gold edge
  - 16 QI coins fly out in 1.2 s on random vectors
  - 14 flakes fall in 2.2 s
  - rays fade in with a slow scale
  - vibrate 25 ms
- **Share card:**
  - medals pin 0.72 s, staggered 230 ms
  - one lime ring pulse at 1.5 s
- **Reduced motion:** every animation and transition is turned off, and the card shows in front at once.

## Palette (A)

Sapphire `#1455A4`, navy `#0B305B`, night `#071a36`, lime `#E1FF00` (sparks and accents), cyan `#1B9AAF` (six-combination), fire `#DC2727` (year), gold `#EBBF30` (rings), ivory `#F6F1E7`. Fonts: Chonburi for display, IBM Plex Sans Thai for text.
