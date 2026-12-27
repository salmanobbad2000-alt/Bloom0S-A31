# OP4C7D Build Integration Audit

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765
Base under evaluation: LineageOS 19.1 (Android 12L / API 32)

## Checks that passed at source-text level

1. `AndroidProducts.mk` exists and declares `bloom_OP4C7D.mk`.
2. It declares lunch choices `bloom_OP4C7D-user`, `bloom_OP4C7D-userdebug`, and `bloom_OP4C7D-eng`.
3. `bloom_OP4C7D.mk` inherits the BloomOS full-phone product and the OP4C7D device product.
4. `device.mk` includes the proprietary vendor makefile at `vendor/oppo/OP4C7D/OP4C7D-vendor.mk`.
5. The device product sets `PRODUCT_SHIPPING_API_LEVEL := 28`, consistent with the known Android 9 launch baseline. This value is not itself a statement that the target system must remain Android 9.

These checks confirm that basic product registration and local source paths are present; they do not prove that Soong/Make can parse or build the product on Android 12L.

## Build blockers and high-risk compatibility items

### 1. Kernel version and compiler integration — unresolved / high risk

- Kernel source reports Linux 4.9.117.
- Device `BoardConfig.mk` sets `TARGET_KERNEL_ADDITIONAL_FLAGS += LLVM=1 LLVM_IAS=1`.
- BloomOS `vendor/bloom/config/BoardConfigKernel.mk` defines a clang prebuilt path (`clang-r416183b1`) and host clang variables, but its LLVM flag branch only adds `LLVM=1 LLVM_IAS=1` automatically for kernel versions 5.4 and 5.10.
- The same common makefile derives the arm64 cross-compile prefix from the GCC 4.9 toolchain. The inspected Linux 4.9 kernel Makefile sets `CC = $(CROSS_COMPILE)gcc` and does not show the newer `LLVM=1` selection logic in the inspected compiler assignment area.

Assessment: the device-specific LLVM flags are not enough to establish that the 4.9 kernel is actually compiled with clang. The intended compiler path is inconsistent/unclear. This must be resolved by inspecting the exact Android build kernel invocation and then running a kernel-only compile test in a proper build environment. Do not change the compiler flags blindly.

### 2. Legacy kernel command line and SELinux — release blocker

- Kernel defconfig embeds `androidboot.selinux=permissive` in `CONFIG_CMDLINE`.
- Device BoardConfig also has a permissive SELinux command-line value.
- Device BoardConfig sets `SELINUX_IGNORE_NEVERALLOWS := true`.

Assessment: these are development/debug accommodations, not acceptable release security settings. A safe port requires enforcing SELinux and resolving policy denials properly; neverallow checks must not be globally bypassed for a release build.

### 3. Recovery/VINTF bypass — unresolved

- Device BoardConfig sets `TARGET_DISABLE_RECOVERY_AVB_VINTF_CHECK := true`.

Assessment: this suppresses a validation path and cannot be treated as proof that AVB/VINTF is correct. Keep the earlier VINTF review marked preliminary until assembled validation succeeds without bypasses.

### 4. Android 9-era product assumptions

- Device product still declares shipping API 28.
- Product installs several legacy HIDL services and a RenderScript implementation.
- These entries need module-availability and interface checks against the exact LineageOS 19.1 source tree. Do not delete or replace them based on names alone.

### 5. Missing optional dependency declaration

- No `lineage.dependencies` file was found at the device-tree root in the inspected branch.
- This is not automatically a build failure because the current local manifest pins the known device, kernel, vendor, BloomOS common, and Crowdin repositories. It does mean future device-specific dependencies must be explicitly documented if discovered.

## Result

- Product registration: PASS (text-level only).
- Device/vendor path wiring: PASS (text-level only).
- Kernel 4.9.117 with the declared LLVM/GCC setup: NOT VERIFIED; high-risk blocker.
- SELinux release configuration: FAIL for release readiness; development settings must be removed/reworked after policy audit.
- Recovery/VINTF validation: NOT VERIFIED; bypass must not be counted as a pass.
- Android 12L full product build: NOT RUN.
- Kernel build: NOT RUN.
- Device boot/runtime tests: NOT RUN.

## Next gate

1. Resolve the kernel compiler invocation from the Android 12L build system and prove whether this 4.9 tree builds with the selected toolchain.
2. Run a kernel-only compile test without touching the phone.
3. Port SELinux policy toward enforcing mode and remove neverallow/recovery validation bypasses only after the corresponding policy and VINTF checks are corrected.
4. Validate every listed product module against the pinned LineageOS 19.1 tree.

No ROM image has been produced. No device has been flashed, repartitioned, or modified.
