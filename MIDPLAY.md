<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/jukebox.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ MIDPLAY ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>The full-screen MIDI player with a 3D jukebox!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


`C:\SC55\MIDPLAY.EXE [/B] [/D:dir] [/L] [/R1] [/H] [/S] [/GM | /N] [/P:port] [/USB] [file ...]` - also F5 from MENU.

| Switch | |
|---|---|
| *(none)* | play the MIDI files next to MIDPLAY.EXE (or resume, if set in Options) |
| `file.mid`, `*.MID` | play a file / a list |
| `/D:C:\MIDI` | every MIDI file in that folder |
| `/B` | open the file explorer |
| `/L` | repeat the list |
| `/R1` | repeat one song |
| `/H` | shuffle |
| `/S` | plain one-line display |
| `/GM` / `/N` | send "GM System On" instead of a GS reset / no reset |
| `/P:330` | MPU-401 port (hex) |
| `/USB` | play on a USB MIDI device itself, without SBEMU (use a PS/2 keyboard then) |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Formats

.MID / .MIDI / .SMF (format 0 and 1), .KAR, .RMI, and game music straight from the game files: Doom **.MUS** (Doom, Heretic, Hexen, Strife), HMI **.HMP** (Descent...), Miles **.XMI** (Ultima, Dune II, Lands of Lore; first song). Playlists: .M3U, .M3U8, .LST.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Five pages

**Player > Playlist > Files** (Tab / Shift+Tab), **F1** Help, **F2** Options. The music keeps playing on every page.

| Player key | | Player key | |
|---|---|---|---|
| Space | pause | `<` `>` / N, P | previous / next song |
| Left/Right, PgUp/PgDn | seek 10 / 60 s | Home | restart the song |
| Up/Down, M, O, U | channel, mute, solo, all on | `[` `]`, Backspace | speed -5% / +5%, back to 100% |
| `{` `}`, `\` | transpose, back to written key | A | A-B loop |
| Z | sleep timer | F / Ctrl+F | search the playlist |
| R / L | repeat | H | shuffle (all / this folder) |
| S | view: channel table > SC-55 panel > 3D | V | 3D look: solid > vector > voxel |
| C | 3D colours (11 themes) | J | 3D player: module, boombox, jukebox, turntable |
| B | file explorer | Q / Esc | quit |

With SBEMU loaded the **SC-55 front panel** is the emulated module's real display (MT-32: its 20-character LCD).
Playlist page: Enter plays, Del removes, Ctrl+Up/Down moves, F5 sorts, Ctrl+S / Ctrl+O save / open .M3U, Ins adds. Files page: Ins marks, Ctrl+A adds the folder, Ctrl+P plays it.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Options (F2, saved in MIDPLAY.CFG)

View, repeat, shuffle, reset sent before each song (GS / GM / none), speed, pause between songs, what to play at start, screen mode, style, font, **3D screen mode** (every mode your card offers), **3D refresh rate** (VBE 3.0), MPU-401 port (Auto finds SBEMU's; another port for a real MPU-401).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Good to know

- Big modes that don't fit in memory fall back to a smaller one; a black screen goes back in 10 s.
- In a Windows 98 DOS box the 3D view uses VGA 320x200 and MIDPLAY gives idle time back to Windows.
- If MIDPLAY crashes it writes `CRASH.TXT` next to MIDPLAY.EXE - send it.
- Shuffle is a real random order (every song once per round), kept in MIDPLAY.SHF.
