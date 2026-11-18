<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-laptop.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Tested Hardware ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>Every release gets tried on real iron!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Dell Latitude D810 <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="20" alt="*"> the home machine!!

| | |
|---|---|
| CPU | Intel Pentium M 2 GHz (SSE2) |
| Video | ATI Mobility Radeon X300 |
| Chipset / sound | Intel ICH6, AC'97 (`sc_ich`), built-in touchpad, PS/2 keyboard controller |
| OS | Windows 98 SE + MS-DOS 7.1 |
| Plays | the SC-55 live; USB via ICH6 UHCI |

| Status on the D810 | |
|---|---|
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/ball-green.gif" width="14" alt="*"> **Confirmed** | the SC-55 plays live in DOS; at 22050 Hz the SC-55 low-pass (`/VSCLPF:1`, default) stops the whistling high notes, and they come back with `/VSCLPF:0` (11/15) |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/ball-gold.gif" width="14" alt="*"> **Waiting for a retest** | Duke 3D stuck right arrow (fixed beta.130, `/KEYTRAP`); USB MIDI hitches with an M-Audio Uno (beta.128 counters, `/DBG`); Windows 98 part beta.130-w98.8 (tray "MIDI to" with the Uno, pad idle, `/VER`); AWE32 in DOS and in Windows 98 DOS boxes, the AWE32 MIDI Synth and bank manager (awe.3-awe.7), the AWE32 options page (awe.8) |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/ball-red.gif" width="14" alt="*"> **Open** | 48 kHz output is garbled on the D810's AC'97 while 22 kHz is fine |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> ASUS P5PE-VM tower (Windows 98 / DOS)

| | |
|---|---|
| Board | ASUS P5PE-VM, Intel 865G / ICH5 |
| Sound | Creative Sound Blaster Audigy (S/PDIF tests) |
| Video | Leadtek WinFast A400 (GeForce 6800) |
| RAM / drives | 2 GB, 3x DVD-ROM |
| USB | onboard ICH5 + Belkin F5U219 USB 2.0 card (NEC uPD720101, no option ROM) |
| Plugged in | wired Xbox 360 pad, Logitech receiver, M-Audio Uno USB MIDI into a real Roland SC-55 |
| Network | Marvell Yukon 88E8001 |

Found here: the SATA Enhanced shared-IRQ freeze (beta.120), the Audigy watchdog freeze (beta.119), the Uno freeze (beta.114), wrong notes on the real SC-55 (beta.122).

| Status on the P5PE-VM | |
|---|---|
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/ball-gold.gif" width="14" alt="*"> **Waiting for a retest** | the fixes above, two USB 2.0 hosts at once (beta.110), Audigy S/PDIF out (beta.126), MIDI output switch without a loud blast (beta.123 / 129), Windows 98 part beta.130-w98.8, the AWE32 items (awe.3-awe.8) |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/ball-red.gif" width="14" alt="*"> **Open** | a wired Xbox 360 pad on the NEC card is detected but JOYTEST shows no buttons |

The full per-PC checklist ships in the zip as `NUKEDSB\HWTEST.TXT`.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> ASRock AM2NF3-VSTA retro PC

nForce3 board with a **Yamaha YMF744 / YMF754** PCI card. Goal: DOS sound without DDMA. The YMF7x4 driver is in the <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/lab.gif" width="16" alt="*"> ported list, so this one is work in progress.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> The dev machine

Ryzen 5 5600, 32 GB RAM, Quadro RTX 5000: builds everything and runs the emulated test PCs.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Emulated PCs

- **86Box**: Celeron 366 ("how slow can it go?"), Pentium II 450 (every speed measurement), Pentium II + Windows 98 SE, ES1371 and Voodoo3 rigs.
- **QEMU**: AC'97 / ES1371 / HDA PCs with FreeDOS and MS-DOS 7.1, a fake USB Xbox 360 pad, a fake M-Audio Uno with byte-for-byte MIDI capture, a disk controller sharing the sound card's IRQ, every USB controller type (UHCI, OHCI, EHCI, xHCI).
- A one-command harness boots ready-made images in seconds and reads back PASS / FAIL.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Your PC??

Tried it on something else? Open an issue with your `BUGREP.TXT` and what worked: it goes in the list!!
