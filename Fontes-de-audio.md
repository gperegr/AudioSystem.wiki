# Audio sources

A source creates or supplies audio. It needs a suitable path to an active speaker, amplifier, or headphone system.

![CD player in Audio Lab, showing its audio outputs](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/cd-player.png)

## Choose a source

| Equipment | Use and notes |
| --- | --- |
| CD Player | Stereo line source for an integrated amp, receiver, preamp, or processor LINE input. |
| Streamer | Digital source with line outputs. RCA and AUX choices retain the connection roles printed on the device. |
| Turntable | Lets you compare LINE and PHONO output modes; each requires the appropriate destination. |
| Tape deck | Provides playback and model-specific controls such as output level and tape effects. |
| FM receiver | Select FM and tune a station. Selecting a line input changes the source being heard. |
| Bluetooth receiver | Receives compatible virtual pairing and sends a line-level signal. |

## Your own music

Select a music source and open **My music → LOAD AUDIO**. Choose a file on your device and start playback. MP3 and WAV are common options; compatibility depends on the browser.

When a file is loaded, its name appears in the panel. Choose **REMOVE FILE** to unload it. The file must still be available to be included when you export the project.

## Turntable output: LINE or PHONO?

- **LINE:** connect to a line input. The turntable's built-in phono preamp has already prepared the signal.
- **PHONO:** connect to a phono input or place a **PHONO → LINE** converter before a line input.

PHONO into LINE is typically quiet and tonally incorrect. LINE into PHONO can overload the input. A plug adapter does not resolve this difference.

## Turntable view and dust cover

The pivot-arm models are shown from the front: platter and record appear in profile, with the tonearm visible above them. The **PITCH** slider and buttons are on the front panel; RCA outputs are also on the front.

**PITCH** changes playback speed from −8% to +8%. Drag the slider or use the keyboard arrows while it is focused. Double-click it to return to 0%.

Use **Open cover** in the device's upper-right corner to raise the acrylic cover backward from the rear hinges. The same button then reads **Close cover**. The cover position is saved with the project.

## Linear tracking turntable

![Linear tracking turntable shown from the front](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/toca-discos-tangencial-frontal.png)

The frontal view shows the platter and record in profile, the carriage on its horizontal guide, and the ends of two parallel arms for playback and sensing. Controls and fine adjustments are on the vertical brushed-aluminum face with a wood frame. The platter rim subtly indicates rotation without spinning the record's profile. Choose **30 cm · LP**, **17 cm · Single**, or **No record** in the side panel. **START** detects the simulated record size, chooses 33⅓ or 45 rpm, and lowers the stylus before enabling audio. With no record, the arm returns without touching the platter.

Speed keys change platter speed; the front fine adjustments keep independent corrections up to ±3%. Raising the stylus pauses playback while the platter keeps spinning. Hold the arrows to move the carriage; Shift moves it faster. Lowering the stylus resumes playback. **STOP** or the end of a track raises and returns the arm, then stops the motor. The cover opens backward. Record, speed, fine adjustments, and cover position are saved; a restored device remains idle.

## Streamer with built-in amplification

The **Integrated Streamer** is in **Integrated Amplifiers**. It plays a demo or a personal file and can drive passive speakers directly. Its display shows available MP3/FLAC metadata and cover art, progress, time, and volume. See [Amplification](Amplificacao) for inputs, outputs, and operation.

## Platter and tape-reel motion

The turntable platter accelerates at playback start and slows gradually at stop. Its brief motion after stopping is visual; the source is no longer playing audio.

Tape reels turn during playback and follow tape transport. The system or browser's reduced-motion preference suspends decorative rotation.

## Bluetooth and radio

Bluetooth pairing works only between compatible virtual devices. It does not pair the computer with physical equipment. FM tuning is part of the simulation and does not receive real broadcasts through the computer.

For test sounds, see [Generators and meters](Geradores-e-medidores).

## Noise and wow icons

On all three turntables, **Vinyl noise** offers four buttons: none, low, medium, and high. The illustration becomes denser at higher levels. Medium is the default and controls playback noise texture.

![Four vinyl-noise icons with the medium level selected](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/vinil-ruido.png)

The tape deck's **Tape noise** uses four equivalent icons. **Tape wow** offers three waves of increasing amplitude: low, medium, and high. Wow affects playback stability and is separate from noise. Both default to medium. Output level has its own control and starts at 80%.

![Tape deck controls for output level, tape noise, and wow](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/tape-controles.png)

The active button is highlighted. Hover or use the keyboard to identify each level. Settings are saved with the project and can be restored from the panel.

## Two correct vinyl signal paths

<details>
<summary>Show the signal-path diagram</summary>

```mermaid
flowchart LR
    L["Turntable set to LINE"] -->|"Line level"| IL["LINE input"]
    P["Turntable set to PHONO"] -->|"Phono level"| IP["PHONO input with RIAA"]
    P -->|"Phono level"| C["PHONO-to-LINE converter"]
    C -->|"Line level"| IL
```

</details>

Playback is paused when a project is opened. On the linear tracking model, the record, cover, and adjustments are saved, but transport is restored idle.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
