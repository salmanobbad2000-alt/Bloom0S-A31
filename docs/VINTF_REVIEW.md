# BloomOS-A31 — VINTF Review (Phase 3)

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765
Scope: Static XML/source review only. No build, VTS, boot test, or device modification has been performed.

## 1. Important FCM clarification

The device manifest declares target-level="3". This is the device's shipping/target FCM level, not an Android SDK/API level.

Android 12 uses FCM level 6 as its current level, but Android framework releases carry multiple FCMs for upgrade compatibility. Therefore, target level 3 is not automatically incompatible with Android 12L. The correct check is whether the chosen Android 12L framework branch includes and accepts FCM level 3 and whether the HAL declarations satisfy that matrix. AOSP matching rules require the device manifest target level to match the FCM level of the matrix being used; they do not require every upgraded device to change to the newest FCM level.

Sources:
- AOSP FCM lifecycle: https://source.android.com/docs/core/architecture/vintf/fcm
- AOSP matching rules: https://source.android.com/docs/core/architecture/vintf/match-rules
- AOSP FCM 3 matrix reference: https://android.googlesource.com/platform/hardware/interfaces/+/dd789ad9d/compatibility_matrices/compatibility_matrix.3.xml

## 2. Device manifest findings

The device manifest contains 66 HIDL HAL blocks and declares target FCM level 3.

A text-level comparison against the FCM 3 matrix shows that the required core HAL declarations appear in the device manifest:
- audio 4.0
- audio.effect 4.0
- DRM 1.1
- gatekeeper 1.0
- graphics composer 2.1
- graphics mapper 2.0
- media OMX 1.0

Important qualification: the DRM manifest block has a version element of 1.0 but also contains explicit @1.1 fqname entries. This needs validation by Android VINTF tooling (assemble_vintf / target-files VINTF check); a text-only review cannot certify that the final assembled manifest passes.

Other listed device HALs include camera provider 2.4, configstore 1.1, keymaster 3.0, health 2.0, radio 1.2, Wi-Fi 1.2, and MediaTek/Oppo vendor HALs. Presence in XML does not prove that each corresponding service binary starts or works at runtime.

## 3. Device compatibility matrix

The active device compatibility matrix is included from BoardConfig.mk via DEVICE_MATRIX_FILE. It requires framework-side interfaces including:
- android.frameworks.schedulerservice 1.0
- android.frameworks.sensorservice 1.0
- android.hidl.allocator / manager / memory / token 1.0
- android.system.wifi.keystore 1.0
- vendor-ndk 32 and system-sdk 32

These requirements must be checked against the exact Android 12L framework manifest and framework compatibility data used by the ROM branch. In particular, scheduler-service availability is FCM-level dependent; do not remove or alter this requirement without a proper VINTF comparison.

The file named framework_compatibility_matrix.xml.disabled is not active as a device-specific framework matrix. It contains only an AVB entry and must not be treated as the Android 12L framework compatibility matrix.

## 4. ODM manifest selection — corrected source-level finding

The earlier statement that the generated vendor makefile selects only `manifest_dsds.xml` was incorrect and is superseded by this review.

The current `OP4C7D-vendor.mk` at vendor branch `bloom-1.0` contains four unconditional `PRODUCT_COPY_FILES` entries (lines 2019–2022). They copy all four named files into `$(TARGET_COPY_OUT_VENDOR)/odm/etc/vintf/`:

- `manifest_dsds.xml`
- `manifest_qsqs.xml`
- `manifest_ss.xml`
- `manifest_tsts.xml`

No `ODM_MANIFEST_FILES` selection was found in this makefile. The four files use distinct filenames; the static inspection does not establish whether the Android 12L VINTF loader consumes any of these nonstandard filenames, or whether another build/runtime mechanism selects one. Therefore, it is not accurate to claim that DSDS is selected by the makefile, nor to claim that all four are merged into the active device manifest.

