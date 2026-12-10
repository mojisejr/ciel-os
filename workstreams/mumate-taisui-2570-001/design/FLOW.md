# Flow, screen map and content count (slice 2)

Plan revision 0.7. The page is one public URL, `/taisui-2570`, built from preview D ([PREVIEW-D.md](PREVIEW-D.md)) with the scenes of [CONCEPT.md](CONCEPT.md).

## Who sees what

| Visitor state | Sees | Then |
|---|---|---|
| Not logged in, no birth given | Hero, the year scene, the birth sheet | Fills the sheet and sees the free part |
| Not logged in, birth given in the sheet | Free part: four characters with short predictions, element flow, twelve-animal view, member count | "อ่านคำทำนายเต็มของฉัน" starts LINE login (with the OA add, 100 QI). The birth they typed is kept for the session so they don't type it again |
| Logged in with a saved chart | Everything, from their saved chart, with no sheet | — |
| Logged in, no saved chart | The sheet, then everything | Their typed birth is not saved to the profile unless they say so in the app's own flow |
| Opened from a red packet (`?from=`, referral code) | The packet first, opened by dragging the seal, with how they get on with the sender | Then the hero and the sheet; signing up credits the sender through the existing referral reward |

Birthplace is not asked; it defaults to Thailand (UTC+7). A member's saved chart keeps its own place. With "ไม่ทราบเวลาเกิด" the page shows three characters.

## Screen map

| # | Scene | Gate | Data it reads |
|---|---|---|---|
| 1 | Hero under the birth-hour sky, progress bar, Mu with one guide button | free | the birth hour, if known |
| 2 | Day to night, 丁未, the Lichun date | free | the year: stem, branch, Lichun time |
| 3 | Birth sheet (visitors) or straight in (members) | free | — |
| 4 | Four characters run in and react; a two-line prediction under each; Mu tells each in turn | free | each pillar's animal, element, relation with the year, short prediction |
| 5 | The year's fire flows into each pillar | free | each pillar's element and whether fire feeds or controls it |
| 6 | Twelve-animal wheel, the member's animals glow | free | which animals are the member's |
| 7 | Member count, then "อ่านคำทำนายเต็มของฉัน" | free | the count of members with a saved chart |
| 8 | Reading per pillar, with "ask Mu" | login | each pillar's full reading |
| 8b | Twelve monthly lanterns | login | each month's state for this chart: peak, care or normal, with its tip |
| 9 | Year plan card, save as image | login | four focus lines |
| 10 | Send a red packet | login | the member's name and referral code |
| 11 | Receiver opens the packet | free | the sender's name and year animal, the pair relation |
| 11b | Wish lantern | login | the lantern count; the wish text is not stored |
| 12 | Twelve-animal grid with deep links, FAQ | free | each year animal's overview |

## Relations with the year 未

Every branch's relation with the Goat 未, from the engine's classical tables (slice 4 computes them; this table is what the content must cover):

| Branch | Thai | Relation with 未 | Content kind |
|---|---|---|---|
| 未 | มะแม | same branch, the year of one's own animal (ชงตรง) | `same` |
| 丑 | ฉลู | clash 冲, also in the 丑未戌 punishment | `clash` |
| 戌 | จอ | punishment 刑 and destruction 破 | `punish` |
| 子 | ชวด | harm 害 | `harm` |
| 午 | มะเมีย | six-combination 六合, also the 巳午未 season | `six` |
| 亥, 卯 | กุน, เถาะ | half three-harmony of 亥卯未 | `half3` |
| 巳 | มะเส็ง | the 巳午未 season 三會 | `season` |
| 寅, 辰, 申, 酉 | ขาล, มะโรง, วอก, ระกา | no major relation | `none` |

Each pillar carries a life area: year pillar, society and elders; month pillar, work, business and parents; day pillar, self and spouse; hour pillar, children, staff and investment.

## Content to write (slice 5)

| Set | Count | Each entry |
|---|---|---|
| Pillar readings | 8 kinds × 4 pillars = **32** | two-line prediction, opportunity, strengths, cautions, three actions |
| Year-animal overviews (grid, scene 12) | **12** | headline and two lines |
| Pair lines for the red packet (receiver with sender) | **8** kinds | one line |
| Element flow (the year's fire into each element) | **5** | one line |
| Month tips | 3 states (peak, care, normal) × 12 months = **36** short lines, or rule text plus the month name | one line |
| Year plan focus lines | one per pillar per kind, reused from the pillar readings | — |

About **93 entries** in total. The agent drafts them from the engine's facts; the Sinse approves each one before production. The staging page shows drafts, marked as drafts. Annual stars 流年神煞 wait for the Sinse to choose the set, so the staging page leaves them out.
