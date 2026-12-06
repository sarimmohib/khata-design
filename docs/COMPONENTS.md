# Components

Every component, what it is for, and the decision behind it.

## Leaf block

The system's one surface. Tinted, ruled, spined, glossed, and **asymmetric** — tight
on the margin side, soft on the outer side.

```kotlin
fun Modifier.leafBlock(
    tint: Color,
    spine: Color,
    radius: Dp = 22.dp,
    tight: Dp = 6.dp,
    strength: Float = 1f,
    ruled: Boolean = true,
    spineWidth: Dp = 4.dp,
    gloss: Boolean = true,
): Modifier
```

| Parameter | What it does |
| --- | --- |
| `tint` | The wash. Usually a hue's `wash`, or a semantic wash. |
| `spine` | The stripe down the margin. **This carries meaning.** |
| `radius` | The outer corners. |
| `tight` | The margin corners. Kept small so leaves line up. |
| `strength` | Scales tint alpha. 1 is normal, 2.6 is "pressed", 0.8 is "settled". |
| `ruled` | Whether to draw the ledger texture. |
| `gloss` | Whether to draw the reflections. |

### The five layers

```kotlin
.clip(shape)
.background(tint.copy(alpha = alpha))        // 1. tint
.drawWithCache { /* rules */ }              // 2. texture
.border(0.8.dp, white60, shape)             // 3. border
.drawWithContent {
    drawContent()
    drawRect(spine, ...)                    // 4. spine
    // specular lip, edge reflection, caustic pool
}                                           // 5. gloss
```

### Why asymmetric

A uniform radius reads as a stack of cards. A tight margin edge and a soft outer edge
read as **leaves bound at a spine** — the ledger metaphor, made literal.

## Two-column head

The signature. Two columns split by a page rule, with the net figure beneath.

```
  ┌──────────────────────────────────────────────┐
  │▌ 3 OWE YOU · 1 YOU OWE · 6 SETTLED    ◐ ⇅ ⇕  │
  │▌                                             │
  │▌  I GAVE        │  I TOOK                    │
  │▌  35,765        │  37,938                    │
  │▌  ─────────────────────────────────────────  │
  │▌  YOU OWE THEM            Rs 2,173.00        │
  └──────────────────────────────────────────────┘
```

It is the one screen you could screenshot and know was this system. Nothing else in
the family has it.

## Amount column

Right-aligned, tabular, with an arrow and a sign.

```kotlin
@Composable
fun AmountColumn(
    minor: Long,
    symbol: String,
    direction: Direction?,
    hide: Boolean = false,
    size: Float = 15f,
    showSign: Boolean = true,
    minWidth: Dp = 104.dp,
)
```

- **Monospace** so a column of figures lines up and does not jitter as it changes.
- **Minimum width** so the column stays a column even with a small number.
- **Arrow + sign** so colour is never the only signal.
- **`hide`** replaces the figure with dots until tapped, for a phone in public.

## Settled stamp

A tilted outlined stamp: rotated 6°, no fill.

A settled account is **not the same as an empty one**. It was owed, then paid. A
zero that was never owed should read as neutral; a zero that was owed and paid
should read as *done*. The stamp is how the system says so.

This is the one deliberately non-flat element in the system.

## Screen header

A light, large title; a small tracked meta line; one action; a hairline beneath.

```kotlin
@Composable
fun ScreenHeader(
    title: String,
    meta: String,
    actionLabel: String? = null,
    onAction: (() -> Unit)? = null,
    onSettings: (() -> Unit)? = null,
)
```

The meta line is the system's connective tissue: counts, statuses, anything that
summarises the screen without being the subject of it.

## Ink sheet

The only menu. A slip slid up over a scrim, actions separated by hairlines, no
elevation.

```kotlin
@Composable
fun InkSheet(
    title: String,
    actions: List<SheetAction>,
    onDismiss: () -> Unit,
)
```

A sheet is the top of the screen, so back closes it rather than the screen beneath.
It has a drag handle, because a slip that slides up should be draggable down.

## Bottom action

The primary action, docked bottom-end, floating as a leaf so the list shows through
it.

```kotlin
@Composable
fun BottomAction(
    label: String,
    onClick: () -> Unit,
    icon: ImageVector? = null,
    bottomInset: Dp = 0.dp,
)
```

**`bottomInset` is not optional in practice.** It lifts the action clear of anything
else docked at the bottom — a tab strip, a system bar. Without it the action sits
underneath and becomes untappable. This is a real bug this system hit.

## Avatar

Initials in a circle, tinted by **hashing the initials** rather than by a stored
index:

```kotlin
val tint = Palette.Accents[(initials.hashCode() and 0x7FFFFFFF) % Palette.Accents.size]
```

Hashing means the colour is stable and derived — a person keeps their colour without
the database having to remember it, and two people with different initials almost
never collide.

## Pill and chip

A selectable tag, 16dp radius. Unselected shows the wash; selected gains a saturated
dot, so the current choice is unmistakable without a colour flood.

## Empty note

A title and a sentence. **No illustration.**

An illustration is a nice touch that costs a screen of vertical space on every empty
list. A sentence saying what to do is more useful and takes two lines.

## Mono button

Rounded, 40dp tall. Filled for the primary action, tonal for the rest. Press scales
to 0.97 over 90ms; no ripple.
