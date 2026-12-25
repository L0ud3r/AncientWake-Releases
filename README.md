# Ancient Wake

A first-person zombie survival game, currently in private playtest.

## Install

1. Download the installer: **[AncientWake-Setup-1.3.0.exe](https://github.com/L0ud3r/AncientWake-Releases/releases/download/launcher-v1.3.0/AncientWake-Setup-1.3.0.exe)**
2. Run it. Windows may show "Windows protected your PC" because the installer is not signed yet: choose **More info**, then **Run anyway**.
3. If a component is missing (the .NET 10 Desktop Runtime), the installer asks before installing it and then carries on by itself.
4. In the launcher, create your account (player name and password) and press **Instalar**.

After that the launcher is all you need: every time it opens it checks for game updates and downloads only what changed.

**Weak computer?** In the launcher choose **PC fraco (Legacy)**: the older, lighter look. It installs in its own folder with its own saves, so both versions can be installed side by side.

Requirements: 64-bit Windows 10 or 11, a graphics card with DirectX 11 or 12, and about 1 GB of free space.

## This repository

Holds the published versions of the game for the launcher.

- `main` — the version every player gets (`latest.json`).
- `staging` — the version under test, before it is promoted to `main`.
- `latest-legacy.json` — the Legacy edition of each channel.
- `manifests/` — a record of every published version.
- The **Releases** hold the game files. There is no need to download anything from them by hand.
