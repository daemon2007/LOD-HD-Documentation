# LOD Character Studio v0.4.0-beta (Latest Studio Release)

Published December 16, 2026 on **[LOD-Studio `v0.4.0-beta`](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.4.0-beta)**. It supersedes `v0.3.3-beta`.

- **Updated battle calibration (`12B.1-8`) & outside-battle hands:** Fixes tested wrist twist, finger-curl direction, and weapon-grip alignment across the nine playable character rigs and fixtures; aligns elongated outside-battle hands along the forearm and relaxes Meru's idle fingers. *(Existing imports keep their old calibration until recalibrated or reimported.)*
- **Default walk & run motion corrections shared with Player:** Corrects Kongol's backwards unarmed walk wrist, Rose's inward right knee and foot, and Dart's open sword hand by default (your saved corrections still take priority).
- **Custom battle weapons and animated bows:** Import custom weapon models, adjust grip placement, and use them in-game — including animated bowstrings for bow characters.
- **Animation diagnostics & single-clip safe-fix preview:** Highlights likely animation defects and previews safe fixes for one clip with undo. Batch auto-fix across many clips and NPC replacement are not in this release.
- **Interactive Academy v27:** Updated for `LOD Character Studio v0.4.0-beta`, all nine characters, custom battle weapons/bows, and `Player v0.1.6-beta`, with nine new `v0.4.0` screenshots (four pictures remain from `v0.3`).
- **Paired with LOD HD Player `v0.1.6-beta`:** Companion installs to `%LOCALAPPDATA%\LOD HD Studio Companion 0.4.0`, copies user data from `v0.3.3`–`v0.3`, accepts `Player v0.1.6-beta`, and refuses `v0.1.5-beta` and earlier.
- **Known limits:** Safe-fix Apply was not exercised on screen, live preview of a battle correction was not exercised in the packaged `v0.4.0` smoke, 3 `FilesystemPrivilege` symlink tests were skipped on the qualification host, 4 Academy v27 pictures remain from `v0.3`, and two Diagnostics Stage 2 follow-ups are deferred to the next release. See [Known Limitations](KNOWN_LIMITATIONS.md).

---

# LOD HD Player v0.1.6-beta (Latest Player Release)

