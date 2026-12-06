# loi-workspace — build everything for LineageOS on iPhone X

One checkout with every LinageOniPhone component as a git submodule. The `loi`
CLI builds all of them in parallel.

| Path | Repo | Builds |
| --- | --- | --- |
| `loi-cli/` | [loi-cli](https://github.com/LinageOniPhone/loi-cli) | `loi`: build orchestration, IPSW firmware, GSI checks, boot entries, install/launch |
| `loi-kernel-apple/` | [loi-kernel-apple](https://github.com/LinageOniPhone/loi-kernel-apple) | `Image.gz`, `t8015-d22.dtb`, `t8015-d221.dtb`, modules (`loi-kbuild`) |
| `loi-vendor-a11/` | [loi-vendor-a11](https://github.com/LinageOniPhone/loi-vendor-a11) | Treble `/vendor` tree per board (`loi-vendor-pack`) |
| `loi-device-d22/` | [loi-device-d22](https://github.com/LinageOniPhone/loi-device-d22) | LineageOS 24 device tree (used inside a LineageOS source tree) |
| `orchard/` | [OrchardLinux/orchard](https://github.com/OrchardLinux/orchard) | Firmware recipes and per-board hardware evidence (read-only) |

## Build

```sh
git clone --recurse-submodules https://github.com/LinageOniPhone/loi-workspace
cd loi-workspace
cargo install --locked --path loi-cli/crates/loi-cli
loi build                      # kernel + firmware + vendor for d22 and d221
loi build --only kernel        # just the kernel
loi build --board d221 --only firmware --only vendor
```

Host packages for the kernel: `clang lld llvm bc bison flex dtc pahole libelf openssl`.
The firmware step also needs the Orchard tools launcher (`orchard`) on `PATH`
and downloads the iPhone X IPSW.

`loi build` jobs:

```text
cargo build loi-kbuild, loi-vendor-pack   (one shared target/ dir)
├── kernel        loi-kbuild build (make -jN)           -> out/kernel/artifacts/
├── d22           firmware -> vendor stage              -> out/d22/{firmware,vendor}/
└── d221          firmware -> vendor stage              -> out/d221/{firmware,vendor}/
```

The three jobs run at the same time. Each job writes to `out/logs/<job>.log`.
Firmware bundles are private Apple data: never commit or publish `out/*/firmware`.

The Android system image itself comes from a LineageOS 24 / Android 17 ARM64
GSI, or from a LineageOS source tree that includes `loi-device-d22`.

## Updating components

```sh
git submodule update --remote loi-kernel-apple   # move one component to its latest main
git commit -am "Bump loi-kernel-apple"
```
