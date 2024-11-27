This page documents all fields in the `ecar` AttribSys class found in the `ATTRIBUTES.BIN` file.

## BodyDive
| Layout | Type          |
| ------ | ------------- |
| Base   | CarBodyMotion |

The vehicle's dive motion parameters in degrees.

> [!NOTE]
This field has no effect on the vehicle's performance.

## BodyRoll
| Layout | Type          |
| ------ | ------------- |
| Base   | CarBodyMotion |

The vehicle's roll motion parameters in degrees.

> [!NOTE]
This field has no effect on the vehicle's performance.

## BodySquat
| Layout | Type          |
| ------ | ------------- |
| Base   | CarBodyMotion |

The vehicle's squat motion parameters in degrees.

> [!NOTE]
This field has no effect on the vehicle's performance.

## CamberFront
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's front wheel camber.

> [!NOTE]
This field has no effect on the vehicle's performance.

## CamberRear
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's rear wheel camber.

> [!NOTE]
This field has no effect on the vehicle's performance.

## CameraInfo_Hood
| Layout | Type            |
| ------ | ----------------|
| Base   | Attrib::RefSpec |

The [camerainfo](https://github.com/NFSCO/documentation/wiki/AttribSys-%E2%80%90-camerainfo) collection to use for the vehicle's hood camera.

## CollectionName
| Layout | Type                 |
| ------ | -------------------- |
| Base   | EA::Reflection::Text |

The name of the collection.

> [!TIP]
This field can be set to an empty string to reduce memory allocation.

## FXAngularDeviation
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The effect of this field is unknown.

## KitWheelOffsetFront
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::UInt8 |

The vehicle's front wheel offset per body kit.

| Index | Part           |
| ----- | -------------- |
| 0     | Stock Body Kit |
| 1     | Body Kit 1     |
| 2     | Body Kit 2     |
| 3     | Body Kit 3     |
| 4     | Body Kit 4     |
| 5     | Body Kit 5     |

> [!NOTE]
This field has no effect on the vehicle's performance.

## KitWheelOffsetRear
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::UInt8 |

The vehicle's rear wheel offset per body kit.

> [!NOTE]
See [KitWheelOffsetFront](https://github.com/NFSCO/documentation/wiki/AttribSys-%E2%80%90-ecar/#KitWheelOffsetFront) for body kit indices.

> [!NOTE]
This field has no effect on the vehicle's performance.

## ReflectionOffset
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's floor reflection offset on the frontend.

## RideHeight
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's ride height.

> [!NOTE]
This field has no effect on the vehicle's performance.

## SkidFX
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's front (index 0) and rear (index 1) wheel smoke effect emission strength.

> [!NOTE]
This field has no effect on the vehicle's performance.

## SlipFX
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's front (index 0) and rear (index 1) wheel slip effect emission strength.

> [!NOTE]
This field has no effect on the vehicle's performance.

## StockPresetSkin
| Layout | Type             |
| ------ | ---------------- |
| Base   | type_bStringHash |

The vehicle's default paint.

![The keys of the 'SLR' string.](https://github.com/NFSCO/documentation/assets/38590351/9acdf66f-c650-4d53-b39a-d575c9a96830)

> [!IMPORTANT]
This field must be set to the 'bin memory' key of a PresetSkin's `CollectionName` field.

## TireOffsets
| Layout | Type                   |
| ------ | ---------------------- |
| Base   | Attrib::Types::Vector4 |

Specifies the vehicle's tire offsets (X, Y, Z) and width (W).

> [!NOTE]
This field has no effect on the vehicle's performance.

## TireSkidWidth
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The width of the vehicle's wheels.

> [!NOTE]
This field has no effect on the vehicle's performance.

## TireSkidWidthKitScale
| Layout | Type                   |
| ------ | ---------------------- |
| Base   | Attrib::Types::Vector2 |

The vehicle's front (X) and rear (Y) wheel scale per body kit.

> [!WARNING]
Values above 1.0 cause the wheel to render incorrectly.

> [!WARNING]
![Y value set to 1.0.](https://github.com/user-attachments/assets/364b3170-1804-4d18-89ce-8797668ec340)

> [!WARNING]
![Y value set to 2.0.](https://github.com/user-attachments/assets/7ee73019-905b-4df3-a122-747be746c29e)

> [!NOTE]
See [KitWheelOffsetFront](https://github.com/NFSCO/documentation/wiki/AttribSys-%E2%80%90-ecar/#KitWheelOffsetFront) for body kit indices.

> [!NOTE]
This field has no effect on the vehicle's performance.

## WheelSpokeCount
| Layout | Type                 |
| ------ | -------------------- |
| Base   | EA::Reflection::Int8 |

The vehicle's stock rim spoke count.

> [!IMPORTANT]
This field must be set to the inverse value of the vehicle's stock rim spoke count in order for the tire treads to face forward.

> [!NOTE]
This field has no effect on the vehicle's performance.
