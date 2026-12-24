# INAV Port for the WeAct STM32H743 Development Board

An independent hardware target port of [INAV](https://github.com/iNavFlight/inav) for the **WeAct STM32H743 development board**.

This repository contains the board-specific configuration and source changes required to build INAV firmware for the WeAct H743 platform. The port was compiled, and the resulting firmware was tested on the target hardware by the client.

> **Project status:** The firmware compiled successfully and the client reported that the firmware was tested on the target hardware. This is not a claim of exhaustive validation of every peripheral, flight mode, hardware revision, or operating condition.

## 1. Project overview

The objective was to adapt INAV to the WeAct STM32H743 development board by defining its hardware resources and configuring the target for the board's electrical and peripheral layout.

The work included:

- Creating and configuring an INAV target for the STM32H743 platform.
- Configuring the board's 25 MHz external high-speed oscillator (HSE).
- Defining SPI and I²C peripheral resources.
- Mapping UARTs and PWM outputs to the board's GPIO pins.
- Configuring ADC inputs and auxiliary hardware resources.
- Enabling and configuring the relevant sensor and navigation interfaces.
- Resolving build and target-configuration issues.
- Compiling the firmware and handing it over for hardware testing.

## 2. Hardware and pin mapping

**Development board:** WeAct STM32H743 development board  
**Microcontroller:** STM32H743  
**External oscillator:** 25 MHz HSE

The following mappings are transcribed from the project's general schematic and pinout reference supplied with this repository. GPIO names are retained in the reference's notation.

### UART

| UART | TX | RX |
|---|---|---|
| UART 1 | A9 | A10 |
| UART 2 | D5 | D6 |
| UART 3 | D8 | D9 |
| UART 4 | B9 | B8 |
| UART 6 | C6 | C7 |
| UART 7 | E8 | E7 |
| UART 8 | E1 | E0 |

### PWM outputs

| Output | MCU pin |
|---|---|
| S1 | B0 |
| S2 | B1 |
| S3 | A0 |
| S4 | A1 |
| S5 | A2 |
| S6 | A3 |
| S7 | D12 |
| S8 | D13 |
| S9 | D14 |
| S10 | D15 |
| S11 | E5 |
| S12 | E6 |

### IMU — SPI

| Signal | MCU pin |
|---|---|
| CLK / SCK | B13 |
| MOSI | B15 |
| MISO | B14 |
| CS | B12 |

### Barometer, temperature and pitot interface

| Signal | MCU pin |
|---|---|
| SCL | B10 |
| SDA | B11 |

### Magnetometer and ToF interface

| Signal | MCU pin |
|---|---|
| SCL | B6 |
| SDA | B7 |

### ADC inputs

<caption>Reference specifies a maximum input voltage of 3.3 V.</caption>

| Function | MCU pin |
|---|---|
| VBAT | C0 |
| CURRENT | C1 |
| RSSI | C5 |
| AIRSPEED | C4 |

### Other resources

| Function | MCU pin |
|---|---|
| LED | A8 |
| BEEPER | A15 |

For the complete visual pinout, refer to the general schematic and pinout reference included with the project documentation. Verify the actual board revision and electrical connections before using these mappings.

## 3. Development worklog

This section records the engineering work undertaken during the port. It distinguishes implementation and build milestones from the scope of hardware validation reported by the client.

### Hardware target adaptation

- Based the target on the **WeAct STM32H743 development board**.
- Configured the target for the STM32H743 microcontroller.
- Set up the 25 MHz external oscillator configuration.
- Defined the board's SPI interface for the IMU.
- Configured the I²C interfaces used by the barometer/temperature/pitot and magnetometer/ToF connections.
- Mapped the available UARTs, PWM outputs, ADC channels, LED, and beeper according to the supplied pinout reference.

### Build and debugging

- Iterated through target configuration and firmware compilation.
- Investigated a missing `USE_SPI` feature definition that prevented the intended SPI functionality from being enabled in the target configuration.
- Addressed a GPS-related issue encountered during a clean build.
- Continued build verification until the target firmware compiled successfully.

### Firmware handover and testing

- Produced the compiled firmware image.
- Supplied the firmware for testing on the target hardware.
- The client reported that the firmware was tested successfully.

**Validation boundary:** The successful compilation and client-reported hardware test are recorded as such. This repository does not claim that every peripheral, sensor variant, flight mode, failsafe condition, or flight envelope has undergone exhaustive independent validation.

## 4. Building and flashing

Build the firmware using the toolchain and build procedure appropriate to the INAV source revision included in this repository.

General workflow:

1. Check out the source revision used for this port.
2. Install the toolchain and dependencies required by that INAV revision.
3. Confirm that the WeAct STM32H743 target is available in the source tree.
4. Perform a clean build for the target.
5. Check the build output and generated firmware artifact.
6. Verify the board revision and flashing method before programming the device.

INAV build procedures can change between revisions. Use the instructions corresponding to the exact source revision in this repository.

Before any powered motor test, remove propellers. After flashing, independently verify sensor detection and orientation, receiver input, motor-output mapping, serial-port assignments, GNSS reception, and failsafe behaviour in a controlled environment.

## 5. Safety, disclaimer and conditions of use

**Read and understand these conditions before installing, modifying, redistributing, or using this firmware.**

The following conditions are based on the project's supplied *Disclaimer, Safety and Licensing Conditions* reference:

1. The firmware is provided strictly **“AS IS”** and without any warranty or guarantee, whether express or implied, regarding its functionality, reliability, performance, compatibility, or suitability for any particular purpose.
2. The developer and individual who ported and supplied this firmware shall not be held responsible or liable, to the maximum extent permitted by applicable law, for any consequences arising from its installation, modification, or use, including hardware damage, equipment failure, property damage, personal injury, flight incidents, or financial losses.
3. The user assumes full responsibility for the installation, configuration, testing, and operation of the firmware, including conducting appropriate safety checks and ensuring compliance with all applicable laws, aviation regulations, and operational requirements.
4. This firmware must not be used in any operation where its failure could create an unacceptable safety risk without appropriate independent validation and safeguards.
5. Any subsequent modification, redistribution, or distribution of this firmware or derivative works must strictly comply with the original INAV licensing terms, including the applicable **GNU General Public License version 3 (GPL-3.0)** obligations. No modification or redistribution may remove or circumvent the rights and conditions granted under the original licence.

**Acknowledgement:** By proceeding with installation or use of this firmware, the recipient confirms acceptance of these conditions and acknowledges responsibility for verifying hardware compatibility and operational safety.

These conditions do not replace or supersede the applicable upstream INAV licence. Preserve the original licence and copyright notices in the source tree.

## 6. Licensing and upstream attribution

This project is an independent hardware adaptation of INAV. INAV and its upstream contributors retain attribution for the upstream firmware and code on which this port is based.

The port is intended to remain open source. Any redistribution of the firmware, modified source, or derivative works must comply with the applicable upstream **GPL-3.0** terms. Retain the upstream licence files and notices, and include all required corresponding source and licence information when distributing binaries.

Refer to the exact licence files in the included INAV source tree for the obligations applicable to that revision. This README is not a substitute for the licence text.

## 7. Contributions and issue reports

Contributions that improve build reproducibility, documentation, hardware compatibility, and peripheral validation are welcome.

When reporting a problem, include:

- The exact board revision.
- The INAV source revision and target name.
- The build command and relevant build output.
- The connected peripherals and sensor variants.
- Relevant wiring details and steps to reproduce the issue.

## 8. Reference document

The repository's accompanying `H7PORT_DISCLAIMER&GENERAL_SCHEMATICS.pdf` contains:

- The project's disclaimer, safety, and licensing conditions (page 1).
- The UART, PWM, IMU, I²C, ADC, LED, and beeper pin mappings (page 2).

---

**Maintainer:** [@mursa1en](https://github.com/mursa1en)  
**Hardware platform:** WeAct STM32H743 development board  
**Firmware:** INAV hardware target port
