# Disney's Tarzan Action Game (PC, 1999) — working configuration with CD audio

**Engine:** Eurocom custom engine (Glide/Direct3D 6/Software renderers,
MCI redbook CD audio, old DirectSound cinematics) · **Tested on:** ROG Ally X,
Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes, fullscreen Glide via
dgVoodoo, with full redbook CD-DA music, Steam Input keyboard layout**

## Source used

Two artifacts, both from MyAbandonware
(`myabandonware.com/game/disney-s-tarzan-49p`):

1. **Full CD image** (required — this is what provides the music):
   `lxu6` "ISO Version" (`/download/lxu6-disney-s-tarzan`), ZIP
   692,709,200 bytes → `Tarzan_Action_Game_ISO\TARZANAG.bin` (777,500,640
   bytes, raw 2352-byte sectors) + `TARZANAG.cue` (21 tracks: track 1 data
   MODE1/2352, tracks 2–21 AUDIO). Resolve the download URL fresh (the CDN
   tokens expire); it needs the session-cookie + referer pattern.
2. **Fix for cinematic sound** `p73f`
   (`/download/p73f-disney-s-tarzan`), ZIP 166,687 bytes → old
   `dsound.dll` (367,616 bytes) to be copied into the game folder.

The LGU repack (`mo8m`, 332 MB) contains a convenient pre-installed copy of
the game plus a **data-only** `CD.iso` (306 MB, no audio tracks) — useful as
a file source, but its ISO cannot provide redbook music.

## Why each piece is needed

| Piece | Why |
|---|---|
| BIN/CUE + Daemon Tools | The game plays music from **CD-DA (redbook)** through MCI (`mcicda.dll`). A data-only ISO exposes a 1-track TOC → no music. Windows' built-in ISO mount rejects raw `.bin` and cannot expose audio tracks. WinCDEmu exposes a 1-track TOC even for CUE/BIN. **Daemon Tools Lite** is the one tested tool whose virtual drive exposes the full 21-track TOC and emulates redbook playback through software audio. |
| Old `dsound.dll` | The cutscene/cinematic sound path uses an old DirectSound behavior; on modern Windows it breaks (crackling per PCGamingWiki; here it was part of the startup stall). The static import `dsound.dll` resolves to the game folder first, so dropping the old DLL there replaces the system one for this game only. |
| dgVoodoo (Glide wrappers) | The game renders through **Glide** (the repack ships `Glide.dll`/`Glide2x.dll`/`Glide3x.dll` + `dgVoodoo.conf`, no `ddraw.dll` wrapper — the intended renderer is Glide). With dgVoodoo acting as a virtual 3dfx card the game boots into Glide fullscreen; the main menu confirms "GLIDE 3D CARD" bottom-right. |

## Install layout

```
C:\Games\Tarzan\
  tarzan.exe            (1,171,456 bytes, 32-bit)
  tarzan.fsd            (50,587,408 — packed game data)
  tarzan.cfg            (binary config; game writes it at boot and on clean exit)
  dsound.dll            (the old-DirectSound fix, 367,616 bytes)
  Glide.dll, Glide2x.dll, Glide3x.dll, dgVoodoo.conf, dgVoodooCpl.exe
  ISO\
    TARZANAG.bin        (the full CD image, 777,500,640 bytes)
    TARZANAG.cue        (cue sheet, 894 bytes)
  CDLAUNCH.bat/.ps1     (fallback launcher — see below)
  MontarCD.bat/.ps1     (CD mount helper)
  MontarCD helpers: desktop/Steam shortcut "Tarzan - Montar CD"
```

## CD mounting (Daemon Tools Lite)

Daemon Tools Lite 12.61 (installer `DTLite1261-2473.exe`, **46,113,352 bytes**
— a truncated download fails silently with `ERROR_BAD_EXE_FORMAT`; verify the
size). The CLI is `C:\Program Files\DAEMON Tools Lite\DTCommandLine.exe`:

```
DTCommandLine.exe --set_count --type dt --number 1
DTCommandLine.exe --get_letter --type dt --number 0     → prints "Letter: D"
DTCommandLine.exe --mount_to --letter D --path "C:\Games\Tarzan\ISO\TARZANAG.cue"
DTCommandLine.exe --unmount --letter D
```

Verify the audio TOC from any 32-bit context:

```
open D: type cdaudio  → err=0
status cdaudio number of tracks  → 21
```

