# Basic Usage

## `room_transition(targetedRoom, <kernel>, <params>)`

`room_transition` is a drop-in replacement of `room_goto`. You can use it the same way `room_goto` is, and get the default transition effect set in `__TWERK_TRANS_CONFIG__`.

```
room_transition(rm_game);
```

### Specifying a Transition Type

To specify a non-default transition type, add in the appropriate `tt_*` function name to the `<kernel>` parameter. *Take care not to add `()` after the function name, which the IDE's AutoComplete would do by default!*

```
room_transition(rm_game, tt_flip_horizontal);
```

TwerkTransitions comes with many basic effects. You can also write your own transition kernel for other effects.

### Additional Options

Each `tt_*` transition kernel has options that you can control, such as duration or the tweening motion used for opacity/motion. You can set these as an untyped struct in the `<params>` parameter. Here is an example for adding a fading effect and a bouncing motion to a sliding transition.

```
room_transition(rm_game, tt_slide_in_vertical, { fadeType: te_linear, slideType: te_bounce_out });
```
