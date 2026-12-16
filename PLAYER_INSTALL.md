# Install and Play on Windows (`LOD HD Player v0.1.6-beta`)

> **Only need one download from this project:** Go to **[LOD-HD-Player `v0.1.6-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.6-beta)** and download [**`LOD-HD-Player-v0.1.6-beta-win64.zip`**](https://github.com/daemon2007/LOD-HD-Player/releases/download/v0.1.6-beta/LOD-HD-Player-v0.1.6-beta-win64.zip) (`757.5 MiB`). You do **not** need the source ZIPs or LOD Character Studio just to play. *(Already on `v0.1.5-beta`? Just run `Update.cmd` in your existing install.)*

---

## 1. What You Need Before Starting

1. **Windows 10/11 (64-bit)** — uses built-in Windows PowerShell 5.1 (no separate PowerShell download needed).
2. **Official [Severed Chains 3.0.0 (Windows x64)](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0)** — unzip it into its own folder (keep its `gfx/intro.mp4` and `patches/replacements/chester.tim` files intact).
3. **[Java 25 (Windows x64)](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)** — if you already ran official Severed Chains, Setup can automatically detect and reuse its Java 25.
4. **Your own 4 NTSC-U PS1 discs** (`.bin` disc images) — *or* an already extracted Severed Chains `files` folder. ([Upstream media guidance](https://legendofdragoon.org/projects/severed-chains/))
5. **Free disk space:** About `7.5 GiB` free for a fresh 4-disc extraction (or `~2.5 GiB` if reusing an existing `files` folder).

---

## 2. Install (4 Steps)

1. **Unzip** `LOD-HD-Player-v0.1.6-beta-win64.zip` into its own writable folder (separate from your Severed Chains 3.0.0 folder).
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

## 3. Upgrading from an Earlier Beta

- **From `v0.1.5-beta`:** Double-click **`Update.cmd`** inside your existing `%LOCALAPPDATA%\LOD HD Player` folder. It downloads `v0.1.6-beta`, verifies its SHA-256 checksum, and upgrades in place while preserving your saves, settings, and user files.
- **From `v0.1.4-beta` or earlier:** Earlier versions cannot update themselves (`v0.1.4-beta` targeted the pre-move repository URL). Download [`LOD-HD-Player-v0.1.6-beta-win64.zip`](https://github.com/daemon2007/LOD-HD-Player/releases/download/v0.1.6-beta/LOD-HD-Player-v0.1.6-beta-win64.zip), extract it into a new folder, and run **`Setup.cmd`**:
  - From `v0.1.4-beta`, `Setup.cmd` upgrades `%LOCALAPPDATA%\LOD HD Player` in place while keeping your saves and settings.
  - From `v0.1.3-beta` or `v0.1.2-beta`, `Setup.cmd` installs side by side into `%LOCALAPPDATA%\LOD HD Player`, leaves your older install untouched, and offers to copy your saves (`Y`).
- **Saved pose corrections:** Pose corrections saved against earlier built-in models no longer load in `v0.1.6-beta` because all nine characters' battle and unarmed field models were recalibrated. Re-create them on the updated models if needed. Your game saves are unaffected.

---

## 4. Launcher Shortcuts

| Action | Double-click |
| --- | --- |
| Play with HD models enabled | `Play HD.cmd` |
| Play with original PS1 models | `Play Native.cmd` |
| Update in place to newer releases | `Update.cmd` |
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
Get-FileHash -Algorithm SHA256 -LiteralPath '.\LOD-HD-Player-v0.1.6-beta-win64.zip'
```
Compare against `LOD-HD-Player-v0.1.6-beta-SHA256SUMS.txt` (`4717d10e50852bcc77e75c0659d0b27683e975d35d6741f47158bb649970ca6d`).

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

[Install Community Animation Fixes](PLAYER_CORRECTION_ACTIVATION_GUIDE.md) · [Known Limitations](KNOWN_LIMITATIONS.md) · [LOD Character Studio (`v0.4.0-beta`)](STUDIO_FIRST_STEPS.md)
