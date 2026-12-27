# BloomOS-A31 — Android 12L / Vendor and VINTF Compatibility Review

Date: 2026-12-27
Device target: OPPO CPH2015 / OP4C7D / MT6765
Device tree: BloomOSLabs/android_device_oppo_OP4C7D @ bloom-2.0
Vendor tree: BloomOSLabs/proprietary_vendor_oppo_OP4C7D @ bloom-1.0

## Scope

Reviewed the device manifest and compatibility matrix, vendor repository recursive file tree, vendor makefile, vendor BoardConfig, and VNDK-related file inventory. This is source and repository inventory review only; no Android build or VINTF binary tool was run.

## Findings

| Area | Finding | Status |
|---|---|---|
| Device VINTF manifest | Declares target-level 3 and a broad HIDL set, including Android HALs and MediaTek vendor HALs. The XML was read but not run through checkvintf or assembled with the final vendor/ODM manifests. | PARTIAL |
| Device compatibility matrix | Declares vendor-ndk 32 and system-sdk 32, consistent with an Android 12L-era framework target declaration. This alone does not establish vendor compatibility. | DECLARED ONLY |
| Vendor manifest | No manifest.xml exists at the vendor repository root or in the recursive vendor tree inspected. The final vendor manifest may be supplied by stock image or another source, but it is not present in this repository snapshot. | MISSING FROM REPO / NEEDS SOURCE |
| Vendor VNDK inventory | Vendor repository contains `lib/vndk-28` and `lib64/vndk-28` entries, with a VNDK 28 library set. Device BoardConfig sets `BOARD_VNDK_VERSION := current`, while device matrix declares version 32. This is a material vendor/framework compatibility question requiring exact Android 12L build configuration and checkvintf/VNDK validation. | BLOCKED / RECONCILE |
| Required init executables | Recursive vendor tree contains none of `vendor/bin/permission_check`, `vendor/bin/remosaic_daemon`, `vendor/bin/terservice`, `vendor/bin/spm_loader`, despite device init files declaring services for them. | CONFIRMED SOURCE GAP |
| Other vendor payloads | The repository does contain selected files referenced by vendor makefile, including 32/64-bit libstdc++.so, the keymaster 3.0 service binary, and the MediaTek camera provider implementation. Presence does not prove ABI/link/runtime compatibility. | PARTIAL |
| Vendor package completeness | OP4C7D-vendor.mk is a large generated copy manifest. No complete source-path existence audit, ELF DT_NEEDED/symbol scan, linker namespace validation, or runtime test has been executed in this review. | NOT VERIFIED |
| DRM / Widevine | Device manifest includes DRM 1.0 declarations plus 1.1 instance entries. Exact implementation/library/service correspondence and final assembled manifest consistency remain unverified. | NEEDS VALIDATION |
| Keymaster / Gatekeeper | Device manifest declares Keymaster 3.0 and Gatekeeper 1.0; vendor makefile includes related service files. No runtime service registration, HAL compatibility, TEE or secure-storage test was run. | NEEDS VALIDATION |

## Interpretation

The vendor repository is not demonstrably ready to pair with Android 12L based on the current source snapshot. The VNDK 28 inventory versus the device's version-32/current declarations needs a deliberate compatibility plan, not a blind version substitution. The four missing init-referenced executables are confirmed absent from the checked-in vendor tree. They must be sourced from an authenticated stock firmware package for the exact CPH2015 SKU, or their service definitions and dependencies must be redesigned only after proving they are not required. Do not copy binaries from CPH2081 or another device based only on a similar codename.

## Required closure

1. Obtain authenticated stock CPH2015 firmware and record its build fingerprint, vendor image metadata, VNDK level, vendor manifest and partition layout.
2. Resolve the VNDK 28 versus Android 12L version-32/current configuration with the correct framework compatibility mechanism and validate the final assembled VINTF using platform tools.
3. Extract and verify the four missing service executables from the exact matching firmware; inspect ELF architecture, interpreter, DT_NEEDED, symbols, file permissions and SELinux labels.
4. Audit every PRODUCT_COPY_FILES source in OP4C7D-vendor.mk against actual checked-in payloads.
5. Validate all HAL declarations against actual vendor service binaries and libraries, including DRM, camera, radio, keymaster and gatekeeper.
6. Run checkvintf, linker/ABI checks, SELinux compilation and full product build on a suitable Linux x86_64 build host.

## Result

Vendor/VINTF source review: COMPLETE FOR THE REPOSITORY DATA EXAMINED.
Android 12L vendor compatibility: NOT PASSED / NOT PROVEN.
Full ROM build readiness: NOT PASSED.
Device flashing: NOT authorized; no device modifications performed.

## Sources

- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/tree/bloom-2.0
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/manifest.xml
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/compatibility_matrix.xml
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/tree/bloom-1.0
- https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/OP4C7D-vendor.mk
