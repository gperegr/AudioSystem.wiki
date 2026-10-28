# Setup examples

The diagrams identify the signal on each segment. A block marked L/R represents both channels; when using RCA, connect each corresponding port separately. Begin with low levels. Keep L/R aligned, select the matching input, and power on the equipment before starting playback.

## 1. Stereo system with an integrated amplifier

![Connected Audio Lab stereo assembly: CD player, integrated amplifier, and two passive speakers](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/visao-geral.png)

```mermaid
flowchart LR
    F["CD player or streamer"] -->|"RCA L/R · line"| I["Integrated amp · LINE"]
    I -->|"SPEAKERS L"| L["Left passive speaker"]
    I -->|"SPEAKERS R"| R["Right passive speaker"]
```

This is a good first setup. The integrated amplifier combines source selection and volume. Each speaker receives one amplified channel; do not connect a passive speaker directly to the CD player.

## 2. System with active speakers

```mermaid
flowchart LR
    F["Line source"] --> PRE["Preamplifier"]
    PRE -->|"LINE OUT L"| L["Active speaker · channel L"]
    PRE -->|"LINE OUT R"| R["Active speaker · channel R"]
```

The preamp provides centralized control. Active speakers contain their own amplification and must be powered. If a speaker input is mono, route one channel to each unit.

## 3. Turntable and phono

Choose one of these signal paths:

- **Turntable set to LINE → integrated amp LINE input.**
- **Turntable set to PHONO → integrated amp PHONO input.**
- **Turntable set to PHONO → PHONO-to-LINE converter → LINE input.**

Do not apply phono preparation a second time to a signal already at LINE. Keep the destination input correct when comparing these paths.

## 4. Equalization before amplification

```mermaid
flowchart LR
    F["Source"] -->|"Line"| EQ["Equalizer"]
    EQ -->|"Line L/R"| I["Integrated amplifier"]
    I -->|"Amplified L/R"| C["Passive speakers"]
```

Start with faders centered. Play familiar music and change one band at a time. Adjust LEVEL if boosts make the signal excessive.

## 5. Mixing two sources

```mermaid
flowchart LR
    F1["Source 1"] -->|"Line · channel 1"| M["Mixer"]
    F2["Source 2"] -->|"Line · channel 2"| M
    M -->|"LINE OUT L/R"| I["Integrated amplifier"]
    I -->|"Amplified"| C["Speakers"]
```

Begin with low faders and raise each channel gradually. Their sum can overload the next stage even if each source is clean on its own.

## 6. Headphones with a dedicated amplifier

```mermaid
flowchart LR
    F["Line source"] --> A["Headphone amplifier"]
    A -->|"PHONES · stereo"| H["Headphones with compatible input"]
```

Set volume before listening. Use a suitable adapter if the plug format differs; it does not replace a headphone amplifier.

## 7. Add an active subwoofer

```mermaid
flowchart LR
    F["Line source"] --> I["Integrated amplifier with SUB OUT"]
    I -->|"SPEAKERS L/R"| C["Main passive speakers"]
    I -->|"SUB OUT · mono line"| S["Active subwoofer"]
```

Keep the main-speaker chain and add the subwoofer. Adjust its volume and crossover gradually. Without a suitable SUB output, review the selected preamp or crossover; do not treat SPEAKERS as a line output.

## 8. Compare signal paths with a selector

Route a source to an RCA selector and connect its outputs to two line-level chains. Switch between A/B and keep levels similar so the comparison is not dominated by volume difference.

To compare passive speakers, use a speaker selector on the amplified segment. Watch the amplifier's load and warnings.

## Investigate a setup

1. Confirm sound through the simplest chain.
2. Add one device at a time.
3. Check both ends of each cable and the selected input.
4. Observe meters before raising volume.
5. Export a copy when you find a setup you want to keep.

## Before comparing

- Power amplifiers start at **5/10 gain**, which is not directly equivalent to watts.
- Compare the same passage at similar levels.
- Use SOLO/MUTE to listen to one output at a time; they do not remove the amplifier load.
- See [Sound signature](Assinatura-sonora) to interpret curves and indicators without confusing them with the music spectrum.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
