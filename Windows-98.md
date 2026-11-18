<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-win98.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Windows 98 ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>DOS boxes with sound, and an SC-55 for Windows programs!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


The DOS pack plays the SC-55 when you boot to DOS. The **Windows 98 part** (`SC55W.EXE`, a tray program) does the same **inside Windows 98**:

- **DOS games in a DOS box** (window or full screen) get a Sound Blaster (1.5 / 2.0 / Pro / Pro 2 / 16), OPL3 FM at 388h and an MPU-401 at 330h. MIDI goes to the SC-55 (or MT-32 / SoundFont), FM to the DOSBox or Nuked OPL3 core, digital sound through your Windows sound driver.
- **Windows programs** (Media Player, sequencers, Windows games) get a MIDI device called **"NUKED SB-EMU"**, played by the same synth; its volume follows Windows.
- **Joysticks:** DOS boxes get a game port (201h, or anything 200h-20Fh) and the BIOS joystick call, fed by any pad Windows knows; *Set up...* adds a "NUKED SB-EMU Game Port" and "NUKED SB-EMU Joystick" for Windows games too. An unofficial **Xbox 360 pad driver** for Windows 98 is in the pack.
- **AWE32 (this edition only):** the EMU8000 at 620h in DOS boxes, a second Windows MIDI device **"AWE32 MIDI Synth"** and a bank manager for your own SF2 / SBK banks. See [[AWE32 and AWE64]].

It does **not** replace "Restart in MS-DOS mode" for games that need all of the memory or won't run in a DOS box: use the DOS pack there ([[Quick Start]]). SBEMU itself does not load in a DOS box while Windows runs; this program takes its place. Full manual: `README98.TXT` in the zip.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Install it!!

```text
  1. Install your sound card's Windows 98 driver first (D810: SigmaTel AC'97). Windows must play a .WAV.
  2. Install the DOS pack (SETUP, see Quick Start), then run SETUP98.BAT
     (or FILES\WIN98\SC55W.EXE /INSTALL).
  3. Setup window: pack folder C:\SC55 (Windows files go to C:\SC55\WIN98),
     Start with Windows (leave on), make "NUKED SB-EMU" the default MIDI device,
     turn off Windows' own SB emulation (SBEMUL), BLASTER= only if AUTOEXEC.BAT has none.
  4. Restart Windows. A keyboard icon appears next to the clock; the SC-55 is ready a few seconds later.
```

Nothing in CONFIG.SYS is changed; everything Setup changes is noted in `C:\SC55\WIN98\SC55W.INI` and put back by the uninstaller (Control Panel > Add/Remove Programs, or `SC55W.EXE /UNINSTALL`). Remove the Windows part **before** the DOS pack's `UNINSTAL.BAT`.

CPUs: Pentium II and newer. SSE2 CPUs (Pentium 4 / M, Athlon 64 ...) run the faster `SC55WM.EXE`, older ones `SC55W2.EXE`; `SC55W.EXE` picks.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The tray icon

Right-click the icon next to the clock:

| Item | What it does |
|---|---|
| **Status...** | what runs, problems, CPU load, counters (MIDI bytes, FM writes, SB interrupts). Double-click = the same |
| **Settings...** | the settings window (below) |
| **All notes off** | stops stuck notes |
| **MIDI to** <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*"> | where the MIDI music goes, switched **while a game plays** (since beta.130-w98.8): **Emulated synth** or any Windows MIDI output, e.g. a USB MIDI cable (M-Audio Uno) to a real SC-55. The new output first gets the song's state (reset, instruments, controllers, volume last, with the ~50 ms a real SC-55 needs after a reset): no stuck notes, no loud blast. Kept as `SC55W.INI MidiOut=` |
| **Exit** | stops it (DOS boxes lose their sound, the MIDI device stops) |

