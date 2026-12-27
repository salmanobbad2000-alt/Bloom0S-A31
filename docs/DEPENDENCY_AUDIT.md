# BloomOS-A31 — Phase 3 Dependency Audit

Date: 2026-12-27  
Target: OPPO A31 CPH2015 / OP4C7D / MT6765  
Scope: Static repository and dependency inventory only. No build, boot test, or device modification has been performed.

## 1. Repositories and pinned source refs

All three upstream source repositories are archived. The device and vendor repositories have `bloom-1.0` as their default branch, while the inspected `bloom-2.0` branch exists and was explicitly selected for this audit. The kernel default branch is `bloom-2.0`.

| Repository | Inspected ref | Recursive tree entries | Tree SHA | Archived |
|---|---|---:|---|---|
| `BloomOSLabs/android_device_oppo_OP4C7D` | `bloom-2.0` | 76 | `93abe47f27f9848749bb106b4958663261727f0c` | Yes |
| `BloomOSLabs/android_kernel_oppo_OP4C7D` | `bloom-2.0` | 70,728 | See repository tree at pinned ref | Yes |
| `BloomOSLabs/proprietary_vendor_oppo_OP4C7D` | `bloom-2.0` | 2,110 | `3b7aba099aad5058ce3400d5622cb10fb4a164fb` | Yes |

Because the default branches differ, any future build manifest must pin the intended refs explicitly rather than relying on each repository's default branch.

## 2. Device tree

The device tree contains the expected product/build files, `BoardConfig.mk`, `device.mk`, `manifest.xml`, `compatibility_matrix.xml`, `proprietary-files.txt`, `setup-makefiles.sh`, rootdir configuration, and SELinux policy directory.

Confirmed configuration facts:
- The product description identifies an Android 9 / API 28 base.
- `PRODUCT_SHIPPING_API_LEVEL := 28`.
- The device manifest declares `target-level="3"` and legacy HIDL interfaces.
- The device compatibility matrix requests `vendor-ndk` 32 and `system-sdk` 32.
- `framework_compatibility_matrix.xml.disabled` is disabled and contains only an AVB vbmeta entry; it is not an active replacement for the Android framework's compatibility matrix.
- `BoardConfig.mk` includes permissive SELinux settings, `SELINUX_IGNORE_NEVERALLOWS := true`, test AVB key paths, and a recovery VINTF-check bypass. These are not acceptable as release-ready security settings.

The API 28 product baseline, manifest target level 3, and API 32 matrix declarations are different compatibility signals. They must be reconciled against the actual Android 12L framework and vendor image; none of them alone proves success or failure.

## 3. Kernel

The kernel repository contains a large source tree and the device-specific `oppo6765_19581_defconfig`. The kernel Makefile reports Linux 4.9.117, and the defconfig contains MT6765 platform configuration.

The presence of the defconfig is positive, but the old vendor-kernel baseline does not prove Android 12L readiness. Required kernel interfaces, binder behavior, filesystem/security options, vendor drivers, and the selected Android 12L common-kernel expectations still need build-time validation.

## 4. Vendor payload cross-check

The device `proprietary-files.txt` contains 1,886 non-empty, non-comment entries.

The generated vendor makefile contains 1,975 references to files under the vendor payload. All 1,975 referenced paths were found in the recursive vendor repository tree at the inspected ref (zero missing references in this static path check).

This verifies path presence for the generated makefile references only. It does **not** prove:
- that every binary is compatible with Android 12L;
- that all ELF shared-library dependencies resolve;
- that the blobs are extracted from the exact CPH2015 firmware revision;
- that every entry in `proprietary-files.txt` maps correctly to the generated payload; or
- that runtime HAL services work.

The vendor README describes the tree as a BloomOS 1.0 vendor tree. Source firmware/build identity still needs to be confirmed from the extraction provenance.

## 5. VINTF and compatibility work still required

A VINTF manifest describes device-provided HALs, while the framework compatibility matrix describes what the framework requires. These must be checked together; a manifest or matrix by itself is insufficient.

Next static checks:
1. Parse all active device, vendor, ODM, and SKU VINTF XML files.
2. Identify the exact Android 12L framework compatibility-matrix revision used by the intended ROM source.
3. Reconcile every required HAL name, format, version, and instance.
4. Verify VNDK/vendor-NDK and system-SDK declarations against the chosen framework branch.
5. Validate the generated vendor payload's ELF dependencies and partition destinations.
6. Verify the source firmware fingerprint and blob extraction provenance.

## 6. Current decision

**Dependency inventory: partially verified. Android 12L compatibility: not established.**

The vendor makefile's referenced payload paths exist, and the device/kernel source structures are present. However, the upstream repositories are archived, the device/vendor default branches differ from the selected ref, the device configuration carries an Android 9 baseline, VINTF reconciliation is incomplete, and security settings are not release-ready.

Do not flash, repartition, or modify the target phone. Continue with source-only checks until the framework/VINTF and binary dependency checks pass and a reproducible build plus recovery plan exists.

## Sources inspected

- Device tree: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/tree/bloom-2.0
- Kernel: https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/tree/bloom-2.0
- Vendor tree: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/tree/bloom-2.0
- AOSP VINTF documentation: https://source.android.com/docs/core/architecture/vintf
