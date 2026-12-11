# Agent Instructions (LinageOniPhone / iPhone X `d221`)

## Always Boot with USB Serial Console (`--usb-console`) When Debugging/Testing
- When launching a new kernel, DTB, initrd, or boot test via `loi launch`, **always pass `--usb-console`** (`g_serial.enable=1`, `05ac:4144`) so full kernel + Android early-init logs are streamed and captured to `out/<board>/last-boot.log`.
- **Identify the iPhone serial port by USB VID:PID (`05ac:4144`)** rather than assuming `/dev/ttyACM0`, since another attached Android phone (e.g. Samsung) may occupy `/dev/ttyACM0` while the iPhone enumerates as `/dev/ttyACM1`.
- Only omit `--usb-console` when explicitly booting in normal `adb` mode after a kernel/boot configuration has already been verified to boot cleanly.
- **Patch and test live without DFU reboots:** Once booted, use the root USB serial console (`05ac:4144`) or `adb root` (including enabling `adb` over Wi-Fi TCP `service.adb.tcp.port=5555` from the USB console so both USB kernel logs and `adb root`/`adb push` work simultaneously!) to hot-test kernel modules (`rmmod`/`insmod`), Mesa/HAL binaries, overlays, and sysprops live before rebuilding/flashing.
- **Never probe just to probe:** every on-device command must serve a test or a fix (bring up a card, verify a route, confirm playback/capture, validate a HAL). No inspection-only sweeps.
