# Android 12L HAL / VINTF Source Compatibility Audit — OP4C7D

Date: 2026-12-27

Repositories inspected:
- Device: `BloomOSLabs/android_device_oppo_OP4C7D`, branch `bloom-2.0`
- Vendor: `BloomOSLabs/proprietary_vendor_oppo_OP4C7D`, branch `bloom-1.0`

## Scope

This is a static source-tree review of the device manifest, device compatibility matrix, vendor ODM VINTF manifests, vendor package-copy rules and proprietary blob inventory. No VINTF validation binary, Android build, HAL startup or device runtime test was available in this pass.

## Confirmed source findings

### 1. Device manifest

`manifest.xml` is a device manifest with `target-level="3"`. It declares standard Android HIDL HALs and numerous MediaTek/Oppo vendor HALs, including audio 4.0, camera provider 2.4, DRM 1.0/1.1 instances, gatekeeper 1.0, GNSS 1.0, graphics allocator 2.0/composer 2.1, health 2.0, keymaster 3.0, radio 1.2, secure element 1.0, sensors 1.0, thermal 1.0, USB 1.1, Wi-Fi 1.2, and vendor-specific MediaTek/Oppo interfaces.

The manifest is broad and includes interfaces whose runtime availability and exact instance names have not yet been verified against the CPH2015 stock image. Static declarations alone do not prove that the corresponding service binary, implementation library and init entry are all present and compatible.

### 2. Device compatibility matrix

`compatibility_matrix.xml` declares framework-side HIDL requirements and specifies:
- `vendor-ndk = 32`
- `system-sdk = 32`

These values correspond to the Android 12L-era target assumptions in this device configuration. They must be checked against the actual vendor image and framework compatibility matrix during a real VINTF validation.

### 3. Vendor ODM VINTF variants

The vendor repository contains four ODM device manifests:
- `manifest_dsds.xml`
- `manifest_qsqs.xml`
- `manifest_ss.xml`
- `manifest_tsts.xml`

They describe different radio/SIM instance layouts. The vendor makefile copies all four into `$(TARGET_COPY_OUT_VENDOR)/odm/etc/vintf/`. The source inspected here does not establish which manifest is selected or merged for the actual CPH2015 hardware configuration. This must be resolved from the exact stock image, product properties and VINTF assembly behavior; do not choose a variant by guessing.

The DSDS and SS variants use `override="true"` for radio and secure-element declarations; the QSQS and TSTS variants declare larger radio instance sets. This makes correct variant selection important.

### 4. VNDK / vendor baseline concern

The device `proprietary-files.txt` inventory is explicitly sourced from a stock Android 9 / API 28 build and contains many `vndk-28` and `vndk-sp-28` libraries in both 32-bit and 64-bit paths. Previous BoardConfig review also found `BOARD_VNDK_VERSION := current`.

This is a major unresolved compatibility concern for an Android 12L framework build. The compatibility matrix's `vendor-ndk 32` declaration does not itself convert or upgrade API-28 vendor blobs. We must determine the intended VNDK/vendor interface strategy and validate actual dependency resolution before changing any VNDK setting or replacing blobs.

### 5. Health HAL version requires reconciliation

The device manifest advertises `android.hardware.health@2.0`. The device `device.mk` adds Android Health 2.1 implementation/service packages, while the vendor blob inventory contains a vendor Health 2.0 service and its init file. This may be intentional when framework and vendor components are composed in a particular way, but the source snapshot does not establish which service is actually installed, registered and used. Confirm the final product package list, init declarations and runtime VINTF registration before modifying versions.

### 6. HAL package evidence

The proprietary blob list includes service executables and implementation libraries for several declared HAL families, including DRM 1.0/1.1, Gatekeeper 1.0, Health 2.0, Keymaster 3.0 and MediaTek vendor services. This is useful packaging evidence, but the list is a source inventory, not proof that every listed blob exists in the checked-out vendor tree or that its ELF dependencies resolve on Android 12L.

## Open blockers

1. Exact CPH2015 stock firmware identity and matching vendor/odm images are still required.
2. Determine the correct SIM/radio ODM manifest variant and whether the build currently installs multiple alternatives without a selection mechanism.
3. Reconcile Android 12L vendor-ndk/system-sdk declarations with the API-28 VNDK blob set and `BOARD_VNDK_VERSION := current`.
4. Reconcile Health 2.0 manifest declaration with the Health 2.1 product packages and vendor Health 2.0 service.
5. Validate every declared HAL instance against actual service binaries, init files, implementation libraries and stock VINTF data.
6. Run Android's VINTF compatibility checks and inspect final assembled vendor/odm manifests and matrices in a real build environment.

## Safe next actions

- Compare the exact CPH2015 stock `/vendor/etc/vintf` and `/vendor/odm/etc/vintf` contents with these source files.
- Inspect the product's final copied files and package selection before editing any manifest.
- Resolve the VNDK strategy using verified framework/vendor compatibility evidence.
- Run VINTF and dependency validation on the assembled build; do not suppress VINTF checks to hide mismatches.

## Status

**OPEN — BUILD BLOCKERS REMAIN.** This audit identifies source-level inconsistencies and questions for verification. No manifest, matrix, package list, blob or VNDK setting was changed. No Android build or device test has been performed.
