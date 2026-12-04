# Patient Monitor - Real-Time Systems

A real-time scheduling project for a patient monitoring system using ESP32 and FreeRTOS.

## Task Parameters

| Task | Execution Time (C) | Period (T) |
|---|---:|---:|
| Heart | 1 ms | 4 ms |
| Oxygen | 3 ms | 8 ms |
| Alarm | 4 ms | 20 ms |
| Display | 6 ms | 40 ms |

## Wokwi Simulation

[Open the ESP32 project on Wokwi](https://wokwi.com/projects/481303278423657473)

## Project Files

- `lab08-template.ino` — FreeRTOS scheduling implementation.
- `diagram.json` — Wokwi circuit configuration.

## LED Status Indicators

Three LEDs were added to indicate the real-time system status:

- **Green LED (GPIO 19):** Indicates normal system operation.
- **Yellow LED (GPIO 21):** Indicates that a task response time has reached or exceeded 80% of its period, without missing its deadline.
- **Red LED (GPIO 18):** Indicates that at least one task has missed its deadline.

The LEDs provide a visual representation of the scheduling performance.

**Note:** These indicators are for simulation and educational purposes only. They do not represent actual medical measurements or diagnoses.
