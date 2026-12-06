# Accessibility

## Colour is never the only signal

Roughly 1 in 12 men has some form of colour-vision deficiency, and red and green are
the pair they lose first. This system uses red and green for the two directions.

So every amount carries three signals:

1. **An arrow** — up for incoming, down for outgoing
2. **A sign** — `+` or `−`
3. **A colour** — green or red

And every card carries the status **in words**: "Owes you", "You owe them", "All
settled". A user should never have to decode a sign.

```kotlin
Text(
    text = when (direction) {
        Direction.GAVE -> "Owes you"
        Direction.TOOK -> "You owe them"
        null -> "All settled"
    },
)
```

## Contrast is solved per hue

Text and strong tones are walked to the WCAG floor against their own wash:

- `strong` on `wash`: **≥ 3.0:1**
- `text` on `wash`: **≥ 4.5:1**

See [COLOUR.md](COLOUR.md) for why a fixed lightness does not work.

## 48dp minimum touch target

Nothing interactive is smaller. A floor, not a style choice.

```kotlin
val MinTouchTarget: Dp = 48.dp
```

## Type scales with the system

All sizes in `sp`. An in-app scale multiplies the whole set, so the hierarchy
survives at 200%.

## Reduce-motion is honoured

Every animation becomes `snap`. The system never removes feedback, only the travel.

```kotlin
val LocalMotionEnabled = compositionLocalOf { true }
```

## Right-to-left is real

The spine, the gloss, the margin and the amount column all mirror. See
[SPACE_AND_TYPE.md](SPACE_AND_TYPE.md).

## Content descriptions

Every control has one, including the ones that are only an icon:

```kotlin
Icon(
    imageVector = if (hidden) Icons.Outlined.VisibilityOff else Icons.Outlined.Visibility,
    contentDescription = if (hidden) "Show amounts" else "Hide amounts",
)
```

A masked figure announces itself as hidden rather than reading out dots:

```kotlin
val description = if (shown) {
    "I gave Rs 300.00"
} else {
    "Amount hidden, tap to show"
}
```

Decorative icons get `contentDescription = null` so a screen reader does not read
them out.

## Privacy mode

Figures can be masked with dots until tapped, for a phone in a public place. The
setting applies to the home summary, every card and the amount column.

## Colour-blind-safe check

A test asserts the two direction hues are at least 120° apart on the wheel, so they
differ in hue as well as in lightness:

```kotlin
@Test
fun `the two directions are far apart on the wheel`() {
    val gap = abs(gaveHue - owedHue)
    val shortest = minOf(gap, 360f - gap)
    assertTrue(shortest >= 120f)
}
```

And another asserts no category sits on a reserved hue, so nothing can be mistaken
for a direction.
