# Install and Play on Windows (`LOD HD Player v0.1.5-beta`)

> **Only need one download from this project:** Go to **[LOD-HD-Player `v0.1.5-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta)** and download [**`LOD-HD-Player-v0.1.5-beta-win64.zip`**](https://github.com/daemon2007/LOD-HD-Player/releases/download/v0.1.5-beta/LOD-HD-Player-v0.1.5-beta-win64.zip) (`538.0 MiB`). You do **not** need the source ZIPs or LOD Character Studio just to play.

---

## 1. What You Need Before Starting

1. **Windows 10/11 (64-bit)** — uses built-in Windows PowerShell 5.1 (no separate PowerShell download needed).
2. **Official [Severed Chains 3.0.0 (Windows x64)](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0)** — unzip it into its own folder (keep its `gfx/intro.mp4` and `patches/replacements/chester.tim` files intact).
3. **[Java 25 (Windows x64)](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)** — if you already ran official Severed Chains, Setup can automatically detect and reuse its Java 25.
4. **Your own 4 NTSC-U PS1 discs** (`.bin` disc images) — *or* an already extracted Severed Chains `files` folder. ([Upstream media guidance](https://legendofdragoon.org/projects/severed-chains/))
5. **Free disk space:** About `7.5 GiB` free for a fresh 4-disc extraction (or `~2 GiB` if reusing an existing `files` folder).

---

## 2. Install (4 Steps)

1. **Unzip** `LOD-HD-Player-v0.1.5-beta-win64.zip` into its own writable folder (separate from your Severed Chains 3.0.0 folder).
2. **Double-click `Setup.cmd`** and answer the prompts to select:
   - Your official Severed Chains 3.0.0 folder
   - Java 25 (if not detected automatically)
   - Your 4 disc `.bin` images (or your existing extracted `files` folder)
3. **Wait for setup to finish.** By default, the Player installs to `%LOCALAPPDATA%\LOD HD Player`.
4. **Play:** Open your installed folder and double-click **`Play HD.cmd`** (or **`Play Native.cmd`** anytime to return to original PS1 models).

> **Important notes for first-time players:**
> - **Windows SmartScreen:** Beta scripts/binaries are not yet code-signed. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
> - **First launch takes several minutes:** Setup and each launch verify your game files (`114,307` files) before opening the game window. Leave the console window open until the title screen appears.

---

## 3. Upgrading from `v0.1.3-beta` or `v0.1.2-beta`

`v0.1.5-beta` installs cleanly into `%LOCALAPPDATA%\LOD HD Player`, side by side with older versions (your old install and saves are never modified).

1. Run **`Setup.cmd`** from the `v0.1.5-beta` ZIP.
2. If Setup finds saves from `v0.1.3-beta` or `v0.1.2-beta`, it automatically offers to copy them — answer **`Y`** to copy.
3. If Setup asks for game data, you can point it to your existing extracted `files` folder.
4. **Optional (animation corrections):** Copy files from your old `state\corrections` folder into `%LOCALAPPDATA%\LOD HD Player\state\corrections`. *(Note: corrections made for the older Dart model do not apply to the new V3 Dart in `v0.1.5-beta`.)*

> **Note on `Update.cmd` in `v0.1.5-beta`:** Because this repository moved to `daemon2007/LOD-HD-Player`, `Update.cmd` inside `v0.1.5-beta` points to the pre-move URL. To upgrade to a future release, download the new ZIP and run its `Setup.cmd`.

---

## 4. Launcher Shortcuts

| Action | Double-click |
| --- | --- |
| Play with HD models enabled | `Play HD.cmd` |
| Play with original PS1 models | `Play Native.cmd` |
| Check / repair installed files | `Repair or Verify.cmd` |
| Uninstall (keeps your saves & settings) | `Uninstall.cmd` |

---

<details>
<summary><strong>Advanced: Command-Line Setup, Save Import &amp; Checksum Verification</strong></summary>

### Custom install path / repeatable PowerShell setup
```powershell
.\Setup.cmd -JavaHome 'D:\Java\jdk25' `
  -LocalSupport 'D:\Local Severed Chains' -NativeDestination 'D:\Dart Retail Data' `
  -DiscFolder 'D:\Discs'
```
To reuse existing extracted game data, pass `-RetailFiles 'D:\Existing Local Data\files'` in place of `-NativeDestination` and `-DiscFolder`. Pass the same `-InstallRoot` to other commands if you changed the default (`%LOCALAPPDATA%\LOD HD Player`).

### Verify ZIP checksum
```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\LOD-HD-Player-v0.1.5-beta-win64.zip'
```
Compare against `LOD-HD-Player-v0.1.5-beta-SHA256SUMS.txt` (`a4a61835ca31fce75ff84e8cf19433b162e52ea8cf5fdf0aa29b86a1d6c8404a`).

### Manual save import
```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -ExecutionPolicy Bypass `
  -File '.\Release-Manager.ps1' -Action ImportSave `
  -SaveSource "$env:LOCALAPPDATA\LOD HD Player Beta 0.1.3\state\saves\My Campaign\start.dsav" `
  -SaveDestination 'My Campaign/start.dsav'
```

### Troubleshooting
- **Profile mismatch:** Setup requires an exact NTSC-U version-5 retail profile (`114,307` files — four raw 2352-byte-sector `.bin` images or a matching extraction).
- **Interrupted setup:** Keep the scratch diagnostic folder, rerun against the same install root, and pick a fresh `-NativeDestination` if the previous folder is occupied.
- **Repair:** `Release-Manager.ps1 -Action Repair` preserves modified files; if it flags a modified managed file, move your copy aside before retrying.

</details>

---

[Install Community Animation Fixes](PLAYER_CORRECTION_ACTIVATION_GUIDE.md) · [Known Limitations](KNOWN_LIMITATIONS.md) · [LOD Character Studio (`v0.3.2-beta`)](STUDIO_FIRST_STEPS.md)
