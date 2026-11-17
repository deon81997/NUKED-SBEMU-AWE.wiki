<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/vox-sc55.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Synths ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>Who plays your game's MIDI music??</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


Games send General MIDI to the emulated **MPU-401 at port 330** (`/P`). SBEMU plays it on one of these:

| Synth | Needs | CPU | Switch |
|---|---|---|---|
| **Roland SC-55** (Nuked-SC55) | your own ROM dumps in `C:\SC55\ROMS` | heavy (Pentium Pro / II+) | default (`/VMPU`, `/VSCSET`) |
| **SoundFont** (.sf2) | any GM .sf2 | light | `/VSF:file.sf2` |
| **Roland MT-32 / CM-32L** (Munt) | your own MT-32 / CM-32L dumps | lighter than the SC-55 | `/VMT32:AUTO\|MT32\|CM32L` |
| **USB MIDI device** | a class-compliant USB MIDI cable / keyboard | none | `/MUSB:1` or `/MOUT:USB` |
| **AWE32 / AWE64** (EMU8000) | a 1 MB AWE ROM dump (or the game's own banks) | ~2-4% of a PII 450 (with reverb + chorus) | `/AWE:620`, see [[AWE32 and AWE64]] |

Pick it in **SETTINGS > MIDI synth** (saved for every launcher), per game in **MENU > Games** (SBEMU options), or once with `SC55 /option`.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> SC-55

- **SC-55** (mk1 v1.00 - v2.00), **SC-55mkII** (v1.01), **SC-55ST**, **SC-155 / SC-155mkII** and **CM-300** ROM sets work; the best one your CPU can handle is picked.
- ROMs are recognised **by content**; names don't matter. SC-55 v1.21 and SC-55mkII sets are the common ones (`/VSCSET:mk1-v1.21`, `/VSCSET:mk2-v1.01`, `auto` = default; `SBEMU /?` lists the valid names).
- `TEST.BAT` measures it on your PC (want **1.5x real time**). Since beta.69 it is about 20% faster, sample for sample the same sound.
- Knobs: `/VSCGAIN` (0-1600, 100 = unity), `/VSCFX:0` (no reverb/chorus, dry and lighter), `/VSCVOICES:n` (note limit 4-24; saves only ~5%), `/VSCLPF` (low-pass before rate conversion, on), `/VSCAUTO` (sheds effects when the CPU can't keep up, on), `/VSCAHEAD:ms` (render-ahead, 50), `/VTIMER` (gives games back missed timer ticks, on).
- **Ctrl+Alt+F12** in a game shows the module's real front panel in the corner (text and 320x200 screens).

**Rough CPU guide** (Settings > Automatic setup gives the real answer):

| SC-55 | Just about plays (~1.0x) | Comfy (~1.5x) |
|---|---|---|
| **mk1** | Pentium III / Celeron ~1 GHz, Pentium M ~900 MHz, Athlon XP 1200+ | Pentium M ~1.2 GHz, Pentium 4 ~2.0 GHz, Athlon XP 1600+ |
| **mkII** (~1.6-1.9x heavier) | Pentium M ~1.5 GHz, Pentium 4 ~2.4 GHz | Pentium M ~2 GHz, Pentium 4 ~3 GHz, Athlon 64 and up |

Too slow? Use a SoundFont. Lowering the sample rate does **not** help the SC-55 (it does help SoundFonts).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> SoundFonts

- SETTINGS > MIDI synth > SoundFont, Enter on "SoundFont file" opens a browser (starts in `C:\SC55\SF2`). By hand: `SBEMU /VMPU /VSF:C:\SC55\SF2\NAME.SF2`.
- Plain **.sf2** only (no .sf3), **8.3 path, no spaces**. RAM: about twice the file size + 8 MB.
- `/VSFVOICES:n` 8-128 (64). A small GM font (4-30 MB) with `/VSFVOICES:32` is the easiest on the CPU.
- Effects (SoundFont only): `/VSFREV`, `/VSFROOM`, `/VSFDAMP`, `/VSFCHO`, `/VSFCRATE`, `/VSFCDEPTH`, `/VSFSEND` - see [[Switch Reference]].

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> MT-32 / CM-32L

Older Sierra / LucasArts / Origin games (1987-1993) were written for the MT-32. Put the MT-32 (or CM-32L / LAPC-I) dumps next to the SC-55 ones in `C:\SC55\ROMS`, then SETTINGS > MIDI synth > "MT-32 emulation" or "CM-32L emulation", or `/VMT32:MT32` for one game. In the game pick **Roland MT-32** (or LAPC-I / CM-32L), port 330.
`AUTO` = MT-32 if its ROMs are there, else CM-32L. `/VSCGAIN` and `/VMIDIVOL` set its volume too. Its 20-character LCD shows in MIDPLAY and the Ctrl+Alt+F12 overlay.

The MT-32 / CM-32L mode uses the same files as 86Box's ROM set, [86box/roms](https://github.com/86box/roms) (folders `sound/mt32`, `sound/mt32_new`, `sound/cm32l`, `sound/cm32ln`). Copy one folder's control + PCM pair into `C:\SC55\ROMS`; `MT32_CONTROL.ROM`, `MT32_PCM.ROM` and `CM32L_*.ROM` are found by content as they are. `mt32` and `mt32_new` share file names, so rename one to keep both. The SC-55 ROMs are **not** in that set.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> USB MIDI (real synths!!)

A class-compliant USB MIDI interface or keyboard (M-Audio Uno, Roland UM-ONE...) plays the game's MIDI on the real synth plugged into it.

- SETTINGS > MIDI synth > "USB MIDI device", or `/MUSB:1`. Needs `/JOY:1` (USB on, the default). Any USB port, hubs fine, hot-plug fine.
- MIDI goes out no faster than the 31250-baud cable carries, with the MPU-401 busy bit while the queue is nearly full; intelligent-mode games get their commands ACKed.
- The old non-class-compliant MidiSport / MidiSport Uno (0763:1010...) is not supported; the USB Uno 0763:0150 is.
- Check: MENU > Tests > "USB MIDI test", `USBTEST` (plays middle C), `SBDIAG USB`.
- Bug report: `SC55 /MIDICAP:1`, play a minute, quit, `SBDIAG MIDICAP C:\SC55\CAP1.BIN`.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> /MOUT: switch outputs without a restart <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*">

Since beta.123 the emulated synth stays loaded even with USB chosen, and up to **two** USB MIDI devices can be plugged in. Move the MIDI any time:

| How | |
|---|---|
| `SBEMU /MOUT:SYNTH` / `USB` / `USB1` / `USB2` / `NEXT` | on a loaded SBEMU it switches at once |
| **Ctrl+Alt+F11** in a game | next output: synth > USB 1 > USB 2, with a note in the corner and 1-3 beeps |
| MENU > Sound > "MIDI to: ..." | the one in use says "now" |
| SETTINGS > MIDI synth, then SC55 again | switches the loaded SBEMU instead of saying "restart" |

The new output first gets the last GM/GS reset and SysEx, then every channel's bank, instrument, controllers and pitch bend, so the song keeps its instruments. The emulated synth uses no CPU while USB has the music. The AWE32 always stays on its own ports and keeps playing; /MOUT moves only the MPU-401.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Volumes

`/VOL` master (80), `/VSBVOL` digital effects, `/VOPLVOL` FM, `/VMIDIVOL` General MIDI (0-400, multiplies `/VSCGAIN`), `/VCDA` CD music.
