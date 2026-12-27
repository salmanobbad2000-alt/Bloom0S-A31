# BloomOS Android 12L — OPPO A31 Device Audit

## Project status

This document records the device facts currently confirmed from the supplied Termux report and separates them from items that still require source verification. It is an audit record, not evidence that Android 12L is buildable or ready to install.

## Device identity

| Property | Observed value |
|---|---|
| Manufacturer | OPPO |
| Model | CPH2015 |
| Device codename | OP4C7D |
| SoC / hardware | MediaTek MT6765 |
| Board property | oppo6765_19581 |
| Android release reported by device | 9 |
| SDK level | 28 |
| Security patch level | 2022-01-05 |
| CPU ABI | arm64-v8a |
| Additional supported ABI | armeabi-v7a / 32-bit compatibility reported |

## Important distinction

The target is **OPPO A31 (CPH2015 / OP4C7D)**. It is not the Samsung Galaxy A31.

## Source and compatibility status

- The values above were read from the device properties shown in the supplied Termux screenshots.
- A kernel version of **4.9.117** was mentioned in an earlier project audit, but the exact source file and revision still need to be checked.
- Device Tree, kernel source, vendor blobs, manifests, and build configuration have not yet been collected and verified together.
- Earlier review notes flagged possible device-tree / DCT import and platform-name mismatches. These must be checked against the actual source files before any build attempt.
- The repository previously contained only this project's README. This audit file is the first structured device record.

## Not yet verified

- Exact kernel source repository, branch, and commit
- Complete device tree and required dependencies
- Matching vendor blobs and proprietary interfaces
- Android 12L compatibility of kernel, device tree, and vendor components
- A reproducible build environment and successful build
- Safe test and recovery plan

## Current conclusion

The device identity and its reported Android 9 baseline are documented. **Android 12L is not yet confirmed to build or run on this device.** No installation or partition changes should be attempted based on this audit alone.

## Next development task

Collect and verify the exact device-tree, kernel, vendor, and manifest sources for CPH2015 / OP4C7D, then document their repository URLs, branches, and commits before preparing a build.
