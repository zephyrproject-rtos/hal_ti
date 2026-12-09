# Simplelink LPF3

This folder contains the low-level support required from the
Simplelink LPF3 SDK.

### Version

The current version of simplelink_lpf3 is based on
[Simplelink LPF3 8.20.00](https://www.ti.com/tool/download/SIMPLELINK-LOWPOWER-F3-SDK/).

Specifically, the following components have been used:
- Core SDK 8.10.01.04
- RCL 8.20.01.04

## Contents

The folder-structure herein reflects the folder-structure in the
Simplelink SDK. All files required to support Zephyr have been copied
manually from the Simplelink SDK.

The Zephyr integration (build files, linker fragments and the DPL port)
is maintained in the Zephyr tree under `modules/hal_ti/simplelink_lpf3`.
Adding, removing or renaming source files here requires a matching
change there.

When updating to a new SDK, a comparison of the files in the 'devices'
and 'drivers' directories should be performed to pick up any new changes.
