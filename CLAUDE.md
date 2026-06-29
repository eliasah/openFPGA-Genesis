# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A port of the [fpgagen](https://github.com/Torlus/fpgagen) Sega Genesis/Mega Drive FPGA core for the [Analogue Pocket](https://www.analogue.co/pocket) handheld. The core targets a Cyclone V FPGA (`5CEBA4F23C8`) and is built using Intel Quartus Prime.

This is an FPGA project — there is no software build system (no Makefile, npm, cargo, etc.). Building requires Quartus Prime IDE (version 21.1.1 Lite Edition or compatible).

## Building

Open `src/fpga/ap_core.qpf` in Quartus Prime and run a full compilation (`Processing → Start Compilation`). The compiled bitstream lands at `src/fpga/output_files/ap_core.rbf`.

To produce the deployable bitstream for the Pocket, run `run.bat` from `src/fpga/output_files/`:

```bat
reverse_bits.exe ap_core.rbf bitstream.rbf_r
copy /y bitstream.rbf_r ..\..\..\dist\Cores\ericlewis.Genesis\bitstream.rbf_r
```

This reverses the bit order (required by the Pocket's APF framework) and copies the result into `dist/`.

## Deploying to Hardware

Copy the contents of `dist/` to the SD card root of the Analogue Pocket:
- `dist/Cores/ericlewis.Genesis/` — core JSON metadata + bitstream
- `dist/Platforms/` — platform definition and splash image

ROM files (`.md`, `.bin`, `.gen`, `.smd`) are loaded via the APF data slot at address `0x10000000`. Save files (`.sav`) use address `0x60000000`.

## Architecture

### Layer 1 — APF Platform (`src/fpga/apf/`)

Analogue Pocket Framework boilerplate. `apf_top.v` is the true FPGA top-level and instantiates `core_top`. It owns all physical pin assignments (defined in `ap_core.qsf`), the SPI bridge to the Pocket's ARM processor, video/audio output paths, and the `build_id_gen.tcl` pre-flow script.

### Layer 2 — Core Top (`src/fpga/core/core_top.sv`)

The main integration module. Responsibilities:
- Drives the APF bridge state machine via `core_bridge_cmd.v` (handles ROM loading, save state protocol, inter-processor communication)
- Exposes the user-facing settings mapped to bridge addresses (region, CPU turbo, multitap, lightgun, composite blend, FM chip selection, audio filter, etc.) — see `interact.json` for the address map
- Instantiates `system.sv` and wires it to SDRAM, I2S audio (`sound_i2s.sv`), and controller inputs
- Contains `data_loader.sv` / `data_unloader.sv` for DMA of ROM/save data over the APF bridge

### Layer 3 — Genesis System (`src/fpga/core/rtl/system.sv`)

Top-level of the Genesis hardware emulation. Integrates all subsystems:

| Module | Description |
|---|---|
| `FX68K/fx68k.sv` | 68000 CPU (main CPU) |
| `T80/T80s.vhd` | Z80 CPU (sound CPU) |
| `vdp.vhd` + `vdp_common.vhd` | Video Display Processor |
| `jt12/jt12.qip` | YM2612/YM3438 FM synthesis (Jotego) |
| `jt89/jt89.qip` | SN76489 PSG (Jotego) |
| `SVP/SVP.vhd` | Sega Virtua Processor (SVP chip for Virtua Racing) |
| `sdram.sv` | SDRAM controller (used for cartridge ROM) |
| `gen_io.sv` | Controller I/O (3-button / 6-button / M30) |
| `multitap.sv` + `teamplayer.sv` | Multitap / Team Player adapters |
| `lightgun.sv` | Menacer light gun support |
| `cofi.sv` | Composite blending filter (by Kitrinx) |
| `cheatcodes.sv` | Game Genie / Pro Action Replay cheat codes |
| `EEPROM_STM95.sv` | Serial EEPROM save support (some cartridges) |
| `audio_iir_filter.v` + `genesis_lpf.v` | Audio low-pass filtering (Model 1 / Model 2 / Minimal) |

### Memory Map (bridge addresses in `core_top.sv`)

| Address | Setting |
|---|---|
| `0x00000000` | Multitap enable |
| `0x00000010` | Corrected aspect ratio |
| `0x00000020` | Composite blend mode |
| `0x00000030` | High sprite limit |
| `0x00000040` | FM enable |
| `0x00000050` | PSG enable |
| `0x00000060` | HiFi PCM enable |
| `0x00000070` | Reset core (action) |
| `0x00000080` | M30 controllers |
| `0x00000100–0x00000108` | Lightgun settings |
| `0x00A00000` | FM chip select (YM2612 / YM3438) |
| `0x00C00000` | CPU turbo |
| `0x00E00000` | Region (Japan / US / Europe) |
| `0x00F00000` | Audio filter model |

## Key Constraints

- No PAL support.
- The cart slot pins are unused (ROM is loaded over APF bridge / SDRAM); all `cart_tran_*` signals are tristated in `core_top.sv`.
- CRAM0, CRAM1, and SRAM are also unused and tied off; only DRAM (SDRAM) is active.
- The project has SignalTap configured (`core/stp1.stp`); this is a debug/logic-analyzer file and should not affect synthesis correctness but will increase compile time if enabled.
- `SMART_RECOMPILE ON` in the QSF means Quartus may skip re-synthesis when only timing-unrelated files change — force a full recompile when in doubt.
