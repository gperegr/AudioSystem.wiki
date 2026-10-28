# Audio Lab

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/audio-lab-logo-inverse.svg">
  <img src="https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/audio-lab-logo.svg" alt="Audio Lab — an A integrated with a sound wave" width="360">
</picture>

Build virtual systems, compare equipment, and follow audio from a source to speakers or headphones. These guides describe the current interface and use captures from the app.

![Audio Lab with its permanent catalog and a connected stereo assembly](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/visao-geral.png)

## Start here

1. [Getting started](Primeiros-passos): open the app, navigate, and hear your first setup.
2. [Signals and connections](Sinais-e-conexoes): identify levels, channels, and connectors.
3. [Setup examples](Exemplos-de-montagem): follow complete signal paths in diagrams.

```mermaid
flowchart LR
    F["Source"] -->|"Line"| I["Integrated amplifier or receiver"]
    I -->|"Amplified L/R"| C["Passive speakers"]
    F -->|"Line"| H["Headphone amplifier"]
    H -->|"PHONES"| O["Headphones"]
```

## Equipment

| Guide | Topics |
| --- | --- |
| [Audio sources](Fontes-de-audio) | Turntables, CD, streamers, tape, FM, and virtual Bluetooth |
| [Amplification](Amplificacao) | Preamps, integrated amps, receivers, power amps, and headphone amplifiers |
| [Speakers, subwoofers, and headphones](Caixas-subwoofers-e-fones) | Active/passive connections, grilles, headphone models, and impedance |
| [Audio processors](Processadores-de-audio) | Seven-band equalizers, mixers, and crossovers |
| [Selectors and adapters](Seletores-e-adaptadores) | A/B paths, RCA matrices, plug adapters, and level conversion |
| [Generators and meters](Geradores-e-medidores) | Test signals, spectrum, levels, and channels |

## Interface and concepts

- [Sound signature: indicators and graphs](Assinatura-sonora)
- [Power, impedance, and limits](Potencia-e-impedancia)
- [Settings, furniture, and projects](Configuracoes-e-projetos)
- [Troubleshooting](Problemas-frequentes)
- [Glossary](Glossario)
- [Brand identity and logo files](Identidade-visual)

The left catalog stays visible. Selecting one device opens its properties in a floating panel inside the canvas. Deselecting it or selecting multiple devices closes the panel. **Fit selection** (**C**) frames selected devices, or all devices when nothing is selected.

The **Room** background offers three illustrated rooms: Studio, Listening Room, and Industrial Loft. Each room has its own floor and lighting for Dawn, Late afternoon, and Night. Equipment and furniture retain the frontal view, with dimensional controls and shadows. The room responds to canvas movement and zoom with parallax. See [Settings and projects](Configuracoes-e-projetos).

## Understanding the simulation

Equipment behavior is approximate. Values are not measurements of physical products and do not predict acoustic volume in a room. Start with your computer volume low, and consult manufacturer specifications when building a real system.

The overview, settings, and mobile captures were updated on October 28, 2026, with the Audio Lab identity and the English interface. Other equipment-only captures show the device artwork without app navigation. Diagrams show signal paths; they are not wiring instructions for physical equipment. Return to the project [README](https://github.com/gperegr/AudioSystem#readme).
