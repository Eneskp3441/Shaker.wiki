# ShakerEmitter2D

`ShakerEmitter2D` is a class that extends `ShakerBase2D` and is used to create shake effects in 2D environments.

## Properties

### emit

Controls whether the shake effect is active.

| Type | Default |
|------|---------|
| bool | false   |

### max_distance

The maximum distance for the shake effect.

| Type  | Default |
|-------|---------|
| float | 0.0     |

### distance_attenuation

The attenuation of the shake effect over distance.

| Type  | Default |
|-------|---------|
| float | 0.5     |

## Methods

# play_shake

Starts the shake effect.

Syntax:
| Parameter | Type | Description |
|-----------|------|-------------|
| None      |      |             |

Example:
```gdscript
shaker_emitter.play_shake()
```

Return value: None

# stop_shake

Stops the shake effect with a fade-out.

Syntax:
| Parameter | Type | Description |
|-----------|------|-------------|
| None      |      |             |

Example:
```gdscript
shaker_emitter.stop_shake()
```

Return value: None

# force_stop_shake

Immediately stops the shake effect.

Syntax:
| Parameter | Type | Description |
|-----------|------|-------------|
| None      |      |             |

Example:
```gdscript
shaker_emitter.force_stop_shake()
```

Return value: None

# set_progress

Sets the progress of the shake effect.

Syntax:
| Parameter | Type  | Description           |
|-----------|-------|-----------------------|
| value     | float | The progress value    |

Example:
```gdscript
shaker_emitter.set_progress(0.5)
```

Return value: None

## Signals

- `shake_started`: Emitted when the shake effect starts.
- `shake_fading_out`: Emitted when the shake effect begins fading out.
- `shake_finished`: Emitted when the shake effect finishes.

## Notes

- The class uses an `Area2D` child node for collision detection.
- It automatically creates an `Area2D` child if one doesn't exist.
- The class is part of the "ShakerEmitter" group.
- The shake effect is controlled by a `ShakerPreset2D` object.