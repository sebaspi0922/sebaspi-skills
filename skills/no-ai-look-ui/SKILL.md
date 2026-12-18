---
name: no-ai-look-ui
description: 'Designs and reviews interfaces so they do not look AI-generated: brief and art direction drawn from the subject, rules against model default styles, motion requested by name, dark mode and mobile, and a screenshot critique loop. Use whenever creating or polishing a website, landing page, portfolio, pricing page, dashboard, form, mobile app screen or visual component (HTML/CSS, React, Tailwind, shadcn, Lovable, Compose), even when the request does not say "design".'
license: MIT
---

# UI without the AI look

With no direction, a model returns the average of what it has seen, and banning one cliché only makes it jump to
the next (from Inter + violet to cream + serif + terracotta, or to near-black + neon + monospace). Character comes
from **positive direction drawn from the subject**; the "AI kit" goes away by **removing ornaments**; screenshots
catch the rest. You need all three. Evidence and sources: `references/sources.md`.

New UI: steps 1–5. Existing UI: "Review mode".

| If the request… | Read before writing code |
|---|---|
| has dark mode or is a mobile app | `references/dark-mode-and-mobile.md` |
| asks for animation, transitions, gestures or a scroll hero | `references/motion.md` |
| has data, forms or states (loading, empty, error) | `references/ui-vocabulary.md` |
| is something new and you can browse real sites | `references/references.md` |
| needs a copy-paste prompt (brief, critique, extract a style from a screenshot) | `references/prompts.md` |
| reaches the screenshot review | `references/visual-review.md` |

## 1. Brief (written, before opening the editor)
- **Subject, audience and main task** in one sentence. If the request doesn't say, propose one.
- **Surface type.** Product (operate, monitor, configure): no hero, no brochure lines, no decorative cards; it
  opens straight into the work, dense but organized. Persuasion (landing, portfolio): that is where heroes live.
- **Real content**: which data, names, states and text it shows. A closed list of sections or screens; anything
  not on the list is not added.
- **No invented claims** (testimonials, customer logos, user counts, awards, "the fastest"). Data the screen needs
  to make sense (prices, opening hours, rows, sample names) is filled with believable, mutually consistent sample
  values, and you say which ones are samples when you hand it over. Never visible brackets, "TBD", "$—" or lorem ipsum.
- **What rules**: if there is a brand, `DESIGN.md`, tokens or components in the repo, respect them. The brief's
  own words always win.

## 2. Art direction (before code)
1. **References**: if you can browse, 3–5 screenshots of products that solved the same problem; take **one**
   concrete decision from each. Mix sources; never clone a brand.
2. **Three moods drawn from the subject's physical world** (materials, place, time of day, craft). Write down your
   first instinct and drop it if any product in the category would land there (tech teal, artisanal cream, gamer neon).
3. **Token plan**: 4–6 named colors with roles, 1–2 type families with roles, a type scale with one big jump,
   radii, spacing and one motion idea. Layout as ASCII or one sentence.
4. **One memorable thing** specific to this product (the real object, an interaction, a typographic gesture).
   Everything else stays calm. In product UI it is usually how the content itself reads, not a new widget.
5. **Test against the average**: "would I land here for any similar request?" If yes, change that part and say what changed.

## 3. Variants (something new, or not yet approved)
3 files: **conservative**, **best reading of the brief** and **divergent**, differing in composition, type and
color, not just tone. Screenshots side by side; the user picks. Keep `v1`, `v2`…; to tune color or type, a
playground with live controls on the page itself.

## 4. Build (hard rules)
- **Remove before adding.** Every box, chip, icon, border, label and color earns its place; if deleting it loses
  no information, it goes. Hierarchy through size, weight, space and order, not containers. Don't swap one
  ornament for another (glass for chips, shadows for rings). Each piece of data appears once.
- **Tokens first** (`:root`/`@theme` or the toolkit theme); no loose hex values. With shadcn, Tailwind or Lovable,
  **replace** the theme instead of extending it: several tells come from their defaults.
- **Type** chosen for the subject, at most 2 families. Not Inter/Roboto/Arial/system-ui "just because", nor the
  reflex replacements (Space Grotesk, Geist, Fraunces). Numbers with `tabular-nums`; monospace only for code.
