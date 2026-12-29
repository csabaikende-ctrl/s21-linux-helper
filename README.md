# S21 Linux Helper

An Android app that installs and boots mainline Linux natively on the
Samsung Galaxy S21 (SM-G991B, codename o1s), next to Android. It is the
companion app of [o1s-mainline](https://github.com/csabaikende-ctrl/o1s-mainline),
which builds the Linux kernel and root image.

[Português (Brasil)](README.pt-BR.md)

> Only for the Galaxy S21 (o1s). The app refuses to run on any other device.

## What it does

Linux lives as one file, `rootfs.img`, inside Android's data partition. The
Linux kernel goes into the recovery slot. A normal power-on still starts
Android; booting recovery starts Linux.

| Button | What happens |
| --- | --- |
| Install Linux | Copies the `rootfs.img` you pick into `/data/o1s-linux`, checks it is an ext4 image, and grows it to the size you choose. Saves your PIN, which Linux sets on its first boot. |
| Flash Linux kernel | Backs up the original recovery once (with a SHA-256 check), writes the Linux recovery image, then reads it back and compares. Refuses images without the native-boot marker. |
| Quickboot to Linux | Reboots into recovery, which is now Linux. |
| Restore original recovery | Writes the saved backup back, checked the same way. |
| Remove Linux | Deletes `rootfs.img`. |

The privileged part is the shell script [`helper/o1s-linux-helper`](helper/o1s-linux-helper).
It only ever writes the recovery partition and files in `/data/o1s-linux`.

## Requirements

- A Galaxy S21 (SM-G991B) with an unlocked bootloader
- A ROM built **without metadata encryption**: the Linux kernel has to mount
  Android's data partition to find `rootfs.img`
- Root for the helper, in one of two ways:
  - **ROM with the helper built in** (for example Miku-Picked UI for o1s):
    the helper runs as a system service, no root app needed. Add it to a ROM
    with `rom/` (see below).
  - **Any other ROM:** root through `su` (for example Magisk or KernelSU).
    The app then runs the same helper script with the same checks.
- About twice the image size free while installing; the copy in Download
  can be deleted once the install has finished

## Install

1. Download `S21LinuxHelper.apk` from the
   [releases](https://github.com/csabaikende-ctrl/s21-linux-helper/releases)
   and install it.
2. Build `rootfs.img` and `recovery-o1s-native.img` with o1s-mainline
   (`tools/setup.sh`, choose *native*) and copy both to the phone, for example
   `adb push rootfs.img recovery-o1s-native.img /sdcard/Download/`.
3. In the app: **Install Linux**, then **Flash Linux kernel**, then
   **Quickboot to Linux**.

Without root you can still flash the native recovery with
[Brokkr](https://github.com/Gabriel2392/Brokkr) (AP slot only), but the app
cannot install `rootfs.img`.

## Build

`build-apk.sh` uses the prebuilt JDK and SDK tools of an Android ROM source
tree (no Gradle or Android Studio):

```bash
ROM=~/rom ./build-apk.sh
```

The APK is signed with a local key in `keys/`, created on the first run and
never committed. A ROM build signs its own copy with the platform key.

## Add it to a ROM

`sync-to-rom.sh` copies the app, the helper script, its init service and its
SELinux policy into an o1s device tree, and adds the makefile hooks once:

```bash
DEV=~/rom/device/samsung/o1s ./sync-to-rom.sh
```

## License

GPL-2.0, see [LICENSE](LICENSE).
