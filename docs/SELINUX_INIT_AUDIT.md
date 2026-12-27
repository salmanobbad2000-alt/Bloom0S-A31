# OP4C7D SELinux and init Audit

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765
Source: BloomOSLabs/android_device_oppo_OP4C7D
Inspected ref: 93abe47f27f9848749bb106b4958663261727f0c
Android 12L baseline under evaluation: LineageOS 19.1

## Scope and method

Static source review of BoardConfig.mk, the device sepolicy directory, default.prop, rootdir/Android.mk, and selected init rc files (including init.mt6765.rc, init.oppo.debug.rc, init.oppo.fingerprints.rc, init.oppo.seccommon.rc, factory_init.rc, init.modem.rc, and fstab.mt6765). No Android build, init parser, sepolicy compilation, device boot, or runtime test was run.

## Findings

### 1. SELinux policy is not ready for Android 12L — BLOCKER

- BoardConfig.mk adds device/oppo/OP4C7D/sepolicy to BOARD_SEPOLICY_DIRS and sets SELINUX_IGNORE_NEVERALLOWS := true.
- The inspected sepolicy directory contains only file_contexts, with one mapping: /custom to system_file. No device .te policy, property contexts, service contexts, hwservice contexts, or other policy source files are present in this directory at the inspected commit.
- Multiple init service declarations explicitly request domains such as rutilsdaemon, nativedump, junklog, and perf_record. The device policy directory does not define these domains. Some definitions might exist in vendor policy; that must be checked in the complete Android 12L/vendor policy merge before concluding they are unresolved at final build time.
- BoardConfig.mk and the kernel command line both set SELinux permissive. The kernel defconfig was previously found to embed androidboot.selinux=permissive as well.
- Therefore this source configuration cannot be accepted as a secure enforcing-mode release policy. Neverallow bypass must not be retained as a release solution.

### 2. Debug and privileged init services — HIGH RISK

- init.oppo.debug.rc declares numerous root-run diagnostic/logging services, including layerdump, cont_systrace, junk-log helpers, performance capture, dmesg/sysinfo collection, screen recording, and other vendor debugging helpers.
- Several services use hard-coded SELinux labels (for example nativedump, rutilsdaemon, junklog, and perf_record). These require matching, narrowly scoped policy definitions and binary/path labels; permissive mode is not a substitute.
- init.oppo.seccommon.rc creates directories with mode 0777 and runs key_transfer as root with a custom SELinux label.
- init.oppo.fingerprints.rc and init.mt6765.rc assign broad permissions to selected device nodes; examples in the reviewed files include chmod 0666 on fingerprint-related nodes and various hardware/debug nodes. Each access must be justified against the actual service domain and least-privilege requirements.
- init.mt6765.rc also mounts debugfs and adjusts many vendor-specific sysfs/procfs/device-node permissions. These paths and permissions must be validated against Android 12L and the actual kernel/vendor interfaces.

### 3. Init integration and Android 12L parser compatibility — NOT VERIFIED

- rootdir/Android.mk installs a large set of legacy vendor init files into vendor and root locations, including init.mt6765.rc, factory_init.rc, meta_init.rc, init.modem.rc, init.oppo.debug.rc, and fingerprint/face scripts.
- init.mt6765.rc imports a number of vendor init fragments and assumes legacy paths such as /vendor/etc/init/hw and /FWUpgradeInit.rc. The final image must prove that every imported file exists at the installed destination.
- Some files contain vendor preprocessor directives such as #ifdef VENDOR_EDIT. The exact preprocessing stage and resulting installed rc text must be confirmed; Android init must not receive unprocessed conditional directives.
- The reviewed scripts include legacy paths, kernel nodes, cgroup/stune interfaces, and MediaTek-specific services. Their existence and semantics cannot be established from text alone.
- init parser validation and import-graph validation against the exact LineageOS 19.1 build output have not been run.

### 4. Device file contexts are incomplete as a standalone policy set — BLOCKER FOR POLICY SIGN-OFF

- sepolicy/file_contexts only labels /custom in this device directory.
- The device tree has many vendor-specific device nodes, mount points, scripts, and service executables. Their final labels may be supplied by platform/vendor policy or vendor image file_contexts, but the combined policy must be inspected and checked.
- No claim is made that the final merged policy has no labels; only that the device-specific policy source here is extremely minimal and cannot be signed off in isolation.

