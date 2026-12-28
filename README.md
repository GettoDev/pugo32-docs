# Pugo32

**A virtual game console written in Rust. Work in progress.**

Pugo32 is a complete virtual game console that runs on your PC or in the browser, with no extra hardware required. It has its own processor, 2D and 3D graphics, sound, physics, an optical drive and a video decoder, and boots games from cartridges or discs. You can play existing games or create your own with the included SDK and the Pugo Studio editor. Everything runs deterministically, so the same input always produces the same result.

> This repository contains **documentation and project information only**.
> The source code is private for now. Follow the project page for updates:
> <https://gettodev.github.io/pugo32.html>

## Highlights

- **Virtual hardware**: a full console (CPU, GPU 2D/3D, sound, physics, DMA, memory, optical drive and storage) emulated cycle-accurately.
- **3D graphics**: perspective-correct triangle rasterizer with 24-bit Z-buffer, hardware MVP matrix transforms, textures, Gouraud shading and blends. An HD mode adds 640x480 RGB888 output with a dedicated 2D/3D compositor.
- **Optical drive & video**: an 8x drive reads `.pdisc` game discs (ISO-9660, up to 750 MB), and a hardware MPEG-1 decoder plays video inside the console.
- **RCOP coprocessor**: a dedicated slot for retro CPUs with interchangeable personalities. The 6502 personality already runs NES games; more architectures are planned.
- **Cartridge format `.p32`**: games bundle code, data and assets in a single checksummed file, and declare a Classic or Expanded hardware profile. Games can be written in **Rust, C or Lua**.
- **Full determinism**: identical input always produces identical output: exact savestates and bit-for-bit replays.
- **Savestates & replays**: save the entire console state and resume exactly where you left off; record inputs and play them back (`.pgr` v2/v3).
- **PalugOS**: built-in graphical shell with cartridge launcher, Memory Card management and diagnostics, booted through a real guest BIOS cartridge.
- **Pugo Studio**: scene editor for authoring games visually.

## Hardware at a glance

| Component | Description |
|-----------|-------------|
| CPU | Open RISC-V 32-bit (RV32IMAFC + Zicsr + Zifencei), 133 MHz, custom PugoX-133 instructions, FPU, atomics, deterministic `p_rng` |
| EferveGPU | 2D and 3D chip: 320x240 @ 60 Hz classic mode, 640x480 RGB888 HD mode (Expanded profile), double buffering, hardware sprites (8bpp/4bpp), tile layers, perspective-correct 3D with Z-buffer, MVP transform unit, TATE mode |
| PSound | 32 voices (PCM8/PCM16/ADPCM), 8 FM channels, stereo, echo, 48 kHz, optional OPL2 (AdLib/YM3812) |
| BPU | Physics unit: ballistics, orbits, circle collision, up to 8,192 entities |
| DMA | 4 channels RAM<->VRAM/SOUND/CART, audio priority |
| Optical drive | 8x, `.pdisc` discs (ISO-9660, up to 750 MB), ~1.2 MB/s data reads |
| MPEG-1 | Hardware video decoder |
| RCOP | Retro coprocessor slot with swappable CPU personalities (6502 available, Z80/HuC6280/SM83 planned) |
| Memory | 32 MB RAM, 8 MB VRAM, 8 MB sound RAM, 128 MB cart space, 32 KiB SRAM, 32 MiB Memory Card |

## Ports already running

First-party demos and ports of classic titles (Catacomb 3-D, DOOM, Crash Bandicoot, NES recomps via RCOP, and more) all run on the same virtual hardware.

## Development status

Pugo32 is currently in development. Public launch is planned for **March 2027**.

The current focus is the Expanded hardware profile: the 640x480 HD mode, the 2D/3D compositor, MPEG-1 video playback, and new RCOP coprocessor personalities. A second CPU core was evaluated and postponed until a scene exceeds the current budget. Next comes the Web acceptance work and an Android port evaluation. Pugo Studio keeps growing toward a complete Godot-like editor.

## Links

- Project page: <https://gettodev.github.io/pugo32.html>
- Author: [GettoDev](https://github.com/GettoDev)

© 2026 GettoDev. All rights reserved.
