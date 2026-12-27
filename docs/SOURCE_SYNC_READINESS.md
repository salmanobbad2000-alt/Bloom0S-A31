# BloomOS-A31 — Source Sync Readiness

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765
Android base: LineageOS 19.1 / Android 12.1 (12L)

## What this repository contains

This repository is an audit and device-overlay repository. It is **not** a complete Android source checkout and does not contain a ROM build environment or a built image.

- `manifests/op4c7d.xml` is a supplemental local manifest for the device-specific projects.
- The Android platform baseline is separately defined by the pinned LineageOS manifest commit `cbe1696822ac0165e00c64b89af3dc3190204893`.
- That upstream manifest declares the `lineage-19.1` branch and AOSP tag `android-12.1.0_r22`.

## Verified device-specific pins

| Path | Project | Revision |
|---|---|---|
| `device/oppo/OP4C7D` | `BloomOSLabs/android_device_oppo_OP4C7D` | `93abe47f27f9848749bb106b4958663261727f0c` |
| `kernel/oppo/OP4C7D` | `BloomOSLabs/android_kernel_oppo_OP4C7D` | `2d30f0caba3d9ad658698c70a4f18134bcac5073` |
| `vendor/oppo/OP4C7D` | `BloomOSLabs/proprietary_vendor_oppo_OP4C7D` | `3b7aba099aad5058ce3400d5622cb10fb4a164fb` |
| `vendor/bloom` | `BloomOSLabs/vendor_bloom` | `9d3b1a24875e1f72ad6c1a73e0b1855a25a106c4` |
| `vendor/crowdin` | `LineageOS/android_vendor_crowdin` | `c7f86d6917aae291203fd5989d0cb7016c8511ab` |

The OPPO vendor revision was checked against the upstream GitHub commit API. The previous stale revision string in `BUILD_BASELINE.md` was invalid and has been corrected to match the local manifest.

## Readiness assessment

- Supplemental manifest syntax and repository pins: reviewed at text/source level.
- Platform manifest baseline: pinned and inspected.
- Actual `repo sync`: NOT RUN.
- Local manifest integration in a source checkout: NOT RUN.
- Android product parsing / lunch configuration: NOT RUN.
- Kernel-only compilation: NOT RUN.
- Full ROM build: NOT RUN.

## Required build environment

The next gate requires a supported Linux x86_64 build host with adequate free disk space, RAM, and a working network connection, plus the Android `repo` tool and standard build dependencies. GitHub's web interface and this audit repository are not Android build hosts; GitHub Actions is not configured here as a ROM build environment.

## Safety and release gates

Do not flash, repartition, unlock, or otherwise modify the OPPO A31 as part of this source-preparation stage. Before any device testing, the port must pass source integration, kernel build, SELinux policy review, VINTF validation, image checks, and appropriate independent testing. The current source contains permissive SELinux / neverallow bypass settings that are not release-ready.

## Current result

The source references are organized and the vendor pin inconsistency is fixed. This is preparation only: no Android source tree has been synced and no ROM artifact exists.
