# SELinux Source Audit — OP4C7D

Date: 2026-12-27
Device source: `BloomOSLabs/android_device_oppo_OP4C7D`, branch `bloom-2.0`

## Confirmed findings

1. `BoardConfig.mk` adds `device/oppo/OP4C7D/sepolicy` through `BOARD_SEPOLICY_DIRS`.
2. The same file sets `SELINUX_IGNORE_NEVERALLOWS := true`.
3. The inspected `sepolicy/` directory contains only `file_contexts`.
4. The only inspected file-context entry is `/custom    u:object_r:system_file:s0`.
5. No `sepolicy/Android.mk` exists at the checked path. No `.te` or `property_contexts` file was present in the directory listing.
6. `BOARD_KERNEL_CMDLINE` includes `androidboot.selinux=permissive`.

## Assessment

The device repository does not provide a complete, auditable device-specific SELinux policy in the inspected branch. The single file-context entry does not establish the required domains, transitions, property permissions, service access, or vendor policy compatibility. The permissive boot argument and neverallow bypass are additional security blockers.

## Safe next actions

- Do not invent `.te` rules or broadly label paths to make the build pass.
- Obtain the exact CPH2015 stock firmware and identify the vendor/system SELinux policy sources and service labels.
- Inspect init `.rc` services and their executable paths against the exact stock vendor image.
- Reconstruct only the minimum required policy using verified service identities, file labels, properties and HAL interfaces.
- Compile policy with neverallow checks enabled; resolve every violation rather than suppressing the checks.
- Remove the permissive kernel command-line setting only as part of a tested enforcing-policy change.

## Closure criteria

This item remains OPEN until the complete policy compiles with neverallow checks enabled, the device boots in enforcing mode, and logs show no unresolved denials affecting required device functionality. These runtime checks require a suitable Android build environment and the exact target device or equivalent validated test environment.

## Status

**OPEN — BLOCKER.** This is a source audit finding, not a policy fix. No device source files were modified by this audit.
