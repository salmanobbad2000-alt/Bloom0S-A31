# OP4C7D Android 12L Kernel Build Invocation Audit

Date: 2026-12-27
Device: OPPO A31 CPH2015 / OP4C7D / MT6765
Android base: LineageOS 19.1 (Android 12.1 / 12L)

## Exact source revisions inspected
- Device tree: BloomOSLabs/android_device_oppo_OP4C7D @ 93abe47f27f9848749bb106b4958663261727f0c
- Kernel: BloomOSLabs/android_kernel_oppo_OP4C7D @ 2d30f0caba3d9ad658698c70a4f18134bcac5073
- Bloom common build support: BloomOSLabs/vendor_bloom @ 9d3b1a24875e1f72ad6c1a73e0b1855a25a106c4
- Android build base: LineageOS/android_build branch lineage-19.1

## Important correction to the previous audit
The kernel build task is not located at build/make/core/tasks/kernel.mk in this source layout. The device's Bloom common build support provides it at:
vendor_bloom/build/tasks/kernel.mk
This file is the actual task implementation inspected below.

## Findings

### 1. Kernel build task and additional flags — VERIFIED
The Bloom kernel task documents TARGET_KERNEL_ADDITIONAL_FLAGS and appends that variable to KERNEL_MAKE_FLAGS. Its internal make command passes those flags to the kernel's make invocation. Therefore the device BoardConfig.mk setting:
TARGET_KERNEL_ADDITIONAL_FLAGS += LLVM=1 LLVM_IAS=1
does reach the kernel make command, assuming the Bloom kernel task is included by the selected build configuration.

### 2. The C compiler is explicitly selected as Clang by the Android task — VERIFIED AT SOURCE LEVEL
- The kernel task defaults TARGET_KERNEL_CLANG_COMPILE to enabled unless explicitly set to false.
- If enabled, it sets KERNEL_CC to CC="... clang" unless a device override exists.
- The task then passes KERNEL_CC to the kernel make command.
- The OP4C7D BoardConfig inspected does not set TARGET_KERNEL_CLANG_COMPILE=false or KERNEL_CC.
- GNU make command-line variable assignments override ordinary Makefile assignments. Thus the kernel Makefile's ordinary CC=$(CROSS_COMPILE)gcc assignment is overridden by the task's command-line CC=clang assignment.
- The kernel's scripts/Kbuild.include and arch/arm64/Makefile detect whether CC is clang and contain clang-specific compiler handling.

Result: The build configuration intends to use Clang as the kernel C compiler. This is more precise than the earlier statement that the effective compiler was wholly unknown.

### 3. Cross-compiler path and GNU binutils — VERIFIED AT SOURCE LEVEL
- vendor_bloom/config/BoardConfigKernel.mk configures the arm64 GCC 4.9 prebuilt directory and the aarch64-linux-android- prefix by default.
- It sets KERNEL_CROSS_COMPILE to a CROSS_COMPILE assignment using that toolchain path, and adds the 32-bit ARM compatibility toolchain assignments for arm64.
- The kernel task passes KERNEL_CROSS_COMPILE to the kernel make command.
- It leaves KERNEL_LD empty unless overridden. The Linux 4.9 kernel Makefile therefore retains its default LD=$(CROSS_COMPILE)ld and AS=$(CROSS_COMPILE)as assignments.
- The device defconfig's CONFIG_CROSS_COMPILE value is not the final authority when the task passes CROSS_COMPILE on the make command line.

Result: The intended combination is Clang for C compilation with GCC 4.9 cross-toolchain utilities available for assembler/linker and compatibility support. Actual executable resolution still needs a real build log.

### 4. LLVM=1 and LLVM_IAS are not implemented in the pinned Linux 4.9 Kbuild files — VERIFIED BY SOURCE SEARCH
The pinned kernel's top-level Makefile, scripts/Kbuild.include, scripts/Makefile.build, and arch/arm64/Makefile were inspected for LLVM and LLVM_IAS handling.
- These files include clang detection and clang-specific compiler flags.
- The inspected Kbuild files do not contain handling for the LLVM=1 or LLVM_IAS variables.
- The Bloom task adds LLVM=1 LLVM_IAS=1 because the device BoardConfig requests them, but this does not prove that this Linux 4.9 tree switches to LLVM's integrated assembler or LLVM binutils.
- The arm64 Kbuild defaults still define AS and LD using CROSS_COMPILE, unless other explicit overrides are supplied.

Result: Do not describe this configuration as a full LLVM toolchain build. It is configured for Clang C compilation with GCC-prefixed assembler/linker tools, while the two LLVM flags appear to be ignored by the inspected 4.9 Kbuild implementation.

