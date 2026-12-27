# Product / Vendor Package Dependency Audit

Date: 2026-12-27

## Scope and method

Reviewed:
- Device tree `AndroidProducts.mk`, `device.mk`, `BoardConfig.mk`, and `proprietary-files.txt` on branch `bloom-2.0`.
- Vendor tree `OP4C7D-vendor.mk` and recursive repository tree on branch `bloom-1.0`.

This is a source-tree consistency audit only. It is not a successful Android build, Soong/Make module resolution, ELF dependency check, or device test.

## Confirmed results

1. `AndroidProducts.mk` declares one product makefile, `bloom_OP4C7D.mk`, and three lunch choices: user, userdebug, and eng. The declarations are present, but lunch parsing has not been run.
2. `device.mk` adds package modules for Health 2.1 implementation/service, Keymaster 3.0, Gatekeeper 1.0, RenderScript, sensor NDK bridge, and several init/rootdir files. It also inherits `vendor/oppo/OP4C7D/OP4C7D-vendor.mk`.
3. The generated vendor makefile explicitly adds four stock package names: `ImsService`, `WfoService`, `MtkCarrierConfig`, and `Stk1`. Its remaining large sections primarily stage proprietary files through `PRODUCT_COPY_FILES`; copied blobs are not equivalent to build modules listed in `PRODUCT_PACKAGES`.
4. `device.mk` declares `PRODUCT_SOONG_NAMESPACES += $(LOCAL_PATH)`. No additional vendor namespace is declared in the reviewed device file; the vendor makefile is inherited for its package and copy declarations.
5. The device `proprietary-files.txt` contains 1,886 non-comment entries. The vendor branch tree contains 2,124 entries and is not truncated. A path-level comparison found all 1,886 listed source paths represented in the vendor repository tree. This confirms repository path presence only, not blob validity, correct extraction provenance, ELF compatibility, or presence in a stock CPH2015 image.
6. The vendor repository includes init rc files for Health 2.0, Keymaster 3.0, Gatekeeper 1.0, audio, Bluetooth, DRM, graphics, sensors, thermal, USB, Wi-Fi and other services. This is useful source evidence but does not establish that each declared HAL can start successfully on Android 12L.

## Findings requiring resolution

### A. Health service generation mismatch — HIGH

The device makefile requests:
- `android.hardware.health@2.1-impl`
- `android.hardware.health@2.1-impl.recovery`
- `android.hardware.health@2.1-service`

The vendor tree separately contains an init declaration for `android.hardware.health@2.0-service`, and the earlier VINTF review found a Health 2.0 declaration. This may be an intentional framework/vendor split, but the final product composition and service ownership are not demonstrated. Check the Android 12L health HAL packaging rules and final merged VINTF before changing either side.

### B. Init-file packaging versus init-file availability — MEDIUM

`device.mk` lists many init rc filenames as `PRODUCT_PACKAGES`. The vendor tree also supplies numerous vendor init rc files through its generated copy list. The same filename appearing in multiple source locations or init partitions can cause confusion; the actual destination path and import chain must be checked in the final target-files package. This source review does not establish duplicate runtime imports.

### C. Build-module existence remains unverified — HIGH

The presence of names in `PRODUCT_PACKAGES` does not prove that corresponding Android.bp/Android.mk modules are available in the selected Android 12L source checkout. This is especially important for Health, Keymaster, Gatekeeper, RenderScript and sensor bridge modules. The device/vendor repositories alone are not a complete Android source tree, so module resolution cannot be completed here.

### D. Board-level blockers remain outside this audit — HIGH

The reviewed BoardConfig still enables permissive SELinux boot arguments and `SELINUX_IGNORE_NEVERALLOWS`, declares `BOARD_VNDK_VERSION := current` while the blob inventory includes VNDK 28 libraries, and uses test AVB keys. These are not fixed by package inventory consistency and remain pre-build blockers requiring evidence-based resolution.

## Recommended next actions

1. Verify exact Android 12L module definitions for every device `PRODUCT_PACKAGES` entry against the intended LineageOS 19.1 source manifest.
2. Reconcile Health 2.1 framework-side packaging with the vendor Health 2.0 service, init rc, and merged VINTF.
3. Inspect final init import paths and copy destinations for duplicate or conflicting rc files.
4. Run lunch parsing, Soong/Make module resolution, VINTF checks, and ELF dependency checks in a complete Android build environment.
5. Do not remove packages, replace HAL versions, or change VNDK settings solely from this static inventory.

## Status

Package/file inventory consistency: **repository path presence confirmed for all 1,886 proprietary-files entries**.

Android build readiness: **NOT VERIFIED**. No full source build, image build, boot test, or device validation was performed.
