# Space and type

## Space

A 4dp grid. Nothing lands off it.

| Token | Comfortable | Compact |
| --- | --- | --- |
| `spaceXs` | 4dp | 2dp |
| `spaceSm` | 8dp | 6dp |
| `spaceMd` | 12dp | 12dp |
| `spaceLg` | 16dp | 12dp |
| `spaceXl` | 24dp | 20dp |
| Row height | 72dp | 64dp |
| Corner | 20dp | 18dp |
| Corner large | 24dp | 22dp |
| List bottom padding | 96dp | 88dp |

```kotlin
@Immutable
data class Dimens(
    val spaceXs: Dp = 4.dp,
    val spaceSm: Dp = 8.dp,
    val spaceMd: Dp = 12.dp,
    val spaceLg: Dp = 16.dp,
    val spaceXl: Dp = 24.dp,
    val rowHeight: Dp = 72.dp,
    val corner: Dp = 20.dp,
    val cornerLarge: Dp = 24.dp,
    val listBottomPadding: Dp = 96.dp,
)

val LocalDimens = staticCompositionLocalOf { ComfortableDimens }
```

**Minimum touch target: 48dp.** An accessibility floor, not a style choice.

**Page margin: 24dp.** Content starts here and returns here. The leaf's tight edge
sits 10dp outside it, so the spine reads as a margin rather than as part of the row.

**List bottom padding: 96dp.** Reserves room for the floating bottom action, so the
last row is never hidden behind it.

## Type

A light, large title with a small tracked meta line beneath. No monospace captions —
those belong to a printed, technical look this system is not using.

| Role | Size | Weight | Tracking | Line height |
| --- | --- | --- | --- | --- |
| Display | 28sp | Normal | 0 | 36sp |
| Headline | 24sp | Normal | 0 | 32sp |
| Title large | 20sp | Medium | 0 | — |
| Title | 16sp | Medium | 0.1sp | 24sp |
| Title small | 14sp | Medium | 0.1sp | 20sp |
| Body large | 15sp | Normal | 0 | 21sp |
| Body | 14sp | Normal | 0 | 20sp |
| Body small | 12sp | Normal | 0 | 17sp |
| Label | 11sp | Medium | 0 | 16sp |

### Figures

```kotlin
val AmountTextStyle = TextStyle(
    fontFamily = FontFamily.Monospace,
    fontWeight = FontWeight.Medium,
)
```

Monospace, so a column of amounts lines up and does not jitter as a value changes.
A proportional digit is a different width from the next, so a balance that animates
shifts the whole row sideways.

### Scaling

All sizes are in `sp`, so the app follows the system font scale. An in-app scale
multiplies the whole set:

```kotlin
fun khataTypography(scale: Float = 1f): Typography {
    fun sp(value: Float) = (value * scale).sp
    // ...
}
```

Scaling the whole set rather than individual roles keeps the hierarchy intact at
200%.

## Layout direction

Everything mirrors. The spine, the gloss, the page margin, the amount column.

```kotlin
CompositionLocalProvider(
    LocalLayoutDirection provides if (rtl) LayoutDirection.Rtl else LayoutDirection.Ltr,
)
```

The spine is drawn on the margin side, read from `layoutDirection`:

```kotlin
val x = if (layoutDirection == LayoutDirection.Ltr) 0f else size.width - w
drawRect(spine, topLeft = Offset(x, 0f), size = Size(w, size.height))
```

A ledger in Urdu should read right-to-left, spine and all.
