<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-mt32.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ AWE32 and AWE64 ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>The big long card with the EMU8000, inside your PC!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


Games with an **"AWE32" music choice** (Duke Nukem 3D, Rise of the Triad, Doom / Heretic with an AWE driver, many 1994-1997 games) can use the AWE32's own wavetable chip. With `/AWE` SBEMU becomes a **Sound Blaster 16 with the EMU8000 at port 620h**, like a real AWE32 / AWE64, on any PCI chip from [[Sound Cards]].

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Turn it on!!

1. Copy a dump of the AWE32's **1 MB sound ROM** into `C:\SC55\ROMS` (or `C:\SC55\AWE`). Found by content; the name doesn't matter. Not included, like the SC-55 ROMs. Without it the ROM instruments are silent; games that load their own samples (SBK banks) still play.
2. **SETTINGS > MIDI synth > "AWE32 / AWE64 wavetable (EMU8000)"**. The line under it, **"MPU-401 also plays"**, picks what plays General MIDI at 330: SC-55 (default), SoundFont, MT-32, CM-32L, USB MIDI device, or off (AWE32 only). **Enter** on the AWE32 line opens **AWE32 options** (also MENU > Settings > AWE32 options, `SETTINGS /PAGE:AWE`, since beta.130-awe.8): on/off + port, sample RAM (512 KB AWE32, 4 MB AWE64 Gold, up to 28 MB), the AWE ROM (auto shows the file it found by content; or pick a file / folder), reverb + chorus and "MPU-401 also plays". A red line says when the ROM is missing or the sample RAM is more than the free memory. Save. Or for one game: MENU > Games > SBEMU options `/AWE:620`.
3. In the game's setup choose **AWE32** (Sound Blaster 16 for the effects), EMU port **620**. BLASTER gets `E620` and the SB type becomes 16.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Get the AWE ROM!!

The 1 MB EMU8000 sample ROM is in **86Box's ROM set**: [86Box/roms](https://github.com/86box/roms), file `sound/creative/awe32.raw`.
Copy it into `C:\SC55\ROMS` (or `FILES\ROMS` before SETUP) **as it is**: SBEMU takes a 1 MB (or 1 MB + 2 bytes) file with the EMU8000 ROM's
signature inside, whatever its name, and lines up the AWE-DUMP layout that file uses by itself. `AWE32.RAW` is already a DOS 8.3 name, so no renaming.
SBEMU's start line says which file it took (`AWE32 EMU8000 emulation at address 620, 512 KB RAM, ROM: ROMS\awe32.raw`), or "not found".

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The AWE switches

| Option | Values | Default | What it does |
|---|---|---|---|
| `/AWE:port` | 620, 640, 660, 680; 0 = off | 0 | EMU8000 at this port; SB type 16, adds E620 (etc.) to BLASTER |
| `/AWERAM:kb` | 0-28672 | 512 | sample RAM: AWE32 = 512, AWE64 Gold = 4096 |
| `/AWEROM:path` | a 1 MB ROM dump, or a folder | ROMS, then AWE | where the EMU8000 ROM is; a folder is searched by content |
| `/AWEMPU:1\|GM\|GS\|MT32\|0` | 1 / GM / GS / MT32 / 0 | 1 | 1 = the MPU-401 keeps its synth (SC-55, SoundFont, MT-32, USB MIDI), like an AWE32 with a Sound Canvas on its MIDI port; GM/GS/MT32 = the MPU-401 plays on the EMU8000 (AWEUTIL /EM); 0 = AWE only, MPU silent |
| `/AWEFX:1\|0` | 1 / 0 | 1 | the EMU8000's reverb and chorus (since awe.4); 0 = dry, a little less CPU. Changes at once when SBEMU runs again |

AWE settings only change when SBEMU is loaded again (restart).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> AWE32 + Sound Canvas together

With `/AWEMPU:1` (the default) both play: AWE32 games use the EMU8000 at 620h, General MIDI games, MIDPLAY and MENU's tests use the SC-55 (or what "MPU-401 also plays" says) at 330h.
`/AWEMPU:0` is the old AWE-only setup: the MPU-401 plays nothing, MENU shows **"AWE32 (no MPU)"** and MIDPLAY says so instead of playing silently.

