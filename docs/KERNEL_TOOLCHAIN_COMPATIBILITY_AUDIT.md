# OP4C7D Kernel Toolchain Compatibility Audit

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765
Android 12L baseline: LineageOS 19.1
Source refs:
- Device tree: BloomOSLabs/android_device_oppo_OP4C7D @ 93abe47f27f9848749bb106b4958663261727f0c
- Kernel: BloomOSLabs/android_kernel_oppo_OP4C7D @ 2d30f0caba3d9ad658698c70a4f18134bcac5073
- Common kernel config: BloomOSLabs/vendor_bloom @ 9d3b1a24875e1f72ad6c1a73e0b1855a25a106c4

## Scope
Static inspection of device BoardConfig.mk, vendor_bloom/config/BoardConfigKernel.mk, kernel Makefile, and the device defconfig. No kernel compilation or Android build was run.

## Findings

### 1. Kernel age and compiler path require an explicit compatibility decision — BLOCKER
- The device kernel reports Linux 4.9.117.
- Device BoardConfig.mk sets TARGET_KERNEL_ADDITIONAL_FLAGS += LLVM=1 LLVM_IAS=1.
- The shared BoardConfigKernel.mk selects the clang prebuilt clang-r416183b1 and configures GCC 4.9 cross-toolchain paths for arm64 and arm.
- However, the shared configuration only appends LLVM=1 LLVM_IAS=1 automatically when TARGET_KERNEL_VERSION is 5.4 or 5.10. This kernel is 4.9, so that shared conditional does not cover it.
- The kernel's top-level Makefile explicitly assigns CC = $(CROSS_COMPILE)gcc in its tool variable block. The static source alone does not establish whether the Android build's exact make invocation passes a command-line CC override or whether the device's additional LLVM flags reach the final kernel make invocation.
- Therefore clang selection is not proven. Do not assume that adding LLVM=1 automatically makes this 4.9 kernel compile with clang.

### 2. Cross-compile prefix differs between defconfig and common build defaults — NEEDS RESOLUTION
- The device defconfig contains CONFIG_CROSS_COMPILE="aarch64-linux-gnu-".
- The shared Lineage common kernel configuration defaults the arm64 GCC toolchain prefix to aarch64-linux-android- and points to the Android GCC 4.9 prebuilt.
- A command-line CROSS_COMPILE can override the defconfig value, but the exact effective invocation has not been captured. This must be resolved from the Android build's kernel task and actual build log, not by guessing.

### 3. Host tools and compatibility
- The shared configuration pins clang-r416183b1 for host compiler variables and uses Lineage prebuilts for make, flex, bison, and m4.
- It also configures separate 32-bit cross-toolchain paths for arm compatibility objects on arm64.
- These settings are source-level declarations only; availability and successful invocation of all prebuilts have not been tested.

### 4. Kernel command line still requests permissive SELinux
- Device BoardConfig.mk includes androidboot.selinux=permissive in BOARD_KERNEL_CMDLINE.
- Kernel defconfig CONFIG_CMDLINE also includes androidboot.selinux=permissive.
- This is a security/release blocker already tracked in SELinux_INIT_AUDIT.md. It must not be removed until the combined policy is compiled and validated; equally, permissive mode must not be treated as a release-ready workaround.

## Additional check — pinned LineageOS 19.1 manifest toolchain entries

The LineageOS 19.1 `default.xml` and `snippets/lineage.xml` were inspected from the selected branch.

Confirmed manifest declarations include:
- `prebuilts/clang/host/linux-x86` — platform host Clang package.
- `prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9` — Linux-hosted AArch64 Android GCC 4.9 cross-toolchain.
- `prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9` — Linux-hosted 32-bit ARM Android GCC 4.9 cross-toolchain.
- The corresponding Darwin GCC projects are also listed, but are not the Linux build-host tools.

No separate `prebuilts/clang/kernel/linux-x86/clang-r416183b` project was found in these two manifest files. This is not by itself proof that the configured compiler path is unavailable: the shared build may use the platform host Clang package or another source. It does mean the standalone kernel-Clang prebuilt must not be assumed to arrive from the inspected manifest entries.

### Updated assessment

