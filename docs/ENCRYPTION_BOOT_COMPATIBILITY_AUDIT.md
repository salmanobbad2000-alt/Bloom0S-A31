# Encryption and Boot Configuration Audit — OP4C7D / Android 12L

Date: 2026-12-27

## Scope

Static review of the OP4C7D device tree and vendor configuration. This is not a build result, cryptographic validation, or device test. No boot image or partition was changed.

## 1. Userdata encryption declarations

The device recovery fstab `rootdir/etc/fstab.mt6765` declares userdata with:
- ext4
- `encryptable=footer`
- `formattable`, `quota`, `resize`

The vendor fstab `proprietary/vendor/etc/fstab.mt6765` declares userdata with:
- ext4
- `fileencryption=aes-256-xts`
- `formattable`, `quota`, `resize`

The vendor properties file includes `ro.crypto.volume.filenames_mode=aes-256-cts`.

These declarations are not enough to prove Android 12L encryption compatibility. Recovery and normal-boot fstab entries can legitimately differ in role, but the intended device-encryption mode, metadata-encryption configuration, key-management integration, and recovery support must be checked against the exact LineageOS 19.1 source branch and a generated image. No such build output is available.

## 2. Metadata partition

Device `BoardConfig.mk` sets `BOARD_USES_METADATA_PARTITION := true`. The inspected recovery and vendor fstab files do not contain a `by-name/metadata` entry. The source review therefore cannot establish where or how metadata is mounted or whether the required metadata-encryption setup is complete. This is a high-priority integration question, not proof of a definite build failure.

## 3. Boot and recovery configuration

The device tree declares:
- boot image size: 32 MiB
- recovery image size: 32 MiB
- dtbo image size: 16 MiB
- boot image header version: 1
- separate DTBO handling
- `BOARD_BUILD_SYSTEM_ROOT_IMAGE := true`
- `BOARD_USES_RECOVERY_AS_BOOT := false`
- recovery fstab: `rootdir/etc/fstab.mt6765`

The kernel command line includes `androidboot.selinux=permissive`. The BoardConfig uses AOSP AVB test-key paths for boot, system, vendor, and recovery, and disables the recovery AVB VINTF check.

These settings are development placeholders / security-sensitive configuration and do not establish a production-valid verified-boot chain. Actual bootloader acceptance, image-header compatibility, AVB descriptors, rollback indexes, partition sizes, and recovery behavior are untested.

The tree's `TARGET_NO_BOOTLOADER := true` is a build-system declaration; it does not mean the physical device has no bootloader.

## 4. Android 12L compatibility questions still open

1. Confirm the Android 12L branch's expected fstab format and encryption mode for this legacy Android 9 vendor base.
2. Confirm metadata partition handling and metadata-encryption requirements.
3. Confirm that the recovery environment can understand and access the intended encrypted userdata format.
4. Confirm keymaster / gatekeeper / vold / fscrypt compatibility with the retained vendor implementation.
5. Confirm boot image header, kernel/DTB packaging, DTBO handling, and AVB descriptors against the exact CPH2015 boot chain.
6. Validate all of the above only through reproducible host-side build artifacts and static checks before any device-side work.

## Status

**Not validated.** The source contains differing recovery/vendor userdata encryption declarations, metadata support is enabled without a visible metadata fstab entry, and AVB uses test-key configuration. No definitive compatibility pass can be claimed.

No instructions for flashing or modifying device partitions are part of this audit.

## Sources

- Device BoardConfig: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- Recovery fstab: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/rootdir/etc/fstab.mt6765
- Vendor fstab: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/proprietary/vendor/etc/fstab.mt6765
- Vendor properties: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/vendor.prop
- Device product makefile: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/device.mk


## 5. Kernel encryption and block-layer configuration

The selected kernel defconfig `arch/arm64/configs/oppo6765_19581_defconfig` at kernel revision `2d30f0caba3d9ad658698c70a4f18134bcac5073` contains:
- `CONFIG_EXT4_FS=y`
- `CONFIG_EXT4_ENCRYPTION=y`
- `CONFIG_DM_CRYPT=y`
- `CONFIG_DM_VERITY=y`
- `CONFIG_DM_VERITY_FEC=y`

The kernel's ext4 Kconfig shows that `EXT4_ENCRYPTION` selects `FS_ENCRYPTION`; therefore, the absence of an explicit `CONFIG_FS_ENCRYPTION` line in the defconfig is not by itself evidence that fscrypt support is disabled. The kernel source also contains the FS encryption Kconfig and implementation files.

This is a positive source-level compatibility signal for ext4 per-file encryption and device-mapper crypt/verity support. It does not prove that the final generated kernel config enables every required option, that Android 12L vold/fscrypt interfaces match this vendor kernel implementation, or that key management works at runtime.

Kernel config source:
- https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/blob/2d30f0caba3d9ad658698c70a4f18134bcac5073/arch/arm64/configs/oppo6765_19581_defconfig
- https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/blob/2d30f0caba3d9ad658698c70a4f18134bcac5073/fs/ext4/Kconfig
