# Harry Potter and the Deathly Hallows Part 1 (PC, 2010) — working configuration

**Engine:** RenderWare-era (EA Bright Light), DirectX 9 · **Tested on:** ROG Ally X,
Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes, native XInput, no Steam Input**

## Source used

**Verified primary source:** [`07_Harry-Potter-and-the-Deathly-Hallows-Part-1_Win_EN-RU_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/07_Harry-Potter-and-the-Deathly-Hallows-Part-1_Win_EN-RU_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `047846c88947c3d750460337bff0e1312396f18477f81fb74be5c9e6e7401f27` verified against the original distribution.

MyAbandonware, R.G. Catalyst repack (`/download/mjeb-...`, English & Russian), ZIP
`Harry-Potter-and-the-Deathly-Hallows-Part-1_Win_EN-RU_Repack.zip`,
3,151,697,311 bytes. Installed size ~5 GB: `pc\hp7.exe` (the game lives in the
`pc\` subfolder, like Half-Blood Prince).

## Install

Inno Setup, Russian wizard (R.G. Catalyst) — **install interactively**. A
"failed to start precomp.exe" dialog appears and aborts the install: it was a
Defender real-time interception of the installer's helper extracted to
`%TEMP%` — **exclude `%TEMP%` (and the game folders) from Defender** before
re-running the wizard. No 640x480 pre-step is required for this game's fix.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Large downloads (2.9-4.3 GB) stall at ~55-67% and curl dies | **Windows S0 Idle with "network disconnected"** pauses networking when the machine is left alone (display idle + modern standby) | Set `CONNECTIVITYINSTANDBY=1`, `VIDEOIDLE=0` and `standby=0` during big downloads; use **segmented parallel downloads** (6 × `curl -r start-end`) — ~2.9x faster and each part is byte-verifiable; concatenate and verify the total |
| No sound in-game (menus and gameplay) | The DirectSound wrapper (`dsound.dll`) intercepts this game's audio path and silences it — Deathly Hallows Part 1 uses **Wwise** (`.pck` soundbanks), not DirectSound | **Remove the `dsound.dll` wrapper** — the game's audio works natively (English banks included: `DH1_English.pck`). dsound is only needed for HP4-era DirectSound titles |
| Small window in the corner after applying a video wrapper | The game renders internally at its low default resolution while the wrapper presents a small window | Set the resolution from the **in-game video options** to the panel's native (1920x1080) |
| Defender/Smart App Control block the installer and the game | The repack's crack files carry generic crack detections | This game's crack is **internal to the installer** (no external `rld.dll`); with Smart App Control off and a Defender folder exclusion, everything runs. VirusTotal profile of the installer: 8/64, generic `Vigorf`/`Malgent` families, no stealer families, major engines clean |

## Final working configuration

```
pc/:
  hp7.exe          — the game (native XInput)
  DH1_English.pck  — English audio (Wwise)   ← in the repack
  DH1_Russian.pck  — Russian audio
  DH1_Streamed.pck — music/streamed audio
  Deathly_Hallows.pck — SFX
  (no dsound.dll — the wrapper silences this game)
```

**Controller: native XInput** with the in-game input configuration — no Steam
Input, no translation.

## Notes

- The fix for this game exists on PCGamingWiki community files ("Harry Potter
  and the Deathly Hallows Part 1 Fix", file 3748, Fix Enhancers: aspect/FPS/FOV
  via `d3d9.ini`) — we tested without it and the game ran fine at native
  resolution once the in-game video was set; install it only if the bars/aspect
  bother you (it goes next to `hp7.exe`).
- HP7P1 does **not** need the 640x480 step its HP5 sibling requires.
