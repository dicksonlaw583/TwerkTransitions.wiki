# Fades

## `tt_crossfade`

Fade to the target room.

![Crossfade](img/tt_crossfade.gif)

### Options

| Name | Default Value | Description |
| :-- | :-- | :-- |
| `fadeType` | `te_linear` | The type of tweening to use for the fading alpha. |
| `time` | `TWERK_TRANS_DURATION` | The duration of the transition. |

## `tt_fade_colour`

Fade to the given solid colour, then to the target room.

![Fade through solid colour](img/tt_fade_colour.gif)

### Options

| Name | Default Value | Description |
| :-- | :-- | :-- |
| `colour` | `c_black` | The colour to fade to in the middle of the transition. |
| `fadeInType` | `te_linear` | The type of tweening to use while fading into the given solid colour. |
| `fadeOutType` | `te_linear` | The type of tweening to use while fading away from the given solid colour. |
| `time` | `TWERK_TRANS_DURATION` | The duration of the transition. |
