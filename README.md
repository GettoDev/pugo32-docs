# Pugo32

**A virtual game console written in Rust. Work in progress.**

Pugo32 is a complete virtual game console that runs on your PC or in the browser, with no extra hardware required. It has its own processor, graphics, sound and physics, and boots games from cartridges. You can play existing games or create your own with the included SDK and the Pugo Studio editor. Everything runs deterministically, so the same input always produces the same result.

> This repository contains **documentation and project information only**.
> The source code is private for now. Follow the project page for updates:
> <https://gettodev.github.io/pugo32.html>

## Highlights

- **Virtual hardware**: a full console (CPU, GPU, sound, physics, DMA, memory and storage) emulated cycle-accurately.
- **Cartridge format `.p32`**: games bundle code, data and assets in a single checksummed file. Games can be written in **Rust, C or Lua**.
- **Full determinism**: identical input always produces identical output: exact savestates and bit-for-bit replays.
- **Savestates & replays**: save the entire console state and resume exactly where you left off; record inputs and play them back.
- **PalugOS**: built-in graphical shell with cartridge launcher, Memory Card management and diagnostics, booted through a real guest BIOS cartridge.
- **Pugo Studio**: scene editor for authoring games visually.

## Hardware at a glance

| Component | Description |
|-----------|-------------|
| CPU | Open RISC-V 32-bit (RV32IMAFC + Zicsr + Zifencei), 133 MHz, custom PugoX-133 instructions, FPU, atomics, deterministic `p_rng` |
| EferveGPU | 2D chip, 320x240 @ 60 Hz, double buffering, hardware sprites (8bpp/4bpp), tile layers, TATE mode |
| PSound | 32 voices (PCM8/PCM16/ADPCM), 8 FM channels, stereo, echo, 48 kHz, optional OPL2 (AdLib/YM3812) |
| BPU | Physics unit: ballistics, orbits, circle collision, up to 8,192 entities |
| DMA | 4 channels RAM<->VRAM/SOUND/CART, 512-byte blocks, audio priority |
| Memory | 32 MB RAM, 8 MB VRAM, 8 MB sound RAM, 128 MB cart space, 32 KiB SRAM, 32 MiB Memory Card |

## Ports already running

Catacomb 3-D, DOOM (with OPL2 music), l'Abbaye des Morts, Manic Miner, Vector Race and more, all running on the same virtual hardware.

## Development status

The project is in active development. The current focus is the web version (browser testing, local saves with IndexedDB, portable savestates), followed by an Android port evaluation. Pugo Studio keeps growing toward a complete Godot-like editor.

## Links

- Project page: <https://gettodev.github.io/pugo32.html>
- Author: [GettoDev](https://github.com/GettoDev)

© 2026 GettoDev. All rights reserved.
