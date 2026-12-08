---
title: Effect Presets
layout: default
---
# Effect Presets

Effect presets are reusable, parameterised recipes for how a property should behave over time.
A preset encodes the *shape* of the effect — "move in a circle", "fade between two colours", "sweep pan from side to side" — but leaves the specific numbers (radius, speed, colours, duration) as **hints** that you fill in when you pick the preset in the editor.
Presets live in a shared library so the same recipe can be reused across many cues and fixtures.

## Using Presets

Switching the property pane's `Mode` toggle to `Preset` reveals the preset selector:

![Preset selection panel](images/prop-cue-preset-panel.png)

 * (1) The preset dropdown lists every preset whose target property matches the editor you are on; a Position editor only sees Position presets, a Colour editor only sees Colour presets, and so on.
 * (2) Hint fields appear below the dropdown — one per hint declared by the chosen preset. They carry the preset's defaults on first pick; dial in what you want for this step.
  * (3) If your hint values would make the preset misbehave (for example asking for a 5 second color cycle inside a 4 second step as shown above), a red warning line spells out what will happen so you can adjust before applying.

Once the hint values look right, use the `Apply` button on the property editor to store the preset assignment on the current step (or on every selected fixture row of that step).

### Bundled Presets

The following presets ship with the editor:

<table style="padding: 10px;">
  <thead>
    <tr>
      <th style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Preset</th>
      <th style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Property</th>
      <th style="padding: 5px;border-bottom: 1px solid;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Circle</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Position</td>
      <td style="padding: 5px;border-bottom: 1px solid;">Projects a circle of given apparent <code>size</code> onto a wall or ceiling <code>distance</code> units away. One full rotation takes <code>seconds</code>. Additional hints cover the fixture's pan/tilt mechanical range and the centre position; the motion is automatically clamped to half the smaller of the two ranges so the fixture never hits a hard stop.</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Star</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Position</td>
      <td style="padding: 5px;border-bottom: 1px solid;">Traces an <em>n</em>-pointed star. Hints cover the point count, size, duration and the centre of the pattern.</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Pan Sweep</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Position</td>
      <td style="padding: 5px;border-bottom: 1px solid;">Sweeps the pan channel from min to max and back. Useful for audience washes.</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Tilt Sweep</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Position</td>
      <td style="padding: 5px;border-bottom: 1px solid;">The vertical analogue — sweeps tilt from the floor to the ceiling and back.</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-right: 1px solid;">Color Change</td>
      <td style="padding: 5px;border-right: 1px solid;">Color</td>
      <td style="padding: 5px;">Fades continuously between two configurable colours over <code>seconds</code> (one full back-and-forth cycle). Colours are HSI values; the hint fields expose a colour picker.</td>
    </tr>
  </tbody>
</table>

The description shown in the preset editor (see below) spells out every hint and the units it expects — refer to that for the authoritative details of each preset.

### Transition Requests

A preset emits a stream of keyframe requests, and each keyframe can request a specific transition curve for every channel it touches.
The curves are the same five documented in the [transition table of the Cue Filter page](Cues#using-the-timeline-editor) (`lin`, `edg`, `sig`, `e_i`, `e_o`).
When the host editor also picks a default transition, the preset's per-channel request wins.
Inherently discrete channels — gobo slot number, pan/tilt curve selection, prism selection — are always rendered with the stepped `edg` curve regardless of what the preset requests.

### User Presets

The editor loads preset JSON files from two places:

 1. The built-in preset directory shipped with the editor.
 2. `~/.local/share/missionDMX/cuepresets/` — your personal user directory.

Dropping a `*.json` file into the user directory makes it appear in the preset dropdowns the next time the library is reloaded (which happens automatically after a save from the preset editor dialog).
A user preset whose `name` matches a bundled one *shadows* the bundled copy in the dropdown; the built-in JSON on disk is left untouched, so deleting your user file reverts to the shipped version.

## Authoring and Editing Presets

New presets can be composed, and existing ones adjusted, from the preset editor dialog.
Open it via `Tools → Preset Editor` in the main menu.

![Preset editor dialog](images/preset-editor-dialog.png)

 * (1) `Load preset…` pre-populates the dialog from an existing preset (either a bundled one or one from your user directory). `Open preset folder` opens the user preset directory in your file manager so you can sort, rename or delete files by hand.
 * (2) The metadata form holds the `Applies for` property — which property family the preset targets — plus a `Name` (also the identifier shown in the dropdown) and a `Description` that is shown to the user when they pick the preset. Only presets whose `Applies for` matches the current editor tab appear in the host editor's dropdown.
 * (3) The `Hints` table is the list of parameters a user fills in when they pick the preset. Each row carries an `id` (also the label shown in the preset panel), a `type` (`float`, `int` or `color`), a `default` value, and optional `min` / `max` bounds for the spin box. `+ Add hint` appends a new row; the `x` button on each row removes it.
 * (4) The `Keyframes` table encodes what the preset does. Each row is a keyframe request: a `duration` column holds a Jinja expression that evaluates to seconds (hint ids are available as template variables; for example `{{ seconds / 16 }}`), and each remaining column pair carries the Jinja expression for one of the output channels along with its transition curve. Leave the transition at `(inherit)` to defer to the one picked by the host editor. `+ Add keyframe` appends a new row at the bottom.
 * (5) `Save` writes the JSON back to the user preset directory and reloads the library so open editors see the change on their next refresh; `Cancel` discards the edits.

### Warnings

Presets can also carry a `warnings` block — one or more `when` / `message` pairs where `when` is a Jinja expression that evaluates to true when the warning should fire and `message` is the (templated) text shown in the preset panel's warning area.
The expressions see the hint values plus the built-in variables `step_duration_seconds` and `child_count`, so a preset can warn about overrunning a step, too few fixtures for a stagger, duplicate colour choices, and so on.
Warnings are only editable through direct JSON editing today — the preset editor dialog preserves them on round-trip, but does not yet expose a GUI for them.

### JSON Schema

The authoritative JSON schema for preset files is published alongside the other Mission DMX format schemas: [`FormatSchemes/effect_preset_schema.json`](../../FormatSchemes/effect_preset_schema.json).
Hand-written preset files that validate against it load without warnings in the editor log.
