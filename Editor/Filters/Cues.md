---
title: Cue Filter
layout: default
---
# Cue Filter

Cue filters allow you to record changes to a range of predefined channels marked at a given time (called *cue*).
Using control widgets in the show UI or CLI commands, the current running cue can be changed, paused, stopped or restarted.
Based on user setting for a given cue, the current values are hold, the cue gets restarted or the next cue is played once the cue finished.

Typical use cases of cue filters are building theatre cues using one large configuration or having multiple filters controlling small features that can be used to compose complex behaviors while busking.

## Editing Cues

If you open the settings of a cue editor you'll be greeted with a dialog asking you if you'd like to switch to preview mode or would like to stay at the current show configuration.

![Screenshot of dialog asking user to switch to live preview of cue filter](images/cues-greeting.png)

If you say no here, the current running show will continue without interruption.
If you say yes, the show file will be reapplied with the cue filter accepting the current entered channel data as live preview.
The latter is quite helpful while building show files.

At any given time only one cue filter (or sequencer filter for that matter) should be in live preview mode.
If a filter was in live preview mode and its settings panel gets closed, it will be reverted to normal configuration.

### Channel Management

The first thing that should be done with a fresh cue filter is adding channels.

![Screenshot of cue channel management](images/cues-channels.png "Channel Management")

Channels can be added using the `Add Channel` or `Add multiple Channels` buttons.
The first one only asks for a channel name and data type for a single channel. The second one opens up a dialog allowing the user to automatically add a range of channels.

![Dialog to add a range of channels](images/cues-multi-channel-add.png)

This allows the user to specify a naming template and channels to be created with this template. Finally, the user has to specify the number of sets to create.
In the above example, a total of 8 channels with `16bit` data type are going to be created. Their names range from `MH1_Pan` to `MH4_Tilt`.

