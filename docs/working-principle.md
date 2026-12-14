# Working Principle — Dynamic Wireless Power Transfer (DWPT)

## 1. Electromagnetic induction

DWPT is based on electromagnetic induction, the same principle as a transformer — except the two "windings" are separated by an air gap and one of them moves. An alternating current in the transmitter coil produces an alternating magnetic field. When the receiver coil passes through this field, a voltage is induced in it.

## 2. Why high frequency?

At mains frequency (50 Hz), transferring useful power across a vehicle-to-road air gap would need very large coils. Operating at a much higher frequency (typical wireless-power systems work in the tens of kHz range) allows smaller coils and better power transfer across the gap. This is why the road-side system includes a rectifier followed by a high-frequency inverter.

## 3. Resonant compensation

Each coil has inductance. Adding a compensation capacitor tuned to resonate with the coil at the operating frequency cancels the reactive part, so more of the supplied power is transferred as real power instead of circulating as reactive power. Common compensation topologies in literature include series–series and LCC networks; the choice depends on the desired output behaviour. (General background — this repository does not claim a specific measured topology result.)

## 4. Dynamic (in-motion) operation

- Transmitter coils are placed in segments along the road.
- As the vehicle moves, it couples with one segment after another.
- Control electronics energise only the segment(s) under/near the vehicle.
- The receiver output is rectified and regulated before reaching the battery.

## 5. Factors affecting power transfer (qualitative)

| Factor | Effect |
|---|---|
| Air-gap distance | Larger gap → weaker coupling |
| Lateral alignment | Misalignment → weaker coupling |
| Vehicle speed | Higher speed → less time over each segment → less energy per segment |
| Coil design & shielding | Better design → stronger, more focused field |
| Resonant tuning | Correct tuning → better transfer; detuning reduces it |

## 6. Static vs dynamic wireless charging

| Aspect | Static (parked) | Dynamic (moving) |
|---|---|---|
| Vehicle state | Stationary | In motion |
| Alignment | Driver parks over pad | Must work while moving |
| Infrastructure | One pad per parking spot | Coil segments along road |
| Main benefit | Convenience, no cable | Charging without stopping |

*This document explains the general principle. No experimental values are claimed.*
