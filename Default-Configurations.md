# Default Configurations

You can change the default configurations of TwerkTransitions in the script `__TWERK_TRANS_CONFIG__`, which you can find under `Libraries_config/TwerkTransitions`.

| Name | Default Value | Description |
| :-- | :-- | :-- |
| `TWERK_TRANS_DEPTH` | `-10000` | The depth at which the transitions are drawn. You may need to change this if there are other effects operating at lower depths. |
| `TWERK_TRANS_DEFAULT` | `tt_crossfade` | The default transition type when `room_transition` is called. |
| `TWERK_TRANS_OPTIONS` | `undefined` | The options given to the default transition type when `room_transition` is called. |
| `TWERK_TRANS_DURATION` | `750` | The default duration of the transition when `room_transition` is called. As is standard in GMTwerk 2, you may specify a duration in milliseconds as a real value, or a duration in steps as an `int64`. |
