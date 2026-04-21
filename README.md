# scroll-snap-test

Single-page proof-of-concept for a pinned "scroll-jacked" section inside an otherwise normally-scrolling page. Everything lives in `index.html` — no build step.

## What it does

- Page scrolls normally from top to bottom through a hero, two lorem sections, a pinned carousel, two more lorem sections.
- When the user reaches the pinned carousel, it locks in place.
- While pinned, each user gesture (one trackpad swipe / wheel notch / touch swipe / arrow key) snaps the carousel forward or back by exactly one panel.
- After the last panel, further forward input releases the pin and the page continues scrolling normally. Symmetric going back.

## Requirements the system needs to fulfil

1. **Mid-page pin.** Not a full-page takeover — the section lives inside a normal scrolling page, and the scroll-jack engages/disengages at its boundaries.
2. **One gesture = one snap.** A single trackpad flick, however hard, must advance only one panel. A "gesture" is explicitly an intentional user action, not a unit of wheel-delta.
3. **Trackpad-momentum absorption.** macOS trackpad momentum produces a near-continuous stream of wheel events for 1–3 seconds after the user lifts their fingers. That stream must NOT trigger follow-on snaps.
4. **Threshold entry reset.** When scroll crosses into the pinned section, any residual momentum from the scroll-*into* must not immediately trigger a snap — the user should have to produce a fresh intentional gesture to advance.
5. **Clean release.** At the first/last panel, a further forward/back gesture should release the pin and let native scroll resume naturally into the next page section.
6. **Works on touch.** Mobile swipes advance one panel per gesture.
7. **Keyboard too.** Arrow keys / PageUp / PageDown / Space advance panels when pinned.
8. **Responsive.** Layout works on mobile down to ~320px; no layout dependence on a specific viewport height.
9. **`prefers-reduced-motion`.** Panels snap instantly when the user requests reduced motion.

## Final architecture

We went through several approaches (see "History" below). The current solution combines three GSAP pieces with a custom wheel classifier.

### 1. Pin lifecycle — GSAP `ScrollTrigger`

```js
const pinST = ScrollTrigger.create({
  trigger: '#stickyOuter',
  pin: true,
  start: 'top top',
  end: '+=100%',
  onEnter / onEnterBack / onLeave / onLeaveBack: …
});
```

- `ScrollTrigger` pins `.sticky-outer` while its pin range (the viewport-height after `start`) is scrolled.
- `onEnter` / `onEnterBack` reset `current` to 0 or `COUNT - 1`, snap `track.yPercent` to the correct panel, and enable the scroll-lock observer.
- `onLeave` / `onLeaveBack` disable the scroll-lock observer.
- The panel carousel itself is a `.track` div with three absolutely-positioned panels stacked via CSS `translateY(0/100/200%)`. GSAP animates `track.yPercent` to slide between them.

### 2. Scroll clamp — second Observer via `ScrollTrigger.observe`

```js
const scrollLock = ScrollTrigger.observe({
  type: 'wheel,touch,scroll',
  preventDefault: true,
  allowClicks: true,
  onEnable:  self => { self.savedScroll = self.scrollY(); },
  onChangeY: self => self.scrollY(self.savedScroll),
});
```

- Per GSAP staff, browsers don't reliably honour `preventDefault` on wheel events during in-progress scroll. A single Observer with `preventDefault: true` isn't enough to hold scroll position.
- The second observer catches any leaked scroll-position change and immediately clamps it back to `savedScroll` (the scroll position at pin entry).
- Enabled only during the pin; disabled in `onLeave` / `onLeaveBack` and in `releasePin`.

### 3. Gesture classifier — inline Lethargy-style

We originally tried GSAP's `Observer` with `onUp` / `onDown` as the gesture source, but its `tolerance` parameter is a per-pixel-distance retrigger, not a per-gesture retrigger — a single hard flick fires `onDown` many times as the accumulated delta crosses the tolerance repeatedly. Post-snap cooldowns (fixed or wheel-silence-based) didn't reliably solve this because macOS trackpad momentum doesn't "go silent" within any reasonable window.

