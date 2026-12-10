# MuMate inventory for the Tai Sui page

Read on 2026-11-19 from `bazi-sft-dataset` origin/pdf-dev and `mootech-fe` origin/main (read-only). Paths are relative to each repository.

## Already in place

| Need | What exists | Source |
|---|---|---|
| Four pillars from birth date, time and place, with timezone and near-boundary handling | Yes | `src/lib/bazi/symbolic-engine.*` |
| Year stem and branch (2570 = 丁未) | `annualGanzhi(year)` | `src/lib/bazi/annual-ganzhi.ts` |
| Lichun and the 24 solar terms | Yes, data runs to 2058 | `src/lib/bazi/almanac/solar-terms-data.ts`, `src/lib/bazi/solar-terms.ts` |
| Branch relations: clash 冲, harm 害, destruction 破, punishment 刑 (pair, trios, self), six-combination 六合, three-harmony 三合, seasonal 三會 | Full tables | `src/lib/bazi/symbolic-engine.constants.ts` (`CLASH_PAIRS`, `HARM_PAIRS`, `DESTRUCTION_PAIRS`, `PUNISHMENT_*`, `SELF_PUNISHMENT_BRANCHES`, `SIX_COMBINATION_PAIRS`, `SAN_HE_GROUPS`, `SAN_HUI_GROUPS`) |
| Classical pair queries, including true half three-harmony and classical punishment trios | Yes (corrects the engine's rotating trios that over-fire 刑) | `src/lib/bazi/hour-rectification/domain/interaction-tables.ts` |
| Stem combination and clash | Yes | same file |
| Stars 神煞 | Partial: nobleman 天乙, 文昌, 天德, 月德, peach blossom | constants (`NOBLEMAN_BRANCHES_BY_DAY_STEM`, `WEN_CHANG_BRANCH_BY_DAY_STEM`, `TIAN_DE_*`, `YUE_DE_*`), `peachBlossomBranch` |
| Clash years over time | Yes, but against the day branch only | `src/lib/bazi/life-timeline.ts` (`cautionYears`), shown as a tag in `features/v2-destiny/components/DestinyScreen.tsx` |
| Tai Sui knowledge for chat | Present in knowledge files | `src/lib/bazi/chat-knowledge/*.json`, `topic-knowledge.ts` |
| Animal art | 60 characters (12 animals × 5 elements) and 60 cards | `public/images/v2/characters/`, `public/images/v2/cards/` |
| Narrators | เสี่ยวมู่ and เสี่ยวมี่ mascots | `public/images/v2/mascot/` |
| Share image | Off-screen card captured with html2canvas, used by every result screen | `features/v2-share/components/ShareCard.tsx` |
| LINE share, referral, QI rewards | Yes; referral codes are now five digits | `features/v2-qi/components/ReferralHubScreen.tsx`, Bazi referral routes |
| Ask more | AI chat with topic hints; failed answers no longer cost QI | `pages/api/chat/bazi.ts` |
| Members with saved births | About 8,900 (2026-11-18), usable for a counts-only social-proof figure | production database, counts only |

## Missing or to decide

1. **Reading content.** This is the largest piece. For each animal × pillar × relation that the year 丁未 produces, the page needs an opportunity line, strengths, cautions, three actions and the pillar's life area. The Sinse authors or approves every entry; the agent may draft.
2. **Annual stars 流年神煞.** Examples are 白虎, 喪門, 弔客, 劫煞, 亡神, 孤辰, 驛馬 and 紅鸞. The Sinse chooses which school and which set, and the engine adds the rules.
3. **Four pillars against the year.** Clash years are computed against the day branch only today. The year must be computed against all four pillars, and three when the birth time is unknown.
4. **Peak month.** The month in which a half three-harmony completes, from `SAN_HE_GROUPS` and the solar-term month boundaries. This is small engine work.
5. **Hero art in MuMate's style.** We need a 丁未 goat, a medallion and a background in separable layers for parallax. It may build on the 60 characters. We must not copy the reference's paper-cut look. Art direction is the owner's call.
6. **Public page or members only.** A public page brings in new people. Members could see their result at once from the saved profile. The agent leans to both.
7. **Page weight.** Images must load when needed and be sized per screen, and must not go into the service worker precache.
8. **Funnel events.** Open, form, result, share, receiver open and receiver sign-up, joined to the referral codes. No member content may go into these events.
9. **Rewards.** The QI amounts for sending and receiving a red packet are the owner's numbers.
10. **Launch date.** The year starts on 2027-02-04 (Lichun), and searches for ปีชง peak from December to February. The owner sets the date in slice 2.

## Open owner decisions

| Decision | Agent's lean |
|---|---|
| Narrator | เสี่ยวมู่ / เสี่ยวมี่, the persona the member already chose |
| Public page without login | Yes, plus instant results for members |
| Who writes content | The agent drafts from engine facts and the Sinse approves |
| Art direction | Pick from rendered samples (slice 3) |
| Share reward | Reuse referral rules; set amounts per red packet |
| Release by | Mid-January 2027 |
