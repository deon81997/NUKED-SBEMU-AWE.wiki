<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-menu.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ MENU and Settings ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>One screen for everything!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> MENU

`C:\SC55\MENU.BAT` - menus on the left (**Sound, Settings, Tests, Games, CD-ROM, Files**), items on the right, help for the highlighted item below. Top right: SBEMU loaded or not, synth CPU load (green < 50%, yellow < 80%, red above), MIDI synth and the Sound Blaster settings.

| Key | | Key | |
|---|---|---|---|
| Left/Right, Tab, PgUp/PgDn | choose a menu | F1 | help |
| Up/Down, 1-6, Home/End, A-Z | choose an item | F2 (on a game) | play with your saved settings |
| Enter | run it | F3 | style: Groovy, Classic, Sunset, Ocean, Neon, Candy, Midnight |
| F4 | display mode | F5 | MIDI player |
| F6 | animation on/off | F7 | font: Terminus, Terminus bold, VGA |
| F8 | the 3D menu | Esc | back to DOS |

- **Nothing runs by itself**: MENU writes your choice to MENUGO.BAT and exits; MENU.BAT runs it from plain DOS, then shows the menu again.
- **Safe mode**: hold **Shift** while MENU (or GAMETEST, SETTINGS, CD images) starts, or `SET SC55SAFE=1`: plain 80x25 Classic. Use it when a display mode leaves an unreadable screen (or delete `C:\SC55\THEME.CFG`).
- **Display modes** (F4): 80x25 ... 80x60, VESA text (132x25...), 256-colour VESA graphics from 640x400 up. Press **Y within 10 s** to keep a new mode.
- **Mouse** works with a DOS mouse driver (or a USB mouse through SBEMU).
- **Games**: Games > Add / edit games keeps your list (`GAMES.CFG`): program, arguments, **SBEMU options used only for that game** (e.g. `/VMT32:MT32`) and a CD image mounted on M: first. A diamond = GAMETEST found its best settings; Play uses them, F2 plays without.
- **If MENU crashes**: it writes `C:\SC55\CRASH.TXT` - send it with your report.
- "Not loaded" with the first error from SBLOG.TXT under the logo; "MPU ?" = loaded but its MPU-401 doesn't answer MENU; "Unknown" = can't tell (Windows DOS box).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The 3D menu

F8 (or Settings > 3D menu): the same menu drawn in 3D by the CPU, no 3D card needed. In it: **F3** Panels / Carousel / Module, **F4** speed, refresh rate (VBE 3.0) and every mode your card offers up to 1600x1200 and 32-bit (keep with Y in 10 s), **F6** colours, **F7** solid / vector / voxel. Falls back to smaller modes, then text, by itself. SETTINGS, CD images and GAMETEST open in 3D too while it's on. On a plain Pentium the text menu is the better choice.

**Fast video** (WCSET, beta.121): on Pentium Pro and newer MENU and MIDPLAY switch write-combining on for the VESA frame buffer while they run - see [[Tools]].

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> SETTINGS

`C:\SC55\SETTINGS.BAT` (or MENU > Settings). Every option the pack uses, saved to `C:\SC55\SBOPTS.TXT`, which every launcher passes to SBEMU as `@SBOPTS.TXT`. **Restart** SBEMU (the PC) after changing settings - except the MIDI synth / output, which SC55 switches on a loaded SBEMU.

| Page | Sets |
|---|---|
| **Main** | Sound Blaster port 220/240, IRQ 5/7/9, DMA 0/1/3, 16-bit DMA 5/6/7, type; MPU-401 port; **MIDI synth** (SC-55, SoundFont, MT-32, CM-32L, USB MIDI device, AWE32 / AWE64); sample rate |
| **SC-55 options** | ROM set, volume, reverb/chorus, note limit, speed control |
| **SoundFont options** | file, voices, reverb level / room / damping, chorus level / speed / depth, song sends |
| **Volume** | master, sound effects, FM, MIDI, SC-55 gain, CD audio |
| **Timing & advanced** | render-ahead, timer give-back, OPL on/off and core, output jack, sample-rate fix, protected / real mode, card choice, MIDI out COM port |
| **Joystick** | USB pad, sticks, buttons, stick type, keys per game, dead zone, USB sticks |
| **AWE32 options** (Enter on the MIDI synth line while it says AWE32, or MENU > Settings > AWE32 options; since beta.130-awe.8) | AWE32 on/off + port 620/640/660/680 (`/AWE`), sample RAM 512 KB AWE32 / 4 MB AWE64 Gold / 8 MB ... 28 MB / none (`/AWERAM`), AWE ROM: auto = found by content in ROMS then AWE, the page shows which file, or pick a file / folder (`/AWEROM`), reverb + chorus (`/AWEFX`), "MPU-401 also plays" (`/AWEMPU`). Red line: no ROM, or more sample RAM than free XMS |

Keys: Up/Down choose, Left/Right change, Enter opens a list / sub-menu / file browser, **S or F2** save, **D** defaults, **T** automatic setup, Esc back. A red line warns about combinations too heavy for the CPU. The bottom shows the exact options that will be saved: only what differs from SBEMU's defaults, and options SETTINGS has no field for (typed by hand, Windows 98 Settings' own) stay as they were.
`SETTINGS /PAGE:SC`, `/PAGE:SF`, `/PAGE:VOL`, `/PAGE:ADV`, `/PAGE:JOY`, `/PAGE:AWE` open a sub-menu directly.

**Defaults:** port 220, IRQ 7, DMA 1, 16-bit DMA 5, type 5 (SB Pro), MPU 330, ROM set auto, 22050 Hz, fast FM, render-ahead 50 ms, timer give-back on.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Automatic setup

**T** in SETTINGS, `SETTINGS /TUNE`, or MENU > Settings > Automatic setup (SBEMU must not be loaded). Plays a busy arrangement silently through each SC-55 ROM set, with and without reverb/chorus, and picks the best-sounding one under **half the CPU**: SC-55 with effects, mkII with effects, SC-55 without, mkII without. 32000 Hz if there's lots of room (< 35%), else 22050 Hz; note limit 16 above 40%. You choose Y/N to save. Takes a minute or more.
