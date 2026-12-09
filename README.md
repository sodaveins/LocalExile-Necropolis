<div align="center">
  <img src="Mods/necropolis/icon.png" alt="Necropolis Craft & Coffins" width="96" height="96" />
  <h1>Necropolis Craft & Coffins</h1>
  <p><strong>2D 64-Plot Morgue, Coffin Locker &amp; Corpse-Crafting League Mod for LocalExile</strong></p>

  <p>
    <a href="https://github.com/LocalExile/LocalExile">
      <img src="https://img.shields.io/badge/LocalExile-0.7.0--beta%20--%200.7.3--beta-blue?style=flat-square" alt="LocalExile Version" />
    </a>
    <a href="https://github.com/LocalExile/LocalExile-ClientExtender/">
      <img src="https://img.shields.io/badge/LECE_SDK-%3E%3D1.6.0-purple?style=flat-square" alt="LECE SDK" />
    </a>
    <a href="https://github.com/sodaveins/LocalExile-Necropolis/releases/tag/necropolis-v1.0.3">
      <img src="https://img.shields.io/badge/Release-v1.0.3-brightgreen?style=flat-square" alt="Release" />
    </a>
    <img src="https://img.shields.io/badge/Architecture-Dual--Sided_(Server_%2B_Client)-orange?style=flat-square" alt="Dual-Sided" />
  </p>
</div>

---

## Overview

**Necropolis Craft & Coffins** brings Path of Exile's Necropolis corpse-crafting mechanic into **LocalExile** with a custom native 2D interface powered by **LECE (LocalExile Client Extensions)**.

Collect filled coffins in zones, manage them inside a dedicated **Coffin Locker**, arrange corpse adjacency chains across a **64-plot interactive 2D Morgue**, and forge high-tier rare or unique items through **Undertaker Arimor**.

> **Note:** **Lantern of Arimor** and **Allflame Embers** are intentionally not included in `v1.x.x` to keep the focus on corpse-crafting.

---

## Key Features

- **2D 64-Plot Morgue Grid:** Interactive graveyard layout supporting row/column adjacency chains, corpse family synergies, mod-tier weight multipliers, socket/link modifiers, and craft preview breakdowns before burial.
- **Drag-and-Drop with Live Adjacency Preview:** Drag coffins directly from the Morgue Craft locker sidebar onto graveyard plots with real-time highlights of affected neighbors, rows, and columns plus live green bonus previews `(+N)` / `(+N%)`.
- **Quick Deposit ("Paint" Mode):** Select a coffin stack and hold Left Mouse Button while sweeping across empty graveyard plots (including diagonals) to rapidly bury one coffin per slot.
- **Coffin Locker & Magnetic Auto-Collect:** Dedicated stash UI with category filters, search, quick-transfer into Morgue plots, and configurable magnetic auto-pickup for dropped coffins.
- **Redesigned Locker Cards & Filter Chips:** Updated Coffin Locker cards with `# Lv. <Monster>` headers and top-right tag badges, unified filter tag and monster-type chips, and top-level sorting by **Stack Size (Owned)** and **Corpse Level**.
- **Upgraded HUD Coffin Toasts:** Auto-collect and auto-delete notifications positioned right above the XP bar in a two-line card format (`+ # Lv. <Monster> (Owned: #)` + tag badge) with duration-scaled fade animations.
- **Direct Morgue Access & `Esc` Navigation:** Click the HUD coffin icon next to the skill bar to open Morgue Craft directly, and press `Esc` at any time to close any open mod window cleanly and return input focus to the game.
- **Undertaker Arimor & Reward Tray:** Full NPC integration and persistent reward tray for claiming crafted items safely across sessions.
- **Dual-Sided Architecture:** Authoritative server-side crafting, persistence (`SQLite` migrations), and drop logic paired with a responsive client-side `LECE` overlay (`necropolis.Client.dll`).
- **Configurable Settings:** Tune drop rates, auto-collect radius, and league behavior via `settings.json` or the Waypoint mod settings panel.

---

## Screenshots

| 64-Plot Morgue Grid | Coffin Locker & Filters |
| :---: | :---: |
| ![Morgue Grid](docs/screenshots/morgue.png) | ![Coffin Locker](docs/screenshots/locker.png) |

---

## Installation

### 1. Install via Waypoint (Recommended)
1. Open **Waypoint** → **Browse** tab.

2. Add this repository URL:
   ```text
   https://github.com/sodaveins/LocalExile-Necropolis
   ```
3. Find Necropolis Craft & Coffins and click Install.

4. Open Leagues → Modules and enable Necropolis Craft & Coffins for your league.

### 2. Client Plugin Setup (LECE `>=1.6.0`)
 Because this mod includes a native 2D client UI (`necropolis.Client.dll`), make sure **LECE 1.6.0+** is installed and active in your client setup so the Morgue, Coffin Locker, and HUD widget render properly in-game.

---

 Repository Structure

```text
LocalExile-Necropolis/
├── mods.json                      # Waypoint repository index
├── README.md                      # Project documentation
├── AGENTS.md                      # AI agent architecture & build instructions
└── Mods/
    └── necropolis/
        ├── mod.json               # Mod manifest & metadata
        ├── settings.json          # Configurable server/drop settings
        ├── icon.png               # Mod icon (displayed in Waypoint)
        ├── NecropolisMessages.cs  # Shared network packet/message definitions
        ├── Server/                # Server-side logic, drops, crafting & DB persistence
        ├── Client/                # LECE 1.6.0+ ImGui UI (Morgue, Locker, HUD)
        └── sql/updates/world/     # Automatic SQLite world database migrations
```
Contributing & Forking
Pull requests, balance tweaks, and forks are welcome! 
If you are using an AI coding assistant (Cursor, Claude Code, Antigravity, Windsurf, etc.), point it to AGENTS.md first—it contains the exact build layout, packet contracts, and Waypoint release packaging rules.



*Coded by the All-Mighty Gemini, Idea by not so all-mighty sodaveins.*
