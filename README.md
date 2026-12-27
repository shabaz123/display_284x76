# Display\_284x76

This repository contains KiCad files for an 81 x 29 mm circuit board which contains a 284x76 pixel TFT screen, six buttons and a rotary encoder.

![1.00](front-pcb/render-top.png)

The interface is via either a 20-pin DIL header, or 20-way 1mm-pitch flat flex cable (FFC), to any microcontroller of choice.

![1.00](front-pcb/render-underside.png)

The board requires a 5V supply (4.4V to 5.5V should work) at 20 mA for the backlight driver, and a 3.3V 20mA supply for the TFT driver. All signals (SPI and the PWM input) use 3.3V logic levels.

The TFT is part code ER-TFT2.25-1 from BuyDisplay. It contains a ST7789P3 display controller.

# Circuit Diagram

![1.00](front-pcb/front-pcb-schematic.png)

# PCB Files

[Click here to download the PCB Files for sending to a PCB manufacturer](https://raw.githubusercontent.com/shabaz123/display_284x76/main/front-pcb/export-gerbers-front-pcb-tft-rev1_1.zip)

If you're using a Hammond 1593W enclosure, then you may also want a PCB that contains a window for the TFT and holes for the buttons. [Click here for the external panel files for sending to a PCB manufacturer](https://raw.githubusercontent.com/shabaz123/display_284x76/main/front-panel/external_front_panel_gerbers_rev1_1.zip). See the **Enclosure** section below to see what this PCB looks like.

# Pinout

Both the 20-way DIL header and the 20-way FFC connector have the same pinout:

<!-- info: table: widths="13% 87%" -->

| Pin | Description         |
| :-- | :------------------ |
| 1   | GND                 |
| 2   | 5V Input (4.4-5.5V) |
| 3   | SW6'                |
| 4   | SW6                 |
| 5   | SW1                 |
| 6   | SW2                 |
| 7   | SW3                 |
| 8   | SW4                 |
| 9   | SW5                 |
| 10  | ENC\_SW             |
| 11  | ENC\_B              |
| 12  | ENC\_A              |
| 13  | \*TFT\_CS           |
| 14  | TFT\_SCLK           |
| 15  | TFT\_MOSI           |
| 16  | LED\_PWM            |
| 17  | \*TFT\_RESET        |
| 18  | TFT\_D/\*C          |
| 19  | 3.3V Input          |
| 20  | GND                 |

# Enclosure

A possible enclosure is Hammond 1593W. See the front-panel folder for a KiCad project for this example front panel:

![1.00](front-panel/render-top1_1.png)

M2 spacers of height 6 mm should be suitable for attaching to the display board. 
The button holes are 5.2 mm diameter, which is suitable for "A30 button caps" which are 4.6 mm diameter and intended for B3F-1050 tact switches with a 2.4x2.4 mm square actuator. If you're using different buttons or caps, then you'll likely need to modify the holes in the KiCad files.

# Parts List

<!-- info: table: widths="11% 10% 21% 58%" -->

| Ref     | Qty | Value          | Description                                      |
| :------ | :-- | :------------- | :----------------------------------------------- |
| C1, C2  | 2   | 10n            | Capacitor 0805                                   |
| C3      | 1   | 10u 10V        | Capacitor Tant Case B                            |
| C4-C6   | 3   | 10u 10V        | Capacitor 0805 X7R                               |
| R1-R4   | 4   | 10k            | Resistor 0805                                    |
| R5      | 1   | 47k            | Resistor 0805                                    |
| R6      | 1   | 1k             | Resistor 0805                                    |
| R7      | 1   | 100k           | Resistor 0805                                    |
| R8      | 1   | 20k            | Resistor 0805                                    |
| R9      | 1   | 10R            | Resistor 0805                                    |
| L1      | 1   | 2.2uH          | Inductor 4x4mm 2A 50 mOhm: YNR4026-2R2M          |
| U3      | 1   | TLV62569DBV    | Buck Regulator SOT-23-5                          |
| FB1     | 1   | BLM21AG121SH1D | Ferrite Bead 0805                                |
| ENC1    | 1   | ENC12E         | Rotary Encoder                                   |
| SW1-SW6 | 6   | B3F-1050       | 6x6 B3F or Kailh Mute or E-Switch 5.8x5.8 or 7x7 |
| LCD1    | 1   | ER-TFT2.25-1   | 76x284 ST7789P3 TFT LCD Screen                   |
| LCDCONN | 1   | FFC2B16-08-T   | FPC Top Contact SHOU HAN 0.5-8P CTSJ-H2.0 119    | 
| J1      | 1   | FFC3B11-20-T   | FPC Top Contact GCT 1.0-20P 1mm 20way            |
| FLEX    | 1   | 20-way REVERSE | Reverse-contact 1mm FFC e.g. JS10B-20P-050-4-8   |
| N/A     | 3   | M2 x 6mm       | Threaded Hex Spacer 6mm height                   |
| N/A     | 6   | Black M2 x 5mm | Black M2 5mm screw or 6mm and fibre washers      |
| N/A     | 1   | Adhesive Foam  | 3.6 mm thick foam for LCD                        |

NOTE: The screws are specified black if the front panel is black, since they are visible.
