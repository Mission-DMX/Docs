---
title: Universe vFilter
layout: default
---
# Universe vFilter

The Universe vFilter is the standard way to drive a patched fixture from a scene. Instead
of hand-wiring a universe output filter plus one adapter per channel, you drop a single
node, point it at a fixture, and the editor exposes one input per logical control the
fixture offers (dimmer, pan, tilt, colour, colour wheel, …). Channel layout, data-type
conversions and sensible defaults for anything you leave unconnected are handled for you.

## Adding one to a scene

There are two ways to add a Universe vFilter to the currently open filter page.

### Shortcut: double-click a fixture in the Show Browser

The quickest option is to open the **Fixtures** tree in the Show Browser on the left
side of the editor and double-click a patched fixture. A Universe vFilter bound to that
fixture is placed on the currently open filter page, below the existing nodes.

![Double-click a fixture in the Show Browser to add a Universe vFilter for it.](images/universe_vfilter_double_click.png "Double-click a fixture")

### From the filter palette

Alternatively, drag the *Universe (VFilter)* entry from the filter palette onto the
canvas and pick the target fixture in the settings dialog.

## Settings dialog

Double-click the node (or open its settings from the context menu) to see the dialog
below.

![Universe vFilter settings dialog showing the linked fixture and its exposed inputs.](images/universe_vfilter_settings.png "Universe vFilter settings")

1. **Linked fixture** - name, short name and internal UUID of the fixture this
   vFilter represents. If the label reads *&lt;unbound&gt;*, no output will be written
   to the DMX stream. Re-bind the fixture by removing and re-adding the node.
2. **Address line** - universe id, start channel on that universe and the total number
   of channels the fixture claims. Useful when checking against your patching plan.
3. **Exposed inputs** - one row per logical control the fixture offers. Columns are:
   - *Input*: the name you can wire other filters to on the node (e.g. `dimmer`,
     `pan`, `tilt`, `color`).
   - *Data Type*: what the input expects (`8bit`, `16bit`, `float`, `color`).
   - *DMX Channel*: the DMX channel(s) that input ultimately ends up driving on the
     universe. Handy when tracing a signal end-to-end.
   - *Default*: what happens if you leave the input unconnected. A literal value
     (e.g. `0`) is written to DMX directly. *— handled by adapter —* means the
     adapter attached to that channel has its own fallback behaviour. *— required —*
     means you should wire the input; if you do not, the whole channel group is
     dropped at serialisation time.
   - *Adapter*: name of the per-channel adapter (if any) that sits between your
     input and the raw DMX channel( for example the dimmer brightness mixin, or
     the colour wheel adapter).
4. **Configurable adapters** - one row for each adapter you can tune. Each row
   shows the adapter's relative id, the adapter type, and the DMX channels it
   touches. The two buttons are:
   - **Configure…** - opens the adapter's own settings dialog in a modal popup.
     Changes you commit here apply to this one Universe vFilter only. A typical
     example is the dimmer brightness mixin, where you can clamp the brightness
     range or apply a gamma curve.
   - **Reset** - removes every override you have set on this adapter and restores
     the structural defaults derived from the fixture.

Hidden adapter options: when the adapter's own dialog is opened from here, structural
fields that would desynchronise the node from the fixture (for example the dimmer
mixin's output-type flags, or the colour-wheel adapter's fixture picker) are hidden —
only the options that are safe to tweak per-instance are shown.


