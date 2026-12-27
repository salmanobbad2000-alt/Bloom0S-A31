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

### 1. Kernel age and compiler path — intended selection identified; compatibility still untested
- The device kernel reports Linux 4.9.117.
- Device BoardConfig.mk sets TARGET_KERNEL_ADDITIONAL_FLAGS += LLVM=1 LLVM_IAS=1.
- The shared BoardConfigKernel.mk selects clang-r416183b1 and configures GCC 4.9 cross-toolchain paths for arm64 and arm.
- The pinned BloomOS kernel task defaults TARGET_KERNEL_CLANG_COMPILE to enabled and passes CC as a command-line make variable. This overrides the ordinary CC assignment in the kernel Makefile.
- The same task appends the device's TARGET_KERNEL_ADDITIONAL_FLAGS to the kernel make flags.
- Therefore the intended effective compiler is Clang. This does not prove that Linux 4.9.117 correctly supports the requested LLVM/IAS behavior; only an actual kernel-only build can establish that.

### 2. Cross-compile prefix — configured defaults identified; final invocation still needs capture
- The device defconfig contains CONFIG_CROSS_COMPILE="aarch64-linux-gnu-".
- The shared Lineage common kernel configuration configures the arm64 GCC 4.9 prefix as aarch64-linux-android- and provides 32-bit ARM compatibility prefixes.
- The task's exact final CROSS_COMPILE value must still be captured from a real build log; do not infer it from the defconfig alone.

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

No separate kernel-specific Clang project was found in the inspected manifest entries. The pinned common configuration references clang-r416183b1; its actual resolved path and binary availability must be checked in a synced checkout. Do not assume an additional standalone kernel-Clang package is present.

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
1. In a synced checkout, verify that the configured clang-r416183b1 binary and all GCC 4.9 cross-tool binaries exist; record their version output.
2. Capture the fully expanded kernel make command and record effective CC, CROSS_COMPILE, CLANG_TRIPLE, LLVM, LLVM_IAS, HOSTCC, and HOSTCXX values.
3. Run a kernel-only build in a suitable Linux x86_64 environment and inspect its logs and expected outputs. This has not been done.
4. If the Linux 4.9.117 tree fails with the configured LLVM/IAS flags, diagnose the actual compiler error before proposing any toolchain change.
5. Only after the kernel-only test succeeds should the project proceed to full Android source integration and build validation.

## Result
- Kernel source/version identified: PASS (static inspection only).
- Intended compiler path: Clang selected by the pinned kernel task; not build-tested.
- Effective cross-compile prefix: NOT CAPTURED from an actual build.
- LLVM/IAS compatibility for this 4.9 tree: NOT VERIFIED.
- Toolchain binaries in a synced checkout: NOT VERIFIED.
- Kernel-only build: NOT RUN.
- Full Android build: NOT RUN.
- Device flashed or modified: NO.

## Conclusion
Static tracing establishes that the pinned BloomOS task intends to invoke Clang and forwards the device's LLVM flags. It does not establish that this legacy Linux 4.9.117 tree builds successfully with that configuration. Keep the pinned sources unchanged until the tool binaries and expanded make command can be inspected in a real synced Linux environment and a kernel-only build has been tested.
