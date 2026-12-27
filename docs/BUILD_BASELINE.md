# BloomOS-A31 — Android 12L Build Baseline

Date: 2026-12-27
Target: OPPO A31 CPH2015 / OP4C7D / MT6765

## Selected base

Use LineageOS 19.1 as the Android 12L source baseline. The LineageOS manifest repository has a lineage-19.1 branch, currently at commit cbe1696822ac0165e00c64b89af3dc3190204893. Its default.xml declares the project branch as lineage-19.1 and the AOSP superproject tag android-12.1.0_r22.

This is a source baseline selection, not proof that the OP4C7D device tree builds. The LineageOS manifest repository's default branch is newer; therefore the 19.1 branch/commit is explicitly pinned.

## Device-specific projects pinned in manifests/op4c7d.xml

| Project path | Repository | Pinned revision |
|---|---|---|
| device/oppo/OP4C7D | BloomOSLabs/android_device_oppo_OP4C7D | 93abe47f27f9848749bb106b4958663261727f0c |
| kernel/oppo/OP4C7D | BloomOSLabs/android_kernel_oppo_OP4C7D | 2d30f0caba3d9ad658698c70a4f18134bcac5073 |
| vendor/oppo/OP4C7D | BloomOSLabs/proprietary_vendor_oppo_OP4C7D | 3b7aba099aad5058ce3400d5622cb10fb4a164fb |
| vendor/bloom | BloomOSLabs/vendor_bloom | 9d3b1a24875e1f72ad6c1a73e0b1855a25a106c4 |
| vendor/crowdin | LineageOS/android_vendor_crowdin | c7f86d6917aae291203fd5989d0cb7016c8511ab |

Note: all BloomOSLabs device/kernel/vendor/vendor_bloom repositories are archived. The exact commits above were pinned so later branch movement cannot silently change the source set.

## Dependency mapping results

- The device product file inherits vendor/bloom/config/common_full_phone.mk; this dependency is supplied by BloomOSLabs/vendor_bloom.
- vendor_bloom's common configuration references vendor/crowdin/overlay. This is supplied by LineageOS/android_vendor_crowdin on lineage-19.1; the selected repository tree contains the overlay directory.
- vendor/lineage-priv/keys/keys.mk is included with -include and is optional; no private signing keys are added to this manifest.
- vendor/extra/product.mk is included with inherit-product-if-exists and is optional.
- Device BoardConfig.mk points to kernel/oppo/OP4C7D and includes vendor/oppo/OP4C7D/BoardConfigVendor.mk; both paths are covered by the local manifest.

## Manifest consistency correction

The vendor revision in `manifests/op4c7d.xml` was checked against the upstream GitHub commit API. The valid commit is `3b7aba099aad5058ce3400d5622cb10fb4a164fb`; an earlier revision string in this report was invalid and has been corrected. The manifest and this baseline now agree.

## Known blockers carried forward

1. The device tree is based on Android 9/API 28 and has not been ported or built against LineageOS 19.1.
2. BoardConfig.mk still contains permissive SELinux settings, neverallow bypasses, recovery VINTF bypasses, and test AVB key paths. These must not be used for a release build.
3. Kernel 4.9.117 and its compiler/toolchain compatibility with the selected Android 12L build system are not validated.
4. Final VINTF assembly, vendor ELF dependency checks, product partition sizing, and runtime HAL behavior remain untested.
5. The vendor_bloom and device source repositories are archived. The pinned snapshots are usable for audit, but maintenance/fixes may be needed.

## Next engineering gate

Before attempting a full ROM build, perform source-only compatibility checks on the product makefiles and kernel build integration, then validate the pinned manifest with repo tooling on a supported Linux build host. Do not flash, repartition, or modify the phone. No ROM image has been produced.

## References

- LineageOS manifest branch: https://github.com/LineageOS/android/tree/lineage-19.1
- Pinned LineageOS manifest: https://github.com/LineageOS/android/blob/cbe1696822ac0165e00c64b89af3dc3190204893/default.xml
- Local device manifest: ../manifests/op4c7d.xml
- AOSP VINTF docs: https://source.android.com/docs/core/architecture/vintf