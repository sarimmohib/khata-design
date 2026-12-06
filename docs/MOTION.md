# Motion

**A page being turned, not a game.**

## Tokens

| Token | Duration | Use |
| --- | --- | --- |
| `SCREEN_MS` | 180 | Screen transitions |
| `SHEET_MS` | 200 | Sheets sliding up |
| `ROW_MS` | 140 | Row insert, remove, reorder |
| `PRESS_MS` | 90 | Button press |

All with `FastOutSlowIn` easing.

## The rules

**1. Only alpha, translation and scale animate.**

These three are GPU-composited. Animating anything else — width, padding, a colour
interpolated through a layout pass — triggers layout or recomposition on every
frame, and a 140ms animation that causes sixty layout passes is not smooth, it is
just slow.

**2. Durations stay short.**

Navigation should never feel like waiting. A screen transition over 180ms is felt as
instant; over 400ms it is felt as lag. The longest value in the system is 200ms, and
that is for a sheet, which has farther to travel.

**3. Reduce-motion replaces every spec with `snap`.**

```kotlin
fun alphaSpec(ms: Int, enabled: Boolean) =
    if (enabled) tween<Float>(ms, easing = Easing) else snap<Float>()
```

State changes become instant. The system never removes feedback, only the travel —
a press still changes the surface, it just does not scale.

**4. A press is 0.97 scale over 90ms.**

That is the whole press animation. No ripple, no colour flood, no bounce.

**5. Sheets slide 24dp while fading in.**

Not the full height. A full-height slide over 200ms is too much movement for a menu.
24dp plus an alpha fade reads as "this came up" without the travel.

**6. Figures do not animate.**

An animated number recomposes on every frame of its travel, and a balance that
counts up is a cliché that costs real work. The balance updates instantly.

## Implementation

```kotlin
object Motion {
    const val SCREEN_MS = 180
    const val SHEET_MS = 200
    const val ROW_MS = 140
    const val PRESS_MS = 90

    val Easing = FastOutSlowInEasing

    fun alphaSpec(ms: Int, enabled: Boolean) =
        if (enabled) tween<Float>(ms, easing = Easing) else snap<Float>()
}

/** False means no transitions at all, for people who prefer still interfaces. */
val LocalMotionEnabled = compositionLocalOf { true }
```

### Press

```kotlin
val interaction = remember { MutableInteractionSource() }
val pressed by interaction.collectIsPressedAsState()
val pressScale by animateFloatAsState(
    targetValue = if (motion && pressed) 0.97f else 1f,
    animationSpec = Motion.alphaSpec(Motion.PRESS_MS, motion),
    label = "button-press",
)

Box(
    Modifier
        .graphicsLayer { scaleX = pressScale; scaleY = pressScale }
        .clickable(interactionSource = interaction, indication = null) { onClick() }
)
```

`indication = null` removes the Material ripple. The scale is the feedback.

### Sheet

```kotlin
val sheetProgress = remember { Animatable(if (motion) 0f else 1f) }
LaunchedEffect(motion) {
    if (motion) sheetProgress.animateTo(1f, Motion.alphaSpec(Motion.SHEET_MS, true))
}

Column(
    Modifier.graphicsLayer {
        alpha = sheetProgress.value
        translationY = (1f - sheetProgress.value) * 24f
    }
)
```

Starting at 0 with motion on, and at 1 with it off, means the sheet is fully visible
on the first frame when reduce-motion is on — no flash, no travel.

### List rows

Rows animate in and out with `Modifier.animateItem()`, which uses `ROW_MS`. Rows are
keyed on a stable id so a row keeps its state and layout when the rows above it
change.

## What does not animate

- **Colour changes.** A tint swap is instant. Interpolating a wash reads as a
  flicker at these durations.
- **Layout.** A row does not grow. It appears.
- **The spine.** It is drawn, not transitioned.
- **Text.** No typewriter effect, no counter.
