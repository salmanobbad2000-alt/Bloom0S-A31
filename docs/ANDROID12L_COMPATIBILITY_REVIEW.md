# BloomOS-A31 — Android 12L Compatibility Review

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MediaTek MT6765

## Review status

**Phase 3 is in progress. Compatibility is not yet established.** This is a static source review only; no build, boot test, or device modification has been performed.

## Files inspected

- Device tree `manifest.xml` on `bloom-2.0`
- Device tree `compatibility_matrix.xml` on `bloom-2.0`
- Device tree `proprietary-files.txt` on `bloom-2.0`
- Device tree `device.mk` and `bloom_OP4C7D.mk` on `bloom-2.0`
- Vendor `OP4C7D-vendor.mk` on `bloom-2.0`
- Vendor `Android.mk` on `bloom-2.0`
- Kernel `Makefile` and `arch/arm64/configs/oppo6765_19581_defconfig` on `bloom-2.0`

## Findings

### 1. Android baseline mismatch — high priority

The device product file carries an Android 9 build description, and `device.mk` declares `PRODUCT_SHIPPING_API_LEVEL := 28`. The proprietary blob list is explicitly sourced from an Android 9 build. This is a legacy-vendor starting point, not proof that the blobs work unchanged on Android 12L (API 32).

### 2. VINTF / compatibility matrix needs reconciliation

The device compatibility matrix declares `vendor-ndk` version 32 and `system-sdk` version 32, while the device manifest lists legacy HIDL HALs (including audio 4.0, camera provider 2.4, keymaster 3.0, and other interfaces). The full framework compatibility matrix and actual vendor VINTF manifests must be checked together; these snippets alone cannot establish compatibility.

### 3. Proprietary vendor payload is not yet verified

The device tree has a long `proprietary-files.txt` list. The vendor makefile references a generated proprietary payload and multiple MediaTek framework/telephony components. A successful fetch of the makefile does not prove that every referenced binary exists, is for this exact handset build, or has compatible dependencies.

### 4. Kernel is an older vendor kernel — compiler path traced; build compatibility untested

The kernel Makefile reports Linux 4.9.117 and the MT6765 defconfig exists. Follow-up inspection of the pinned BloomOS kernel task confirms that it intends to pass Clang as the C compiler and forwards the device's LLVM flags. The pinned Linux 4.9 Kbuild files inspected do not implement modern LLVM=1 / LLVM_IAS=1 tool selection, so the intended setup is Clang C compilation with GCC 4.9-prefixed assembler/linker tools. This is a source-level configuration finding only: the actual compiler binaries, expanded command, and kernel-only compile have not been tested. Kernel version and compiler selection alone do not establish Android 12L compatibility; binder, filesystem, security, and vendor driver behavior still require build-time validation.

### 5. Security configuration is not release-ready

The device BoardConfig and kernel configuration include permissive SELinux boot arguments, and BoardConfig points AVB signing variables at test keys. These are development/security blockers and must not be copied into a release configuration.

### 6. Missing or incomplete repository metadata

A device-tree `vendorsetup.sh` was not found at the inspected branch path. A kernel README.md fetch returned 404, although the kernel Makefile, README, and defconfig were accessible. These observations require checking the actual repository tree and build integration; they are not by themselves proof that the source is unusable.


### 7. Android 9 vendor-library layout and Android 12L linker risk — high priority

A static inventory of the vendor repository at branch `bloom-1.0` (tree SHA `1ab8cdc591aed329130107cbc449f14ec01117cc`) found:

