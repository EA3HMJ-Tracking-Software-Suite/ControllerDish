> [!NOTE]
> **New: ControllerDish firmware 6.x - continuous tracking / Nuevo: firmware 6.x - seguimiento continuo**
>
> Firmware 6.x (**ControllerDishTrack**) is a change of approach in the controller. Instead of moving in steps and waiting for the object to move away, each axis now runs a **1 ms speed loop that follows the object continuously**, with the same DriverDish software and the same Modbus map. Tracking error drops to the **thousandths of a degree** on worm-gear slew drives: see the [measured results](#measured-results).
>
> El firmware 6.x es un cambio de planteamiento en el controlador: cada eje sigue al objeto de forma continua con un lazo de velocidad de 1 ms, sin cambios en DriverDish. **[Download / Descargar](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases/latest)**

> [!IMPORTANT]
> **Bug reports and proposals / Errores y propuestas**
>
> - **Report a problem / Informar de un problema:** use the **[Bug Report Form](https://docs.google.com/forms/d/e/1FAIpQLSeziFVQvGoITdWjqzEJbjLdb-zfMSYb1OGPp3MW6a8Ecp-KSQ/viewform)**.
> - **Suggest an improvement or propose a new idea / Sugerir una mejora o proponer una idea:** use the **[Ideas and Improvements Form](https://docs.google.com/forms/d/e/1FAIpQLSeNmvvk4FHJZaDxr2Vs2hsYB6KJVRqpH_RCluL7Kdtbl0Fcug/viewform)**.
>
> No GitHub account is required. Proposals are reviewed before being published in [GitHub Discussions](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/discussions). / No es necesaria una cuenta de GitHub. Las propuestas se revisan antes de publicarse en GitHub Discussions.

# ControllerDish

ControllerDish is the embedded hardware and firmware responsible for moving and monitoring a two-axis antenna system. It controls the azimuth and elevation motors, reads the corresponding position sensors, applies movement and safety limits, and communicates with [DriverDish](https://github.com/EA3HMJ-Tracking-Software-Suite/DriverDish).

The current firmware is **ControllerDishTrack 6.x**, which follows a moving object continuously instead of in steps. See [Firmware 6.x - ControllerDishTrack](#firmware-6x---controllerdishtrack).

![ControllerDish](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/assets/2368602/59209ca7-eb7c-49db-aca0-ce0e430feea9)

## AI technical support / Soporte tecnico con IA

> [!TIP]
> [Ask about ControllerDish ->](https://ea3hmj-support-assistant.qlfecv.chatgpt.site/?product=ControllerDish) / [Pregunta sobre ControllerDish ->](https://ea3hmj-support-assistant.qlfecv.chatgpt.site/?product=ControllerDish)

## Issues and contributions

Because of the complexity of the project and its wide range of possible controllers, motors, sensors, communications, and mechanical configurations, GitHub Issues and Pull Requests are used to manage ControllerDish development more effectively.

- Use the [Bug Report Form](https://docs.google.com/forms/d/e/1FAIpQLSeziFVQvGoITdWjqzEJbjLdb-zfMSYb1OGPp3MW6a8Ecp-KSQ/viewform) to report one bug at a time. Include firmware, hardware and Windows versions, wiring or communication details, reproduction steps, logs, and screenshots when available. Reports are reviewed before an Issue is created.
- Use the [Ideas and Improvements Form](https://docs.google.com/forms/d/e/1FAIpQLSeNmvvk4FHJZaDxr2Vs2hsYB6KJVRqpH_RCluL7Kdtbl0Fcug/viewform) for feature suggestions and new ideas. Proposals are reviewed before being published in [Discussions](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/discussions).
- Use [Pull Requests](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/pulls) for focused firmware, hardware-documentation, or general documentation changes. Explain the reason for the change, link the related Issue, and describe how it was tested.
- Read the complete [contribution guide](CONTRIBUTING.md) before submitting a report or change.

## Control features

- Independent closed-loop control of the azimuth and elevation axes.
- Continuous position feedback from absolute encoders and inclinometers using Modbus RTU at 115200 bps.
- Separate outputs for azimuth and elevation motor drivers.
- Communication with DriverDish over RS-485; hardware 2.3 can alternatively use Ethernet and Modbus TCP.
- Configurable motion range and pointing limits.
- Continuous tracking (firmware 6.x): a 1 ms speed loop per axis follows the object smoothly, deducing its speed from the regular `Position` writes sent by DriverDish.
- Controlled acceleration, speed, approach, and stopping of both axes in gotos.
- Continuous controller, position, movement, and communication status reporting.
- Safety stop control and support for hardware limit switches on compatible versions.
- Emergency stow input on supported hardware, allowing the antenna to move to a predefined safe position.
- Motor current monitoring on supported DC-motor versions.
- Support for 5 V and 12 V position sensors.

## Important requirement for hardware 2.x

> [!IMPORTANT]
> ControllerDish hardware **2.x requires an ESP32-S3 DevKitC fitted with an ESP32-S3-N16R8 module**. The N16R8 memory configuration is an essential hardware requirement; do not substitute it with a lower-memory or different ESP32-S3 variant.

Hardware 2.x uses firmware built specifically for the ESP32-S3 platform and is not a drop-in firmware replacement for the ESP32 hardware used by other ControllerDish board families.

## Recommended hardware for new projects

> [!TIP]
> Use **ControllerDish hardware 2.3** for all new projects. It is the current recommended design and supports both RS-485/Modbus RTU and Ethernet/Modbus TCP communication.

For installations that use AC motors and variable-frequency drives, use hardware 2.x together with the dedicated ControllerDish VFD interface module.

## Hardware version comparison

The hardware families are alternatives designed for different power and motor-control requirements. A higher family number does not necessarily replace every earlier design.

| Hardware | Status and purpose | Motor control | Power | Safety, sensing, and communication |
| --- | --- | --- | --- | --- |
| **1.0-1.3** | Obsolete early designs | DC motors | Version-dependent | Superseded by later 1.x boards |
| **1.4** | Active DC-motor design | Previous driver or XY-160D; supports the XY-160D motor brake | 12 V input with onboard 24 V step-up converter | RS-485 communication, position sensors, remote controller, and automatic motor-driver detection in compatible firmware |
| **1.5** | Active flexible DC-motor design | Two IBT-2 H-bridge drivers; each motor can use a separate supply and is monitored independently | Direct 12 V or 24 V input; no onboard voltage step-up | RS-485, position sensors, motor-current monitoring, and auxiliary controller bus |
| **2.0** | ESP32-S3 DC-motor platform | Two IBT-2 H-bridge drivers | 12 V or 24 V; motors may use different supply voltages | Requires **ESP32-S3-N16R8**; four mechanical or electronic limit-switch inputs and improved motor current/voltage monitoring |
| **2.1** | Evolution of 2.0 | Same as 2.0 | Same as 2.0 | Adds an emergency stow input |
| **2.2** | Environmental monitoring version | Same as 2.1 | Same as 2.1 | Adds onboard temperature, humidity, and pressure monitoring through an AHT20/BME280 module; includes auxiliary Modbus RTU connection |
| **2.3** | Network-enabled 2.x version | Same as 2.2 | Same as 2.2 | Selectable RS-485/Modbus RTU or W5500 Ethernet/Modbus TCP connection; removes the auxiliary RS-485 module |
| **3.x** | **Discontinued** | Former integrated VFD-control design | - | Replaced by hardware 2.x used with the dedicated ControllerDish VFD interface module; not recommended for new projects |

## Version 2.x capabilities

The 2.x family is the current ESP32-S3-based DC-motor controller platform. Depending on the board revision, it provides:

- 12 V or 24 V DC controller supply.
- Independent supply voltage for each DC motor.
- Two IBT-2 H-bridge motor drivers.
- Four opto-isolated limit-switch inputs: minimum and maximum for each axis.
- Independent current and voltage monitoring for both motors.
- Absolute azimuth and elevation sensors over Modbus RTU.
- Emergency stow input from version 2.1 onward.
- Temperature, pressure, and humidity monitoring from version 2.2 onward.
- RS-485/Modbus RTU or Ethernet/Modbus TCP host communication on version 2.3.

## Firmware compatibility

> [!WARNING]
> Hardware 1.x and 2.x use different firmware builds. The firmware packages are **not interchangeable**. Always select the package that matches the ControllerDish hardware family and its ESP32 module.

Every release provides two separate firmware packages. The `vX.Y` part of the filename represents the release version, so always download both the hardware-specific package and version from the latest release:

| Firmware package (6.x) | ControllerDish hardware | Required ESP32 module |
| --- | --- | --- |
| `ControllerDishTrack_Hv1_Update_vX.Y.zip` | Hardware **1.x** | **ESP32-DEVKITC-32D** |
| `ControllerDishTrack_Hv2_Update_vX.Y.zip` | Hardware **2.x** | **ESP32-S3 DevKitC with ESP32-S3-N16R8** |

Download the appropriate package from the [latest ControllerDish release](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases/latest). Firmware 5.x packages (`ControllerDishModBusTCP_Hv1/Hv2_Update_v5.x.zip`) remain available in the [earlier releases](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases).

## Firmware 6.x - ControllerDishTrack

Firmware 6.x replaces the two fixed speeds of 5.x with a **speed loop that runs every millisecond on each axis**. With 5.x, an axis following an object moved, stopped inside `Precision` and waited for the object to move away, so tracking was a series of small jumps. With 6.x the axis follows the object continuously.

- **No change on the PC.** DriverDish keeps writing `Position` as before. The board fits a line to the writes of the last 3 seconds, measured with its own clock, takes the object speed from it and moves the motor to follow a continuous setpoint.
- **Goto or tracking is decided by the board.** A single write, or one more than 3 s after the previous one, is a goto that stops at the point (as in 5.x). Regular writes of a moving object are tracked continuously. A write more than 0.01 degrees away from the line (offset change, scan point) is a step: goto to the new point and tracking again.
- **Bursts at low speed.** The Sun, the Moon and deep-space probes move much slower than the minimum motor speed, so the motor runs in short bursts at `PWMlowSpeed`, spaced according to the required speed. Gain (`TrackKp`) and integral (`TrackKi`) correct the remaining error.
- **Tuning per installation.** The loop needs to know each axis: which PWM moves it, its real speeds and the sensor delay. ControllerDishTool 1.4 sets this up with drive presets, an automatic measurement (**Auto setup**) and a speed calibration.
- **Tracking monitor.** Firmware 6.4 keeps a sample buffer (Modbus ID 6, 50 samples per second with the board clock) that ControllerDishTool reads to plot and record the tracking error, also over RS-485.
- **Same Modbus map.** IDs 1 to 5 and 11 to 14 are unchanged; IDs 2 and 3 add the loop registers (54 to 76) and ID 6 the sample buffer.

### Measured results

Two installations with an 18-bit optical encoder in azimuth and a SOLAR-360 Modbus inclinometer in elevation (filter 0.5 Hz), tracking a deep-space probe with firmware 6.4 and the values of the ControllerDishTool presets. Error is setpoint minus position, in degrees.

| Slew drive | Axis | Mean error | RMS error | Motor on |
| --- | --- | --- | --- | --- |
| **SVH7** (7", SVH7-71-60-RC-24H30100, 71:1 / 60:1) | Azimuth | +0.0002 | 0.0006 | 50-66 % |
| | Elevation | +0.0001 | 0.0010 | 5-10 % |
| **SDD3** (3", SDD3-62-RC-24H3033, 62:1) | Azimuth | +0.0003 | 0.0005 | 45 % |
| | Elevation | -0.0001 | 0.0008 | 20 % |

For reference, the catalog precision (backlash) of both slew drives is 0.17 to 0.2 degrees. The remaining scatter in elevation is the SOLAR-360 noise (0.001 degree resolution), not the loop.

The ControllerDishTool **Tracking Monitor** records the tracking from the board sample buffer and draws the full picture of each recording: per axis, the error with its 10 s moving average, mean, RMS and statistics; the target speed against `SpeedLow`; and the motor-on time in each direction.

![Tracking recording on the SVH7 drawn by ControllerDishTool](doc/images/tracking_graph_svh7.png)

*SVH7 tracking a deep-space probe with firmware 6.4. Left azimuth, right elevation. Top: error (degrees) with statistics, Kp, Ki and PWM. Middle: target speed (millidegrees/s) and SpeedLow. Bottom: motor on (% of 10 s), CW/UP and CCW/DOWN.*

> [!IMPORTANT]
> After updating from 5.x, tune each axis with ControllerDishTool before tracking: load the preset of the slew drive (or the closest one), run **Auto setup** on each axis and check the result with the **Tracking Monitor**. The full procedure is in the ControllerDishTool manual.

## Configurable Modbus encoders - firmware 5.x and later

ControllerDish firmware **5.x and later** is not limited to the predefined encoder models. It can use any compatible Modbus RTU encoder by defining a CUSTOM encoder profile with **ControllerDishTool**.

ControllerDishTool connects through Modbus RTU or Modbus TCP and writes the encoder parameters used by the firmware for each axis:

- Modbus register containing the raw position.
- Raw data format: signed or unsigned 16-bit or 32-bit integer.
- Encoder resolution and single-turn/multiturn relationship for azimuth.
- Subtraction, multiplication, and division factors for elevation.
- Controller offset for final mechanical-zero alignment.

For a CUSTOM elevation encoder, the firmware calculates the position using:

```text
position = (raw - EncoderSubtract) * EncoderMul / EncoderDiv
```

The azimuth CUSTOM profile uses the configured bit resolution and turn/multiturn parameters, followed by the controller offset. This makes it possible to adapt the position calculation to the register layout and scale used by the installed Modbus encoder.

> [!IMPORTANT]
> Configure the encoder's own Modbus address, baud rate, and other device-specific settings separately. After changing a profile, read the position again and verify it against a known mechanical reference before enabling antenna movement.

## ControllerDishTool

[Download ControllerDishTool](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases/latest/download/ControllerDishTool.zip)

ControllerDishTool is the maintenance and configuration utility for ControllerDish firmware 5.x and later. No Python or command-line tools are needed. It provides:

- Firmware updates over Ethernet, RS-485, or the ESP32 USB service port.
- Hardware-package validation to prevent loading HV1 firmware on HV2 hardware or vice versa.
- Encoder type and CUSTOM position-calculation configuration.
- Position and raw encoder-value monitoring without commanding movement.
- **Axis Configuration** (firmware 6.x): every loop parameter with live write and read-back, drive presets for the SVH7 and SDD3 slew drives, **Auto setup** (measures breakaway PWM, real speeds, sensor delay and play, and proposes the values), **Calibrate speeds**, and the SOLAR-360 filter.
- **Tracking Monitor** (firmware 6.4 and later): live setpoint-minus-position graphs and statistics for both axes, recording to CSV and a full graph of each recording.
- Optional board tests for commissioning and service diagnostics.

The ZIP includes the application, required libraries, `Sensors.txt`, `Presets.txt`, `esptool.exe`, the changelog and a `docs` folder with the **ControllerDishTool 1.4 manual in English and Spanish** (firmware update, encoder configuration including CUSTOM encoders, axis tuning and tracking check) and the firmware reference documents (Modbus map, tracking interface and serial update protocol).

## Discontinued hardware 3.x

Hardware 3.x is discontinued and should only be considered legacy hardware. It has been replaced by the more flexible hardware 2.x platform combined with the dedicated ControllerDish VFD interface module for AC motor installations.

## Hardware images

![ControllerDish hardware](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/assets/2368602/49b585de-e610-4bf3-919c-1cef5de5cedc)

![ControllerDish installation](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/assets/2368602/13db4524-f177-49c3-b8c2-e037525d85ba)

![ControllerDish enclosure](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/assets/2368602/962cf09a-86fe-4725-a146-1549264fb762)

## Documentation

- [Dish Controller v1.2 - English](doc/Dish%20Controller%20v2%20ENG.pdf)
- [Dish Controller v1.4 - English](doc/Dish%20Controller%20v4%20ENG.pdf)
- [Dish Controller v1.5 - English](doc/Dish%20Controller%20v5%20ENG.pdf)
- [Dish Controller v2.2 - Spanish](doc/Dish%20Controller%20V2.2%20ESP.pdf)
- [ControllerDish 2.2 connections - Spanish](doc/Conexiones%20hardware%202.2%20V1.0%20ESP.pdf)
- [Dish Controller v2.3 - Spanish](doc/Dish%20Controller%20V2.3%20ESP.pdf)
- ControllerDishTool 1.4 manual, English and Spanish: firmware update, encoder configuration and tuning of firmware 6.x. Included in the `docs` folder of [ControllerDishTool.zip](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases/latest/download/ControllerDishTool.zip).

## Releases and downloads

- [All releases](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases)
- [Latest release](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases/latest)
- [ControllerDishTool](https://github.com/EA3HMJ-Tracking-Software-Suite/ControllerDish/releases/latest/download/ControllerDishTool.zip)

## Disclaimer

ControllerDish is an amateur antenna tracking system intended for EME, radio astronomy, amateur DSN, and related applications. Building and operating it requires advanced electronics, electrical, mechanical, and software skills.

All firmware, source code, schematics, and related materials are provided **as is**, without any express or implied warranty. The author cannot provide individual support and shall not be liable for equipment damage, data loss, personal injury, or any other consequences arising from the construction or use of this system.
