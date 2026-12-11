# AuroraAOSP Liquid Glass & Clock Animation Bug Tracker

**Target Branch:** `aurora-17.0`  
**Fix Branch:** `fix/liquid-glass-and-clock-animations`  
**Date:** 2026-12-11

---

## `AuroraAOSP/platform_frameworks_base`

- [ ] **Bug 1 (Critical): Lockscreen Clock Glass Shader Uniform Buffer Truncation & Field Mismatch**
  - **File:** `packages/SystemUI/src/com/android/systemui/prism/PrismLiquidGlass.kt` (`PrismClockGlyphGlass.applyLayer`)
  - **Issue:** `GLYPH_SHADER` declares 8 `float4` uniforms (128 bytes: `geometry`, `optics`, `lightSat`, `tintColor`, `hlCore`, `hlBorder`, `innerTint`, `misc`), but `applyLayer` allocates only 64 bytes (4 `float4`s). In addition, `optics.y` passes `depthEffect` (0..1) while the shader reads `stepPx = max(optics.y, 1.0)`, and `lightSat.w` hardcodes `1f` instead of `params.brightness`.
  - **Fix:** Allocate 128 bytes, pack all 8 `float4` uniforms matching `GLYPH_SHADER` layout (`stepPx` in `optics.y`, `params.brightness` in `lightSat.w`, plus `hlCore`, `hlBorder`, `innerTint`, and `misc` with `darkMode` / `blendStrength`).

- [ ] **Bug 4 (Medium): Per-Frame `Log.i` Spam & Per-Draw `RuntimeShader` Allocation**
  - **Files:**
    - `packages/SystemUI/src/com/android/systemui/prism/PrismQsElementGlass.kt` (`Modifier.prismSurfaceGlass`, `PrismNotificationGlass.drawCardOverlay`)
    - `packages/SystemUI/src/com/android/systemui/prism/PrismLiquidGlass.kt` (`PrismGlassSupport`)
  - **Issue:** `drawWithContent` logs `Log.i("PrismSurfaceGlass", ...)` every frame at 120Hz; `PrismGlassSupport.renderFluidClockGlyphs` / `setLockscreenAlpha` / `setLockscreenVisibility` also spam `Log.i`. `PrismNotificationGlass.drawCardOverlay` instantiates a new `RuntimeShader` on every `onDraw` call.
  - **Fix:** Remove/demote per-frame `Log.i` calls and cache the `RuntimeShader` instance in `PrismNotificationGlass`.

- [ ] **Bug 5 (Critical): Screen-Off Clock Return Flight Pivot Mismatch & Stale Snapshot Replay**
  - **File:** `packages/SystemUI/src/com/android/systemui/prism/PrismClockReturnFlight.kt`
  - **Issue:** `dx`/`dy` align top-left coordinates while `scaleX`/`scaleY` scale around `view.pivotX`/`view.pivotY` (center by default), causing an initial jump at `f = 1f`. Also `snapshotTimeMs` is not cleared when `start()` triggers, allowing duplicate flights within 3s.
  - **Fix:** Compute translation delta compensating for `view.pivotX`/`view.pivotY` (aligning visual top-left with `dx = snapshot.left - loc[0] + (sx - 1f) * baseScaleX * view.pivotX`), and clear `snapshotTimeMs` once consumed.

- [ ] **Bug 7b (Medium): Consecutive `hideHandedOff` Call Leaks Previous View Alpha at 0f**
  - **File:** `packages/SystemUI/src/com/android/systemui/keyguard/ui/view/InWindowLauncherUnlockAnimationManager.kt`
  - **Issue:** If `hideHandedOff(newView)` is called while `handedOffClock` is already set to a different view, the old view's alpha is never restored and stays stuck at `0f`.
  - **Fix:** Restore any previous `handedOffClock` (if `!== view`) before hiding the new view.

- [ ] **Bug 8 (Medium): `CosFluidClock` Misses System Time / Timezone / 24h Format Changes**
  - **File:** `packages/SystemUI/src/com/android/systemui/keyguard/ui/composable/clock/CosFluidClock.kt`
  - **Issue:** Only polls time via `delay(60_000 - value % 60_000)` and does not listen to `ACTION_TIME_CHANGED` / `ACTION_TIMEZONE_CHANGED` or track `DateFormat.is24HourFormat(context)` in `remember`.
  - **Fix:** Register a `BroadcastReceiver` in `DisposableEffect` for time/timezone/tick changes and include `is24Hour` in the clock state.

---

## `AuroraAOSP/platform_packages_apps_Launcher3`

- [ ] **Bug 2 (High): Unlock Handoff `activeInstance` Lockout Breaks Zero-Frame Transition**
  - **Files:**
    - `src/com/android/launcher3/glass/PrismLauncherClockGlass.kt`
    - `quickstep/src/com/android/quickstep/cos/CosClockUnlock.kt`
  - **Issue:** `FluidFlight.land()` / `FaceFlight.land()` calls `refreshGlassNow()` before `remove()`, intending 0-frame handoff, but `PrismLauncherClockGlass.render()` rejects any caller when `activeInstance !== this`, making the later handover code unreachable and causing a 1-frame non-glass flash.
  - **Fix:** Add a `takeOver: Boolean = false` parameter to `render()` and pass `takeOver = true` from `refreshGlassNow()` / `land()` so the home clock atomically takes over the glass layer before `flightGlass` is removed.

- [ ] **Bug 3 (High): Launcher3 Glass Does Not Read `Settings.Secure.prism_glass_json` or Sync Theme Broadcasts**
  - **Files:**
    - `src/com/android/launcher3/glass/PrismKyantGlass.kt`
    - `src/com/android/launcher3/glass/PrismLauncherClockGlass.kt`
  - **Issue:** Unlike SystemUI's `PrismGlassConfig`, Launcher3 only reads `/data/system/prism/active/glass.json` and ignores `Settings.Secure.prism_glass_json`. `PrismLauncherClockGlass` also lacks `ACTION_THEME_CHANGED` invalidation and `tint` parsing.
  - **Fix:** Read `Settings.Secure.getString(cr, "prism_glass_json")` with priority over file fallback in both classes, and invalidate `PrismLauncherClockGlass` cache on `ACTION_THEME_CHANGED`.

- [ ] **Bug 6 (High): `CosClockView` Double-Renders Glass Every Frame**
  - **File:** `src/com/android/launcher3/cos/CosClockView.kt`
  - **Issue:** `preDrawListener` calls `syncGlassTransform()` -> `renderGlassDigits()`, and then `onDraw()` calls `renderGlassDigits()` again in the same frame.
  - **Fix:** Track `glassActive` (matching `LockscreenClockWidget.FaceView`) so `onDraw()` skips redundant `renderGlassDigits()` when already rendered in `onPreDraw`.

- [ ] **Bug 7a (Medium): Uncancelled `dateAlpha` Fade Animator in `FluidFlight.land()`**
  - **File:** `quickstep/src/com/android/quickstep/cos/CosClockUnlock.kt`
  - **Issue:** `ValueAnimator.ofFloat(0f, 1f)` in `FluidFlight.land()` is not tracked/cancelled; a rapid re-lock/unlock within 200ms causes the old animator to overwrite `dateAlpha = 0f` during the new flight.
  - **Fix:** Store `dateAnimator` on `CosClockUnlock` and cancel it in `stop()` / `prepare()` / `finish()`.
