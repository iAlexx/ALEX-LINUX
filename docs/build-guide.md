# Build Guide

This guide tracks how ALEX LINUX will be built.

## Status

Phase 2 provides the first Debian live-build foundation for ALEX LINUX `0.1.0-prototype`.

The target is a minimal, bootable Debian Stable live ISO for `amd64`. XFCE desktop integration starts in Phase 3.

## Debian Base

- Distribution: Debian Stable `trixie`
- Architecture: `amd64`
- Binary image type: `iso-hybrid`
- Installer: disabled for v0.1 prototype
- Expected ISO name: `alex-linux-0.1.0-prototype-amd64.iso`

## Requirements

On a Debian Stable build host:

```bash
sudo apt update
sudo apt install live-build live-config live-boot debootstrap xorriso isolinux syslinux-common squashfs-tools mtools dosfstools
```

## Build Location

From the repository root:

```bash
cd alex-linux/build/live-build
```

## Configure

```bash
./auto/config
```

Expected output includes:

```text
ALEX LINUX live-build configuration complete.
Distribution: trixie
Architecture: amd64
Image name: alex-linux-0.1.0-prototype-amd64.iso
```

The configure step generates:

```text
config/package-lists/alex-foundation.list.chroot
```

That active package list is generated from:

```text
build/packages/base.list
```

The other files in `build/packages/` are planning inputs for later phases and are not enabled in Phase 2.

## Build

```bash
sudo ./auto/build
```

Expected output ends with:

```text
Build finished. Expected ISO:
alex-linux-0.1.0-prototype-amd64.iso
```

## Clean

To remove live-build output and start over:

```bash
sudo ./auto/clean
./auto/config
sudo ./auto/build
```

## Package Scope

Phase 2 keeps the image minimal and bootable. It does not add:

- Calamares.
- KDE.
- XFCE customization.
- Welcome Center integration.
- Advanced cyber tool packs.

The active package set includes the Debian live foundation, Linux kernel, systemd, basic shell tools, networking basics, Python basics, and build helpers.

## VirtualBox Test

1. Create a new VM named `ALEX LINUX 0.1 Prototype`.
2. Type: Linux.
3. Version: Debian 64-bit.
4. Memory: 2048 MB minimum.
5. CPU: 2 cores if available.
6. Disk: optional for live ISO testing.
7. Attach `alex-linux-0.1.0-prototype-amd64.iso` as the optical disk.
8. Boot the VM.
9. Confirm the live boot menu appears.
10. Confirm the live system reaches a shell or minimal live session.

## Troubleshooting

### `lb: command not found`

Install live-build:

```bash
sudo apt update
sudo apt install live-build
```

### `E: An unexpected failure occurred`

Clean and rebuild:

```bash
sudo ./auto/clean
./auto/config
sudo ./auto/build
```

### Package Not Found

Confirm the package exists in Debian Stable `trixie` before adding it to an active package list:

```bash
apt-cache policy package-name
apt-cache search package-name
```

If it is unavailable, keep it in `optional-later.list` or document a later manual install path.

### Permission Error During Build

Run only the build and clean steps with `sudo`:

```bash
./auto/config
sudo ./auto/build
sudo ./auto/clean
```

### Stale Build State

If live-build reuses old state, purge it:

```bash
sudo lb clean --purge
./auto/config
sudo ./auto/build
```

### Boot Failure in VirtualBox

Check these first:

- VM type is Debian 64-bit.
- ISO is attached as optical media.
- EFI is disabled for the first BIOS boot test.
- At least 2048 MB RAM is assigned.
- The ISO file exists and is not zero bytes:

```bash
ls -lh alex-linux-0.1.0-prototype-amd64.iso
```

## Notes

- Build on Debian Stable where possible.
- Keep the first ISO minimal and bootable.
- Add packages gradually from `build/packages/` only after the current build works.
- Test VirtualBox first.
