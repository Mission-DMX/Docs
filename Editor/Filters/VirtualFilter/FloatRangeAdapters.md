---
title: Float Range Adapter vFilters
layout: default
---
# Float Range Adapter vFilters

Two closely related vFilters that take a raw DMX byte (8-bit) or word (16-bit) and map
it to any float interval you like, in a single node. Reach for them whenever you want a
raw channel value to drive a float input without wiring a byte-to-float adapter and a
float range remap by hand.

## What they do

- **8-bit to float range**: one `value_in` input (8-bit), one `value` output (float).
  By default maps `0 … 255` to `0.0 … 1.0`.
- **16-bit to float range**: identical, but with a 16-bit input. Default mapping is
  `0 … 65535` to `0.0 … 1.0`.

Both nodes share the same four range bounds and a clamp switch:

- **Lower / upper bound in**: the raw DMX range to read. Change these to use only a
  sub-range of the full byte/word (e.g. map `64 … 192` to your float interval and
  ignore the rest).
- **Lower / upper bound out**: the float interval to write. Can be negative,
  fractional, or inverted (upper < lower) if you want to flip the direction.
- **Limit range**: if ticked, the output is clamped to the lower/upper output
  bounds. If unticked, feeding an input value outside the input range produces an
  output value outside the output range, following the same linear mapping.

## When to use them (and when not to)

Pick one of these over the plain
[float -> float range adapter](../Filter_Types/adapters.md#map-a-float-range-to-another-float-range)
whenever your source is a raw DMX channel. They roll the obligatory byte/word -> float
conversion into the same node as the range remap, saving a wire and one extra filter in
the serialised graph.

If your source is already a float (for instance the output of another arithmetics
filter), use the plain float range adapter instead as these vFilters would waste a
conversion step in that case.

## Worked example

Map an 8-bit fader to a pan offset in the range `-1.0 … 1.0`:

1. Drop an **8-bit to float range** node and wire the fader output into `value_in`.
2. Open the node's settings and set `lower_bound_out = -1.0`, `upper_bound_out = 1.0`
   (leave the input bounds at their defaults `0 … 255`). Tick *Limit range* if you
   want to guarantee the output never exceeds `+-1.0`, otherwise an out-of-range input
   (which shouldn't happen for a byte but can occur after a MAC filter) will produce
   an out-of-range output.
3. Wire the `value` output into whatever consumes the offset.

