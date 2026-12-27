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

### 1. Kernel version and compiler integration — source-level path traced; runtime compatibility untested

- Kernel source reports Linux 4.9.117.
- Device `BoardConfig.mk` sets `TARGET_KERNEL_ADDITIONAL_FLAGS += LLVM=1 LLVM_IAS=1`.
- The pinned BloomOS kernel task defaults Clang compilation to enabled and passes `CC=clang` as a command-line make variable. This takes precedence over the kernel Makefile's ordinary GCC-oriented `CC` assignment.
- The task appends `TARGET_KERNEL_ADDITIONAL_FLAGS` to the kernel make flags, so the device's `LLVM=1 LLVM_IAS=1` values are forwarded.
- The pinned Linux 4.9 Kbuild files inspected do not implement the modern `LLVM=1` / `LLVM_IAS=1` tool-selection behavior. The intended setup is Clang for C compilation with GCC 4.9-prefixed assembler/linker tools, not a proven all-LLVM toolchain.

Assessment: the source-level compiler selection is no longer ambiguous. However, actual binary resolution, the fully expanded command, and successful compilation of this Linux 4.9.117 tree remain untested. Do not change flags until a kernel-only build log identifies a concrete failure.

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

## Additional source review — product and BoardConfig details

The pinned device-tree files `AndroidProducts.mk`, `bloom_OP4C7D.mk`, `device.mk`, and `BoardConfig.mk` were re-opened at the exact manifest revision.

### Findings requiring validation before a build

1. **OTA assertion aliases need device-identity confirmation.** `TARGET_OTA_ASSERT_DEVICE` lists `CPH2015,CPH2081,OP4C7D`. The project target is CPH2015 / OP4C7D. The CPH2081 alias must not be assumed compatible without confirming its product/SKU, partition layout, and firmware relationship. No alias was removed.
2. **Boot command line remains permissive.** `BOARD_KERNEL_CMDLINE` contains `androidboot.selinux=permissive`, consistent with the previously recorded kernel defconfig and SELinux release blocker.
3. **AVB configuration uses AOSP test keys.** BoardConfig points boot/system/vendor/recovery AVB signing to `external/avb/test/data/testkey_rsa2048.pem`. This is a development placeholder, not a production trust configuration. No key or AVB setting was changed.
4. **Recovery validation bypass remains enabled.** `TARGET_DISABLE_RECOVERY_AVB_VINTF_CHECK := true`; it must not be treated as a successful AVB/VINTF validation.
5. **Legacy compatibility switches are enabled.** The BoardConfig sets `BUILD_BROKEN_DUP_RULES`, `BUILD_BROKEN_ELF_PREBUILT_PRODUCT_COPY_FILES`, `BUILD_BROKEN_PREBUILT_ELF_FILES`, and `BUILD_BROKEN_VENDOR_PROPERTY_NAMESPACE`. Their necessity and exact Android 12L effects must be established by build diagnostics; they are not proof of compatibility.
6. **VNDK selection needs integration validation.** `BOARD_VNDK_VERSION := current` is declared while the proprietary vendor baseline originates from Android 9. The effective VNDK and linker namespace compatibility must be checked in the completed Android 12L product build.
7. **Partition declarations are source values only.** The configured system/vendor/boot/recovery/DTBO sizes have not been compared against verified CPH2015 partition metadata. Do not use them as evidence that generated images fit the real device.
8. **Product build description is Android 9-era.** `PRIVATE_BUILD_DESC` embeds an Android 9 stock build description. This may be intentional property compatibility metadata, but it must be reviewed against the target product properties and must not be mistaken for an Android 12L build identity.
9. **Product property continuation needs parser validation.** The `PRODUCT_DEFAULT_PROPERTY_OVERRIDES` block contains a commented-out assignment between continued lines. Its parsed Make value has not been tested with the pinned Android 12L build system; validate it with the real product parser rather than editing it based on visual inspection.

### Status

These are static source observations only. No files in the upstream device tree were modified. No product parsing, image sizing, AVB signing, OTA packaging, or device tests were run. The phone remains untouched.

## Kernel-task cross-check update

The pinned `vendor_bloom/build/tasks/kernel.mk` and `config/BoardConfigKernel.mk` were inspected after the earlier static review. The task passes a command-line `CC=...clang` override when `TARGET_KERNEL_CLANG_COMPILE` is enabled, and appends `TARGET_KERNEL_ADDITIONAL_FLAGS` to the final kernel make flags. Therefore the device's Clang request and `LLVM=1 LLVM_IAS=1` flags are wired into the intended invocation; the kernel Makefile's ordinary `CC = $(CROSS_COMPILE)gcc` assignment does not by itself override a command-line `CC`.

The exact compiler/binutils binaries and final expanded command remain untested because no full source checkout/build host is available in this repository workflow. Linux 4.9.117 support for the requested LLVM integrated assembler and all LLVM substitutions remains a kernel-build test requirement, not a pass.

## Result

- Product registration: PASS (text-level only).
- Device/vendor path wiring: PASS (text-level only).
- Kernel Clang/GCC invocation: source-level wiring reviewed; Linux 4.9.117 compilation remains NOT VERIFIED.
- SELinux release configuration: FAIL for release readiness; development settings must be removed/reworked after policy audit.
- Recovery/VINTF validation: NOT VERIFIED; bypass must not be counted as a pass.
- Android 12L full product build: NOT RUN.
- Kernel build: NOT RUN.
- Device boot/runtime tests: NOT RUN.

## Next gate

1. Verify the configured compiler and binutils in a synced Linux x86_64 checkout, capture the expanded kernel make command, and run a kernel-only compile test without touching the phone.
3. Port SELinux policy toward enforcing mode and remove neverallow/recovery validation bypasses only after the corresponding policy and VINTF checks are corrected.
4. Validate every listed product module against the pinned LineageOS 19.1 tree.

No ROM image has been produced. No device has been flashed, repartitioned, or modified.
