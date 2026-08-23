# Presence Map Rotation

On touch devices the presence map can be rotated with two fingers, Google-Maps style: place two fingers on the map and twist. Pan, pinch-zoom and rotation all work together in one fluid gesture, marker pins stay upright and keep pointing at their exact spot, and every popup, tooltip and menu stays horizontal and readable at any angle.

Rotation is always available on touch devices - there is nothing to enable.

## Starting a rotation

Rotation only engages when the twist is clearly deliberate, so ordinary pinch-zooms never nudge the map off north:

| Situation | What it takes to start rotating |
|-----------|--------------------------------|
| Map is north-up | Twist your fingers about 20° |
| You are zooming at the same time | More twist the more you have zoomed - a gesture that is clearly a zoom stays a zoom for its whole duration |
| Map is already rotated | A small twist (~8°) - adjusting an existing rotation stays easy |

Once rotation has engaged it follows your fingers exactly, including combined zooming and panning in the same gesture. The map content you grab stays pinned under your fingertips throughout - including the moment the zoom snaps to its final level on release.

## The compass

While the map is rotated a compass button appears in the map controls, with a needle that always shows where north currently points:

```
 [+]
 [⌂]
 [⛶]
 [↻]
 [🧭]  ← appears only while rotated, needle tracks north
 [−]
```

| Action | Result |
|--------|--------|
| Tap the compass | The map animates back to north-up |
| Release a gesture within ~7° of north | Auto-snaps the rest of the way to north |
| Load a different day (search or nearby days) | Resets to north-up before fitting the day's route |
| Center button | Recenters but keeps your rotation - the compass is the reset |

## Good to know

- **Street names rotate with the map.** The basemap is raster tiles, so labels are part of the map image - at 45° the labels sit at 45°. (Keeping labels upright would require a vector basemap.)
- Rotation is a viewing aid, not a saved state: reloading the page starts north-up.
- Desktop mice have no rotate gesture (right-click-drag is the nearby-days search); rotation is a touch feature.
- While rotated the map quietly loads a somewhat larger tile area so the rotated view never shows blank corners; returning to north restores the normal footprint.