The mount is persistent across game sessions; only a reboot loses it. Re-run
the "Tarzan - Montar CD" Steam shortcut (or the bat) to remount.

## Launch

Direct Steam shortcut: target `C:\Games\Tarzan\tarzan.exe`, start dir
`C:\Games\Tarzan\`. **Do not** use a `bat → ps1 → exe` chain: Steam's process
tracking and the Steam Input hook do not reach the game through the chain
(the game won't show as running and the controller stays dead).

Before launching, the CD must be mounted (it normally stays mounted).

## The RECOVERY MODE screen (not a crash)

If the previous run did not exit cleanly (process killed, Alt+F4, power loss),
the game boots into a **RECOVERY MODE** menu:

```
RECOVERY MODE
THE LAST TIME TARZAN RAN ON THIS COMPUTER, IT WAS TERMINATED ABRUPTLY.
IT COULD HAVE BEEN CAUSED BY THE GAME'S GRAPHICS MODE.
  IGNORE THE PROBLEM        ← pick this (or)
  SELECT A NEW START MODE
  PLAY THE GAME IN A WINDOW
```

This is **by design**, not a bug: the game writes a state flag into
`tarzan.cfg` at boot and only clears it on a clean exit via the main menu's
EXIT GAME. Restoring a "clean" cfg does not help — the game rewrites the flag
at boot. Navigate with arrows + Enter and pick IGNORE THE PROBLEM; the game
starts with the last saved mode. Exiting cleanly once clears the flag for
good.

## Video modes

The game supports four renderers, switchable at runtime:
**F5** = Glide (via dgVoodoo), **F6** = Direct3D 6, **F8/F9** = software
320x240/640x480, **F10** = software window. The renderer choice is stored in
`tarzan.cfg`. Switching renderer with F5/F6 **replays the intro sequence**.

Recommended: Glide fullscreen (dgVoodoo config from the repack:
`[Glide] Resolution=h:1280,v:720`, `FullScreenMode=true`,
`ScalingMode=stretched`). Frame rate is capped at 31 FPS on Windows 8+
(PCGamingWiki; reason unknown).

## Controller

The game reads DirectInput keyboard. The ROG Ally X controller is XInput →
**Steam Input** with a **keyboard layout** (Properties → Controller → Enable
Steam Input; the Steam Overlay must be OFF for this game or the game window
renders invisibly). Layout used:

| Ally button | Keyboard key |
|---|---|
| RT | Enter (confirm, recovery) |
| LT | Esc (skip cinematics) |
| D-pad / left stick | Arrow keys |
| View/Select | F2 (in-game options menu — shows the game's key bindings) |
| A / X | the game's jump/attack keys (visible in F2 → Keyboard) |

There is no physical keyboard on the handheld — every key the game needs is
mapped into the Steam Input layout.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Window opens invisible (process alive, no window, idle CPU) | (a) desktop resolution left at a mode the game can't present to (a leftover from a killed fullscreen switch), or (b) **Steam Overlay enabled** on a non-Steam shortcut launched from Steam | Restore 1920x1080 from an interactive session; **turn the Steam Overlay off** in Properties → General |
| "Hangs" at a black screen with idle CPU | It is the RECOVERY MODE menu waiting for input (see above) — or the intro movie stalled on the new DirectSound | Pass the recovery menu; apply the old `dsound.dll` |
| No music with a mounted ISO | Data-only ISO → 1-track TOC | Mount the full BIN/CUE with Daemon Tools Lite (21 tracks) |
| Game enumerates few DLLs / "no graphics loaded" | A 64-bit PowerShell enumerating a WoW64 process sees only the wow64 layer | Inspect with `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` |
| Keyboard/gamepad dead on the handheld | XInput controller vs DirectInput keyboard; no physical keyboard exists on a handheld | Steam Input keyboard layout (table above) |
| `steam://run/<appid>` fails (AppError_9) | The URL handler masks the appid to 24 bits (0xC977F556 → 7861590) and fails to license | Use the library Play button (it uses the full appid) — do not use steam://run to verify a shortcut |
| Scheduled tasks silently never run | The handheld is on battery; `schtasks` tasks default to `DisallowStartIfOnBatteries=true` | Register with `Register-ScheduledTask` + `-AllowStartIfOnBatteries -DontStopIfGoingOnBatteries` |

## Music tracks note

The original disc repeats tracks 8–14 as tracks 15–21 (identical PCM data,
constant 13:19:16 offset). That is a property of the retail disc, not of the
dump.
