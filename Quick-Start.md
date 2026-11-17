<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-crate.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Quick Start ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>Installing in DOS: from zip to music in 5 minutes!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> What you need

| | Minimum | Nice to have |
|---|---|---|
| **CPU** | Pentium (SB + FM + USB); **Pentium Pro / II** for the SC-55, MT-32 and AWE32 | Pentium M / III 1 GHz+ for the SC-55 |
| **Memory** | 32 MB (about 21 MB stay resident with the SC-55) | 64 MB or more |
| **Sound** | a PCI / onboard chip from [[Sound Cards]] | Intel AC'97 or HD Audio |
| **DOS** | MS-DOS 6.22 / 7.x or FreeDOS, plain DOS | Windows 98 "Restart in MS-DOS mode" |
| **Disk** | about 25 MB, more for disc images | |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Install it!!

```text
  1. Unzip. Copy the NUKEDSB folder to the hard disk.
  2. In DOS, inside that folder:   SETUP        (SETUP D = install to D:)
  3. Optional, disc images:        CDINST       (CDINST D)
  4. Your SC-55 ROM dumps go in C:\SC55\ROMS (names don't matter, found by content).
     No ROMs? Use a SoundFont (see Synths).
     AWE32: awe32.raw from 86Box's ROM set goes there too (see AWE32 and AWE64).
```

SETUP and CDINST **only copy files**: they never touch CONFIG.SYS or AUTOEXEC.BAT and nothing starts by itself.
SETUP makes `C:\SC55` (SBEMU, menu, tools), `C:\HDPMI`, the CD-ROM drivers and the launchers; CDINST makes
`C:\CDSET`, `C:\CDIMAGES` (with a small test disc) and `C:\MOUNT.BAT`.

Windows 98 users: run `SETUP98.BAT` too for the Windows side (DOS boxes and a Windows MIDI device), see [[Windows 98]].

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> First boot

1. Restart in **MS-DOS mode** (Windows 98: Start > Shut Down > Restart in MS-DOS mode).
2. `C:\SC55\MENU` - the first start offers **Automatic setup**: it measures every ROM set on your CPU and picks the best one that stays under half the CPU.
3. `C:\SC55\TEST.BAT` - boots the SC-55 from your ROMs and measures speed. You want **1.5x real time** or better.
4. `C:\SC55\SC55.BAT` - starts SBEMU. Then `C:\SC55\MPUTEST.EXE` plays a test tune.
5. In each game's setup pick **Sound Blaster Pro** (the default type 5; set *Type* = SB16 in SETTINGS for **Sound Blaster 16**) and **General MIDI / Sound Canvas** (or **MT-32**) (or **AWE32**, EMU port 620) with the values MENU shows top right: usually **220, IRQ 7, DMA 1 (16-bit 5 with SB16), MPU 330**.

> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/ic-sparkle.gif" alt="*"> Everything above is also in MENU: Sound, Settings, Tests, Games, CD-ROM and Files.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Which launcher??

| Launcher | For | Needs |
|---|---|---|
| `C:\SC55\SC55.BAT [options]` | **protected-mode games** (DOS/4GW, DOS32A, DJGPP...) | HDPMI only (loaded for you), no memory manager |
| `C:\SC55\SC55JEM.BAT` | **real-mode games** too | JEMMEX loaded by CONFIG.SYS (JEMM 5.86 + QPIEMU are included; `JEMMCFG.BAT` or `C:\SC55\DOSMODE\REALMODE.TXT`) |
| `C:\SC55\SC55QMM.BAT` | real-mode games with QEMM | your own QEMM files (not included) |
| `C:\SC55\SC55J16.BAT` | 16-bit protected-mode games (Jazz Jackrabbit) | JEMMEX from CONFIG.SYS, as SC55JEM |
| `C:\CDSET\HYBRID.BAT` | CD drive + SC-55 + CD music in one go | CDINST |

Since beta.115 `SC55.BAT` and `SC55JEM.BAT` load the virtual CD driver themselves when CDINST was run, so CD music plays with them too; HYBRID is the old way and still works.
All launchers read your saved settings from `C:\SC55\SBOPTS.TXT` and take up to four extra options:

```text
  SC55 /VSCGAIN:150         louder
  SC55 /VSCSET:mk2-v1.01    the SC-55mkII ROM set
  SC55 /VMT32:MT32          MT-32 instead of the SC-55, this time only
```

**SBEMU can't be unloaded.** Don't run two launchers in one session; restart to switch.
Every start writes `C:\SC55\SBLOG.TXT` (what SBEMU printed) and `SBDETAIL.TXT` (every start-up step).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Uninstall

`C:\SC55\UNINSTAL` lists what it found and asks first (K = keep your ROMs, SoundFonts and settings in `C:\SC55SAVE`, D = delete them too). `CLEANUP.BAT` only removes leftovers of older versions.