The manifest does provide the expected Linux GCC 4.9 cross-toolchain projects for AArch64 and ARM, which supports the GCC/binutils side of the configured legacy kernel build. The presence of the platform host Clang project does not settle the kernel's effective compiler selection. Actual synced file paths, compiler versions, and the final kernel make command remain unverified; a kernel-only compile is still required.

## Correction — exact BloomOS kernel make invocation traced

The previous assessment marked the effective compiler as wholly unknown because the kernel's top-level Makefile contains a GCC-oriented `CC` assignment. That was too cautious/incomplete: the pinned BloomOS kernel task was inspected, and it explicitly supplies a command-line `CC` override when Clang compilation is enabled. Command-line Make variables take precedence over ordinary Makefile assignments.

From the pinned `vendor_bloom/build/tasks/kernel.mk` and `config/BoardConfigKernel.mk`:

- `TARGET_KERNEL_CLANG_COMPILE` defaults to enabled unless set to `false`.
- The device does not set it to `false`; therefore the common kernel task selects its Clang path.
- The task prepends `TARGET_KERNEL_CLANG_PATH/bin` to PATH and supplies `CC="$(CCACHE_BIN) clang"` (or `CC="clang"` when no ccache wrapper is configured) on the kernel make command.
- The task supplies `CLANG_TRIPLE=aarch64-linux-gnu-` for arm64.
- The common BoardConfig sets `HOSTCC` and `HOSTCXX` to the pinned `clang-r416183b1` prebuilt.
- The shared kernel config sets the arm64 GCC 4.9 prefix to `aarch64-linux-android-` and supplies 32-bit ARM compatibility prefixes for the arm64 build.
- The pinned LineageOS 19.1 Soong source sets default platform Clang to `clang-r416183b1` (Clang 12.0.7), absent an environment override.
- The device's `TARGET_KERNEL_ADDITIONAL_FLAGS += LLVM=1 LLVM_IAS=1` is appended by the kernel task to `KERNEL_MAKE_FLAGS`, so these flags do reach the generated make command even though the shared BoardConfig's automatic LLVM flag branch only covers kernel versions 5.4 and 5.10.

### Updated assessment

The intended effective compiler is therefore Clang, with GCC 4.9 cross-binutils/toolchain paths available for compatibility; the earlier suggestion that the GCC-oriented top-level `CC` assignment necessarily wins is incorrect. The configured LLVM flags are explicitly passed by the device config, but whether this exact Linux 4.9.117 MediaTek tree correctly uses LLVM integrated assembler and all requested LLVM substitutions remains **unverified**. The final expanded command has not been captured from a real product build, the prebuilts have not been checked in a synced checkout, and no kernel compilation has run.

Do not change the compiler flags based on static review alone. The next decisive check is a kernel-only build in the actual pinned source tree, with its emitted command and tool versions recorded.

## Required next checks
1. Inspect the exact LineageOS 19.1 build/make kernel task to determine how TARGET_KERNEL_ADDITIONAL_FLAGS and TARGET_KERNEL_CLANG_COMPILE are translated into make arguments.
2. Record the final kernel make command for this device and determine the effective CC, CROSS_COMPILE, LLVM, LLVM_IAS, HOSTCC, and HOSTCXX values.
3. Confirm that the selected compiler and binutils can compile this specific Linux 4.9.117 MediaTek tree. Do not change compiler settings based only on the version heuristic.
4. Run a kernel-only build in a suitable Linux build environment and inspect the generated Image.gz-dtb and DTBO outputs. This has not been done.
5. Reconcile the effective compiler/cross-prefix settings with the pinned toolchain prebuilts before starting the full Android build.

## Result
- Kernel source/version identified: PASS (static inspection only).
- Effective kernel compiler: NOT VERIFIED.
- Effective cross-compile prefix: NOT VERIFIED.
- LLVM/IAS compatibility for this 4.9 tree: NOT VERIFIED.
- Kernel-only build: NOT RUN.
- Full Android build: NOT RUN.
- Device flashed or modified: NO.

## Conclusion
The kernel toolchain configuration is currently ambiguous and must be resolved before a full Android 12L build. The source contains a legacy GCC-oriented Linux 4.9 Makefile, while the device config requests LLVM flags and the shared Lineage kernel config's automatic LLVM handling is limited to newer kernel versions. Preserve the pinned sources and defer toolchain edits until the exact build invocation and a kernel-only test establish a safe configuration.
