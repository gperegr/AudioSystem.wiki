# Selectors and adapters

## RCA and speaker selectors

A selector changes the audio path. The **RCA selector** routes signals at its interconnects. The **speaker selector** routes an amplified output to speaker pair A or B.

Illuminated buttons indicate the selection: green on modern models and amber on vintage models. Choosing another output changes the path; a selector does not create power or correct an unsuitable level.

## RCA matrices

![RCA matrix with input and output selection](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/seletor-rca.png)

The matrix selects one of three inputs and enables the desired outputs among four destinations. It has separate input selection and output enable controls; watch the indicators for both groups.

One use is comparing the same source across different chains. If multiple listening outputs are active, you may hear more than one destination. Isolate the path you want to evaluate.

## Adapting plugs does not convert levels

| Feature | What it does | What it does not do |
| --- | --- | --- |
| RCA ↔ stereo P2 or P10 | Adapts connector presentation for L/R channels. | Does not add amplification or phono correction. |
| P2 ↔ P10 | Adapts connector format. | Does not increase the output's ability to drive headphones. |
| PHONO → LINE | Applies phono preparation and produces line level. | Does not amplify passive speakers. |
| AMPLIFIED → LINE | Attenuates power signal to a line level suitable for the simulation. | Is not a direct headphone adapter. |

A plug can fit while carrying the wrong signal for an input. Check the source before and after adapters; they do not hide the risk of an incompatible connection.

See also [Signals and connections](Sinais-e-conexoes).

## Choose a device for the signal path

<details>
<summary>Show the routing diagram</summary>

```mermaid
flowchart LR
    F["Line source"] --> S["RCA A/B selector"]
    S -->|"A · line"| A["Amplification chain A"]
    S -->|"B · line"| B["Amplification chain B"]
    P["SPEAKERS output"] --> SC["Speaker selector"]
    SC -->|"A · amplified"| CA["Speaker pair A"]
    SC -->|"B · amplified"| CB["Speaker pair B"]
```

</details>

The selector does not convert the received level: use the RCA selector for line interconnects and the speaker selector on an amplified path. Enabling several matrix outputs may make several listening paths audible; use SOLO/MUTE to isolate a comparison.

To organize a larger chain, label and color cables in [Settings and projects](Configuracoes-e-projetos). Hiding a cable does not disconnect it.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
