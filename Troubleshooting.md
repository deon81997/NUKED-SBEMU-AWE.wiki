<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-book.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Troubleshooting ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>Something wrong?? Find your symptom!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


**First, always:** run SC55 once, then **MENU > Files > Make a bug report** (`BUGREP`). `C:\SC55\BUGREP.TXT` starts with a plain-words guess at the problem. Logs: `SBLOG.TXT` (what SBEMU printed), `SBDETAIL.TXT` (every start-up step; the last `[step]` line = where a hang happened), `SBTRACE.TXT` (flight recorder: last 64 events, every DSP / MPU command a program sent; NOT SUPPORTED marks commands SBEMU doesn't emulate). Send `BUGREP.TXT` with any issue (details: [[Tools]] > BUGREP).

**Windows 98 DOS boxes / the "NUKED SB-EMU" MIDI device:** see the trouble table on [[Windows 98]]; logs are `C:\SC55\WIN98\SC55W.LOG` and `VERSIONS.TXT` (`SC55W.EXE /VER`), and DOS `BUGREP` copies both into `BUGREP.TXT`.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> No sound / SBEMU won't start

| Symptom | Fix |
|---|---|
| "cannot find sound card" | PCI chips only. `SBEMU /SCL` lists what it sees; see [[Sound Cards]] |
| "DPMI host" / HDPMI errors | `C:\HDPMI\HDPMI32I.EXE -r -x` first (the launchers do it) |
| Silent after Windows 98 -> MS-DOS mode (Dell D810) | fixed since beta.51/53: SBEMU re-reads the IRQ and switches the chip and amplifier back on. Update |
| MENU says **Not loaded** | the line under the logo shows SBLOG.TXT's first error. "MPU ?" = loaded but the MPU-401 doesn't answer (Protected mode off?). `SC55MENU /STATUS` prints what MENU found |
| "Out of environment space" | can't happen with SETTINGS: options go to SBOPTS.TXT and are passed as `@SBOPTS.TXT` |
| No music, sound effects fine | the game must use General MIDI / MPU-401 at the port MENU shows (330); SC-55 needs your ROMs in `C:\SC55\ROMS` (or pick a SoundFont) |
| SC-55 silent on a Pentium / MMX / K6 / Cyrix | the SC-55 and MT-32 need a Pentium Pro / II or newer; SBEMU says so. SB, FM, USB work |
| Real-mode game has no sound | use `SC55JEM.BAT` (JEMMEX in CONFIG.SYS), not SC55.BAT; Jazz Jackrabbit-type 16-bit games: `SC55J16.BAT` |
| No digital lock on the Audigy S/PDIF | white RCA plug to coaxial in; `SBEMU /SPDIFINV:1`, then `SBDIAG SPDIF` |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Music too slow, stutters, wrong

| Symptom | Fix |
|---|---|
| Music slower in a game but fine in MIDPLAY | `SBDIAG START`, play, quit, `SBDIAG` - it ranks the reasons. Or let `GAMETEST` find each game's best settings |
| Everything ~90-95% speed | check the "AC97 clock check" line; `CPUMHZ` (SpeedStep: AC power, BIOS max performance); try 48000 Hz |
| Stutters / PC too slow | `TEST.BAT` under 1.5x = too slow. `TEST.BAT /NOFX` and `/VSCFX:0` if it helps; or a SoundFont (`/VSFVOICES:32`) |
| AWE32 music silent, SBEMU says AWE ROM "not found" | put `awe32.raw` from [86Box/roms](https://github.com/86box/roms) (`sound/creative/awe32.raw`) into `C:\SC55\ROMS`, restart SC55; see [[AWE32 and AWE64]] |
| Faint whistles at 11/22 kHz | `/VSCLPF:1` (default since beta.109) |
| Stuck notes with a note limit | fixed long ago (beta.24): `/VSCVOICES` now releases the oldest note with a real Note Off |
| Wrong notes on a real SC-55 through a USB cable | fixed in beta.122 (31250-baud pacing, MPU busy bit). Update; then `SC55 /MIDICAP:1` + `SBDIAG MIDICAP` for a report |
| A game's DSP command garbles all later sound | fixed in beta.106 (unknown commands skipped with the right length) |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Freezes and crashes

| Symptom | Fix |
|---|---|
| Freeze with SATA **Enhanced** mode (ASUS P5PE-VM, ICH5) | fixed beta.120 (the Audigy driver took the disk's shared IRQ). Still the yellow "shares IRQ" warning + freeze: set SATA/IDE to **Compatible** in the BIOS |
| Freeze after SC55 on beta.115-118 (P5PE-VM + Audigy) | fixed beta.119: the card watchdog runs only on the ES1371. `/CARDWD:0` turns it off. Bisect with `P5TEST 1..4` |
| Freeze with a USB MIDI device (M-Audio Uno) | beta.114+: a device that stops taking MIDI is dropped. The last `[midi]` line in USBTEST.TXT / SBDETAIL.TXT / SBTRACE.TXT names the step |
| Freeze while SBEMU starts USB | the last `[usb]` line in SBDETAIL.TXT names the controller: `/USBSKIP:` it (or `/USB:0`) |
| 3D game glitches only with SBEMU (stray polygons) | fixed beta.84 (FPU state saved). Update |
| PC hangs when a CD track starts | SETTINGS > CD audio volume Off; since beta.58 the BIN is read outside the card interrupt |
| Looking at an empty M: freezes | fixed beta.92 (now "not ready") |
| MENU / MIDPLAY crashes | send `CRASH.TXT` (C:\SC55 / next to MIDPLAY.EXE) |
| Freezes you can't explain | watch SBEMU live: null-modem to a second PC, `python DBGLOG.PY COM3` there, `SC55 /DBG:COM1` here (Windows 98: `SC55W /DBG:COM1`); the last line is the last thing that happened (`DBGLOG.TXT`) |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> USB, keys and mouse

| Symptom | Fix |
|---|---|
| Pad not found | restart without SBEMU, `USBTEST USBTEST.TXT`, send the file |
| Random key presses in games | fixed beta.125; `SBDIAG KEYS` shows every typed key and why, `SBDIAG SOAK 30` must PASS |
| USB mouse jumps / clicks by itself (D810) | fixed beta.78 (packets sent whole) |
| USB mouse does nothing | load the mouse driver **after** SC55; with SC55JEM plug it in before SBEMU starts or use `/USBMS:2` |
| Lost the BIOS USB keyboard | expected while SBEMU owns USB; SBEMU types it itself (`/USBKB:1`). `/USB:0` leaves USB to the BIOS |
| Wrong pad layout in a game | `SBEMU /PADLOG`; fix it in PADUSER.TXT |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> CD images

| Symptom | Fix |
|---|---|
| "Not ready reading drive M" | nothing mounted: CDIMG or the CD images screen |
| CUE with `!` / won't mount | **F** writes a short-name copy; several BIN files must be joined first |
| "The drive is locked or in use" | fixed beta.71; otherwise a program has files open on M: |
| Game finds the empty real drive | M: is the first CD drive since beta.82; games that scan A:-Z: need the real driver unloaded |
| Loading fails | `C:\CDSET\CDDIAG.BAT` right after a restart, note the failing step |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Boot files

| Symptom | Fix |
|---|---|
| Windows 98 won't start after BOOTCFG / JEMMCFG | F8 > Command prompt only > `C:\RESET.BAT` |
| "Device driver not found: 'XCDROM'" | device name is now XCD0001: `C:\RESET.BAT`, restart, BOOTCFG X again |
| A batch file misbehaves | run from plain DOS; `COMMAND /Y /C file.bat` steps through it |
| A display mode leaves an unreadable screen | hold Shift while MENU starts (or delete `C:\SC55\THEME.CFG`) |
