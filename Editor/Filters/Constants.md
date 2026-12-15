---
title: Constants
layout: default
---
# Constants

Constants are filter outputting a static value.
There exists one constant per data type as well as one for positions, explained below.
The content of positions can be updated during the show.

## position constant
- Type name: `PanTiltConstant`
- Reference: [PanTiltConstantVirtual](./VirtualFilter/constants.md#position-constant)
- Input channels: None
- Output channels:
  * `pan8bit`: the pan in 8 bit of the position
  * `tilt8bit`: the tilt in 8 bit of the position
  * `pan16bit`: the pan in 16 bit of the position
  * `tilt16bit`: the tilt in 8 bit of the position
- Configuration:
  * set the position with the mouse or joystick control
  * `8bit` makes the 8bit values available
  * `16bit` makes the 16bit values available
- Edit UI
  * show UI applied
- Show UI
  * position controllable with mouse
    - on changes an update message gets send to fish
  * `allow changes from joystick` allows also changes from joystick for this filter

## "Send Feedback to GUI" toggle
![Number-constant settings widget with the Send Feedback to GUI checkbox.](images/number_constant_settings_feedback.png "Send Feedback$

The number-constant settings widget (`NumberConstantSettingsWidget` in
`src/view/show_mode/editor/node_editor_widgets/number_constant_settings_widget.py`) exposes a *Send Feedback to GUI* checkbox (1).
Toggling the checkbox flips the filter's `filter_type` between the regular and the responding variant — ticked ⇒ type id
`71` / `72` / `73`, unticked -> `0` / `1` / `2`. The toggle is only wired for the 8-bit, 16-bit and float constants; the colour
constant has no checkbox.