Each added channel is listed in the timeline editor below.
Channels that have been accidentally generated (or aren't required anymore) can be removed using the `Remove Channel` button.
In this case, a dialog opens up and allows selection of the channels to be removed.

Once channels have been added, the settings panel should be closed and the new output channels of the filter should be connected to their destinations.
Once this is done, the settings can be reopened and the cues can be programmed (preferably in live preview mode).

### Cue Management

New Cues can be added using the `Add Cue` button. Pressing it will add a new cue with empty title to the cue list.

![Table listing cues and their properties](images/cues-cuelist.png "Cue List")

This list provides the name of the cue, its length as well as its end action. This way one can see the flow of cues with a single look.

The name of a cue can be altered by right clicking its entry, followed by the selection of `Rename Cue`.
Besides renaming, the context menu also allows moving the cue around, duplicating it as well as deletion.

### Using the Timeline Editor

The timeline editor consists out of the channel list and the keyframes (2) that are laid out through their time slots.
The cursor (3) can be moved by clicking on the time code bar (1) at the top or by turning the control desk jog wheel. The seven segment displays on the control desk display the current time code as well.

By clicking the plus and minus buttons, or by holding the zoom button while simultaneously turning the jog wheel, the time frame (i.e. zoom level) can be changed.

If the user clicks the record button on the control desk (if in live preview mode) or inside the GUI, a set of key frames are inserted at the current location with the selected transition types and currently dialed in values.
Clicking a key frame will load the settings of the set into the current live preview if the mode was chosen. Clicking them a second time opens up a dialog which allows the user to change the settings of the selected frame.

![Timeline widget with different key frames](images/cues-timeline-widget.png "Timeline Widget")

The following transition types are available:

<table style="padding: 10px;">
  <thead>
    <tr>
      <th style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Key</th>
      <th style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">Curve</th>
      <th style="padding: 5px;border-bottom: 1px solid;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">lin</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;"><img src="/docs/Filters/images/cue-trans-lin.png" alt="Linear curve" height="32"></td>
      <td style="padding: 5px;border-bottom: 1px solid;">Linear Transition from last key frame to current</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">edg</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;"><img src="/docs/Filters/images/cue-trans-edg.png" alt="Edge Transition" height="32"></td>
      <td style="padding: 5px;border-bottom: 1px solid;">The transition to the current value occurs instantly</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">sig</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;"><img src="/docs/Filters/images/cue-trans-sig.png" alt="Sigmoidal Curve" height="32"></td>
      <td style="padding: 5px;border-bottom: 1px solid;">The transition from the last frame to the current follows a sigmoidal curve.</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;">e_i</td>
      <td style="padding: 5px;border-bottom: 1px solid;border-right: 1px solid;"><img src="/docs/Filters/images/cue-trans-e-i.png" alt="Ease In" height="32"></td>
      <td style="padding: 5px;border-bottom: 1px solid;">Transition starts slowly with increasing speed</td>
    </tr>
    <tr>
      <td style="padding: 5px;border-right: 1px solid;">e_o</td>
      <td style="padding: 5px;border-right: 1px solid;"><img src="/docs/Filters/images/cue-trans-e-o.png" alt="Ease In" height="32"></td>
      <td style="padding: 5px;">Transition starts fast with decreasing speed</td>
    </tr>
  </tbody>
</table>

Using the `Record from image` button, the color channels at the current cursor location can be filled with pixel data from a selected image.
The opening dialog queries the user to select an image asset. The provided image should provide at least as many pixels as there are channels to be filled.
Otherwise the remaining channels will be filled in blank.

Using the radio buttons, the traversal can be switched from column-first to row-first. This option affects the filling order of channels and should match the layout used in the show file.
Usually, this matches the layout used by the controlled fixtures.

Below, the user may enter the after how many channels the cursor should wrap to the next row (or column). Leaving the value at `0` causes the wizard to use the dimensions of the provided image.
Use this option if your image does not provide the exact dimensions of your pixel matrix.

Submit the entry by clicking the accept button.

### Settings panel

The general settings panel provides settings modifying the behavior of the entire cue filter as well as the current selected cue.
It consists out of
 * A section widget to select the end action of the current selected cue (1)
 * A check box to enable restarting the current active cue on received play command (2)
 * A zoom indicator (3) and buttons to zoom without requiring a connected controller
 * A selector for a default cue that will be started on filter loading
 * (If applicable) a checkbox to enable inter scene state persistence

![General settings panel of cue editor](images/cues-general-settings.png "General Settings Panel")

The following end actions are available:
 * Hold current Values: If the cue reaches its end, execution is paused and all values are maintained. Use this setting to build transitions into static configurations.
 * Restart Cue: If the cue reaches its end, the same cue will be scheduled again. Use this setting to build repeating effects.
 * Jump to next cue: At the end of the current cue, the next cue from the stack will be scheduled.

## Control UI Widget

In order to control a cue filter from the show UI, a special widget, called `Cue Control`, exist.

![Cue Control Show UI widget](images/cues-control-widget.png "Cue Control Widget")

The following functionality is provided:
 * Resume Playback of current active cue (1)
 * Pause Playback of current active cue (2)
 * Restart Playback of current active cue (3)
 * Stop Playback of current active cue (4)
 * Load selected cue and begin playback immediately (5)
 * Load selected cue and begin playback once the current active cue reached its end (6)

The time code label (7) displays the current cursor position in the current active cue as well as it length.
The current active cue is also displayed by a play or pause icon (depending on state) in the cue stack display (8).
Besides listing of cues, they can also be selected for loading.
Finally each cue control displays the connected cue filter (9).

## Property Cue Filter

The Property Cue Filter is an alternative way to author cues.
Rather than recording raw channel values on a timeline, the filter lets you pick the fixtures and the fixture capabilities you want to drive, and then compose cues as ordered *steps* where each step holds per-property assignments (dimmer, position, color, gobo, beam, focus, frost).
Values can be dialled in directly or driven by shared [effect presets](Presets).

The filter is available in the node palette under the `Effects` category as `Property Cues`.
It compiles down to the same machinery as the channel-based cue filter above, so the [Cue Control show-UI widget](#control-ui-widget) drives both kinds of cues the same way.

### Configuring Fixtures

The fixture configuration wizard opens automatically the first time the editor is opened on a fresh filter.
It can be re-opened at any time using the `Configure fixtures…` button in the editor.
The first page lets you pick what the filter should drive:

![Fixture picker](images/prop-cue-wizard-fixture.png)

 * (1) Individual fixtures from the stage.
 * (2) Fixture groups from the stage (members are included transitively).
 * (3) Custom fake fixtures — placeholder outputs with just dimmer and colour, useful when the filter should hand off into downstream filters that have no real OFL fixture behind them.
 * (4) `Add custom fixture…` / `Rename custom fixture…` manage the entries under the Custom Fixtures root.

Removing a previously selected fixture or group loses the per-fixture settings stored for it in all cues of this filter; the editor shows a confirmation dialog in that case.

The second page offers the capabilities the filter should drive:

![Capability picker](images/prop-cue-wizard-capabilities.png)

 * (1) Only the capabilities actually present in at least one of the selected fixtures are offered. Tick the ones you want to control from this filter. Custom fake fixtures always add dimmer and colour.
 * (2) The hint text at the top tells you when no capabilities could be derived from the current selection and suggests picking a different set of fixtures or coming back later with capabilities added manually.

When a new fixture is added later and cues already exist, the filter copies the per-step assignments from the closest already configured sibling (same group, then nearest shared ancestor) onto the new fixture, so a new lamp placed into an already-programmed rig immediately participates in every cue instead of starting from blank.

### Editor Layout

![Property-cue editor](images/prop-cue-editor.png)

 * (1) The cue table lists every cue in order with its name and step count. Double-click a Name cell to rename a cue in place, or right-click a row for the `Rename Cue` / `Duplicate` / `Move Up` / `Move Down` / `Delete` menu.
 * (2) The buttons below manage cues and steps: `Add cue`, `Delete cue`, `↑ Cue`, `↓ Cue`, `Add step`, `Delete step`, `↑ Step`, `↓ Step`. You cannot delete the last remaining step of a cue.
 * (3) The General settings group modifies the behaviour of the whole filter and of the current selected cue — see [General Settings](#general-settings) below.
 * (4) `Configure fixtures…` re-opens the wizard. `Start preview` reloads the show into live preview mode. `Play` / `Rewind` drive playback while preview is active - see [Live Preview](#live-preview-1) below. `Cancel` clears assignments on the current selection (two-step; see below). `Save as new cue` appends a new cue derived from the current selection.
 * (5) The step and fixture tree lists the steps of the current selected cue with their children.
 * (6) The property pane below the tree is where you dial in the per-property values.

### Step and Fixture Tree

Each step is a top-level row showing the step name, its duration and its fade-in time.
Its children are the fixtures, fixture groups and custom fixtures selected via the wizard.
The columns to the right of the name / fade-in pair are a one-line digest of the assignment stored for that step or fixture row and property.
A dash means no assignment is stored, a preset name means a preset is in use, and a short digest (for example `0.80` for dimmer or `210.0,1.0,0.9` for a colour) is shown when a manual value is stored.

Click a step row to edit step-level timings and to set assignments that apply to every selected fixture of that step.
Click a fixture row to override just that fixture.
`Ctrl`-click or `Shift`-click to pick several fixture rows under the same step; the next `Apply` is then written to every one of them.

### Property Pane

![Property pane](images/prop-cue-property-pane.png)

 * (1) When a step row is selected in the tree above, the Step editor appears here and lets you edit the step's `Name`, its `Duration` in seconds and its `Fade-in` in seconds. Edits are applied as soon as you leave the field — there is no `Apply` button on step timings.
 * (2) The property tabs select which property to edit: `Dimmer` (brightness and strobe), `Position` (pan / tilt and curve selection), `Color`, `Gobo` (per-wheel slot and optional shake), `Beam` (zoom / iris / prism), `Focus` and `Frost`. Tabs for capabilities the current selected fixture does not support are greyed out. An asterisk (`*`) in front of a tab's label indicates that an assignment is stored on this step for that property.
 * (3) `Apply` writes the dialled-in values to the model. `Remove assignment` drops the assignment for the current (step, fixture, property) tuple so the fixture falls back to the previous step or to the compiler's default.
 * (4) `Mode` toggles the panel below between `Manual` (free-form values) and `Preset` ([effect presets](Presets) picked from the shared library).
 * (5) The manual value form carries the property-specific inputs. For dimmer these are `Brightness`, `Strobe frequency` and `Duty cycle`; other properties expose the controls that make sense for them (pan / tilt for position, a colour picker per segment for colour, and so on).
 * (6) The Distribution group controls how the values are spread across the children of a step-level or multi-fixture assignment — see [Distribution](#distribution) below.
 * (7) The `Transition` dropdown picks the curve used from the previous step to this one. The curves are the same five documented in the transition table above (`lin`, `edg`, `sig`, `e_i`, `e_o`). Preset JSON files may additionally override the transition per channel.

#### Preset Mode

Switching `Mode` to `Preset` reveals the shared preset selector:

![Preset selection in the property pane](images/prop-cue-preset-panel.png)

 * (1) The preset dropdown lists every preset whose target property matches the current editor tab.
 * (2) Hint fields appear below the dropdown — one per hint declared by the chosen preset. They carry the preset's defaults on first pick; dial in what you want for this step.
 * (3) If your hint values would make the preset misbehave (for example asking for a 5 second colour cycle inside a 4 second step as shown above), a red warning spells out what will happen.

See the [Effect Presets](Presets) page for a description of the bundled presets, the user preset folder and how to author your own.

#### Distribution

Distribution decides what each child fixture sees when a single `Apply` targets several of them (step-level assignment, group member fan-out, or a multi-selection in the tree):

 * `Constant` — every child sees the same values at the same time.
 * `Linear` — each child is delayed by `amplitude * phase_offset` seconds compared with the previous one (useful for chases).
 * `Sine` / `Cosine` — the delay traces the chosen curve across the child indices, remapped to `[0, amplitude]` seconds (swelling waves).
 * `Sawtooth` — the delay ramps linearly from `0` to `amplitude` across the children, wrapping every `2π` radians of phase.

The `Introduction delay only` checkbox restricts the stagger to the first time the step is entered (useful for a single wave at the start of an otherwise static look).

If the computed stagger span exceeds the step duration, a red warning spells out exactly what will happen: intermediate steps clamp overflowing children to the last tick of the step (collapsing the stagger), whereas the last step of a cue instead extends past its declared end.

### Live Preview

Clicking `Start preview` reloads the show with the filter in preview mode so you can audition edits against the real rig without committing them.
The on-screen `Play` / `Pause` and `Rewind` buttons start, toggle and reset playback.
Playback follows the row you have selected in the cue table and the step tree, so pressing `Play` always drops you in at the right place for the edit you are working on.
`Stop preview` (or closing the editor) reverts the show to its live configuration.

#### Cancel

`Cancel` clears assignments on the current selection progressively:

 * The first press drops only the assignment of the currently active property tab (the one you are looking at) on the currently selected fixture, group or step.
 * A second press *in the same context* drops every property assignment on the primary selection — useful for wiping a fixture row (or a whole step) back to the compiler's defaults in one follow-up click.
 * Any other action — changing step, changing fixture row, switching property tab, re-selecting the cue — resets the counter, so the next `Cancel` starts over as a first press.

#### Save as new cue

`Save as new cue` appends a brand-new cue to the list, built from the current selection:

 * If a **step row** is selected, the entire step (name, duration, fade-in and every per-node assignment) is deep-copied into the new cue's single step.
 * If one or more **fixture / group rows** are selected under a step, the picked buckets are merged and promoted to the new step's step-level (`""`) assignment, so the new cue applies the selected look to every child of its own (empty) selection. When the selection picks the same property across multiple fixtures, the later entry wins.
 * The new cue's step inherits the source step's timings; its name gets a ` (new)` suffix so you can tell it apart from the original.

### X-Touch Integration

While preview mode is active and an X-Touch is attached, the console drives the editor directly.
The generic transport behaviour (jog wheel, time codes on the seven-segment display, generic button LED semantics) matches the channel-based cue filter — see [Using the Timeline Editor](#using-the-timeline-editor) above for those.
The Property Cue Filter adds the following bindings while the editor is in preview mode:

 * `PLAY` — toggles play / pause. The LED is solid when paused and blinks while playing.
 * `STOP` — rewinds to the start of cue 1 and pauses.
 * `FF` — advances one step; wraps into the next cue when the current step is the last one.
 * `REV` — goes back one step; wraps into the previous cue's last step.
 * `LATCH` — appends a new step to the current cue.
 * `READOFF` / `GOTO` — hold to switch the arrow keys into step-cursor mode; `Up` / `Down` then move between steps instead of fixtures within a step. The LED blinks while held.
 * `ALT` — hold to switch `Left` / `Right` into property-tab cycling. The LED blinks while held.
 * `TOUCH` — opens a non-blocking dialog to set the current step's duration in seconds.
 * `Up` / `Down` arrows — move the fixture-selection cursor inside the current step (or the step cursor while `GOTO` is held).
 * `Left` / `Right` arrows — collapse / expand the current step row (or cycle through enabled property tabs while `ALT` is held).
 * `ENTER` — applies the currently visible property editor. The LED blinks when there are unsaved edits and goes solid after you apply.
 * `CANCEL` — mirrors the on-screen `Cancel` button (two-step clear; see [Cancel](#cancel) above). LED is solid while preview is active.
 * `SHIFT` — mirrors the on-screen `Save as new cue` button. The global `SAVE` key keeps its show-file-save meaning and is deliberately not re-purposed by this editor. `SHIFT`'s LED is solid while preview is active.
 * Faders — the currently linked bank set is rebuilt whenever the selection changes. Each fader is wired to a sub-channel of the active property for the currently selected fixture(s); moving a fader writes straight into the model (debounced so a burst of hardware updates only restarts the preview thread once) and the preview thread picks the change up on the next frame.

The seven-segment display shows the current preview time code within the active cue, same as for the channel-based cue filter.

### General Settings

The `General` group above the main splitter carries per-filter and per-cue toggles:

 * `End action` (per cue) — one of `Hold current values`, `Restart cue` or `Jump to next cue`. Same meaning as for the channel-based cue filter above.
 * `Restart on play` (per cue) — when set, sending a `play` command to this cue while it is already active resets it to the beginning instead of resuming from where it was paused.
 * `Enable persistence` (per filter) — preserves the active cue, step and timecode across scene changes so returning to the scene continues where it left off.
 * `Default cue` (per filter) — the cue that is loaded when the filter is first started. Defaults to `No default cue`.

### Cue Control UI Widget

The [Cue Control show-UI widget](#control-ui-widget) described above drives the Property Cue Filter without any additional configuration on your part.
The filter exposes the same transport interface to the control surface, so the cue stack, playback buttons and time-code label behave identically.

