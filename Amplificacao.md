# Amplification

Amplification prepares a signal for the next stage. A preamp, power amplifier, and headphone amplifier serve different purposes.

![Modern receiver with input selection, volume, and tuning](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/receiver-moderno.png)

## Which device should I use?

| Type | Function | Typical destination |
| --- | --- | --- |
| Preamplifier | Selects sources and adjusts line level; features vary by model. | Power amplifier or active speakers |
| Integrated amplifier | Combines source selection, volume control, and speaker amplification. | Passive speakers; headphones when an output is provided |
| Receiver | Provides amplification and source selection, plus FM tuning. | Passive speakers and other labeled outputs |
| Power amplifier | Accepts line level and drives passive speakers. | SPEAKER IN |
| Headphone amplifier | Prepares the signal for a headphone load. | Headphones connected to PHONES |

## Inputs and outputs

Choose the input that matches the connected cable. A powered device with its volume up can still be silent if it is listening to a different source.

**PRE OUT** and **LINE OUT** carry line-level signals to a suitable next stage. **SPEAKERS** is amplified output; do not connect it directly to LINE, PHONO, or PHONES. **PHONES** is the dedicated headphone output.

## Volume, gain, and tone

Volume and gain change signal level. More gain does not necessarily mean better quality; it can reduce headroom and add distortion. Adjust gradually and watch the meters.

Models with bass, treble, balance, or Direct controls offer different ways to operate. Check the side panel for each model's adjustments and compare at similar listening levels.

![Circular-display power amp; gain is adjusted in the side panel](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/potencia-circular.png)

On the **Circular-gauge power amplifier**, A/B gain is adjusted only in the side panel. Its meter follows the simulated output power of the louder channel.

The tube model has a visual warm-up and a gradual audio fade-in. This is part of the virtual representation.

Before adding speakers, read [Power and impedance](Potencia-e-impedancia).

## Integrated Streamer

![Integrated Streamer in Audio Lab](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/streamer-integrado.png)

It combines an internal source, RCA line input, and simulated stereo amplification rated at 40 W per channel / 8 Ω. Connect passive speakers to **SPEAKERS L/R**; **PRE OUT** has variable volume. Connecting P2 headphones mutes the speakers automatically.

The device is shown directly from the front, without its top surface. A large illuminated top dial appears in profile; its grooves and a side indicator move during adjustment. The dial sits behind the housing and faceplate, which cover its lower portion; the exposed edge remains available for dragging and double-clicking. The complete unit, including dial, chassis, connectors, and feet, is 240 px tall. The dial controls volume in ten smooth steps; double-click to mute.

The color display shows title, artist, album, square MP3/FLAC cover art when available, time, progress, and volume. The front menu selects **Music** (demo or personal file) or **Line**. Transport controls play/pause and seek by 10 seconds. Displayed PCM data comes from browser-decoded audio; the internal source does not access external streaming services.

The Music/Line menu has centered icons and labels. The play triangle stays fixed and lights during playback. On the **Line** screen, a blue spectrum shows input **L** and orange shows input **R**, on a logarithmic frequency scale that updates from each channel's actual audio. Readings are from the RCA input, before volume and mute. Powering off clears the graphs. Speaker outputs have no decorative glow.

![Integrated Streamer input menu](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/streamer-menu-input.png)

![Independent L/R spectra on the line input](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/streamer-linha-espectros.png)

## Essential Integrated Amplifier

![Essential Integrated Amplifier in Audio Lab](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/integrado-essencial.png)

This olive-gray model has plastic controls, a nominal rating of 20 W per channel / 8 Ω, and AUX, TUNER, TAPE, and PHONO inputs. Bass, treble, and balance are independent. **TONE DEFEAT** bypasses tone controls; **LOUDNESS** boosts bass and treble at low levels; **MONO** combines L/R. Small LEDs follow simulated power delivered to the speakers.

## Precision Preamp

![Precision Preamp in Audio Lab](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/pre-precisao.png)

This compact brushed-metal preamp has four line inputs, rotary selection, volume, balance, and stereo RCA outputs for a power amp or active speakers. The **GAIN** switch selects 0, +6, or +12 dB. Other switches select MUTE, MONO, and PHASE (polarity inversion).

Its modulometer follows actual output audio in dBFS using separate needles: black for L and red for R. It responds with inertia and respects reduced motion. Settings and gain are saved with the project.

## Classic Glass Preamp

![Classic Glass Preamp in Audio Lab](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/pre-vidro-classico.png)

This model has a black glass panel with subtle green markings, brushed-aluminum side caps, five fluted silver knobs, and eight metal toggle switches. Lighting stays steady and follows the POWER switch. Adjustment knobs use ten smooth steps; the input selector has four positions.

Connect a source to the stereo **AUX**, **TUNER**, **TAPE**, or **PHONO** input and select it with INPUT. PHONO applies gain and RIAA equalization; use a turntable's PHONO output. Connect variable-volume **LINE OUT** to a power amp or active speakers.

- **BASS / TREBLE / BALANCE:** bass, treble, and L/R balance.
- **MONO:** combines the channels; **PHASE:** reverses both channels' polarity; **MUTE:** silences.
- **LOW FILTER:** attenuates frequencies below 35 Hz.
- **HIGH FILTER:** softens frequencies above 7 kHz.
- **LOUDNESS:** subtly boosts bass and treble, with a stronger effect at low volume.
- **TONE DEFEAT:** bypasses bass and treble controls; filters and loudness remain active.

These functions affect the simulation's actual audio. The gentle coloration is a sonic interpretation, not a measurement of a physical unit. Input, volume, tone, balance, and all switches are saved with the project. **Restore Settings** returns AUX, volume 8/10, centered controls, and processing switches off. Animations respect reduced motion.

## Default power-amplifier gain

Power amplifiers start at gain **5/10**. Models with adjustable A/B channels start both at 5/10; **Restore Settings** returns to this default. A saved project preserves its own values. This control setting does not mean half of the rated watts.

![Circular-gauge power amplifier property panel with initial A/B gain at 5/10](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/ganho-potencia.png)

## Sonic behavior of the models

**Sonic behavior** compares a model's bass, treble, saturation, and even harmonics. The filled marker uses a seven-position scale with the same limits across models. Bass/treble center is neutral; saturation and harmonics range from subtle to pronounced.

This summary is different from the [Sound signature](Assinatura-sonora) for speakers and headphones, which uses five positions and the average response in each frequency band.

## Separate preamp and power amp

<details>
<summary>Show the signal-path diagram</summary>

```mermaid
flowchart LR
    F["Line source"] --> PRE["Preamp: selection and volume"]
    PRE -->|"LINE OUT L/R"| P["Power amp: gain"]
    P -->|"SPEAKERS L"| E["Left passive speaker"]
    P -->|"SPEAKERS R"| D["Right passive speaker"]
```

</details>

An integrated amplifier combines source selection, volume, and amplification. Check the output labels: LINE/PRE, SPEAKERS, and PHONES have different destinations.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
