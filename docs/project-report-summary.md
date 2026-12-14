# Project Report Summary — Dynamic Wireless Power Transfer (DWPT) for Electric Vehicles

Summary of the B.Tech Design Thinking and Innovation project report (Pragati University, EEE). This page summarises the report's chapters in our own words; the raw report PDF is not published here.

## What the report covers

| Chapter | Content |
|---|---|
| Abstract | Static vs dynamic wireless charging; inductive power transfer (IPT) with a road-buried transmitter coil and an onboard receiver ("pickup") coil; stretched vs lumped track arrangements; track segmentation; DD (Double-D) coils for misalignment tolerance |
| 1. Introduction | EVs and charging types (plug-in vs wireless), WPT basics, system requirements: high-frequency operation, limits on unwanted EMF, track segmentation, stretched vs lumped coil tracks, track power-supply system |
| 2. Literature survey | Conductive, static-wireless and dynamic-wireless charging; inductive, magnetic-resonance and capacitive WPT; challenges (losses, alignment, infrastructure cost, safety); smart roads, coil design, government/industry pilots; research gaps |
| 3. Design & implementation | Lumped (segmented) coil track, coil types (circular, rectangular, DD), Litz wire and ferrite plates, power/energy transfer with DD coils, effect of vehicle motion on induced voltage, track-layout sizing, Arduino-based segment control with vehicle detection |
| 4. Hardware components | Power supply, transmitter coil, receiver coil, battery (with BMS), Arduino microcontroller, sensors (IR / ultrasonic) for vehicle presence detection |
| 5. Working | Energy-transfer process (supply → high-frequency inverter → transmitter coil → magnetic coupling → receiver coil → rectifier → battery), magnetic-resonance coupling, charging while moving |
| 6. Advantages & disadvantages | Continuous charging, range, smaller battery, convenience vs infrastructure cost, losses vs wired charging, alignment, control complexity, maintenance, EMI and safety |
| 7. Future scope & conclusion | Smart cities, renewable integration, vehicle-to-grid (V2G), autonomous vehicles; standardisation and cost as open challenges |
| Implementation model | Physical scale model: model road with a marked EV charging lane, segmented transmitter coils under the lane surface, and a model EV — see `assets/implementation-model.jpg` |

## Key design choices from the report

- **Lumped (segmented) track** preferred over a single stretched coil: only the coil segment under/near the vehicle is energised, reducing losses and unnecessary EMF exposure.
- **DD (Double-D) coils** discussed as the preferred pad geometry for better coupling and misalignment tolerance in dynamic charging.
- **High-frequency operation**: the report notes 20–100 kHz as the range commonly used for EV wireless charging (general literature value, not a measured value from this project).
- **Arduino-based control**: sensors detect vehicle presence/position and the controller switches the corresponding transmitter segment through relays/switching devices.
- **Resonant compensation**: transmitter and receiver tuned to the same resonant frequency for stronger coupling across the air gap.

## Honesty note

The report is a design study with a scale implementation model. It does **not** report measured efficiency, transferred-power values, coil ratings or test tables, so none are claimed in this repository.
