# Shake Types

| ![Godot_v4 2 2-stable_win64_nr4OG99WEd](https://github.com/Eneskp3441/Shaker/assets/100702845/fa43b551-c2f3-4120-b069-189517c49f60) | ![Godot_v4 2 2-stable_win64_QXkuSlJMlS](https://github.com/Eneskp3441/Shaker/assets/100702845/454d85dc-ad13-4a22-b018-3fafff86d207) | ![Godot_v4 2 2-stable_win64_cohVFKYUNh](https://github.com/Eneskp3441/Shaker/assets/100702845/652f0c7a-c786-4131-ab13-eb0e1f8f74c2) |
|:---------------------------------------------:|:---------------------------------------------:|:---------------------------------------------:|
|             **ShakeTypeBrownianShake**        |               **ShakeTypeCurve**              |            **ShakeTypeNoiseShake**            |

| ![Godot_v4 2 2-stable_win64_bhHg5RVqJp](https://github.com/Eneskp3441/Shaker/assets/100702845/7f068a70-4721-4915-ab0b-bec041bfaba3) | ![Godot_v4 2 2-stable_win64_AZB2avvyGf](https://github.com/Eneskp3441/Shaker/assets/100702845/cc8264e8-3c74-4422-8b66-a7b8d20fcf16) | ![Godot_v4 2 2-stable_win64_kNqIoaKDPA](https://github.com/Eneskp3441/Shaker/assets/100702845/ef0a9b4e-deee-4de9-bfeb-d1523033da50) |
|:---------------------------------------------:|:---------------------------------------------:|:---------------------------------------------:|
|               **ShakeTypeRandom**             |          **ShakeTypeSawtoothWave**            |             **ShakeTypeSineWave**             |

| ![Shake Type](https://i.imgur.com/ZEnpQVH.png) |
|:---------------------------------------------:|
|            **ShakeTypeSquareWave**            |

## ShakeTypeBase

ShakeTypeBase is the foundational class for all shake types. It provides the basic structure and properties that are common to all shake types. Here's an explanation of its main components:

```gdscript
@export var amplitude: float = 1.0
```
- Defines the magnitude of the shake effect.
- Can be modified in the editor or via code.

```gdscript
@export var offset: float = 0.0
```
- Determines the starting point or phase of the shake effect.
- Can be adjusted to change the initial position of the shake.

```gdscript
func set_amplitude(value: float) -> void:
    amplitude = value
    on_property_changed("amplitude")
```
- Sets the amplitude and notifies that the property has changed.

```gdscript
func get_amplitude() -> float:
    return amplitude
```
- Returns the current amplitude value.

```gdscript
func set_offset(value: float) -> void:
    offset = value
    on_property_changed("offset")
```
- Sets the offset and notifies that the property has changed.

```gdscript
func get_offset() -> float:
    return offset
```
- Returns the current offset value.

```gdscript
func get_value(t: float) -> float:
    var result: float = 0.0
    return result
```
- A placeholder method to be overridden by derived classes.
- Calculates the shake value at a given time `t`.
- Each specific shake type will implement its own logic here.

Note: For 2D and 3D shake types, `float` is replaced with `Vector2` and `Vector3` respectively for amplitude, offset, and the return type of `get_value`.