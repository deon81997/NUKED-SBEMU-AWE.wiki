<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-bug.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Tools ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>The test bench in C:\SC55!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


Every EXE answers `NAME /VER` with the pack version. Most tools are also in MENU > Tests and MENU > Files.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> SBDIAG - why is the music slow??

SBEMU measures itself while the game runs; SBDIAG switches that on and reads it. It never touches the timer or the sound card.

```text
  SC55                 start SBEMU as usual
  SBDIAG START         start measuring
  (play the game a minute or two with music, quit it)
  SBDIAG               report on screen and in C:\SC55\SBDIAG.TXT
```

| Command | |
|---|---|
| `SBDIAG START` / `STOP` | start / stop measuring |
| `SBDIAG` | the report: lost timer ticks, how long the sound interrupt blocks the timer, synth load, port traps, dropped MIDI - most important first |
| `SBDIAG USB` | USB MIDI device, port, state, counters, last error |
| `SBDIAG MIDICAP [file]` | what `/MIDICAP:1` recorded (the game's MPU bytes + USB MIDI packets) |
| `SBDIAG WC` | video write-combining (`/VWC`): on, off or unavailable and why |
| `SBDIAG KEYS [CLEAR]` | every key SBEMU typed (USB keyboard, pads, repeats) and why |
| `SBDIAG SOAK [min]` | idle test (default 30 min): nothing touched must type no key (KEYSOAK.TXT) |
| `SBDIAG SPDIF [0\|1\|ONLY]` | Audigy S/PDIF: show / switch |
| `SBDIAG TONE [s]` | 1 kHz test tone left, right, both |
| `SBDIAG DBG [DUMP\|HANG\|LEVEL n\|LOG text]` | the serial debug link (`/DBG`) |
| `SBDIAG FLUSH` | write the flight recorder to SBTRACE.TXT now |
| `SBDIAG DOCTOR` | the "what probably goes wrong" summary BUGREP puts on top |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> GAMETEST - games tested for you

Runs your games with SBDIAG and collects the music clock per test (green 99-100%, yellow 95-99%, red below).

```text
  SC55
  GAMETEST          pick games, test length, SBEMU options, then Run
  GAMETEST /RUN     run the ticked tests right away
```

- Doom-engine and Apogee / Build games (Duke 3D) get their sound setup set to match SBEMU automatically (original kept as `<name>.GTB`).
- Doom / Doom II play `-playdemo demo1`; Duke 3D plays its demos and SBEMU types the quit keys. Per-game start / quit keys: S / Q (`W2` = wait 2 s, ESC, ENTER, F1-F12, A-Z...).
- "Test ALL options" tries every render-ahead / timer give-back / reverb / speed-control combination. Best settings per game land in GTBEST.CFG and MENU's Play uses them.
- Results: GAMETEST.TXT and GTFULL.TXT. A lock-up? Restart, SC55, GAMETEST: it offers to carry on.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> JOYTEST

What a DOS game sees on port 201h: four axes in microseconds and four buttons. **G** = GrIP view, Esc / Q quits. `JOYTEST /GRIP` starts in it, `JOYTEST /LOG:n FILE` writes n readings 0.2 s apart. Works with a real gameport too.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> USBTEST

Finds USB pads, keyboards, mice, sticks and MIDI devices **the same way SBEMU does** and shows every step. Run it **without SBEMU** (it won't start with SBEMU loaded).

| | |
|---|---|
| `USBTEST` | controllers, ports, then everything live; Esc quits |
| `USBTEST FILE` | the same, also written to FILE (send it!) |
| `USBTEST FILE /T:n` | stop by itself after n seconds |
| `USBTEST /PAD:GAME.EXE` | the pad layout SBEMU would use for that program, and the keys each button types |
| N / M / S | MIDI test note again / MIDI descriptors / disk info again |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> WCSET - fast video

Write-combining for the VESA frame buffer (Pentium Pro / II / III / M, Athlon and newer), so graphics reach the card faster.

| | |
|---|---|
| `WCSET [LIST]` | CPU, MTRRs, frame buffer, setting |
| `WCSET ON` | on now (until reboot), setting ON |
| `WCSET OFF` | removes WCSET's MTRR, setting OFF |
| `WCSET AUTO` | default: MENU / MIDPLAY switch it on while they run |
| `WCSET /BENCH` | frame buffer MB/s with WC off and on (WCBENCH.TXT) |
| `WCSET /ASK` | LIST, then asks (Settings > Fast video) |

Works with HIMEM only and with JEMM; refused under EMM386 / QEMM and in Windows. `SET WCSET=OFF` overrides. For **games**, use `SC55 /VWC:1` (see [[Switch Reference]]).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> BUGREP - make a bug report

MENU > Files > Make a bug report, or `C:\SC55\BUGREP`. Writes `C:\SC55\BUGREP.TXT`: a plain-words summary of the likely problem on top (SBDIAG DOCTOR), every program's version, CONFIG.SYS, AUTOEXEC.BAT, MSDOS.SYS, environment, MEM /C, your settings, SBLOG.TXT, SBDETAIL.TXT, SBTRACE.TXT, test results and file lists (ROMs by name only). Nothing is changed or sent anywhere. Run SC55 once first.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> P5TEST - find a freeze

`P5TEST N` runs instead of SC55.BAT; do what froze before, reboot after a freeze and run the next number. The last run's logs are saved first as `P5T<N>.LOG`.

| N | Start-up |
|:---:|---|
| 1 | SC55 as shipped (card watchdog auto, CD music on) |
| 2 | card watchdog forced on (`/CARDWD:1`), CD music on |
| 3 | card watchdog forced on, uCDD + CD music off |
| 4 | card watchdog off, uCDD + CD music off |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> More tools

| Tool | |
|---|---|
| `MPUTEST [/P:330] [/L] [/USB]` | test tune through SBEMU (`/L` loops); `/USB` = MENU's USB MIDI test |
| `TEST.BAT [options]` | SC-55 boot + speed test, writes SC55LOG.TXT |
| `SC55WAV rom-folder [out.wav] [/S:set] [/R:rate] [/G:pct] [/B:sec] [/V] [/N]` | renders the SC-55 to a WAV, no sound card needed; `SC55LOG` = same + SC55LOG.TXT |
| `CPUMHZ [/LOAD]` | the real CPU clock, live (SpeedStep in DOS!) |
| `TIMETEST` | timer test |
| `KMTEST` | keyboard / mouse test |
| `PADCONV` | turns keyb2joypad.cpp (`C:\SC55\PADMAP`) into `PADMAP.TXT` by hand (SBEMU does it at its next start anyway) |
| `SBEMU16` | SBEMU for 16-bit protected-mode games, with HDPMI16I (`SC55J16.BAT`) |
| `USBDRV` | USB drive letters |
| `SC55RUN.BAT` | the launchers' common part (SC55, SC55JEM, SC55J16, SC55QMM, HYBRID call it); not run by hand |
| `SC55OLD.BAT` | comparison test only: runs `SBEMU25.EXE`, the old SBEMU beta.25 kept on purpose |
| `CDCHK.COM` | 13-byte helper the batch files use: is MSCDEX / SHSUCDX loaded? |
| `DBGLOG.PY` | on a second PC: the serial debug link's log, DOS and Windows 98 lines marked DOS / W98 (`DBGLOG.TXT` has the cables) |
