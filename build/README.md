# Build Directory

This directory contains the future Debian live-build configuration for ALEX LINUX.

## Current Phase

Phase 2 provides the first live-build foundation for ALEX LINUX `0.1.0-prototype`.

## Layout

- `live-build/` - future live-build project files.
- `packages/` - package list planning files.
- `hooks/` - future chroot hooks for folders, commands, branding, shell configuration, and cleanup.

## Build Flow

From `build/live-build/`, Phase 2 will introduce:

```bash
./auto/config
sudo ./auto/build
sudo ./auto/clean
```

The expected ISO output is:

```text
build/live-build/alex-linux-0.1.0-prototype-amd64.iso
```

Only the foundation package list is active in Phase 2. XFCE desktop integration starts in Phase 3.
