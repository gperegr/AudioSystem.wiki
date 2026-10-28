# Signals and connections

## The main rule

**Identify the signal type, then choose the input and connector.** A plug fitting does not guarantee electrical compatibility.

| Signal | Typical source | Suitable destination |
| --- | --- | --- |
| Line | CD player, streamer, preamp, EQ, or LINE output | LINE inputs, processors, and active speakers |
| Phono | Turntable in PHONO mode | PHONO input or PHONO-to-LINE converter |
| Headphone | PHONES output | Compatible headphones; other connections require careful level matching |
| Amplified | SPEAKERS output from a power or integrated amplifier | Passive speaker, passive subwoofer, or suitable speaker selector |

## Keep L and R matched

Left and right RCA are separate connections. Connect L to input L and R to input R. Swapping them changes the stereo image.

Stereo P2/P10 connectors may carry both channels. Some inputs are mono: the Precision Active Speaker's P10 is one example. Check the device label, not just the connector shape.

## Signal flow in a setup

<details>
<summary>Show the signal-path diagram</summary>

```mermaid
flowchart LR
    F["Audio source"] --> P["Line control or processing"]
    P --> A["Amplification"]
    A --> C["Passive speakers"]
    P --> AT["Active speakers"]
```

</details>

Control or processing may be combined with amplification in an integrated amplifier or receiver. A setup does not need a separate device for every stage.

## Connections that need care

- **PHONO into LINE:** weak signal and incorrect tonal response without proper preparation.
- **LINE into PHONO:** overload and distortion risk due to the input's sensitivity.
- **LINE directly into headphones:** may not be able to drive the load, even with an adapter.
- **SPEAKERS into a sensitive input:** incompatible signal, with simulated damage risk.
- **Output into output, input into input, or feedback loop:** invalid path; the app blocks incompatible connections.

When a warning appears, read it before confirming. Explicit simulated damage can disable the virtual device; replace it from the catalog to recover.

For physical equipment, follow its manufacturer's manual. Simulator warnings do not replace installation guidance.

## Reconnect and label cables

Drag from an occupied port to reroute the connection. With guidance enabled, highlights show free compatible ports. Selecting a cable opens its organization panel; the summary identifies the carried signal and what the destination expects.

![Cable organization panel with compatibility summary](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/organizar-cabo.png)

Do not use an occupied input and output as an improvised splitter. Use an appropriate selector or matrix to route a source to alternative destinations.

Headphone → LINE may be accepted with a warning and a level adjustment. LINE → headphones may be attenuated by the load; changing the plug does not provide the current capacity of a PHONES output. [Power and impedance](Potencia-e-impedancia) explains the load interaction.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
