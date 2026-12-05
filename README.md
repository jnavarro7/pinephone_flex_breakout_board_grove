# PinePhone Flex Breakout Board Grove Version

Flex PCB breakout board for the PinePhone from Pine64 with Grove header connectivity.

![Board Top](./pictures/board_top.jpeg)
![Board Bottom](./pictures/board_bottom.jpeg)
![Tc Flex](./pictures/tc_flex.jpeg)

## Overview

The PinePhone is a smart phone that supports major Linux for mobile distributions. [Pine64 - PinePhone](https://www.pine64.org/pinephone/)

This project provides a flex breakout board that exposes power and I²C port on the pogo pins of the PinePhone onto a 4-pin Grove female header, making it easy to interface with external modules.

### Based On

This project is based on the original [PinePhone Flex Breakout Board](https://github.com/jnavarro7/pinephone_flex_breakout_board) and can be purchased from [Pine64](https://pine64.com/product/pinephone-flex-break-out-board/).

## Pogo Pins

The PinePhone exposes power, an interrupt pin, and I²C port via a set of 6 pogo pins that stick out on the back.

![Pogo Pins](./pictures/pogopins.JPG)

### Grove Female Header Version

The schematic from Pine64 is not very clear and does not state which I²C pin is which, so this is still to be confirmed. Once I know which pin is DATA and which is CLK, I will update the design with proper labeling.

![Pogo Pins Layout](./pictures/layout_grove.jpeg)

## Pinout

| Signal | Description | Connection |
|--------|-------------|------------|
| Power | VCC (3.3V) | Grove female header pin 1 |
| Ground | GND | Grove female header pin 2 |
| I²C SDA | Data | Grove female header pin 3 |
| I²C SCL | Clock | Grove female header pin 4 |

## Mounting Instructions

The flex board is meant to be mounted with screws using the ones already available in the PinePhone, but longer screws will be needed for better attachment. Pine64 sells these along with other versions of the flex breakout board.

![Flex Boards](./pictures/flex_boards.JPG)
![Positioning on Back](./pictures/flex_positioning.JPG)
![Board Sticking Out](./pictures/flex_outside.JPG)

## Design Tools

The design was created using [DipTrace](https://diptrace.com). Remember to order it as a **Flex Board**.

## Order from OSHPark

[Order from OSH Park](https://oshpark.com/shared_projects/7gIMIkNa)

![OSH Park Badge](https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png)

## EDA Tools

- **DipTrace** — Designed and exported using DipTrace open-source EDA suite

## License

Released under the Creative Commons Attribution 3.0 Unported License: https://creativecommons.org/licenses/by/3.0/
