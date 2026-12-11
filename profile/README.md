<div align="center">

# AuroraAOSP

**Android 17 Custom ROM — Built for daily smoothness, visual craft, and system-level capabilities.**

[![Android](https://img.shields.io/badge/Android-17-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/AuroraAOSP)
[![Branch](https://img.shields.io/badge/Branch-aurora--17.0-6750A4?style=flat-square)](https://github.com/AuroraAOSP)

</div>

---

### ✨ Key Features

- **Prism Engine & Material 3 Expressive**
  - Dynamic `.prism` theming across SystemUI, Settings, and Launcher with official MD3E 48-role HCT color tokens and Monet wallpaper extraction.
  - Real-time optical **Liquid Glass** shaders for Lockscreen, Quick Settings, and Launcher search bar.
  - Custom system icon fonts, ZIP icon pack import, declarative lockscreen widgets, and **Alive Wallpaper** (gyro parallax, touch ripples, and 17 transition styles).

- **Aurora System Proxy & ZeroTier**
  - Kernel-level stealth transparent proxy (`netd` fwmark + policy routing + Netfilter TPROXY) — no `VpnService`, no `tun0`, undetectable by apps.
  - Powered by Mihomo core with full Clash/FlClash rule overrides, Fake-IP/Redir-Host DNS, per-app split routing, and live traffic/connection inspection.
  - Integrated system-level **ZeroTier** (`aurorazt0` TAP) with multi-network management, identity backup/restore, and automatic subnet bypass.

- **Aurora Backup**
  - Standalone ZeroTier-aware scheduled directory backup (`AuroraBackup`) with content-addressed deduplication, chunked resume, and a cross-platform Go host vault (`Linux` / `macOS` / `Windows`).

- **System-Level Key Mapping & Thermal Guard**
  - Hardware key remapping (short/long/double press, screen-off actions, and software 3-state alert slider) without Accessibility service overhead.
  - Multi-source **Thermal Runaway Guard** with charging-aware false-positive suppression and automatic shutdown protection.

- **Privacy & Control**
  - Built-in **HideAppList** (`PackageManager` visibility filtering) and clean AOSP experience.

---

### 📦 Source & Branches

- **Base**: Android 17 (`uwuAOSP 17.0` upstream baseline)
- **Active Development Branch**: `aurora-17.0`
- **Maintainer**: [@ycrrongos](https://github.com/ycrrongos)

---

<div align="center">
<sub>Maintained by AuroraAOSP · Contributions and pull requests are welcome.</sub>
</div>
