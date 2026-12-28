# Harry Potter and the Sorcerer's Stone (PC, 2001) — working configuration

**Engine:** Unreal Engine 1 (KnowWonder) · **Tested on:** ROG Ally X, Windows 11 26H2,
1920x1080 @ 120 Hz · **Playable: yes**

## Source used

**Verified primary source:** [`01_Harry-Potter-and-the-Sorcerer-s-Stone_Win_EN_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/01_Harry-Potter-and-the-Sorcerer-s-Stone_Win_EN_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `d92de47186e9ccc8f9616a18e3fe17742e66f89f9f1d12197d0f4d28058fb874` verified against the original distribution.

MyAbandonware, MagiPack repack (`/download/mjcp-...`), ZIP
`Harry-Potter-and-the-Sorcerer-s-Stone_Win_EN_Repack.zip`, 271,662,225 bytes.
The repack bundles dgVoodoo (60 FPS cap), a resolution tool and the no-CD patch.

## HPEngine — recommended path

[HPEngine](https://github.com/artemnikonov/hpengine) is an open-source (GPL-3.0) reimplementation
of the Unreal Engine 1 engine behind the first three Harry Potter PC games (1, 2 and 3), by Artem
Nikonov. It runs the game's own maps, scripts, textures, sounds and music from a copy you own — no
game data is included — natively on 64-bit Windows, Linux and macOS, without a CD or SafeDisc check.
Widescreen at any resolution, up to 120 FPS (the game logic stays at 60 Hz) and native gamepad
support are built in.

1. Download `HPEngine-win-x64.zip` from the [releases](https://github.com/artemnikonov/hpengine/releases) (v1.5.4 tested) and unpack it into an empty folder.
2. Run `HPEngine Launcher.exe` → **Harry Potter 1** tab → add your copy (installed game folder, CD or
   installer) → **Install** → **Play**. Without the launcher: `HPEngine\HP1Setup <game folder>`, then
   `HPEngine\HPEngine`.
3. For Steam, point the non-Steam shortcut at `HPEngine\HPEngine.exe`; native gamepad support is
   built in, so no Steam Input layout is needed.

Notes:

- The MagiPack repack is classified as a modified re-release (`MODDED_EN` — its NoDVD is not the
  retail one) and shows a benign warning; on the ROG Ally X it played 35+ minutes with wand aiming
  and spell casting intact (tested on v1.3.0 and v1.5.4).
- Saves from the original engine cannot be loaded by HPEngine.
- HPEngine identifies the edition by SHA-1 hashes: US 1.53 is the reference build, UK 1.1 and the
  Russian EA release are supported.

## Original 2001 engine — alternative

The original engine runs on the ROG Ally X with the bundled dgVoodoo and Steam Input, but it is
fragile on current systems. The fixes below keep it alive; HPEngine is the reliable path.

### Install

Inno Setup installer; silent install works:

```
Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /NOICONS /DIR=<target>
```

First run shows the video configuration dialog: choose **Direct3D Support**, never
Software Rendering (the dialog can come back after an unclean exit — always pick Direct3D).
Keep the repack's dgVoodoo (bundled `DDraw.dll`, `D3DImm.dll`, `dgVoodooCpl.exe` in the game
folder).

### Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Game launched over SSH appears invisible while reporting "responding" | Launching from an SSH/Service session puts the process in **session 0**, which has no desktop | Relaunch through a scheduled task with the `/IT` flag so it runs in the interactive session (session 1). Verify `SessionId=1` |
| Loading the tutorial level hangs right after the map change (log: `Memory Allocation Status` dump and `Attempt to assigned variable through None` cascades) | `CacheSizeMegs` is 4–6 MB — the 2001 default | Set `CacheSizeMegs=128` in `[Engine.GameEngine]` and `[Editor.EditorEngine]` of `HP.ini` |
| White screen or intro crash after patching `HP.exe` for Large Address Aware | The LAA flag breaks this engine's rendering path on the tested system | Use the original `HP.exe` (do not patch it) |
| Controller ignored by the game | UE1 titles are keyboard+mouse only; the gamepad is never polled | Translate the gamepad to keyboard/mouse with **Steam Input** (Enable Steam Input on the shortcut) |
| Steam Input mouse output dead although every setting is correct | Stale Steam Input config state | Edit **any** part of the layout (even an unrelated binding) and save — the reload brings the mouse back |
| Menu button closes the game | `DefUser.ini` has `Escape=quit` | Do not map the controller's Menu button to Escape |
| No autosave | `AutoSave=False` in `Default.ini` | Saves are manual; they live in `%USERPROFILE%\Documents\Harry Potter\Save\*.usa` |
| Still crashing on spell casts, book transitions or random moments after the fixes | The 2001 engine is unstable on current systems | Use HPEngine |

### Final working configuration

- Windowed or fullscreen via `Default.ini` (`StartupFullscreen`, viewports)
- Render devices: `D3DDrv.D3DRenderDevice` (bundled dgVoodoo translates to modern APIs)
- `CacheSizeMegs=128` in `[Engine.GameEngine]` and `[Editor.EditorEngine]`
- Steam Input: right stick = **Joystick Mouse** (deadzone source Custom, inner ~10),
  everything else mapped to keyboard/mouse outputs, never gamepad
- D-pad mapped to arrow keys — the only way into a UE1 menu without a mouse

### Notes

- `ResolutionTool\` inside the game folder changes the viewport; it makes config
  files read-only afterwards, so set in-game options first.
- Screen blank timeout shorter than the load time can break the display init on
  some systems; set the display idle timeout to 15 minutes (AC and DC).
- Keep `dgVoodoo.conf` at its defaults: a custom config from the HP4 stack turned the screen
  white on the tested system.
