# AuroraAOSP Liquid Glass & Clock Animation Bug Tracker

**Target Branch:** `aurora-17.0`  
**Fix Branch:** `fix/liquid-glass-and-clock-animations`  
**Date:** 2026-12-11

**Pull Requests:**
- `platform_frameworks_base`: https://github.com/AuroraAOSP/platform_frameworks_base/pull/1
- `platform_packages_apps_Launcher3`: https://github.com/AuroraAOSP/platform_packages_apps_Launcher3/pull/1

---

## `AuroraAOSP/platform_frameworks_base`

- [x] **Bug 1 (Critical): Lockscreen Clock Glass Shader Uniform Buffer Truncation & Field Mismatch** — Fixed in PR #1 (`c28a6a9`)
  - **File:** `packages/SystemUI/src/com/android/systemui/prism/PrismLiquidGlass.kt` (`PrismClockGlyphGlass.applyLayer`)
  - **Fix:** Expanded uniform buffer to 128 bytes (8 `float4`s), mapped `optics.y` to `stepPx`, passed `params.brightness` to `lightSat.w`, and populated `hlCore`, `hlBorder`, `innerTint`, and `misc` (`darkMode` / `blendStrength`).

- [x] **Bug 4 (Medium): Per-Frame `Log.i` Spam & Per-Draw `RuntimeShader` Allocation** — Fixed in PR #1 (`6b00370`, `c28a6a9`)
  - **Files:**
    - `packages/SystemUI/src/com/android/systemui/prism/PrismQsElementGlass.kt`
    - `packages/SystemUI/src/com/android/systemui/prism/PrismLiquidGlass.kt`
  - **Fix:** Removed per-frame `Log.i` calls and cached `RuntimeShader` in `PrismNotificationGlass`.

- [x] **Bug 5 (Critical): Screen-Off Clock Return Flight Pivot Mismatch & Stale Snapshot Replay** — Fixed in PR #1 (`6b00370`)
  - **File:** `packages/SystemUI/src/com/android/systemui/prism/PrismClockReturnFlight.kt`
  - **Fix:** Compensated `dx`/`dy` for `view.pivotX`/`view.pivotY` and consumed `snapshotTimeMs = 0L` on `start()`.

- [ ] **Bug 7b (Medium): Consecutive `hideHandedOff` Call Leaks Previous View Alpha at 0f** — Pending local 3-line patch (existing AOSP file)
  - **File:** `packages/SystemUI/src/com/android/systemui/keyguard/ui/view/InWindowLauncherUnlockAnimationManager.kt`
  - **Patch:** Restore previous `handedOffClock` alpha in `hideHandedOff()` if `handedOffClock != null && handedOffClock !== view` (exact snippet in PR #1 description).

- [x] **Bug 8 (Medium): `CosFluidClock` Misses System Time / Timezone / 24h Format Changes** — Fixed in PR #1 (`6b00370`)
  - **File:** `packages/SystemUI/src/com/android/systemui/keyguard/ui/composable/clock/CosFluidClock.kt`
  - **Fix:** Added `BroadcastReceiver` for `ACTION_TIME_TICK` / `ACTION_TIME_CHANGED` / `ACTION_TIMEZONE_CHANGED` / `ACTION_LOCALE_CHANGED` and keyed formatting on `is24Hour`.

---

## `AuroraAOSP/platform_packages_apps_Launcher3`

- [x] **Bug 2 (High): Unlock Handoff `activeInstance` Lockout Breaks Zero-Frame Transition** — Fixed in PR #1 (`c384afd`, `ffa7979`)
  - **Files:** `PrismLauncherClockGlass.kt`, `CosClockView.kt`, `LockscreenClockWidget.kt`, `CosClockUnlock.kt`
  - **Fix:** Added `takeOver: Boolean = false` to `render(...)` and passed `takeOver = true` during flight & `land()` handoff.

- [x] **Bug 3 (High): Launcher3 Glass Does Not Read `Settings.Secure.prism_glass_json` or Sync Theme Broadcasts** — Fixed in PR #1 (`c384afd`, `ffa7979`)
  - **Files:** `PrismKyantGlass.kt`, `PrismLauncherClockGlass.kt`, `CosClockView.kt`
  - **Fix:** Prioritized `Settings.Secure.prism_glass_json` over file fallback and wired `PrismLauncherClockGlass.invalidateConfig()` on theme reload/refresh.

- [x] **Bug 6 (High): `CosClockView` Double-Renders Glass Every Frame** — Fixed in PR #1 (`ffa7979`)
  - **File:** `src/com/android/launcher3/cos/CosClockView.kt`
  - **Fix:** Tracked `glassActive` so `onDraw()` skips redundant glass rendering when already drawn in `onPreDraw`.

- [x] **Bug 7a (Medium): Uncancelled `dateAlpha` Fade Animator in `FluidFlight.land()`** — Fixed in PR #1 (`ffa7979`)
  - **File:** `quickstep/src/com/android/quickstep/cos/CosClockUnlock.kt`
  - **Fix:** Stored `dateAnimator` on `CosClockUnlock` and cancelled it in `stop()`.
