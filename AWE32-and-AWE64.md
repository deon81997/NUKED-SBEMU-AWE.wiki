<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-mt32.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ AWE32 and AWE64 ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>The big long card with the EMU8000, inside your PC!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


Games with an **"AWE32" music choice** (Duke Nukem 3D, Rise of the Triad, Doom / Heretic with an AWE driver, many 1994-1997 games) can use the AWE32's own wavetable chip. With `/AWE` SBEMU becomes a **Sound Blaster 16 with the EMU8000 at port 620h**, like a real AWE32 / AWE64, on any PCI chip from [[Sound Cards]].

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Turn it on!!

1. Copy a dump of the AWE32's **1 MB sound ROM** into `C:\SC55\ROMS` (or `C:\SC55\AWE`). Found by content; the name doesn't matter. Not included, like the SC-55 ROMs. Without it the ROM instruments are silent; games that load their own samples (SBK banks) still play.
2. **SETTINGS > MIDI synth > "AWE32 / AWE64 wavetable (EMU8000)"**. The line under it, **"MPU-401 also plays"**, picks what plays General MIDI at 330: SC-55 (default), SoundFont, MT-32, CM-32L, USB MIDI device, or off (AWE32 only). Save. Or for one game: MENU > Games > SBEMU options `/AWE:620`.
3. In the game's setup choose **AWE32** (Sound Blaster 16 for the effects), EMU port **620**. BLASTER gets `E620` and the SB type becomes 16.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Get the AWE ROM!!

The 1 MB EMU8000 sample ROM is in **86Box's ROM set**: [86Box/roms](https://github.com/86box/roms), file `sound/creative/awe32.raw`.
Copy it into `C:\SC55\ROMS` (or `FILES\ROMS` before SETUP) **as it is**: SBEMU takes a 1 MB (or 1 MB + 2 bytes) file with the EMU8000 ROM's
signature inside, whatever its name, and lines up the AWE-DUMP layout that file uses by itself. `AWE32.RAW` is already a DOS 8.3 name, so no renaming.
SBEMU's start line says which file it took (`AWE32 EMU8000 emulation at address 620, 512 KB RAM, ROM: ROMS\AWE32.RAW`), or "not found".

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The AWE switches

| Option | Values | Default | What it does |
|---|---|---|---|
| `/AWE:port` | 620, 640, 660, 680; 0 = off | 0 | EMU8000 at this port; SB type 16, adds E620 (etc.) to BLASTER |
| `/AWERAM:kb` | 0-28672 | 512 | sample RAM: AWE32 = 512, AWE64 Gold = 4096 |
| `/AWEROM:path` | a 1 MB ROM dump, or a folder | ROMS, then AWE | where the EMU8000 ROM is; a folder is searched by content |
| `/AWEMPU:1\|0` | 1 / 0 | 1 | 1 = the MPU-401 keeps its synth (SC-55, SoundFont, MT-32, USB MIDI), like an AWE32 with a Sound Canvas on its MIDI port; 0 = AWE only, MPU silent |

AWE settings only change when SBEMU is loaded again (restart).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> AWE32 + Sound Canvas together

With `/AWEMPU:1` (the default) both play: AWE32 games use the EMU8000 at 620h, General MIDI games, MIDPLAY and MENU's tests use the SC-55 (or what "MPU-401 also plays" says) at 330h.
`/AWEMPU:0` is the old AWE-only setup: the MPU-401 plays nothing, MENU shows **"AWE32 (no MPU)"** and MIDPLAY says so instead of playing silently.
The MIDI output switch (MENU "MIDI to", `/MOUT`, Ctrl+Alt+F11) moves only the MPU-401 at 330h; the AWE32 always stays on its own ports and keeps playing. Both follow the game's SB16 mixer (MIDI and master) and `/VMIDIVOL`.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> CPU guidance

- Needs a **Pentium Pro / Pentium II or newer**, like the SC-55.
- About **2-3% of a Pentium II 400** while Duke 3D's music plays.
- With the SC-55 on the MPU-401 as well, the SC-55 is the heavy part: size the CPU for it ([[Synths]]), or let "MPU-401 also plays" use a SoundFont.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Sound

Duke 3D and ROTT were recorded next to an emulated AWE64: same notes, same music / effects balance, tone within about 1 dB up to 12 kHz. Tested with HIMEM only and with JEMM, with a USB pad plugged in.
**Not done yet:** reverb and chorus, and the top end is a little brighter than a real card.
