# Preview D — C plus the team's phone feedback

On 2026-11-19 the team reviewed preview C on a phone. The owner said the team accepts the structure and only small changes are needed. Preview D makes those changes on top of C ([PREVIEW-C.md](PREVIEW-C.md)), which stays as it was. The source, the build script and the screenshots are in `.assets/mumate-taisui-2570/preview-d-v1/`, which is gitignored. The birth-date sheet was changed afterwards; that version is in `preview-d-v2/` and uses the same images as v1. This file is the recipe.

## What the team said, and the change

| Team feedback | Change in D |
|---|---|
| On the four-character screen, people don't know what to do next and want a button | Mu's bubble carries **one** guide button. Its label names the next stop, for example "ดูนักษัตรของฉัน", "ดูทีละตัว", "ตัวถัดไป", "ดูกับ 12 นักษัตร" |
| The member-count screen feels the same | The count ends with a primary button, "อ่านคำทำนายเต็มของฉัน", which glides to the twelve-month lanterns |
| The relation chips and element labels under the characters are confusing; remove them or make them predictions | Chips and element labels are removed. Each character shows a two-line prediction. Mu tells the full sentence for each character in turn |
| Can someone with no saved chart use it? | Yes. The first button opens a birth-date sheet (see "The birth-date sheet" below). A text link below it is the member path. The sheet is the visitor path; the access gate is still a slice 2 decision |
| Owner: it looks cluttered on the phone | Preview chrome removed: the version ribbon, the circled scene numbers, the "ใหม่" tags and the in-page notes (now in the footer). Lanterns dim to 38% once the characters arrive. The hour chips moved from the hero into the sheet |

## Guidance without instructions

The research found consistent advice: keep native scrolling, show that more exists, put one idea on each screen, and do not hijack the scroll on phones. D applies it this way:

- **Progress bar:** five thin segments at the top, like stories, fill with the scroll: intro, year, four characters, twelve animals, members. Sapphire on the day sky, lime at night. It fades once the stage ends.
- **One button, inside Mu's bubble:** hidden while the member scrolls. It appears 450 ms after scrolling stops, and nudges twice after another 2.6 s of rest. A tap glides to the next rest point, using the ease-in-out curve over a time based on distance, from 500 to 2,400 ms. Any touch, wheel or key cancels the glide. It cannot be tapped while hidden, so a stale target cannot fire.
- **Rest points** (`p` in the stage): 0.30 year · 0.50 four characters · 0.5325, 0.5575, 0.5825, 0.6075 one character each · 0.77 twelve animals · 0.92 members. No button shows before 0.03, where the hero button is, or after 0.90, where the member-count button is.
- **The sky answers the form:** typing a time in the sheet repaints the birth-hour sky behind it (moment C1), using the nearest of the six presets, so the effect is seen without being explained. The sky label shows the time typed.

## The birth-date sheet

The first version asked for a native date input and seven hour chips. On 2026-11-19 the owner asked for day, month and B.E. year, a real birth time, and a "don't know" option, the way the reference asks ([REFERENCE-SESHETA.md](REFERENCE-SESHETA.md), scene 3). The sheet now has:

- **Row 1:** three dropdowns, labelled inside the box: วัน, เดือน (Thai month names), ปี พ.ศ. (2569 down to 2443). The day list follows the month and year, so February has 29 days only in a leap year. Each starts on "เลือก".
- **Row 2:** a time box (`type=time`, the phone's own wheel) with a "เลือก" placeholder, and a two-button gender toggle.
- **A tick box:** "ไม่ทราบเวลาเกิด (จะเห็นนักษัตร 3 ตัว)". Ticking it greys out the time box and switches the sky to the unknown-time day sky.
- **Checking on submit:** every missing box gets a red border and a short shake, and one line under the tick box says what is missing. The line clears once each box is filled. The time is satisfied by a time or by the tick box.
- **Birthplace:** the reference also asks for a birthplace, which sets the timezone. On 2026-11-19 the owner decided that the sheet does not ask for it: "ใช้ไทยเป็นค่าเริ่มต้น". The visitor's birthplace defaults to Thailand (UTC+7), and `design/CONTRACT.md` in slice 2 carries that default. A member's saved chart keeps its own place.
- **Preview only:** with the tick box, the preview still shows four characters; the real page shows three.
- **The months row shows that it swipes:** the first time it is in view, it slides 96 px and back, then opens the first strong month's tip by itself.

## Build notes

- **Stage clipping:** the sticky stage uses `overflow: clip`, with `overflow: hidden` as the fallback. With `hidden` alone, focusing or scrolling a button into view inside the stage scrolled the stage's own content and exposed the cloud layers. This was found in testing.
- `body { margin: 0 }`; the page declares `utf-8`.
- **Checked:**
  - Chromium headless at 390×844 and 412×915, the owner's phone width
  - WebKit at 390×844
  - Both paths: the sheet and the member link
  - The sheet (in `preview-d-v2/`): missing fields, leap-year February, the time repainting the sky, the tick box, and the glide after submit, at 390 and 412 in Chromium and at 390 in WebKit
  - Every guide tap lands on its rest point
  - No page errors

## Research sources

- The Pudding, responsive scrollytelling: https://pudding.cool/process/responsive-scrollytelling/
- Chrome, scrollytelling guidance: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scrollytelling
- Flourish, scrollytelling examples (one idea per step): https://flourish.studio/blog/scrollytelling-examples/
- Spotify Wrapped UX review (story format, CTA on the final still): https://uxdesign.cc/spotify-wrapped-a-ux-review-ed8ee19bac2e
- web.dev, building a stories component: https://web.dev/articles/building/a-stories-component

These are design heuristics, not user studies. The real test is the team on their phones.