### 5. Clang prebuilt version consistency — OPEN
- BoardConfigKernel.mk uses clang-r416183b1 for HOSTCC/HOSTCXX.
- The kernel task selects TARGET_KERNEL_CLANG_PATH from TARGET_KERNEL_CLANG_VERSION or LLVM_PREBUILTS_VERSION.
- The device BoardConfig does not explicitly set TARGET_KERNEL_CLANG_VERSION or TARGET_KERNEL_CLANG_PATH in the inspected file.
- The exact value of LLVM_PREBUILTS_VERSION and whether it resolves to the same prebuilt must be confirmed in the complete Lineage build environment.

## Current status
- Correct kernel task located: PASS.
- Additional flags propagation: PASS at source level.
- Clang C compiler selection: PASS at source level.
- GCC cross-toolchain prefix/path selection: PASS at source level.
- Full LLVM integrated assembler/binutils: NOT ESTABLISHED; LLVM flags are not handled in inspected Linux 4.9 Kbuild files.
- Exact resolved Clang prebuilt path/version: OPEN.
- Actual compiler executable resolution: NOT TESTED.
- Kernel-only compilation: NOT RUN.
- Full Android build: NOT RUN.
- Device modification or flashing: NO.

## Next safe engineering step
Before editing configuration, confirm the exact LLVM_PREBUILTS_VERSION value and the presence of the required compiler/binutils in a complete Linux build environment. Then run a kernel-only build and preserve the full command/output log. Only that test can establish whether this legacy MediaTek kernel compiles successfully with the selected mixed Clang/GCC toolchain.

No source configuration was changed in this audit.


## Follow-up: prebuilt version and manifest resolution (2026-12-27)

### Clang version — RESOLVED AT SOURCE LEVEL
- LineageOS 19.1's pinned android_build_soong source defines ClangDefaultVersion as clang-r416183b1 (cc/config/global.go, line 148).
- The same source returns ClangDefaultVersion as the default unless LLVM_PREBUILTS_VERSION is explicitly overridden.
- Bloom's pinned vendor_bloom BoardConfigKernel.mk sets CLANG_PREBUILTS to prebuilts/clang/host/<host>/clang-r416183b1.
- Therefore the Bloom HOSTCC/HOSTCXX paths and LineageOS 19.1's default kernel clang path are intended to resolve to the same Android S compiler directory, provided the standard AOSP prebuilt project is synced and no environment override changes LLVM_PREBUILTS_VERSION.
- AOSP's prebuilt documentation identifies clang-r416183b1 as the Android S release compiler. Android 12L belongs to the Android S release family.
- Important distinction: the separate LineageOS repository named android_prebuilts_clang_kernel_linux-x86_clang-r416183b is a different kernel-only prebuilt project and is not the same as the host platform directory clang-r416183b1. It must not be substituted for the configured path.

### GCC toolchain availability — MANIFEST AND FILE TREE CHECKED
- LineageOS 19.1 default manifest includes the Linux x86_64 AArch64 GCC 4.9 and ARM GCC 4.9 prebuilt projects.
- Both corresponding repositories expose a lineage-19.1 branch.
- Their bin directories contain the expected AArch64 GCC 4.9 utilities, including aarch64-linux-android-as, ld, gcc, plus kernel-prefixed variants.
- The 32-bit ARM GCC 4.9 bin directory contains arm-linux-androidkernel-as, ld, gcc, matching the configured CROSS_COMPILE_ARM32 prefix.
- The Bloom BoardConfigKernel.mk configured directories and prefixes therefore have corresponding tool names in the pinned LineageOS 19.1 GCC prebuilts.

### Revised status
- Clang version name: RESOLVED at source level (clang-r416183b1).
- Clang path agreement between Bloom host compiler variables and Lineage kernel task default: RESOLVED at source level.
- AArch64 GCC 4.9 prebuilt branch and tool names: VERIFIED in source manifest/repository tree.
- ARM32 compatibility GCC 4.9 prebuilt branch and kernel-prefixed tool names: VERIFIED in source manifest/repository tree.
- Exact downloaded file presence on a real build host: NOT TESTED.
- Actual compiler executable invocation: NOT TESTED.
- Kernel-only build: NOT RUN.
- Full Android build: NOT RUN.

## Next gate
The source-level toolchain naming and manifest integration now look internally consistent. The remaining proof is operational: sync the pinned manifest on a suitable Linux build host, verify the compiler binaries exist and report their versions, then run a kernel-only build and retain the complete log. No kernel flags or source settings should be changed before that test.
