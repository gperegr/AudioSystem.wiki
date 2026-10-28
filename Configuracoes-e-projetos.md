# Settings and projects

## Presentation and navigation

Use **Settings** to choose the canvas theme and grid. While dragging, a device follows the pointer with a subtle shadow. The mouse wheel zooms around the pointer. **Fit selection** (**C**) smoothly frames selected devices, or all devices when none are selected.

The left catalog stays visible, using one column on phones. Selecting one device opens its floating properties panel within the canvas, without covering the top bar or catalog. Deselecting or multi-selecting closes it. Selected equipment gets a highlight outline; hovering uses a different color. Search matches name, function, connector, or signal and stays open while it contains text. On touch screens, press and hold to move a device or enable **Touch Mode** to drag immediately.

Under **Listening → Room acoustics**, three icon buttons choose **Near-field listening**, **Small Room**, and **Large Room**. Hover to see their names; the selected option is highlighted. **Intensity** adjusts reverberation for the selected environment.

Menus retain native touch scrolling and add smooth, inertial mouse-wheel scrolling. At either end, items give a small elastic response before returning.

New assemblies use **Room** for the background, **Industrial Loft** for the room, **Late afternoon** for time of day, and the **Dots** grid. In **Settings → Appearance → Background**, the other backgrounds are **Light**, **Graphite**, **Midnight blue**, and **Sepia**. Selecting **Room** reveals a room selector and **Time of day**. Choose **Studio**, **Listening room**, or **Industrial loft**, each with **Dawn**, **Late afternoon**, or **Night**. The floor is part of the scene artwork: carpet in the studio, wood in the listening room, and concrete in the loft. Older saved scenes open as their corresponding illustrated options.

Each room uses an illustrated WebP image with softened detail and texture so the equipment remains prominent. Earlier photographic images remain in the assets but are not in the menu. The background contains no fixed furniture or audio equipment; add those on the canvas. Invisible virtual light sources aligned with room windows contribute to device lighting and dynamic shadows. At dawn the window light is strongest; late-afternoon light is warm; at night the windows darken and user-added lamps shape the room. Floating particles are larger and more numerous in beams at dawn and late afternoon. Knobs, keys, sliders, and plugs have distinct heights and contact shadows. Shelves and furniture sides shade their interiors, while devices in openings stay visually in front of the rack background. Furniture and equipment near the floor cast soft shadows onto it. The effect is visual; the view stays frontal and audio connections do not depend on it.

The art direction combines mid-century materials with indie-game illustration, warm amber light, and subtle depth. The background has less contrast and sharpness than the equipment. When the scene or time changes, the new image fades in over about one second.

As you pan or zoom the canvas, scene art moves at a different rate from equipment. Pointer movement alone does not change parallax. The room artwork extends far enough to support 50% zoom on wide screens without changing furniture or equipment dimensions. The floor meets the wall without fading away; devices can extend slightly onto it while remaining in the assembly area.

The **DEBUG** category is hidden by default. Enable **Settings → Developer mode** to show **Controls · Demo** in the catalog. This preference is remembered in the browser. Virtual scene lights work without test objects on the canvas. Background, scene, time, grid, zoom, and canvas position are also remembered in the same browser and address; saved projects retain their presentation choices.

Turn off **Connection guidance** in Settings to explore incompatible connections without hints or highlights. This does not remove the physical rule that different plug formats cannot connect. When guidance is enabled, hover explanations appear after one second; keyboard focus shows them immediately.

## Device controls

Adjustment knobs use ten fixed steps. The knob moves smoothly between steps and shows its numeric value while adjusting. A center mark helps identify neutral tone and balance settings. Input selectors and tuners retain their own step counts.

**RESTORE SETTINGS** appears only on devices with restorable adjustments. Passive speakers and other models without their own settings do not show it. **SOLO**, **MUTE**, and **CLEAR SOLO AND MUTE** remain available on supported listening outputs.

The properties panel has **fixed compact spacing**, including on smaller screens. Its header shows the selected device name; power and on/off state are indicated by the device's own button. Deselect to close the panel. It has no X button.

## Furniture and audio desks

From **Furniture**, add a rack, shelf, or **Audio Desk**. Place equipment on shelves or the desktop. Furniture does not magnetically attract devices: position them with the intended clearance and grid in mind. Compatible equipment displays automatic feet only when there is a small gap between its base and the supporting surface. The feet height follows that gap and stays behind the device. Automatic feet disappear as soon as the device touches the surface. Placement has no drop animation. Turntables restore their original feet; when automatic support is needed, it starts at the cabinet so no gap appears above the feet.

