# BloomOS-A31 — Consolidated Readiness Gate Report

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MediaTek MT6765
Android baseline: LineageOS 19.1 / Android 12L

## Executive result

This repository is an audit and source-preparation repository, not a complete Android source checkout. The static review is organized, but the project is **not ready for a ROM build or device installation**. No kernel build, full Android build, VINTF tool run, SELinux policy compilation, boot test, or device modification has been performed.

## Stage 1 — Static compatibility checks

| Area | Result | Evidence / remaining gate |
|---|---|---|
| Kernel source and toolchain wiring | PARTIAL | Linux 4.9.117 and MT6765 defconfig are present. Clang selection is wired in the build task, but the actual compiler/binutils and kernel compilation are untested. |
| Encryption / fscrypt | PARTIAL | ext4 encryption, dm-crypt, dm-verity and FEC are present in the inspected defconfig. Recovery and vendor userdata declarations differ; metadata encryption, key management, vold integration and recovery access are unverified. |
| Boot / AVB | BLOCKED | Header/partition values are source declarations only. Test AVB keys and a recovery VINTF-check bypass remain. Actual boot-chain acceptance and image fit are untested. |
| VINTF / HAL | PARTIAL | Android 12L FCM 3 source was cross-checked. DRM 1.1 declaration consistency, final assembled VINTF, active ODM manifest behavior and exact CPH2015 SKU remain unresolved. |
| SELinux / init | BLOCKED | Permissive settings and neverallow bypass remain. Device policy is incomplete in isolation; init service payloads and merged policy require exact vendor-image and Android 12L build validation. |
| Dependencies / vendor payload | PARTIAL | Static path inventory found generated vendor makefile references in the vendor tree, but this does not validate ELF ABI/DT_NEEDED, linker namespaces, firmware provenance or runtime HAL behavior. Four init-referenced executables (permission_check, remosaic_daemon, terservice, spm_loader) are absent from the inspected vendor repository and makefile; exact matching CPH2015 firmware evidence is needed before changing service declarations or importing binaries. |
| Device/product identity | PARTIAL | CPH2015 / OP4C7D is the target. OTA assertion alias CPH2081 is unverified and must not be assumed compatible. |

### Stage 1 decision

The **static source review pass is substantially complete**, but technical compatibility is **not passed**. The blockers above must be resolved using the exact LineageOS 19.1 source checkout, verified CPH2015 stock-vendor evidence, and host-side build tools. Do not flash, repartition, or modify the phone.

## Stage 2 — Project file preparation

### Present and pinned

- manifests/op4c7d.xml pins the device, kernel, vendor, BloomOS common, and Crowdin projects.
- docs/BUILD_BASELINE.md records the LineageOS 19.1 / Android 12L baseline and source pins.
- docs/SOURCE_SYNC_READINESS.md records the source-sync boundary.
- Compatibility, dependency, encryption/boot, SELinux/init, VINTF, kernel toolchain, build integration, partition, and host-feasibility audit documents are present.

### Not yet prepared or validated

- A complete Android platform source checkout and successful repo sync.
- Product parsing and lunch-target validation in the actual LineageOS 19.1 tree.
- Final assembled VINTF and target-files package checks.
- Compiled enforcing SELinux policy and neverallow validation.
- Verified product/partition sizes against authoritative CPH2015 partition metadata.
- ELF ABI and shared-library dependency reports for proprietary binaries.
- A successful kernel build and full ROM build.

### Build-host gate

A full Android 12L build requires a suitable persistent Linux x86_64 host. The documented AOSP planning baseline is approximately 400 GB free storage and 64 GB RAM. A standard GitHub-hosted runner is insufficient. No paid build service has been selected or started.

## Stage 3 — Readiness report

This file is the consolidated static readiness report. Current overall status: **NOT BUILD-READY**.

Recommended order of remaining work:
1. Obtain verified CPH2015 stock-vendor package/file inventory to resolve the four missing init executables and confirm firmware provenance.
2. Reconcile encryption, metadata, recovery and AVB configuration against the exact Android 12L build environment.
3. Resolve SELinux policy and init dependencies without permissive mode or neverallow bypasses.
4. Run Android 12L VINTF assembly/checks and ELF dependency validation.
5. Validate product parsing, partition sizes and kernel-only compilation on the supported Linux host.
6. Only after all source/build gates pass, produce and independently verify build artifacts. Device testing is a separate later gate.

## Scope note

All findings above are static source/documentation findings unless explicitly stated otherwise. A file existing in a repository is not proof that it parses, builds, loads, boots, or works on the handset.
