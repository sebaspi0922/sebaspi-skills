# Interface vocabulary (ask for it by name)

"Make it look better" or "make it pop" tells the model nothing. Name the pattern and the model builds what you pictured.
Source: Amish Gadhia (ux.amish), carousel from 29 Nov 2026. The list is his; the one-liners are ours, written to this
skill's rules.

| Term | What it is | Ask for it like this |
|---|---|---|
| Visual hierarchy | deciding what is seen first, second and third | "One thing dominates the screen: X. Everything else steps down in size, weight or contrast." |
| Proximity | related things sit together, unrelated things apart | "Group with space, not boxes: less space inside a group than between groups." |
| Optical alignment | centring by eye, not by bounding box | "Optically correct play icons, arrows and all-caps text inside buttons." |
| Tabular numbers | equal-width digits that don't jiggle when they change | "`font-variant-numeric: tabular-nums` on prices, counters, tables and timers." |
| Skeleton loader | the shape of the content while it loads | "A skeleton with the real content's shape, no spinner, no heavy shimmer." |
| Empty state | what a screen says before it has data | "An empty state with one line on what goes here and the action to fill it; no stock illustration." |
| Optimistic UI | updates instantly, syncs in the background | "Apply the change immediately and roll back with a notice if the server fails." |
| Progressive disclosure | basics first, advanced later | "Advanced options folded behind 'More options'; the main path works without them." |

Before shipping a screen with data, check all four states (loading, empty, error, filled) and that figures use
tabular-nums.
