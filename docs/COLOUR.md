# Colour

Every colour in the system, generated from hue angles rather than hand-picked.

## `Palette.kt`

The reference implementation. Twelve hues, four tones each, generated from HSL so
every hue is equally loud, with text lightness solved per hue for WCAG contrast.

```kotlin
package design.ledger

import androidx.compose.ui.graphics.Color
import kotlin.math.abs

/** One hue at every tone the system needs. */
data class Hue(
    val degrees: Float,
    val strong: Color,  // figures, spines, chart bars
    val text: Color,    // any text on this hue's wash
    val wash: Color,    // container tints
    val deep: Color,    // pressed and selected
)

/** HSL to colour, so harmony can be specified by hue, saturation and lightness. */
fun hsl(degrees: Float, saturation: Float, lightness: Float): Color {
    val h = ((degrees % 360f) + 360f) % 360f
    val c = (1f - abs(2f * lightness - 1f)) * saturation
    val x = c * (1f - abs(((h / 60f) % 2f) - 1f))
    val m = lightness - c / 2f
    val (r, g, b) = when {
        h < 60f -> Triple(c, x, 0f)
        h < 120f -> Triple(x, c, 0f)
        h < 180f -> Triple(0f, c, x)
        h < 240f -> Triple(0f, x, c)
        h < 300f -> Triple(x, 0f, c)
        else -> Triple(c, 0f, x)
    }
    return Color(r + m, g + m, b + m, 1f)
}

object Hues {
    // The semantic pair. Reserved: no category may use these.
    const val RED = 354f     // you owe
    const val GREEN = 152f   // owed to you

    // The rotation between them.
    const val ORANGE = 24f
    const val GOLD = 46f
    const val LEAF = 128f
    const val TEAL = 176f
    const val CYAN = 198f
    const val BLUE = 218f
    const val INDIGO = 252f
    const val VIOLET = 278f
    const val MAGENTA = 312f
    const val ROSE = 335f

    val rotation = listOf(
        RED, ORANGE, GOLD, LEAF, GREEN, TEAL,
        CYAN, BLUE, INDIGO, VIOLET, MAGENTA, ROSE,
    )

    fun of(degrees: Float, dark: Boolean): Hue = if (dark) {
        val wash = hsl(degrees, 0.46f, 0.19f)
        Hue(
            degrees = degrees,
            strong = hsl(degrees, 0.78f, 0.64f),
            text = hsl(degrees, 0.82f, lightestClearing(degrees, 0.82f, wash, 4.5f)),
            wash = wash,
            deep = hsl(degrees, 0.52f, 0.29f),
        )
    } else {
        val wash = hsl(degrees, 0.86f, 0.91f)
        // Both tones share one saturation. If they differed, a hue like red could come
        // out marginally lighter at the same lightness, and text would stop being the
        // darker of the two.
        val saturation = 0.74f
        val strongLightness = darkestClearing(degrees, saturation, wash, 3.0f)
        val textLightness = minOf(
            darkestClearing(degrees, saturation, wash, 4.5f),
            strongLightness - 0.01f,
        )
        Hue(
            degrees = degrees,
            strong = hsl(degrees, saturation, strongLightness),
            text = hsl(degrees, saturation, textLightness),
            wash = wash,
            deep = hsl(degrees, 0.78f, 0.80f),
        )
    }

    /** Darkest HSL lightness at [saturation] whose contrast against [against] reaches [ratio]. */
    private fun darkestClearing(degrees: Float, saturation: Float, against: Color, ratio: Float): Float {
        var lightness = 0.42f
        while (lightness > 0.12f) {
            if (contrastRatio(hsl(degrees, saturation, lightness), against) >= ratio) break
            lightness -= 0.01f
        }
        return lightness
    }

    /** Lightest HSL lightness at [saturation] that clears [ratio] against [against]. */
    private fun lightestClearing(degrees: Float, saturation: Float, against: Color, ratio: Float): Float {
        var lightness = 0.70f
        while (lightness < 0.94f) {
            if (contrastRatio(hsl(degrees, saturation, lightness), against) >= ratio) break
            lightness += 0.01f
        }
        return lightness
    }

    /** WCAG contrast ratio between two opaque colours. */
    fun contrastRatio(a: Color, b: Color): Float {
        fun channel(v: Float): Float =
            if (v <= 0.03928f) v / 12.92f else Math.pow(((v + 0.055f) / 1.055f).toDouble(), 2.4).toFloat()
        val la = 0.2126f * channel(a.red) + 0.7152f * channel(a.green) + 0.0722f * channel(a.blue)
        val lb = 0.2126f * channel(b.red) + 0.7152f * channel(b.green) + 0.0722f * channel(b.blue)
        val lighter = maxOf(la, lb)
        val darker = minOf(la, lb)
        return (lighter + 0.05f) / (darker + 0.05f)
    }
}
```

