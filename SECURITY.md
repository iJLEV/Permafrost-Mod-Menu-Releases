# Security

## Where to download

The Permafrost Mod Menu is published by JLEV in two places only:

- the [Releases page](https://github.com/iJLEV/Permafrost-Mod-Menu-Releases/releases) of this repository
- the [Nexus Mods page](https://www.nexusmods.com/permafrost/mods/21)

A copy from anywhere else is not from JLEV. Do not run it.

## Check a download

Every release lists the SHA-256 of its ZIP and has a `.sha256` file next to it. In PowerShell:

```powershell
Get-FileHash .\PermafrostModMenu-<version>.zip -Algorithm SHA256
```

The result must match the release page. Inside the ZIP, `MANIFEST.sha256` lists the SHA-256 of every file, and `RELEASE_INFO.txt` gives the DLL's SHA-256 and the game build it was made for.

## What the menu does on your PC

- It runs inside Permafrost after you inject it, and hooks game functions with MinHook.
- It does not connect to the internet and does not include an injector.
- It reads the game's executable once to check which game build is running.
- It writes its settings to `PermafrostModMenu.ini` and its logs to `PermafrostModMenu.log` and `PermafrostModMenu-previous.log`, all next to the DLL.
- Before a Dev Places trip from a save, it copies that save to `Permafrost\ModMenuBackups` in the game folder.
- Options that change quests, blueprints or stack sizes change your save through the game's own saving.
- Every feature switches off when another player connects.

## Antivirus warnings

Hooking functions inside another program is also something malware does, so some antivirus programs flag DLLs like this one even when they are clean. If yours does, check the SHA-256 against the release page. A matching file is the one JLEV published.

## Reporting a security problem

Please do not open a public issue for a security problem. Send JLEV a private message on Nexus Mods instead.
