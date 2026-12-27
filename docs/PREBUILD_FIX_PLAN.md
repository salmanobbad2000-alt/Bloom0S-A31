# BloomOS-A31 — Consolidated Pre-Build Fix Plan

Date: 2026-12-27
Target: OPPO CPH2015 / OP4C7D / MT6765
Goal: establish a safe, evidence-based path to the first Android 12L build.

This plan consolidates the source-level findings from the dependency, board/product, Vendor/VINTF and kernel reviews. It is not a claim that the ROM is build-ready. No kernel build, full Android build, VINTF binary validation, SELinux compilation or device boot test has been performed.

## Priority 0 — Required evidence before device-specific changes

| Item | Required action | Completion evidence |
|---|---|---|
| Exact device identity | Confirm CPH2015 SKU, board revision and stock build fingerprint from the actual handset/firmware package. | Matching model, fingerprint and firmware provenance recorded. |
| Stock firmware baseline | Obtain authenticated CPH2015 stock firmware and extract boot, dtbo, vendor, odm (if present), recovery and partition metadata. | Firmware hashes, partition map, fstab and vendor manifest archived. |
| CPH2081 alias | Remove from assumptions; establish exact hardware/firmware equivalence before retaining any OTA alias. | Manufacturer or firmware evidence proving equivalence. |

## Priority 1 — Build blockers to resolve in source

| Blocker | Current evidence | Required resolution / acceptance test |
|---|---|---|
| SELinux permissive boot | BoardConfig kernel cmdline sets `androidboot.selinux=permissive`. | Develop and merge enforcing policy; boot without permissive override and validate denials. |
| Neverallow bypass | `SELINUX_IGNORE_NEVERALLOWS := true`. | Fix policy violations and compile policy with neverallow checks enabled. |
| Missing init executables | `permission_check`, `remosaic_daemon`, `terservice`, `spm_loader` are referenced by init but absent from the inspected vendor repository tree. | Source from exact authenticated CPH2015 firmware, verify ELF ABI/dependencies/labels, or prove service is not required and redesign its init integration. Do not use binaries from another model. |
| VNDK/framework mismatch | Vendor repository contains VNDK 28 libraries; device matrix declares SDK 32 and BoardConfig uses `BOARD_VNDK_VERSION := current`. | Establish a supported Android 12L legacy-vendor strategy and pass assembled VINTF/VNDK checks. Do not simply change the version string. |
| Encryption mode mismatch | Kernel defconfig has legacy `CONFIG_EXT4_ENCRYPTION`, lacks `CONFIG_FS_ENCRYPTION`; fstab uses `encryptable=footer` while BoardConfig declares metadata encryption. | Decide the exact stock-compatible encryption design; verify kernel Kconfig, fs_mgr/vold, metadata partition, keymaster/gatekeeper and recovery together. |
| AVB/signing model | AVB uses test key material; bootloader trust and rollback configuration are unknown. | Document bootloader acceptance and rollback requirements; generate images with an appropriate project signing model. Never treat test keys as production signing. |
| Recovery compatibility bypass | `TARGET_DISABLE_RECOVERY_AVB_VINTF_CHECK := true`. | Re-enable and pass the appropriate checks, or document a technically justified recovery-specific exception with test evidence. |
| Partition and boot layout | Declared partition sizes and boot header/page/offset assumptions lack comparison with authenticated CPH2015 stock metadata. | Compare every image/partition size and boot header field with the exact stock device layout. No flashing before this passes. |

## Priority 2 — Build integration and compatibility checks

1. Audit every source path in `OP4C7D-vendor.mk` and ensure all referenced files exist in the synced source tree.
2. Run product/lunch parsing for the intended Android 12L branch; resolve missing inherited makefiles and duplicate/broken prebuilt-copy exceptions.
3. Run `checkvintf` against the final assembled framework, device, vendor and ODM manifests/matrices; validate HAL instances including DRM, camera, radio, keymaster and gatekeeper.
4. Audit proprietary ELF files: architecture, interpreter, `DT_NEEDED`, symbol versions, linker namespaces and VNDK dependencies.
5. Confirm kernel toolchain selection from actual compiler/linker command lines. The inspected Linux 4.9 Makefile does not prove that `LLVM=1 LLVM_IAS=1` selects Clang as expected.
6. Build the kernel and inspect Image.gz-dtb/DTBO outputs before attempting a full ROM build.
7. Compile SELinux policy with enforcing/neverallow checks enabled.

## Priority 3 — First build and validation

Only after Priority 0–2 are closed:

1. Sync the exact Android 12L source manifest and all device/kernel/vendor projects at pinned revisions.
2. Run product configuration and build a reproducible kernel image.
3. Run a full `bloom_OP4C7D` Android 12L build on a suitable Linux x86_64 host with adequate RAM and storage.
4. Inspect image formats, AVB descriptors, partition sizes, VINTF and recovery outputs.
5. Prepare a recovery/rollback plan and test only on the exact target device after all static checks pass.

## What can be done without the handset or a build host

- Continue source-path audits and documentation in GitHub.
- Correct obvious source manifest and packaging inconsistencies only when the exact source is confirmed.
- Prepare scripts/checklists for later validation.

## What cannot honestly be marked complete from GitHub browsing alone

- Kernel compilation or full ROM compilation.
- Final VINTF compatibility (`checkvintf`).
- SELinux policy compilation and enforcing boot.
- ELF runtime/linker compatibility.
- Exact partition/bootloader/AVB compatibility.
- Successful boot, radio/camera/sensor functionality, encryption or recovery operation.

## Current readiness verdict

**NOT BUILD-READY.** Several priority-1 blockers remain unresolved. The repository is still in source-audit and preparation stage; no build or device modification has occurred. Progress percentages are intentionally not assigned because source review completion is not equivalent to build or boot readiness.

## Related audit reports

- `docs/CONSOLIDATED_READINESS_REPORT.md`
- `docs/MISSING_INIT_SERVICE_DEPENDENCIES.md`
- `docs/PRODUCT_BOARD_BUILD_CONFIG_REVIEW.md`
- `docs/ANDROID12L_VENDOR_VINTF_COMPATIBILITY_REVIEW.md`
- `docs/KERNEL_VENDOR_ANDROID12L_COMPATIBILITY_REVIEW.md`
