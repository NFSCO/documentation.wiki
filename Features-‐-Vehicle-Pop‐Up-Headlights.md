This page documents how to enable pop-up headlights for a vehicle.

>[!IMPORTANT]
If you do not have a NFSCO installation yet, see [NFSCO - Installation Guide](NFSCO-‐-Installation-Guide).

# Steps
1. Using [Binary](https://nfsmods.xyz/mod/1638), open the file containing the `CarTypeInfo` instances. By default, this is the `GLOBALB.LZC` file in the `GLOBAL` directory.
2. On the left side, select `CarTypeInfo` and find the vehicle.
3. On the right side, set the `MaxInstances2` field to a non-zero value.

# Examples
This example enables pop-up headlights for `CAMARO`.

```
update_collection GLOBAL\GLOBALB.LZC CarTypeInfos CAMARO MaxInstances2 1
```
