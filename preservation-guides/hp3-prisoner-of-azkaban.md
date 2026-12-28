# Harry Potter and the Prisoner of Azkaban (PC, 2004) — working configuration

**Engine:** Unreal Engine 1 (KnowWonder — same family as the first two games) ·
**Tested on:** ROG Ally X, Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes**

## Source used

**Verified primary source:** [`03_Harry-Potter-and-the-Prisoner-of-Azkaban_Win_EN_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/03_Harry-Potter-and-the-Prisoner-of-Azkaban_Win_EN_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `0adff99d1697ca5766b2c30311235a66ef7caa27a2a52be92527c35137847135` verified against the original distribution.

MyAbandonware, MagiPack repack (`/download/mjd3-...`), ZIP
`Harry-Potter-and-the-Prisoner-of-Azkaban_Win_EN_Repack.zip`, 393,032,208 bytes.
Executables: `system\hppoa.exe`, `ResolutionTool\HPSettings.exe`.

## Install

Inno Setup; silent install works. Unlike HP1/HP2, this one ships **correctly
configured**: a single `RenderDevice=D3DDrv.D3DRenderDevice` (the HP2 broken-keys
problem does not exist here), and there is no first-run video dialog — it goes
straight to the menu.

Repack note: **do not uncheck the DirectX box** inside the ResolutionTool.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Mouse cursor cannot reach the right side of the screen in menus | Fullscreen ran at 800x600 (4:3) on a 16:9 panel; the cursor logic works in game units while the image is scaled | Setting `MenuViewport` to match `FullscreenViewport` alone did **not** fix it; setting **both `FullscreenViewport` and `MenuViewport` to the panel's native 1920x1080** fixed it immediately |
| `MenuViewport=640x480` shipped with `FullscreenViewport=800x600` | Legacy defaults | Keep `MenuViewportX/Y` equal to `FullscreenViewportX/Y`, at the native resolution |
| Menu button would close the game | Not the case here | `DefUser.ini` has `Escape=ShowMenu` — mapping Menu to Escape is **safe** (unlike HP1/HP2 where it is `quit`) |
| Controller ignored | UE1 = keyboard+mouse only | Steam Input with keyboard/mouse outputs |
| In-game keys unknown | Ships no readable binds | Defaults: movement on the **arrow keys** (canonical, not WASD), `LeftMouse`/`Alt`=Fire, `Space`/`RightMouse`=Jump+WingFlap, `Enter`=Use/BypassCutscene, `Tab`=ShowMap |

## Final working configuration

> **External controller (PS3):** layouts are saved per controller, so select this one for the PS3 pad as well. Setup and button names: [Playing with a PS3 controller](https://www.anthonylzq.dev/preservation/external-controller-ps3/).

- Windowed/fullscreen native 1920x1080; windowed viewport 640x480 only as fallback
- Config actually lives in `%USERPROFILE%\Documents\Harry Potter and the
  Prisoner of Azkaban\hppoa.ini` + `User.ini` — the game folder's `Default.ini`
  is the base template the first run copies from
- Saves: `Save0.usa`, `Save1.usa` in the same Documents folder
- The install also carries `XboxDrv`/`SDLDrv` client sections (Xbox port
  heritage); not needed with Steam Input

## Notes

- `ResolutionTool\Resolutions.txt` lists the resolutions the tool supports —
  1920x1080 included, so pointing the ini at the native resolution is a
  supported target, not a hack.
- `DefUser.ini` binds worth knowing: `Escape=ShowMenu`, movement on arrows,
  `LeftMouse=Fire`, `Enter=Use | BypassCutscene | EndCreaturePossess`.
