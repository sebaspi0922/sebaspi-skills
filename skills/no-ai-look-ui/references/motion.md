# Motion: ask for it by name

## Contents
- Motion vocabulary (techniques and starting values)
- Scroll heroes for landing pages
- Principles for things you touch or drag
- Reduced motion
- Example prompt and sources

## Motion vocabulary
Don't write "animate it": name the technique. Adapted from Amish Gadhia's post (@ux.amish, *Stop telling AI to
"animate it"*, Dec 2026, https://www.instagram.com/p/Dgqj0JIllbl/), with the numbers checked against Material 3,
Apple HIG, Motion and web.dev (links below). The durations are Material-style starting points to test, not
accessibility requirements; Motion documents one implementation, and native toolkits (Slint, Flutter, Compose,
SwiftUI) apply the same ideas with their own animation APIs.

Every motion request: **trigger → object → change → end state**. If the motion clarifies nothing, leave it out.

| Technique | Use it for | Starting values |
|---|---|---|
| Enter / exit | Something local appears or leaves | Enter 200 ms decelerating; exit 150 ms accelerating. Never block interaction. Hover, focus, menus: 150–200 ms |
| Shared element | The same object moving between views | Stable ID on both sides, ~300 ms, same path back |
| Layout | Neighbours reflow after an insert, remove or resize | ~200 ms; move boxes, don't scale text |
| Morph | Same control, new state (button → spinner → check) | ~150 ms. The real event drives it; never fake success |
| Spring | Releasing a gesture (drag, flick, sheet) | No fixed duration. In Motion try mass 1, stiffness 400, damping 40 (no bounce); 28 if a bounce fits |
| Stagger | Presenting a group for the first time | 40 ms between starts, 120 ms max total delay; only on first presentation |
| Rolling numbers | Summary figures that change | ~150 ms; summaries only, never numbers the user is typing or capturing |

## Scroll heroes a model won't propose on its own
From a Threads post by Kopp (Dec 2026). Persuasion pages only (landing, portfolio, public product page). Pick
**one** per page by name, with a static fallback under `prefers-reduced-motion`, never blocking content:
1. **Expanding frame:** a small centered image or video grows with scroll until it fills the screen.
2. **Shrinking hero:** a full-screen hero shrinks into a card or frame inside the page.
3. **Logo swipe:** the logo or wordmark sweeps across and reveals the next section (curtain transition).
4. **Oversized type:** a headline wider than the screen, cropped by the edges, sliding with scroll.
5. **Masked video:** video visible only inside the headline letters (`background-clip: text` or an SVG mask).
6. **Sliding wordmark:** the big name slides horizontally, tied to scroll (not an infinite marquee).
7. **Circle reveal:** a growing `clip-path: circle()` from a point (cursor or button) reveals the next scene.
Tools: CSS scroll-driven animations (`animation-timeline: scroll()/view()`) first; GSAP ScrollTrigger only for
pinning or fine scrubbing. Check that LCP doesn't get worse.

## Principles for things you touch or drag
From Apple's *Designing Fluid Interfaces* (WWDC 2018). For the formulas and code (flick projection,
rubber-banding, velocity hand-off), see Emil Kowalski's `apple-design` skill:
https://github.com/emilkowalski/skills/tree/main/skills/apple-design (MIT).
- Respond on press, not on release (`:active`, e.g. `scale(0.97)` in 100 ms); confirm on release.
- Drag 1:1: the object stays under the finger from where it was grabbed (`setPointerCapture`).
- Springs instead of fixed durations; bounce only when the gesture carried momentum. A menu that appears doesn't bounce.
- Always interruptible: a new animation starts from the value on screen and inherits its velocity.
- On release, pass the finger's velocity to the spring; choose the destination from where the flick would end.
- Past a limit, resist progressively (rubber-banding) instead of stopping dead.
- Enter and leave along the same path, growing from whatever opened it (`transform-origin` on the trigger).
- Preload and decode images or video before animating a content change (`await img.decode()`), or the animation
  runs with the old content and jumps at the end.

## Reduced motion
- Respect the system setting, including changes while the page or app is open.
- Under reduced motion: no travel, zoom, line drawing, bounce, rolling digits or cascades. Show the end state
  at once or with a fade ≤ 100 ms.
- Keep focus, text and progress feedback; reduced motion is not "no feedback".
- Never depend on an animation finishing to complete an action.

## Example prompt
> When the user taps "Add to list" (trigger), the new row (object) enters from 8 px below with a 200 ms
> decelerating fade (change) and the rows below shift down with a 200 ms layout animation (end state: row in
> place, focus on its name field). With reduced motion, show the row immediately.

## Sources
- Material 3, applying easing and duration — https://m3.material.io/styles/motion/easing-and-duration/applying-easing-duration
- Material 3, motion tokens — https://m3.material.io/styles/motion/easing-and-duration/tokens-specs
- Apple HIG, Motion — https://developer.apple.com/design/human-interface-guidelines/motion
- Motion: transitions and springs — https://motion.dev/docs/react-transitions · stagger — https://motion.dev/docs/stagger ·
  layout and shared elements — https://motion.dev/docs/react-layout-animations · exit — https://motion.dev/docs/react-animate-presence ·
  accessibility — https://motion.dev/docs/react-accessibility
- web.dev, `prefers-reduced-motion` — https://web.dev/articles/prefers-reduced-motion
