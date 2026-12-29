# LineageOS 20 build for itel S23 Plus (S681LN)

GitHub Actions workflow that builds LineageOS 20 Android 13 images for the
itel S23 Plus (S681LN, Unisoc UMS9230) on a free GitHub-hosted runner
(`ubuntu-22.04`).

Sources pulled by the workflow:

- ROM: [LineageOS 20](https://github.com/LineageOS/android) (`lineage-20.0`, `--depth=1`)
- Device tree: [`nopvi/device_itel_S681LN`](https://github.com/nopvi/device_itel_S681LN)
- Vendor tree: [`nopvi/vendor_itel_S681LN`](https://github.com/nopvi/vendor_itel_S681LN)

The device tree ships a prebuilt kernel (`prebuilts/Image`, dtb, dtbo and
kernel modules), so the kernel is not compiled here.

## Run

Trigger manually from the Actions tab, or:

```sh
gh workflow run build-lineage.yml -R nopvi/lineage-s681ln-build
gh run watch -R nopvi/lineage-s681ln-build
```

Optional `workflow_dispatch` inputs:

- `make_jobs` (default `4`)
- `device_ref` (default `main`)
- `vendor_ref` (default `main`)

## Outputs

Each image is built as its own step and uploaded immediately, so finished
images stay available in the run artifacts even if a later image fails or
hits the 6-hour limit.

| Target | Artifact | File |
|---|---|---|
| `systemimage` | `lineage20-S681LN-system` | `system.img` |
| `systemextimage` | `lineage20-S681LN-system_ext` | `system_ext.img` |
| `productimage` | `lineage20-S681LN-product` | `product.img` |
| `vendorimage` | `lineage20-S681LN-vendor` | `vendor.img` |
| `odmimage` | `lineage20-S681LN-odm` | `odm.img` |
| `vendor_dlkmimage` | `lineage20-S681LN-vendor_dlkm` | `vendor_dlkm.img` |
| `bootimage` | `lineage20-S681LN-boot` | `boot.img` |
| `vendorbootimage` | `lineage20-S681LN-vendor_boot` | `vendor_boot.img` |
| `dtboimage` | `lineage20-S681LN-dtbo` | `dtbo.img` |
| `vbmetaimage` | `lineage20-S681LN-vbmeta` | `vbmeta.img`, `vbmeta_system.img`, `vbmeta_vendor.img` |

Download them with `gh run download -R nopvi/lineage-s681ln-build`, or from
the run page. This workflow does not build the OTA zip (`bacon`); the images
are meant to be flashed individually (back up stock `boot` and `vendor_boot`
first).

## How it fits in the free runner

Observed on the free `ubuntu-22.04` runner (December 2026): 4 vCPU, 16 GB RAM,
146 GB root disk with ~117 GB free after cleanup. `/mnt` is not a separate
writable disk — it is on the same root filesystem and is root-owned — so
everything uses the default `out/` inside the source tree.

- `free-disk-space` removes preinstalled Android SDK/NDK, tool caches and
  large unused packages.
- `repo init -g default,-darwin` skips macOS-only prebuilt toolchains.
- The shallow (`--depth=1`) LineageOS 20 checkout is ~100 GB including
  `.repo`. After syncing, `.repo` is deleted (the `m` build does not need it)
  and unused trees are trimmed: `kernel/prebuilts`, `kernel/tests`,
  `kernel/google` (keeping `kernel/configs`, which the VINTF compatibility
  matrix needs), `prebuilts/android-emulator`, `prebuilts/qemu-kernel`,
  `prebuilts/remoteexecution-client` (9 GB, RBE only),
  `prebuilts/clang/kernel` (kernel is prebuilt), and old ABI-dump snapshots
  (keeping `prebuilts/abi-dumps/vndk/33`). `cts/`, `platform_testing/`,
  `prebuilts/gcc`, `prebuilts/vndk` and `prebuilts/gradle-plugin` are kept
  because Soong analysis references modules/defaults defined there. Together
  this leaves ~64 GB free for `out/`.
- A 2 GB compressed ccache is restored at the start and checkpointed after
  `systemimage` and `productimage`, plus at the end.
- An existing runner swap is kept; an extra 8 GB swap file is added for the
  `m nothing` Soong analysis step because 16 GB RAM + 3 GB swap gets
  OOM-killed while parsing Android.bp. The extra swap file is released right
  after build.ninja is generated so the disk is free for `out/`.
- Every build step logs a `[monitor]` line every 20 s with RAM, swap and free
  disk so failures are easier to diagnose.

Limits to expect:

- `out/` is not cached between runs (only ccache is), so the first run is
  slow and may hit the 355-minute job timeout. Re-running reuses ccache.
- All targets share one `out/` in one job. Splitting them into separate jobs
  would not work because `out/` is too large for `actions/cache` (10 GB).
- This is a best-effort experiment on a 146 GB disk: even after trimming, a
  full Android 13 build may still run out of space or time. Finished images
  remain in the run artifacts even if a later step fails.
