# GSAP Scroll-Triggered Animation Timeline

A pinned, scroll-scrubbed animation sequence built with **GSAP** and the **ScrollTrigger** plugin. As the user scrolls through the `.animation-section`, a single timeline drives a chain of visual reveals — an image clip-path reveal, a heading scale-in, striped clip-path wipes, a horizontal image-card slide, and a final text/image reveal.

## Tech Stack

- [GSAP](https://gsap.com/) — core animation engine
- [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) — scroll-based animation control
- Vanilla JS / CSS (bundler-agnostic, works with Vite, Webpack, etc.)

## Setup

```bash
npm install
```

```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
```

## How It Works

The timeline is created with a `scrollTrigger` config attached directly to it:

| Config | Value | Purpose |
|---|---|---|
| `trigger` | `.animation-section` | Element that drives the scroll progress |
| `start` | `top top` | Timeline begins when section top hits viewport top |
| `end` | `bottom -400%` | Extends scroll distance 4x the section height — gives the pin more scroll room to play the full sequence |
| `pin` | `true` | Locks `.animation-section` in place while the timeline plays |
| `scrub` | `true` | Ties timeline progress directly to scroll position (no independent playback) |
| `defaults.ease` | `linear` | All child tweens default to linear easing (typical for scrubbed animations, since the scrollbar itself provides the "easing") |

### Animation Sequence

1. **`.initial-image img`** — clip-path reveals from a collapsed polygon to a full rectangle (image "opens up")
2. **`.initial-image-content h1`** *(starts with previous, via `"<"`)* — scales up to `1`, appearing alongside the image reveal
3. **`.strip`** — clip-path insets animate open with a **negative stagger** (`-0.09`), so elements animate in reverse order, tightly overlapped
4. **`.image-cards-section`** *(starts `0.16s` before the previous tween ends, via `"-=0.16"`)* — slides horizontally by `-300%`
5. **`.final-text-reveal .imagereveal img`** *(starts with previous, via `"<"`)* — clip-path fully reveals
6. **`.final-text-reveal-content`** *(starts with previous, via `"<"`)* — slides to `x: 0`

### Position Parameter Cheatsheet

- `"<"` — start at the same time as the previous tween's **start**
- `"-=0.16"` — start `0.16s` **before** the previous tween ends (slight overlap)

## Required HTML/CSS Structure

For this timeline to work, your markup needs matching selectors:

```
.animation-section
  .initial-image
    img
  .initial-image-content
    h1
  .strip (multiple elements, since stagger is used)
  .image-cards-section
  .final-text-reveal
    .imagereveal
      img
    .final-text-reveal-content
```

Elements using `clipPath` should have an **initial clip-path set in CSS** (matching the "from" state) so there's no flash of unstyled content before JS runs.

## Notes / Gotchas

- `end: "bottom -400%"` is unusual — it means scroll distance continues *400% past* the section's own height. Adjust this value based on how much scroll "room" your sequence actually needs; too large and users scroll through empty pinned space, too small and the animation feels rushed.
- Since `scrub: true`, the timeline has no fixed duration in seconds — total scroll distance (`end - start`) determines the effective pace.
- `SplitText`, `Flip`, and `Draggable` are imported but unused in this snippet — remove unused imports in production to reduce bundle size, or wire them into future timeline steps.
