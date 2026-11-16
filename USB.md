<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU AWE32 Edition">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/vox-part-gamepad.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ USB in DOS ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>Pads, keyboards, mice and sticks. In DOS. Really!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


Every SBEMU start takes the USB ports over and sets up what's plugged in. Hot-plug any time (picked up within a second). With nothing plugged in it costs no time.

```text
  Joystick (Port 201): enabled
    USB: 4 UHCI controller(s) (EHCI ports handed to companions),
         found: pad 1 keyboard mouse.
```

While SBEMU owns USB, the BIOS's own USB keyboard / mouse support stops until the next restart; SBEMU's takes over. Don't mix it with USBDDOS or another DOS USB driver. Not under Windows 98 (Windows has its own driver).
To leave USB to the BIOS: MENU > Settings > Joystick: USB pad = Off (or `/USB:0`).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Pads -> gameport joystick

DOS games know the analog joystick at **port 201h**; SBEMU answers there with your USB pads.

- **Up to two pads**: pad 1 = joystick A, pad 2 = joystick B (ring lit "player 1" / "player 2").
- Works with: wired **Xbox 360** pads and same-protocol pads (Hori, Mad Catz, Logitech ChillStream, Saitek...); wired **Xbox One / Series** pads (emulator-tested); ordinary **HID** pads and joysticks (generic PC pads, PS4 pad on the cable, Logitech DirectInput, retro USB pads). The 360 wireless receiver may work (not tested). Not: PS3 pads, Xbox One wireless adapter.
- **Stick type** (`/JOYMODE`): 0 standard, 1 CH Flightstick Pro (D-pad = hat), 2 Thrustmaster FCS (hat on axis 4), 3 Gravis GamePad Pro digital (GrIP, every button, 2 pads), 4 none (a real gameport stays usable).
- Mapping: `/JOYAX` axes (default `LX,LY,RX,RY`; `TR` = RT minus LT; `~` inverts), `/JOYBT` buttons (default `A,B,X,Y`), `/JOYDZ` dead zone (10%), `/JOYBIOS` INT 15h joystick calls (on).
- Test: MENU > Tests > Joystick test (`JOYTEST`): about 24 = left/up, 575 = centre, 1124 = right/down (us). Then calibrate in each game as usual.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Pad buttons as keys, a layout per game

`/PADKEYS:1` (default): when a program starts SBEMU recognises it by name and size (or its data files) and gives the pad **that game's keys** - e.g. Commander Keen 4: A = Ctrl (jump), B = Space, X = Alt (pogo), Y = Enter.

- Layouts for 3500+ games: download `keyb2joypad.cpp` as `DOWNLOADS.TXT` says (the Keyb2Joypad project from DOSBox Pure; not shipped) into `C:\SC55\PADMAP`. The next SBEMU start builds `PADMAP.TXT` and `PADMAP.BIN`.
- No layout ("Default"): joystick as set, D-pad = arrows, Start = Enter, Back = Esc (`/JOYKEY` default `ST:1C,BK:01`).
- Your own: `C:\SC55\PADUSER.TXT`, same format, e.g. `[Default]` / `Y=F1`.
- Which one did it pick? `SBEMU /PADLOG` (SBEMU loaded) or `USBTEST /PAD:C:\GAMES\KEEN4\KEEN4E.EXE` (without SBEMU).
- Since beta.125: **no random key presses** (sticks type past half travel only after being seen centred, two polls must agree; triggers press past 160, let go below 96). `SBDIAG KEYS` shows every key SBEMU typed and why; `SBDIAG SOAK 30` must say PASS.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> USB keyboard and mouse

- **Keyboard** (`/USBKB:1`, on): typed through the PC's 8042 keyboard controller, so DOS and games see a PS/2 keyboard (repeat, lock LEDs). Needs a PC with a real keyboard controller.
- **Mouse** (`/USBMS`, 1 = auto, 2 = always, 0 = off): load a DOS mouse driver (CTMOUSE is in the zip) **after** SBEMU. With SC55.BAT it goes through the BIOS mouse services next to the touchpad (both move the pointer, no wheel). With SC55JEM / SC55QMM SBEMU answers the driver's PS/2 commands itself (wheel works).
- Test: MENU > Tests > Keyboard / mouse test (`KMTEST`).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> USB sticks as drive letters

`/USBDISK:1` (off by default, experimental, needs `/JOY:1`), or MENU > Settings > Joystick > USB sticks, then restart.

- Sticks and card readers get the next free letters (put `LASTDRIVE=Z` in CONFIG.SYS). **FAT12/16** everywhere, **FAT32** on MS-DOS 7.1 / FreeDOS, read and write. exFAT and NTFS: read-only letters.
- Two more letters wait for sticks plugged in later (an empty one answers like an empty floppy: plug in, then R).
- USB 2.0 ports run them at USB 2.0 speed; USB 3 (xHCI) ports too, at USB 2.0 speed. NEC uPD720101 cards: USB 2.0 sticks only.
- MENU > CD-ROM > USB drives (`USBDRV`) lists every letter; CD images on a USB letter mount from MENU > CD-ROM.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Controllers

| Kind | Chips |
|---|---|
| **UHCI** | Intel ICH - ICH10 (the D810's ICH6), VIA |
| **OHCI** | NEC uPD720100 / uPD720101 USB 2.0 PCI cards, SiS, ALi, nVidia, AMD |
| **EHCI** (USB 2.0) | ports handed to UHCI / OHCI companions; without companions (Intel 5-series+) driven directly |
| **xHCI** (USB 3) | Intel 7-series+, NEC/Renesas uPD720200/201/202, ASMedia, VIA, Fresco, AMD (its USB 2 ports) |

Hubs up to four deep are fine. **Not supported:** CardBus cards, Renesas uPD720201/202 without their firmware ROM.
A controller that misbehaves: `/USBSKIP:1033:00E0` (PCI vendor:device) or `/USBSKIP:01:05.2` (bus:device.function), several joined with `+`. IDs are in `SBDETAIL.TXT` ("USB live:" lines). A controller that doesn't answer in time is skipped by itself.

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Pad not found?

Restart without SBEMU and run `USBTEST USBTEST.TXT` (MENU > Tests > USB pad finder): it shows every controller, every step and the pad live. Send USBTEST.TXT with a bug report. USBTEST won't start while SBEMU is loaded.
