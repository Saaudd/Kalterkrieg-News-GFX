# HOI4 Newspaper Event UI

A standalone interface mod for **Hearts of Iron IV** that replaces the default news event (newspaper) and report event windows with the newspaper UI assets from **Kalterkrieg**.

<img src="KRG News FX/preview.jpg" width="400" alt="Mod Thumbnail">

## What's Included
- `interface/eventwindow.gui` — Event window layouts (`EventWindow`, `EventWindow_News`, etc.).
- `interface/eventwindow.gfx` — Sprite definitions cleaned of Kalterkrieg-specific mechanics (`war_escalation_level`).
- `gfx/interface/` — Newspaper textures, option buttons, and event report frames (`.png`).

## Installation
1. Download or clone this repository.
2. Copy the mod contents into your HOI4 mod directory:
   `Documents/Paradox Interactive/Hearts of Iron IV/mod/<mod_folder_name>/`
3. Make sure your `.mod` file points to the folder and has `supported_version` set to your current game version.
4. Enable the mod in your active Playset in the **HOI4 Launcher** and launch the game.

## Notes
- This mod overrides `eventwindow.gui` and `eventwindow.gfx`, so it is not compatible with other mods that modify the same event window files.
- Fonts and remaining `.dds` UI elements use vanilla HOI4 assets.

## Credits
Newspaper graphics and event window GUI layout are from **[Kalterkrieg](https://steamcommunity.com/sharedfiles/filedetails/?id=3265127149)**. This repository only extracts and adapts the event window UI for standalone use.
