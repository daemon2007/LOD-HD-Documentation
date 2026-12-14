# First Steps in LOD Character Studio (`v0.3.2-beta`)

Install into a new folder; no previous Studio is needed. **[LOD HD Player `v0.1.3-beta`](PLAYER_INSTALL.md)** is for playing. LOD Character Studio (formerly HD Pose Studio) is for inspecting actors, editing animations and importing your own **battle** models for any of the nine playable characters. Custom **field** replacement is Dart only.

## Studio

1. Download `LOD-Character-Studio-v0.3.2-beta-win64.zip` from **[v0.3.2-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.2-beta)** and `M3-4B1_STUDIO_STARTER_ASSETS.zip` from **[LOD-HD-Assets](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta)**.
2. Unzip Studio into a writable folder with a plain (ASCII) path, not over an older Studio, into Program Files or into a game folder.
3. Extract the Starter Assets into the folder that contains `LOD Character Studio.exe`.
4. Run `Launch Studio.cmd` and enter your extracted NTSC-U `files` folder (it contains `SCUS_944.91`). An empty answer opens Studio for offline editing only. Java is bundled; the app is unsigned.
5. Press **F1** for the Academy lesson on the current panel.

## Companion game (to play your changes)

You need `LOD-Character-Studio-v0.3.2-beta-companion-win64.zip`, Windows x64 Java 25, your extracted `files` folder or four disc images, the official Severed Chains 3.0.0 Windows x64 folder and, for HD, an installed **[LOD HD Player `v0.1.3-beta`](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.3-beta)**. This companion was built and qualified with Player v0.1.2-beta; with v0.1.3-beta it passed file and launch checks.

1. Unzip and run `Setup.cmd`. When it asks for the Player, enter `%LOCALAPPDATA%\LOD HD Player Beta 0.1.3\runtime`. If it offers a v0.1.2-beta installation instead, type the new path rather than pressing Enter.
2. It installs to `%LOCALAPPDATA%\LOD HD Studio Companion 0.3.2` and does not change your Player. Use `Play HD.cmd`, `Play Native.cmd` or `Live Game.cmd`.
3. Studio finds a companion in its default folder by itself. If you installed it elsewhere, choose its `state` folder in the Package tab, then **File → Set Game Corrections Folder…**.
4. Use **File → Character Replacements** to enable, disable or restore the built-in models.

[Live Game](LIVE_GAME.md) · [Known Limitations](KNOWN_LIMITATIONS.md)

<a id="upgrading-from-v03-beta"></a>

## Upgrading from v0.3.1-beta or v0.3-beta

1. Close both Studio versions and the game.
2. Unzip Studio v0.3.2 into a new folder and extract the Starter Assets into it.
3. Copy (do not move) `state` and `library\pose-studio\outputs` (if present) from the old Studio folder into the same places in the new one.
4. Run the new companion's `Setup.cmd`. It copies your saves, packages, corrections and settings and leaves the old companion untouched.
5. If copied settings still point to an older folder, choose the new companion's `state` folder again in the Package tab and in **File → Set Game Corrections Folder…**.
6. If a project made with an imported character reports that no compatible rig was found, open that character in Studio first, then the project.

Keep the old folders until the new ones open your projects.
