# Known Limitations & Community Beta QA

This is an initial **Community Beta** (Windows x64). **LOD HD Player `v0.1.3-beta`** and **LOD Character Studio `v0.3.2-beta`** were each checked on one existing Windows x64 machine; neither was tested on an entirely fresh Windows installation. Testing across diverse Windows setups, CPUs, GPUs, and drivers is part of **Community Beta QA**.

If you hit a setup, startup, or rendering issue, please open a bug report with your Windows build, CPU/GPU, driver version, install path, and exact steps.

## LOD HD Player (`v0.1.3-beta`)

- **Native fallbacks by design:** HD models cover the **9 playable characters** in supported overworld scenes and normal battles, plus the additions below. **Dragoon forms**, **scripted native battle cinematics**, **other enemies**, and certain unsupported story/costume variants intentionally fall back to native PS1 models.
- **Additions in this version:** Urobolus (cave scene and battle), cloaked Lloyd in field scenes at Hellena Prison and Indels Castle, Feyrbrand in the opening, Kongol at Hoax, and Emperor Doel in the first form of the Black Castle battle.
- **Urobolus:** its tail passes through the cave wall as it comes out of the opening.
- **Kongol at Hoax:** during the finishing cinematic, the model and axe switch to the originals for part of the scene.
- **Emperor Doel:** the figure standing in the throne room before the fight is the original model, one special attack effect briefly shows the original, and his Dragoon form is original.
- **Folder names with non-English letters:** the launcher handles such a temporary-folder or account path with Windows short (8.3) names. It does not work on drives where those are turned off, and an account or install path of this kind was not tested for this release.
- **Rough animations & beta polish:** Some movements, transitions, and combat poses are still rough around the edges. You can fix and share individual battle animations using **LOD Character Studio** and install community `.animcorr.json` files directly into `state/corrections` (see [Player Correction Activation Guide](PLAYER_CORRECTION_ACTIVATION_GUIDE.md)).
- **Strict retail data verification:** Setup verifies an exact NTSC-U version-5 retail profile (114,307 files). Use your own 4 original NTSC-U `.bin` disc images or a separately verified version-5 extraction.
- **Native rollback:** Launching `Play Native.cmd` always restores unmodified native PS1 models and ignores all user animation corrections.

## LOD Character Studio (`v0.3.2-beta`)

- Custom **battle** character import and in-game replacement work for all nine playable characters. Custom **field** replacement is for **Dart only**.
- Shana and Miranda need eight specific hand and finger joints for the bow; a model without them can be imported but not activated.
- HD in the companion needs Player assets: **[v0.1.3-beta](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.3-beta)** passed file and launch checks only; the companion was built and qualified with v0.1.2-beta.
- The new v0.1.3-beta enemy and story models do not appear in the companion's own game.
- Extract the Studio Starter Assets before the first launch. Install into a plain (ASCII) path.
- Native previews approximate PS1 rendering. Shana and Miranda support body-joint corrections only.
- Original-game-derived battle timelines are not hosted; generate them locally ([policy](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).

## What was and was not checked

Checked: the Studio and Engine test suites, and on one Windows machine the import-to-rollback workflow for all nine battle characters in controlled battle setups. Live preview editing was tried on imported Lavitz and Shana.

Not checked:

- Natural story gameplay with replacement models.
- Visual quality of replacement models and corrections has not been formally accepted.
- Regression rendering of the prison scene with Albert and HD Fruegel, and Dart field runtime behavior.
- One Windows file-symlink protection case could not be exercised on the test machine.
- The app is not code-signed and was tested on one machine.
- Academy v26.1 was written before v0.3.2-beta: it calls the app HD Pose Studio, describes custom import as Dart only, and describes pasting the Live Game session file by hand.

## Known issues

- The import wizard can stop responding for a few seconds while it prepares animations.
- A walk correction shows only while walking. Running is the default; on a keyboard, hold Shift.
- Once, at 200% display scaling, the Pose inspector showed the previous joint's values. Switching tabs corrected it.
- Do not reopen a project that holds a view-only draft in an earlier v0.3 build.
