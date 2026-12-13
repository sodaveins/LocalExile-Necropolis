<div align="center">
  <img src="Mods/necropolis/icon.png" alt="Necropolis Craft & Coffins" width="96" height="96" />
  <h1>Necropolis Craft & Coffins</h1>
  <p><strong>2D 64-Plot Morgue, Coffin Locker &amp; Corpse-Crafting League Mod for LocalExile</strong></p>

  <p>
    <a href="https://github.com/LocalExile/LocalExile">
      <img src="https://img.shields.io/badge/LocalExile-0.7.4--beta-blue?style=flat-square" alt="LocalExile Version" />
    </a>
    <a href="https://github.com/LocalExile/LocalExile-ClientExtender/">
      <img src="https://img.shields.io/badge/LECE_SDK-%3E%3D1.6.0-purple?style=flat-square" alt="LECE SDK" />
    </a>
    <a href="https://github.com/sodaveins/LocalExile-Necropolis/releases/tag/necropolis-v1.0.7">
      <img src="https://img.shields.io/badge/Release-v1.0.7-brightgreen?style=flat-square" alt="Release" />
    </a>
    <img src="https://img.shields.io/badge/Architecture-Dual--Sided_(Server_%2B_Optional_Client)-orange?style=flat-square" alt="Dual-Sided" />
  </p>
</div>

---

## Overview

Turn crafting from a routine currency sink into a precise, controlled process. Collect crafting corpses across Wraeclast, arrange them on the 64-grave Morgue grid, and calculate mod odds and tier thresholds before committing a single craft.

---

## Key Features
- **Calculated Crafting:** Shape your mod pool and push high tiers using *Weight*, *Scarcer*, and *Tier Rating* corpses.
- **Live Craft Preview:** Simulate your graveyard layout in real time to check mod odds and tier thresholds before crafting.
- **64-Grave Morgue Grid:** Build synergies with *Adjacent*, *Row*, and *Column* effects, affect *Monster Types* or give in to the thrill of *Random*.
- **Coffin Locker & Auto-Filter:** Store hundreds of corpses, filter by tags, auto-loot drops, auto-delete unwanted mods, and auto-bury in one click.
- **QoL Morgue Features:** Paint corpses across graves, rearrange with drag-and-drop, and more coming in the next updates!
- **Presets & Smart Fill:** *Coming soon...*

---

## Screenshots

| 64-Plot Morgue Grid | Coffin Locker & Filters |
| :---: | :---: |
| ![Morgue Grid](docs/screenshots/morgue.png?v=1.0.5) | ![Coffin Locker](docs/screenshots/locker.png?v=1.0.5) |

---

## Requirements & Installation

- **LocalExile `0.7.4-beta`:** Uses native Filled Coffin support in LocalExile.
- **Dual-Sided Mod (Optional LECE):** Install **LECE** for the full 2D Morgue Graveyard & Coffin Locker UI; without LECE, the mod gracefully falls back to `/necro_morgue` and `/necro_morgue claim`.
- **Install via Waypoint (Recommended):** Available directly in the official **Waypoint** catalog, or add `https://github.com/sodaveins/LocalExile-Necropolis` in **Waypoint** → **Browse** and install **Necropolis Craft & Coffins**, then restart LocalExile.
- **Manual Installation:** Extract `necropolis-1.0.7.zip` into `Mods/Binaries/necropolis/` (and copy `necropolis.Client.dll` into `LocalExile/Client/Mods/necropolis/` if Waypoint skips the client folder), then restart LocalExile.

---

## Commands

- `/necro_morgue` — Open the Necropolis Morgue & Coffin Locker interface (or print a chat summary when LECE is not connected).
- `/necro_morgue claim` — Claim crafted rewards from the Reward Tray into your inventory.

---

*Coded by the All-Mighty Gemini, Idea by not so all-mighty sodaveins.*
