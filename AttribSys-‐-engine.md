This page documents all fields in the `engine` AttribSys class found in the `ATTRIBUTES.BIN` file.

### ENGINE_BRAKING
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The engine braking strength at low (index 0), medium (index 1), and high (index 2) RPM.

### FLYWHEEL_MASS
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The flywheel's mass in kilograms.

> [!TIP]
This value should decrease with performance upgrades.

### IDLE
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The engine's idle RPM.

> [!TIP]
This value should not change with performance upgrades.

### MAX_RPM
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The engine's maximum RPM.

> [!TIP]
This value should be set to [RED_LINE](#RED_LINE) + 1000.

> [!TIP]
This value should not change with performance upgrades.

### RED_LINE
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

The engine's redline RPM.

> [!TIP]
This value should not change with performance upgrades.

### TORQUE
| Layout | Type                  |
| ------ | --------------------- |
| Base   | EA::Reflection::Float |

Specifies the engine's torque in pound feet per 1000 RPM.