## Required remediation gates

1. Inspect the exact LineageOS 19.1 system/sepolicy and vendor policy merge, including the proprietary vendor policy sources, and resolve all domain/context references.
2. Create or port narrowly scoped device policy only where justified by actual hardware services and denials. Do not invent broad allow rules.
3. Remove permissive boot arguments and SELINUX_IGNORE_NEVERALLOWS only after policy compiles and required neverallow checks pass.
4. Review every root/disabled/debug init service; disable/remove nonessential production diagnostics and constrain remaining services.
5. Replace broad world-writable permissions with least-privilege ownership/modes where functionality permits; confirm exact node ownership and labels.
6. Validate all imports, preprocessor output, service executables, and rc syntax using the Android 12L build/parser tooling.
7. Run policy compilation, neverallow checks, init validation, and VINTF checks on the built target-files package before any device test.

## Additional exact-path verification (2026-12-27)

The exact source paths were rechecked at the pinned device-tree revision. This resolves the earlier path ambiguity: the init files are under `rootdir/etc/`, and `rootdir/Android.mk` installs them into root or vendor init locations.

Confirmed:
- `rootdir/Android.mk` installs `init.oppo.debug.rc`, `init.oppo.face.rc`, `init.oppo.fingerprints.rc`, and `init.oppo.seccommon.rc` into `$(TARGET_ROOT_OUT)`; `init.mt6765.rc` is installed both as a vendor init fragment and at root.
- `init.mt6765.rc` imports several vendor fragments, including connectivity, USB, project, AEE, modem and sensor fragments, plus root-level face/debug/seccommon rc files. The import graph still needs checking against the final built image; source presence alone does not prove all imported vendor fragments exist in the vendor payload.
- `init.mt6765.rc` contains many broad `chmod 0666` operations on device, procfs and sysfs nodes, and creates `/data/vendor/meta` and its subdirectory with mode 0777. These are concrete least-privilege review items, not proof that each permission is exploitable.
- `init.oppo.debug.rc` contains multiple root-run diagnostics and hard-coded domains including `nativedump`, `rutilsdaemon`, `junklog`, and `perf_record`. Several sections are wrapped in vendor conditional directives. The preprocessed output must be checked; do not assume raw source directives are accepted by Android init.
- Fingerprint and face init scripts also run helper services as root with `rutilsdaemon` labels and grant broad access to hardware nodes. These require corresponding policy definitions and narrow labels in the final merged policy.
- The vendor repository's `proprietary/vendor/etc` listing did not expose a `selinux` directory at that level. This is not proof that vendor policy is absent elsewhere; exact vendor policy packaging and extracted image policy still need inspection.

No source files were modified. No init parser, preprocessor, policy compiler, neverallow, or runtime test was executed.

## Init import dependency resolution (2026-12-27)

The complete recursive source trees were queried at branch `bloom-2.0` (device tree: 76 entries; vendor tree: 2,110 entries; neither API tree response was truncated). The device `rootdir/Android.mk` was checked against the imports in `rootdir/etc/init.mt6765.rc`.

Confirmed packaged-by-device imports:
- `/vendor/etc/init/hw/init.connectivity.rc`
- `/vendor/etc/init/hw/init.mt6765.usb.rc`
- `/vendor/etc/init/hw/init.project.rc`
- `/vendor/etc/init/hw/init.aee.rc` and `/system/etc/init/hw/init.aee.rc`
- `/vendor/etc/init/hw/init.sensor_1_0.rc`
- `/vendor/etc/init/hw/init.modem.rc`
The Android makefile contains prebuilt install rules for these source files, including separate vendor/system AEE destinations. It also installs `init.oppo.debug.rc`, `init.oppo.face.rc`, and `init.oppo.seccommon.rc` at the root paths imported by init.

Unresolved imports at the checked source revisions:
- `/FWUpgradeInit.rc`: no matching file in the complete device or vendor source trees, and no install rule in `rootdir/Android.mk`.
- `/vendor/etc/init/hw/init.volte.rc`: no matching file in either complete source tree and no install rule in `rootdir/Android.mk`.
- `/vendor/etc/init/hw/init.mal.rc`: no matching file in either complete source tree and no install rule in `rootdir/Android.mk`.

