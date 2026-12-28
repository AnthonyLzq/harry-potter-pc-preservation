# Harry Potter and the Goblet of Fire (PC, 2005) — working configuration

**Engine:** RenderWare (EA UK), DirectX 9 native · **Tested on:** ROG Ally X,
Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes**

This is the first game of the series that is **not** Unreal Engine 1: flat install
layout, EA `.big` data archives, no `.ini` files, settings in the registry and in
`%LOCALAPPDATA%\Electronic Arts\Harry Potter and the Goblet of Fire\`, native
controller support with a per-device database, and two modern-Windows hazards
that both need wrappers.

## Source used

**Verified primary source:** [`04_Harry-Potter-and-the-Goblet-of-Fire_Win_EN_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/04_Harry-Potter-and-the-Goblet-of-Fire_Win_EN_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `270588bd138f60da989d87515857944603c82c007cf50c618a6d2d42ef525d28` verified against the original distribution.

MyAbandonware, MagiPack repack (`/download/mjeo-...`, "with fix for 16:9
displays"), ZIP `Harry-Potter-and-the-Goblet-of-Fire_Win_EN-Repack.zip`,
1,023,164,865 bytes. The repack's `gof_f.exe` is already patched (widescreen fix).

## Install

**Install interactively.** The Inno wizard shows a screen-resolution page whose
default is "Game default (640x480, 800x600, 1024x768)" — choose **1920x1080**
explicitly. A silent install takes the wrong default and inherits 4:3 problems.
The installed size is ~1.9 GB: `gof_f.exe`, `GofControls.exe`, `GofInput.dll`,
`data/movies/music/speech.big`.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Loading a level hangs the process in an **unkillable** state: window destroyed, memory flat, `taskkill /F` fails, only a hard power-off clears it | The game's exclusive fullscreen **display mode-set during the level load** deadlocks in the graphics driver on modern hardware | Run the game through **dgVoodoo2** (`MS/x86/D3D9.dll` next to the exe + `dgVoodoo.conf` with `FullscreenAttributes=fake`, `ScalingMode=stretched_ar`). Borderless output removes the exclusive mode-set entirely |
| The game exits silently the moment a level starts (menus work fine; no crash event in the Application log) | **Windows 11 24H2+ breaks DirectSound for RenderWare games** (PCGamingWiki warning) | Place **dxwrapper renamed to `dsound.dll`** next to the exe with `EnableDsoundWrapper=1` in its ini. DirectSound is routed to modern audio and the level starts |
| Native controller support not detected with Steam Input on | Steam Input's virtual controller is **not a DirectInput/HID device**, and HP4 matches pads by VID/PID in `HKCU\Software\EA Games\Harry Potter and the Goblet of Fire\Controllers` | Gameplay must be driven by **keyboard translation** through the Steam Input layout (below) |
| Writing controller entries into the registry by hand crashes the game at input init (`0xc0000005` in `gof_f.exe`) | The game parses `Controllers` entries at startup; malformed hand-written entries kill it | Only `GofControls.exe` (bundled) writes valid entries — its **Save & Exit** registered the real ROG Ally pad (`1B4C0B05`). Do not hand-write entries |
| In-game key bindings unknown | No `.ini`, nothing remappable | The official manual (archive.org OCR text, `harry-potters-manuals-pc` collection): move = **Arrow Keys**, jinx = **X**, Accio = **Z**, charm = **hold C** (also Triwizard accelerate), Magicus Extremos = **S**, menus = arrows + SPACEBAR, cancel = BACKSPACE |
| Ugly generic icon in Steam | Steam extracts a default icon | Properties → Shortcut → Choose Icon → the bundled `Icon.ico` |

## Final working configuration

```
Game folder:
  d3d9.dll   (dgVoodoo2 2.87.6, MS/x86)   ← video, borderless
  D3D8.dll, DDraw.dll                     ← spare wrappers, harmless
  dgVoodoo.conf                           ← FullscreenAttributes=fake, ScalingMode=stretched_ar
  dsound.dll (dxwrapper 1.9.8700)         ← audio, EnableDsoundWrapper=1
  dxwrapper.ini / dsound.ini
```

## Community layout (shared)

> **External controller (PS3):** layouts are saved per controller, so select this one for the PS3 pad as well. Setup and button names: [Playing with a PS3 controller](https://www.anthonylzq.dev/preservation/external-controller-ps3/).

The complete layout is **shared with the Steam community**: in Steam, open the
game's **Controller Settings → Load new Layout → Community Layouts** and look for
**"Harry Potter and the Globet of Fire - Xbox Rog Ally X" by xdxdxd** (first in the
list). Non-Steam games have no Workshop page, so that client-side browser is the
place where the layout is discoverable; it is also listed on SteamInputDB
(steaminputdb.com) once indexed. The exported layout file is named
`harry potter and the globet of fire - xbox rog ally x_1.vdf`.

Steam Input layout ("HP4 Ally") — keyboard outputs only, the game is blind to
gamepad devices:

| Ally X control | Output | Action |
|---|---|---|
| A | Keyboard X | Cast Jinx |
| B | Keyboard S | Magicus Extremos |
| X | Keyboard C (hold) | Cast Charm / accelerate |
| Y | Keyboard Z | Cast Accio |
| Left stick + D-pad | Arrow Keys | Move / menus |
| Select (back square button) | Keyboard Space | Menu confirm (free in gameplay) |
| RB | Keyboard Backspace | Menu cancel (free in gameplay) |
| Menu button | Escape | Pause |
| Right stick | Joystick Mouse | Mouse-driven menus |

LB, RB and Select are mapped to "Zz" (unused) in the game's own pad database, so
they are free for menu keys without touching gameplay.

## Notes

- Controller database format: `[ppppvvvv-0000-0000-0000-504944564944]` = friendly
  name, `{same GUID}` = button layout string (`Cr Ci Sq Tr Zz Zz Zz St !3 !4`).
  Buttons 1-4 are the face buttons, 8 is Start.
- The PCGamingWiki-endorsed fix for this game is by the **Fix Enhancers** team;
  this guide's video/audio approach matches their published result.
- Steam Controller Configs are auto-saved per device under
  `Steam\steamapps\common\Steam Controller Configs\<accountid>\config\<shortcut name>\`.
