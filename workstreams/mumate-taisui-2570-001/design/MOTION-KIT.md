# MuMate motion kit

Recipes MuMate can reuse on any page, drawn from the study in [REFERENCE-SESHETA.md](REFERENCE-SESHETA.md). The names and code here are ours. The reference showed which values feel right; these recipes are written to fit MuMate's design system (`mootech-fe/DESIGN.md`) and are not a copy of its stylesheet.

## 1. Tokens

```css
:root {
  /* easing */
  --ease-out:   cubic-bezier(0.2, 0.8, 0.2, 1);   /* default for almost everything */
  --ease-pop:   cubic-bezier(0.3, 1.4, 0.4, 1);   /* small things that appear, with overshoot */
  --ease-mech:  cubic-bezier(0.6, 0, 0.25, 1);    /* physical parts: flaps, doors, lids */
  --ease-yank:  cubic-bezier(0.5, -0.4, 0.6, 1);  /* pull back, then leave */

  /* timing ladder */
  --t-micro: 200ms;   /* toggles, chips, toasts: 200–360ms */
  --t-ui:    450ms;   /* sheets, panels, cards */
  --t-scene: 700ms;   /* content entering, overlays, flips: 700–1100ms */
  --t-amb:   6s;      /* ambient loops: 5–7s, deliberately unequal */
}
```

Rules that made the reference feel calm:

- One default curve. A second or third curve only for a distinct physical meaning.
- Ambient motion is tiny (≤ 6 px, ≤ 1°) and the loop lengths differ (5.5 s, 6 s, 7 s) so they never beat together.
- Attention loops act only in a short slice of their cycle (the button nudges in the last 12% of 4.5 s), so most of the time nothing moves.
- Stagger by about 230 ms, never all at once.

## 2. Ambient layer

```css
@keyframes mm-float { 50% { transform: translateY(-6px); } }
@keyframes mm-sway  { 0%,100% { transform: rotate(-0.8deg); } 50% { transform: rotate(0.8deg); } }
@keyframes mm-breathe { 0%,100% { opacity: .75; } 50% { opacity: 1; } }
@keyframes mm-nudge { 0%,88%,100% { transform: none; } 92% { transform: rotate(-1.5deg) scale(1.02); } 96% { transform: rotate(1.2deg) scale(1.02); } }
@keyframes mm-sheen { 0%,55% { transform: translateX(-150%); } 85%,100% { transform: translateX(325%); } }

.mm-float   { animation: mm-float 5.5s ease-in-out infinite; }
.mm-sway    { animation: mm-sway 7s ease-in-out infinite; transform-origin: top center; }
.mm-breathe { animation: mm-breathe 6s ease-in-out infinite; }
.mm-cta     { animation: mm-nudge 4.5s ease-in-out infinite; }
.mm-cta::after { /* light bar */ animation: mm-sheen 3.6s ease-in-out infinite; }
```

Particles: about 50 small elements (or one canvas). Each rises the full height over 20–55 s with a ±6 px zigzag, plus its own twinkle; give each a random duration and a negative delay so the field is full at load.

## 3. Scroll-scrubbed scene

A tall section with a pinned stage. Scroll progress drives every layer; no timeline library is needed.

```js
// section height ≈ N screens; stage is position: sticky; top: 0; height: 100svh
const seg = (p, a, b) => Math.min(1, Math.max(0, (p - a) / (b - a)));
function frame() {
  const p = (scrollY - section.offsetTop) / (section.offsetHeight - innerHeight); // 0..1
  const shrink = seg(p, 0.00, 0.20);            // hero → medallion
  hero.style.transform = `translateY(${-210 * shrink}px) scale(${1 - 0.77 * shrink})`;
  lanterns.style.opacity = String(1 - seg(p, 0.00, 0.08));
  veil.style.opacity = String(seg(p, 0.02, 0.10));
  pillars.style.opacity = String(seg(p, 0.25, 0.32));
  wheel.style.opacity = String(seg(p, 0.50, 0.58));
  stat.style.opacity = String(seg(p, 0.85, 0.90));
}
addEventListener('scroll', () => requestAnimationFrame(frame), { passive: true });
```

