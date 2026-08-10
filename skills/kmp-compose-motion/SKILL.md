---
name: kmp-compose-motion
description: Design, implement, review, and optimize high-performance animations for Kotlin Multiplatform apps using Compose Multiplatform. Use for KMP/Compose animation architecture, transitions, gestures, drag/fling/spring motion, shared-element or screen transitions, AnimatedVisibility/AnimatedContent, Animatable/Transition, graphicsLayer/draw-phase optimization, jank or recomposition diagnosis, 120 Hz/high-refresh smoothness, and animation code reviews across Android/iOS/Desktop/Web. Prefer one shared motion semantics path in common code and verify platform/version-sensitive APIs against official Kotlin/JetBrains/Android documentation when needed.
---

# KMP Compose Motion

## Core objective

Produce animation implementations that remain smooth, interruptible, measurable, and maintainable across Compose Multiplatform targets.

Optimize the frame pipeline before tuning durations or easing. Treat animation as a state-to-frame transformation:

`UI state -> Transition/Animatable -> draw/layout property -> renderer`

Keep one product-level motion model in shared code. Allow platform-specific infrastructure only behind stable abstractions when a platform capability is genuinely unavailable in common code. Do not create separate Android and iOS animation semantics for the same interaction.

## Workflow

Follow this sequence for every animation task:

1. Identify the interaction and source of truth.
2. Classify which Compose phase must change: composition, layout, or draw.
3. Choose the highest-level animation primitive that preserves the required semantics.
4. Keep rapidly changing state reads as low and as late in the UI pipeline as possible.
5. Preserve interruption and velocity continuity for gesture-driven motion.
6. Centralize repeated motion parameters into shared motion tokens/specs.
7. Check multiplatform API availability before introducing platform-specific code.
8. Verify behavior under interruption, rapid retargeting, scrolling, and high refresh rates.
9. Diagnose measurable jank before adding micro-optimizations.

Read `references/motion-architecture.md` for architecture and decision rules.
Read `references/patterns.md` when producing Kotlin code.
Read `references/performance-review.md` when reviewing or debugging performance.

## First-principles rules

### Minimize invalidated phases

Prefer a visual transform that only requires drawing/compositing when layout does not semantically need to change.

For high-frequency visual movement, scale, alpha, and rotation, prefer draw/layer updates such as `graphicsLayer { ... }` when appropriate. Do not animate layout coordinates merely to create a visual translation.

Use layout-affecting animation only when sibling or parent measurement/placement must actually react to the animated value.

Do not claim that `graphicsLayer` automatically makes every animation GPU-only or free. Explain the specific phase reduction it enables in the given code path.

### Use Compose animation time, not manual frame loops

Do not implement UI animation with `while` loops plus `delay(16)`, fixed frame assumptions, or manually incremented `mutableStateOf` values.

Use Compose animation primitives and its frame clock. Treat 60 Hz, 90 Hz, 120 Hz, and dropped frames as runtime timing conditions, not constants baked into business logic.

### Choose primitives by semantics

Use the following default mapping:

- Use `animate*AsState` for one declarative value driven directly by target state.
- Use `Transition`/`updateTransition` when several animated properties represent one state transition and must stay coordinated.
- Use `Animatable` for imperative, suspendable, interruptible, gesture-coupled, sequential, decay, or velocity-sensitive motion.
- Use `rememberInfiniteTransition` only for genuinely continuous decorative/repeating motion.
- Use `AnimatedVisibility` for appearance/disappearance semantics.
- Use `AnimatedContent` for content-state replacement semantics.
- Use shared-element APIs only when the interaction is genuinely a shared visual identity across content or navigation states.
- Use lower-level animation APIs only when the high-level primitives cannot express the required timing/control semantics.

Do not choose APIs by brevity alone.

### Prefer spring for spatial interaction

Prefer `spring` for spatial motion that can be interrupted or retargeted, especially drag release, card expansion, sheets, positional transforms, and interactive transitions.

Use `tween` when fixed duration is itself part of the intended motion semantics, such as fades, color transitions, controlled crossfades, or a design system that explicitly specifies duration/easing.

Do not replace a velocity-sensitive interaction with a fixed-duration tween unless the user explicitly wants that behavior.

### Preserve gesture continuity

For direct manipulation:

- Make pointer/scroll input update the same motion state that settlement animation uses.
- Use `snapTo` or equivalent synchronization during direct manipulation when appropriate.
- Pass release velocity into decay/spring logic when velocity matters.
- Cancel/retarget in-flight motion instead of running competing animations.
- Keep one source of truth for position/progress.

