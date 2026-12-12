# Harry Potter and the Order of the Phoenix (PC, 2007) — working configuration

**Engine:** RenderWare (EA Bright Light), DirectX 9 native · **Tested on:** ROG Ally X,
Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes, native XInput, no Steam Input**

The best-configured game of the series on modern hardware **once two wrappers are
in place**: it ships native XInput (`xinput1_3.dll` included) with a complete
in-game input configuration screen, so no Steam Input translation is needed — and
the two RenderWare-era hazards from Goblet of Fire have a purpose-built fix.

## Source used

**Verified primary source:** [`05_Harry-Potter-and-the-Order-of-the-Phoenix_Win_EN-RU_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/05_Harry-Potter-and-the-Order-of-the-Phoenix_Win_EN-RU_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `77679b3137f0863ae8008f816e2801f88f164a7db87d0363cb181e8a1759e2bb` verified against the original distribution.

MyAbandonware, R.G. Catalyst repack (`/download/mjdg-...`, English & Russian), ZIP
`Harry-Potter-and-the-Order-of-the-Phoenix_Win_EN-RU_Repack.zip`, 1,868,583,714
bytes. No MagiPack repack exists for this game.

## Install

Inno Setup 5.5.0 (the repack is from a Russian group — the wizard opens in
Russian; same button geometry as any Inno installer, and the language page offers
English where present). Installed size ~4.5 GB: `hp.exe`, `music.big`,
`game.str`, `chapters/events/game/heads/maps/movies` folders. The game ships its
own icon (`ootp_icon.ico`) — use it for the shortcut in Steam.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Menu panels render as a washed-out white blanket with ghost text; gameplay renders far too dark | Generic D3D9 translation (tested with dgVoodoo2) mis-handles this game's alpha-blended UI and gamma | Use the **purpose-built HP5 fix** by Fix Enhancers (below) instead of a generic wrapper — both symptoms disappear |
| The game would die or hang through exclusive mode-set / missing widescreen support | The game's video settings lack 1920x1080 | The fix's wrapper forces the output resolution; also available as a standalone "Resolution fix (forces 1920x1080)" extra on the download page |
| No sound / silent death at level start on Windows 11 24H2+ | Same RenderWare + DirectSound breakage as Goblet of Fire | **dxwrapper renamed to `dsound.dll`** with `EnableDsoundWrapper=1` — keep it alongside the fix |
| Two D3D9 wrappers in one folder | dgVoodoo's `D3D9.dll` and the fix's `d3d9.dll` collide | Remove dgVoodoo's DLLs when installing the HP5 fix — the fix replaces it entirely |

## The HP5 fix (Fix Enhancers)

Get `hpootpfix120fps.zip` (120 Hz display) or `hpootpfix60fps.zip` (60 Hz) from
the PCGamingWiki community files — "Harry Potter and the Order of the Phoenix
Fix" (file 3738; source mirrored on GitHub under `cualquiercosa327/hp-order-of-
the-phoenix-fix`). Extract **`d3d9.dll`, `d3d9.ini`, `fps.dll`** next to `hp.exe`.

`d3d9.ini` defaults already target 1920x1080 at 16:9 (`width=1920`,
`height=1080`, `fullscreenaspectratio=0`). The wrapper needs the game's internal
resolution at **640x480**: launch once, open the in-game video settings, set
640x480, quit and relaunch — the wrapper scales the output to 1080p. FOV can be
widened in-game with the keyboard `9` hotkey (toggles original/extended).

## Final working configuration

```
Game folder:
  d3d9.dll  (hpootpfix 120fps)            ← video wrapper, forces 1920x1080
  d3d9.ini                                ← resolution/aspect/FOV
  fps.dll                                 ← 120 fps limiter
  dsound.dll (dxwrapper)                  ← audio, EnableDsoundWrapper=1
  dxwrapper.ini / dsound.ini
  xinput1_3.dll                           ← shipped with the game: native XInput
```

**Controller: fully native.** The pad works directly through XInput with the
game's own in-game input configuration screen — no Steam Input, no translation,
no external layout. Configure the actions from the game's options.

## Notes

- Windows 11 26H2 breaks RenderWare DirectSound for this engine generation too;
  the `dsound.dll` placement is the same fix as Goblet of Fire.
- The PCGamingWiki community entry for this fix: file 3738, "Harry Potter and the
  Order of the Phoenix Fix" by Fix Enhancers (Chip, JokerAlex21, Blankname),
  based on Elisha Riedlinger's dxwrapper.
- In a Steam shortcut, point the icon at the bundled `ootp_icon.ico`.
