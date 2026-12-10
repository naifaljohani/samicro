# samicro

Schematic and PCB layout for **Smicro (version 3)**, a USB development board built around the Microchip **PIC18F4550** microcontroller. Designed in [DipTrace](https://diptrace.com/).

## Files

| File | Description |
|------|-------------|
| `smicro_version3.dch` | Schematic |
| `Smicro_version3.dip` | PCB layout |

Open both with DipTrace (Schematic Capture and PCB Layout respectively).

## Main components

- **MCU:** PIC18F4550, TQFP-44 package, with a 20 MHz HC-49/U crystal
- **USB:** USB 2.0 connector wired to the PIC's built-in USB (D+/D−), with varistor ESD protection
- **Power:** DC barrel jack and 2-pin screw terminal input, 1N5819 Schottky diode, NCP1117 5 V and 3.3 V LDO regulators
- **User I/O:** tactile push buttons, an 8-position DIP switch, LEDs, a potentiometer and capacitive touch pads
- **Display:** header for a 16×2 character LCD
- **Expansion:** 2.54 mm pin headers breaking out the MCU ports
- **Programming:** ICSP signals (MCLR/Vpp, PGC, PGD)

## Notes

- The design uses a few custom DipTrace libraries (capacitive sense pad, 3.3 V regulator, USB connector, N-channel MOSFET). These parts are stored inside the design files, so they open without the original library files.
- DipTrace's automatic backup files (`*.dipb*`) are excluded by `.gitignore`.

## License

Copyright Naif Aljohani.

This design is open-source hardware, released under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (CERN-OHL-P v2).
You may use, copy, modify, make and distribute it, including in commercial products, as long as you keep the copyright and license notices and mark any changes you make.

SPDX-License-Identifier: CERN-OHL-P-2.0
