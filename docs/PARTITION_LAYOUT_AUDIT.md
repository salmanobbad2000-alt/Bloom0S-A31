# OP4C7D Partition Layout Audit

Date: 2026-12-27

## Scope and limitation

This is a static source review of the OP4C7D device tree and vendor fstab. It does not validate a built image, inspect the target phone, or authorize any partition modification. No build, erase, write, or device-side test was performed.

## 1. Device-tree image-size declarations

The current `BoardConfig.mk` declares:

| Image/setting | Configured value | Approximate size |
|---|---:|---:|
| boot | 33,554,432 bytes | 32 MiB |
| dtbo | 16,777,216 bytes | 16 MiB |
| recovery | 33,554,432 bytes | 32 MiB |
| system | 6,442,450,944 bytes | 6 GiB |
| vendor | 1,174,405,120 bytes | 1.094 GiB |
| cache | 452,984,832 bytes | 432 MiB |
| userdata | 22,105,013,760 bytes | 20.58 GiB |

The same file enables system-root-image mode, declares vendor image support, and sets `BOARD_USES_METADATA_PARTITION := true`.

These are build-time image limits, not proof of the actual CPH2015 eMMC partition boundaries. No authoritative CPH2015 partition table/scatter or stock image metadata is present in the inspected device/vendor repository trees. In particular, the repository does not establish the actual sizes for system, vendor, odm, boot, recovery, dtbo, vbmeta, metadata, or userdata.

## 2. Fstab observations

The device recovery fstab `rootdir/etc/fstab.mt6765` references system, vendor, odm, cache, userdata and multiple vendor/device data partitions. It also lists boot, recovery, dtbo and vbmeta block names. The vendor-generated fstab `proprietary/vendor/etc/fstab.mt6765` contains the corresponding stock-style entries for system/vendor/odm/cache/userdata and the device-specific partitions.

Important items requiring reconciliation:

1. **Metadata partition configuration:** BoardConfig enables `BOARD_USES_METADATA_PARTITION := true`, but neither inspected fstab contains a `by-name/metadata` mount entry. A public CPH2015 device report also lists a metadata partition, but the precise firmware layout and the expected Android 12L metadata-encryption setup must be confirmed from authoritative stock metadata and the target branch's fstab requirements.
2. **Userdata encryption options differ:** the recovery fstab uses `encryptable=footer`; the vendor fstab uses `fileencryption=aes-256-xts`. This may reflect separate recovery/runtime roles, but it is not yet proven consistent with the selected Android 12L encryption configuration. Do not change either entry based on this text-only observation.
3. **Partition-size evidence is incomplete:** BoardConfig defines image sizes for several partitions but does not provide a complete, verifiable partition map. The ODM image size and exact boundaries are not established by these files.
4. **Legacy layout assumptions:** the fstab references named partitions such as system, vendor, odm, cache, boot, recovery, dtbo and vbmeta. No dynamic-partition/super configuration is declared in the inspected BoardConfig. This is an observation, not a conclusion that the device must or must not use dynamic partitions; stock layout evidence is still needed.

## 3. CPH2015 identity and storage evidence

The source tree identifies the board as `oppo6765_19581` and the product as `OP4C7D`. Public community reports identify CPH2015 devices with this board/platform and report eMMC user-area capacity around 58.24 GiB. Those reports are secondary evidence only and do not provide a verified partition-boundary table suitable for image sizing.

Therefore, the configured 20.58 GiB userdata size cannot be certified as matching the CPH2015 stock layout from the repository evidence currently available.

## 4. Status

**Result: not validated.**

Confirmed:
- Build-time partition/image sizes are declared in BoardConfig.
- Recovery and vendor fstab files exist and describe a legacy named-partition layout.
- Metadata partition support is enabled in BoardConfig.
- The inspected fstab files do not show a metadata mount entry.
- The recovery and vendor userdata encryption options differ.

Not confirmed:
- Exact CPH2015 stock partition sizes and offsets.
- Correct system/vendor/odm image-size limits.
- Whether metadata must be mounted and how Android 12L should configure it for this device.
- Whether recovery and runtime encryption declarations are compatible.
- Final image sizing and fstab correctness after Android 12L build integration.

No partition layout values or fstab entries were modified. No image was built and no device was touched.

## Source files inspected

- Device BoardConfig: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/BoardConfig.mk
- Device recovery fstab: https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/rootdir/etc/fstab.mt6765
- Vendor fstab: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/proprietary/vendor/etc/fstab.mt6765
- Vendor BoardConfig: https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/BoardConfigVendor.mk

- Secondary CPH2015 eMMC capacity/partition report (community forum; not an authoritative partition map): https://www.martview-forum.com/threads/oppo-a31-cph-2015-successfully-flashed-by-hydra-tool.39634/
