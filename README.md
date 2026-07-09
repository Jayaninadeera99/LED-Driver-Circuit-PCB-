# LED-Driver-Circuit-PCB
# AL8805 LED Driver

A compact, single-channel constant-current LED driver board built around the 
**AL8805W5-7** buck-mode LED driver IC. Designed in EasyEDA for driving a 
single high-power LED string from a DC input supply.

## Overview
This board converts an input DC voltage into a regulated constant current 
suitable for driving LEDs, using the AL8805's internal switch and hysteretic 
current-control loop. The design uses a minimal external component count 
while maintaining good output current stability.

## Key Components
| Ref | Part | Function |
|-----|------|----------|
| U1  | AL8805W5-7 | Buck-mode constant-current LED driver IC |
| L1  | 33µH inductor | Energy storage / output current smoothing |
| D1  | DSK24 (Schottky) | Freewheeling diode for buck topology |
| R1  | 300 mΩ | Current-sense resistor (sets LED current) |
| C1, C2 | 10 µF | Input/output decoupling capacitors |
| H1  | 2-pin header | Power input (VIN, GND) |
| H2  | 3-pin header | LED output / control (LED, GND, CTRL) |

## Features
- Simple 2-layer, low component-count buck LED driver
- Adjustable LED current via sense resistor (R1)
- CTRL pin available for PWM dimming
- Screw/pin header connectors for easy field wiring

## Files
- `Schematic1.pdf` — Full schematic (EasyEDA export)

## Status
Version 1.0 — initial schematic release.