**General MIDI on the AWE32 itself (beta.130-awe.6):** `/AWEMPU:GM` (or `GS`, `MT32`; SETTINGS > "MPU-401 also plays" > "AWE32 itself") plays everything sent to the MPU-401 on the EMU8000, like `AWEUTIL /EM:GM` on a real AWE32, with Creative's `SYNTHGM.SBK` / `SYNTHGS.SBK` / `SYNTHMT.SBK` from your drivers in `C:\SC55\ROMS` (found by content; none = NUKED's own GM map over the AWE ROM). Creative's `AWEUTIL /EM` itself does not work under SBEMU (it needs the real card's NMI): use `/AWEMPU` instead. A game's own AWE32 driver wins: the MPU-401 music stops while it uses the chip and comes back with MIDI notes 3 s after its last AWE32 access.
The MIDI output switch (MENU "MIDI to", `/MOUT`, Ctrl+Alt+F11) moves only the MPU-401 at 330h; the AWE32 always stays on its own ports and keeps playing. Both follow the game's SB16 mixer (MIDI and master) and `/VMIDIVOL`.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> In Windows 98 DOS boxes!!

Since **beta.130-awe.3** the AWE32 works in Windows 98 too: DOS games in a DOS box (window or full screen) get the EMU8000 at 620h, played by the **same engine** as DOS SBEMU and mixed into the DOS box's sound.

1. Put the AWE ROM (`awe32.raw`) into `C:\SC55\ROMS` as for DOS.
2. Tray icon > **Settings > AWE32**: tick it, pick the port (620/640/660/680) and the sample RAM (512 KB = AWE32 ... 28 MB), Save. Or run `C:\SC55\WIN98\SC55W.EXE /AWE:620` (also `/AWERAM:kb`, `/AWEMPU:0|1`, `/AWEROM:path`, the same switches and SBOPTS.TXT as DOS).
3. The Sound Blaster becomes type 16 and the BLASTER line in AUTOEXEC.BAT gets `E620` (DOS boxes see it after a restart). The MPU-401 keeps the SC-55 unless `/AWEMPU:0`.

How it works: `SC55W.VXD` traps the 12 EMU8000 ports and answers every read **at once** from its own copy of the registers, owns the sample RAM (uploads go straight into it, 512 KB in ~0.3 s on a Pentium II 450) and counts the WC sample clock itself; the writes go to SC55W.EXE, which plays them in time like the Sound Blaster and FM. (We also tried stopping the DOS box until SC55W.EXE answered each read: 4-32x slower, so it is not used.) Settings > AWE32 shows the ROM found and the port counters; SC55W.LOG has an "AWE32:" line every 10 s while it plays.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The AWE32 MIDI Synth (Windows 98)!!

Since **beta.130-awe.5** Windows programs get a second MIDI device next to "NUKED SB-EMU": **"AWE32 MIDI Synth"**, played by the EMU8000 like Creative's own AWE32 Windows driver. Media Player, MIDI sequencers and Windows games pick it like any MIDI device (Control Panel > Multimedia > MIDI, or the program's own MIDI setting).