So: we ditched `Observer` for intent detection and replaced it with a **raw wheel listener** plus a small classifier inspired by the [Lethargy](https://github.com/d4nyll/lethargy) algorithm:

```js
function classifyWheel(deltaY) {
  // Returns { accept, reason }.
  // Accept if:
  //   - event magnitude is large AND arrived after a true quiet gap (≥150ms), OR
  //   - direction flipped vs the previous event, OR
  //   - magnitude spike: |deltaY| > recentMax × 1.6
  // Otherwise rejected as inertia tail.
}
```

- **Quiet gap** = 150ms. Fresh gestures have a natural pause before the first event; inertia is near-continuous.
- **Direction flip** = sign change vs the previous event. Inertia never reverses direction; a new gesture going the other way always does.
- **Magnitude spike** = the current event is ≥1.6× the max of recent history. Inertia monotonically decays; a new push arrives as a visible spike against the tail.
- **Tiny events** (`|deltaY| < 3`) are ignored wholesale — pure noise.

On pin entry (`onEnter` / `onEnterBack`), `resetWheelHistory()` clears the history buffer and sets `lastWheelTime = now`, so the first wheel event after entry has `gap = ~0` and can't clear the quiet-gap threshold. This is the **pin-entry reset** that absorbs scroll-into-section momentum.

### 4. Touch / keyboard

- Touch uses simple `touchstart` / `touchend` with a 40px threshold — one touch is inherently one gesture, no classifier needed.
- Keyboard listener for Arrow / PageUp / PageDown / Space.

### 5. Boundary release

```js
function releasePin(dir) {
  const targetY = dir > 0 ? pinST.end + 2 : pinST.start - 2;
  pinEngaged = false;
  scrollLock.disable();
  window.scrollTo({ top: targetY });
}
```

Hit the first/last panel, further gesture in the same direction → disable the scroll lock, scroll 2px past the pin range, let native scroll take over.

## Dependencies

- **GSAP 3.12.5** via CDN — `gsap.min.js`, `ScrollTrigger.min.js`, `Observer.min.js`. GSAP became 100% free (including these plugins) in April 2025 after the Webflow acquisition. No account / no install.
- No build tool, no bundler, no other packages.
- Python 3 standard library for the local dev server.

## Running locally

```sh
python3 -m http.server 8766
```

Then visit `http://localhost:8766/`.

## Hosting

Exposed via Tailscale serve at `/scroll-snap-test` on the host's tailnet:

```sh
/Applications/Tailscale.app/Contents/MacOS/Tailscale serve --bg --set-path=/scroll-snap-test http://localhost:8766
```

URL: `https://<tailnet-device>.tail158a6a.ts.net/scroll-snap-test/`

## File structure

- `index.html` — everything: HTML, CSS, and a single inline `<script>` IIFE containing the whole scroll-jack implementation (~200 lines).

Key constants at the top of the script:

| Constant | Default | What it tunes |
|---|---|---|
| `DURATION` | `0.75` | Panel-slide animation duration (seconds) |
| `QUIET_GAP_MS` | `150` | Wheel-silence threshold for "fresh" gesture acceptance |
| `SPIKE_FACTOR` | `1.6` | Magnitude ratio required to accept a spike |
| `MIN_MAG` | `3` | Wheel magnitude floor; smaller events ignored |
| `HISTORY_SIZE` | `8` | Rolling window size for classifier history |
| `TOUCH_THRESHOLD` | `40` | Pixel threshold for touch swipe vs tap |

## Logs

The script logs extensively to the console. On page load, open DevTools and scroll through — you'll see:

- `pin ENTER / ENTER-BACK / LEAVE / LEAVE-BACK` with scroll positions
- `wheel history reset (pin enter|enter-back)` at pin boundaries
- `scrollLock ENABLED / DISABLED` + `clamp #N: attempted → savedScroll` (throttled after the first few)
- `wheel ΔY=… ACCEPT | REJECT — <reason>` for every classified wheel event
- `touch START / END` with Δy
- `transition START / END` with panel indices and `yPercent`
- `boundary release` with target scroll position

## Known issues and open questions

1. **Visual flicker at pin boundary (unresolved).** When scrolling into the pin — most reliably when re-entering from below — there's a brief (~1 frame) visual glitch at the top of the viewport. We've traced it to ScrollTrigger's pin state sometimes lagging 1–2 frames behind the scroll position, so `pin ENTER-BACK` logs a `scrollY` that's already ~30px inside the pin range rather than at the exact boundary. For those 1–2 frames the sticky-outer is still in its "pin-passed" layout position and a slice of the empty pinSpacer shows at the viewport top. We tried:
   - `anticipatePin: 1` — made it subjectively worse.
   - A `pinEngaged` guard inside `scrollLock.onChangeY` — didn't fire; stray clamps weren't the culprit this time.
   - Bumping `RELEASE_MARGIN` from 2 → 100 — didn't help either.
   - Still open.

2. **Magnitude-spike threshold decays with the momentum tail.** `recentMax` is computed from the last ~7 events. As momentum decays from mag 50 → 3, `recentMax` decays with it, so a mid-decay blip of mag 5 satisfies `5 > 3 × 1.6`. Effect: a really hard single flick can still advance 1→2→3 in sequence, because mid-flick events keep clearing a progressively easier spike threshold. Proposed-but-not-implemented fix: track a **sticky flick-peak** (the max magnitude since the last fresh event / direction flip / pin reset) rather than a rolling max; a decay-tail event can't re-exceed the flick's original peak × 1.6, so only a genuinely bigger push counts as a new intent. Pair with an absolute minimum-spike-magnitude floor (`mag >= ~15`) as belt-and-braces.

3. **Small residual scroll drift at pin boundary.** Logs show `scrollY` moving ~30px between `pin LEAVE` and `pin ENTER-BACK` when user reverses direction at the boundary. Doesn't cause functional bugs but contributes to (1).

## History / journey

The current implementation is the result of several iterations — worth knowing if you're planning to change anything:

1. **Hand-rolled wheel handler** with direction flip + magnitude spike + cooldown heuristics. Worked OK but had brittle edge cases (momentum longer than cooldown, stale inertia state across pin entries, etc.).
2. **GSAP `Observer` + `ScrollTrigger` pin.** Researched as the canonical approach. Observer's `tolerance` is pixel-distance-based, not gesture-based, so hard flicks still produced multiple `onDown` callbacks, one per tolerance-crossing.
3. **Two-Observer pattern** (gesture Observer + `ScrollTrigger.observe` scroll-lock). The scroll-lock half solved the "preventDefault leaks scroll" problem; the gesture half still had the tolerance issue.
4. **Added post-snap cooldowns** (fixed, then wheel-silence-based). Trackpad momentum on macOS is near-continuous for 1–3 seconds, so neither cooldown reliably worked.
5. **Replaced the gesture Observer with a raw wheel listener + Lethargy-style classifier.** Current state. Matches the canonical "no library solves this end-to-end, combine ScrollTrigger pin + wheel classifier" recipe from battle-tested scroll-jackers.

Libraries we evaluated and rejected:
- `fullPage.js` — best-in-class momentum handling but commercial ($15–$159/yr) and takes over the whole page.
- Swiper.js — known trackpad-momentum issues (GitHub issues #6942, #6979, #3325, #1486 all open).
- `scroll-snap` (npm) — CSS-snap polyfill; doesn't intercept wheels, so momentum overshoots before it snaps.
- Lenis / locomotive-scroll — smooth-scroll libraries, explicitly not scroll-jackers.
- pagePiling.js / onepage-scroll — legacy, full-page, jQuery-era.
