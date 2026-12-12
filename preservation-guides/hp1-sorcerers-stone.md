# Harry Potter and the Sorcerer's Stone (PC, 2001) — working configuration

**Engine:** Unreal Engine 1 (KnowWonder) · **Tested on:** ROG Ally X, Windows 11 26H2,
1920x1080 @ 120 Hz · **Playable: yes**

## Source used

**Verified primary source:** [`01_Harry-Potter-and-the-Sorcerer-s-Stone_Win_EN_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/01_Harry-Potter-and-the-Sorcerer-s-Stone_Win_EN_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `d92de47186e9ccc8f9616a18e3fe17742e66f89f9f1d12197d0f4d28058fb874` verified against the original distribution.

MyAbandonware, MagiPack repack (`/download/mjcp-...`), ZIP
`Harry-Potter-and-the-Sorcerer-s-Stone_Win_EN_Repack.zip`, 271,662,225 bytes.
The repack bundles dgVoodoo (60 FPS cap), a resolution tool and the no-CD patch.

## Install

Inno Setup installer; silent install works:

```
Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /NOICONS /DIR=<target>
```

First run shows the video configuration dialog: choose **Direct3D Support**, never
Software Rendering. Keep the repack's dgVoodoo (bundled `DDraw.dll`, `D3DImm.dll`,
`dgVoodooCpl.exe` in the game folder).

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Game launched over SSH appears invisible while reporting "responding" | Launching from an SSH/Service session puts the process in **session 0**, which has no desktop | Relaunch through a scheduled task with the `/IT` flag so it runs in the interactive session (session 1). Verify `SessionId=1` |
| Controller ignored by the game | UE1 titles are keyboard+mouse only; the gamepad is never polled | Translate the gamepad to keyboard/mouse with **Steam Input** (Enable Steam Input on the shortcut) |
| Steam Input mouse output dead although every setting is correct | Stale Steam Input config state | Edit **any** part of the layout (even an unrelated binding) and save — the reload brings the mouse back |
| Menu button closes the game | `DefUser.ini` has `Escape=quit` | Do not map the controller's Menu button to Escape |
| No autosave | `AutoSave=False` in `Default.ini` | Saves are manual; they live in `%USERPROFILE%\Documents\Harry Potter\Save\*.usa` |

## Final working configuration

- Windowed or fullscreen via `Default.ini` (`StartupFullscreen`, viewports)
- Render devices: `D3DDrv.D3DRenderDevice` (bundled dgVoodoo translates to modern APIs)
- Steam Input: right stick = **Joystick Mouse** (deadzone source Custom, inner ~10),
  everything else mapped to keyboard/mouse outputs, never gamepad
- D-pad mapped to arrow keys — the only way into a UE1 menu without a mouse

## Notes

- `ResolutionTool\` inside the game folder changes the viewport; it makes config
  files read-only afterwards, so set in-game options first.
- Screen blank timeout shorter than the load time can break the display init on
  some systems; set the display idle timeout to 15 minutes (AC and DC).
