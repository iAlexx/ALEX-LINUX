# Build Directory

This directory contains the future Debian live-build configuration for ALEX LINUX.

## Current Phase

Phase 1 creates the project foundation only. Phase 2 will add the first live-build configuration.

## Layout

- `live-build/` - future live-build project files.
- `packages/` - package list planning files.
- `hooks/` - future chroot hooks for folders, commands, branding, shell configuration, and cleanup.

## Expected Build Flow Later

From `build/live-build/`, Phase 2 will introduce:

```bash
sudo ./auto/config
sudo ./auto/build
sudo ./auto/clean
```

These commands are not ready until Phase 2.
