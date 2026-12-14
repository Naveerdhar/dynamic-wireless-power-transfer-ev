# System Architecture — DWPT for Electric Vehicles

![Architecture](../assets/architecture.svg)

## Power flow

`AC Grid → Rectifier → High-Frequency Inverter → Compensation → Transmitter Coil → (air gap) → Receiver Coil → Compensation → Rectifier + Regulator → Battery / Motor`

## Road-side (transmitter) subsystem

| Block | Role |
|---|---|
| Grid connection & protection | Takes supply safely; protection against faults |
| Rectifier | AC → DC conversion |
| High-frequency inverter | DC → high-frequency AC (switching devices such as MOSFETs/IGBTs are typical in such converters) |
| Compensation network | Resonant tuning with the transmitter coil |
| Transmitter coil segments | Embedded in the road; generate the magnetic field |
| Segment controller | Energises segments only when a vehicle is present |

## Vehicle-side (receiver) subsystem

| Block | Role |
|---|---|
| Receiver coil | Picks up energy from the magnetic field |
| Compensation network | Resonant tuning with the receiver coil |
| Rectifier | Received AC → DC |
| Regulator / DC-DC converter | Controls voltage/current for safe battery charging |
| Battery management interface | Coordinates charging with the battery pack |
| Motor drive (optional path) | Received power can also support propulsion |

## Control and communication (typical in DWPT designs)

- Vehicle detection and segment switching.
- Alignment guidance for the driver.
- Communication between vehicle and road side for power level and billing.
- Safety shut-off when no vehicle is present or a foreign object is detected.

## Design considerations

- **Coupling:** coil geometry, ferrite shielding and air gap decide coupling strength.
- **Thermal management:** power electronics and coils must dissipate heat.
- **EMC & safety:** stray magnetic field must stay within applicable limits.
- **Road integration:** coils must survive traffic load, water and maintenance work.
- **Cost:** infrastructure cost is the biggest practical barrier today.

*Concept-level architecture documentation. No measured performance values are claimed in this repository.*
