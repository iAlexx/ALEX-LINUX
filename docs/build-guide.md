# Build Guide

This guide tracks how ALEX LINUX will be built.

## Status

Phase 1 is repository preparation only. The live-build configuration will be created in Phase 2.

## Planned Requirements

On a Debian build host:

```bash
sudo apt update
sudo apt install live-build live-config live-boot debootstrap xorriso isolinux syslinux-common squashfs-tools
```

## Planned Build Location

```bash
cd build/live-build
```

## Planned Commands

```bash
sudo ./auto/config
sudo ./auto/build
```

The expected Phase 2 ISO name is:

```text
alex-linux-0.1.0-prototype-amd64.iso
```

## Notes

- Build on Debian Stable where possible.
- Keep the first ISO minimal and bootable.
- Add packages gradually from `build/packages/`.
- Test VirtualBox first.
