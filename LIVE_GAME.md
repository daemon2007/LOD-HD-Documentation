# Live Game (`v0.3.2-beta`)

Live Game connects LOD Character Studio to the **v0.3.2 companion game runtime** on this computer only. The standalone Player does not offer this. Set the companion up first: [First Steps](STUDIO_FIRST_STEPS.md#companion-game-to-play-your-changes).

## Connect

1. Start `Live Game.cmd` in the companion. With a Player configured it runs in HD; without one it runs Native.
2. In Studio, open the **Live Game** tab and click **Connect**. Studio finds a single running game by itself; if several are running, it asks you to choose.

**If Studio does not find the game:** set View to **Advanced**, expand **Live Game diagnostics** in the **Live Game** tab, paste the full path of this file into **Session file (optional)**, press Enter, then choose **Connect**:

```
%LOCALAPPDATA%\LOD HD Studio Companion 0.3.2\state\.launch\live-session.json
```

Type your real folder in place of `%LOCALAPPDATA%`. The file holds a short-lived credential; keep it private.

## What it is for

- Native actor inspection: live party, NPC and enemy instances, textured preview, skeleton and native animations.
- Previewing supported HD animation corrections and restoring the game baseline.

Live preview editing was checked against a running game on imported Lavitz and Shana. Arbitrary NPC or enemy replacement is not supported. Instructions for an earlier release are with [v0.2-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.2-beta).