These are concrete unresolved import references in the checked source set. They may be supplied by a separately sourced proprietary image or another product package, but no such source/package is established by the repository evidence. The final product make graph and built images must confirm whether they are genuinely absent before any removal or replacement is considered.

The device tree's `init.project.rc` imports `init.mt6765.usb.rc` by basename; the makefile installs that file in `/vendor/etc/init/hw`, which is the expected vendor init search location, but parser/import resolution still needs a build-time check.

No source init files were edited. This remains static source analysis; no Android init parser or image packaging was run.

## Init service executable cross-check (2026-12-27)

A static inventory of the device tree's principal init scripts found service declarations referencing both Android platform executables and device/vendor-specific executables. Platform paths such as `/system/bin/sh`, `/system/bin/mv`, `/system/bin/sdcard`, and `/system/bin/dumpstate` are supplied by the Android platform and were not treated as missing vendor payloads.

The vendor tree was checked using its complete recursive Git tree (2,110 entries) and the generated `OP4C7D-vendor.mk` copy list. Positive matches include:
- `/vendor/bin/mnld`
- `/vendor/bin/meta_tst`
- `/vendor/bin/self-init`
- `/vendor/bin/hw/wpa_supplicant`

Unresolved vendor executable references in the inspected init scripts include:
- `/vendor/bin/launchpppoe`
- `/vendor/bin/mbimd`
- `/vendor/bin/md_minilog_util`
- `/vendor/bin/viarild`
- `/vendor/bin/permission_check`
- `/vendor/bin/terservice`
- `/vendor/bin/spm_loader`
- `/vendor/bin/remosaic_daemon`

These names were not found in the complete vendor tree or the generated vendor copy list. This establishes a source-packaging gap in the repositories inspected, not proof that each service is required at runtime: some may be obsolete, SKU-specific, supplied by an external firmware package, or unreachable under current property conditions. Do not remove or replace services solely from this static result. The next verification must trace each service's start triggers and product package sources, then validate the final image/service graph.

Additional review item: several init service entries use helper scripts such as `/system/bin/autochmod.sh` and `/vendor/bin/sh`; these are interpreter/helper dependencies and must be checked separately from the service payload names. No init parser, image build, or runtime test was performed.

## Service start-condition and legacy-path review (2026-12-27)

The service declarations and visible start actions were inspected in `init.mt6765.rc`, `init.modem.rc`, and `init.project.rc`. This is a source-level trigger review only; init import order, preprocessor output, class activation, and runtime behavior remain untested.

Findings for the eight unresolved vendor executable references:

- `launchpppoe` (`pppoe_wlan0`, init.mt6765.rc): explicitly `disabled` and `oneshot`; no `start pppoe_wlan0` action was found in the inspected device init sources. It appears dormant in the checked source set.
- `mbimd` (`mbimd`, init.mt6765.rc): explicitly `disabled` and `oneshot`; no explicit start action found in the inspected device init sources. Appears dormant in the checked source set.
- `md_minilog_util` (init.modem.rc): explicitly `disabled` and `oneshot`; no explicit start action found in the inspected device init sources. Appears dormant in the checked source set.
- `viarild` (init.modem.rc): explicitly `disabled` and `oneshot`; no explicit start action found in the inspected device init sources. It is a legacy VIA/C2K RIL path with a VIA-specific shared library and sockets, suggesting a carrier/modem variant dependency; do not assume it applies to the target SKU.
- `permission_check` (init.modem.rc): **not dormant**. It is explicitly started on both `vold.decrypt=trigger_restart_min_framework` and `vold.decrypt=trigger_restart_framework` in init.mt6765.rc. Its missing executable is therefore a high-priority unresolved dependency.
- `terservice` (init.modem.rc): assigned to `class core`, user `radio`, `oneshot`. No explicit `start terservice` action was found; class activation may start it automatically, so treat it as potentially active until the effective init class behavior and SKU need are confirmed.
- `spm_loader` (`spm_script`, init.project.rc): assigned to `class core`, user `system`, `oneshot`. No explicit start action; class activation may start it automatically. Treat as potentially active.
- `remosaic_daemon` (init.project.rc): explicitly `disabled`; it is explicitly started when `sys.boot_completed=1`. Its absent vendor binary is an active conditional dependency, not an unused declaration.

