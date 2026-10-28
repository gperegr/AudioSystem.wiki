# Power, impedance, and limits

## What do the numbers mean?

- **Voltage (V):** helps express the electrical signal level.
- **Power (W):** describes energy delivered to a load over time.
- **Impedance (Ω):** describes the load presented to an amplifier. Audio Lab uses simplified nominal values.
- **Gain:** changes level between the input and output of a stage.

An amplifier's rated power is not what it delivers continuously. The program material, level settings, and connected load all affect actual power.

## Lower impedance requires more current

A lower load usually requires more current at the same voltage. If it falls below the amplifier's supported minimum, the app may warn you and simulate protection by muting the channel.

Two **8 Ω speakers in parallel on the same channel** produce a nominal **4 Ω** load in this resistive approximation. This differs from connecting one 8 Ω speaker to L and another to R: the channels are evaluated separately.

This illustrates load behavior; it is not a recommendation to combine outputs or improvise wiring.

## Higher rated power does not cause automatic damage

An amplifier with a higher power rating may have reserve. Actual effort depends on the level delivered to the speaker. Likewise, raising gain and volume indiscriminately can cause saturation and distortion.

A speaker's recommended amplifier range does not predict the exact point of failure. The simulation does not calculate voice-coil heating or cumulative thermal wear.

## Distortion, protection, and damage are different

| Situation | Interpretation |
| --- | --- |
| Distortion or clipping | A stage has reached a limit; lower its level and review settings. |
| Load protection | An amplifier may mute a channel when it encounters an unsupported load. |
| Simulated damage | Represents confirming a deliberately incompatible connection in its warning; the virtual device may need replacement. |

An output with no speaker connected has no invented speaker load. Some models, such as the tube amplifier, have their own warnings about operating without a suitable load.

## Limits of the model

Real speaker impedance changes with frequency. Sensitivity, room, placement, distance, directivity, and many other factors affect real listening. Audio Lab's W and Ω values alone cannot predict acoustic volume in your room.

For comparisons inside the app, use the same source and similar level, changing one element at a time.

## Gain controls are not watt meters

Power amplifiers default to gain **5/10**, but that position does not equal 50% of rated watts. Power depends on the signal, chain levels, and load. The panel shows fixed model characteristics and per-channel load status.

<details>
<summary>Show the power and load diagram</summary>

```mermaid
flowchart TD
    E["Input signal"] --> G["Volume and gain"]
    G --> S["Output voltage within model limits"]
    C["Nominal load per channel"] --> P["Estimated power: RMS voltage² / load"]
    S --> P
    C --> V{"Load below minimum?"}
    V -->|"Yes"| R["Protection may mute the channel"]
    V -->|"No"| N["Operation within simulated limits"]
```

</details>

**SOLO** and **MUTE** change what you hear, but they do not disconnect the load. Muting a speaker does not mean it stops drawing current. No load is an open circuit with zero delivered power, not a fictional 8 Ω speaker.

For headphones, maximum voltage, available current, output resistance, and nominal impedance interact. A plug adapter does not change these limits.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
