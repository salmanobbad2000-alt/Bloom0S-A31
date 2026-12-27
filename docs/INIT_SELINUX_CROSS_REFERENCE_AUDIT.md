# Init Service and SELinux Cross-Reference Audit — OP4C7D

Date: 2026-12-27
Device tree: `BloomOSLabs/android_device_oppo_OP4C7D`, branch `bloom-2.0`

## Confirmed init references

| Service / executable | Init source | Evidence and notes |
|---|---|---|
| `permission_check` → `/vendor/bin/permission_check` | `rootdir/etc/factory_init.rc` | Declared as root with groups `system radio`, `oneshot`. `init.mt6765.rc` also contains `start permission_check` triggers. The earlier recursive vendor-tree audit did not find the executable in the inspected vendor repository. |
| `spm_script` → `/vendor/bin/spm_loader` | `rootdir/etc/init.project.rc` | Declared in core class, system user/group, oneshot. |
| `spm_script` → `/vendor/bin/spm_loader` | `rootdir/etc/factory_init.project.rc` | Separate factory-mode declaration, system user/group, oneshot. This is a second declaration in a different init file/mode; determine actual import/use paths before treating it as a runtime duplicate. |
| `remosaic_daemon` → `/vendor/bin/remosaic_daemon` | `rootdir/etc/init.project.rc` | Disabled core service, started after `sys.boot_completed=1`; earlier vendor-tree audit did not find executable. |

`terservice` was not found in the inspected device `rootdir` init files. The previous vendor repository scan also did not find it. Its origin in the earlier service inventory is therefore not established by this device-tree pass and must be rechecked against the exact vendor init files and stock image before treating it as a confirmed device-tree declaration.

## SELinux observations

- The device `sepolicy/` directory currently contains only `file_contexts`, with one `/custom` mapping to `system_file`.
- No device-specific `.te` or `property_contexts` files were present in the inspected directory.
- `BoardConfig.mk` still enables `SELINUX_IGNORE_NEVERALLOWS := true` and includes `androidboot.selinux=permissive` in the kernel command line.
- The inspected init files include explicit `seclabel u:r:rutilsdaemon:s0` for several vendor helper scripts/services. This demonstrates that the expected domain identity is referenced by init, but does not prove that the domain is correctly defined or permitted by the final Android 12L policy.

## Important assessment

The init scripts provide stronger evidence for the `permission_check`, `spm_loader` and `remosaic_daemon` executable paths than a generic service-name inventory. However, source-tree absence is not proof that the exact stock CPH2015 vendor image lacks a binary. Also, init declarations alone do not establish the correct SELinux domain, file label, property permissions or device-node access.

## Required safe verification

1. Obtain the exact CPH2015 stock vendor image and its complete `/vendor/etc/init` tree.
2. Check each referenced executable's presence, hash/provenance, ELF architecture, interpreter and shared-library dependencies.
3. Collect the stock `file_contexts`, `service_contexts`, `property_contexts`, `hwservice_contexts` and compiled policy from the same firmware build.
4. Confirm which normal-boot and factory-boot init files are imported on the intended ROM path.
5. Reconstruct only verified Android 12L-compatible policy rules; compile with neverallow checks enabled.
6. Validate in enforcing mode on a controlled test build before any device installation.

## Status

**OPEN — BLOCKER.** This is an init/SELinux cross-reference audit only. No init files, binaries, labels or policy rules were changed. Exact stock firmware and policy/build validation are still required.
