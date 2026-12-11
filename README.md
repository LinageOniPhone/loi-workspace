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

LineageOS 24 is the primary system. Any Android GSI can boot instead, on the
same LineageOS vendor image and kernel.

```sh
git clone --recurse-submodules https://github.com/LinageOniPhone/loi-workspace
cd loi-workspace
cargo install --locked --path loi-cli/crates/loi-cli
loi build                                   # everything: kernel, firmware, vendor, recovery, LineageOS 24, images, boot
loi build --only images --only boot --gsi ~/Downloads/some-gsi.img.xz   # boot a GSI instead
loi build --only kernel                     # just the kernel
loi build --only lineage --detach           # long builds as a systemd user service (log: out/logs/build.log)
```

Host requirements:

- **Kernel:** `clang lld llvm bc bison flex dtc pahole libelf openssl`.
- **Firmware and recovery:** the `orchard` command on `PATH` (OrchardLinux/tools); firmware downloads parts of the iPhone X IPSW, recovery downloads Orchard's RAM kernel and tools.
- **Recovery:** `rustup target add aarch64-unknown-linux-musl` (loi-agent is linked with rustc's lld).
- **LineageOS:** `repo` and the [LineageOS build dependencies](https://wiki.lineageos.org/emulator), plus about 300 GB free for `lineage/` (configured in `[lineage]` of `loi-workspace.toml`).

`loi build` jobs:

```text
cargo build loi-kbuild, loi-vendor-pack   (one shared target/ dir)
├── kernel     loi-kbuild build (make -jN)                  -> out/kernel/artifacts/
├── d22        firmware -> vendor stage                     -> out/d22/{firmware,vendor}/
├── d221       firmware -> vendor stage                     -> out/d221/{firmware,vendor}/
├── recovery   loi-agent (aarch64 musl) + orchard build     -> out/recovery/payload/
└── lineage    repo sync + lunch lineage_<board>-cp2a-userdebug + m
                                                             -> out/<board>/lineage/{system,vendor,ramdisk}.img
then, per board, in parallel:
    <board>-images   system.img (LineageOS, or --gsi) + vendor.img, raw  -> out/<board>/images/
    <board>-boot     linux + DTB + initrd (first-stage init + vendor ramdisk) -> out/<board>/boot/
```

The lineage job adds `loi-device-d22` and `loi-vendor-a11` to the LineageOS tree
through `.repo/local_manifests/loi.xml`, pinned to this workspace's submodule
commits, so push component changes before building LineageOS.

### Graphics

The default build pairs the x-droid Mesa OpenGL ES 3.0 driver with
`powervr-t8015.ko`. The kernel reserves 512 MiB of contiguous memory for
display and GPU buffers. The previous 128 MiB limit could exhaust the pool
during video playback and cause SystemUI to restart.

To compare against Orchard PowerVR with Asahi Mesa, set `LOI_A11_GPU=asahi`
for both the LineageOS image build and boot artifact build. Test each vendor
image with the matching initrd. The 60 Hz display and x-droid rendering path
were exercised on the GSM iPhone X (`d221`).

### GSIs

`--gsi` accepts a raw, Android-sparse, `.xz`, `.zst` or `.zip` (with `system.img`)
system image and unpacks it to `out/<board>/images/system.img`.

- **Android version:** the GSI must be **Android 15 or newer**, because the A11 kernel uses 16 KiB pages and only Android 15+ supports them. It must also be **no older than the vendor image** (Treble rule; LineageOS 24 = Android 17). To boot an older GSI, set `[lineage].branch` to a matching LineageOS branch and rebuild the vendor.
- **First-stage init:** by default the boot step uses the LineageOS ramdisk. For a GSI of another Android version, pass that version's `init_boot.img` with `--generic-ramdisk`.

Each job writes to `out/logs/<job>.log`.
Firmware bundles are private Apple data: never commit or publish `out/*/firmware`.

## Installing on the phone

```sh
loi install --board d221    # boots out/recovery/payload with orchard run, partitions free space, writes vendor + system + boot entry
loi launch                  # orchard launch: DFU -> m1n1 -> the default entry
loi install --board d221 --dry-run disk.json   # simulate against a `loi-agent inspect` snapshot
```

See loi-cli's README for what `install` checks before and after each write.

## Updating components

```sh
git submodule update --remote loi-kernel-apple   # move one component to its latest main
git commit -am "Bump loi-kernel-apple"
```
