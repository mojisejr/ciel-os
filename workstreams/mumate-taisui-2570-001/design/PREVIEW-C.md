# Preview C: look A plus eight MuMate-only moments

The owner kept look A as it is ([PREVIEW-A.md](PREVIEW-A.md)) and asked for every proposed moment as a third version: "ผมขอตัว ทุกข้อที่คุนเสนอ เป็นแบบ C ได้หรือเปล่า". Preview C is a separate private page and is not committed. Its source and screenshot scripts are in `.assets/mumate-taisui-2570/preview-c-v1/` (gitignored). The base layers, timings and palette are those of A.

## The eight moments and how each was built

| # | Moment | How it works in the preview | What the real page needs |
|---|---|---|---|
| 1 | The opening sky is the sky at the member's birth time | Six sky presets (02:00, 06:00, 08:30, 15:00, 18:00, 21:00). Each sets three gradient stops, sun height and colour, a moon, a stars amount and cloud brightness through CSS variables, with a 0.9 s transition. 08:30 uses the MuMate BG01 image. Chips switch presets for the demo. | Pick the sky from the real birth hour, interpolating between presets; painted skies from Codex (R2, R3, plus dawn and dusk) |
| 2 | The four characters run in and act out their relation | Full-body characters run in from the sides (keyframes with five steps of hops, 0.95 s, staggered 0.18 s), then react 1.6 s later: six-combination hops, half three-harmony wiggles, no relation nods. A small reaction badge pops above each. | A run-cycle or pose set per character if CSS hops are not enough; reactions per relation type, including clash |
| 3 | The red packet shows how the receiver and the sender get on | The card shows both characters, a line drawn between them (0.5 s, after 1.3 s), and the relation of their year animals ("ครึ่งไตรภาคี"), plus the QI gift | Sender's year animal carried in the share link; relation from the existing compatibility engine |
| 4 | Release a wish lantern into a shared sky | The member types a wish of up to 40 characters, which stays local. The lantern rises over 6 s and the counter goes up by one. 22 drifting lanterns stand for the others. | A store of counts only; no wish text shown to anyone else; moderation if the text is ever stored |
| 5 | The year's element flows into each pillar | Dashed paths from the 火 medallion to each character carry particles along `getPointAtLength`. Generation (fire feeds earth): warm, steady, six particles. Control (fire controls metal): red, fast, jittering, five particles. A label under each character names the effect. | Each pillar's stem element from the engine; generate and control from the existing tables |
| 6 | Twelve monthly lanterns | A horizontal snap row of the Goat year's Chinese months. Peak months glow and the clash month is orange. Tapping one shows a tip. | Month boundaries from the solar terms; the peak and caution months per member from the engine |
| 7 | เสี่ยวมู่ changes expression with the result | Three persona images (greet, happy, special) crossfade with a pop as the scroll passes each scene | A full expression set for เสี่ยวมู่ and เสี่ยวมี่ (R9 in the brief) |
| 8 | Open the packet by dragging the seal up | Pointer drag on the seal. Past 70 px up the packet opens; otherwise the seal springs back. A tap or Enter also opens it. Vibration pattern 18, 40, 25 ms. | The same; check with LINE's in-app browser |

## Notes

- Synthetic chart as in A. In the demo the sender ("ฝน", year of the dog) and the gift (20 QI) are examples.
- The checks covered: a 390-wide phone with no script errors and no sideways overflow, and each moment captured on screen. Desktop has not been checked.
