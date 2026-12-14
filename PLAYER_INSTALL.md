# Install and play on Windows

> **Which ZIP do I download?** Go to **[Severed-Chains-HD v0.1.3-beta](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.3-beta)** and download **LOD HD Player v0.1.3-beta** ([`LOD-HD-Player-v0.1.3-beta-win64.zip`](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/download/v0.1.3-beta/LOD-HD-Player-v0.1.3-beta-win64.zip), `528,353,554` bytes). You do **not** need the source ZIP or Studio ZIP just to play.  
> Verify your download against `LOD-HD-Player-v0.1.3-beta-SHA256SUMS.txt` (`9140a8759e39c8febcb4829765867f968639c9ef37191b96dd8144a078e12ddb`) before running setup.  
> To install community battle animation fixes later, see [Player Correction Activation Guide](PLAYER_CORRECTION_ACTIVATION_GUIDE.md). Standalone Player runtimes do not include HD Pose Studio authoring tools; download **[HD Pose Studio v0.3.2-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.2-beta)** separately if you want to inspect native actors, edit supported animations, or import a custom Dart model.

## Before setup

- Use Windows x64. The batch files (`Setup.cmd`, `Play HD.cmd`, `Play Native.cmd`, `Repair or Verify.cmd`, `Uninstall.cmd`) use built-in **Windows PowerShell 5.1**—a separate PowerShell 7 installation is no longer required.
- A Windows x64 **Java 25** installation is required. If the stock Severed Chains launcher has already downloaded a compatible Java 25 runtime, setup can automatically detect and reuse it; otherwise select your Windows x64 Java 25 folder (or install from [Java 25 downloads](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)).
- Download and extract the official Severed Chains **3.0.0** Windows x64 ZIP separately, keeping its supplied `gfx/intro.mp4` and `patches/replacements/chester.tim` files. Setup verifies both. [Official 3.0.0 release](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0)
- For fresh setup, supply your four original NTSC-U discs as four raw 2352-byte-sector `.bin` images (setup reads them in place), or select an existing extracted `files` directory whose exact version-5 profile (`114,307` files) passes verification. [Upstream media guidance](https://legendofdragoon.org/projects/severed-chains/)
- Use separate writable paths for the HD install (`%LOCALAPPDATA%\LOD HD Player Beta 0.1.3` by default) and any new native extraction. Keep the official 3.0.0 support folder, download ZIP, Java, and disc images outside both. Budget at least `5 GiB` free at a fresh extraction destination and about `7.5 GiB` when ZIP, install, and extraction share one volume (`~2 GiB` for existing-data intake).

## Install alongside earlier releases & transfer saves

v0.1.3-beta installs into its own folder, `%LOCALAPPDATA%\LOD HD Player Beta 0.1.3`, side by side with `v0.1.2-beta` and earlier. Run `Setup.cmd` and leave your old installation and its saves where they are. If Setup asks for your game data, you can choose your existing `files` folder.

**Optional: bring a save across from v0.1.2-beta.** After setup, open PowerShell in the folder where you extracted the v0.1.3-beta ZIP and run this, changing the campaign and file names to yours. An existing save at the destination is not overwritten.

```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -ExecutionPolicy Bypass `
  -File '.\Release-Manager.ps1' -Action ImportSave `
  -SaveSource "$env:LOCALAPPDATA\LOD HD Player Beta\state\saves\My Campaign\start.dsav" `
  -SaveDestination 'My Campaign/start.dsav'
```

**Optional: keep your animation corrections.** Copy the contents of `%LOCALAPPDATA%\LOD HD Player Beta\state\corrections` into `%LOCALAPPDATA%\LOD HD Player Beta 0.1.3\state\corrections` (create that folder if needed).

## Setup

Extract `LOD-HD-Player-v0.1.3-beta-win64.zip` into its own download folder (Unicode paths are supported). Double-click `Setup.cmd` and select your Severed Chains `3.0.0` support folder, Java 25 (if not reused automatically), and game media. For a custom location or repeatable setup in Windows PowerShell:

```powershell
.\Setup.cmd -JavaHome 'D:\Java\jdk25' `
  -LocalSupport 'D:\Local Severed Chains' -NativeDestination 'D:\Dart Retail Data' `
  -DiscFolder 'D:\Discs'
```

For the existing extracted-data route, pass `-RetailFiles 'D:\Existing Local Data\files'` in place of `-NativeDestination` and `-DiscFolder` (or `-DiscImages`). To stream package objects without extracting all `objects/` files first, extract the `.cmd` files and `Release-Manager.ps1`, then pass `-Archive 'D:\Downloads\LOD-HD-Player-v0.1.3-beta-win64.zip'` to `Setup.cmd` or `Release-Manager.ps1`. Keep the original ZIP for repairs.

## Play, verify, repair and remove

| Action | Command |
| --- | --- |
| Play with HD models enabled | `Play HD.cmd` |
| Play with native models | `Play Native.cmd` |
| Verify the managed install and local data | `Repair or Verify.cmd` |
| Restore missing managed files | `Release-Manager.ps1 -Action Repair` with the same source media and install root |
| Remove unchanged managed files | `Uninstall.cmd` |

Pass the same `-InstallRoot` with each action if you changed the default (`%LOCALAPPDATA%\LOD HD Player Beta 0.1.3`). Back up your saves independently. Uninstall preserves saves, configuration, modifications, user corrections, unknown files, and original media.

## Troubleshooting

- Verify the download hash first with `Get-FileHash -Algorithm SHA256 -LiteralPath '.\LOD-HD-Player-v0.1.3-beta-win64.zip'` and compare against `LOD-HD-Player-v0.1.3-beta-SHA256SUMS.txt`.
- Each launch verifies the full native profile (`114,307` files) before opening the game window. Keep the launcher window open while verification completes.
- A profile mismatch calls for the supported fresh four-disc setup or a separately profile-matched version-5 extraction. If setup stops partway, keep its scratch diagnostic folder, rerun against the same HD install, and pick a new `-NativeDestination` if the previous destination is occupied.
- Repair preserves changed files. If repair names a changed managed file, review it and move a copy aside yourself before retrying.

[Known limitations and community QA](KNOWN_LIMITATIONS.md)