In a DOS game's setup pick the Sound Blaster type you set (**Sound Blaster Pro** by default, as in DOS; **Sound Blaster 16** with Type = SB16), **220, IRQ 5 or 7, DMA 1, 16-bit DMA 5 (SB16)** (as Status and the BLASTER line show) and **General MIDI / Sound Canvas / MPU-401 at 330** (or MT-32 / AdLib).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Command line

| Command | What it does |
|---|---|
| `C:\SC55\WIN98\SC55W.EXE` | start it (or show the status) |
| `SC55W.EXE /SETTINGS` | open the settings |
| `SC55W.EXE /EXIT` | stop it |
| `SC55W.EXE /MOUT:SYNTH` / `USB` / `USB2` / `NEXT` / `2` / `"device name"` <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*"> | the **MIDI to** switch, also while SC55W runs. `USB` = the first Windows MIDI output whose name says USB (or the first one); `NEXT` = the next in the menu. `SBOPTS.TXT /MUSB:1` makes USB the start choice when `MidiOut=` is not set |
| `SC55W.EXE /VER` <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*"> | shows the version of every Windows 98 file; `C:\SC55\WIN98\VERSIONS.TXT` lists them (SC55W*.EXE, SC55W.VXD, SC55MIDI.DRV and its WINDOWS\SYSTEM copy, NUKEDJOY.VXD). Since beta.130-w98.8; older files say "no version tag" |
| `SC55W.EXE /DBG:COM1[:level][:baud]` / `/DBG:0` / `/DBG:DUMP` <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*"> | serial debug link (as DOS `SC55 /DBG`, or Settings > Debug): `SC55W.VXD` writes COM1 itself, so the last lines reach `DBGLOG.PY` on a second PC even when Windows hangs; levels 1-3, `DUMP` sends the level-3 port capture; AWE32 edition: EMU8000 ports (`awe=` in the S line, captured at level 3), which DOS box has the chip, keys held / sample RAM, bank loads; costs nothing even when on since awe.10 |
| `SC55W.EXE /INSTALL` / `/UNINSTALL` | Setup / uninstall |
| `SC55W.EXE /AWE:620` | the AWE32 in DOS boxes (or Settings > AWE32), see [[AWE32 and AWE64]] |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Settings

Tabs **Sound and MIDI**, **Joystick**, **Pad keys**, **AWE32**, **Debug** (serial debug link, since beta.130-w98.9; `SC55W.INI [Debug] Link=`) (Ctrl+Tab = next). "Sound and MIDI" has the same options as DOS SETTINGS / SBSET and writes the same `SBOPTS.TXT` ([[Switch Reference]]); the line at the bottom shows exactly what is saved. Changes apply at once, DOS boxes too.

