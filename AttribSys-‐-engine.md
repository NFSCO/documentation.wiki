# engine
This page documents all fields in the `engine` AttribSys class found in the `ATTRIBUTES.BIN` file.

### ENGINE_BRAKING
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the engine braking strength at low (index 0), medium (index 1), and high (index 2) RPM.

### FLYWHEEL_MASS
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the flywheel's mass in kilograms.

### IDLE
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the engine's idle RPM.

### MAX_RPM
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the engine's maximum RPM. This value is only achieved when using manual transmission.

### RED_LINE
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the engine's redline RPM. This value is the highest achievable RPM when using automatic transmission.

### SPEED_LIMITER
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

⚠️ Description pending.

### TORQUE
| Layout      | Type                  |
| ----------- | --------------------- |
| Base        | EA::Reflection::Float |

Specifies the engine's torque in pound feet per 1000 RPM.
