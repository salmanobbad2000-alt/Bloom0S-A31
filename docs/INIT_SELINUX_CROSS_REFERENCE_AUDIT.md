# Init Service and SELinux Cross-Reference Audit — OP4C7D

Date: 2026-12-27
Device tree: `BloomOSLabs/android_device_oppo_OP4C7D`, branch `bloom-2.0`
Vendor tree: `BloomOSLabs/proprietary_vendor_oppo_OP4C7D`, branch `bloom-1.0`

## Confirmed device init references

| Service / executable | Init source | Finding |
|---|---|---|
| `permission_check` → `/vendor/bin/permission_check` | `rootdir/etc/factory_init.rc` | Declared as root with groups `system radio`, `oneshot`; normal init triggers also start it. No matching executable exists in the inspected vendor repository tree. |
| `spm_script` → `/vendor/bin/spm_loader` | `rootdir/etc/init.project.rc` and `rootdir/etc/factory_init.project.rc` | Declared in both normal project init and factory init. No matching executable exists in the inspected vendor repository tree. Determine which init path is used in the target build before drawing runtime conclusions. |
| `remosaic_daemon` → `/vendor/bin/remosaic_daemon` | `rootdir/etc/init.project.rc` | Disabled core service started after `sys.boot_completed=1`. No matching executable exists in the inspected vendor repository tree. |

## Vendor tree cross-check

A recursive Git tree scan of vendor branch `bloom-1.0` returned 2,124 entries and was not truncated. No path matching `permission_check`, `spm_loader`, `remosaic_daemon` or `terservice` was present. The vendor tree does contain `/vendor/bin/thermal_manager` and its init declaration, confirming that at least some referenced vendor services are packaged correctly.

The vendor init file `proprietary/vendor/etc/init/init.vtservice.rc` declares:
- `vtservice` at `/system/bin/vtservice`
- `vtservice_hidl` at `/vendor/bin/hw/vtservice_hidl`

Neither is named `terservice`. The earlier `terservice` item is therefore unverified and should not be treated as a confirmed missing executable. It may have been a mistaken service name; no automatic rename or substitution is justified.

## SELinux observations

- The device `sepolicy/` directory contains only `file_contexts`, with one `/custom` mapping to `system_file`.
- No device-specific `.te` or `property_contexts` files were present in the inspected directory.
- `BoardConfig.mk` enables `SELINUX_IGNORE_NEVERALLOWS := true` and includes `androidboot.selinux=permissive` in the kernel command line.
- Several init entries explicitly request `seclabel u:r:rutilsdaemon:s0`. This does not prove that the domain is defined correctly or has the required permissions in the final Android 12L policy.

## Assessment and limits

The three executables above are absent from the inspected vendor Git repository, but that does not prove they are absent from the exact stock CPH2015 vendor partition. Repository packaging may be incomplete or binaries may be sourced from another authenticated firmware extraction. No binaries were copied, fabricated or substituted.

## Required safe verification

1. Obtain the exact CPH2015 stock firmware and complete `/vendor/etc/init` tree.
2. Verify each executable's presence and provenance, then inspect ELF architecture, interpreter and shared-library dependencies.
3. Collect matching stock `file_contexts`, `service_contexts`, `property_contexts`, `hwservice_contexts` and compiled policy.
4. Confirm which normal-boot and factory-boot init files are imported by the intended build.
5. Reconstruct only verified Android 12L-compatible policy rules and compile with neverallow checks enabled.
6. Validate enforcing mode on a controlled build before any device installation.

## Status

**OPEN — BLOCKER.** This is a source cross-reference audit only. No init files, binaries, labels or policy rules were changed. Exact stock firmware and build/runtime validation are still required.
