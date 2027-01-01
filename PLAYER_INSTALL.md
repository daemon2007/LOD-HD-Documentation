# Install and Play on Windows (`LOD HD Player v0.3.4-beta`)

> **Only need one download from this project:** Go to **[LOD-HD-Player `v0.3.4-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.3.4-beta)** and download [**`LOD-HD-Player-v0.3.4-beta-win64.zip`**](https://github.com/daemon2007/LOD-HD-Player/releases/download/v0.3.4-beta/LOD-HD-Player-v0.3.4-beta-win64.zip) (`1,092.9 MiB`). You do **not** need the source ZIPs or LOD Character Studio just to play. *(Already on `v0.1.5-beta` or later? Just run `Update.cmd` in your existing install.)*

---

## 1. What You Need Before Starting

1. **Windows 10/11 (64-bit)** — uses built-in Windows PowerShell 5.1 (works whether launched by double-click or from PowerShell 7).
2. **Official [Severed Chains 3.0.0 (Windows x64)](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0)** — unzip it into its own folder (keep its `gfx/intro.mp4` and `patches/replacements/chester.tim` files intact).
3. **[Java 25 (Windows x64)](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)** — if you already ran official Severed Chains, Setup can automatically detect and reuse its Java 25.
4. **Your own 4 NTSC-U PS1 discs** (`.bin` disc images) — *or* an already extracted Severed Chains `files` folder. ([Upstream media guidance](https://legendofdragoon.org/projects/severed-chains/))
5. **Free disk space:** About `7.5 GiB` free for a fresh 4-disc extraction (or `~2.5 GiB` if reusing an existing `files` folder).

---

## 2. Install (5 Steps)

1. **Unzip** `LOD-HD-Player-v0.3.4-beta-win64.zip` into its own writable folder (separate from your Severed Chains 3.0.0 folder).
2. **Double-click `Setup.cmd`** and answer the prompts to select:
   - Your official Severed Chains 3.0.0 folder
   - Java 25 (if not detected automatically)
   - Your 4 disc `.bin` images (or your existing extracted `files` folder)
3. **Wait for setup to finish.** By default, the Player installs to `%LOCALAPPDATA%\LOD HD Player`. At the end, Setup asks whether you want shortcuts (just press Enter for no) and whether to open the Player folder (press Enter for yes).
4. *(Optional)* **Double-click `HD Backgrounds.cmd`** in your installed Player folder to set up `qmqz`'s 4K pack or 60 FPS battles (see Section 4 below).
5. **Play:** Double-click **`Play HD.cmd`** (or **`Play Native.cmd`** anytime to return to original PS1 models and backgrounds).

> **Important notes for first-time players:**
> - **Windows SmartScreen:** Beta scripts/binaries are not yet code-signed. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
> - **First launch takes several minutes:** Setup and each launch verify your game files (`114,307` files) before opening the game window. Leave the console window open until the title screen appears.

---

## 3. Upgrading from an Earlier Beta

- **From `v0.1.5-beta` or later:** Double-click **`Update.cmd`** inside your existing `%LOCALAPPDATA%\LOD HD Player` folder. It downloads `v0.3.4-beta`, verifies its SHA-256 checksum, and upgrades in place while preserving your saves, `scenery.json`, `scenery-trust/`, settings, and user files.
- **From `v0.1.4-beta` or earlier:** Download [`LOD-HD-Player-v0.3.4-beta-win64.zip`](https://github.com/daemon2007/LOD-HD-Player/releases/download/v0.3.4-beta/LOD-HD-Player-v0.3.4-beta-win64.zip), extract it into a new folder, and run **`Setup.cmd`** (upgrades in place or installs side by side and offers to copy your saves).
- **Stuck on "Resume Setup with the original Player media"?** Download `v0.3.4-beta`, extract it into a new folder, and run the new **`Setup.cmd`**. It moves the unfinished install aside and starts a fresh one.
- **Saved pose corrections:** Pose corrections saved against pre-`v0.1.6` built-in models no longer load; re-create them on the updated models if needed. Your game saves are unaffected.

---

## 4. Optional 4K Pack and 60 FPS (Credit: `qmqz`)

The 4K backgrounds, HD menus, battle arenas, 4K world map and effects are provided separately by **`qmqz`**. Open **HD Backgrounds.cmd** to download, verify and install qmqz’s optional 4K pack. Choose a folder outside Player. Select it again to resume a download or reuse your ZIP. Save after verification.

For manual installation, all three links carry the same file:

- **Official download:** https://drive.google.com/drive/folders/1CxU0UhbBCANn4AnsIKWYmYQwGX2cTgZl
- **Alternate download (approved by qmqz):** https://drive.google.com/file/d/116NG_674djfnOzG64J9LFJxvcxrS74uX/view
- **Second alternate download (OneDrive, approved by qmqz):** https://1drv.ms/u/c/b3012d88a0f49a69/IQCChYJ-1MfYTKGD2Kwjxk19AUSH_IOK_4qnl7ZhiYafLEo?e=VddH4W

1. Extract the pack to its own folder **outside** your Player installation. Do **not** copy its JARs into `state/mods`, and do not follow the pack's own `Install HD.txt`.
2. Open **`HD Backgrounds.cmd`** beside `Play HD.cmd` in your installed Player folder.
3. Choose the extracted folder that contains `mods` and let the window check it.
4. Turn on the switches you want, then click **Save**. Hover over a switch to read what it does. All are off at first:
   - 4K backgrounds
   - HD interface and menus
   - Battle arenas
   - 4K world map
   - Field effects and props
   - Battle spell and light effects
   - Boss effects and some summons
   - Battle screen effects and movies
5. Launch **`Play HD.cmd`** to use your choices, or **`Play Native.cmd`** anytime for the original models and backgrounds.

**60 FPS (Experimental)** is in the same window. It makes battles in Play HD smoother and needs no pack. It is off by default; turn it off again if you see problems.

**Verification & security:** Player ships 45 pinned SHA-256 fingerprints, and no pack data or JARs, in `runtime/scenery-seed.json`. Any module whose SHA-256 differs is flagged **Experimental** and requires explicit consent before loading. A changed JAR can execute arbitrary Java code with your Windows account permissions, so only approve Experimental versions from a source you trust. The backgrounds have visible seams in some areas and use more graphics memory. The 4K world map uses about 1 GB more. More detail: [External Scenery Guide](https://github.com/daemon2007/LOD-HD-Player/blob/main/docs/external-scenery.md).

---

## 5. Launcher Shortcuts

| Action | Double-click |
| --- | --- |
| Play with HD models & lighting enabled | `Play HD.cmd` |
| Play with original PS1 models & backgrounds | `Play Native.cmd` |
| Set up the optional 4K pack and 60 FPS battles | `HD Backgrounds.cmd` |
| Update in place to newer releases | `Update.cmd` |
| Check / repair installed files | `Repair or Verify.cmd` |
| Uninstall (keeps your saves & settings) | `Uninstall.cmd` |

To add Desktop shortcuts later, open a Command Prompt in the Player folder and type `"Repair or Verify.cmd" -Shortcuts Desktop`, with the quotes. Use `StartMenu` or `Both` in place of `Desktop` if you prefer.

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
Get-FileHash -Algorithm SHA256 -LiteralPath '.\LOD-HD-Player-v0.3.4-beta-win64.zip'
```
Compare against `LOD-HD-Player-v0.3.4-beta-SHA256SUMS.txt` (`485065e7e3e2c511272bb2d5195761f1343e54dc36f37119d0aea9d2a3e1abe8`).

### Manual save import
```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -ExecutionPolicy Bypass `
  -File '.\Release-Manager.ps1' -Action ImportSave `
  -SaveSource 'D:\Old Player\state\saves\My Campaign\start.dsav' `
  -SaveDestination 'My Campaign/start.dsav'
```

### Troubleshooting
- **`Canonical Ogg digest mismatch`:** Fixed in `v0.1.8-beta`. Download the latest version, extract it into a new folder, and run `Setup.cmd` with the `files` folder you already have. If Setup still names an audio file, extract your discs again with this version.
- **Profile mismatch:** Setup requires an exact NTSC-U version-5 retail profile (`114,307` files — four raw 2352-byte-sector `.bin` images or a matching extraction). The 41 converted music and voice files may differ slightly between PCs; Setup accepts them if they are complete, undamaged and the right length.
- **Interrupted setup:** Run `Setup.cmd` again with the same install folder. `v0.1.9-beta` and later move an unfinished install from an older version aside, as `<folder> (unfinished setup <date>)`, and delete nothing. If the default folder for the extracted game files is taken, it uses a new name. Once the new install works and has any saves you want to keep, you can delete the `(unfinished setup <date>)` folder and any leftover `.hd-extraction-` folder beside it.
- **Repair:** `Release-Manager.ps1 -Action Repair` preserves modified files; if it flags a modified managed file, move your copy aside before retrying.

</details>

---

[Install Community Animation Fixes](PLAYER_CORRECTION_ACTIVATION_GUIDE.md) · [Known Limitations](KNOWN_LIMITATIONS.md) · [LOD Character Studio (`v0.4.0-beta`)](STUDIO_FIRST_STEPS.md)
