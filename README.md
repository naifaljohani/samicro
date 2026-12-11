# samicro

Schematic and PCB layout for **Smicro (version 3)**, a USB development board built around the Microchip **PIC18F4550** microcontroller. Designed in [DipTrace](https://diptrace.com/).

The board is made for exploring the features of the PIC18 family, including its built-in USB.

<img src="images/samicro-3d.png" alt="3D render of the SAmicro board" width="400"> <img src="images/samicro-pcbs.jpg" alt="Manufactured SAmicro PCBs, one assembled and one bare" width="280">

## Files

| File | Description |
|------|-------------|
| `smicro_version3.dch` | Schematic |
| `Smicro_version3.dip` | PCB layout |

Open both with DipTrace (Schematic Capture and PCB Layout respectively).

## Main components

- **MCU:** PIC18F4550, TQFP-44 package, with a 20 MHz HC-49/U crystal
- **USB:** USB 2.0 connector wired to the PIC's built-in USB (D+/D−), with optional varistor ESD protection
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

Licensed under [CERN-OHL-P-2.0](LICENSE).
