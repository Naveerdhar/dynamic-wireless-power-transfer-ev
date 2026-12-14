# Dynamic Wireless Power Transfer (DWPT) for Electric Vehicles

![System architecture](assets/architecture.svg)

```mermaid
flowchart LR
    A[Grid supply] --> B[Rectifier]
    B --> C[High-frequency inverter]
    C --> D[Segmented transmitter coils in road]
    D -. magnetic resonance .-> E[Receiver coil on vehicle]
    E --> F[Rectifier and regulator]
    F --> G[Battery and motor drive]
    H[Arduino + IR / ultrasonic sensing] -->|energise only occupied segment| D
```

> **Award:** 1st Prize — Innovation Space, EXVIT 2K26, STRIDES 2K26 National Level Technical Symposium, Department of EEE (9 January 2026).

A B.Tech project (2026) by **Naveerdhar Karri**, B.Tech EEE student (pursuing) at Pragati University, a Design Thinking and Innovation project exploring how electric vehicles can receive power **wirelessly while moving**, using transmitter coils embedded in the road and a receiver coil fitted to the vehicle.

## Overview

Conventional EV charging needs the vehicle to stop and plug in. Dynamic Wireless Power Transfer (DWPT) instead transfers energy across an air gap through magnetic coupling while the vehicle is in motion, so charging can happen along equipped road sections. This repository documents the concept, working principle, system architecture, components, methodology, applications and limitations of the project.

## Problem statement

- Plug-in charging takes time and requires the vehicle to remain stationary.
- Limited driving range and charging downtime are practical barriers to wider EV adoption.
- Larger battery packs increase vehicle cost and weight.

DWPT addresses these issues by supplying energy during travel, which can reduce dependence on long stationary charging stops and, in principle, allow smaller battery packs on equipped routes.

## Objectives

1. Study the principle of inductive / resonant wireless power transfer for EVs.
2. Describe a complete DWPT system from grid supply to vehicle battery.
3. Identify the function of each block: rectifier, high-frequency inverter, transmitter and receiver coils, compensation network, and output regulation.
4. Analyse applications, advantages, limitations and future scope honestly.

## Working principle (summary)

1. AC from the grid is rectified to DC.
2. A high-frequency inverter converts the DC into high-frequency AC.
3. This AC energises transmitter coils embedded in the road, producing an alternating magnetic field.
4. The receiver coil on the vehicle picks up energy through magnetic coupling across the air gap (electromagnetic induction).
5. Resonant compensation networks on both sides are tuned so the coils operate efficiently at the chosen frequency.
6. The received AC is rectified and regulated to charge the EV battery and/or support the motor drive.

See [docs/working-principle.md](docs/working-principle.md) for the detailed explanation.

## Implementation model

![Implementation model of on-road dynamic wireless EV charging](assets/implementation-model.jpg)

Scale implementation model from the project report: model road with a marked EV charging lane, segmented transmitter coils beneath the lane surface (bottom-right view), and a model EV. Photo from the project report; no measured performance values are claimed for the model.

## Design choices (from the project report)

- **Lumped (segmented) transmitter track** — discrete coils along the road; only the segment under/near the vehicle is energised, reducing losses and unnecessary EMF exposure compared with a single stretched coil.
- **DD (Double-D) coil geometry** studied for better coupling and misalignment tolerance; Litz wire and ferrite plates discussed for reducing high-frequency losses and leakage flux.
- **Arduino-based segment control** — IR/ultrasonic sensors detect vehicle presence/position and the controller switches the corresponding transmitter segment.
- **Magnetic-resonance coupling** — transmitter and receiver tuned to the same resonant frequency; the report notes 20–100 kHz as the range commonly used in EV wireless charging (literature value, not measured here).

Full chapter-by-chapter summary: [docs/project-report-summary.md](docs/project-report-summary.md).

## System architecture

![DWPT block diagram](assets/architecture.svg)

`AC Grid → Rectifier → High-Frequency Inverter → Transmitter Coil (road) → Air Gap → Receiver Coil (vehicle) → Rectifier + Regulator → EV Battery / Motor`

See [docs/architecture.md](docs/architecture.md) for block-by-block details.

## Components (concept level)

The table below describes the standard building blocks of a DWPT system at concept level. It is a general description of the technology, not a measured bill of materials for a deployed installation.

| Block | Function |
|---|---|
| AC grid supply | Source of electrical energy for the road-side system |
| Rectifier | Converts AC supply to DC |
| High-frequency inverter | Converts DC to high-frequency AC for the transmitter coil |
| Compensation network | Capacitors/inductors tuned with each coil for resonant operation |
| Transmitter coil | Embedded in/under the road; creates the alternating magnetic field |
| Receiver coil | Mounted on the vehicle; receives energy by magnetic coupling |
| Output rectifier & regulator | Converts received AC to controlled DC |
| EV battery / motor drive | Stores the energy and/or uses it for propulsion |
| Arduino controller + IR/ultrasonic sensors | Detects vehicle presence/position and switches the corresponding transmitter segment (per project report) |
| Battery + BMS | Stores received DC energy; BMS monitors voltage, temperature and state of charge |

## Operating methodology

1. Vehicle approaches an equipped road section; sensing/control identifies the vehicle and energises the relevant transmitter segment.
2. Power flows through the conversion chain to the transmitter coil.
3. The receiver coil couples magnetically as the vehicle passes over the segment.
4. Received power is rectified, regulated and delivered to the battery/motor.
5. Segments switch off after the vehicle passes, avoiding unnecessary energisation.

## Applications

- Electric buses and fleet vehicles on fixed routes.
- Highway and urban road sections with embedded charging lanes.
- Opportunity charging at stops, depots and parking areas (static variant).
- Industrial/automated vehicles moving on defined paths.

## Advantages

- Charging while moving reduces stationary charging downtime.
- No physical connector, so no cable handling or connector wear.
- Can reduce required battery size on equipped routes (conceptually).
- Sealed road-side equipment can be protected from weather and vandalism.

## Limitations

- High infrastructure cost for road modification and power electronics.
- Alignment between transmitter and receiver affects coupling.
- Air-gap distance and vehicle speed affect how much energy can be transferred per segment.
- Electromagnetic compatibility, safety and standardisation must be addressed.
- Overall system efficiency depends heavily on design; **no measured efficiency is claimed in this repository.**

## Future improvements

- Better coil designs and ferrite shielding to improve coupling and reduce stray field.
- Segment control with vehicle identification and billing integration.
- Integration with renewable energy sources and smart-grid load management.
- Standardisation so different vehicle brands can use the same road infrastructure.

## Achievement

This project won **1st Prize in Innovation Space at EXVIT 2K26**, part of the STRIDES 2K26 National Level Technical Symposium organised by the Department of EEE, on 9 January 2026 (certificate evidenced).

## Documentation

- [Project report summary](docs/project-report-summary.md)
- [Working principle](docs/working-principle.md)
- [System architecture](docs/architecture.md)
- [Architecture diagram (SVG)](assets/architecture.svg)

## Honesty note

This repository documents the project concept and design study. It does **not** claim measured efficiency values, experimental results, specifications or real-world deployment. The architecture diagram is an original drawing created for documentation; the implementation-model photo is from the project report.

## Author

Naveerdhar Karri — B.Tech EEE (pursuing), Pragati University · [LinkedIn](https://www.linkedin.com/in/naveerdhar-karri/)

## License

[MIT](LICENSE)
