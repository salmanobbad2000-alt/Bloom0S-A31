# BloomOS-A31 — Product and Board Build Configuration Review

Date: 2026-12-27
Target declared by project: OPPO CPH2015 / OP4C7D / MT6765
Android target: Android 12L / SDK 32 compatibility declarations
Device source branch reviewed: bloom-2.0

## Files reviewed

- BoardConfig.mk
- device.mk
- AndroidProducts.mk
- bloom_OP4C7D.mk
- rootdir/etc/fstab.mt6765
- manifest.xml
- compatibility_matrix.xml
- system.prop and vendor.prop

## Findings

| Area | Result | Evidence / gate |
|---|---|---|
| Product registration | PRESENT, unbuilt | AndroidProducts.mk declares bloom_OP4C7D user/userdebug/eng. The product makefile inherits core_64_bit, telephony, Bloom common and device.mk. Actual lunch parsing is not run. |
| CPU architecture | DECLARED | arm64 primary and arm32 secondary; MT6765 target. Needs confirmation against exact handset/vendor ABI and a real build. |
| Kernel wiring | DECLARED, untested | oppo6765_19581_defconfig, kernel/oppo/OP4C7D, Image.gz-dtb and LLVM flags are set. No kernel build was performed. |
| Boot command line | BLOCKED | androidboot.selinux=permissive is hardcoded in BOARD_KERNEL_CMDLINE. Must not be accepted for a secure release. |
| SELinux build policy | BLOCKED | SELINUX_IGNORE_NEVERALLOWS := true suppresses neverallow enforcement; policy must be corrected and compiled without this bypass. |
| AVB | BLOCKED | AVB is enabled but testkey_rsa2048.pem is used for boot/system/vendor/recovery. Test keys are not release signing keys; actual bootloader trust/rollback configuration is unknown. |
| Recovery VINTF | BLOCKED / needs justification | TARGET_DISABLE_RECOVERY_AVB_VINTF_CHECK := true disables a recovery compatibility check. It is not proof of a working recovery chain. |
| OTA device aliases | UNVERIFIED | TARGET_OTA_ASSERT_DEVICE includes CPH2015, CPH2081 and OP4C7D. CPH2081 must not be retained unless exact hardware/firmware equivalence is established. |
| Partitions | UNVERIFIED | Declared sizes: boot 32 MiB, dtbo 16 MiB, recovery 32 MiB, system 6 GiB, vendor 1.09375 GiB, cache 432 MiB, userdata about 20.6 GiB. No authoritative CPH2015 partition table was available for comparison. Do not flash or resize based on these declarations. |
| Encryption / metadata | NEEDS RECONCILIATION | fstab userdata uses encryptable=footer while BoardConfig declares BOARD_USES_METADATA_PARTITION := true. The inspected fstab does not declare a metadata mount entry. Exact stock layout, Android 12L fs_mgr behavior, keymaster/gatekeeper and recovery support must be checked together. |
| VINTF / framework level | PARTIAL | Device manifest target-level 3 and compatibility matrix vendor-ndk/system-sdk version 32 are declared. XML validation and assembled vendor/ODM/framework compatibility checks were not run. |
| Vendor build inheritance | PRESENT, unvalidated | device.mk inherits vendor/oppo/OP4C7D/OP4C7D-vendor.mk and BoardConfig includes BoardConfigVendor.mk. Existence and consistency in a fully synced source tree are not verified here. |
| Legacy build relaxations | REVIEW REQUIRED | BUILD_BROKEN_DUP_RULES, BUILD_BROKEN_ELF_PREBUILT_PRODUCT_COPY_FILES, BUILD_BROKEN_PREBUILT_ELF_FILES and BUILD_BROKEN_VENDOR_PROPERTY_NAMESPACE are enabled. Each must be justified against the chosen Android 12L branch rather than used to mask packaging errors. |
| Shipping API / vendor baseline | NEEDS VALIDATION | PRODUCT_SHIPPING_API_LEVEL is 28 and build description identifies Android 9 vendor firmware. The Android 12L framework/vendor compatibility path must be validated with the exact vendor image and VINTF tools. |

## Important scope notes

These are source-level findings. No Make/Soong product parsing, lunch selection, XML compatibility check, AVB image generation, SELinux policy compilation, partition-size comparison, kernel build or full ROM build has been run. A declared product is not proof of a buildable product.

## Required closure order

1. Confirm exact CPH2015 SKU and obtain authoritative stock partition metadata plus matching firmware fingerprint.
2. Resolve SELinux permissive command line and neverallow bypass through policy work; do not simply remove flags without validating policy.
3. Reconcile userdata footer encryption with metadata encryption, metadata partition presence, recovery and key management.
4. Establish the actual bootloader AVB acceptance chain and use appropriate project-controlled signing keys only after the signing model is decided.
5. Validate partition sizes, recovery/boot header and DTBO assumptions against stock device evidence.
6. Run lunch/product parsing, VINTF tools, SELinux compilation, kernel build and full Android 12L build on a suitable Linux x86_64 host.
7. Remove or justify build-broken compatibility flags and unverified OTA aliases.

## Result

Product/build configuration source review: COMPLETE FOR THE FILES LISTED.
Technical build readiness: NOT PASSED.
Device installation: NOT AUTHORIZED; no device changes performed.

## Source files

- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/device.mk
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/AndroidProducts.mk
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/bloom_OP4C7D.mk
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/rootdir/etc/fstab.mt6765
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/manifest.xml
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/compatibility_matrix.xml
