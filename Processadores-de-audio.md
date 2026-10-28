# Equalizers, mixers, and crossovers

These devices adjust or organize the signal between the source and listening output. Their line-level connections go before power amplification.

## Equalizers

![Vintage equalizer with seven frequency faders](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/equalizador-vintage.png)

Both equalizers have seven bands: **63, 160, and 400 Hz; 1, 2.5, 6.3, and 16 kHz**. Each fader boosts or cuts its labeled region. The center setting is neutral for that band; it does not guarantee that the whole chain is neutral.

| Band | What to listen for |
| --- | --- |
| 63 Hz | Bass weight, within the ability of the speakers or headphones. |
| 160 Hz | Body and warmth; too much can sound heavy. |
| 400 Hz | Lower midrange and thickness. |
| 1 kHz | Central range for voices and instruments. |
| 2.5 kHz | Presence and definition. |
| 6.3 kHz | Brightness, attack, and possible harshness. |
| 16 kHz | Highest treble; perception depends on the source, listener, and playback gear. |

Start with all faders centered and change one band at a time. Boosting several bands raises level and can cause saturation; reducing **LEVEL** can help preserve headroom.

## Mixers

![Three-channel mixer with stereo output](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/mixer.png)

Mixers combine three stereo line inputs. Connect one source per channel, set each fader, and connect LINE OUT to the next stage.

Summed sources can exceed a comfortable level for the next stage even if each source sounds fine by itself. Begin with low channel levels and raise them gradually.

## Crossovers

A crossover divides the signal into frequency regions. Route each output to its matching amplifier or active speaker. It does not replace an amplifier for passive speakers.

Check the output names and settings in the side panel. A crossover frequency is a transition, not a perfectly abrupt split between bass and treble.

For an equalizer example, see [Setup examples](Exemplos-de-montagem).

## Where processing belongs

<details>
<summary>Show the signal-path diagram</summary>

```mermaid
flowchart LR
    A["Source 1"] -->|"Line · channel 1"| M["Mixer"]
    B["Source 2"] -->|"Line · channel 2"| M
    M -->|"Line L/R"| EQ["Equalizer"]
    EQ -->|"Line L/R"| I["Integrated amplifier"]
    I -->|"Amplified"| C["Passive speakers"]
```

</details>

Do not connect a SPEAKERS output to an EQ or mixer input; these devices work at line level. An EQ fader's gain is not the power amplifier's gain. Check levels after summing sources or boosting frequencies.

On the crossover, **BASS**, **MID**, and **TREBLE** are separate line-level paths: below 250 Hz, 250 Hz–2.5 kHz, and above 2.5 kHz. Each path requires compatible amplification or active speakers. Filter transitions are not abrupt cuts. This is different from the passive crossover inside a three-way speaker.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
