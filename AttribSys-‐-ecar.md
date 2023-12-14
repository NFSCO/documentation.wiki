# ecar
This page documents all base and optional fields in the `ecar` AttribSys class found in the `ATTRIBUTES.BIN` file.

### BodyDive
| Layout      | Type          |
| ----------- | ------------- |
| Base        | CarBodyMotion |

Specifies the vehicle's visual dive motion frequency and strength.

Has no performance effect.

### BodyRoll
| Layout      | Type          |
| ----------- | ------------- |
| Base        | CarBodyMotion |

Specifies the vehicle's visual roll motion frequency and strength.

Has no performance effect.

### BodySquat
| Layout      | Type          |
| ----------- | ------------- |
| Base        | CarBodyMotion |

Specifies the vehicle's visual squat motion frequency and strength.

Has no performance effect.

### CamberFront
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the vehicle's front wheel camber.

Has no performance effect.

### CamberRear
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the vehicle's rear wheel camber.

Has no performance effect.

### CameraInfo_Hood
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | Attrib::RefSpec       |

Specifies the `camerainfo` node used by the vehicle's hood camera.

### CollectionName
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Text  |

The name of the collection.

ℹ️ This field can safely be set to an empty string.

### FXAngularDeviation
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

⚠️ Unknown.

### KitWheelOffsetFront
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::UInt8 |

Specifies the vehicle's front wheel offset per body kit.

Has no performance effect.

### KitWheelOffsetRear
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::UInt8 |

Specifies the vehicle's rear wheel offset per body kit.

Has no performance effect.

### ReflectionOffset
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the vehicle's reflection offset on the frontend.

### RideHeight
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the vehicle's visual ride height. This field is combined with the `RIDE_HEIGHT` field from the vehicle's `chassis` node when in-game.

Has no performance effect.

### SkidFX
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the vehicle's front (index 0) and rear (index 1) wheel smoke effect emission strength.

### SlipFX
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the vehicle's front (index 0) and rear (index 1) wheel slip effect emission strength.

### StockPresetSkin
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | type_bStringHash      |

Specifies the vehicle's default paint. This field must be set to the 'bin memory' key of a PresetSkin's `CollectionName` field.

![](https://github.com/NFSCO/documentation/assets/38590351/9acdf66f-c650-4d53-b39a-d575c9a96830)

### TireOffsets
| Layout      | Type                   |
| ----------- | ---------------------  |
| Base        | Attrib::Types::Vector4 |

Specifies the vehicle's tire offsets (X, Y, Z) and width (W).

Has no performance effect.

### TireSkidWidth
| Layout      | Type                   |
| ----------- | ---------------------  |
| Base        | EA::Reflection::Float  |

:warning: Description pending.

Has no performance effect.

### TireSkidWidthKitScale
| Layout      | Type                   |
| ----------- | ---------------------  |
| Base        | Attrib::Types::Vector2 |

:warning: Description pending.

Has no performance effect.

### WheelSpokeCount
| Layout      | Type                   |
| ----------- | ---------------------  |
| Base        | EA::Reflection::Int8   |

Specifies the vehicle rims' spoke count. This field must be set to the inverted count of the vehicle rims' spoke count in order for the tire treads to face forward.
