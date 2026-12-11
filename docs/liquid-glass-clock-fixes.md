# AuroraAOSP Liquid Glass & Clock Animation Bug Tracker

**Target Branch:** `aurora-17.0`  
**Fix Branch:** `fix/liquid-glass-and-clock-animations`  
**Date:** 2026-12-11

**Pull Requests:**
- `AuroraAOSP/platform_frameworks_base` → [PR #1](https://github.com/AuroraAOSP/platform_frameworks_base/pull/1)
- `AuroraAOSP/platform_packages_apps_Launcher3` → [PR #1](https://github.com/AuroraAOSP/platform_packages_apps_Launcher3/pull/1)

---

## `AuroraAOSP/platform_frameworks_base`

- [x] **Bug 1 (Critical): Lockscreen Clock Glass Shader Uniform Buffer Truncation & Field Mismatch**
  - **File:** `packages/SystemUI/src/com/android/systemui/prism/PrismLiquidGlass.kt` (`PrismClockGlyphGlass.applyLayer`)
  - **Status:** Fixed in `c28a6a9` (PR #1). Expanded uniform buffer to 128 bytes (all 8 `float4` uniforms matching `GLYPH_SHADER`), aligned `stepPx` in `optics.y` and `params.brightness` in `lightSat.w`, and populated `hlCore`, `hlBorder`, `innerTint`, and `misc` (`darkMode` / `blendStrength`).

- [x] **Bug 4 (Medium): Per-Frame `Log.i` Spam & Per-Draw `RuntimeShader` Allocation**
  - **Files:**
    - `packages/SystemUI/src/com/android/systemui/prism/PrismQsElementGlass.kt` (`Modifier.prismSurfaceGlass`, `PrismNotificationGlass.drawCardOverlay`)
    - `packages/SystemUI/src/com/android/systemui/prism/PrismLiquidGlass.kt` (`PrismGlassSupport`)
  - **Status:** Fixed in `6b00370` & `c28a6a9` (PR #1). Removed per-frame `Log.i` spam and cached `RuntimeShader` in `PrismNotificationGlass`.

- [x] **Bug 5 (Critical): Screen-Off Clock Return Flight Pivot Mismatch & Stale Snapshot Replay**
  - **File:** `packages/SystemUI/src/com/android/systemui/prism/PrismClockReturnFlight.kt`
  - **Status:** Fixed in `6b00370` (PR #1). Added pivot compensation (`+ (sx - 1f) * baseScaleX * view.pivotX`) and consumed `snapshotTimeMs = 0L` on `start()`.

- [ ] **Bug 7b (Medium): Consecutive `hideHandedOff` Call Leaks Previous View Alpha at 0f**
  - **File:** `packages/SystemUI/src/com/android/systemui/keyguard/ui/view/InWindowLauncherUnlockAnimationManager.kt`
  - **Status:** Pending local apply (exact 3-line guard documented in `platform_frameworks_base` PR #1 description; file was modified in place over upstream AOSP so full file rewrite was avoided to prevent unintended diff loss).

- [x] **Bug 8 (Medium): `CosFluidClock` Misses System Time / Timezone / 24h Format Changes**
  - **File:** `packages/SystemUI/src/com/android/systemui/keyguard/ui/composable/clock/CosFluidClock.kt`
  - **Status:** Fixed in `6b00370` (PR #1). Added `BroadcastReceiver` for `ACTION_TIME_TICK` / `ACTION_TIME_CHANGED` / `ACTION_TIMEZONE_CHANGED` / `ACTION_LOCALE_CHANGED` and keyed formatting on `DateFormat.is24HourFormat(context)`.

---

## `AuroraAOSP/platform_packages_apps_Launcher3`

- [x] **Bug 2 (High): Unlock Handoff `activeInstance` Lockout Breaks Zero-Frame Transition**
  - **Files:**
    - `src/com/android/launcher3/glass/PrismLauncherClockGlass.kt`
    - `src/com/android/launcher3/cos/CosClockView.kt`
    - `src/com/android/launcher3/cos/LockscreenClockWidget.kt`
    - `quickstep/src/com/android/quickstep/cos/CosClockUnlock.kt`
  - **Status:** Fixed in `c384afd` & `ffa7979` (PR #1). Added `takeOver: Boolean = false` to `render()` and wired `takeOver = true` for unlock flights and `land()` handoffs.

- [x] **Bug 3 (High): Launcher3 Glass Does Not Read `Settings.Secure.prism_glass_json` or Sync Theme Broadcasts**
  - **Files:**
    - `src/com/android/launcher3/glass/PrismKyantGlass.kt`
    - `src/com/android/launcher3/glass/PrismLauncherClockGlass.kt`
  - **Status:** Fixed in `c384afd` & `ffa7979` (PR #1). Added `Settings.Secure.prism_glass_json` priority over file fallback and `PrismLauncherClockGlass.invalidateConfig()` wired into `reloadAll()` and `CosClockView.refresh()`.

- [x] **Bug 6 (High): `CosClockView` Double-Renders Glass Every Frame**
  - **File:** `src/com/android/launcher3/cos/CosClockView.kt`
  - **Status:** Fixed in `ffa7979` (PR #1). Added `glassActive` deduplication flag matching `LockscreenClockWidget.FaceView`.

- [x] **Bug 7a (Medium): Uncancelled `dateAlpha` Fade Animator in `FluidFlight.land()`**
  - **File:** `quickstep/src/com/android/quickstep/cos/CosClockUnlock.kt`
  - **Status:** Fixed in `ffa7979` (PR #1). Tracked `dateAnimator` on `CosClockUnlock` and cancelled it in `stop()`.
