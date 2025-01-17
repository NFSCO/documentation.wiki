This page documents fields in the `brakes` AttribSys class found in the `ATTRIBUTES.BIN` file.

## BRAKE_LOCK
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear brake lock strength. Higher values lock up the brakes faster.

> [!TIP]
These values may be decreased with performance upgrades.

## BRAKES
| Layout | Type     |
| ------ | -------- |
| Base   | AxlePair |

The front and rear brake horsepower. Higher values stop the vehicle faster.

> [!TIP]
These values may be increased with performance upgrades.

## EBRAKE
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The emergency brake's brake horsepower. A higher value stops the vehicle faster.

> [!TIP]
This value may be increased with performance upgrades.
