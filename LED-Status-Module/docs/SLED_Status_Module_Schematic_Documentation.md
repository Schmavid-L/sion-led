# WS2812B LED Status Module — Schematic Documentation

## Project Status

The schematic currently contains the main electrical sections for a standalone LED status module:

- STM32G031K8Tx LED-module MCU
- I²C communication interface
- 5 V input from the power board
- 3.3 V regulator for the MCU
- 3.3 V to 5 V logic-level translation
- WS2812B LED connection
- SWD programming connector
- Power and signal decoupling capacitors

The design is still in the schematic-development stage. Several connections must be checked before the schematic is considered complete.

## Functional Architecture

The external/master MCU sends high-level LED commands to the LED-module MCU over I²C. The STM32 then creates the WS2812B one-wire data signal locally.

```text
External/master MCU
        │
        │ I²C: SDA, SCL, GND
        ▼
STM32G031K8Tx LED-module MCU
        │
        │ WS_DATA_3V3
        ▼
74AHCT1G125 level shifter
        │
        │ WS_DATA_5V through 330 Ω resistor
        ▼
WS2812B LED
```

The external/master MCU does not generate the WS2812B timing directly. The STM32 handles the LED timing and color control locally.

## Main Components

| Reference | Part | Purpose |
|---|---|---|
| U1 | STM32G031K8Tx | Receives I²C commands and controls the LED |
| U2 | 74AHCT1G125 | Converts the 3.3 V LED data signal to a 5 V logic signal |
| U3 | AP2112K-3.3 | Converts the 5 V input into a 3.3 V MCU supply |
| D1 | WS2812B | Addressable RGB status LED |
| J1 | 4-pin connector | External I²C interface |
| J2 | 4-pin connector | SWD programming/debug interface |
| J3 | 2-pin connector | 5 V power input from the power board |
| R1 | 330 Ω | WS2812B data-line series resistor |
| R2, R3 | 4.7 kΩ | I²C pull-up resistors |

## I²C Interface

The STM32 is intended to operate as an I²C slave. The external/master MCU sends commands to the STM32.

| Signal | STM32 pin/function | J1 connection |
|---|---|---|
| `I2C_SDA` | PB7 / I²C data | J1 pin 1 |
| `I2C_SCL` | PB6 / I²C clock | J1 pin 2 |
| `GND` | Common ground reference | J1 pin 3 |
| `3V3_REF` | Logic-voltage reference | J1 pin 4 |

The I²C lines require pull-up resistors because I²C devices use open-drain outputs:

```text
3V3 ── R2 4.7 kΩ ── I2C_SCL
3V3 ── R3 4.7 kΩ ── I2C_SDA
```

Only one set of pull-ups should be installed on the complete I²C bus. If the external/master board already includes pull-ups, the values and locations should be reviewed to avoid excessive parallel pull-up resistance.

The I²C slave address and bus speed still need to be selected in firmware. A starting bus speed could be 100 kHz, with 400 kHz considered later if required.

## MCU Power and Decoupling

The power board supplies 5 V through J3. U3 regulates this voltage to 3.3 V for the STM32.

```text
J3 +5V_IN → U3 VIN
U3 VOUT → +3V3 → STM32 VDD
J3 GND → common circuit GND
```

U3 connections:

| U3 pin | Connection |
|---|---|
| VIN | `+5V_IN` |
| EN | `+5V_IN` to keep the regulator enabled |
| GND | `GND` |
| VOUT | `+3V3` |
| NC | No connection |

The MCU has:

- `C1 = 0.1 µF` local bypass capacitor
- `C2 = 4.7 µF` bulk capacitor on the 3.3 V rail
- `C3 = 100 nF` reset capacitor at `NRST`

The regulator input and output capacitors should follow the AP2112K datasheet. The current target is approximately `1 µF` on both the input and output.

## WS2812B LED Data Path

The STM32 outputs the LED signal on `PA0`:

```text
STM32 PA0 / WS_DATA_3V3
        │
        ▼
74AHCT1G125 input
        │
74AHCT1G125 output / WS_DATA_5V
        │
330 Ω series resistor R1
        │
WS2812B DIN
```

U2 is powered from `+5V_IN` and shares the same ground as the STM32 and WS2812B. The level shifter is used because the MCU operates at 3.3 V while the LED is powered at 5 V.

The WS2812B power connections are:

- `VDD` → `+5V_IN`
- `VSS/GND` → `GND`
- `DIN` → output of R1
- `DOUT` → `WS_DATA_OUT` for future LED chaining or testing

The LED power rail includes:

- `C5 = 0.1 µF` ceramic capacitor
- `C6 = 100 µF` bulk capacitor
- `C8 = 100 µF` bulk capacitor near the power-input connector

## SWD Programming Connector

J2 currently exposes:

| J2 pin | Signal |
|---|---|
| 1 | `3V3_REF` |
| 2 | `SWDIO` |
| 3 | `SWCLK` |
| 4 | `GND` |

For easier development and reset control, adding `NRST` as a fifth SWD connector pin is recommended if the connector format allows it.

## Reset Circuit

The STM32 reset net is labeled `NRST`. C3 is connected from `NRST` to ground to help control reset behavior during startup.

The reset circuit still needs to be reviewed against the final STM32 datasheet and programming/debug requirements. A reset button or accessible reset test point may also be added.

## Current Open Items

Before finalizing the schematic, check the following:

- Confirm J3 pin 2 is connected to `GND`.
- Confirm the top of the regulator input capacitor C9 is connected to `GND`.
- Confirm the level-shifter bypass capacitor C4 is connected between `+5V_IN` and `GND`.
- Connect the 74AHCT1G125 `/OE` pin to `GND` so the level shifter is always enabled.
- Confirm the I²C pull-ups are connected to the local `3V3` rail.
- Confirm J1 includes a real common-ground connection.
- Confirm the selected MCU footprint matches the final MCU package.
- Decide whether J2 should include `NRST`.
- Confirm whether I²C pull-ups already exist on the master MCU board.
- Add test points for `+5V_IN`, `+3V3`, `GND`, `I2C_SDA`, `I2C_SCL`, `NRST`, and `WS_DATA_5V`.
- Run KiCad Electrical Rules Checker after correcting the remaining unconnected pins.

## Next Steps

1. Correct the remaining unconnected power, capacitor, and level-shifter-enable pins.
2. Verify the STM32 pin assignments in the datasheet and STM32CubeIDE.
3. Select the final PCB footprints and connector types.
4. Add protection components if the I²C or power connections leave the sealed enclosure.
5. Complete the PCB layout with short decoupling paths and a continuous ground plane.
6. Review the schematic with the project team before beginning PCB routing.
