# Zooms

## `tt_maximize`

Grow the new screen out from the middle, covering the old background on the outside.

![Maximize](img/tt_maximize.gif)

### Options

| Name | Default Value | Description |
| :-- | :-- | :-- |
| `fadeType` | `te_linear` | The type of tweening to use for the new screen's alpha. Can be `undefined` to disable fading. |
| `originX` | `surface_get_width(application_surface)/2` | X coordinate of the origin to grow out of. |
| `originY` | `surface_get_height(application_surface)/2` | Y coordinate of the origin to grow out of. |
| `scaleType` | `te_swing` | The type of tweening to use for the new screen's scale. |
| `time` | `TWERK_TRANS_DURATION` | The duration of the transition. |

## `tt_minimize`

Minimize the old screen towards the middle, revealing the new screen on the outside.

![Minimize](img/tt_minimize.gif)

### Options

| Name | Default Value | Description |
| :-- | :-- | :-- |
| `fadeType` | `te_linear` | The type of tweening to use for the old screen's alpha. Can be `undefined` to disable fading. |
| `originX` | `surface_get_width(application_surface)/2` | X coordinate of the origin to shrink into. |
| `originY` | `surface_get_height(application_surface)/2` | Y coordinate of the origin to shrink into. |
| `scaleType` | `te_swing` | The type of tweening to use for the old screen's scale. |
| `time` | `TWERK_TRANS_DURATION` | The duration of the transition. |
