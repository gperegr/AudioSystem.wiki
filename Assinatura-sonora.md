# Sound signature: indicators and graphs

For speakers and headphones with this panel, the curve shows the tonal profile applied by the simulated model. Bass, midrange, and treble indicators summarize **the same curve** against the same 0 dB reference.

## How to read the graph

- The horizontal axis spans **20 Hz to 20 kHz** on a logarithmic scale.
- The vertical axis shows relative gain in **dB**; check its limits, which may vary by model.
- Above **0 dB** is boost; below it is cut. The zero line is neutral.
- The same tonal profile is applied to both channels without mixing L/R audio.
- The graph describes a model profile. It is not the spectrum of the music playing or a measured response of a physical product.

## What each marker summarizes

| Indicator | Frequency band averaged |
| --- | --- |
| Bass | 60–200 Hz |
| Midrange | 300–2,500 Hz |
| Treble | 5,000–12,000 Hz |

The average is calculated in dB from curve points distributed logarithmically across the band's frequencies. It is not the highest peak. For example, a dip below 60 Hz can be clear on the graph without shifting the bass indicator by the same amount.

| Marker position, left to right | Band average |
| --- | --- |
| Strong cut | At or below −4 dB |
| Mild cut | Above −4 and below −1 dB |
| Neutral | From −1 through +1 dB |
| Mild boost | Above +1 and below +4 dB |
| Strong boost | At or above +4 dB |

<details>
<summary>Show the indicator diagram</summary>

```mermaid
flowchart TD
    F["Model tone filters"] --> C["Frequency response · 0 dB reference"]
    C --> G["Graph curve"]
    C --> M["Average dB for each band"]
    M --> I["Active marker: cut, neutral, or boost"]
```

</details>

Global volume reduction for headroom is outside this response and should not be applied to the indicators again. Volume, mute, and external equalizers elsewhere in the chain are also not shown by this curve.

## Interface examples

### Neutral profile

![Kuba Disco 2: flat 0 dB curve and three centered neutral indicators](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/assinatura-neutra.png)

The Kuba Disco 2 adds no tonal coloration: its curve is flat and all three indicators stay centered.

### Midrange presence

![Open · Dome: midrange and treble have mild average boosts](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/assinatura-medios.png)

Open · Dome has localized peaks. The indicators use the full frequency band, so the height of one peak does not determine the marker by itself.

### Strong treble boost

![Bookshelf · Upper Tweeter: treble marker to the right, following the boosted curve](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/assinatura-agudos.png)

On Bookshelf · Upper Tweeter, boost extends through the treble band and its average exceeds +4 dB. The deep-bass dip appears in the curve without making the average cut across 60–200 Hz strong.

## Compare related panels

| Panel | What it represents |
| --- | --- |
| Sound signature | Fixed tonal profile of a speaker or headphone; five positions per band |
| Sonic behavior | Amplifier-model summary; seven positions for bass/treble, saturation, and harmonics |
| Spectrum | Frequency energy of the playing signal at the observed point |
| L/R meters | Instantaneous or effective level, depending on the instrument, with its own visual response |

Compare using the same source and similar levels. Values near the boundary between states may vary slightly with filter sample rate.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
