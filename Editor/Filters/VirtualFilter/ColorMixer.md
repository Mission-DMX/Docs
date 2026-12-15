---
title: Color Mixer vFilter
layout: default
---
# Color Mixer vFilter

The Color Mixer vFilter combines several color inputs into a single color output. You
pick how many inputs to expose and which mixing algorithm the node should use — the node
takes care of expanding into the right underlying mixer filter at serialisation time.

## Settings dialog

![Color mixer settings with the method dropdown, input count and live preview.](images/color_mixer_settings.png "Color mixer settings")

1. **Mixing method** - choose how the inputs are combined (see below). The small preview
   under the controls updates immediately so you can get a feel for how the method
   behaves with a handful of example color pairs.
2. **Input count** - how many color inputs the node exposes. Each input adds a new
   `color` terminal (`0`, `1`, `2`, …). Dropping the count below the current number
   disconnects the surplus inputs; raising it adds fresh terminals with a default of
   black.
3. **Preview** - rows of example mixes using the selected method. Each row shows the
   input colors on the left, a `=` sign and the mixed result on the right. Change the
   method and the preview redraws.

## Mixing methods

- **HSV** - the hue is averaged on the color wheel, saturation and intensity are
  averaged directly. Good general-purpose choice.
- **HSV, reduce saturation on far angles** - like *HSV* but mixes between colors whose
  hues are far apart (e.g. red + green) come out noticeably more desaturated. Useful
  when you want results closer to how pigments combine rather than light.
- **Additive RGB** - each color channel is added and clamped. Matches how physical
  lights actually combine on stage (red + green stays bright and yellow, not muddy).
- **Normative RGB** - each color channel is averaged. Useful when the inputs should
  not brighten the result (for example when combining "votes" from several cue
  sources where you want the result to stay at a reasonable overall brightness).

## When to reach for this vFilter

Use it any time a scene needs a single color output that is the combination of several
sources — for example cross-fading between two cue groups, or layering a scripted
color over a manually driven one.

