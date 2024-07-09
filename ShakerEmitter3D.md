# ShakerEmitter3D

`ShakerEmitter3D` is a class that extends the base 3D shaker functionality to create a shake effect emitter in 3D space.

## Properties

| Property | Type | Description |
|----------|------|-------------|
| emit | bool | Controls whether the emitter is active |
| max_distance | float | Maximum distance of the shake effect |
| distance_attenuation | float | Attenuation of the shake effect over distance |

## Methods

# play_shake

Starts the shake effect.

## Syntax

This method takes no parameters.

## Example

```gdscript
var emitter = get_node("ShakerEmitter3D")
emitter.play_shake()
```

## Return Value

This method does not return a value.

# stop_shake

Stops the shake effect with a fade-out.

## Syntax

This method takes no parameters.

## Example

```gdscript
var emitter = get_node("ShakerEmitter3D")
emitter.stop_shake()
```

## Return Value

This method does not return a value.

# force_stop_shake

Immediately stops the shake effect.

## Syntax

This method takes no parameters.

## Example

```gdscript
var emitter = get_node("ShakerEmitter3D")
emitter.force_stop_shake()
```

## Return Value

This method does not return a value.

# set_progress

Sets the progress of the shake effect.

## Syntax

| Parameter | Type | Description |
|-----------|------|-------------|
| value | float | The progress value to set (0.0 to 1.0) |

## Example

```gdscript
var emitter = get_node("ShakerEmitter3D")
emitter.set_progress(0.5)
```

## Return Value

This method does not return a value.

## Signals

- `shake_started`: Emitted when the shake effect starts.
- `shake_fading_out`: Emitted when the shake effect begins fading out.
- `shake_finished`: Emitted when the shake effect finishes.

## Notes

- The class uses an `Area3D` node to define the area of effect. If one doesn't exist as a child, it will be created automatically.
- The `distance_attenuation` property is only used when `max_distance` is greater than 0.
- The class is designed to work in both the editor (as a tool) and during runtime.