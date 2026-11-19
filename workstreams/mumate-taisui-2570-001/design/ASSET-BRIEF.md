# Asset brief for Codex — painted pieces (skeleton)

**Status:** skeleton. The style rows marked _(after slice 3)_ are filled in once the owner picks direction A or B. Do not start the full run before then. A single trial piece (row R1) may be made earlier to check style match.

**Read first:**
- `../PLAN.md`
- `CONCEPT.md`
- `MOTION-KIT.md`, which lists the motion each piece must leave room for
- the reference images in `mootech-fe`:
  - `public/images/v2/characters/08_มะแม-ไฟ.webp` (fire-goat chibi, the year's hero)
  - `public/images/v2/bg/BG01.png` (pastel sky world)
  - `public/images/v2/mascot/` and `public/images/v2/mascot/personas/` (เสี่ยวมู่, เสี่ยวมี่)
  - `public/images/v2/destiny/` (element glyphs and backgrounds)

## Style rules

- **World:** MuMate's soft pastel sky (sun, rounded pink, lilac and white clouds, gentle glow). At night it becomes a deep sapphire festival sky.
- **Characters:** the existing chibi style (big head, animal hood with the element glyph on the forehead, soft 3D shading). New poses must look drawn by the same hand.
- **Palette** (hex, from `mootech-fe/DESIGN.md`):
  - sapphire `#1455A4`
  - navy `#0B305B`
  - lime `#E1FF00` (sparks only)
  - cyan `#1B9AAF`
  - fire red `#DC2727` (the year's accent)
  - metal gold `#EBBF30` (highlights)
  - ghost white `#ECF0FD`
- **Do not:**
  - gold paper-cut or embossed red-and-gold festival art like the reference (sesheta.app)
  - any text inside images
  - any brand or logo other than MuMate's
  - photographic realism
- **Transparency:** every piece marked "alpha" has a clean transparent background, with no halo on pastel or navy.

## Pieces

| ID | Piece | Size (px, @2x) | Alpha | Layers | Used in scene | Motion it must allow |
|---|---|---|---|---|---|---|
| R1 | Trial: fire-goat standing on a cloud, new pose | 1080×1350 | yes | goat, cloud | 1 Hero | float 6 px, cloud drift |
| R2 | Birth-time skies, painted: night (02:00), dawn (06:00), morning (08:30), afternoon (15:00), dusk (18:00), evening (21:00) | 1080×1920 ×6 | no | sky, sun or moon | 1–2 | interpolated by hour; crossfade to night |
| R3 | Night festival sky, painted | 1080×1920 | no | sky, stars | 2–12 | star twinkle (code) |
| R4 | Cloud layers ×3 depths | 1600×500 each | yes | far, mid, near | 1–2 | parallax at 3 speeds |
| R5 | Lantern ×3 variants, unlit and lit | 360×520 each | yes | body, glow | 2 | sway ±0.8°, ignite |
| R6 | 火 medallion (fire goat inside a ring) | 640×640 | yes | ring, goat | 2–6 | shrink from hero, glow |
| R7 | Red packet: envelope body, flap, Mu seal | 900×1200 | yes | body, flap, seal, inner card | 10–11 | flap rotateX, seal pop |
| R8 | QI coin, front and edge | 256×256 ×2 | yes | — | 11 | spin, burst sprite |
| R9 | Mascot expressions for เสี่ยวมู่ and เสี่ยวมี่: greet, happy, think, surprised, comfort, cheer | 720×900 each | yes | — | all | crossfade with a pop |
| R11 | Character reaction poses for the run-in: run, hop (harmony), wiggle (half harmony), shiver (clash), nod (no relation), for the 12 animals; the element changes only the hood glyph and colour | 600×800 each | yes | — | 4 | run-in hops, reaction loops |
<!-- R11 note: the preview animated the existing characters with CSS hops, and that already read well. Make one animal's poses first, and the other eleven only if the owner wants more than CSS gives. -->
| R12 | Wish lantern, lit, with a soft flame core, plus a small far-lantern sprite | 300×400, 64×86 | yes | body, flame | 11b | rise, drift, flicker |
| R13 | Month lantern, unlit, lit (peak) and warning (clash) states | 180×250 ×3 | yes | body, glow | 8b | sway, glow by state |
| R10 | OG images: page, per-share template area | 1200×630 | no | — | share | — |

_(after slice 3)_: final palette weight per scene, cloud shapes, lantern design and night sky mood.

## Starting prompts (edit, then record the prompt you actually used)

- **R1:** "Chibi child in a purple goat hood with a red 火 glyph on the forehead, red jacket, yellow scarf, standing proudly on a soft pastel cloud, soft 3D cartoon shading matching the reference image, transparent background, no text"
- **R2:** "Soft pastel morning sky, large gentle sun, rounded pink and lilac clouds low on the horizon, dreamy glow, vertical phone composition, no text, matching the reference background style"
- **R3:** "The same sky at a festival night: deep sapphire to navy gradient, faint stars, warm glow on the horizon, room for lanterns, vertical, no text"

## Delivery

- **Folder:** `.assets/mumate-taisui-2570/art/<ID>/`, gitignored, until the owner approves. Then the agent moves the web-ready versions into `mootech-fe`.
- **Per piece:**
  - the master PNG
  - a `prompt.txt` with the exact prompt and model
  - a one-line note on what was changed by hand
- **The agent then:**
  - converts the pieces to WebP and sizes them per screen
  - builds the sprite sheets
  - checks the edges on pastel and navy

## Acceptance

- R1 trial matches the existing characters' style; the owner says yes before the rest.
- Each piece meets its size, alpha and layer row.
- Web weight after preparation: hero set (R1–R4) under 600 KB on a 390-wide screen; no single piece over 250 KB.
- Nothing resembles the reference's art.
