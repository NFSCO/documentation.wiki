This page documents how to enable damage parts for a vehicle.

# Steps

1. Using [Binary](https://nfsmods.xyz/mod/1638), open the file containing the `CarTypeInfo` instances. By default, this is the `GLOBALB.LZC` file in the `GLOBAL` directory.
2. On the left side, select `CarTypeInfo` and find the vehicle.
3. On the right side, set the `MaxInstances2` field to a non-zero value.

# Notes

> [!NOTE]
This is a NFSCO exclusive feature.

> [!WARNING]
Vehicles with this feature enabled must have `DAMAGE0` and `DAMAGE1` parts in their `DBModelParts` collection, otherwise the game may crash.
