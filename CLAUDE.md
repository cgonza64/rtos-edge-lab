# CLAUDE.md

Context for AI coding agents working in this repo. This repo is **public**, so keep everything committed here free of employer-specific or confidential information.

## What this project is

`rtos-edge-lab` is a self-directed, ~4-week learning project on modern embedded development, using a Raspberry Pi 4 B as the main target. The owner already has working knowledge of VxWorks 6.x and wants to:

1. Learn the modern VxWorks 7 software development lifecycle (build, deploy, monitor, debug RTPs) using the free Wind River VxWorks 7 SDK.
2. Understand and own the embedded boot chain (ROM, bootloader, kernel, init; U-Boot, TFTP, NFS).
3. Build a signed, rollback-safe OTA update flow (A/B partitions) and run containers on embedded Linux.
4. Learn a second RTOS (Zephyr) and be able to compare VxWorks, Zephyr and Embedded Linux.
5. Produce a public portfolio (the capstone) usable in job interviews.

## Repo layout

| Path | Purpose |
|------|---------|
| `week1-vxworks-sdlc/` | VxWorks 7 SDK: RTP apps (`apps/`), notes (`notes/`) |
| `week2-boot-chain/` | Pi 4 boot sequence, Yocto (`yocto/`), U-Boot, network boot |
| `week3-ota-containers/` | A/B OTA (`ota/`: RAUC/SWUpdate/Mender) and containers (`containers/`) |
| `week4-zephyr/` | Zephyr port (`app/`), MCUboot, VxWorks-to-Zephyr API mapping |
| `capstone/telemetry-app/` | Telemetry app running on VxWorks, Zephyr and Linux |
| `stretch/` | Optional topics: real-time measurement, secure boot, tracing, CI, safety |
| `docs/learning-checklist.md` | The master plan as a tickable checklist |

Empty folders contain `.gitkeep`; delete it once the folder has real content.

## Tracking work

- Plan: `docs/learning-checklist.md`. Tick a box (`- [x]`) when a task is done.
- Board: GitHub Project at https://github.com/users/cgonza64/projects/1. Each Story is one issue (already created) with its tasks as a checkbox list; labels are `week-1` to `week-4` and `stretch`.
- When finishing work, update both the checklist and the matching issue.

## Environment

- Primary dev machine is moving to **Ubuntu** (the VxWorks SDK is recommended on Linux). Earlier work happened on Windows 11, so paths in old notes may be Windows-style.
- Hardware: Raspberry Pi 4 B, microSD cards, USB-serial (UART) cable.
- Tools expected: `git`, `gh` (GitHub CLI), QEMU, Yocto build dependencies, Zephyr `west`, Docker or Podman.

## Hard rules

- **Never commit vendor SDK content**: VxWorks SDK files, headers, prebuilt images, or anything under Wind River's license. `.gitignore` already excludes common patterns; extend it rather than working around it.
- **Never commit secrets**: signing keys (`*.key`, `*.pem`), tokens, `.env`. OTA bundle signing keys live outside the repo.
- Don't commit build output or large binaries (Yocto `build/`, `tmp/`, `*.img`, `*.wic`, Zephyr `build*/`).
- Use only public documentation and the owner's own experiments in notes. Do not add details about any employer's systems, products, or migration plans.
- VxWorks is a Wind River trademark; keep the README disclaimer saying this project is unaffiliated.
- Don't commit, push, or create GitHub issues/projects unless the owner asks.

## How to work with the owner

- They learn best by doing. Favor guiding through hands-on steps and explaining *why*, rather than silently producing finished work. Offer to explain or demo when introducing a new concept.
- When a task could be hands-on (flashing, booting, debugging), give exact commands and expected output, then let them run it.
- Be honest about what the free VxWorks 7 SDK can and cannot do: it builds and runs RTPs/DKMs against prebuilt images, but rebuilding VSB/VIP requires a commercial license. Container support in the SDK image is unverified; check before assuming.
- Zephyr is an RTOS without a container runtime; containers belong to the Embedded Linux (Yocto) track.
- Write notes for each week in that week's `notes/` folder, in plain markdown, suitable for a recruiter to read.

## Status

Scaffold, README, `.gitignore` and checklist are done; the GitHub repo and project exist. Implementation work has not started: begin with Week 1 (install the SDK, boot the prebuilt image under QEMU, then on the Pi 4). Update this section as milestones are reached.
