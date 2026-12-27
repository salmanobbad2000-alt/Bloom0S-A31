# OPPO A31 (OP4C7D) — Source Audit

Date: 2026-12-27

This is a read-only source review. It does not certify a successful Android 12L build and is not an installation guide.

## Device match

The inspected repositories identify the target as OPPO A31, CPH2015 / OP4C7D, using MediaTek MT6765 and board name `oppo6765_19581`. This matches the device identity recorded in `docs/DEVICE_AUDIT.md`.

## Source repositories and refs inspected

| Component | Repository | Ref | Finding |
|---|---|---|---|
| Device tree | https://github.com/BloomOSLabs/android_device_oppo_OP4C7D | `bloom-2.0` | Product files and BoardConfig exist; README still describes BloomOS 1.0. |
| Kernel | https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D | `bloom-2.0` | Kernel Makefile reports Linux 4.9.117; MT6765 defconfig exists. |
| Vendor | https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D | `bloom-2.0` | Vendor makefiles exist; proprietary payload completeness has not been measured. |

The three repositories are archived upstream, so they are read-only there. Their existence is useful source material, not proof of a maintained or validated Android 12L port.

## Important compatibility findings

1. The device-tree product file `bloom_OP4C7D.mk` sets `PRIVATE_BUILD_DESC` to an OPPO Android 9 / build fingerprint string.
2. `device.mk` sets `PRODUCT_SHIPPING_API_LEVEL := 28`, corresponding to the Android 9-era shipping API baseline.
3. The device-tree README on `bloom-2.0` still says “BloomOS 1.0”.
4. `BoardConfig.mk` and the kernel defconfig contain `androidboot.selinux=permissive`. This is not acceptable as a production security configuration and must not be carried forward as-is.
5. The BoardConfig references test AVB keys under `external/avb/test/data`. These are development placeholders, not release signing keys.
6. The kernel defconfig identifies an MT6765 platform and a 4.9-series kernel. This alone does not establish that the kernel is compatible with the Android 12L common-kernel or vendor requirements.
7. A direct README fetch for the kernel branch returned 404, but the branch itself and the kernel Makefile/defconfig were accessible. This is not evidence that the branch is empty.

## Current decision

**Status: source leads found; Android 12L compatibility not proven.**

Do not treat these repositories as a ready-to-flash ROM. No images have been built or tested, and no device partitions should be changed on the basis of this audit.

## Remaining source checks

- Inspect the complete device-tree manifest, compatibility matrix, init scripts, sepolicy, and proprietary file list.
- Check the kernel's exact source revision, toolchain expectations, defconfig, and build integration.
- Check whether the vendor tree contains the required proprietary files and whether its interfaces match the target Android release.
- Verify the Android 12L / LineageOS 19.1 manifest and all common dependencies.
- Perform static compatibility review and a reproducible build/test process before considering any device-side testing.

## Evidence links

- Device tree BoardConfig: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- Device tree product file: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/bloom_OP4C7D.mk
- Device tree device.mk: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/device.mk
- Kernel Makefile: https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/blob/bloom-2.0/Makefile
- Kernel defconfig: https://github.com/BloomOSLabs/android_kernel_oppo_OP4C7D/blob/bloom-2.0/arch/arm64/configs/oppo6765_19581_defconfig
- Vendor tree: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/tree/bloom-2.0
