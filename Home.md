# Pounder

A 2-channel [Pound Drever Hall](https://en.wikipedia.org/wiki/Pound–Drever–Hall_technique) (PDH) lock generator.

Design files (schematics, PCB layouts, BOMs) can be found at [Pounder/releases](https://github.com/sinara-hw/Pounder/releases).

## Overview

This is a daughter card that stacks on top of [Stabilizer](https://github.com/sinara-hw/Stabilizer/wiki). 

Firmware for initial hardware testing is [here](https://github.com/quartiq/pounder-bringup).  This will eventually be integrated into the main [Stabilizer firmware](https://github.com/quartiq/stabilizer).

It is based on the 4-ch [AD9959](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9959.pdf) DDS (500MSPS, 10-bit) and is designed to operate at 1-200 MHz.

