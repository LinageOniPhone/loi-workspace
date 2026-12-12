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

## Updating an existing iPhone X (d221)

You can test audio routing, HAL replacements and brightness overlays live
with root ADB. Temporary bind mounts disappear on reboot. To verify that
the defaults work without those overrides, update the affected images and
boot Android again. Reuse matching, verified build outputs if the sources
have not changed.

A kernel or device-tree change needs a fresh boot. For example, testing
the Taptic Engine routing needs the new kernel and three-slot audio DTB.
Flashing system and vendor alone cannot enable it.

Haptics work on d221. The audio HAL serves `IVibrator/default`, because the
Taptic Engine is the fourth channel of the speaker PCM. Android vibration was
felt on hardware. Vibration during simultaneous speaker playback is not yet
verified. The uncalibrated actuator is limited to 100 ms of vibration per
2.1 seconds, so long effects are cut short. See the
[haptics notes](loi-kernel-apple/experiments/haptics/README.md).

### Hotfixing a running phone

Test HAL and VINTF changes live over root ADB before rebuilding images.
Bind mounts disappear on the next boot.

```sh
adb -s <iphone-ip>:5555 shell   # always pin the iPhone; other phones may be attached
mount -o bind /data/local/tmp/loi/<binary> /apex/<apex>/bin/hw/<service>
mount -o bind /data/local/tmp/loi/manifest.xml /vendor/etc/vintf/manifest.xml
touch /apex/apex-info-list.xml   # servicemanager re-reads VINTF when this changes
stop <service>; start <service>
setprop ctl.restart zygote       # only if system_server must rediscover the HAL
```

Copy the SELinux label of the file being replaced (`chcon`) before mounting.
**Never kill servicemanager.** It restarts every HAL, including display and
GPU, and that hung a d221 on 2026-12-12.

### Update system and vendor together

1. Back up important data. Keep the phone's own `out/d221/install-record.json`
   and matching `out/d221/boot/` files. Check that `system.img` and
   `vendor.img` under `out/d221/images/` fit the existing partitions.
2. Cold-boot the storage-capable recovery from `out/recovery/payload/`.
   The current multicore A11 Android kernel cannot warm-restart into it.
   The [RAM restart experiment](loi-kernel-apple/experiments/warm-restart/README.md)
   has no storage access. Never write the mounted Android partitions.
3. Once the recovery agent is running and the target partitions are
   unmounted, run this from the workspace root. **This writes both images
   immediately.** It leaves APFS, GPT, userdata and the boot partition alone.

   ```sh
   loi install --board d221 --no-boot --update-system --update-vendor
   ```

4. After both writes verify, start a separate Android boot with the matching
   host kernel, initrd and DTB. Recovery cannot warm-restart into Android.

   ```sh
   loi launch --board d221 --usb-console
   ```

   Check `out/d221/last-boot.log`. Identify the serial port by USB ID
   `05ac:4144`. Test system sounds, microphone capture and minimum brightness
   before applying any temporary overrides. Verify stereo playback before
   running the [haptics checks](loi-kernel-apple/experiments/haptics/README.md).

### First installation only

Plain `loi install` plans a new partition layout. The current `--dry-run`
also simulates first installation even when update flags are supplied.
Do not use it to validate an in-place update.

```sh
loi install --board d221    # boots out/recovery/payload with orchard run, partitions free space, writes vendor + system + boot entry
loi launch --board d221 --usb-console
loi install --board d221 --dry-run disk.json   # simulate against a `loi-agent inspect` snapshot
```

See loi-cli's README for what `install` checks before and after each write.

## Updating components

```sh
git submodule update --remote loi-kernel-apple   # move one component to its latest main
git commit -am "Bump loi-kernel-apple"
```
