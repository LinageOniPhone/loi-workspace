# Agent Instructions (LinageOniPhone / iPhone X `d221`)

## Always Boot with USB Serial Console (`--usb-console`) When Debugging/Testing
- When launching a new kernel, DTB, initrd, or boot test via `loi launch`, **always pass `--usb-console`** (`g_serial.enable=1`, `05ac:4144`) so full kernel + Android early-init logs are streamed and captured to `out/<board>/last-boot.log`.
- **Identify the iPhone serial port by USB VID:PID (`05ac:4144`)** rather than assuming `/dev/ttyACM0`, since another attached Android phone (e.g. Samsung) may occupy `/dev/ttyACM0` while the iPhone enumerates as `/dev/ttyACM1`.
- Only omit `--usb-console` when explicitly booting in normal `adb` mode after a kernel/boot configuration has already been verified to boot cleanly.