Priority from source evidence:
1. Resolve `permission_check` and `remosaic_daemon` first (explicit start actions).
2. Verify `terservice` and `spm_loader` against the actual CPH2015 SKU and class-start behavior.
3. Confirm whether the disabled `launchpppoe`, `mbimd`, `md_minilog_util`, and VIA-specific `viarild` paths are intentionally excluded or supplied externally.

No service was deleted or edited. A missing binary cannot be declared safely removable based only on an absent explicit `start` line: product packages, vendor init imports, property-triggered actions outside these inspected files, and the final assembled image can change reachability.

## Android 12L service compatibility and active-dependency triage (2026-12-27)

Cross-checked the unresolved executable paths against the complete device/vendor source trees and the generated vendor copy manifest. No replacement executable or package entry was found for `permission_check`, `remosaic_daemon`, `terservice`, or `spm_loader`.

Priority findings:
- **`permission_check` — confirmed explicit boot-flow dependency.** The init script starts it on both `vold.decrypt=trigger_restart_min_framework` and `vold.decrypt=trigger_restart_framework`. Its executable is absent from both checked repositories and the generated vendor copy list. This is a high-priority unresolved dependency.
- **`remosaic_daemon` — confirmed conditional dependency.** It is started after `sys.boot_completed=1`. The daemon executable is absent, although the vendor tree and copy manifest do contain `libremosaic_wrapper.so` and `libremosaiclib.so` for 32-bit and 64-bit. Libraries do not substitute for the missing daemon executable; this looks like an incomplete remosaic payload or a stale init service reference.
- **`terservice` — potentially active by class.** Its service is assigned to `class core`, has no `disabled` option, and no matching executable was found. Android init starts core-class services during boot, so treat this as an active missing dependency until proven otherwise.
- **`spm_loader` (`spm_script`) — potentially active by class.** It is also assigned to `class core`, has no `disabled` option, and its executable is absent. Treat as an active missing dependency.
- **`launchpppoe` and `mbimd` — explicitly disabled, no explicit start action found in the inspected init files.**
- **`md_minilog_util` and `viarild` — explicitly disabled and no explicit start action found.** `viarild` is tied to a VIA/C2K RIL library and SDIO device path, so it appears variant-specific; the CPH2015 SKU mapping is not established.

Android 12L compatibility status:
- The init directives used here (`service`, `disabled`, `oneshot`, `class core`, property-triggered `start`) are longstanding Android init constructs and are not, by themselves, evidence of an Android 12L parser incompatibility.
- That does **not** validate the actual service binaries, their linked shared libraries, SELinux domains, property triggers, init import resolution, or hardware interfaces under Android 12L.
- No Android 12L init parser, preprocessor, linker/ELF dependency check, image build, or runtime test was run. The effective preprocessed init files and target SKU-specific vendor package set remain unverified.

Conclusion: the source is **not yet dependency-clean for a build-readiness claim**. Resolve or formally exclude the four potentially active services first, especially `permission_check` and `remosaic_daemon`. Do not delete service declarations merely to silence missing-file findings. Any exclusion must be justified by the actual CPH2015 stock firmware/package set and the final product configuration.

## Result

- SELinux enforcing/release readiness: FAIL.
- Device policy completeness from this repository alone: FAIL / insufficient.
- Debug/root init surface: HIGH RISK; requires reduction and policy validation.
- Init import and parser compatibility on Android 12L: NOT VERIFIED.
- Runtime behavior: NOT TESTED.
- ROM build: NOT RUN.
- Device flashed or modified: NO.

## Next gate

The next step is not to flip SELinux to enforcing blindly. First inspect the exact Android 12L combined policy and vendor policy inputs, map every referenced domain and label, then prepare a minimal policy port and validate it with the target build tools. Preserve the current source baseline until these checks are complete.

## External OP4C7D / CPH2015 source cross-check (2026-12-27)

