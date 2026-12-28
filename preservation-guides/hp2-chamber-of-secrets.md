# Harry Potter and the Chamber of Secrets (PC, 2002) — working configuration

**Engine:** Unreal Engine 1 (KnowWonder) · **Tested on:** ROG Ally X, Windows 11 26H2,
1920x1080 @ 120 Hz · **Playable: yes**

## Source used

**Verified primary source:** [`02_Harry-Potter-and-the-Chamber-of-Secrets_Win_EN_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/02_Harry-Potter-and-the-Chamber-of-Secrets_Win_EN_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `0beaf47be698b08edd74d77ae3d7be8153ee54668fcad28d3b0544f7440ba221` verified against the original distribution.

MyAbandonware, MagiPack repack (`/download/mjcs-...`), ZIP
`Harry-Potter-and-the-Chamber-of-Secrets_Win_EN_Repack.zip`, 295,937,502 bytes.

## Install

Inno Setup; silent install works (`/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /NOICONS /DIR=`).
Executable: `system\Game.exe`. Repack constraints worth keeping:

- Do not change video options in the game launcher; use `ResolutionTool\HPSettings.exe`.
- Do not use the unofficial DirectX 9 renderer (broken transparency).
- The ResolutionTool makes config files read-only — set in-game settings first,
  then the resolution.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Level load freezes on a white screen; memory flat, CPU idle; Windows shows "not responding" | The shipped `Default.ini` has `WindowedRenderDevice=SoftDrv.SoftwareRenderDevice` and `RenderDevice=GlideDrv.GlideRenderDevice`, and **`GlideDrv.dll` does not exist** in the install. The 2D menu works under either device; only the 3D level load fails | Set **all three** render device keys in `[Engine.Engine]` (`GameRenderDevice`, `WindowedRenderDevice`, `RenderDevice`) to `D3DDrv.D3DRenderDevice`. This alone fixed level loading |
| The hang masquerades as a fullscreen problem | The render device keys were still broken during three fullscreen attempts (640x480, 1920x1080, and dgVoodoo `FullscreenAttributes=fake`) | **Fix the render device keys first**, then retry the video mode |
| Display turns off during load and may break the mode transition | Display idle timeout was 15 seconds | Set the display idle timeout to 900 s (15 min) for AC and DC |
| Fullscreen at the wrong resolution after fixing the devices | `FullscreenViewportX/Y` still 640x480 | Set `FullscreenViewportX/Y` to the panel's native resolution |
| Load menu shows a save that cannot be loaded | HP2 has no working save folder at first run; its real saves live in `%USERPROFILE%\Documents\Harry Potter II\Save\Slot1\*.usa` (the four `.usa` files inside `system\` are shipped game data, not saves) | Test with **New Game**, not Load, on a fresh install |
| No log file anywhere | This engine writes its log to `%USERPROFILE%\Documents\Harry Potter II\Game.log`, not to the game folder | Look there; `-log` is ignored |
| Controller ignored | UE1 = keyboard+mouse only | Steam Input with keyboard/mouse outputs (same recipe as Sorcerer's Stone) |

## Final working configuration

> **External controller (PS3):** layouts are saved per controller, so select this one for the PS3 pad as well. Setup and button names: [Playing with a PS3 controller](https://www.anthonylzq.dev/preservation/external-controller-ps3/).

- `Default.ini`: `StartupFullscreen=True`, `FullscreenViewportX/Y=1920/1080`,
  `FullscreenColorBits=32`, all render devices `D3DDrv.D3DRenderDevice`
- Backups kept as `Default.ini.bak` / `.windowed.bak` / `.renderfix.bak` /
  `.preFullscreen.bak`
- The game rewrites `default.ini` during play but preserves manual edits to the
  render device keys

## Notes

- `Win32_VideoController` is the only reliable resolution source from a remote
  session — .NET `Screen.PrimaryScreen` reports the virtual desktop of the
  calling session (1024x768), not the real display.
- Health evidence for the hang: Windows Application log (`AppHang`, id 1002) plus
  process CPU/memory trend. Flat memory + idle CPU = the engine is waiting, not
  loading.
