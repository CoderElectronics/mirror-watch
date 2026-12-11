# Mirror Watch

My quirky and modern scratch-designed Reflective LCD smartwatch. Designed as a hybrid having the style and lack of luminance of a classic watch but with modern features and functionality. Battery life is the biggest priority, with the realistic goal being >1 month on a charge.

<p align="center">
  <img src=".images/angle.png" width="60%" alt="">
</p>
<p align="center">
  <img src=".images/top.png" width="17.2%" alt="">
  <img src=".images/pcb.png" width="27%" alt="">
  <img src=".images/layout.png" width="17.2%" alt="">
</p>

# Other repos
This repo has all the hardware design files, including case CAD and PCBA sources, but for the rest of the project check all my other related repos out:

[Renode Hardware CI simulation of this board](https://github.com/CoderElectronics/mirror-watch-renode)<br>
[mirror-OS Firmware](https://github.com/CoderElectronics/mirror-os)<br>
[mirror-OS Desktop Companion](https://github.com/CoderElectronics/mirror-companion)<br>
[mirror-OS App Template](https://github.com/CoderElectronics/tick-app-template)<br>
[mirror-OS App Engine FFI](https://github.com/CoderElectronics/tick-headers)

## Repo layout

| Path | Contents |
| --- | --- |
| `./` | KiCAD 10 Project for the Rev 1 watch PCBA. |
| `breakout-boards/` | Breakout board KiCAD projects for different critical watch components. |
| `case-cad/` | Fusion 360 Files and STEP exports for the machined case and assembly. |

## Key PCB Specs

4-layer 0.6mm PCB with epoxy filled and capped vias, and single-sided assembly. Tons of sensors and power-gating electronics crammed into this board, and everything has been fabbed and tested to work!

| Ref | Part | Manufacturer | Role / Description |
| --- | --- | --- | --- |
| `U2` | `ANNA-B402-00B` | u-blox | BLE 5.1 / 802.15.4 SiP MCU module (Nordic nRF52833, 64 MHz Cortex-M4F, 512 KB Flash, 128 KB RAM, integrated antenna) |
| `U1` | `NPM1100-QDAB-R7` | Nordic Semiconductor | Li-Ion/LiPo battery charger and buck DC-DC PMIC |
| `U8` | `MAX17048G+T10` | Analog Devices (Maxim) | 1-cell Li-Ion/LiPo battery fuel gauge (I2C) |
| `U10` | `MX25R6435FZAIH0` | Macronix | 64 Mbit (8 MB) ultra-low-power Quad-SPI NOR Flash |
| `U11` | `RV-3028-C7` | Micro Crystal | Ultra-low-power Real-Time Clock (RTC) module with 32.768 kHz clock output (I2C) |
| `U5` | `LSM6DSO32TR` | STMicroelectronics | 6-axis IMU — accelerometer, gyroscope, and temperature sensor (I2C/SPI) |
| `U12` | `BMP581` | Bosch Sensortec | Barometric pressure and altimeter sensor (I2C) |
| `U7` | `DRV2605LDGSR` | Texas Instruments | LRA/ERM haptic driver with waveform library and auto-resonance tracking (I2C) |
| `U9` | `VG0825001U` | Vybronics | 8 mm Z-axis Linear Resonant Actuator (LRA) coin vibration motor (wired to `HM+`/`HM-` pads `J16`/`J17`) |
| `U6` | `LS013B7DH03` | Sharp | 1.28" 128×128 monochrome Reflective Memory LCD (mounted on `B.Cu`, connected via `J2`) |

<p align="center">
  <img src=".images/itsreal.gif" width="60%" alt="">
</p>
