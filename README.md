# rtos-edge-lab

A hands-on lab for learning modern embedded development on an RTOS and Embedded Linux, using a Raspberry Pi 4 B as the main target.

## Goals

- Learn the modern VxWorks 7 software development lifecycle: build, deploy, monitor and debug real-time processes (RTPs).
- Understand how embedded systems boot (ROM, bootloader, kernel, init) and own the setup (U-Boot, TFTP, NFS).
- Build a signed, rollback-safe over-the-air (OTA) update pipeline with A/B partitions.
- Run containers on an embedded Linux image.
- Learn a second RTOS (Zephyr) and compare it with VxWorks and Linux.

## Plan

| Week | Folder | Focus |
|------|--------|-------|
| 1 | [week1-vxworks-sdlc](week1-vxworks-sdlc) | VxWorks 7 SDK: build, run and debug RTPs on the Pi 4 / QEMU |
| 2 | [week2-boot-chain](week2-boot-chain) | Pi 4 boot sequence, Yocto, U-Boot, network boot |
| 3 | [week3-ota-containers](week3-ota-containers) | A/B OTA updates (RAUC/SWUpdate/Mender) and containers |
| 4 | [week4-zephyr](week4-zephyr) | Zephyr port, MCUboot, API comparison |
| - | [capstone](capstone) | Telemetry app across VxWorks, Zephyr and Linux |
| - | [stretch](stretch) | Real-time measurement, secure boot, tracing, CI, safety |

The full tickable plan is in [docs/learning-checklist.md](docs/learning-checklist.md). Work items are tracked on this repo's GitHub Projects board.

## Hardware

- Raspberry Pi 4 B
- microSD cards, USB-serial (UART) cable
- Ubuntu development machine

## Licensing note

VxWorks and its SDK are Wind River products. This repository contains only my own code and notes. SDK files, headers and prebuilt images are not committed (see `.gitignore`). VxWorks is a trademark of Wind River Systems; this project is not affiliated with or endorsed by Wind River.

## Progress

Notes for each week live in that week's `notes/` folder. Write-ups will be linked here as they are finished.
