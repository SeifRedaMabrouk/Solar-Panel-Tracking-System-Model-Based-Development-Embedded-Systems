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

ww.mathworks.com/products/embedded-coder.html)
- [Espressif — Arduino ESP32 documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
