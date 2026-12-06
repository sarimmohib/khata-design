# Performance

Design decisions that are also performance decisions. Each one names the cost it
avoids.

## Rules as a cached tile

The ledger texture is horizontal lines, one per 8dp. Drawing each line separately
meant sixty-odd anti-aliased strokes per row, on every frame of a scroll.

Instead, one small `ImageBitmap` per (spacing, colour) pair is built once and drawn
as a single shader fill:

```kotlin
private val ruleBrushes = HashMap<Long, ShaderBrush>()

private fun ruleBrush(stepPx: Int, color: Color): ShaderBrush {
    val key = (stepPx.toLong() shl 32) or (color.toArgb().toLong() and 0xFFFFFFFFL)
    return ruleBrushes.getOrPut(key) {
        val tile = ImageBitmap(stepPx, stepPx)
        val paint = Paint().apply {
            this.color = color
            strokeWidth = 1f
        }
        Canvas(tile).drawLine(Offset(0f, stepPx / 2f), Offset(stepPx.toFloat(), stepPx / 2f), paint)
        ShaderBrush(ImageShader(tile, TileMode.Repeated, TileMode.Repeated))
    }
}
```

**A block costs one textured fill instead of sixty strokes.**

## Gloss is cached per block size

The specular lip, edge reflection and caustic pool are all inside a `drawWithCache`
block, so their geometry is computed once per size and not per frame:

```kotlin
.drawWithCache {
    val brush = ruleBrush(8.dp.toPx().roundToInt().coerceAtLeast(2), rule)
    onDrawBehind { drawRect(brush) }
}
```

## Hues are memoised

A `Hue` is built once per (angle, mode) and cached. Twelve hues × two modes, built
at theme change rather than per frame. The contrast solve is a loop, so it is not
free — but it runs twelve times at startup, not twelve thousand.

## Palette writes are guarded

Every `Palette` property is observable state, and `apply` only assigns when the
value actually changes:

```kotlin
val bone = if (dark) BoneNight else BonePaper
if (Bone != bone) Bone = bone
```

An unguarded write makes composition chase its own tail: the write invalidates the
reader, the reader recomposes, the recomposition reads again, and so on. Guarding
the write is the difference between a theme change and an infinite loop.

## Derived values are computed once per data change

A running balance, a group header, a filtered list — all of these depend on data, not
on what is being drawn. They are computed once inside `remember`, keyed on the data:

```kotlin
val headers = remember(rows, filter.group, peopleNames) {
    rows.mapIndexed { index, row ->
        val key = filter.groupKey(row.entry, peopleNames)
        val previous = if (index == 0) null else filter.groupKey(rows[index - 1].entry, peopleNames)
        if (key != null && key != previous) key else null
    }
}
```

The list is walked **once** to find header positions, rather than comparing each row
to its neighbour during layout.

## Lists key on stable ids

```kotlin
items(rows, key = { it.entry.id }) { row -> ... }
```

A stable key means a row keeps its state and its layout when the rows above it
change. Without it, inserting at the top of a ledger re-renders the whole list.

## Allocation in the ledger maths

Money is `Long` minor units, never `Double`. Beyond the obvious correctness reason,
a primitive `Long` allocates nothing where a boxed `Double` in a list of a thousand
entries allocates a thousand objects.

`allocate` builds one map and returns it, rather than allocating per entry inside a
loop.

## Figures do not animate

An animated number recomposes on every frame of its travel. A balance updates
instantly; only an explicit transition animates, and reduce-motion disables it.

## Minification

The release build runs R8 and the resource shrinker:

```kotlin
release {
    isMinifyEnabled = true
    isShrinkResources = true
}
```

Measured: **19.3 MB debug → 2.5 MB release.** That is a 7.7× reduction, which
matters when someone downloads an APK over mobile data.

## Baseline profiles

`androidx.profileinstaller` installs the baseline profiles Compose ships, so the
first launch is precompiled instead of interpreted until the JIT warms up. Without
it, the first minute of an app is measurably janky.

## Database

- **WAL journal mode** — writes do not block reads, and a crash mid-write cannot
  corrupt the file.
- **Indices on every column that is filtered or sorted.** Person, date, direction,
  category, kind, due date, deleted-at.
- **Aggregate queries run in SQL**, not in Kotlin. A balance is a `SUM` with a
  `GROUP BY`, so the database does the work and the app reads one row per person.

## What was measured

| Thing | Before | After |
| --- | --- | --- |
| Rules per block | ~60 strokes | 1 textured fill |
| APK size | 19.3 MB | 2.5 MB |
| Hues built per frame | 12 | 0 (cached) |

The rest of these are decisions rather than measurements: they avoid a cost that is
real but was not profiled in isolation.
