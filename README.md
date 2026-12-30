# Axiode starter library

Real parts for a first board in [Axiode](https://axiode.app): each with a
symbol, a footprint, a 3D model or plain body and, where it could be confirmed, a maker,
a part number, a datasheet link and an LCSC number for JLCPCB assembly. It
stands on its own: you do not need the base library beside it.

- **Parts** (302):
  - 57 resistors and 18 capacitors by value, 1, 10 and 100 kΩ trimmer
    potentiometers, crystals and fuses.
  - Diodes, LEDs, transistors, MOSFETs and an optocoupler.
  - NE555 and TLC555, LM358, LM393, 74HC595, regulators, motor and relay drivers, a Li-ion
    charger, USB-serial, flash memory, ATmega328P, STM32F103, RP2040 and
    ESP32-C3.
  - USB-C and Micro-USB, a DC jack, JST PH, XH and SH, screw terminals, and pin
    headers and sockets 1x01 to 1x40 and 2x02 to 2x20.
  - Switches, a relay, a buzzer, CR2032 and 2xAA holders, mounting holes and
    fiducials.
  - Arduino Nano, Raspberry Pi Pico and ESP32-DevKitC.
- **Footprints** (217) and **symbols** (121) for all of these.
- **Power symbols** (4), a **board** to start from (Adafruit Feather) and
  **board materials** (11) with their Er and Df.

Search by value the way you say it: `4.7k`, `4k7`, `100nF`, `0.1uF`.

## Before you order a board

- The NE555 needs 4.5 V at least, so it does not run from two AA cells or a CR2032.
  The TLC555 has the same pins and runs from 2 V.
- Footprints follow IPC-7351B or the maker's published dimensions, and each
  file names its source. Still check a footprint against the datasheet of the
  exact part you buy, as with any library.
- The plain Resistor, Capacitor, Inductor, Diode, Schottky diode and LED name no
  maker: choose your own. On any other part a missing maker, datasheet or LCSC
  number means it could not be confirmed. Nothing was filled in by guess.
- Stock, prices and LCSC's basic and extended lists change. They were last
  checked in December 2026.
- Most footprints have a 3D model of our own, made from the makers' or standard
  dimension drawings; the rest have a plain body or none.

## Layout

One folder per kind, one file per element.

| Folder | Kind | Extension |
|---|---|---|
| `parts/` | part: pins, units, footprints, parameters | `.axpart` |
| `symbols/` | symbol | `.axsym` |
| `footprints/` | footprint and its 3D body | `.axfp` |
| `models/` | 3D model of a footprint | `.axmodel`, `.step` |
| `power/` | power symbol | `.axpower` |
| `boards/` | board: outline, holes, headers | `.axboard` |
| `materials/` | board material | `.axmat` |

`axiode-lib-starter.axlib` at the root makes the folder a library. It holds the
name, the category tree and the parameters each category carries.

## Working on it

- The id inside a file is the element's identity: placed parts find it by that
  id. Never edit it. File names may change.
- The set is written by Axiode and refreshed in place, ids kept:
  `axiode looks --pack=starter <folder>`. An edit made here is lost at the next
  refresh, so copy an element to a library of your own to change it. Check a
  folder with `axiode lib check <folder>`.
- `.trash/` is what the library editor deleted. It stays on your computer and
  is not part of the repository.

## Licence

[CC0 1.0](LICENSE): public domain. Use the parts in any design, with no
conditions.
