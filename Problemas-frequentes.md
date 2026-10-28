# Troubleshooting

## There is no sound

1. Click or tap the app and start playback. The browser may block audio until the first interaction.
2. Check the device's audio output and media volume, and make sure the browser tab is not muted.
3. Check that the source, amplifier, and active speakers are powered on.
4. Check volume, gain, mute, and selected input.
5. Follow the signal path from source to listening output. Look for missing connections, incompatible signals, and protection warnings.

## Safari on iPhone or iPad

Tap **Play** on a source to enable audio. Audio activation responds to the end of touch, click, and keyboard interactions, and works with interaction sounds muted. Compatible Safari versions request a media playback session; older versions use a local silent audio element to select the same media route without changing the assembly's audio circuit.

When you return from another tab or unlock the screen, the app attempts to resume if the session was already activated. If the system still blocks audio, tap **Play** again. Check media volume and whether output is routed to the device speakers, headphones, or another Bluetooth/AirPlay device. Sources in restored projects start paused.

## Only one side plays

Check L/R cables, balance, and per-channel gain. A speaker with a mono input must receive its intended channel. Use a test signal on L and then R to isolate the issue.

## The turntable is too quiet or sounds wrong

Check whether its output is set to LINE or PHONO, and whether the destination matches. PHONO needs appropriate preparation; LINE should not pass through another phono input.

## The sound distorts or feels overloaded

Lower the source or previous stage. Check gain, volume, EQ boosts, and mixer channel summing. Review load and distortion warnings before trying to compensate with another control.

## The plug fits but the connection is rejected

Connector format does not define signal level. Check input/output direction and whether the destination accepts line, phono, headphone, or amplified signal. Passive adapters do not convert these levels.

## A device appears damaged

Simulated damage may occur after confirming an incompatible-connection warning. Replace the device from the catalog and build a compatible path. Opening and closing a project does not clear this state.

## Personal music will not load

Try a different format supported by your browser, such as MP3 or WAV. Check that the file is intact and read the source panel's message.

## My assembly disappeared

Storage is local and tied to the browser and address used. Reopen the app from the same location. To preserve or transfer assemblies, export a project and keep the downloaded file.

## The interface has no styling

Check internet access and make sure the app folders stayed together after extracting the ZIP. The interface uses external styling resources; device fonts and textures also rely on files included with the app.

## Can I use these values as measurements of real equipment?

No. Readings belong to the simulator. They illustrate relationships and behavior; they do not replace measurements, manufacturer specifications, or installation design.

## Visual checks for a silent system

<details>
<summary>Show the troubleshooting diagram</summary>

```mermaid
flowchart TD
    A{"Is the source playing?"} -->|"No"| B["Click/tap and start the source"]
    A -->|"Yes"| C{"Do meters show a signal?"}
    C -->|"No"| D["Check input, power, cables, and file"]
    C -->|"Yes"| E{"Is listening enabled without mute or protection?"}
    E -->|"No"| F["Review SOLO/MUTE, load, and warnings"]
    E -->|"Yes"| G["Check volume, device output, and browser tab"]
```

</details>

## A panel is missing or its title changed

The floating properties panel opens when one device is selected and closes when it is deselected. It stays within the canvas and leaves the top and left bars unobstructed. Multi-selection keeps it closed. The selected device name appears in the panel header; on phones, use the Properties icon.

## Sound-signature markers differ from a graph peak

Each **Sound signature** marker represents the average across a frequency band, not its highest peak. Bass uses 60–200 Hz, midrange 300–2,500 Hz, and treble 5,000–12,000 Hz. Curve and markers share the 0 dB reference and do not include global volume compensation. See the [visual examples](Assinatura-sonora).

## Noise controls have no text

The icons represent levels: four noise buttons, from none to high, and three wow waves, from low to high. Hover or navigate by keyboard to identify each button. The active choice is highlighted.

## Undo does not restore an audio setting

The toolbar history is **Undo/Redo movement**. It restores positions, including groups carried by furniture. Use **Restore Settings** to reset a device's supported adjustments; export a project to preserve an entire assembly.

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
