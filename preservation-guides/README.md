# Preservation Guides — Harry Potter PC series on a modern Windows handheld

Working configurations, problems and solutions for running the six-era PC Harry Potter
games on a modern machine (tested on a ROG Ally X, Windows 11 26H2, 1920x1080 @ 120 Hz).

These guides are written to be shared back to the community: comment sections on
abandonware download pages, PCGamingWiki game pages, and forums. Each guide is
self-contained: source used, every problem found with its cause and fix, and the
final working stack.

## Index

| Game | Engine | Year | Guide |
|---|---|---|---|
| Harry Potter and the Sorcerer's Stone | Unreal Engine 1 (KnowWonder) | 2001 | [hp1-sorcerers-stone.md](hp1-sorcerers-stone.md) |
| Harry Potter and the Chamber of Secrets | Unreal Engine 1 (KnowWonder) | 2002 | [hp2-chamber-of-secrets.md](hp2-chamber-of-secrets.md) |
| Harry Potter and the Prisoner of Azkaban | Unreal Engine 1 (KnowWonder) | 2004 | [hp3-prisoner-of-azkaban.md](hp3-prisoner-of-azkaban.md) |
| Harry Potter and the Goblet of Fire | RenderWare (EA UK) | 2005 | [hp4-goblet-of-fire.md](hp4-goblet-of-fire.md) |
| Harry Potter and the Order of the Phoenix | RenderWare (EA Bright Light) | 2007 | [hp5-order-of-the-phoenix.md](hp5-order-of-the-phoenix.md) |
| Harry Potter and the Half-Blood Prince | RenderWare (EA Bright Light) | 2009 | [hp6-half-blood-prince.md](hp6-half-blood-prince.md) |
| Harry Potter and the Deathly Hallows Part 1 | RenderWare (EA Bright Light) | 2010 | [hp7-deathly-hallows-part-1.md](hp7-deathly-hallows-part-1.md) |
| Harry Potter and the Deathly Hallows Part 2 | RenderWare (EA Bright Light) | 2011 | [hp7p2-deathly-hallows-part-2.md](hp7p2-deathly-hallows-part-2.md) |

## The three generations, in one paragraph

The first three games are Unreal Engine 1 titles by KnowWonder: they are
keyboard+mouse only, their worst problems are misconfigured render devices and
viewport resolution keys inside `Default.ini`, and everything is fixable with a
text editor. From Goblet of Fire (2005) the series moves to RenderWare on EA UK's
stack: no configuration files, registry-based settings, native controller support,
and two modern-Windows hazards that need wrappers (a DirectSound wrapper on
Windows 11 24H2+ and a D3D9 wrapper to avoid exclusive mode-set hangs). Order of
the Phoenix (2007) additionally ships XInput and a full in-game input
configuration, so no external input translation is needed at all — and
Half-Blood Prince (2009) follows the same pattern: native controller mode
switchable in-game, plus an ASI-based resolution fix for its menu rendering.

The Deathly Hallows games (2010-2011) close the series: Wwise audio (`.pck`
banks — the DirectSound wrapper is not needed and actually silences them),
native XInput throughout, and — in Part 2's repack — an external VMProtect-packed
crack that antivirus engines flag by name (folder exclusions required; the
VirusTotal profile is crack/keygen, not stealer).

## Credits

- **HPEngine** by Artem Nikonov — open-source engine reimplementation for Harry Potter 1 (and 2):
  the recommended path for HP1.
- **dgVoodoo 2** by Dege — D3D9 borderless output that avoids exclusive
  mode-set hangs (HP4).
- **dxwrapper** by Elisha Riedlinger — used as `dsound.dll` to restore DirectSound
  functionality on Windows 11 24H2+ for RenderWare games (HP4, HP5).
- **Fix Enhancers** (Chip, JokerAlex21, Blankname) — the HP5 `hpootpfix`
  resolution/aspect/FOV wrapper, based on Riedlinger's wrapper.
- **PCGamingWiki** — the community wiki where several of these fixes are documented.
