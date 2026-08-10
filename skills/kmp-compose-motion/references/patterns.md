# KMP Compose Motion Patterns

## Contents

1. Single state value
2. Coordinated component transition
3. Imperative interruptible motion
4. Draw-phase transform
5. Drag and settle skeleton
6. High-frequency state containment

## 1. Single state value

```kotlin
@Composable
fun FadingContent(visible: Boolean) {
    val alpha by animateFloatAsState(
        targetValue = if (visible) 1f else 0f,
        animationSpec = tween(durationMillis = 160),
        label = "content-alpha",
    )

    Box(
        Modifier.graphicsLayer {
            this.alpha = alpha
        }
    )
}
```

Use when one target state directly owns one animated value.

## 2. Coordinated component transition

```kotlin
enum class CardState { Collapsed, Expanded }

@Composable
fun MotionCard(state: CardState) {
    val transition = updateTransition(
        targetState = state,
        label = "card-state",
    )

    val scale by transition.animateFloat(
        transitionSpec = { spring() },
        label = "card-scale",
    ) { target ->
        if (target == CardState.Expanded) 1f else 0.94f
    }

    val translationY by transition.animateFloat(
        transitionSpec = { spring() },
        label = "card-translation-y",
    ) { target ->
        if (target == CardState.Expanded) 0f else 48f
    }

    Box(
        Modifier.graphicsLayer {
            scaleX = scale
            scaleY = scale
            this.translationY = translationY
        }
    )
}
```

Use one transition when these values represent one logical visual state change.

## 3. Imperative interruptible motion

```kotlin
@Composable
fun SettlingPanel(expanded: Boolean) {
    val offset = remember { Animatable(0f) }

    LaunchedEffect(expanded) {
        offset.animateTo(
            targetValue = if (expanded) 0f else 240f,
            animationSpec = spring(),
        )
    }

    Box(
        Modifier.graphicsLayer {
            translationY = offset.value
        }
    )
}
```

Use `Animatable` when imperative control, cancellation, sequencing, or gesture coupling is required.

## 4. Draw-phase transform

If changing `x`, `y`, alpha, scale, or rotation does not need to change surrounding layout, update the visual layer:

```kotlin
Modifier.graphicsLayer {
    translationX = x
    translationY = y
    alpha = opacity
    scaleX = scale
    scaleY = scale
    rotationZ = rotation
}
```

Do not switch to layout animation unless layout occupancy/measurement must change.

## 5. Drag and settle skeleton

Adapt pointer/gesture APIs to the project's input stack, but preserve this ownership model:

```kotlin
val offset = remember { Animatable(0f) }
val scope = rememberCoroutineScope()

// On drag start:
scope.launch {
    offset.stop()
}

// On drag delta:
scope.launch {
    offset.snapTo((offset.value + delta).coerceIn(minOffset, maxOffset))
}

// On drag end:
scope.launch {
    val target = chooseTarget(
        position = offset.value,
        velocity = releaseVelocity,
    )

    offset.animateTo(
        targetValue = target,
        animationSpec = spring(),
        initialVelocity = releaseVelocity,
    )
}
```

Do not copy this literally if the gesture callback already runs in a suspend scope or if project APIs provide a more direct mutation mechanism. Preserve one motion value, interruption, and release velocity.

## 6. High-frequency state containment

Avoid:

```kotlin
@Composable
fun WholeScreen(progress: Float) {
    // Large subtree observes per-frame progress.
}
```

Prefer a stable screen tree and move the high-frequency read to the smallest animated node or modifier block.

When a continuous source only controls a coarse semantic condition, use `derivedStateOf`:

```kotlin
val showAction by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

Use `derivedStateOf` to reduce unnecessary semantic invalidation, not as a blanket wrapper around every value.