- **Cards** only for repeated or tappable items, radius ≤ 8 px; never a card inside a card. Sections as bands or flat layout.
- **Complete states**: loading, empty, error, success, offline.
- **Accessibility**: visible focus, targets ≥ 44 px (48 dp on Android), AA contrast in both modes, inputs ≥ 16 px
  on mobile web, labels on form fields.
- **Motion**: one orchestrated entrance or none; everything else answers an action. Ask for each animation by name
  (shared element, spring, morph, stagger, layout, rolling numbers, exit; on landings, one of the scroll heroes).
  Explicit properties (never `transition: all`) and `prefers-reduced-motion`. Vocabulary, durations and springs:
  `references/motion.md`.

## 5. Look (mandatory): screenshot → critique → fix
Reading code finds structural bugs; screenshots find the rest (clipped text, collisions, overflow, hierarchy).
Commands and craft checklist: `references/visual-review.md`.
1. Capture at 390 px and 1440 px (or the real device size), light and dark if both exist.
2. **Critique without editing**: at most 8 problems, worst first, each with what you see and the rule it breaks.
3. Fix that list and capture again. Passes: structure → type and spacing → AI tells.
4. Before handing over, on the last screenshot:
   - In 3 seconds, is it clear what matters and what to do?
   - If I swap the product name, would it work for another product? If yes, direction is missing.
   - One memorable thing and the rest calm? Does it fall into a model default the brief didn't ask for?
   - Each piece of data once, no gaps or invented claims, frequent actions with text and not just an icon?
   - States, focus, ≥ 44 px, AA, nothing clipped or overflowing at 360 px.
5. If a problem comes back twice, write it down as a project rule (`AGENTS.md`/`DESIGN.md`).

## Model defaults (don't use them unless the brief asks and you say so in the plan)
| Cluster | What it looks like | Instead |
|---|---|---|
| Generic SaaS | Inter, violet/indigo gradient, centered hero + 3 icon cards, stats strip, glass, blobs | Palette and type from the subject; the real product as the hero; one real number or none |
| Card kit | Everything in identical cards, same radius and soft shadow, icon in a colored square | Flat layout, one lead piece, space or rules to group |
| Template chrome | UPPERCASE eyebrow, "New" pill above the H1, `01/02/03` without a sequence, "A · B · C", → on every button, "LIVE" dot | Start with the title; metadata in one sentence; number only real steps |
| Cream editorial | ~`#F4F1EA` background, high-contrast serif, one italic or colored word, terracotta ~`#D97757` | Only if the subject calls for it |
| "Tech" dark | Near-black + acid or neon accent, monospace labels, hairlines everywhere, glow or aurora | Surface ladder, accent with meaning and no glow (`references/dark-mode-and-mobile.md`) |
| Dashboard kit | Summary card with a giant number + sparkline; status chips; progress rings; tinted banner; the same figure 3 times | The list or the content leads; status in the sentence, color only on the word ("Missing: burner knob 3") |
| Brochure copy | "Supercharge", "Unlock", "seamless", "Welcome back", invented numbers and testimonials | What it does and for whom; no claims nobody can back up |
| Template motion | Fade-up on every section, hover-lift on every card, `transition-all` | One entrance or none; motion that answers actions |

## Copy inside the UI
- Concrete verbs on buttons ("Save report", not "Submit"); the confirmation reuses the verb ("Report saved").
- In product UI, headings say what the area is ("Pending items"), not slogans.
- Errors say what happened and how to fix it, without apologizing. Empty states invite the next action.
- Plain language, no exclamation marks or emoji.

## Review mode (existing UI)
1. Capture before touching anything and critique without editing against the defaults table, the brief and
   `references/visual-review.md`.
   - Many tells: the problem is composition or direction. Do steps 1–2 for that screen; recoloring a template
     layout doesn't fix it.
   - Few tells and a real brand: fix only what you found. None: say so and stop.
2. Fix in this order: composition → spacing → color → copy and real content → type → details → motion.
   Keep features, real content and section order.
3. Capture afterwards and hand over a short report: before/after and what changed.

Includes ideas adapted from unslop (github.com/heydamir/unslop, CC BY 4.0, © heydamir); licenses and sources in
`references/sources.md`.
