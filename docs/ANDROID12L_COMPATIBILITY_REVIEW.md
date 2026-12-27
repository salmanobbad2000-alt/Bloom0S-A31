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
- Vendor makefile: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-2.0/OP4C7D-vendor.mk
- Kernel source: https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/tree/bloom-2.0
