# Per-game configuration presets (HP1–HP6)

Layer 1 of the three-layer preservation stack: the exact text configuration
files extracted from the verified ROG Ally X installation. Text-only, so they
version cleanly in this repository. Binaries (wrappers, installers) belong to
the release / Archive.org layers — see `preservation-guides/` for the full
per-game documentation and `Games\CHECKSUMS.txt` on the Ally for installer
SHA-256 hashes.

## Where each file goes on a fresh install

| Game | Files here | Destination |
|---|---|---|
| HP1 — Sorcerer's Stone (2001) | `hp1/HP.ini`, `hp1/User.ini` | `%USERPROFILE%\Documents\Harry Potter\` |
| HP2 — Chamber of Secrets (2002) | `hp2/Game.ini`, `hp2/User.ini` | `%USERPROFILE%\Documents\Harry Potter II\` |
| HP3 — Prisoner of Azkaban (2004) | `hp3/hppoa.ini` | `%USERPROFILE%\Documents\Harry Potter and the Prisoner of Azkaban\` |
| HP4 — Goblet of Fire (2005) | `hp4/dgVoodoo.conf`, `hp4/dxwrapper.ini`, `hp4/dsound.ini` | Game root (`Games\HarryPotter4\`) |
| HP4 — controller database | `hp4/hp4-controllers.reg` | Import once: `reg import hp4-controllers.reg` (populates `HKCU\Software\EA Games\Harry Potter and the Goblet of Fire\Controllers`) |
| HP5 — Order of the Phoenix (2007) | `hp5/d3d9.ini` | Game root, next to the hpootpfix `d3d9.dll` |
| HP6 — Half-Blood Prince (2009) | `hp6/harry.mod.ini` | `pc\` subfolder (`Games\HarryPotter6\pc\`) |

## Notes

- `hp4/dsound.ini` and `hp4/dxwrapper.ini` are byte-identical in the verified
  install; dxwrapper maintains both next to the game executable, so ship both.
- HP1/HP2/HP3 inis contain machine-specific `SavePath`/`Paths` lines (published
  here with the local username replaced by `<username>`). The engine rewrites
  those on first run — the engine sections are what matter.
- HP5–HP7P2 need no additional repo configs: HP5/HP6 use their documented
  resolution mods (hpootpfix / ASI), and HP7P1/HP7P2 run native XInput with
  Wwise audio (`.pck` banks) — no dsound wrapper.
- The wrapper binaries themselves (dgVoodoo2, dxwrapper, hpootpfix, the HP6 ASI
  mod) are NOT in this folder: they are versioned third-party binaries for the
  GitHub Releases / Archive.org layers, with credits in the guides.
- Source of truth: the live install on the ROG Ally X
  (`C:\Users\<username>\Games\HarryPotter*` plus the per-game `Documents`
  paths listed above).
