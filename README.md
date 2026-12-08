# Necropolis Craft & Coffins — LocalExile Mod Repository

Waypoint-compatible mod repository for **Necropolis Craft & Coffins** (`v1.0.0`), implementing the core Necropolis corpse-crafting mechanic for LocalExile.

## Installation

### Via Waypoint (Recommended)
1. Open Waypoint's **Browse** panel and add this repository URL (indexed via `mods.json`), or install `necropolis-1.0.0.zip` from the release assets.
2. Enable **Necropolis Craft & Coffins** on the **Mods** page.
3. Open the **Leagues** tab, select your active league, and enable **Necropolis Craft & Coffins** in its **Modules** list.
4. Start or restart the server so the `sql/updates/world/` migrations are applied.

### Manual Installation
1. Extract `necropolis-1.0.0.zip` into `Mods/Binaries/necropolis/` inside your LocalExile directory.
2. Enable **Necropolis Craft & Coffins** as a Module for your active league in Waypoint's **Leagues** tab, then start or restart LocalExile.
3. If the 2D Morgue/Locker interface does not open in-game, copy `necropolis.Client.dll` into `LocalExile/Client/Mods/necropolis/necropolis.Client.dll`.

## Repository Layout

- `mods.json` — Waypoint mod index pointing to `Mods/Source/necropolis`.
- `Mods/Source/necropolis/` — Full mod source (`Server/`, `Client/`, `sql/`, `NecropolisMessages.cs`, `mod.json`, `settings.json`, `icon.png`, `README.md`).

For full feature details, chat commands, settings, and compatibility notes, see [Mods/Source/necropolis/README.md](Mods/Source/necropolis/README.md).
