# Animation Performance Review

## Contents

1. Diagnose before tuning
2. Frame-path checklist
3. Interaction checklist
4. Lazy layout checklist
5. Multiplatform verification
6. Recommended report format

## 1. Diagnose before tuning

Do not infer jank from code style alone when measurement is available.

First identify:

- which value updates every frame
- where that value is first read
- whether composition, layout, or draw is invalidated
- whether expensive work runs in that invalidated scope
- whether animation repeatedly restarts or competes with another mutation

Then profile the actual target devices/platforms.

## 2. Frame-path checklist

Check:

- Is per-frame state read higher in the composable tree than necessary?
- Could a lambda modifier or draw/layer block read it later?
- Is layout changing only to create a visual translation?
- Does per-frame code allocate collections, strings, paths, brushes, or objects unnecessarily?
- Does per-frame code perform parsing, I/O, decoding, logging, or synchronous computation?
- Are expensive calculations cached or moved outside hot paths?
- Does a state write occur after the same state was already read in composition, causing avoidable extra work?

## 3. Interaction checklist

Check:

- Does direct manipulation interrupt current settlement motion?
- Does release velocity feed the next physical animation when required?
- Can rapid retargeting remain continuous?
- Is there only one source of truth for the animated physical value?
- Can a new gesture start while an old coroutine is still mutating the same value?
- Are bounds and target-selection rules deterministic?

## 4. Lazy layout checklist

Check:

- Are item keys stable?
- Will animation state reset when an item leaves/re-enters composition?
- Is that reset intended?
- Are effects keyed to stable semantic identity rather than incidental recomposition?
- Is scroll state being observed at a scope that causes broad recomposition?

## 5. Multiplatform verification

Validate on the actual supported targets.

For mobile, include at least:

- rapid repeated taps/retargets
- drag reversal mid-animation
- fling/release at low and high velocity
- navigation during active animation
- background/foreground or lifecycle interruption where relevant
- low-end device behavior
- high-refresh device behavior when available

Do not assume an Android profiling result proves iOS behavior, or vice versa. Keep the shared semantics identical while measuring platform runtimes independently.

For version-sensitive differences, verify current official Compose Multiplatform documentation before recommending workarounds.

## 6. Recommended report format

### Finding

State the exact hot path and impact.

### Why

Identify which phase is invalidated and why the current state ownership/API causes extra work or broken motion continuity.

### Fix

Provide a concrete code-level change.

### Verify

Specify the interaction and metric/tool observation that should improve.
