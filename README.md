# Hitman 2: Silent Assassin — Co-op Mod

A **personal, unofficial fan project** that brings **2-player Local Split-Screen and LAN Co-op** to *Hitman 2: Silent Assassin* (2002, Steam PC).

This is a solo hobby project built out of love for the game—there is no studio or team behind it, just gradual progress over time whenever possible. Updates will continue step by step with the goal of making every mission in the game smoothly playable from start to finish.

> **Download:** Go to the [**Releases**](https://github.com/DeltaSasaki/Hitman-2-Silent-Assassin-Co-op-Mod/releases) page to grab the latest version.

---

## Project Status — Early Alpha (`v0.0.1`)

This mod is currently in an **early alpha stage** intended for testing and feedback.

**Please expect bugs and incomplete features.** Mission scripts, AI reactions, doors, cutscenes, and secondary animations are still being worked on. Because this is a personal project reverse-engineering an older engine (Glacier 1), fixes are released progressively rather than all at once.

### What's Working So Far
- **Native `Co-op` menu option** integrated directly into the game's original Main Menu.
- **In-game Co-op Lobby** with **English (default), Español, and Русский** language support.
- **Full input support:** mouse, keyboard, and Xbox/XInput controllers (strictly separated per player in split-screen so one player doesn't hijack the other's menu).
- **21-mission selector** with a **3-slot weapon loadout** (pistol, long weapon, gear).
- **Synchronized restarts and level transitions**, objective updates, and mission failures.
- **Shared mission keys** (`KeyRoom`, `KeyCarFerrari`, etc.) and mission completion sync.
- **Standalone Launcher (`H2CoopLauncher.exe`)**:
  - Automatic taskbar-safe split-screen window sizing (Vertical or Horizontal).
  - **Solo / LAN** fullscreen mode.
  - Adjustable gamepad sensitivity and visual Xbox/PS5 controls guide.
- **2 Death Modes:** Team Revive and Hardcore (no revive). *(Mode 3 — Last Survivor — is temporarily disabled.)*

### Known Alpha Limitations
- In *Anathema* (`C1-1`), both players can complete the mission through the initial normal exit; the **Ferrari escape** and **synchronized escape cutscenes** are planned for future updates.
- **Lockpicked doors:** the partner sees the door open/close, but must also lockpick it to use it themselves.
- Global AI panic/alert states and some secondary Agent 47 animations (including lockpicking review) are still being refined.
- **Mode 3 (*Last Survivor*)** is temporarily disabled while reworked.

---

## Installation

1. Download the latest `.zip` from [**Releases**](https://github.com/DeltaSasaki/Hitman-2-Silent-Assassin-Co-op-Mod/releases).
2. Extract **all files** directly into your *Hitman 2: Silent Assassin* installation folder (where `hitman2.exe` is located):
   - `d3d8.dll`
   - `dinput8.dll`
   - `H2CoopLauncher.exe`
3. Run **`H2CoopLauncher.exe`**.
4. Pick your language, layout, and controls for Player 1 & Player 2, then launch.
5. In the game's Main Menu, click **`Co-op`** to create or join a room, choose a mission & loadout, and play!

> **Antivirus Note:** Because `H2CoopLauncher.exe` and the proxy DLLs (`d3d8.dll`, `dinput8.dll`) are **unsigned**, Windows Defender or some antivirus software may show a false positive warning. You can verify the original files using the SHA-256 checksums provided on each Release page.

### Quick Gamepad Controls
- **Left Stick:** Move | **L3:** Crouch (hold)
- **Right Stick:** Camera *(sensitivity configurable in the launcher)* | **R3:** 1st / 3rd Person
- **RT:** Fire | **LT:** Aim | **LB:** Run | **RB:** Inventory / Holster
- **A:** Action / Door | **B:** Sneak | **X:** Reload | **Y:** Drop item
- **Back (tap):** Map (`M`) | **Back (hold):** Objectives / Briefing (`B`)
- **D-Pad ↑↓:** Select action / weapons | **Start:** Pause

*(Full visual Xbox / PS5 controls popup is available inside `H2CoopLauncher.exe`.)*

---

## Credits

- **Created by:** Delta Sasaki
- **Controller icons:** Nicolae (Xelu) Berbece (CC0)

---

## Legal Disclaimer & AI Notice

- This is a **100% free, unofficial fan-made modification** — strictly **non-commercial and NOT for sale**.
- Any voluntary support/donations are completely optional and grant **no perks, rewards, early access, or exclusive content**.
- This project is **not affiliated with, endorsed by, or developed by IO Interactive or Square Enix**. *Hitman 2: Silent Assassin* and all related assets belong to their respective owners.
- This is a **solo personal project** developed by **Delta Sasaki** with the support of AI (**Gemini 4 Neon**).
- Free code signing provided by SignPath.io, certificate by SignPath Foundation.