Published December 16, 2026 on **[LOD-HD-Player `v0.1.6-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.6-beta)**. It supersedes `v0.1.5-beta`.

- **Recalibrated battle models for all nine playable characters (`12B.1-8`):** Fixes long-standing wrist, hand, finger, and weapon-grip alignment issues across the party, plus Kongol's battle face-weight fix.
- **Improved outside-battle (field) models & default walk/run fixes:** Straighter unarmed hands across all nine heroes, relaxed Meru idle fingers, Kongol unarmed walk wrist fix, Rose walk/run right knee/foot fix, and Dart outside-battle sword grip fix. Unarmed outside-battle forms for the eight non-Dart heroes now follow native animations.
- **Custom battle weapons and bows:** Supports custom battle weapons and animated bows packaged in [LOD Character Studio `v0.4.0-beta`](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.4.0-beta).
- **Updating:** From `v0.1.5-beta`, run `Update.cmd` in your existing install (verified live against GitHub). **`v0.1.4-beta` and earlier cannot update themselves** — download `v0.1.6-beta` and run `Setup.cmd`. Pose corrections saved against earlier built-in models no longer load and must be redone.
- **Known limits:** Kongol's stomach armor can break slightly in some battle poses, extreme poses can leave a small under-chin crease, unarmed field Miranda was not reached in live review, and Dragoon Dart remains unexercised on V3. See [Known Limitations](KNOWN_LIMITATIONS.md).

---

# LOD Character Studio v0.3.3-beta (superseded)

Published December 14, 2026 on **[LOD-Studio `v0.3.3-beta`](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.3-beta)**. It supersedes `v0.3.2-beta`.

- **Outside-battle (field) replacement for all nine playable characters** (alongside 9-character battle replacement; weapons and wings stay the game's own).
- **Aligned with LOD HD Player `v0.1.5-beta`:** Companion auto-detects `%LOCALAPPDATA%\LOD HD Player\runtime`, carries V3 Dart and Cut 703 chase coverage, and refuses older Player versions (`v0.1.3-beta` and earlier).
- **Import & UX polish:** Early bow-joint checking, optional finger joints for Shana/Miranda (open-hand setting), wrapper-node skins accepted, separated In-battle / Outside-battle Character Replacements, wrapped tooltips, Beginner strength slider, clean missing-assets setup prompt, and custom Companion folder discovery.
- **Interactive Academy v26.1** ships unchanged; follow `HOW-TO-USE.txt` and [Studio First Steps](STUDIO_FIRST_STEPS.md) for `v0.3.3-beta`.

---

# LOD HD Player v0.1.5-beta (superseded)

Published December 14, 2026 on **[LOD-HD-Player 0.1.5-beta](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta)**. It supersedes 0.1.4-beta.

- **Fixed Update.cmd for daemon2007/LOD-HD-Player:** Updates the pinned updater URLs and latest.json so in-place Full-ZIP updates work after the repository move.
- **Includes everything from 0.1.4-beta:** Built-in V3 Dart (battle + field + opening chase), all 9 playable HD characters, Urobolus, cloaked Lloyd, Feyrbrand, Hoax Kongol, Emperor Doel, managed side-by-side install (%LOCALAPPDATA%\LOD HD Player), and Play Native.cmd fallback.
- **Upgrading from 0.1.4-beta:** Download LOD-HD-Player-v0.1.5-beta-win64.zip and run Setup.cmd once to upgrade in place; future releases can use Update.cmd.

---

# LOD HD Player v0.1.4-beta (superseded)

Published December 14, 2026 on **[LOD-HD-Player 0.1.4-beta](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.4-beta)**. It replaces 0.1.3-beta for playing.

- **New built-in Dart model (V3):** Replaces Dart in battle and field scenes, including the Feyrbrand chase in the opening. Play Native.cmd still shows original PS1 models.
- **Side-by-side install & save copy:** Installs by default to %LOCALAPPDATA%\LOD HD Player and automatically offers to copy saves from 0.1.3-beta or 0.1.2-beta (Y).
- **Note on Update.cmd:** Because this repository moved to daemon2007/LOD-HD-Player, Update.cmd inside 0.1.4-beta points to the pre-move URL; upgrade to future versions by downloading the new ZIP and running Setup.cmd.
- See [Install and Play](PLAYER_INSTALL.md) and [Known Limitations](KNOWN_LIMITATIONS.md).

---

# LOD HD Player v0.1.3-beta (superseded)

Published December 13, 2026 on **[LOD-HD-Player v0.1.3-beta](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.3-beta)**. It replaces v0.1.2-beta for playing.

- **New HD models:** Urobolus in the Limestone Cave (cave scene and battle), cloaked Lloyd in field scenes at Hellena Prison and Indels Castle, Feyrbrand in the opening, Kongol as the enemy at Hoax, and Emperor Doel in the first form of the Black Castle battle.
- **Installs side by side:** it uses its own folder, `%LOCALAPPDATA%\LOD HD Player Beta 0.1.3`, and leaves v0.1.2-beta and its saves alone. See [Install and Play](PLAYER_INSTALL.md) to copy saves and corrections.
- **Unchanged:** the nine playable characters, their assets and the third-party libraries.
- See [Known Limitations](KNOWN_LIMITATIONS.md) for the cases that still show original models.

---

# LOD Character Studio v0.3.2-beta

Published December 9, 2026 on **[LOD-Studio v0.3.2-beta](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.2-beta)**. It replaces v0.3.1-beta. HD Pose Studio is now **LOD Character Studio**.

- Import, calibrate, correct, package and activate custom **battle** models for all nine playable characters, several at once, keeping each character's built-in HD weapon. Custom **field** replacement remains Dart only.
- **File → Character Replacements** enables, disables or restores each built-in model.
- Studio finds a single running game by itself when you choose **Connect** in Live Game.
- The companion installs beside earlier ones and copies your saves, packages, corrections and settings. See [First Steps](STUDIO_FIRST_STEPS.md#upgrading-from-v03-beta).
- It was released with Player v0.1.2-beta as its HD asset source. Player v0.1.3-beta, published later, passed file and launch checks only.

---

# HD Pose Studio v0.3.1-beta (superseded)

Published on **[LOD-Studio v0.3.1-beta](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.1-beta)**. It replaces v0.3-beta.

- HD in the companion now uses the current **[Player v0.1.2-beta](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.2-beta)**. v0.3-beta asked for the superseded v0.1.0-beta, which you no longer need.
- The companion installs beside the v0.3 one and copies your saves, packages, corrections and settings. See [First Steps](STUDIO_FIRST_STEPS.md#upgrading-from-v03-beta).
- The companion carries third-party notices, with source for its LGPL, AGPL and GPL-with-exception libraries as a separate download. Academy v26.1 updates the setup passages.

---

# HD Pose Studio v0.3-beta (superseded)

Published on **[LOD-Studio v0.3-beta](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3-beta)** with Interactive Academy v26 and a companion game runtime.

- Import your own rigged model for **Dart only** (battle normal form or standing field form), calibrate it and replace Dart in the game, with roll back.
- Package your corrections, safer Auto Key and draft handling, and a simpler inspector layout.
- HD in the companion needs **[Player v0.1.0-beta](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.0-beta)** assets. Live Game is connected [by hand](LIVE_GAME.md).
- Not checked: battle gameplay on this release, visual quality, an unaided run by a new user, and independent browser verification of the Academy. See [Known Limitations](KNOWN_LIMITATIONS.md).

---

# HD Pose Studio v0.2-beta (Studio & Native Actor Explorer Update)

Published on **[LOD-Studio v0.2-beta](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.2-beta)** (owner-accepted for public community beta). **No previous Studio version is required.**

- **LOD HD Player `v0.1.2-beta`** remains the release for playing the existing HD remaster (`Severed-Chains-HD v0.1.2-beta`).
- **HD Pose Studio `v0.2-beta`** adds **Native Actor Explorer** alongside existing supported HD animation authoring:
  - Live native actor discovery across connected sessions, including party members, NPCs, and enemies with individual actor instance identification.
  - Textured native model preview, skeleton hierarchy inspection, and native animation browsing and playback.
  - Local actor/appearance catalog browsing, offline bookmarking, and supported local reference exports (OBJ, MTL, PNG, and supported animation sequences).
  - Existing HD animation correction tools with Live Game preview and baseline restoration via the matching companion Engine (`HD-Pose-Studio-v0.2-beta-live-engine-win64.zip`, Engine `4ce74ecaf83ee7ff4cd1ce3cd144a8ef147dfd5f`).
- **Scope & qualification disclosures:**
  - Arbitrary NPC or enemy HD replacement is outside `v0.2-beta` scope.
  - Studio `v0.2-beta` passed simulated clean-host qualification on the existing Windows host (not tested on an entirely fresh Windows installation).
  - Bundled Java 25 supports ASCII Studio installation paths; Unicode installation paths require an explicit external Windows x64 Java 25 (`-JavaHome`) and a writable ASCII `TEMP` folder.
  - Supported HD Live Game workflows require the `-HdAssets` argument pointing to a separately installed **`LOD HD Player v0.1.0-beta`** `runtime` directory (the exact HD asset prerequisite qualified for Studio `v0.2-beta`).

---

# LOD HD Player v0.1.2-beta (Player Update)

Supersedes `v0.1.0-beta` for the **Windows Player** runtime (`LOD-HD-Player-v0.1.2-beta-win64.zip`, [LOD-HD-Player v0.1.2-beta](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.2-beta)).

- **Installer & usability fixes:** Native **Windows PowerShell 5.1** support (no PowerShell 7 required), improved **Java 25** detection/reuse, four-disc `.bin` or verified version-5 `files` intake, **Unicode** path handling, `Repair`, `Uninstall`, and explicit `-Action ImportSave` / `-Action ExportSave` save transfer when installing alongside `v0.1.0-beta`.
- **Weapon manifest & metadata integrity fixes:** Repaired sibling `manifest.json` SHA-256 digests (`p197`, `p201`, `p205`, `p209`) in the packaged runtime catalog and sanitized distribution metadata.
- **Unchanged HD scope & disclosures:** Same **9 playable characters** as `v0.1.0-beta` (no new HD characters); standalone Player runtimes do not include Studio v0.2 features; clean-host testing remains a simulated local qualification pending broader community beta QA.

---

# First Community Beta (M3-4B.2, `v0.1.0-beta`)

Built from Engine `851583f4e2d08d0a77cba0e3882a326c2cca10f9` and HD Pose Studio `9d9d64af403623937cd6252d8c3b4f7b3d10ebc5`.

## Gameplay Demonstration

[![Watch the Legend of Dragoon HD Remaster Community Beta Demo](https://img.youtube.com/vi/5W-QCHCp_OE/maxresdefault.jpg)](https://youtu.be/5W-QCHCp_OE)

Watch on YouTube: https://youtu.be/5W-QCHCp_OE

See [Known Limitations & Community Beta QA](KNOWN_LIMITATIONS.md) for current beta scope and how to report feedback.