- **Creative's banks:** `SYNTHGM.SBK`, `SYNTHGS.SBK`, `SYNTHMT.SBK` from your AWE32 / AWE64 drivers. Put them (or the whole unpacked driver folder) **anywhere under `C:\SC55`**: they are found by what's inside, names don't matter, and copied to `ROMS`. Settings > AWE32 > **Search for SBK files** looks again.
- **Bank GM / GS / MT-32** like `AWEUTIL /EM:GM|GS|MT32`, **Reverb** (Room 1-3, Hall 1-2, Plate, Delay, Panning Delay) and **Chorus** (Chorus 1-4, Feedback, Flanger, Short Delay, Short Delay FB) like Creative's AWE Control: tray icon > Settings > AWE32. Saved in `SC55W.INI [AWE32 MIDI]`.
- **No SBK?** NUKED's own GM map over the AWE ROM plays instead (approximate; Settings says so).
- **Volume** follows Windows (Volume Control, the program's music slider: `midiOutSetVolume`).
- **DOS boxes come first:** a DOS game that uses the AWE32 gets the chip, like on a real card; the MIDI device plays again as soon as that DOS box closes (or 10 s after it left the EMU8000 alone).
- Needs the AWE ROM (`awe32.raw`) in `C:\SC55\ROMS`; the sample RAM setting is shared with the DOS boxes' AWE32.
- **Bank manager** (since **beta.130-awe.7**, no Creative tools needed): Settings > AWE32 lists **bank 0** (the GM / GS / MT-32 bank) and **your own .SF2 / .SBK files as banks 1-127** ("Add / replace bank..."), picked by **bank select** (CC0, or CC32 with CC0 = 0; an empty bank plays bank 0). "Replace one preset..." puts one preset of any SoundFont in place of a bank/program or a drum kit. A **sample RAM gauge** shows what the banks use; a bank that doesn't fit is refused with a clear message (`/AWERAM` sets the size). Kept in `SC55W.INI [AWE32 MIDI]` (`Bank1=`, `Preset0_0=`) and loaded again at start.
- **DOS boxes' MPU-401 on the AWE32** (Windows 98, awe.7): Settings > AWE32 > "MPU-401 plays on" the first tab's synth (`/AWEMPU:1`), the AWE32 MIDI Synth with its GM / GS / MT-32 bank (`/AWEMPU:GM|GS|MT32`, the same names as DOS SBEMU) or nothing (`/AWEMPU:0`). A DOS game that drives the EMU8000 itself still gets a clean chip; the banks come back after.

### Where do I get the SBK files??

They come with Creative's AWE32 / AWE64 / Sound Blaster 32 drivers (we can't include them): [Phil's Computer Lab: Creative drivers](https://www.philscomputerlab.com/creative-labs-drivers.html), the [VOGONS Driver Library](https://www.vogonsdrivers.com/), or the [Sound Blaster 32 PnP CD](https://archive.org/details/CreativeSoundBlaster32) on archive.org. Unpack the driver set, copy it under `C:\SC55`, press **Search for SBK files**.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> CPU guidance

- Needs a **Pentium Pro / Pentium II or newer**, like the SC-55.
- About **2-3% of a Pentium II 400** while Duke 3D's music plays; with reverb + chorus (awe.4) **4% of a Pentium II 450** (2% with `/AWEFX:0`).
- Windows 98: nothing while the AWE32 is silent; 16 playing voices take about 5% of a Pentium II 450 (DOS box idle meter).
- Windows 98 AWE32 MIDI Synth: a busy song (30 voices, reverb + chorus) about 18% of a Pentium II 450 (DOS box idle meter; SC55W Status ~24%), nothing when silent.
- Windows 98, a song from your own SF2 bank (awe.7): about 19% of a Pentium II 450, the same as the GM bank.
- With the SC-55 on the MPU-401 as well, the SC-55 is the heavy part: size the CPU for it ([[Synths]]), or let "MPU-401 also plays" use a SoundFont.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Sound

Duke 3D and ROTT were recorded next to an emulated AWE64: same notes, same music / effects balance, tone within about 1 dB up to 12 kHz. Tested with HIMEM only and with JEMM, with a USB pad plugged in.
**Reverb and chorus (since beta.130-awe.4):** all 8 reverb types (Room 1-3, Hall 1-2, Plate, Delay, Panning Delay) and 8 chorus types (Chorus 1-4, Feedback, Flanger, Short Delay, Short Delay + FB), programmed by the game or AWEUTIL as Creative's drivers do, with each voice's own sends. The design follows 86Box's EMU8000 (GPL, credited), in integer code: every type matches 86Box within 40-54 dB; Duke 3D's music gets the same reverb tail as 86Box's own AWE64. Off with `/AWEFX:0` (Windows 98: Settings > AWE32).
**Not done yet:** the top end is a little brighter than a real card.
