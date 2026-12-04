# Solar Panel Tracker | Model-Based Development

A solar tracking controller designed in MATLAB/Simulink and Stateflow for an ESP32-based embedded application. The controller selects one of eight orientations using directional LDR readings and time of day, and generates a rate-limited servo angle command.

## System overview

```mermaid
flowchart LR
    A[Four LDR ADC inputs] --> C[Stateflow direction controller]
    B[Time of day] --> C
    C --> D[Parallel servo controller]
    D --> E[Servo angle command]
    E --> F[Actuator interface]
```

The controller is separated from the simulation plant so its application logic can be prepared for embedded C code generation.

![Simulink controller interface](docs/images/controller-interface.png)

## Features

- Eight cardinal and intercardinal tracking states with an idle state.
- Direction selection using ADC thresholds and differences between sensor readings.
- Daytime tracking window, with idle operation outside the configured hours.
- Hierarchical and parallel Stateflow states for direction selection and servo control.
- Rate-limited angular movement using integer controller data types.
- Circular angle-error calculation for shortest-path movement in the simulated full-rotation axis.
- Separate servo response model for simulation and ESP32-oriented hardware integration.

## Controller interface

| Signal | Direction | Data type | Description |
| --- | --- | --- | --- |
| `LDR_N` | Input | `int16` | North-facing light reading |
| `LDR_E` | Input | `int16` | East-facing light reading |
| `LDR_S` | Input | `int16` | South-facing light reading |
| `LDR_W` | Input | `int16` | West-facing light reading |
| `DayTime` / `hour` | Input | `uint16` | Hour of the day |
| `targetAngle` | Output | `int16` | Selected orientation in degrees |
| `trackingActive` | Output | `boolean` | Tracking enabled flag |
| `servoAngle` | Output | `int32` | Rate-limited, unwrapped angle command in degrees |

### Design settings

| Parameter | Value |
| --- | --- |
| ADC range | 0–4095 (12-bit design assumption) |
| High-light threshold | 2500 ADC counts |
| Direction tolerance | 300 ADC counts |
| Daytime tracking window | 06:00 to before 18:00 |
| Controller sample time | 0.1 s |
| Maximum command step | 6 degrees per sample |
| Nominal maximum command speed | 60 degrees/s |

The settings are simulation design choices, not calibrated hardware specifications. The angle command can be negative or exceed 360 degrees to preserve continuity across the circular boundary.

### Orientation mapping

| North | Northeast | East | Southeast | South | Southwest | West | Northwest |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0° | 45° | 90° | 135° | 180° | 225° | 270° | 315° |

## Model-in-the-loop testing

The controller was exercised with directional sensor test cases and simulated servo response tests. The first-order servo plant used for simulation has a nominal time constant of 0.2 s. It is a simplified plant, not a measured motor model.

### South (180°)

![Simulated servo response for a 180-degree target](docs/images/servo-response-180deg.png)

The displayed response approaches the target gradually without visible overshoot.

### Northeast (45°)

![Simulated servo response for a 45-degree target](docs/images/servo-response-45deg.png)

The displayed response is gradual, with an apparent residual offset of about one degree in this fixed-point plant-model test. Exact settling and steady-state values require the logged signal data.

## ESP32 integration

![ESP32-oriented input integration model](docs/images/esp32-input-integration.png)

The illustrated integration stage uses analog input blocks and integer conversions, with the west reading and time of day represented by adjustable constants in this screenshot. The embedded interface is intended to read four ADC channels, execute the generated controller periodically, and drive a position-controlled actuator through an appropriate hardware driver.

## Build and use

1. Open the Simulink model in MATLAB with Simulink and Stateflow installed.
2. Use the simulation inputs and Scope blocks to verify direction selection and angular movement.
3. For code generation, connect the controller to root-level Inport and Outport blocks and exclude the simulation-only plant and dashboard blocks.
4. Configure a fixed-step discrete solver with a 0.1 s step and an Embedded Coder C target compatible with the chosen ESP32 toolchain.
5. Generate the controller source and headers, then integrate them with the ADC, time-of-day and actuator drivers. Run the controller at its configured sample period.

Embedded Coder is required for the ERT workflow. The Arduino hardware support package is required for the hardware-specific Simulink blocks shown in the integration model.

## Scope and limitations

The screenshots document model-level behavior and an ESP32-oriented integration stage. They do not establish a successful firmware build, Proteus execution, or physical hardware validation. A standard 180-degree positional servo cannot directly realize the full circular orientation model; a compatible actuator or mechanical mapping is required. A continuous-rotation speed-controlled servo is not a direct position-control replacement.

## Tools

MATLAB · Simulink · Stateflow · Embedded Coder · ESP32

## Technical resources

- [MathWorks — Stateflow](https://www.mathworks.com/products/stateflow.html)
- [MathWorks — Embedded Coder](https://www.mathworks.com/products/embedded-coder.html)
- [Espressif — Arduino ESP32 documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
