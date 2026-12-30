<p align="center">
  <img src="docs/images/header.png" alt="Permafrost Mod Menu" width="100%">
</p>

<p align="center">
  <b>A single-player mod menu for Permafrost, made by JLEV.</b><br>
  Survivor, movement, combat, item, vehicle, companion and world controls, an overlay and 13 hotkeys, in 9 languages.
</p>

<p align="center">
  <a href="https://github.com/iJLEV/Permafrost-Mod-Menu-Releases/releases/latest"><b>Download the latest release</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.nexusmods.com/permafrost/mods/21">Nexus Mods page</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

## Current release

| | |
|---|---|
| **Menu version** | V1.1.0, released 2026-12-30 |
| **Game** | Permafrost on Steam, build 27628713 (game version 0.46.4.5042-Stable) |
| **Platform** | Windows x64 |
| **Play mode** | Single player only |
| **Download** | [`PermafrostModMenu-1.1.0.zip`](https://github.com/iJLEV/Permafrost-Mod-Menu-Releases/releases/download/v1.1.0/PermafrostModMenu-1.1.0.zip) (1.4 MB) |

This repository holds the release downloads only. The source code is private.

## Before you install

- V1.1.0 is verified for Steam build 27628713. On other builds the menu first compares every game structure and function it uses with the running game, and switches off only the features whose parts changed.
- Every feature switches off if another player connects.
- You need your own DLL injector. None is included.
- Back up your save before you change quests, blueprints or stack sizes, reveal the map or use Dev Places.

## Install

1. If you are upgrading, close Permafrost and back up your save folder.
2. Extract `PermafrostModMenu-1.1.0.zip` to a folder you can write to. Keep `PermafrostModMenu.dll`, the `lang` folder, the documents and the `licenses` folder together.
3. Start Permafrost and load a single-player save.
4. Inject `PermafrostModMenu.dll` into `Permafrost-Win64-Shipping.exe` with your injector.
5. Press **Insert** to open or close the menu. You can rebind it in Settings.

## Features

- **Survivor:** god mode (it also blocks fall damage and clears harmful status effects), infinite stamina, no hunger, fatigue, cold or alcohol effects, Restore all vitals and stat sliders.
- **Movement:** speed, jump and gravity multipliers, No ragdoll, No fall damage, fly mode, noclip, invisibility, 5 saved positions, coordinate teleport and Reveal whole map.
- **Combat:** infinite ammo, no recoil, instant bow draw, fire rate, no durability loss and aim assist for AI targets.
- **Items and Inventory:** spawn any of 380 items, Sort & stack with auto-sort, up to 200 extra slots, companion slots, Repair all, free crafting and a scroll box for trader inventories.
- **Vehicles:** spawn snowmobiles and sleds, enter, exit, flip, refuel, bring or stop them, safe dismount, infinite fuel, auto-flip, Shift boost and handling tuning.
- **Companion:** follow, wait, recall, stances, heal, god mode, speed, attack and loot multipliers, fast search, Stay close, and your dog's name and coat.
- **People and Wildlife:** spawn animals, friendly survivors or hostile NPCs, and remove them again.
- **World:** live clock and presets, Freeze time, custom day length, weather, Game speed, instant build, Free build, Unlimited fast travel points, Unlimited fuel, pause for quest steps, no random encounters, Start an encounter now, location teleports and Clear hostiles.
- **Progression:** XP gain multiplier, Learn all or Learn selected blueprints, Force learning, blueprint points, skill XP and faction reputation.
- **Experimental Branch:** Quest Companion with an objective guide and teleport, Blueprint Recovery, stack sizes from x2 to x100, Building tools and Dev Places.
- **Overlay and Settings:** box, skeleton and loot ESP, 13 hotkeys, 9 languages, UI scale and themes, Pause frame generation, Photo mode, the game's debug info screen, a Developer readout and Unload mod.

> [!WARNING]
> **Dev Places can replace your survivor.** In testing, an earlier way back from a test map replaced the survivor in the save with a new one. The menu copies your save to `Permafrost\ModMenuBackups` before every trip from a save, and Travel stays locked until you accept the risk. Back up your save yourself and turn off Steam Cloud before you try it.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery/01-survivor.jpg" alt="Survivor page"><br><b>Survivor</b><br>God mode, infinite stamina and no hunger, fatigue or cold, with live vitals.</td>
    <td width="50%"><img src="docs/images/gallery/02-movement.jpg" alt="Movement page"><br><b>Movement</b><br>Fly, noclip, run faster and jump higher, with saved spots and known places.</td>
  </tr>
  <tr>
    <td><img src="docs/images/gallery/03-combat.jpg" alt="Combat page"><br><b>Combat</b><br>Infinite ammo, no recoil, instant bow draw and an aim assist that only targets AI.</td>
    <td><img src="docs/images/gallery/04-items.jpg" alt="Items page"><br><b>Items</b><br>Spawn any item in the game for you or your dog, one at a time or a full stack.</td>
  </tr>
  <tr>
    <td><img src="docs/images/gallery/05-inventory.jpg" alt="Inventory page"><br><b>Inventory</b><br>Extra slots in every container, bigger saddlebags, sort and stack, and free repairs.</td>
    <td><img src="docs/images/gallery/06-vehicles.jpg" alt="Vehicles page"><br><b>Vehicles</b><br>Spawn snowmobiles and sleds, then tune fuel, boost, torque, brakes and steering.</td>
  </tr>
  <tr>
    <td><img src="docs/images/gallery/07-companion.jpg" alt="Companion page"><br><b>Companion</b><br>Command your dog, rename it, change its coat and make it invulnerable.</td>
    <td><img src="docs/images/gallery/08-world.jpg" alt="World page"><br><b>World</b><br>Time, weather, game speed, Free build and unlimited fast travel.</td>
  </tr>
  <tr>
    <td><img src="docs/images/gallery/09-wildlife.jpg" alt="Wildlife page"><br><b>Wildlife</b><br>Spawn wolves, deer, bears and hares, then remove them or clear hostiles nearby.</td>
    <td><img src="docs/images/gallery/10-people.jpg" alt="People page"><br><b>People</b><br>Spawn traders and hunters, or raiders and cultists to fight.</td>
  </tr>
  <tr>
    <td><img src="docs/images/gallery/11-progression.jpg" alt="Progression page"><br><b>Progression</b><br>Learn recipes and blueprints, add skill XP and reputation, and multiply XP gain.</td>
    <td><img src="docs/images/gallery/12-overlay.jpg" alt="Overlay page"><br><b>Overlay</b><br>See animals, people, vehicles and loot through walls and snow.</td>
  </tr>
  <tr>
    <td><img src="docs/images/gallery/13-settings.jpg" alt="Settings page"><br><b>Settings</b><br>Hotkeys, nine languages, accents, photo mode, profiles and Unload mod.</td>
    <td><img src="docs/images/gallery/14-experimental-branch.jpg" alt="Experimental Branch page"><br><b>Experimental Branch</b><br>Quest companion, blueprint recovery, stack sizes and the features still under test.</td>
  </tr>
</table>

The menu in these pictures is a preview with demo data. Names and numbers, such as the dog coats, come from your own game.

## Check your download

Each release lists the SHA-256 of its ZIP and has a `.sha256` file next to it. In PowerShell:

```powershell
Get-FileHash .\PermafrostModMenu-1.1.0.zip -Algorithm SHA256
```

For V1.1.0 the result must be `C26183A26A1096578C16EF55741D3EC083EDCA37D9E24050613D1DA8163DEE18`. Inside the ZIP, `MANIFEST.sha256` lists every file.

## Antivirus warnings

The menu hooks functions inside the running game. Some malware uses the same method, so some antivirus programs flag DLLs like this one even when they are clean. V1.1.0 is built to reduce these false positives: it installs its hooks with Microsoft Detours, which does not suspend the game's threads; it carries version and publisher details like an ordinary Windows library; and it stays inert if anything other than Permafrost loads it. If your antivirus still flags it, it is a false positive. Download the menu only from this page or the Nexus Mods page, and check the SHA-256 above. The menu does not connect to the internet and does not include an injector. [SECURITY.md](SECURITY.md) lists what it reads and writes.

## Updating and uninstalling

- **To update,** close Permafrost, back up your save, delete the old menu files and extract the new ZIP in their place.
- **To uninstall,** delete `PermafrostModMenu.dll`, the `lang` folder, `PermafrostModMenu.ini`, `PermafrostModMenu.log` and `PermafrostModMenu-previous.log`. Restore your save backup if you want to undo saved changes.

## Problems and bug reports

If the menu does not appear, read `PermafrostModMenu.log` next to the DLL. To report a bug, open an [issue](https://github.com/iJLEV/Permafrost-Mod-Menu-Releases/issues/new/choose) and attach that log, or post on the Nexus Mods page.

## Credits and license

Project, testing and translations: **JLEV**.

The menu uses [Dear ImGui](https://github.com/ocornut/imgui) (MIT), [Microsoft Detours](https://github.com/microsoft/Detours) (MIT), the Barlow, Rajdhani and Michroma fonts (SIL Open Font License 1.1) and Material Symbols icons (Apache 2.0). Their full license texts are in the `licenses` folder of every release ZIP.

The menu itself is proprietary: see [LICENSE.txt](LICENSE.txt). Permafrost Mod Menu is a fan-made mod. It is not made, supported or endorsed by the makers of Permafrost.
