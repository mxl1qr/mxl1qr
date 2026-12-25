# Maliq Rizqi Ananda

Student and software developer in Indonesia. I build across two ends of the stack: bare-metal ARM64 systems in Rust and full-stack web apps in Laravel, Python, and TypeScript.

## Current focus

**hubOS (`mxl1qr/hubos-arm64`)** is a local-first smart-home microkernel OS written from scratch in `#![no_std]` Rust (Edition 2024) and AArch64 assembly with zero external crates. It is at `v2.3.0` on QEMU (`raspi3b` and `virt`) with W^X MMU, HubFS v2, A/B OTA, zero-alloc TCP/IP, MQTT 3.1.1, Home Assistant auto-discovery, and a 7-module framebuffer UI. The repository stays private while the pre-v3.0 architecture settles, and I plan to publish it under `MPL-2.0` at `v3.0.0`.

## Selected projects

| Project | Stack | What it does |
| :--- | :--- | :--- |
| **hubOS** *(private until v3.0)* | Rust (`#![no_std]`), AArch64, Python | Bare-metal ARM64 smart-home microkernel OS, MQTT 3.1.1 client, and multi-ecosystem bridge (`hubos-bridge.py`). |
| [Face-Auth-Kit](https://github.com/mxl1qr/Face-Auth-Kit) | Python (Flask), Vanilla JS, Docker | Plug-and-play face registration and verification backend using DeepFace (`Facenet512`) and MediaPipe Face Mesh over REST. |
| [NebulaStream](https://github.com/mxl1qr/NebulaStream) | Next.js, TypeScript, FastAPI, Supabase | Self-hosted media server with synced watch parties and media discovery. |
| [SIRKULA Recommerce](https://github.com/mxl1qr/Online-Shop) | Laravel, PHP, Blade, Tailwind CSS | Circular fashion e-commerce platform for curated 1-of-1 items with member portal, checkout, and admin CMS. |
| [PerpusMini](https://github.com/mxl1qr/Perpustakaan-Laravel) | Laravel 13, Blade, Tailwind CSS, MySQL | School library book management system built for SMKN 40 Jakarta with Breeze auth and CRUD workflows. |

## Stack

- **Systems & embedded:** Rust (`#![no_std]`), AArch64 assembly, QEMU (`raspi3b`, `virt`), UART/USB HID, MQTT 3.1.1
- **Web & backend:** Laravel, PHP, Python (Flask, FastAPI), TypeScript, JavaScript, Next.js, Blade, Tailwind CSS, HTML/CSS
- **Data, ML & tools:** MySQL, Supabase, Docker, DeepFace, MediaPipe, Git, GitHub Actions

## Links

- Portfolio: [malqi.my.id](https://malqi.my.id)
- GitHub: [@mxl1qr](https://github.com/mxl1qr)