- Write only `transform` and `opacity`. Read layout once per frame.
- A programmatic glide (after a form, say) uses easeInOutQuad and is cancelled by any `wheel`, `touchstart` or `keydown`.
- Heights: give short phones their own segment table (the reference uses five height breakpoints between 660 and 760 px).

## 4. Reveal and pop

```css
@keyframes mm-rise { from { opacity: 0; transform: translateY(18px); } }
.scene.in > * { animation: mm-rise var(--t-scene) var(--ease-out) both; }
.scene.in > *:nth-child(2) { animation-delay: 80ms; }   /* small stagger */

@keyframes mm-thud { 25% { transform: translate(-3px, 6px) scale(.965) rotate(-.7deg); } 55% { transform: translate(2px,-1px) rotate(.4deg); } }
.coin.hit { animation: mm-thud 500ms cubic-bezier(.3,.7,.4,1) both; }

.chip { transition: transform 360ms var(--ease-pop) var(--d, 0ms), opacity 160ms linear var(--d, 0ms); }
```

- Use an IntersectionObserver to add `.in` once per scene.
- Coin flip: `rotateY(180deg)` with `backface-visibility: hidden` on two faces, 700 ms `--ease-out`, staggered 230 ms; finish with `mm-thud`.

## 5. Medal pin and ready glow

```css
@keyframes mm-pin {
  0%   { opacity: 0; transform: translateY(-140px) scale(1.9) rotate(-14deg); }
  68%  { opacity: 1; transform: translateY(5px) scale(.92) rotate(3deg); }
  84%  { transform: translateY(-2px) scale(1.03); }
  100% { opacity: 1; transform: none; }
}
.share-card .medal { animation: mm-pin 720ms var(--ease-out) both; }
.share-card .medal:nth-child(n) { animation-delay: calc(var(--i) * 230ms); }
```

Then one gold ring pulse on the card about 1.5 s after the first medal lands.

## 6. Envelope choreography

| t (ms) | Part | Motion |
|---|---|---|
| idle | seal | ring pulse, 1.6 s loop |
| 0 | seal | pulls back, then leaves: 350 ms `--ease-yank` |
| 0 | flap | rotateX open, 750 ms `--ease-mech`; swap z-index at 380 ms so it ends behind the card |
| 120 | card | slides up out of the envelope, 1 s `--ease-out` |
| 0 | rays | burst behind, opacity 700 ms and scale 1.6 s |
| 0 | flakes | 14 pieces fall 2.2 s, random left, x drift and rotation |
| 0 | device | `navigator.vibrate(25)` where allowed |
| 3000 | flow | continue on its own; a skip control is always visible |

## 7. Story deck

- Progress bars per card; tap right half for next, left for back; swipe both ways.
- A card longer than the screen scrolls inside; "next" only after its end, and the bottom hint says which.
- Each card enters with `mm-rise` on its children.

## 8. Shared-element zoom

Measure the tapped tile, place a clone over it, animate the clone to the centre (transform only) over 800 ms `--ease-out`, then fade the body in (550 ms). Prev and next turn the medallion with `rotateY(±120deg)` → 0 in 700 ms. Keep a deep link (`#z-<animal>`) and restore it on back.

## 9. Bottom sheet

Transform from below, 450 ms `--ease-out`. While dragging, turn the transition off and follow the finger; on release, close past one third or snap back.

## 10. Reduced motion and cost

- `@media (prefers-reduced-motion: reduce)`: no animations or transitions; scroll scenes become still frames in order; programmatic glides jump.
- Only `transform` and `opacity` animate. No layout properties.
- Images WebP, sized per screen, loaded when needed, never in the service worker precache.
- Test on a low-end phone profile; drop particles first if frames fall.
