# Harry Potter and the Half-Blood Prince (PC, 2009) — working configuration

**Engine:** RenderWare (EA Bright Light), DirectX 9 native · **Tested on:** ROG Ally X,
Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes, native controller with
in-game gamepad mode, no Steam Input**

Same family as Order of the Phoenix: EA Bright Light's RenderWare stack, no
`.ini` files, and the game lives in a **`pc\` subfolder** (the executable is
`pc\hp6.exe` — wrappers go next to it, not in the root). Native controller with
an in-game configuration that switches the game into gamepad mode, so no external
input translation is needed.

## Source used

**Verified primary source:** [`06_Harry-Potter-and-the-Half-Blood-Prince_Win_EN-RU_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/06_Harry-Potter-and-the-Half-Blood-Prince_Win_EN-RU_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `e2e9e3ed7837374cf4bddedcfbc55fca20bd81346abe75af381d1d61e8d25c81` verified against the original distribution.

MyAbandonware, R.G. Catalyst repack (`/download/mjdw-...`, English & Russian), ZIP
`Harry-Potter-and-the-Half-Blood-Prince_Win_EN-RU_Repack.zip`, 1,478,106,265
bytes. Installed size ~3.1 GB: `pc\hp6.exe`, `pc\music.big`, `pc\game.str`,
`chapters/events/game/heads/maps/missions/movies` folders, `hbp_icon.ico`.

## Install

Inno Setup 5.5.0 — **Russian wizard** (R.G. Catalyst repack): same flow as Order
of the Phoenix. A silent install stalls on an invisible dialog when launched
from a non-interactive session — **install interactively**. When choosing the
directory, the wizard prefills whatever `/DIR=` you pass; the installed
executable ends up at `pc\hp6.exe`.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Menu content renders as a solid black rectangle (the Pensieve menu screen: the scene behind draws fine, the panel with the menu options is an opaque black box) | The game's menu render target at unsupported/legacy resolutions on modern hardware — the shipped video settings lack high resolutions | The **"Resolution fix"** extra from the download page (an ASI mod): copy `dinput8.dll` (ASI loader) + `harry.mod.asi` + `harry.mod.ini` **next to `hp6.exe`** (in `pc\`), and set the target resolution in `harry.mod.ini` |
| No sound / silent death at level start on Windows 11 24H2+ | Same RenderWare + DirectSound breakage as Goblet of Fire / Order of the Phoenix | **dxwrapper renamed to `dsound.dll`** in the **`pc\` folder** (next to the exe) with `EnableDsoundWrapper=1` |
| Wrapper placement confusion | Two folder levels: the game root vs `pc\` | The ASI loader, the mod plugin, and the audio wrapper all go in **`pc\`**, next to `hp6.exe` |

## The resolution fix (ASI mod)

Download the **"Resolution fix (use if you can't select high resolutions)"**
extra from the game's download page (linked from PCGamingWiki's Half-Blood
Prince page). It contains:

```
dinput8.dll     — ASI plugin loader
harry.mod.asi   — the resolution mod
harry.mod.ini   — settings
```

`harry.mod.ini` defaults to 1440x900; set the panel's native resolution:

```ini
[MAIN]
resX = 1920;
resY = 1080;
```

The mod is documented on PCGamingWiki's Half-Blood Prince page. After the fix,
the Pensieve menu renders with readable options and the game runs at the panel's
native resolution.

## Final working configuration

```
pc/:
  dinput8.dll    — ASI loader
  harry.mod.asi  — resolution mod
  harry.mod.ini  — resX/resY (1920x1080)
  dsound.dll     — dxwrapper, EnableDsoundWrapper=1 (Windows 26H2 audio)
  dsound.ini / dxwrapper.ini
  hp6.exe        — the game
  hbp_icon.ico   — shortcut icon (game root)
```

**Controller: fully native.** The game ships XInput support with an in-game
input configuration that switches the game into gamepad mode — enable it from
the game's options. No Steam Input, no translation, no external layout.

## Notes

- Windows 11 26H2 RenderWare DirectSound breakage applies to this game too; the
  `dsound.dll` fix is identical to Goblet of Fire / Order of the Phoenix.
- Shortcut icon: `hbp_icon.ico` in the game root.
- The Repack's `data-N.catalyst` archives stay next to `Setup.exe` in the
  staging folder and are not needed after installation.
