# Ordering and assembling Rev E

[日本語](ORDERING.ja.md)

How to order the Rev E carrier from JLCPCB, solder its four connectors and put the device together.
Firmware: [seedsigner-pico](https://github.com/habakan/seedsigner-pico). Still in development; use signet or
testnet.

## 1. Order the board

Upload [hat-carrier/gerber/hat_carrier_rev_e_gerber.zip](hat-carrier/gerber/hat_carrier_rev_e_gerber.zip).

This zip is the exact file the tested board was made from (exported 2026-11-07). Exporting
`hat-carrier/hat_carrier.kicad_pcb` on `main` today gives the same files apart from the date ([check](#checking-the-zip)).

| Setting | Value | Why |
|---|---|---|
| Layers | 2 | |
| Size | 86.05 x 34.05 mm (read from the zip) | |
| Thickness | **1.6 mm** | The case is drawn for a 1.6 mm board. Others change the stack height |
| Surface finish | Any. HASL is fine | Every part is through-hole at 2.54 mm pitch |
| Min track / via | 0.25 mm / 0.3 mm drill | Within the standard process |
| Assembly (PCBA) | Not needed | See below |

Everything else can stay at the default.

## 2. Parts

| Ref | Part | Qty | Side |
|---|---|---:|---|
| J1, J2 | 1x20 2.54 mm female socket, 8.5 mm tall | 2 | Back |
| J3 | 2x20 2.54 mm male header | 1 | Front |
| J4 | 2x10 2.54 mm female socket, 8.5 mm tall | 1 | Back |
| | Raspberry Pi Pico 2 H (headers fitted) | 1 | Back, into J1/J2 |
| | Waveshare 1.3inch LCD HAT | 1 | Front, onto J3 |
| | Arducam B0070 (OV7675) | 1 | Back, into J4 |
| | M2.5 x 10 mm female-female standoffs, M2.5 screws | 3 + 6 | |
| | M2 screws for the case | 4 | |

Prices and links are in [BOM.md](BOM.md). The case heights assume 8.5 mm sockets; low-profile sockets need a
different case.

## 3. Solder the connectors yourself

The tested board was hand-soldered. All four connectors are through-hole at 2.54 mm, so a basic iron is enough,
and factory assembly adds cost without saving much work. J4 also uses a pin-header footprint for a socket (to
get the camera's pin numbering right), so a factory part match would need checking by hand.

- **J3 goes on the front** (the side the HAT sits on). J1, J2 and J4 go on the **back**.
- Plug the Pico into J1/J2 before soldering them so the two rows stay parallel.
- **Check every pin of J3** after soldering. On the tested board, one dry joint on J3 left the screen blank
  while the backlight still lit.
- J4's odd row (pin 1) runs along the board edge. The camera plugs in with its lens facing out of the back;
  the firmware turns the image the right way up.

## 4. Put it together

1. Screw the three standoffs (H1-H3) onto the front, from the back, **before** plugging in the Pico and the
   camera: the screw heads sit under them.
2. Plug the HAT onto J3 and screw it to the standoffs.
3. Plug the Pico 2 H into J1/J2 with its USB at the board's short edge, and the camera into J4.
4. Flash the firmware (see seedsigner-pico's README). The self-test should pass before you close the case.
5. The case is in [hat-carrier/3dprint/](hat-carrier/3dprint/README.md).

The Pico's SWD connector is 3 mm from the camera; unplug the camera to use SWD.

## Checking the zip

```sh
K=kicad-cli   # KiCad 10
$K pcb export gerbers --no-x2 --subtract-soldermask \
  -l F.Cu,B.Cu,F.Silkscreen,B.Silkscreen,F.Mask,B.Mask,Edge.Cuts -o out/ hat-carrier/hat_carrier.kicad_pcb
$K pcb export drill --excellon-separate-th --generate-map --map-format gerberx2 -o out/ hat-carrier/hat_carrier.kicad_pcb
```

Every file in `out/` matches the zip once the creation-date lines are ignored.
