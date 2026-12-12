# Harry Potter and the Deathly Hallows Part 2 (PC, 2011) — working configuration

**Engine:** RenderWare-era (EA Bright Light), DirectX 9 · **Tested on:** ROG Ally X,
Windows 11 26H2, 1920x1080 @ 120 Hz · **Playable: yes, native controller, no Steam Input**

The last game of the series. Same Bright Light stack as Part 1, and the repack
of this one uses an **external crack** (`rld.dll` + `rld-hp8k.exe`, Reloaded
group) instead of an internal NoDVD — which is why antivirus engines flag it by
name. Wwise audio (`.pck` banks, English and Russian included), native XInput
with in-game controller configuration.

## Source used

**Verified primary source:** [`08_Harry-Potter-and-the-Deathly-Hallows-Part-2_Win_EN-RU_Repack.zip`](https://archive.org/download/harry-potter-pc-preservation-pack/08_Harry-Potter-and-the-Deathly-Hallows-Part-2_Win_EN-RU_Repack.zip) in the [Harry Potter PC Preservation Pack](https://archive.org/details/harry-potter-pc-preservation-pack), SHA-256 `3494b367230af4c71552e07c7d9cc051f785cd8615b0f345d120f4b9e939b85a` verified against the original distribution.

MyAbandonware, R.G. Catalyst repack (`/download/mjed-...`, English & Russian), ZIP
`Harry-Potter-and-the-Deathly-Hallows-Part-2_Win_EN-RU_Repack.zip`,
4,616,221,768 bytes. Installed size ~6.4 GB: `pc\hp8.exe` (the game lives in the
`pc\` subfolder), `Support\`, `uninstall\`.

## Install

Inno Setup, Russian wizard (R.G. Catalyst) — install interactively. Two
Defender detections fire during/after the install:

- `pc\hp8.exe` + `pc\rld.dll` — quarantined by Defender real-time
- The staging `Setup.exe` — quarantined too

**Exclude the game folder and the staging folder from Defender BEFORE running
the installer**, then re-run the wizard: the files survive and the game runs.
(An exclusion does not bypass Smart App Control — SAC must be off; it is
one-way and its removal requires a Windows reinstall, so decide with care.)

## The crack files, analyzed (VirusTotal)

- `rld.dll` (343 KB): **39/69**, threat label `trojan.crack/unwantedx`,
  categories trojan/hacktool/dropper, family `crack`. The majority of engines
  label it **HackTool/Crack/PUP**; Microsoft: `HackTool:Win32/crack`. It is
  VMProtect-packed (`Packed.Vmpbad`), which is what pulls all the generic-ML
  "Malicious" verdicts.
- `rld-hp8k.exe` (8 KB): **4/61**, and VirusTotal's code analysis describes it
  completely: a **keygen** that auto-fills the installer's serial fields, with
  *"no destructive payload"*. The scary `Backdoor.Win32.Bifrose` label comes
  from one weak engine (ViRobot) and contradicts VT's own code analysis.
- Net: the profile is a **repacccrack + keygen**, not an info-stealer. The
  VMProtect packing makes it opaque — deeper auditing is not possible beyond
  this; the trust rests on the repacker's track record.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Defender quarantines `hp8.exe`, `rld.dll` and the installer | The external Reloaded crack is signature-detected | Defender folder exclusions (game + staging) before installing; SAC must be off |
| Black letterbox bars, game not filling the panel | The game renders at its internal default resolution | In-game video options → set 1920x1080. If bars persist, the Fix Enhancers DH1-style fix (file 3748 is DH1; check their DH2 entry) goes next to `hp8.exe` |
| No sound | This game uses **Wwise** audio (`.pck` banks, English+Russian included) — the DirectSound wrapper is irrelevant here; do **not** place `dsound.dll` in `pc\` | Wwise plays natively on modern Windows; keep the folder clean of wrappers |

## Final working configuration

```
pc/:
  hp8.exe              — the game (native XInput)
  rld.dll              — crack (needed to launch; excluded from Defender)
  rld-hp8k.exe         — installer keygen (not needed after install)
  Deathly_Hallows.pck / DH1_English.pck / DH1_Russian.pck / DH1_Streamed.pck
                       — Wwise audio banks (English audio included)
  (no dsound.dll — this game's audio is Wwise, not DirectSound)
```

**Controller: native XInput** with the in-game configuration — no Steam Input.

## Notes

- `Support\EAregister.exe` and `..._code.exe` are the repack's registration
  helpers; they are not needed to play.
- Shortcut icon: Steam extracts it from `hp8.exe` automatically.