Do not maintain separate "drag position" and "animation position" states that can diverge.

### Defer high-frequency state reads

Keep rapidly changing values out of broad parent composition scopes.

Prefer reading animation/scroll values inside the narrowest child, lambda modifier, layout block, draw block, or graphics layer that actually needs them.

Use `derivedStateOf` when a rapidly changing source should only invalidate composition after crossing a meaningful semantic boundary.

Do not spread per-frame progress through a screen-level state model unless screen-level composition actually depends on every frame.

## Shared motion architecture

Define shared motion tokens when several features use the same motion language. Prefer semantic tokens such as:

- spatial standard
- spatial gentle
- spatial expressive
- fade short
- fade standard
- color standard

Keep tokens in shared code and name them by intent rather than arbitrary milliseconds.

Do not create an Android token set and an iOS token set for identical product semantics. Introduce platform adaptation only when native platform behavior is an explicit product requirement.

## KMP platform discipline

Prefer common Compose APIs in `commonMain`.

Before recommending a platform-specific source set:

1. Verify that the needed API or behavior is not available in Compose Multiplatform common code.
2. Confirm that the platform difference is required by product behavior, system integration, or performance evidence.
3. Hide the implementation behind a stable shared abstraction if the upper-layer semantics stay identical.

When the user asks about latest API availability, compatibility, iOS behavior, or version-specific performance, browse official sources only:

- `kotlinlang.org` Kotlin Multiplatform / Compose Multiplatform documentation
- `jetbrains.com` / JetBrains Kotlin blog for official Compose Multiplatform releases
- `developer.android.com` for Compose animation APIs and phase/performance behavior

Prefer stable APIs. If only an experimental/beta API satisfies the request, label it explicitly and give the stability implication.

## Code generation rules

When writing code:

- Target shared Compose code first unless the user asks for a platform-specific implementation.
- Use explicit animation labels where supported to improve tooling/debuggability.
- Keep animation ownership close to the interaction that owns it.
- Avoid launching duplicate animations from recomposition.
- Use `LaunchedEffect` keys that represent actual animation triggers.
- Hoist animation state when lazy item disposal/re-entry would otherwise restart motion incorrectly.
- Avoid object allocation or expensive calculation in per-frame lambdas.
- Keep `MotionSpec`/token definitions reusable but not over-abstracted.
- Prefer sealed/enum UI states for coordinated transitions over unrelated booleans when a component has mutually exclusive visual states.

## Review existing code

When reviewing animation code, identify the earliest expensive phase invalidated by each per-frame value.

Classify findings by impact:

- **Critical**: broken source of truth, competing animations, non-frame-synchronized manual loop, pathological per-frame work.
- **High**: unnecessary broad recomposition/layout during high-frequency motion, gesture velocity loss, repeated animation restart.
- **Medium**: inconsistent motion specs, avoidable allocation, weak interruption behavior, lazy-item lifecycle issue.
- **Low**: labels, naming, readability, minor API simplification.

For each material finding, provide a concrete replacement pattern or patch. Do not only state generic advice such as "reduce recompositions".

## Output format

For implementation requests, default to:

1. **Recommended design** — state source, primitive, and target Compose phase.
2. **Implementation** — complete relevant Kotlin snippet.
3. **Why it stays smooth** — explain which phases are avoided and how interruption is handled.
4. **Verification** — list the specific scenarios or profiler observations to check.

For code reviews, default to:

1. **Findings** — ordered by impact.
2. **Corrected implementation** — focused patch or replacement.
3. **Frame-pipeline explanation** — composition/layout/draw implications.
4. **Verification** — reproduce and measure before/after.

Keep explanations concrete. Distinguish proven framework behavior from project-specific assumptions.

## Avoid these anti-patterns

Do not recommend:

- `delay(16)` or fixed-FPS loops for UI motion
- screen-wide `mutableStateOf(progress)` updates solely to move one visual element
- multiple independent animation states for properties that represent one component state transition when `Transition` fits
- fixed-duration tween for every interaction by default
- platform-native duplicate implementations without a demonstrated need
- premature platform branching for "performance"
- heavy I/O, parsing, image decoding, model inference, or allocation inside per-frame animation paths
- vague "GPU acceleration" claims without identifying the actual Compose phase or layer operation

## Source freshness

Treat API availability, experimental status, Compose Multiplatform platform support, current performance characteristics, and recommended tooling as version-sensitive.

When these details materially affect the answer, verify them against current official documentation before responding. Do not hard-code a framework version as universally current.