There is supporting evidence that the intended device configuration is dual-SIM/DSDS:
- The device `manifest.xml` declares radio and MediaTek radio instances for `slot1` and `slot2`, plus secure-element instances `SIM1` and `SIM2`.
- The vendor repository's `vendor.prop` contains `persist.radio.multisim.config=dsds`, `persist.vendor.radio.msimmode=dsds`, and `ro.telephony.sim.count=2`.
- The separate `manifest_dsds.xml` declares two radio slots and two secure-element instances.

This is consistency evidence for DSDS, not proof that `manifest_dsds.xml` is the active ODM manifest. The exact target path, file loading behavior, and CPH2015 stock SKU must be confirmed from the final Android 12L build configuration and assembled VINTF output.

## 4A. Exact LineageOS 19.1 FCM 3 matrix cross-check (2026-12-27)

The exact `LineageOS/android_hardware_interfaces` file `compatibility_matrices/compatibility_matrix.3.xml` was retrieved from branch `lineage-19.1` at commit `a75ed25f1d361bb8da200c825514dc67fc3e5b2f`.

Confirmed source-level observations:
- The Android 12L base branch contains a framework compatibility matrix explicitly marked `type="framework" level="3"`. This confirms that FCM 3 is present in the selected branch; the device's target-level 3 is not rejected solely because Android 12L's current FCM is newer.
- The FCM 3 matrix marks DRM 1.1 as a required HAL (`optional="false"`), with crypto and DRM factory interfaces.
- The device manifest includes explicit DRM 1.1 factory FQNames, but its enclosing DRM HAL block declares `<version>1.0</version>`. This remains a concrete XML consistency item for `assemble_vintf` / final VINTF validation; do not edit it based on text comparison alone.
- The active device compatibility matrix requires `android.frameworks.schedulerservice@1.0`, `android.frameworks.sensorservice@1.0`, several core `android.hidl.*@1.0` services, Wi-Fi keystore, vendor-ndk 32, and system-sdk 32. This file must be checked against the exact assembled framework manifest and framework matrix, not just the FCM 3 file.
- The selected ODM DSDS manifest overrides radio, MediaTek radio, and secure-element HAL declarations. Its use is established by the vendor makefile, but whether DSDS matches the actual CPH2015 stock SKU remains unconfirmed.

This is a source-level comparison only. No `assemble_vintf`, `checkvintf`, target-files packaging, VTS, or runtime HAL test has been run. It is not a VINTF pass.

## 5. Current VINTF status

Preliminary text-level result: promising, but not passed.

Positive:
- Device target FCM level 3 is not by itself a blocker for an Android 12L upgrade.
- The required core HAL declarations visible in the FCM 3 matrix are represented in the device manifest.
- The vendor build makefile selects a specific DSDS ODM manifest.

Still unverified:
1. The exact Android 12L framework branch's FCM 3 and framework manifest contents.
2. The device compatibility matrix's framework-side HAL requirements against that exact framework manifest.
3. Final assembled VINTF output, including the DRM 1.1 declaration.
4. CPH2015 SKU/DSDS selection against stock firmware properties.
5. Actual vendor HAL service availability and runtime behavior.

## 6. Next validation

Use the exact Android 12L source branch selected for BloomOS and run its host-side VINTF assembly/compatibility checks against the generated target-files package. Then inspect failures one by one. No manual HAL version edits should be made based only on this static review.

Do not flash or modify partitions. The device must remain untouched until a reproducible build, VINTF pass, and recovery plan are available.

## Source files inspected

- Device manifest: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/manifest.xml
- Device compatibility matrix: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/compatibility_matrix.xml
- Device BoardConfig: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- Vendor makefile: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/OP4C7D-vendor.mk
- DSDS manifest candidate: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/proprietary/vendor/odm/etc/vintf/manifest_dsds.xml
- Vendor properties file: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/vendor.prop