The **Audio Rack** and **6-Shelf Rack** have 194 px clear openings for low and medium devices. The **Tall-Bay Rack** has four 244 px openings; the **Tall-Bay 6-Shelf Rack** has six openings of that height for medium and tall equipment. Furniture appears alphabetically in the catalog. The wooden racks have opaque, shaded backs.

Dragging a piece of furniture carries devices fully within its openings or supported by its surfaces, including direct contact and gaps up to 20 px. Stacks on those devices move too, even across several levels. Shelves supported by another piece of furniture carry their contents. Relative distances remain stable while moving and at the work-area edges; nearby devices without a support relationship stay in place.

Customize the desk:

1. Select **Audio Desk** and open **Desk environment** in the side panel.
2. Under **Surface**, choose **Wood**, **Felt**, or **Studio**. **Material** still changes the furniture structure.
3. Enable **Acoustic panel** if desired; the desk starts without one.
4. Independently toggle **Records**, **Sleeves**, **CDs**, and **Lamp**. Combine them or keep the desk clear.

**Records** adds an LP; **Sleeves** adds correctly sized covers. **CDs** shows a smaller disc in a clear case. The **Lamp** has a base and articulated arm. Accessories sit visually on the desktop. The lamp emits strong yellow light and affects equipment reflections and shadows; removing it removes its light source.

Decoration follows the furniture and does not intercept clicks or drags intended for equipment. Desk choices are included in autosave and project export. **RESTORE SETTINGS** returns to wood without an acoustic panel or decorative objects.

The **Pendant light**, in **Furniture**, follows the ceiling with a cable that adjusts to its position. Its filament bulb emits strong yellow light; the shade blocks light above its lower opening. Three wall sconces—**Industrial**, **Dish**, and **Filament**—also light equipment and the scene. These lights can be repositioned and are saved with the project.

## Device motion

Motion stays on device components: inertia on needles, tape reels during playback, and gradual turntable start/stop. LEDs glow subtly; the full interface does not pulse to music.

System or browser **reduced motion** is respected: decorative rotation pauses, while needles continue to indicate the level without the inertia animation.

## Sound and listening environment

**Interaction sounds** adjusts or mutes button, connection, and movement effects. Scrolling the catalog by mouse or touch adds a subtle gear sound that follows scroll speed: clicks accelerate with the list and spread out and soften as it slows and coasts. The effect stops when scrolling stops and is silent at zero interaction volume. Its initial level has been raised. Overall playback is also louder; use device volume and gain to set listening level.

**Room acoustics** adds reverberation to the final listening output. At zero intensity, the effect is absent. This is not a prediction of a real room's acoustics.

## Autosave

When the browser allows it, the assembly is saved locally. Check the save status. Data belongs to the browser and address used to open the app; it is not automatically synchronized between browsers or computers.

Clearing browser data, using a private session, or opening local files may limit persistence. Keep exported copies of important projects.

## Export a project

Choose **Export project** to download a copy of the assembly. It includes positions, connections, settings, and available loaded audio files. Large music files increase the export size.

Before sharing, remember the export may contain your music. Share only material you are allowed to distribute.

## Open a project

Choose **Open project** and select an exported file. This replaces the current assembly, so export anything you want to keep first. Sources are paused after restoration; resume playback when ready.

If an audio or connection warning appears, check the source, cables, and loaded filename. If the project copy does not include a required audio file, you may need to load it again.

## Cables and movement history

Select a cable to open **Organize cable**. Set a label and color, choose visibility, and set slack to **Taut**, **Normal**, or **Loose**. Hiding changes its appearance only; the connection continues to carry audio. Cable settings are saved with the project.

![Cable panel with label, color, visibility, and slack controls](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/organizar-cabo.png)

The top-bar **Undo movement** and **Redo movement** arrows restore positions, including groups carried by furniture. Shortcuts: **Ctrl/Cmd + Z**, **Ctrl/Cmd + Shift + Z**; **Ctrl + Y** also redoes. This history does not undo audio settings, deletions, or every project edit.

## Where your assembly is saved

<details>
<summary>Show the project-storage diagram</summary>

```mermaid
flowchart TD
    M["Assembly and settings"] -->|"Autosave"| N["Same browser and address"]
    M -->|"Export project"| F["Project file and available audio"]
    F -->|"Open project"| R["Replaces current assembly"]
    R --> P["Sources paused: start manually"]
```

</details>

Save status reports when the app could not confirm stored audio. Export is the copy you can keep outside the browser; changing only the app address does not transfer local storage.

![Audio Lab Settings menu and project actions in English](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/configuracoes.png)

---

[Wiki home](Home) · [Setup examples](Exemplos-de-montagem) · [Troubleshooting](Problemas-frequentes)
