# CO2-Monitoring Quadcopter

**Start here.** This is the main page of the CO2-Monitoring Quadcopter, a Young Engineers Club project held at HSBI (Hochschule Bielefeld) from November 2026 to January 2027.

<img src="https://github.com/AkeinYahampath/electronics/blob/main/block-diagram/wiring_v5.png?raw=true" alt="Electrical wiring diagram of the CO2-Monitoring Quadcopter" width="800">

## What we are building
A quadcopter that flies to measuring points and records the **CO2 concentration** in the air, together with its **GPS position and time**.

- **Sensor:** Sensirion SCD30 (real CO2 measurement, about ±43 ppm at outdoor levels)
- **Flight:** 10-inch propellers, 4 x 1000KV motors, one 3S 5000 mAh battery, ArduPilot flight controller
- **Flight time:** about 15–18 minutes, about 12–14 measuring points per flight
- **Data:** an ESP32 saves CO2, temperature, humidity, GPS position and time to a microSD card
- **Budget:** 350 EUR

## Repositories
| Repository | Team | What is in it |
|---|---|---|
| [mechanical](https://github.com/AkeinYahampath/mechanical) | Team A: Mechanical | Frame, electronics compartment and CAD models (Onshape) |
| [electronics](https://github.com/AkeinYahampath/electronics) | Team B: Electronics | Wiring diagram, parts list, weight and flight time calculations, ESP32 CO2 sensor code, safety checklist |
| [software](https://github.com/AkeinYahampath/software) | Team C: Simulation & Control | ArduPilot simulation, Mission Planner, flight practice |
| docs (this repository) | All | Project overview and documentation |

## Timeline
| Phase | Dates | Goal |
|---|---|---|
| 1. Digital twin | November – 18 December 2026 | Design, simulation, parts selection |
| 2. Build and test | 11 – 31 January 2027 | Build the drone, test it and measure CO2 |

## Teams
| Team | Coordinator | Members |
|---|---|---|
| A: Mechanical | Momen Sharief | Isaac Arthur, Yara Ajak, Maha Huseiny |
| B: Electronics | Akein Yahampath | Athul, Nigel, Tapiwa |
| C: Simulation & Control | Habiba Darshwin | Ryan Fernando |

Each team posts a weekly progress report before the Thursday review.