Compared the four potentially active service references against two public device-tree copies:
- `PawiX25/aosp_device_oppo_OP4C7D`, inspected commit `1e009cc6c1ec1674a0e380d8a96cdbb4f99f3308`.
- `Aripin02/Dummy-dt-cph2015`, inspected commit `fbeee00e65200f30d81c2470e6465855bcc97f4b`.

Both copies contain the same service declarations in `rootdir/etc/init.modem.rc` and `rootdir/etc/init.project.rc`:
- `permission_check` -> `/vendor/bin/permission_check`
- `terservice` -> `/vendor/bin/terservice`
- `spm_script` -> `/vendor/bin/spm_loader`
- `remosaic_daemon` -> `/vendor/bin/remosaic_daemon`

The OP4C7D copy also contains the same `init.mt6765.rc` import references (`FWUpgradeInit.rc`, `init.volte.rc`, and `init.mal.rc`) seen in the BloomOS source. This independently corroborates that these references are inherited from the shared OP4C7D device-tree lineage, rather than being accidental transcription errors introduced in the BloomOS report.

Important limitation: these are device-tree source copies, not verified CPH2015 stock firmware payloads. Their service declarations do not prove that the corresponding executable files are present in the target phone's vendor image, nor that all four services are required for the CPH2015 SKU. A GitHub search for public CPH2015/OP4C7D vendor payload evidence did not locate a reliable stock-vendor extraction containing these four binaries. Results for remosaic on other OPPO models and spm_loader on unrelated MT6765 devices are not sufficient to establish compatibility for this model and were not used as proof.

Updated assessment:
- The four service declarations are confirmed as inherited OP4C7D/CPH2015 device-tree references.
- Their executable payloads remain unresolved in the BloomOS vendor source and copy manifest.
- `permission_check` and `remosaic_daemon` remain the highest-priority dependencies because the inspected init sources contain explicit start triggers.
- `terservice` and `spm_loader` remain potentially active through `class core`.
- Do not remove, replace, or import binaries from another OPPO model based only on matching filenames. The next valid evidence is a verified CPH2015 stock vendor image/package list or an exact matching vendor extraction, followed by ELF/linker and policy checks.

No device-tree service was edited. No binaries were copied from unrelated models. No ROM build or device test was performed.

## Vendor package-source audit for unresolved init services (2026-12-27)

Inspected the complete recursive tree of `BloomOSLabs/proprietary_vendor_oppo_OP4C7D` at branch `bloom-1.0` (2,124 entries), plus its root `OP4C7D-vendor.mk` (274,790 bytes) and package/build metadata.

Results:
- No tree path exists for `permission_check`, `remosaic_daemon`, `terservice`, or `spm_loader`.
- No matching target name appears in `OP4C7D-vendor.mk`; therefore this vendor repository does not declare any of the four executables as copied vendor payloads.
- No separately named package/module in the inspected vendor repository tree was found that obviously supplies one of these executable paths.
- The repository does contain remosaic-related shared libraries (32-bit and 64-bit), but no daemon executable. Those libraries alone do not satisfy the init service path.
- The vendor tree does contain many other vendor executables and HIDL services, so the absence is specific to these four named files, not a generally empty vendor/bin directory.

Cross-check against public CPH2015 firmware references:
- Public firmware indexes list Android 9 CPH2015 packages, including builds identified as `CPH2015_MT6765_EX_11_A.81` and other CPH2015 releases. These pages establish that model-specific stock firmware packages are publicly indexed, but they do not expose a verified file manifest for the four service binaries.
- A separate device-identification record reports CPH2015 / OP4C7D, MT6765 and Android 9 build metadata. This supports the target identity only; it does not establish the contents of any firmware package.

Conclusion:
- **Confirmed repository packaging gap:** all four service executables are absent from the inspected BloomOS vendor source tree and vendor makefile.
- **Not yet established:** whether a matching CPH2015 stock vendor image contains them, whether they are supplied by a separate product package not represented in this repository, or whether a subset is obsolete/SKU-conditional.
- Do not copy binaries from another model or change service declarations based on filename similarity. Resolve only from a verified CPH2015-matched vendor file inventory, then check ELF ABI/dependencies, init trigger reachability, and SELinux labels.

No firmware was downloaded or unpacked, no binary was copied, and no source init file was modified. No build or runtime test was performed.

