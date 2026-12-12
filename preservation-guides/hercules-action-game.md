# Disney's Hercules Action Game (PC, 1997) — working configuration

**Engine:** Custom Disney Interactive engine (DirectDraw + DirectSound era) ·
**Tested on:** ROG Ally X, Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable:
yes, with Steam Input (keyboard mapping)**

## Source used

Archive.org item `setup_disneys_hercules_action_game_1.0_28646` — the GOG
installer (`setup_disneys_hercules_action_game_1.0_(28646).exe`),
380,587,496 bytes, English, malware-checked. MyAbandonware blocks this title
entirely (the game is still sold in some regions), which is why the download
comes from Archive.org.

## Install

Inno Setup (GOG repack), fully silent:

```
setup_disneys_hercules_action_game_1.0_(28646).exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /CLOSEAPPLICATIONS /DIR="C:\Users\steva\Games\DisneysHercules"
```

Result: 208 files, ~400 MB. Key files: `hercules.exe` (282 KB),
`HERCULES.FS` (46,924,407 bytes — the packed game data), `ddraw.dll` and
`winmm.dll` (the game's own wrappers), registry
`HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\1117508714_is1`.

Note: `setup.tmp` crashes with `0xc000041d` / `0xc0000005` **after** a
successful install, when the installer tries to notify GOG Galaxy
(`GALAXYClientService` runs on this machine). Cosmetic — the install is
complete and the registry keys are written; ignore the crash dialog.

## Launch

Direct Steam shortcut: target `C:\Users\steva\Games\DisneysHercules\hercules.exe`
(no launcher chain — a `bat → ps1 → exe` chain breaks Steam's process tracking
and Steam Input never hooks the game; see the CD Library section in
`ally-x-game-install-playbook.md` §10).

No CD needed: the GOG build is DRM-free and starts directly. No audio CD
required (the game's music is not redbook).

## Video

The game ships its own `ddraw.dll` / `winmm.dll` wrappers and reaches the main
menu on modern Windows without extra fixes. Resolution: native 1920x1080.

## Controller

The game reads DirectInput; the ROG Ally X controller is XInput, so the raw
gamepad is invisible to the game. Enable **Steam Input** on the shortcut
(Properties → Controller → Enable Steam Input) and map buttons to keyboard
keys in the layout editor. The game's own key bindings are visible/editable
from the in-game options menu.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Crash dialog after installing (`setup.tmp`, 0xc000041d) | Installer notifies GOG Galaxy after completion | Ignore — cosmetic, install is complete |
| Gamepad does nothing in menus | XInput controller vs DirectInput game reading keyboard only | Steam Input with a keyboard layout |
| Launching via SSH opens an invisible window in session 0 | Session 0 has no interactive desktop | Launch from Steam (session 1) or a scheduled task with `/IT` |
