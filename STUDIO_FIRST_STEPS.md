# First Steps in LOD Character Studio (`v0.3.2-beta`)

> **Just want to play the HD game?** Use [**LOD HD Player (`v0.1.5-beta`)**](PLAYER_INSTALL.md) instead.

**LOD Character Studio** (formerly HD Pose Studio) lets you inspect native PS1 actors, edit HD animations, and import custom rigged 3D **battle** models for **all nine playable characters** (Dart, Lavitz, Shana, Rose, Haschel, Albert, Meru, Kongol, and Miranda). Custom **field** replacement is currently **Dart only** (`v0.3.3` will expand field import to all nine).

No previous Studio installation is required.

---

## Part 1: Install Studio (Standalone — No Player Needed)

*Java is bundled inside Studio.*

1. **Download two ZIPs:**
   - [**`LOD-Character-Studio-v0.3.2-beta-win64.zip`**](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.2-beta/LOD-Character-Studio-v0.3.2-beta-win64.zip) (`61.9 MiB`) from [LOD-Studio `v0.3.2-beta`](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.2-beta)
   - [**`M3-4B1_STUDIO_STARTER_ASSETS.zip`**](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip) (`43.7 MiB`) from [LOD-HD-Assets `v0.1.0-beta`](https://github.com/daemon2007/LOD-HD-Assets/releases/tag/v0.1.0-beta)
2. **Unzip Studio** into a new, writable folder with a simple path (for example, `C:\Tools\LOD-Character-Studio` — do not unzip over an older Studio, into `Program Files`, or into a game folder).
3. **Unzip Starter Assets** into the **same folder** containing `LOD Character Studio.exe`.
4. **Launch:** Double-click **`Launch Studio.cmd`** and select your extracted NTSC-U game `files` folder (the folder containing `SCUS_944.91`). *(Leave blank to open Studio for offline editing only.)*
   - *Windows SmartScreen:* Beta binaries are unsigned. If Windows prompts, click **More info → Run anyway**.
5. **Press `F1`** on any panel to open the built-in **Interactive Academy** lesson.

---

<a id="companion-game-to-play-your-changes"></a>

## Part 2: Companion Game (Optional — Play Your Changes In-Game)

You need:
- [**`LOD-Character-Studio-v0.3.2-beta-companion-win64.zip`**](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.2-beta/LOD-Character-Studio-v0.3.2-beta-companion-win64.zip) (`109.6 MiB`)
- Windows x64 **[Java 25](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)**, official **[Severed Chains 3.0.0 (Windows x64)](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0)**, and your NTSC-U `files` folder or four `.bin` disc images.
- **For HD mode in the Companion:** Companion `v0.3.2-beta` was built and qualified with Player `v0.1.2-beta` and passed file/launch checks with [`LOD HD Player v0.1.3-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.3-beta) (enter `%LOCALAPPDATA%\LOD HD Player Beta 0.1.3\runtime` if Setup prompts for a Player path). It has **not** yet been tested with `Player v0.1.5-beta` (Studio `v0.3.3` will align with the latest Player). Without a Player configured, the Companion runs in Native mode.

**Install & wire up:**
1. Unzip the Companion ZIP into its own folder and double-click **`Setup.cmd`**. It installs to `%LOCALAPPDATA%\LOD HD Studio Companion 0.3.2` without modifying your Player.
2. Launch with **`Play HD.cmd`**, **`Play Native.cmd`**, or **`Live Game.cmd`**.
3. Studio automatically finds a Companion in its default folder. *(If you installed elsewhere, select its `state` folder in the Package tab and in **File → Set Game Corrections Folder…**.)*
4. Use **File → Character Replacements** to enable, disable, or restore built-in models anytime.

[Live Game Guide](LIVE_GAME.md) · [Known Limitations](KNOWN_LIMITATIONS.md)

---

<a id="upgrading-from-v03-beta"></a>

## Upgrading from `v0.3.1-beta` or `v0.3-beta`

1. Close Studio and any running game.
2. Unzip Studio `v0.3.2-beta` into a **new** folder and extract `M3-4B1_STUDIO_STARTER_ASSETS.zip` into it.
3. Copy (do not move) `state` and `library\pose-studio\outputs` (if present) from your old Studio folder into the new one.
4. Run `Setup.cmd` from the new `v0.3.2-beta` Companion. It installs side by side and copies your saves, packages, corrections, and settings while leaving your old Companion untouched.
5. If copied settings still point to an older folder, re-select the new Companion's `state` folder in the Package tab and in **File → Set Game Corrections Folder…**.
6. If an imported-character project reports no compatible rig, open that imported character in Studio first, then open the project.