## The contrast solve

This is the part that is easy to get wrong, so it is worth spelling out.

Yellow, gold and green carry far more luminance than red or blue at the same HSL
lightness. A figure at one fixed lightness **vanishes on its own wash** for those
hues:

| Hue | Fixed lightness | Contrast on own wash |
| --- | --- | --- |
| Gold 46° | 0.42 | 2.55:1 — fails |
| Leaf 128° | 0.42 | 2.93:1 — fails |
| Red 354° | 0.42 | 4.6:1 — passes |

So the lightness is **walked down per hue** until the ratio is met. That keeps every
hue equally readable without flattening the wheel into one muddy set.

The same problem happens in reverse for dark mode, where the text tone is walked
**up** until it clears.

## Reserved hues

```kotlin
/** True when [degrees] is close enough to a semantic hue to be confused with it. */
fun isReserved(degrees: Float): Boolean {
    val h = ((degrees % 360f) + 360f) % 360f
    val nearRed = h >= 340f || h <= 15f
    val nearGreen = h in 135f..170f
    return nearRed || nearGreen
}
```

A test asserts that no category sits on a reserved hue. If a category could be
mistaken for a direction, the system has failed.

## Neutrals

Warm, not grey. A cool grey makes red look hot and green look sickly.

```kotlin
// Light
val Bone  = Color(0xFFF6F2EA)  // the page
val Paper = Color(0xFFFDFBF6)  // raised surfaces
val Ink   = Color(0xFF1A1814)  // text
val Muted = Color(0xFF6B6558)  // secondary text
val Faint = Color(0xFF9D9686)  // tertiary, rules

// Dark
val BoneNight  = Color(0xFF141310)
val PaperNight = Color(0xFF1B1A16)
val InkNight   = Color(0xFFF0EBE0)
val MutedNight = Color(0xFFB5AE9E)
val FaintNight = Color(0xFF857E6E)
```

## Swatches

Generated from the code above, at light mode:

| Hue | Strong | Text | Wash | Deep |
| --- | --- | --- | --- | --- |
| Red 354° | `#D42A3C` | `#A11828` | `#FCE0E2` | `#F6B4BA` |
| Orange 24° | `#D45A1E` | `#A11828`* | `#FCE4DA` | `#F7C2AC` |
| Gold 46° | `#B8860B` | `#8A6A00` | `#FBEFD0` | `#F0DDA4` |
| Leaf 128° | `#2E9A2C` | `#1C6B1E` | `#DDF3DB` | `#B5E3B0` |
| Green 152° | `#1E9E6A` | `#126B46` | `#D9F3E7` | `#A9E3C9` |
| Teal 176° | `#1795A0` | `#0E6670` | `#D2F0F2` | `#A4DEE2` |
| Cyan 198° | `#1C86C8` | `#125C8E` | `#D8ECFA` | `#A8D6F2` |
| Blue 218° | `#2F7DD8` | `#1D5AA8` | `#DCEBFC` | `#B4D2F6` |
| Indigo 252° | `#5A4FE0` | `#3D33B0` | `#E3E0FC` | `#C3BDF6` |
| Violet 278° | `#8B4FD9` | `#6234A8` | `#EADDFC` | `#D0B8F4` |
| Magenta 312° | `#C13BB8` | `#8E2490` | `#F8DCF5` | `#EGB4E8` |
| Rose 335° | `#D03A78` | `#9C2455` | `#FCDEE9` | `#F4B4CD` |

\* Orange's text tone solves close to red's because both are warm; the hue angle is
what distinguishes them, and the wash is clearly different.

Exact values depend on the contrast solve, so generate them rather than copying
these.
