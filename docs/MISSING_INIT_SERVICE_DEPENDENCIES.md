# BloomOS-A31 — Missing Init-Service Dependency Review

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765
Reviewed source branches: device bloom-2.0; vendor bloom-1.0

## Scope

This review checks the exact init service declarations and whether the matching vendor repository's generated makefile declares the corresponding executable payloads. It does not establish whether the stock handset's vendor partition contains the binaries.

## Confirmed init references

| Service | Init file | Executable path | Init activation evidence |
|---|---|---|---|
| permission_check | rootdir/etc/init.modem.rc | /vendor/bin/permission_check | class main; not marked disabled. It is eligible for normal class-main startup. |
| terservice | rootdir/etc/init.modem.rc | /vendor/bin/terservice | class core; oneshot; not marked disabled. |
| spm_script | rootdir/etc/init.project.rc | /vendor/bin/spm_loader | class core; oneshot; not marked disabled. |
| remosaic_daemon | rootdir/etc/init.project.rc | /vendor/bin/remosaic_daemon | disabled; explicitly started on sys.boot_completed=1. |

The init.mt6765.rc imports init.project.rc and imports init.modem.rc last from /vendor/etc/init/hw/. device.mk includes both init files in PRODUCT_PACKAGES. This confirms the declarations are part of the intended init configuration, rather than isolated unused text files.

## Vendor packaging cross-check

The vendor repository's OP4C7D-vendor.mk contains a generated "Copy missing binaries" section, but does not declare any of the four exact executable source paths or destination paths. The previously completed recursive vendor-tree audit also found no matching executable files anywhere in the inspected vendor repository. Related remosaic shared libraries do not replace the missing remosaic_daemon executable.

## Assessment

- All four service declarations are confirmed in the selected device-tree branch.
- All four corresponding executable payloads are absent from the inspected BloomOS vendor source repository and generated copy makefile.
- permission_check, terservice and spm_loader are configured as class-started services; remosaic_daemon has an explicit boot-completed start trigger.
- This is a confirmed source-repository packaging gap, not proof that the original CPH2015 stock vendor image lacks the files.
- No service should be deleted, disabled, stubbed, or populated with a binary from another model based on this evidence alone.

## Required evidence to close the gap

Obtain an authenticated or otherwise verifiable stock firmware package for the exact CPH2015 / OP4C7D SKU and record its build fingerprint and file inventory. Confirm whether each executable exists in that package and whether the vendor partition layout matches the intended device. If present, inspect ELF architecture, interpreter, shared-library dependencies, symbols and SELinux labels using the Android 12L build environment. If absent, determine from SKU-specific init triggers and vendor documentation whether the service is obsolete or conditionally supplied before making any source change.

## Result

Dependency audit: SOURCE REVIEW COMPLETE; PAYLOAD PRESENCE UNRESOLVED.
Build readiness: NOT PASSED.
Device status: untouched; no flashing or partition changes.

## Sources inspected

- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/rootdir/etc/init.modem.rc
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/rootdir/etc/init.project.rc
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/rootdir/etc/init.mt6765.rc
- https://github.com/BloomOSLabs/android_device_oppo_OP4C7D/blob/bloom-2.0/device.mk
- https://github.com/BloomOSLabs/proprietary_vendor_oppo_OP4C7D/blob/bloom-1.0/OP4C7D-vendor.mk
