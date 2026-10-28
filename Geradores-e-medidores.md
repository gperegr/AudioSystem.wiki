# Generators and meters

## Signal generators

![Vintage signal generator with display, signal type, and frequency controls](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/gerador-vintage.png)

Generators let you experiment without relying on music. Connect their line outputs to suitable equipment, keep the level low, and start playback.

- **Sine:** focuses the test on one frequency. Change frequency to explore the response of the signal chain.
- **Sweep:** moves through a frequency range over time. Use it to observe changes in meters and spectrum.
- **Pink noise:** distributes energy in a useful way for checking balance across frequency regions.

Select channel L, R, or both to check stereo routing. Adjust the generator level and the listening-stage volume; a test signal can be uncomfortable at high levels.

Very low or high frequencies may not be audible. This depends on hearing and on the real equipment used to listen to the computer, as well as on the simulation.

## Bench meters and device displays

Built-in meters help track level, channels, and spectrum. Observe how readings change when you adjust an equalizer or switch sources. Compare the same musical passage or test signal.

**CLIP**, overload, or high-level warnings indicate that you may need to reduce the signal at the previous stage. A meter needle or a bright display is not a measure of acoustic loudness.

Needles have inertia: they rise smoothly with the signal and return more slowly as the level falls. A needle may take a moment to settle after playback stops. With system or browser reduced motion enabled, the reading follows the level without that visual transition.

## Spectrum and correlation

The spectrum shows the frequency distribution of the signal at the point being measured. A region with little energy may be absent from the source; it does not necessarily indicate a speaker fault.

Correlation helps show the relationship between L and R. Values near +1 mean the channels are more alike; negative values can indicate opposing signals. This does not replace checking the full assembly and listening path.

Line meters observe the signal at their location. A power amplifier display observes its corresponding amplified stage. Readings from different points are not directly equivalent.

## A repeatable test

<details>
<summary>Show the signal-path diagram</summary>

```mermaid
flowchart LR
    G["Generator: sine or sweep"] -->|"Line L/R"| EQ["EQ or processing under test"]
    EQ -->|"Line L/R"| M["Bench meter"]
    M -->|"Line L/R"| A["Amplification and listening"]
```

</details>

1. Start with a low level; the generator's initial setting is **2/10**.
2. In **Sine**, choose a frequency and test **Left only**, then **Right only**.
3. In **Sweep**, choose 10, 20, 30, or 60 seconds. The logarithmic sweep from 20 Hz to 20 kHz repeats.
4. Observe levels before and after processing while keeping listening settings unchanged.

The bench meter provides line-through connections for the rest of the chain; check IN/OUT L/R. The generator's waveform preview is illustrative. The meter spectrum observes the signal; [Sound signature](Assinatura-sonora) describes a model's tonal profile, even when no music is playing.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