- 341 files under `proprietary/vendor/lib/` and 534 under `proprietary/vendor/lib64/`.
- 83 32-bit and 83 64-bit libraries under the legacy `proprietary/lib/vndk-28/` and `proprietary/lib64/vndk-28/` directories. The generated vendor makefile maps these into `system/lib/vndk-28/` and `system/lib64/vndk-28/`.
- The makefile also contains many direct copies of legacy MediaTek libraries into `system/lib/` and `system/lib64/`, alongside the vendor-partition copies. The source layout is clearly Android 9-era and must be checked against the Android 12L linker namespaces and the selected VNDK configuration; the file names and directory presence do not prove that these libraries are loadable on API 32.
- The device configuration previously inspected sets `BOARD_VNDK_VERSION := current`, while this vendor payload carries a `vndk-28` snapshot. Treat this as a configuration mismatch requiring reconciliation, not as proof of a runtime failure. Do not assume that changing the variable alone is a valid fix.
- Four biometric/face service libraries are explicitly copied to both `system/lib` and `system/lib64`. Their legacy system placement and dependencies need separate review against the Android 12 partition/linker model.

#### Remosaic-specific inventory

The vendor tree contains these four supporting libraries:

- `vendor/lib/libremosaic_wrapper.so`
- `vendor/lib/libremosaiclib.so`
- `vendor/lib64/libremosaic_wrapper.so`
- `vendor/lib64/libremosaiclib.so`

It also contains the 64-bit MediaTek camera Lomo-effect implementation/interface libraries. However, the repository tree does **not** contain `remosaic_daemon`, and the generated vendor makefile only copies the supporting shared libraries; it does not declare a corresponding daemon executable or a prebuilt shared-library module with explicit dependency metadata. Therefore, the presence of the libraries does not resolve the previously recorded missing-service finding and does not prove that the camera feature can start or work.

#### Scope and limitations

This was a path/name and makefile inventory only. The repository connector did not provide ELF metadata, so no ABI header, DT_NEEDED list, symbol-version, SONAME, or linker-namespace validation was performed. No `readelf`, `checkvintf`, Soong/Make evaluation, image assembly, or runtime test was run. The 32/64-bit directory split is evidence of intended ABI variants, not proof that each binary has the correct ELF architecture or compatible dependencies.

**Status:** vendor-library compatibility with Android 12L remains unverified. The next meaningful technical gate is ELF dependency/ABI analysis and evaluation of the final linker namespace/VNDK configuration in the exact LineageOS 19.1 build environment.


### 8. HAL service, media configuration, and ODM manifest cross-check

The vendor tree and generated makefile were cross-checked against the device manifest and selected device product configuration.

#### HALs with source-level support present

The vendor inventory contains the named service executables and several matching implementation libraries for core device services, including:

- Audio HIDL 4.0 service, with the device manifest declaring `android.hardware.audio@4.0`.
- Bluetooth HIDL 1.0 service and its MediaTek implementation, matching the device manifest's Bluetooth 1.0 declaration.
- Wi-Fi HIDL 1.0 service and its MediaTek implementation, while the device manifest declares Wi-Fi 1.2. This is not automatically a mismatch: the implementation may expose a newer interface, but the exact service registration and compatibility still need validation.
- Camera provider 2.4 implementation library and `camerahalserver`, consistent with the device manifest's camera provider 2.4 declaration.
- Sensors implementation and several other HIDL service binaries referenced by the vendor payload.

This is a presence/name cross-check only. It does not verify that each service binary registers every declared instance, that its ELF dependencies resolve, or that its HAL passes Android 12L VINTF checks.

#### Media and audio XML configuration

The audio policy references A2DP, USB, remote-submix, hearing-aid, and volume configuration fragments. The hearing-aid fragment is stored under the source tree's `proprietary/etc/` path rather than `proprietary/vendor/etc/`; the generated makefile separately maps the proprietary `etc` payload into the vendor image. Therefore, the source-path difference alone is not evidence of a missing target file.

The media codec configuration includes MediaTek audio/video, Google audio/video, and FFmpeg fragments; all referenced codec fragments checked in the vendor tree are present. XML syntax, include resolution in the final image, codec registration, and runtime behavior remain untested.

#### ODM VINTF manifest selection — high-priority unresolved issue

