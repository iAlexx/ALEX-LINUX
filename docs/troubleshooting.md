# Troubleshooting

This file will collect common build and boot issues.

## Live-Build Status

Phase 2 adds the first live-build foundation.

## `lb: command not found`

Install live-build and supporting tools on the Debian build host:

```bash
sudo apt update
sudo apt install live-build live-config live-boot debootstrap xorriso isolinux syslinux-common squashfs-tools mtools dosfstools
```

## Permission Denied

Make the helper scripts executable on Linux:

```bash
chmod +x build/live-build/auto/config build/live-build/auto/build build/live-build/auto/clean
```

Run configure as the normal user, then build with `sudo`:

```bash
cd build/live-build
./auto/config
sudo ./auto/build
```

## Package Not Found

Check Debian Stable `trixie` before enabling a package:

```bash
apt-cache policy package-name
apt-cache search package-name
```

If the package is unavailable, keep it in `optional-later.list` or document it for a later phase.

## Stale Build State

Clean and rebuild:

```bash
cd build/live-build
sudo ./auto/clean
./auto/config
sudo ./auto/build
```

## ISO Does Not Boot in VirtualBox

Check:

- VM version is Debian 64-bit.
- ISO is attached as optical media.
- EFI is disabled for the first BIOS boot test.
- RAM is at least 2048 MB.
- ISO exists and is not empty:

```bash
ls -lh alex-linux-0.1.0-prototype-amd64.iso
```
