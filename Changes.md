#### Backwards compat

- Added back some missing methods to `MixinPlatformManager` and `GlobalProperties`. Fixes ReplayMod compatibility. **([FalsePattern/GasStation#10](https://github.com/FalsePattern/GasStation/issues/10))**
- Downgraded `Injector`'s *"Delegate constructor lookup failed"* error to a warning. Fixes an incompatibility with some intrusive ASM. **([FalsePattern/GasStation#12](https://github.com/FalsePattern/GasStation/issues/12))**

#### LaunchWrapper/FML

- Fixed dev MCP refmap remapping not working. Fixes regression in **[FabricMC/Mixin@`59db546`](https://github.com/FabricMC/Mixin/commit/59db546c227bce4abaf75be1d89bf06067966e98).**
  - Reimplemented MCP-to-MCP remapping using the new API.
  - Since `IRemapper`'s contract was changed to accept null arguments, an option was added to `RemapperAdapter` to handle these with a no-op, emulating the old behavior.
- Fixed Forge mods in classpath FML coremods not getting detected. Properly fixes **[SpongePowered/Mixin#207](https://github.com/SpongePowered/Mixin/issues/207).**
- Fixed Java agent failing to initialize on LaunchWrapper. Fixes regression in **[SpongePowered/Mixin@`72d0812`](https://github.com/SpongePowered/Mixin/commit/72d0812084ff2b223f8c11def18158bfa4ad4421).**

#### Bonus

- Implemented `toString` for `GlobalProperties$Keys`. Fixes **[SpongePowered/Mixin#562](https://github.com/SpongePowered/Mixin/issues/562).**