# Harry Potter PC Preservation — Guides & Configs

Compatibility-engineering documentation for the complete Harry Potter PC series
(2001–2011), verified playable on modern Windows (ROG Ally X handheld, 1920x1080
@ 120 Hz, Windows 11 26H2). The installers themselves live in the
[Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack)
on Archive.org, together with this same documentation set.

## Contents

- `preservation-guides/` — per-game guides (source, problems-and-fixes table,
  final configuration, notes) plus the series index; includes guides for
  Disney's Hercules (1997) and Tarzan (1999) and the Steam Input layouts
  (screenshots in `layouts/`, direct-import `.vdf` files in `steam-layouts/`).
- `configs/` — ready-to-use text configuration presets for HP1–HP6, with the
  exact destination of every file on a fresh install (see `configs/README.md`).
- `CHECKSUMS.txt` — SHA-256 of the eight repack installers, using their
  original distribution filenames.

## The three engine generations

| Games | Engine | Approach |
|---|---|---|
| HP1–HP3 (2001–2004) | Unreal Engine 1 (KnowWonder) | configuration-file fixes + Steam Input |
| HP4–HP5 (2005–2007) | early RenderWare (EA UK) | wrappers (dgVoodoo2, dxwrapper, Fix Enhancers) + keyboard/controller database |
| HP6–HP7P2 (2009–2011) | late RenderWare | native XInput, Wwise audio (`.pck` banks), purpose-built resolution mods |

## Credits

- **dgVoodoo2** — Dege
- **dxwrapper** — Elisha Riedlinger
- **Resolution fixes** — Fix Enhancers community
- **Per-game research** — PCGamingWiki community

All rights to the games remain with their respective holders; this repository
documents compatibility engineering for copies their owners already have.
