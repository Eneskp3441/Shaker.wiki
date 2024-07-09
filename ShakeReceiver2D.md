# ShakerReceiver2D

`ShakerReceiver2D` is a class that extends `Node2D` and is used to receive and process shake effects from `ShakerEmitter2D` nodes in 2D environments.

## Properties

### enter_fade_in

Controls the easing of the shake effect when it starts.

| Type  | Default |
|-------|---------|
| float | 0.1     |

### exit_fade_out

Controls the easing of the shake effect when it ends.

| Type  | Default |
|-------|---------|
| float | 3.0     |

## Methods

# get_value

Returns the current shake values.

Syntax:
| Parameter | Type | Description |
|-----------|------|-------------|
| None      |      |             |

Example:
```gdscript
var shake_values = shaker_receiver.get_value()
```

Return value: `Array[Vector2]` containing position_offset, rotation_offset, and scale_offset

# on_area_entered

Called when an area enters the receiver's area.

Syntax:
| Parameter | Type   | Description      |
|-----------|--------|------------------|
| area      | Area2D | The entered area |

Example:
```gdscript
shaker_receiver.on_area_entered(some_area)
```

Return value: None

# on_area_exited

Called when an area exits the receiver's area.

Syntax:
| Parameter | Type   | Description     |
|-----------|--------|-----------------|
| area      | Area2D | The exited area |

Example:
```gdscript
shaker_receiver.on_area_exited(some_area)
```

Return value: None

## Inner Class: EmitterData

This inner class is used to store data for each emitter affecting the receiver.

### Properties

- `emitter`: ShakerEmitter2D
- `timer`: float
- `fade_out_timer`: float
- `ease_out_intensity`: float

## Notes

- The class requires an `Area2D` child node to function properly.
- It automatically creates an `Area2D` child if one doesn't exist.
- The class should be a child of a `ShakerComponent2D` node.
- It processes shake effects from multiple `ShakerEmitter2D` nodes simultaneously.
- The shake effect is applied to the receiver's position, rotation, and scale.