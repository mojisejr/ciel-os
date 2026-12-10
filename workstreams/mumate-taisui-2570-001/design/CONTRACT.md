# Contract: what the page reads and calls (slice 2)

Plan revision 0.7. The agent builds both sides. This file fixes the shapes so the page can be built on fixtures before the engine is live. Repository facts were read on 2026-11-19 from `mootech-fe` origin/main (54dc497) and `bazi-sft-dataset` origin/pdf-dev (19be215).

## Where each piece lives

| Piece | Repository and path | Why there |
|---|---|---|
| Year-against-pillars facts | `bazi-sft-dataset`: `src/features/taisui/` and the route `src/app/api/taisui/route.ts` | `src/lib/bazi/**` is the friend's frozen engine (`MUMATE-GITHUB-FLOW.md` §6). The new code only imports already-exported symbols from it, as `src/app/api/bazi/public-calc` does, and edits no frozen file |
| Reading content (drafts, then the Sinse's approved text) | `mootech-fe`: `features/v2-taisui/content/` | Page copy, like every other Thai string in the app. The engine returns facts, never prose |
| The page | `mootech-fe`: `pages/taisui-2570.tsx` (thin), `features/v2-taisui/components/` | Pages router; pages stay thin |
| Server routes for the page | `mootech-fe`: `pages/api/taisui/*` | The browser never calls bazi directly; `baziFetch` adds the client secret |

## Production switch

The page goes to staging as soon as its PRs merge (merge = staging), and the owner's next promote would carry it to production with any other update. Until the Sinse has approved the content and the owner says, the page answers 404 on the production host. This is a constant in code, `TAISUI_2570_LIVE = false`, checked against the production host in `NEXTAUTH_URL`. No new environment variable is needed. Turning it on is a one-line PR.

## Data the page reads

`POST /api/taisui/reading`. A visitor sends `birth`; a logged-in member sends nothing and the server loads the saved chart. The server never trusts a member id from the client.

```ts
type TaisuiRequest = {
  birth?: { date: "YYYY-MM-DD" /* Gregorian; the sheet converts B.E. */; time: "HH:MM" | null; gender: "female" | "male" };
  partnerRef?: string;           // the referral code from a red-packet link
};

type Relation = "same" | "clash" | "punish" | "harm" | "six" | "half3" | "season" | "none";

type TaisuiReading = {
  year: { stem: "丁"; branch: "未"; lichun: string /* ISO time */ };
  chart: { source: "saved" | "typed"; hasHour: boolean };
  pillars: Array<{
    key: "hour" | "day" | "month" | "year";      // display order: hour, day, month, year
    stem: string; branch: string;
    animal: string; element: string;            // Thai, as in the character file names
    image: string;                               // /images/v2/characters/NN_<animal>-<element>.webp
    relation: Relation;                          // the strongest one, in the order of the Relation type
    relations: string[];                         // every classical name that applies, e.g. ["冲","刑"]
    flow: "feeds" | "controls" | "same" | "fed-by" | "controlled-by"; // the year's fire against this pillar's stem element
    preview: [string, string];                   // the two lines under the character
  }>;
  mine: string[];                                // the member's branches, for the twelve-animal wheel
  months: Array<{ branch: string; label: string; state: "peak" | "care" | "normal" }>;
  partner?: { name: string; animal: string; relation: Relation };  // receiver against sender, year animals
  locked: boolean;                               // true when not logged in: no `full`
  full?: {
    readings: Array<{ key: string; headline: string; opportunity: string; strengths: string; cautions: string; actions: [string, string, string] }>;
    monthTips: Record<string, string>;           // by month branch
    plan: [string, string, string, string];
  };
  draft: boolean;                                // true until the Sinse approves the content
};
```

With "ไม่ทราบเวลาเกิด" there is no `hour` pillar, so the array has three entries.

The bazi route returns only the facts: pillars, relations, flow, `mine` and months. The FE route adds the prose from `features/v2-taisui/content/` and removes `full` when there is no session.

## Actions the page calls

| Action | Route | Rule |
|---|---|---|
| Member count | `GET /api/taisui/stats` returns `{ members: number, asOf: string }` | Counts members with a saved birth date. Counts only, cached for an hour |
| Log in for the full reading | the existing LINE login, returning to `/taisui-2570` | The login offers the OA add (100 QI, already live). The callback is hard-coded to `/v2` today, so this needs a return path |
| Send a red packet | the member's existing referral code from `GET /api/referral`; link `/taisui-2570?ref=<code>` | No name in the URL. The receiver's page looks the sender up by code on the server |
| Receiver signs up | the existing referral flow (`/invite` storage key and `POST /api/referral` after the profile saves) | Reward = the existing referral reward. Caps against pumping are below |
| Claim a coupon | the existing `POST /api/coupon-redeem`; `?code=` fills the field | One use per member per code (existing) |
| Release a wish lantern | `POST /api/taisui/lantern` returns `{ count }`; `GET` returns the count | Member only, one lantern per member. Only the member's claim row is kept; the wish text never leaves the browser |
| Open a red packet | `POST /api/taisui/packet/open` with the sender's code returns `{ qi, paid, reason? }` | Random 5 to 10 QI for a logged-in receiver, under the caps below |
| Save the year plan | the existing `ShareCard` | — |

## Red-packet gift and caps against pumping

Owner, revision 0.8: opening a red packet pays a random 5 to 10 QI ("จำนวนชี่ ต้อง vary ไม่เกิน 5 - 10"). Revision 0.7 asked for limits that stop pumping ("ช่วยจำกัดไม่ให้ปั้ม").

**The gift:** `POST /api/taisui/packet/open` with the sender's referral code. The server draws the amount, 5 to 10, and pays it through `applyLedger` with reason `qi:earn:taisui_packet`. A visitor who is not logged in sees the packet open, with "ล็อกอินเพื่อรับชี่"; the gift is paid when they open it again after login.

**Caps on the gift:** each is checked on the server, and none needs a new table. The claims are rows in the existing `bazi_qi_claim` (code `taisui_packet`, period key = the sender's id).

- once per receiver per sender, ever
- never from your own packet
- at most 3 paid packets per receiver per Thai day
- at most 20 paid opens per sender per Thai day, so a farm of fake receivers cannot drain one link

**Referrals:** today a code can be redeemed once per account, never your own, with no other limit. Each redemption pays the referrer 50 QI and the new member 30 QI. A proposed extra cap, at most 5 rewarded referrals per referrer per Thai day and 30 per 30 days, would apply to every referral, not only this page's. It goes in its own bazi PR so the owner can take it or leave it.

**Lantern:** one per member (`bazi_qi_claim`, code `taisui_lantern`), so the shared count cannot be pumped. The count is the number of those rows.

## Events (GA4, through `lib/analytics/track.ts`)

`taisui_open`, `taisui_form_submit`, `taisui_result`, `taisui_login_click`, `taisui_share` (`channel`), `taisui_packet_open`, `taisui_code_claim`, `taisui_lantern`. They carry no animal, element, birth or name; the allowlist refuses those keys anyway. `utm_*` stays on the page URL, which GA4 reads, and is kept across the login return.

## States

- **Loading:** the hero plays while the reading loads; the characters run in once it arrives.
- **Error:** Mu says the reading could not be loaded and offers to try again; the free scenes keep working.
- **Empty:** a member with no saved chart gets the sheet.

## Needs the owner or the team

- **Production database:** nothing. The gift and the lantern use the existing `bazi_qi_claim` and ledger tables, so no migration is needed.
- **Production switch:** turned on by a PR once the Sinse approves the content and the owner says so.