| Group | Options (SBEMU switch) |
|---|---|
| Sound Blaster | port 220/240 (`/A`), IRQ 5/7/9/10 (`/I`), DMA (`/D`, `/H`), type (`/T`), FM off / DOSBox / Nuked (`/OPL`, `/FMCORE`) |
| MIDI | MPU-401 330 / 300 / off (`/P`, `/VMPU`), synth SC-55 / SoundFont (`/VSF`) / MT-32 (`/VMT32`), ROM set (`/VSCSET`), **MIDI to** (as the tray menu) |
| SC-55 / MT-32 | gain (`/VSCGAIN`), note limit (`/VSCVOICES`), reverb + chorus (`/VSCFX`), automatic speed control (`/VSCAUTO`), **low-pass** (`/VSCLPF`, on by default as in DOS since beta.109: at 22050 Hz output high notes and cymbals don't whistle; no effect at 32000 Hz and up; cost too small to measure) |
| SoundFont | reverb, room, damping, chorus, voices, follow the song's sends (`/VSFREV` ... `/VSFSEND`) |
| Volume | master `/VOL`, effects `/VSBVOL`, FM `/VOPLVOL`, MIDI `/VMIDIVOL` (0-400) |
| Output | sample rate `/K` (22050-48000), render-ahead `/VSCAHEAD` (20 ms or more in Windows), `/FIXTC` |

**Joystick tab:** game port on/off, address 200-20F, stick type (standard, CH Flightstick Pro, Thrustmaster FCS, Gravis GrIP, as DOS `/JOYMODE`), BIOS joystick call, *Set up...* / *Remove* for the NUKED Game Port + Joystick, dead zone, a live test.

**Pad keys tab:** pad buttons press keys in DOS boxes, per game: layouts for 3500+ games from Keyb2Joypad's `keyb2joypad.cpp` (download it as `DOWNLOADS.TXT` says, into `C:\SC55\PADMAP`), your own in `C:\SC55\PADUSER.TXT`. Without a layout: sticks + A B X Y = the DOS joystick, D-pad = arrows, Start = Enter, Back = Esc.

**Pad key filters** (since beta.130-w98.8, as DOS beta.125): no more keys typed by themselves from a drifting stick or a half-pressed trigger. A stick types its key past half its travel (`/JOYDZ`, 10% = half) and lets go below 3/4 of that, only after it was seen at rest once and past the line twice in a row; buttons count after two equal reads; triggers on past 63%, off below 38%.

Windows-only options live in `C:\SC55\WIN98\SC55W.INI` `[SC55W]`: `BufferMs=80`, `BlockMs=10`, `BufferAuto=1`, `OutputSleep=1`, `CpuMax=60`, `StartDelay=15`, `Joystick=1`, `JoyBios=1`, `PadKeys=1`, `X360Prompt=1`, `TraceFile=0`, `RecordWav=`; `[Joystick]` (the Joystick tab writes it): `Port=201`, `Type=0` (0 standard, 1 CH, 2 FCS, 3 GrIP), `WindowsPort=0`, `NukedJoystick=1`, `NukedMode=0` (0 the pad, 1 the game port as DOS sees it), `DeadZone=10`. `[Pad]`: which Windows joystick button is which pad button, Xbox 360 driver order by default (`A=1 B=2 X=3 Y=4 LB=5 RB=6 Back=7 Start=8 LS=9 RS=10`, D-pad = POV hat, `Triggers=Z`, `RStickX=U`, `RStickY=R`).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> MPU-401 intelligent mode

Some games ask the MPU-401 for its version or send "want to send data" commands (intelligent mode). Since **beta.130-w98.8** (as DOS beta.122) every command gets its answer and command parameter bytes are no longer played as notes: no wrong or extra notes. Status / `SC55W.LOG` count the sequencer bytes the MPU-401 ignores (its own sequencer is not emulated).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> CPU load

About as heavy as in DOS; Status shows it. If music slows or breaks up: 22050 or 32000 Hz, keep automatic speed control on (or reverb/chorus off), note limit 16, or the original SC-55 ROM set instead of the mkII. Idle it rests: about **0.25%** of a Pentium II 450.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Trouble?

| Symptom | Fix |
|---|---|
| "Port 220 is taken by another driver" | SBEMUL is on (run Setup again with that box ticked) or the card's own DOS support: turn it off or use port 240 |
| "IRQ n / DMA n could not be taken over" | another IRQ (5, 7, 9, 10) or DMA; the game's setup must match |
| "Cannot open the sound output" | the Windows sound driver is missing or busy: check Control Panel > Sounds |
| No MIDI in a Windows program | SC55W.EXE must run (tray icon); pick "NUKED SB-EMU" (Control Panel > Multimedia > MIDI) |
| Sound breaks up / comes in bursts | raise `BufferMs`, lower the sample rate; `BufferAuto=1` (default) handles full-screen games |
| Windows froze while it started | the next start is skipped and tells you the step (`SC55W.INI [State] Step=`); start SC55W.EXE by hand and send `SC55W.LOG` |
| Which version is this? | `SC55W.EXE /VER`, `VERSIONS.TXT`; DOS `BUGREP` copies both logs into `BUGREP.TXT` (see [[Troubleshooting]]) |
