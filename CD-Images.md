<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/vox-part-cdrom.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ CD Images ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>A virtual CD drive that acts like a real disc!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


Run `CDINST` first ([[Quick Start]]). Put **.ISO / .CUE / .MDM** files with **8.3 names** in `C:\CDIMAGES` (one folder per game works too). The virtual drive is always **M:**.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The CD images screen

`C:\CDSET\GUI.BAT` (`CDGUI.EXE`; or `C:\MOUNT.BAT`, or MENU > CD-ROM > CD images): every .CUE, .ISO, .MDM and loose .BIN with size and label, and a panel showing tracks (blue = data, yellow = CD music), the INSTALL/SETUP on the disc and anything that needs fixing.

| Key | | Key | |
|---|---|---|---|
| Enter | mount (or open a folder) | I | mount and run the disc's INSTALL/SETUP |
| C | files on the disc | U | eject |
| F | fix the CUE (long BIN name) | S | sort |
| D | next drive | G / F2 | home folder / set home folder |
| Backspace | folder above | F1 | all keys |

Marks: a note = CD music, `!` = needs attention, `I` = has an installer, `M:` = in the drive now.
A CUE made on Windows often names its BIN with a long name DOS can't see: **F** writes a fixed copy (e.g. `DUKE3D_.CUE`), the original is never changed. A CUE with **several BIN files** can't be mounted: join them first (e.g. binmerge).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> From the prompt

```text
  C:\CDSET\CDIMG               list the images
  C:\CDSET\CDIMG NAME.ISO      mount it (CDIMG NAME tries .ISO, .CUE, .MDM)
  C:\CDSET\CDIMG /U            unmount
  C:\CDSET\CDPLAY M: 2         play track 2      CDPLAY M: STOP   stop
  C:\CDSET\CDDIAG              the five loading steps one by one
```

A **.MDM** is a list of discs (multi-disc games; see `UCDD-DOC.TXT`). Swap discs while the game runs with **Ctrl+Alt+PgDn** (next) / **Ctrl+Alt+PgUp** (previous); drive M: shows the new disc at once (since beta.117).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Like a real disc (since beta.82)

- **M: is the first CD drive**, so games asking DOS for "the first CD drive" find the image, not an empty real drive. Your real drive keeps D:.
- The drive plays CD music itself: play, pause, resume, time and track display, "busy until the track ends".
- Changing discs tells games the disc was changed. No CPU used while nothing reads it.
- An empty M: answers "not ready" instead of freezing the PC (beta.92).
- Files are not marked read-only, so installers don't stop with "Access denied".

Games that try every letter A: to Z: still find a real drive D: first: for those, restart without the real drive's driver.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> CD music through your sound card

uCDD tells SBEMU what to play; SBEMU reads the audio sectors from the BIN, converts 44.1 kHz to the card's rate and mixes it with the SC-55 and the game. No memory manager needed.

- **On by itself since beta.115**: SC55 / SC55JEM load the CD driver before SBEMU when CDINST was run, CD music at 100% (`/VCDA`, SETTINGS > CD audio volume; Off turns it off). `HYBRID.BAT` is the older way.
- Audio only from **.CUE images with one BIN** (PREGAP lines are fine), mounted with CDIMG or GUI.
- Test: `CDIMG TEST.CUE`, then `CDPLAY M: 2` (track 3 = left only, 4 = right only, 1 = data).
- A 1.5 s buffer keeps a track playing while DOS is busy. If the PC hangs when a track starts, set CD audio volume to Off.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Your real CD-ROM drive

Drivers in `C:\SC55\CDDRV` and `C:\GSCDROM`: XCDROM (IDE/ATAPI, `/UX` = UltraDMA off; add `/SM`, `/PM`, `/PS` or `/SS` to pick the unit if it finds no drive), VIDE-CDD (PIO), GSCDROM (LG). `C:\SC55\CDROM.BAT` finds the loaded driver and gives the drive a letter.
The safe way is a private MS-DOS-mode shortcut (`C:\SC55\DOSMODE\CDROM-D810.TXT`). Or every boot: `BOOTCFG.BAT X|V|L` (backs up your boot files; `C:\RESET.BAT` puts them back exactly).
Real drive + M: together need `LASTDRIVE=M` or higher; CDON.BAT sorts out MSCDEX and SHSUCDX for you.
