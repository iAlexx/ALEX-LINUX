# ALEX LINUX

ALEX LINUX - Cyber Learning Edition XFCE is a Debian-based cybersecurity Linux distribution focused on clean workflows, learning, reporting, and practical lab work.

## Mission

ALEX LINUX gives cybersecurity learners and junior practitioners a complete workspace instead of only a large list of tools. The distribution is designed to help users move from learning, to labs, to evidence, to reporting with a clear structure.

## What Makes ALEX LINUX Different

- Workflow-first layout for labs, reports, notes, evidence, payloads, screenshots, and scripts.
- Built-in project areas for a Welcome Center, Tools Hub, Lab Manager, Report System, Offline Academy, and AI prompt library.
- Optional ALEX helper commands for users who want lightweight system checks and guided workflows.
- Clean XFCE desktop direction using the Obsidian Toxic visual identity.
- Curated tool growth by phase instead of installing everything at once.

Users are responsible for using ALEX LINUX and its tools appropriately.

## Version Status

Current version: `0.1.0-prototype`

Status: Phase 1 project foundation. This repository structure is prepared for later Debian live-build work, but no ISO has been built yet.

## Base System

- Base OS: Debian Stable
- Architecture target: amd64
- First target environment: VirtualBox

## Desktop Environment

- Desktop: XFCE
- Display manager planned for v0.1: LightDM

## Build System

- Build system: Debian live-build
- Initial build configuration will be added in Phase 2.

## Repository Structure Summary

- `build/` - live-build workspace, package lists, and future build hooks.
- `branding/` - logo, wallpaper, terminal, XFCE, LightDM, GRUB, and Plymouth assets.
- `configs/` - shell, desktop, terminal, browser, and system configuration files.
- `tools/` - minimal optional ALEX helper command placeholders for the core system.
- `optional-packages/` - future optional add-on packages, including `alex-workflow-tools`.
- `welcome-center/` - future local HTML welcome experience.
- `tools-hub/` - tool category data and future browsing interface.
- `lab-manager/` - lab templates and examples.
- `report-system/` - report templates and examples.
- `offline-academy/` - local learning notes and cheatsheets.
- `ai-prompts/` - prompt library for learning, debugging, recon planning, and reporting.
- `docs/` - build, installation, workflow, troubleshooting, and release documentation.
- `reports/` - sample report material.
- `screenshots/` - project screenshots for later releases.

## Version Roadmap

- `0.1 Foundation` - bootable Debian XFCE ISO foundation.
- `0.2 Workflow` - Welcome Center, Tools Hub, Lab Manager, Report System, Offline Academy, and prompt library.
- `0.3 Cyber Pack` - curated cybersecurity tools by category.
- `0.4 Design` - Obsidian Toxic Theme, desktop layout, and branding.
- `0.5 Public Beta` - test matrix, screenshots, release notes, and public feedback process.
- `1.0 Stable` - stable public ISO with polished workflow and documentation.
