# Motion Architecture

## Contents

1. Frame-pipeline model
2. Primitive selection
3. State ownership
4. Gesture-driven motion
5. Motion tokens
6. Multiplatform boundaries

## 1. Frame-pipeline model

Evaluate each animated value by asking which phase needs to observe it.

### Composition

Use per-frame composition only when the actual composable structure or composition-time parameter must change every frame.

Avoid it for purely visual transforms.

### Layout

Use layout-phase animation when measurement or placement semantics must change. Examples include an element whose changing size must push siblings or an expanding region whose parent must remeasure.

If the element only needs to look translated while preserving layout occupancy, use a draw/layer transform instead.

### Draw/layer

Prefer draw/layer updates for visual alpha, translation, scale, rotation, clipping, and similar effects when they do not need to affect surrounding layout.

The practical goal is not "always use graphicsLayer". The goal is "invalidate the latest sufficient phase".

## 2. Primitive selection

### `animate*AsState`

Select when:

- one value derives from one target state
- external imperative cancellation is not needed
- the animation should follow normal composition lifecycle

Avoid when direct manipulation or complex sequencing owns the value.

### `Transition`

Select when:

- several properties encode one component state transition
- properties must begin/retarget as one logical transition
- state is naturally enum/sealed/boolean

Model the component state first, then derive animation values from the transition.

### `Animatable`

Select when:

- the caller must `snapTo`, `animateTo`, `animateDecay`, or sequence operations
- an animation can be interrupted by user input
- velocity continuity matters
- gesture release must settle from current value/velocity

Keep a single `Animatable` per underlying physical degree of freedom unless multiple independent degrees of freedom are genuinely required.

### Visibility/content primitives

Use `AnimatedVisibility` when existence/visibility is the semantic event.
Use `AnimatedContent` when a content state is replaced by another content state.

Do not rebuild these behaviors manually from alpha plus branching unless the built-in primitive cannot express the requirement.

## 3. State ownership

Separate slow semantic state from fast frame state.

Example:

- semantic state: `Collapsed`, `Expanded`, `Dragging`
- frame state: current translation/progress/velocity

Do not emit every frame through a domain ViewModel or broad screen StateFlow when only the local visual layer needs it.

Persist only state that must survive the component lifecycle. Keep transient frame values local to the animation owner.

For lazy layouts, consider whether disposal/re-entry should preserve or restart animation. Hoist state only when preserving behavior is required.

## 4. Gesture-driven motion

Use one continuous state machine:

`resting -> direct manipulation -> release -> settle -> resting`

During direct manipulation:

1. Stop/interrupt settlement animation.
2. Update the same motion value used for rendering.
3. Clamp/resist only according to interaction semantics.

On release:

1. Capture release velocity when available.
2. Select target state from position/velocity rules.
3. Settle with spring or decay + settle as required.
4. Update semantic state when the target is committed.

Avoid parallel "gestureOffset" and "animatedOffset" states.

## 5. Motion tokens

Centralize repeated specs after patterns emerge.

Example shape:

```kotlin
object AppMotion {
    val Spatial = spring<Float>(
        dampingRatio = Spring.DampingRatioNoBouncy,
        stiffness = Spring.StiffnessMedium,
    )

    val Fade = tween<Float>(durationMillis = 160)
}
```

Treat numeric values as design tokens, not universal truths. Tune from product intent and measured interaction behavior.

Keep one shared semantic token set unless platform-native behavior is explicitly part of the product specification.

## 6. Multiplatform boundaries

Place shared motion state, interaction rules, target selection, and Compose animation semantics in common code whenever supported.

Use platform source sets only for actual platform facilities, such as system transitions, UIKit/Android interop, platform haptics, or APIs not exposed to common Compose.

Keep those details behind a stable interface so business/UI semantics do not fork.
