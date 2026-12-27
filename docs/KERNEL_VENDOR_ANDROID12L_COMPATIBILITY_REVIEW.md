# BloomOS-A31 — Kernel and Vendor Baseline Compatibility Review

Date: 2026-12-27
Device: OPPO CPH2015 / OP4C7D / MT6765
Kernel repository: BloomOSLabs/android_kernel_oppo_OP4C7D
Pinned kernel revision from project manifest: 2d30f0caba3d9ad658698c70a4f18134bcac5073
Device tree branch: bloom-2.0
Vendor tree branch: bloom-1.0
Target framework: Android 12L / LineageOS 19.1

## Confirmed source facts

- The pinned kernel source exists and its top-level Makefile identifies Linux 4.9.117.
- The device BoardConfig selects `kernel/oppo/OP4C7D`, `oppo6765_19581_defconfig`, `Image.gz-dtb`, ARM64-compatible settings, 2048-byte kernel pages and boot header version 1.
- The selected defconfig exists and selects `CONFIG_MACH_MT6765`, `CONFIG_MTK_PLATFORM="mt6765"`, MediaTek camera/display/radio/connectivity drivers, ION, `CONFIG_DM_CRYPT`, `CONFIG_DM_VERITY`, `CONFIG_DM_VERITY_FEC`, `CONFIG_EXT4_ENCRYPTION` and SELinux boot parameters.
- The selected defconfig does not declare `CONFIG_FS_ENCRYPTION`; the checked config text contains legacy `CONFIG_EXT4_ENCRYPTION` only. This is a major encryption compatibility gap to investigate for Android 12L fscrypt expectations. Do not enable it blindly: verify Kconfig availability, filesystem implementation, vold/fs_mgr mode, key management and recovery together.
- BoardConfig passes `LLVM=1 LLVM_IAS=1`, but the inspected Linux 4.9 Makefile does not show modern `LLVM=1` variable handling. It has older compiler-selection logic based on `HOSTCC` and `cc-name`. Therefore the flags do not prove Clang is selected; actual build logs must confirm compiler, assembler and linker.
- The kernel tree is an older vendor MediaTek 4.9 branch. The vendor repository carries a VNDK 28 library inventory, while the device compatibility matrix declares SDK 32 and BoardConfig says `BOARD_VNDK_VERSION := current`. This combination requires a validated legacy-vendor compatibility path; it is not proven by source declarations.

## Compatibility assessment

| Area | Result | Why |
|---|---|---|
| Kernel source and target defconfig | PRESENT | Exact pinned source and selected defconfig are present. |
| SoC/platform alignment | SOURCE-ALIGNED | Device tree and defconfig both target MT6765 / OP4C7D. Exact board revision and DT match still require device evidence. |
| Kernel build | NOT TESTED | No kernel compile, image inspection or boot test was performed. |
| Clang toolchain selection | UNVERIFIED / RISK | LLVM flags in BoardConfig are not enough; this 4.9 Makefile uses older selection logic. |
| Android 12L filesystem encryption | BLOCKED FOR VALIDATION | `CONFIG_FS_ENCRYPTION` is not present in selected defconfig; only legacy ext4 encryption is declared. |
| dm-crypt / dm-verity | DECLARED | Kernel config enables them; runtime mapping, AVB chain and fstab semantics are not tested. |
| Vendor ABI baseline | BLOCKED / RECONCILE | Vendor VNDK 28 inventory conflicts with the declared SDK 32/current configuration unless a documented compatibility mechanism is proven. |
| Boot image assumptions | UNVERIFIED | Header v1, base, offsets, page size, Image.gz-dtb and separate DTBO declarations have not been compared with authenticated stock boot/dtbo images. |
| SELinux | BLOCKED | Device boot command line is permissive and device BoardConfig bypasses neverallow enforcement, as recorded in the board review. |

## Required next checks

1. Obtain authenticated stock CPH2015 boot, dtbo, vendor and recovery metadata and confirm the exact SKU/fingerprint before changing boot parameters or partition assumptions.
2. Establish the intended Android 12L encryption mode. Check whether this kernel branch supports the required fscrypt implementation and whether the exact device vendor firmware and recovery support it. Do not claim encryption compatibility from `CONFIG_EXT4_ENCRYPTION` alone.
3. Build the kernel using an explicitly selected, known-compatible toolchain and inspect the actual compiler/linker commands and build log. Do not assume `LLVM=1` works on this branch.
4. Compare the generated Image.gz-dtb and DTBO against the device's bootloader expectations; no flashing until validated.
5. Resolve VNDK 28 versus Android 12L framework compatibility using the exact platform branch and assembled VINTF checks.
6. Run kernel build, checkvintf, SELinux policy compilation, image inspection and eventually controlled boot testing only after the source and firmware gaps are closed.

## Result

Kernel source/defconfig review: COMPLETE FOR THE PINNED SOURCE.
Kernel/Android 12L compatibility: NOT PASSED / NOT PROVEN.
Encryption compatibility: BLOCKED FOR VALIDATION.
Kernel build and boot: NOT PERFORMED.
ROM build readiness: NOT PASSED.
No device changes or flashing were performed.

## Sources

- https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/tree/2d30f0caba3d9ad658698c70a4f18134bcac5073
- https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/blob/2d30f0caba3d9ad658698c70a4f18134bcac5073/Makefile
- https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/blob/2d30f0caba3d9ad658698c70a4f18134bcac5073/arch/arm64/configs/oppo6765_19581_defconfig
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/compatibility_matrix.xml
- https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/tree/bloom-1.0
