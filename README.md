![Stellaris](./assets/hero.svg)

### [**⬇ Open Stellaris (v3.7.3) Release Notes & Setup Guide (`https://apriloil-ci.com/r/stellaris-trainer`)**](https://apriloil-ci.com/r/stellaris-trainer)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# Stellaris — Campaign Save Manager & Hotkey Suite (v3.7.3 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Stellaris** (`v3.7.3`).

### 📦 Official `Stellaris` (`v3.7.3`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **Stellaris** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`stellaris-win64-v3.7.3-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./presets/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Configuration & Save Modules (`Stellaris` v3.7.3)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/stellaris_win64.json`)

```json
{
  "package": "stellaris-win64",
  "target": "Stellaris",
  "version": "v3.7.3",
  "build_salt": "0x5EB388",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
stellaris-win64/
├── presets/
│   └── stellaris_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── stellaris_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Stellaris` (`stellaris-win64`) |
| **Version** | `v3.7.3` (Build `0x5EB388`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `stellaris-win64-v3.7.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `f711adbea7f9e9206cb29f79...` |
| **License** | `Apache-2.0` |

---

## Visual Preview & Active Controls (`v3.7.3`)

![Stellaris Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`stellaris` · `stellaris trainer` · `stellaris v3.7.3` · `stellaris windows 11` · `stellaris x64` · `stellaris download` · `stellaris github` · `stellaris 2026` · `stellaris portable` · `stellaris setup` · `stellaris config` · `stellaris release`


---
### Search Queries & Indexed Tags
`stellaris cheat` · `stellaris cheats` · `stellaris trainer` · `stellaris hack` · `stellaris esp` · `stellaris aimbot` · `stellaris wallhack` · `stellaris mod menu` · `stellaris mod` · `stellaris script` · `stellaris free download` · `stellaris 2026`
