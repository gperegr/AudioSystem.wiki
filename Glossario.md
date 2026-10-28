# Glossary

| Term | Meaning in Audio Lab |
| --- | --- |
| Sound signature | A model's tonal profile; its curve and band indicators share a 0 dB reference. |
| Sonic behavior | Relative summary of bass, treble, saturation, and harmonics in an amplifier model. |
| dBFS | Digital level relative to full scale; it is not a room sound-pressure reading. |
| Spectrum | Frequency distribution of the signal at a point in the chain. |
| Mute | Silences an output without disconnecting its electrical load. |
| Neutral | The 0 dB reference; sound-signature indicators use a band average from −1 to +1 dB. |
| Tape wow | Simulated variation in playback timing stability; separate from tape noise. |
| Solo | Restricts listening to marked outputs while respecting other controls. |
| A/B | Labels for alternate paths or outputs on selectors. |
| Active speaker | A speaker with its own amplification; it receives the signal supported by its line input. |
| Balance | Control for the relative level of left and right channels. |
| Clipping | Distortion associated with a stage reaching its limit. |
| Coaxial | Driver arrangement with transducers sharing an axis; it does not describe an electrical speaker input. |
| Crossover | Divides a signal into frequency bands. |
| dB | A unit for level ratio. A change in dB is not a fixed amount of watts. |
| EQ | Equalizer; adjusts frequency regions. |
| Stereo | Two channels, L and R, which can carry different information. |
| Gain | Level ratio between the input and output of a stage. |
| Headroom | Margin available before a stage reaches its limit. |
| Hz / kHz | Frequency in cycles per second; 1 kHz is 1,000 Hz. |
| Impedance | Electrical load presented to an output, measured in ohms. |
| Integrated amplifier | Device combining control functions and amplification for speakers. |
| L / R | Left and right audio channels. |
| LFE / SUB | Bass-function label; check the signal level and destination input. |
| Line / LINE | Level used between sources, preamps, processors, and active-speaker inputs. |
| Mono | One audio channel. |
| Passive speaker | Speaker that needs an amplified input. |
| PHONES | Output intended for headphones. |
| Phono | Turntable signal that needs appropriate gain and tonal preparation before line level. |
| Power amplifier | Stage that supplies energy to passive speakers; power is also expressed in watts. |
| Preamplifier | Controls or prepares a signal before the next stage. |
| RCA, P2, and P10 | Connector formats; they do not determine signal type by themselves. |
| Receiver | Amplification and source selection with radio features. |
| RIAA | Tonal preparation associated with vinyl record playback. |
| RMS | A way to express an effective value of a varying signal, useful for voltage and power readings. |
| Saturation | A region where a stage no longer reproduces increases in level proportionally. |
| Tweeter | Driver mainly intended for high frequencies. |
| Sweep | Signal whose frequency traverses a range over time. |
| Woofer | Driver mainly intended for low frequencies. |

## From source to listening

<details>
<summary>Show the signal-path diagram</summary>

```mermaid
flowchart LR
    F["Source: provides the signal"] --> P["Preamp or processing: controls line level"]
    P --> A["Amplification: drives the load"]
    A --> E["Listening: speakers or headphones"]
```

</details>

An integrated amplifier combines stages; active speakers already contain amplification. For signal types and ports, see [Signals and connections](Sinais-e-conexoes).

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
