# Known Limitations & Community Beta QA

This is an initial **Community Beta** (Windows x64). **LOD HD Player `v0.1.5-beta`** and **LOD Character Studio `v0.3.3-beta`** were each checked on one existing Windows x64 machine; neither was tested on an entirely fresh Windows installation. Testing across diverse Windows setups, CPUs, GPUs, and drivers is part of **Community Beta QA**.

If you hit a setup, startup, or rendering issue, please open a bug report with your Windows build, CPU/GPU, driver version, install path, and exact steps.

## LOD HD Player (`v0.1.5-beta`)

- **New built-in Dart model (V3):** Reviewed by the project owner in opening chase footage, but **not yet visually reviewed in battle or other field scenes**. Please report visual issues.
- **Dragoon Dart:** Not yet exercised with `v0.1.5-beta`.
- **Update.cmd in `v0.1.5-beta`:** Because this repository moved to `daemon2007/LOD-HD-Player`, `Update.cmd` inside `v0.1.5-beta` points to the pre-move URL and will reject redirects. Upgrade to future versions by downloading the new ZIP and running `Setup.cmd`.
- **Native fallbacks by design:** HD models cover the **9 playable characters** in supported overworld scenes and normal battles, plus **Urobolus**, **cloaked Lloyd** (Hellena & Indels Castle), **Feyrbrand** (opening), **Kongol at Hoax**, and **Emperor Doel** (first form in Black Castle). **Dragoon forms**, **scripted native battle cinematics**, **other enemies**, and certain unsupported story/costume variants intentionally fall back to native PS1 models.
- **Known scene limits:**
  - **Urobolus:** Tail passes through the cave wall as it emerges from the opening.
  - **Kongol at Hoax:** During the finishing cinematic, the model and axe briefly switch to original PS1 models.
  - **Emperor Doel:** The figure standing in the throne room before the fight, one special attack effect, and his Dragoon form use original models.
- **Folder names with non-English letters:** The launcher uses Windows short (8.3) names for non-ASCII temp/account paths; this does not work on drives where 8.3 names are disabled.
- **Rough animations & beta polish:** Some movements and combat poses are still rough. You can fix and share individual battle animations using **LOD Character Studio** and install community `.animcorr.json` files into `state/corrections` (see [Install Community Animation Fixes](PLAYER_CORRECTION_ACTIVATION_GUIDE.md)). *(Corrections made for the older V2 Dart do not apply to V3 Dart in `v0.1.5-beta`.)*
- **Strict retail data verification:** Setup verifies an exact NTSC-U version-5 retail profile (`114,307` files). Use your own 4 original NTSC-U `.bin` disc images or a matching extraction.
- **Native rollback:** Launching `Play Native.cmd` always restores unmodified native PS1 models and ignores all user animation corrections.

## LOD Character Studio (`v0.3.3-beta`)

- Custom **battle AND outside-battle (field)** character import and in-game replacement work for all nine playable characters (weapons and wings stay the game's own; prisoner Albert, the King, and cloaked Lloyd are not covered).
- Non-Dart outside-battle field replacements have limited in-game testing so far.
- Shana and Miranda require `LeftForeArm`, `LeftHand`, and `RightHand`; finger joints are optional (open hand by default, configurable in the Package tab).
- **Companion HD mode:** Paired with **[LOD HD Player `v0.1.5-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta)** (`%LOCALAPPDATA%\LOD HD Player\runtime`); older Player versions (`v0.1.3-beta` and earlier) are refused.
- Extract the Studio Starter Assets before first launch. Install Studio into a plain ASCII path.
- Native previews approximate PS1 rendering. Shana and Miranda support body-joint corrections only.
- Original-game-derived battle timelines are not hosted; generate them locally ([policy](https://github.com/daemon2007/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).
- **Interactive Academy v26.1** ships unchanged (still refers to `HD Pose Studio`, `Player v0.1.2-beta`, and `Dart only` for field models). Follow [Studio First Steps](STUDIO_FIRST_STEPS.md) and `HOW-TO-USE.txt` for `v0.3.3-beta`.

## What was and was not checked (Studio `v0.3.2-beta`)

Checked: automated Studio and Engine test suites, and on one Windows machine the import-to-rollback workflow for all nine battle characters in controlled battle setups. Live preview editing was checked on imported Lavitz and Shana.

Not checked:
- Natural story gameplay with replacement models.
- Visual quality of replacement models and corrections has not been formally accepted.
- Regression rendering of the prison scene with Albert and HD Fruegel, and Dart field runtime behavior.
- One Windows file-symlink protection case could not be exercised on the test machine.
- Binaries are not code-signed and were tested on one machine.
- Academy v26.1 was written before `v0.3.2-beta`: it calls the app HD Pose Studio, describes custom import as Dart only, and describes pasting the Live Game session file by hand.

## Known Studio UI issues

- The import wizard can pause briefly while preparing animations.
- Walk corrections appear only while walking (running is default; hold **Shift** on keyboard to walk).
- Once, at 200% display scaling, the Pose inspector showed the previous joint's values; switching tabs refreshes it.
- Do not reopen a project that holds a view-only draft in an earlier `v0.3` build.