Four ODM manifest files exist and the generated vendor makefile copies all four into the same target directory, `vendor/odm/etc/vintf/`:

- `manifest_dsds.xml`
- `manifest_qsqs.xml`
- `manifest_ss.xml`
- `manifest_tsts.xml`

They describe different radio/SIM instance layouts: single-SIM, dual-SIM, triple-SIM, and quad-SIM variants. The DSDS file explicitly overrides radio and secure-element declarations; the others declare their own instance sets. The makefile entries inspected show unconditional copy mappings for all four files, with no visible SKU/property-based selection in that makefile.

This creates a high-priority VINTF assembly question: confirm how the final build selects or consumes these ODM manifests for the exact CPH2015 SKU. Do not assume that all four can safely be present together, and do not select one based only on the model name. The handset's exact stock SKU/SIM configuration and final assembled VINTF must settle this.

#### Updated assessment

- Audio, Bluetooth, Wi-Fi, and camera service files are present by path, but runtime compatibility is not established.
- Wi-Fi's declared manifest version (1.2) versus the service executable name (1.0) needs registration-level verification rather than judging from the filename.
- All four ODM radio manifests are copied by the vendor makefile; exact SKU selection and final VINTF assembly are still unresolved.
- No source files were changed in the upstream device/vendor repositories. This update is documentation only; no Android build, XML parser, `assemble_vintf`, `checkvintf`, or device test was run.


### 9. ODM manifest selection cross-check — correction and current evidence

The VINTF review found a correction to the earlier interpretation: `OP4C7D-vendor.mk` does not select only the DSDS manifest. Its lines 2019–2022 unconditionally copy all four named variants into `$(TARGET_COPY_OUT_VENDOR)/odm/etc/vintf/`. No `ODM_MANIFEST_FILES` selector was found in that makefile.

The device's base `manifest.xml` declares two radio slots (`slot1`, `slot2`) and two secure-element instances (`SIM1`, `SIM2`). The vendor `vendor.prop` file records DSDS settings (`persist.radio.multisim.config=dsds`, `persist.vendor.radio.msimmode=dsds`, `ro.telephony.sim.count=2`), and the separate `manifest_dsds.xml` also declares two slots. These are consistent with a dual-SIM configuration.

However, this does not prove that the named `manifest_dsds.xml` is loaded as the active ODM manifest. The static review did not establish how Android 12L handles these four nonstandard filenames under `vendor/odm/etc/vintf/`, nor did it inspect a final assembled VINTF image. Treat manifest selection as unresolved until the exact build output and VINTF assembly checks confirm it.

The earlier VINTF report has been corrected to remove the inaccurate claim that the makefile selects DSDS alone. This remains documentation/source inspection only; no build or device test was performed.

## Decision

**Do not start flashing or change device partitions.** Current evidence supports identifying candidate source repositories only. It does not support claiming a ready Android 12L ROM.

## Required next checks

1. Obtain complete recursive file inventories and exact commit SHAs for all three source repositories.
2. Verify that the vendor payload contains every referenced proprietary file and record the source firmware/build fingerprint.
3. Inspect all device and vendor VINTF manifests and compare them with the Android 12L framework compatibility matrix.
4. Identify the intended Android 12L / LineageOS 19.1 manifest, common dependencies, and required patches for MT6765.
5. Verify the pinned kernel compiler/binutils in a suitable Linux x86_64 environment and run a kernel-only build before attempting a full build.
6. Run static build-configuration checks and Android 12L VINTF/SELinux validation in the exact selected source environment.
6. Keep all work on source branches and do not make device-side changes until a reproducible build and recovery plan exist.

## Source links

- Device manifest: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/manifest.xml
- Device compatibility matrix: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/compatibility_matrix.xml
- Proprietary blob list: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/proprietary-files.txt
- Device product configuration: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/device.mk
- Vendor makefile: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/OP4C7D-vendor.mk
- Kernel source: https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/tree/bloom-2.0
