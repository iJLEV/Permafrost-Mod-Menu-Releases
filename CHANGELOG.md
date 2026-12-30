# Changelog

Every version of the Permafrost Mod Menu by JLEV. Downloads are on the [Releases page](https://github.com/iJLEV/Permafrost-Mod-Menu-Releases/releases). Releases before V1.0.9 are on the [Nexus Mods page](https://www.nexusmods.com/permafrost/mods/21).

## V1.1.0 (2026-12-30)

### Game support

- Supports Steam build 27628713 (game version 0.46.4.5042-Stable), the December 2026 game update. V1.0.9 was made for Steam build 26977304. The menu is built against an SDK dumped from this build.
- The live clock follows the game's change to its sky clock. Every feature's game check passes on the new build (670 of 670 types).

### Hook engine

- The menu now installs its hooks with **Microsoft Detours** instead of MinHook. Detours places the hooks without suspending the game's threads, so security software is less likely to mistake the menu for something harmful.
- MinHook stays in the source as a fallback, but the released DLL is built with Detours.

### Antivirus hardening

- The DLL carries version and publisher details, like an ordinary Windows library.
- It is built plainly: standard optimisation, no whole-program link step, and an unused Windows shell import removed.
- It stays inert if anything other than Permafrost loads it, so a scanner that opens it on its own sees nothing happen.
- The log file is closed cleanly when you unload the menu, so injecting again in the same game session logs properly.
- If your antivirus still flags the DLL, it is a false positive. The SHA-256 on the release lets you confirm you have the exact file that was published.

### Features

- Every V1.0.9 feature is kept unchanged. There are no new menu options in this version.

### Frameworks and tools

- Dear ImGui 1.93.1 and Microsoft Detours 4.0.1.
- SDK regenerated with Dumper-7 from the new game build.
- Built with MSVC 14.44.35207.
- 865 menu strings in English and eight translations.

## V1.0.9 (2026-12-01)

### Game support

- Supports Steam build 26977304 (game version 0.45.4.4930-Stable), the late-November 2026 game update. V1.0.8 was made for Steam builds 26485041 and 26560720. The menu is built against an SDK dumped from this build.
- The live clock and the Developer readout's random encounter rules follow the game's changes to its sky clock and to encounters.

### New features

- **Pause frame generation** (Settings > Controls). DLSS or FSR frame generation pauses while the menu is open, as it does in the game's photo mode, and comes back when you close the menu. It is off by default, and it leaves frame generation alone when the game has already paused it.
- **Debug info screen** (Settings > Developer menu) turns on the game's own debug screen with frame times, your position and the game version.
- **Dev Places from the main menu** (Experimental Branch > Dev Places). Travel also works on the game's main menu. It loads no save, saves made on the test map go to a separate slot, and Back to the main menu ends the trip.
- **More test maps** (Experimental Branch > Dev Places). The list adds the maps from the game's hidden developer new-game screen that ship with the game. A map that fails to open tells you so.

> [!WARNING]
> In testing, an earlier way back from a test map replaced the survivor in the save with a brand-new one (level, skills, inventory, recipes and quest progress lost; the world and buildings stayed). The menu copies your save to `Permafrost\ModMenuBackups` before every trip from a save, and Travel stays locked until you accept the risk and click twice. Back up your save yourself and turn off Steam Cloud before you try it.

### Changes and fixes

- Save profile tells you when the settings file couldn't be written, and shows one message, not two.
- The Settings page shows when you have unsaved changes: a dot on Save profile and a line under it.
- The header search finds every option. Thirty were missing, such as "fast travel" and "bow".
- An amber Unverified build chip appears in the header when the game build has no verified profile.
- You can drag the menu by its header.
- Long pages fade at the bottom when there is more below.
- Warnings and errors stay on screen twice as long as other messages.
- The previous session's log is kept as `PermafrostModMenu-previous.log`.
- Build anything's list and the game-update self-check do their work a little each frame.
- Small text is brighter, and panel opacity now stops at 70%.

### Frameworks

- Dear ImGui 1.93.0 to 1.93.1: its DX12 backend no longer waits forever on a lost device, and a font loader out-of-bounds read is fixed.
- MinHook master 8af6b4a to 1e2fe86: hooks no longer turn some VEX, EVEX and XOP instructions into jumps, and refuse xbegin instead of copying it wrongly.
- SDK regenerated with Dumper-7 from the new game build.
- Built with MSVC 14.52.37025 (Visual Studio Build Tools 18.12.1).
- 865 menu strings in English and eight translations.

## V1.0.8 (2026-11-10, and 2026-11-11 for Steam build 26560720)

- Support for Steam builds 26485041 and 26560720 (game versions 0.45.1.4836-Stable and 0.45.2.4855-Stable).
- Added a self-check for game updates: on an unverified build the menu greys out only the features whose parts changed.
- Added Start an encounter now (World), Reveal whole map (Movement) and a Developer readout (Settings).
- God mode also clears harmful status effects. Free build places through the game's own placement at no cost.
- Added Building tools and Dev Places to Experimental Branch.
- 915 menu strings in English and eight translations.

## V1.0.7 (2026-11-06)

- Support for Steam build 26381546 (game version 0.44.5.4789-Stable).
- Added Sort & stack (Inventory), Unlimited fast travel points (World), Instant bow draw (Combat), a name and coat for your dog (Companion), an XP gain multiplier (Progression) and a Photo mode button (Settings).
- 833 menu strings in English and eight translations.

## V1.0.6 (2026-10-30)

- Support for Steam build 26265449 (game version 0.44.5.4778-Stable).
- Fixed injecting during the game's splash screen.

## V1.0.5 (2026-10-28)

- Support for Steam build 26218949 (game version 0.44.4.4757).
- The World clock shows the game's real time of day and the sky band follows it. In V1.0.4 it stayed at 00:00.
- Freeze time stops the game's clock.
- Custom day length (World > Time): 10 to 1440 real minutes per day, 48 by default, at any Game speed.
- Time scale is renamed Game speed.
- 739 menu strings in English and eight translations.

## V1.0.4 (2026-10-23)

- Support for Steam build 26111196 (game version 0.44.4.4745-stable).
- Fixed the recipe catalog so Learn all and Learn selected find all 341 recipes in 31 sets. Unforced Learn all no longer skips ordinary recipes, and Force learning covers both actions after a 10-second confirmation.
- Added Free build and Unlimited fuel to World > World rules.
- Added custom stack sizes and Split larger stacks to Experimental Branch.
- Added No ragdoll and No fall damage to Movement. God mode blocks fall damage.
- Background updates run once a second while the menu is closed, Save Settings writes the INI in one pass, and the DLL is smaller.
- 728 menu strings in English and eight translations.

## V1.0.3 (2026-10-19)

- Added Experimental Branch below Settings with Quest Companion and Blueprint Recovery.
- Added Learn individual blueprints with search, filters, a selection count and a session-only Force option.
- Added 13 hotkeys with Ctrl, Shift and Alt chords, saved automatically, with checks for conflicts with the mod and the game.
- Save-editing confirmations last 10 seconds and warn about backups.
- 696 menu strings in English and eight translations.

## V1.0.25 (2026-10-17)

- Updated the executable check and offsets for Steam build 25985440.

## V1.0.2 (2026-10-16)

- Added Blueprint Recovery with protected starting recipes and save warnings.
- Added the exact executable check before any offsets or hooks are used.
- Vehicle dismount now checks for room to stand, and Enhanced Input mappings are recovered.

## V1.0.1 (2026-10-14)

- Free crafting and instant build pause for quest steps.
- Fixed trader inventory scrolling and hid overlays when cursor screens open.
- Added the People section, companion recall controls and a language picker.
