This page documents all fields in the `tires` AttribSys class found in the `ATTRIBUTES.BIN` file.

## ASPECT_RATIO
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear wheel aspect ratio percentage.

> [!TIP]
These values should not change with performance upgrades.

## DYNAMIC_GRIP
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear wheel grip under abnormal circumstances.

For example, when slipping or going over uneven surfaces.

> [!TIP]
These values may increase with performance upgrades.

## GRIP_SCALE
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear wheel grip scale.

> [!TIP]
These values should be set to 1.0.

> [!TIP]
These values should not change with performance upgrades.

## RIM_SIZE
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear wheel rim size in inches.

> [!TIP]
These values should not change with performance upgrades.

## SECTION_WIDTH
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear wheel width in millimeters.

> [!TIP]
These values should not change with performance upgrades.

## STATIC_GRIP
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear wheel when driving under normal conditions.

> [!TIP]
These values should be set to [DYNAMIC_GRIP](#DYNAMIC_GRIP) + approximately 15%.

> [!TIP]
These values may increase with performance upgrades.

## STEERING
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's steering multiplier.

> [!TIP]
This value should be set to 1.0.

> [!TIP]
This value should not change with performance upgrades.

## YAW_SPEED
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The vehicle's yaw speed.

> [!TIP]
This value may be increased with performance upgrades.
