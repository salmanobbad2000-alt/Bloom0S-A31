# Android.bp / Android.mk Module Definition Audit

Date: 2026-12-27

## Scope

Reviewed device branch `bloom-2.0`:
- `Android.bp`
- `Android.mk`
- `bloom_OP4C7D.mk`
- `device.mk`
- `rootdir/Android.mk`
- `recovery/Android.mk`

Reviewed vendor branch `bloom-1.0`:
- `Android.mk`
- `OP4C7D-vendor.mk`
- Android.mk files for ImsService, WfoService, MtkCarrierConfig, and Stk1.

This is a repository-source audit. It does not run Make, Soong, lunch, or module resolution in a complete Android 12L checkout.

## Confirmed module definitions

1. Device `Android.bp` contains only an empty `soong_namespace {}`; it defines no build modules.
2. Device `Android.mk` includes subdirectory makefiles only when `TARGET_DEVICE=OP4C7D`.
3. `rootdir/Android.mk` defines 29 device rootdir modules, including fstab, init rc, ueventd rc, and `init.oppo.kneuron.sh`. `recovery/Android.mk` defines the two recovery init rc modules. Together they define 31 modules.
4. Vendor `Android.mk` includes makefiles under its directory. The four explicitly requested vendor apps each have a matching Android.mk module definition:
   - `ImsService`
   - `WfoService`
   - `MtkCarrierConfig`
   - `Stk1`
   Each is declared as a privileged prebuilt APK module signed with the platform certificate.

## Confirmed mismatch / high-priority review item

The device `device.mk` places the following names in `PRODUCT_PACKAGES`:
- `engineer_vendor_shell.sh`
- `init.oppo.face.sh`
- `init.oppo.face_calib.sh`
- `init.oppo.fingerprints.sh`

No matching `LOCAL_MODULE` declaration for these four names appears in the reviewed device rootdir/recovery Android.mk files or vendor Android.mk files. The face/fingerprint scripts are copied by `OP4C7D-vendor.mk` using `PRODUCT_COPY_FILES`, but a copied file does not itself define a Make module. `engineer_vendor_shell.sh` exists in the device tree at `rootdir/bin/engineer_vendor_shell.sh`, but no corresponding module definition or vendor copy rule was found in the reviewed makefiles. This creates a likely unresolved-product-package risk that must be checked with actual product configuration parsing before any edit.

The similarly named `init.oppo.kneuron.sh` is different: it is explicitly declared in `rootdir/Android.mk` and has a matching source file.

## Modules requiring full Android 12L source verification

The device `device.mk` also requests:
- Health 2.1 implementation, recovery implementation, and service modules
- Keymaster 3.0 service and implementation modules
- Gatekeeper 1.0 service and implementation modules
- RenderScript 1.0 implementation
- `libsensorndkbridge`

These names are not declared in the device's local rootdir/recovery makefiles. The vendor tree contains related proprietary binaries/libraries for some HALs (for example Keymaster service/implementation blobs and sensor NDK bridge libraries), but proprietary file copies do not establish the existence of the corresponding Android build module. Their definitions must be checked in the exact Android 12L / LineageOS 19.1 source checkout and against the intended vendor HAL integration.

## Product wiring observations

- `bloom_OP4C7D.mk` inherits common Bloom configuration and `device.mk`, then sets product identity to OP4C7D.
- Device `Android.bp` declares the local Soong namespace.
- `device.mk` adds the device path to `PRODUCT_SOONG_NAMESPACES`.
- Vendor `Android.mk` recursively includes vendor makefiles; vendor makefile adds four app modules and many `PRODUCT_COPY_FILES` entries.
- No complete build graph is available in these repositories, so this review cannot prove final Make/Soong visibility or successful module resolution.

## Required next actions

1. Check the four questionable script entries against actual product package resolution. If they are only files to be staged, they should be handled by a valid copy/module mechanism rather than assumed to be modules. Do not modify yet without build evidence.
2. Confirm whether `engineer_vendor_shell.sh` is intended to ship; its device-tree source exists, but no packaging declaration was found in the reviewed makefiles.
3. Resolve Health, Keymaster, Gatekeeper, RenderScript, and sensor bridge module names in the exact LineageOS 19.1 source manifest.
4. Run `lunch bloom_OP4C7D-userdebug` and the product configuration / module-resolution stage in a complete Android build environment. Capture the first missing-module errors before applying fixes.

## Status

- Four vendor APK module definitions: **confirmed**.
- Local init/fstab/recovery module declarations: **31 confirmed**.
- Four script names in `PRODUCT_PACKAGES`: **module-definition mismatch risk identified**.
- Android 12L platform module resolution: **not verified**.
- Full build readiness: **NOT VERIFIED**.

No source configuration was changed in this audit.
