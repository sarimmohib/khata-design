# Ledger — a design system for money apps

**A design language for apps where two things must never be confused: money coming
to you, and money you owe.**

Ledger is the visual system behind [Khata](https://github.com/sarimmohib/khata), an
Android ledger app. It is extracted here so it can be read, argued with, and reused
without reading an app's source.

It is not a component library. It is a set of decisions, with the reasoning attached,
so you can reproduce the look in whatever framework you like.

---

## 1. The idea

A ledger is a page with **two columns and a margin**. That is the whole metaphor, and
every part of this system is derived from it.

- **Two columns** — the two directions money can move. They sit side by side, split
  by a rule, because the difference between them is the entire point of the app.
- **A margin** — the spine. Every row carries a coloured stripe down its margin side
  saying which way the money went, so direction is readable before a word is read.
- **A page** — warm paper, not white. A ledger is a book, and a book is not a
  spreadsheet.

Most money apps are a list of numbers with a colour on the sign. This one is a page
you can read down.

---

## 2. Colour

### 2.1 The semantic pair

Two colours carry meaning, and they are the strongest pair the colour wheel offers:

| Meaning | Hue | Why |
| --- | --- | --- |
| **Owed to you** | Green, 152° | Positive, incoming, growth. The near-universal convention. |
| **You owe** | Red, 354° | Debt, attention, urgency. The near-universal convention. |

They sit **146° apart — near-complementary**. That is deliberate: two things that
must never be confused should be as far apart as the wheel allows, and they should
match what people already believe. A user should not have to learn which colour
means what.

> **Never rely on colour alone.** Every amount in Ledger also carries an arrow and a
> sign. Roughly 1 in 12 men has some form of colour-vision deficiency; red and green
> are the pair they lose first. The colour is reinforcement, never the message.

### 2.2 The rotation

Twelve hues fill the wheel between the semantic pair. Categories, avatars, charts and
tags draw from them.

| Name | Degrees | Typical use |
| --- | --- | --- |
| Red | 354° | **Reserved — "you owe"** |
| Orange | 24° | Food |
| Gold | 46° | Other, attention |
| Leaf | 128° | Nature, outdoors |
| Green | 152° | **Reserved — "owed to you"** |
| Teal | 176° | Transport, neutral information |
| Cyan | 198° | Drinks |
| Blue | 218° | Bills, structure |
| Indigo | 252° | Deep accent |
| Violet | 278° | Loans, settlements |
| Magenta | 312° | Gifts |
| Rose | 335° | Health |

**Red and green are reserved.** No category may use them. If a category could be
mistaken for a direction, the system has failed.

The 60°–110° band is skipped: at the saturation this system uses, yellow-green turns
olive and reads as mud.

### 2.3 Generation, not selection

Colours are **generated from a hue angle**, never hand-picked. Every hue is built
from the same HSL recipe per tone:

| Tone | Light mode | Dark mode | Use |
| --- | --- | --- | --- |
| `strong` | S 0.74, L solved for contrast | S 0.78, L 0.64 | Figures, spines, chart bars |
| `text` | S 0.74, L solved for contrast | S 0.82, L solved | Any text on that hue's wash |
| `wash` | S 0.86, L 0.91 | S 0.46, L 0.19 | Container tints |
| `deep` | S 0.78, L 0.80 | S 0.52, L 0.29 | Pressed and selected states |

Because every hue uses the same saturation and lightness at each tone, **no colour
shouts over the others**. A twelve-hue palette hand-picked by eye always has three
colours that dominate and nine that disappear.

### 2.4 Contrast is solved, not assumed

Yellow, gold and green carry far more luminance than red or blue at the same HSL
lightness. A figure at one fixed lightness would vanish on its own wash for those
hues.

So the `text` and `strong` tones are **solved per hue** — the lightness is walked
down until it clears the WCAG floor against that hue's own wash:

- `strong` on `wash`: **≥ 3.0:1** (large text, graphics)
- `text` on `wash`: **≥ 4.5:1** (body text)

This is why the palette has a function in it. A static colour list cannot be both
colourful and readable; a generated one can.

### 2.5 Neutrals

Warm, not grey. A warm page holds both a green and a red without either looking
dirty — a cool grey makes red look hot and green look sickly.

| Role | Light | Dark |
| --- | --- | --- |
| `Bone` — the page | `#F6F2EA` | `#141310` |
| `Paper` — raised surfaces | `#FDFBF6` | `#1B1A16` |
| `Ink` — text | `#1A1814` | `#F0EBE0` |
| `Muted` — secondary text | `#6B6558` | `#B5AE9E` |
| `Faint` — tertiary, rules | `#9D9686` | `#857E6E` |

### 2.6 Rules

- **No gradients.** Depth comes from translucency, texture and a lit edge. A
  gradient is a 2010s signifier and this system does not use one.
- **No shadows.** Separation is a hairline or a tonal step. Where a surface must
  lift, it gets a specular lip, not a drop shadow.
- **Colour is free, but never arbitrary.** Same hue family, same loudness, reserved
  semantics respected.

---

## 3. Surfaces

### 3.1 The leaf block

The system's one surface. A block that is **tight on the margin side and soft on the
outer side**, like a page leaf.

```
  ┌─ 6dp ───────────────────────────────────────── 22dp ─┐
  │▌                                                     │
  │▌  spine (4dp)                              radius    │
  │▌                                                     │
  └─────────────────────────────────────────────────────┘
   tight                                     soft
```

Why asymmetric: the tight edge sits against the margin and lines up down the page,
so a column of leaves reads as one bound spine. A uniform radius would read as a
stack of cards, which is the wrong metaphor.

The block has five layers, bottom to top:

1. **Tint** — the wash, at 26% alpha (28% dark), scaled by `strength`
2. **Rules** — horizontal ledger lines, one per 8dp, at 30% white
3. **Border** — 0.8dp at 60% white (12% dark)
4. **Spine** — 4dp, saturated, on the margin side
5. **Gloss** — a specular lip, an edge reflection, and a caustic pool

### 3.2 Gloss

Three drawn layers that make a flat block read as glass — all geometry, no gradient:

- **Specular lip** — a 1.5dp band of 55% white along the top edge. Light catching
  the rim.
- **Edge reflection** — 1dp of 28% white down the outer edge, where the curve is.
- **Caustic pool** — a radial wash of 22% white in the lower outer corner, fading to
  zero. Light gathers in a thick pane.

All three mirror with the layout direction.

### 3.3 Texture as depth

Rules are drawn as a **repeating 8dp tile**, one line per tile, so a block costs a
single textured fill. Drawing each line separately meant sixty-odd anti-aliased
strokes per row, on every frame of a scroll.

---

## 4. Type

A light, large title with a small tracked-out meta line beneath it. No monospace
captions — those belong to a printed, technical look this system is not using.

| Role | Size | Weight | Tracking |
| --- | --- | --- | --- |
| Display | 28sp | Normal | 0 |
| Headline | 24sp | Normal | 0 |
| Title large | 20sp | Medium | 0 |
| Title | 16sp | Medium | 0.1sp |
| Title small | 14sp | Medium | 0.1sp |
| Body large | 15sp | Normal | 0 |
| Body | 14sp | Normal | 0 |
| Body small | 12sp | Normal | 0 |
| Label | 11sp | Medium | 0 |

**Figures are monospace and right-aligned.** A column of amounts must line up, and a
proportional digit changes width as it changes, so a balance jitters as it animates.
Figures hold a minimum width so the column stays a column.

---

## 5. Space

A 4dp grid. Nothing lands off it.

| Token | Comfortable | Compact |
| --- | --- | --- |
| `spaceXs` | 4dp | 2dp |
| `spaceSm` | 8dp | 6dp |
| `spaceMd` | 12dp | 10dp |
| `spaceLg` | 16dp | 12dp |
| `spaceXl` | 24dp | 20dp |
| Row height | 72dp | 64dp |
| Corner | 20dp | 18dp |
| Corner large | 24dp | 22dp |

**Minimum touch target: 48dp.** Nothing interactive is ever smaller. This is an
accessibility floor, not a style choice.

**Page margin: 24dp.** Content starts here and returns here. The leaf's tight edge
sits 10dp outside it, so the spine reads as a margin rather than as part of the row.

---

## 6. Motion

**A page being turned, not a game.**

| Token | Duration | Use |
| --- | --- | --- |
| `SCREEN_MS` | 180 | Screen transitions |
| `SHEET_MS` | 200 | Sheets sliding up |
| `ROW_MS` | 140 | Row insert, remove, reorder |
| `PRESS_MS` | 90 | Button press |

All with `FastOutSlowIn` easing.

**Rules**

- Only **alpha, translation and scale** animate. These are GPU-composited; animating
  anything else triggers layout or recomposition on every frame.
- Durations are short enough that navigation never feels like waiting.
- **Reduce-motion replaces every spec with `snap`.** State changes become instant.
  The system never removes feedback, only the travel.

A press scales to 0.97 and back in 90ms. That is the whole press animation.

---

## 7. Components

| Component | What it is |
| --- | --- |
| **Leaf block** | The surface. Tinted, ruled, spined, glossed. |
| **Two-column head** | The signature: two columns split by a page rule, net figure beneath. |
| **Amount column** | Right-aligned tabular figure with arrow and sign. |
| **Settled stamp** | A tilted outlined stamp. A settled account is not the same as an empty one — it was owed, then paid. |
| **Screen header** | Title, tracked meta line, one action, a hairline. |
| **Ink sheet** | The only menu: a slip slid over a scrim, actions split by hairlines. |
| **Bottom action** | The primary action, docked bottom-end, floating as a leaf. |
| **Avatar** | Initials in a circle, tinted by hashing the initials. |
| **Pill / chip** | A selectable tag, 16dp radius. |
| **Empty note** | A title and a sentence. No illustration. |

### The settled stamp

The one deliberately non-flat element: rotated 6°, outlined, no fill. A paid bill
gets stamped. A zero balance that was *never* owed is different from one that was
owed and paid, and the stamp is how the system says so.

---

## 8. Performance

Design decisions that are also performance decisions.

**Rules as a cached tile.** The ledger texture is one small `ImageBitmap` per
(spacing, colour) pair, drawn as a single shader fill. See §3.3.

**Hues are memoised.** A `Hue` is built once per (angle, mode) and cached. Twelve
hues × two modes, built at theme change, not per frame.

**Palette writes are guarded.** Every `Palette` property is observable state, and
`apply` only assigns when the value actually changes. An unguarded write makes
composition chase its own tail.

**Lists key on stable ids.** A row keeps its state and its layout when the rows above
it change. Derived values — running balances, group headers — are computed once per
data change inside `remember`, not per recomposition.

**Group headers are precomputed.** The list is walked once to find header positions,
rather than comparing each row to its neighbour during layout.

**Gloss is cached per block size.** The specular lip, edge reflection and caustic
pool are all inside a `drawWithCache` block, so the geometry is computed once per
size and not per frame.

**Figures do not animate by default.** An animated number recomposes on every frame
of its travel. The balance updates instantly; only an explicit transition animates,
and reduce-motion disables it.

**Minification matters.** The release build shrinks the APK from 19MB to 2.5MB and
installs the baseline profiles Compose ships, so the first launch is precompiled
rather than interpreted.

---

## 9. Accessibility

- **Colour is never the only signal.** Direction always carries an arrow and a sign.
- **Contrast is solved per hue.** See §2.4.
- **48dp minimum touch target.** See §5.
- **Type scales with the system.** All sizes are in `sp`; an in-app scale multiplies
  the whole set.
- **Right-to-left is real.** The spine, the gloss and the page margin all mirror.
- **Reduce-motion is honoured.** Every animation becomes `snap`.
- **Content descriptions on every control**, including "Amount hidden, tap to show"
  for masked figures.
- **Privacy mode** masks figures with dots until tapped, for a phone in a public
  place.

---

## 10. Reusing this

Everything above is a decision, not a dependency. To reproduce it:

1. Pick your two semantic hues — the pair that must never be confused.
2. Generate every other hue from angles, at one saturation and lightness per tone.
3. Solve text lightness per hue for contrast.
4. Reserve the semantic hues so nothing else can borrow them.
5. Build one surface primitive with the tight/soft asymmetry and a meaning-carrying
   spine.
6. Animate only alpha, translation and scale, and make reduce-motion instant.

The reference implementation is
[`Palette.kt`](https://github.com/sarimmohib/khata/blob/main/app/src/main/java/com/sarim/khata/ui/theme/Palette.kt)
and
[`Ledger.kt`](https://github.com/sarimmohib/khata/blob/main/app/src/main/java/com/sarim/khata/ui/components/Ledger.kt).

---

## Licence

MIT.
