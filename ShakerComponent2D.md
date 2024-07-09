# ShakerComponent2D

`ShakerComponent2D` is a class that extends `ShakerBase2D` to provide 2D shaking functionality in Godot 4. It can be used to add shake effects to 2D objects in a scene.

## Properties

| Property | Type | Description |
|----------|------|-------------|
| custom_target | bool | Flag to use custom targets instead of parent node |
| Targets | Array[Node2D] | Array of target Node2D objects to apply shake effect |
| randomize | bool | Flag to enable randomization of shake effect |
| is_playing | bool | Indicates if the shake effect is currently playing |
| AutoPlay | bool | Flag to automatically start shake effect on ready |

## Methods

# play_shake()

Starts the shake effect.

## Syntax

```gdscript
func play_shake() -> void
```

## Example

```gdscript
var shaker = get_node("ShakerComponent2D")
shaker.play_shake()
```

## Return Value

None

# stop_shake()

Stops the shake effect with a fade-out.

## Syntax

```gdscript
func stop_shake() -> void
```

## Example

```gdscript
var shaker = get_node("ShakerComponent2D")
shaker.stop_shake()
```

## Return Value

None

# force_stop_shake()

Immediately stops the shake effect.

## Syntax

```gdscript
func force_stop_shake() -> void
```

## Example

```gdscript
var shaker = get_node("ShakerComponent2D")
shaker.force_stop_shake()
```

## Return Value

None

# shake()

Adds an external shake effect to the component.

## Syntax

```gdscript
func shake(shaker_preset: ShakerPreset2D, mode: ShakeAddMode = ShakeAddMode.add, duration: float = 1.0, speed: float = 1.0, intensity: float = 1.0, fade_in: float = 0.25, fade_out: float = 0.25) -> void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| shaker_preset | ShakerPreset2D | The preset defining the shake pattern |
| mode | ShakeAddMode | The mode to apply the shake (add or override) |
| duration | float | Duration of the shake effect |
| speed | float | Speed of the shake effect |
| intensity | float | Intensity of the shake effect |
| fade_in | float | Fade-in duration for the shake effect |
| fade_out | float | Fade-out duration for the shake effect |

## Example

```gdscript
var shaker = get_node("ShakerComponent2D")
var preset = preload("res://shaker_presets/earthquake.tres")
shaker.shake(preset, ShakerComponent2D.ShakeAddMode.add, 2.0, 1.5, 0.8)
```

## Return Value

None

# set_progress()

Sets the shake progress.

## Syntax

```gdscript
func set_progress(value: float) -> void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| value | float | The progress value to set |

## Example

```gdscript
var shaker = get_node("ShakerComponent2D")
shaker.set_progress(0.5)
```

## Return Value

None

## Enums

### ShakeAddMode

Defines how a new shake effect is added to existing ones.

- `add`: Adds the new shake effect to existing ones
- `override`: Overrides existing shake effects with the new one

## Signals

- `shake_started`: Emitted when the shake effect starts
- `shake_finished`: Emitted when the shake effect finishes
- `shake_fading_out`: Emitted when the shake effect starts fading out