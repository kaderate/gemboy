# Architecture

Technical notes on how Gemboy is put together. For installing and running it, see the
[README](README.md).

## Overview

`Engine` (`lib/engine.rb`) owns every component and drives the loop: `cpu.step` executes one
instruction and returns the number of T-cycles it took, which is then handed to `ppu.tick` and
`apu.tick` (as dots, halved in CGB double speed — see `SpeedShift` below). Everything else
follows from that single number.

```
┌───────────────────────────────────────────────────────────────────────┐
│                              Engine                                   │
│                                                                       │
│   Emulation thread                                 Main thread (SDL)  │
│   ┌──────────────┐                                 ┌────────────────┐ │
│   │  CPU (SM83)  │  cycles                         │     Screen     │ │
│   │              ├──────────┐                      │  window, input │ │
│   └──────┬───────┘          │                      │   stats overlay│ │
│          │ read/write       ▼                      └───────▲────────┘ │
│          │           ┌─────────────┐  frame                │          │
│          │           │     PPU     ├────────► render_queue ┘          │
│          │           └──────┬──────┘                                  │
│          ▼                  │ VRAM/OAM                                │
│   ┌─────────────────────────┴───────────────────┐                     │
│   │                    MMU                      │                     │
│   │  WRAM · VRAM · OAM · I/O · HRAM · joypad    │                     │
│   └──────┬──────────────────────────────┬───────┘                     │
│          │ 0x0000-0x7FFF, 0xA000-0xBFFF │ audio registers             │
│          ▼                              ▼                             │
│   ┌─────────────┐                ┌─────────────┐  samples             │
│   │     MBC     │                │     APU     ├────────► audio_queue │
│   │ ROM/RAM     │                │  4 channels │              │       │
│   │ banking,    │                └─────────────┘              ▼       │
│   │ .sav        │                                    ┌────────────────┐│
│   └─────────────┘                                    │  AudioSampler  ││
│                                                      │  (audio thread)││
│                                                      └────────────────┘│
└───────────────────────────────────────────────────────────────────────┘
```

`Motherboard` (`lib/motherboard.rb`) does the assembly: it picks the model, builds the MMU/CPU/DMA/PPU/APU
and closes the reference graph. The MMU holds the PPU, APU and DMA while all three hold it back, so
the wiring can only happen after construction (the `attach_*` calls) — keeping it in one place is
what stops the SDL engine, the headless test runner (`test_roms/support/rom_test_runner.rb`) and the
profiling harness (`profiling/utils.rb`) from drifting onto subtly different machines. `Engine` then
only owns the loop, the threads and the SDL side.

Three threads, communicating only through `Thread::Queue`:

| Thread | Role |
|---|---|
| Main | SDL event loop and drawing. SDL requires the window to live on the main thread, so `Engine#start` ends with `screen.show`, which never returns. |
| Emulation | CPU/PPU/APU stepping, pushes finished frames on `render_queue`. |
| Audio | `AudioSampler` drains `audio_queue` and feeds the SDL audio device. |

## Components

### CPU — `lib/cpu.rb`, `lib/cpu/`

Sharp **SM83**, often described as a Z80 relative: it shares part of the instruction encoding
but has no IX/IY registers, no alternate register set, and different flag semantics.

- 8-bit registers `A F B C D E H L`, paired as `AF BC DE HL`, plus `PC` and `SP`.
- Flags: `Z` (zero), `N` (subtract), `H` (half-carry), `C` (carry) in the high nibble of `F`.
- Dispatch through `OPCODE_DISPATCH` (`lib/cpu/opcode_dispatch.rb`), a 256-entry table of method
  symbols resolved once at construction. `lib/cpu.rb` keeps only the execution core (`step`,
  interrupt/timer dispatch, `CALL`/`RET` plumbing); the opcode handlers themselves are modules
  mixed into `CPU`, split by instruction family under `lib/cpu/opcodes/` (`loads`, `alu`,
  `control_flow`, `cb`) plus `lib/cpu/register_accessors.rb` and `lib/cpu/disassembler.rb`
  (debug-only opcode naming).
- `HALT`, `STOP` and interrupt dispatch are handled in `process_interrupts`.

There is no boot ROM: execution starts directly at `0x0100` with the register state the DMG or
CGB boot ROM would have left behind (`lib/boot_values.rb`, selected by `ModelSelector`).

`ModelSelector` (`lib/model_selector.rb`) picks DMG or CGB from the cartridge's CGB flag
(`$0143`) and the `--cgb` CLI flag (forces CGB on a "dual-compatible" cartridge). `model.cgb?`
gates every CGB-only register and behavior; DMG mode is otherwise unaffected by the CGB code
paths existing alongside it. Double speed (`KEY1`, armed by writing `$FF4D` then executing
`STOP`) is handled by `SpeedShift` (`lib/speed_shift.rb`); `Engine` converts CPU T-cycles to PPU
dots via `t_cycles >> speed_shift.shift`, and `Timer` watches one DIV bit higher (`Timer#apply_speed!`)
so the APU frame sequencer stays at the same real rate regardless of CPU speed.

### MMU — `lib/mmu.rb`

Maps the address space and owns everything that is not the cartridge.

| Range | Contents |
|---|---|
| `0x0000-0x3FFF` | ROM bank 0 (fixed, but see MBC1 advanced banking) |
| `0x4000-0x7FFF` | Switchable ROM bank |
| `0x8000-0x9FFF` | VRAM — tile data and tile maps (2 banks in CGB, switched by `VBK`) |
| `0xA000-0xBFFF` | Cartridge RAM, when the cartridge has any |
| `0xC000-0xDFFF` | WRAM — `0xC000-0xCFFF` fixed, `0xD000-0xDFFF` banked 1-7 in CGB (`SVBK`) |
| `0xE000-0xFDFF` | Echo RAM (unmapped here) |
| `0xFE00-0xFE9F` | OAM, 40 sprite entries |
| `0xFF00-0xFF7F` | I/O registers |
| `0xFF80-0xFFFE` | HRAM |
| `0xFFFF` | `IE`, interrupt enable |

Reads and writes are routed by the high byte through a precomputed lookup table rather than a
chain of range comparisons. VRAM and OAM accessibility follows the PPU mode, which is why
`MMU#set_accessible_memory` exists.

`MMU::Debug#debug_read` (`lib/mmu/debug.rb`) answers what's actually stored at an address,
bypassing the VRAM/OAM accessibility gate `#read` respects — the same bypass
`Debug::Probes::PPUProbe` already used privately for tiles, exposed generally for tools that want
the real value regardless of timing.

Two entry points, deliberately different: `MMU.from_cartridge` builds the machine as it would
be after the boot ROM (I/O registers seeded from `lib/boot_values.rb`), while `MMU.new` leaves
a neutral state and is what the specs use.

### MBC — `lib/mbc/`

`MBC.build` picks an implementation from the cartridge header:

| Type | Class | Notes |
|---|---|---|
| ROM only | `NullMBC` | External RAM enabled from the start when present, since no enable sequence exists |
| MBC1 | `MBC1` | 5-bit bank register, 2-bit secondary register, simple/advanced banking modes, bank-0 quirk |
| MBC2 | `MBC2` | 4-bit bank register, bit 8 of the address picks RAM enable or bank select, 512×4-bit built-in RAM |
| MBC3 | `MBC3` | 7-bit bank register plus a real time clock (latching, day counter, halt flag) |
| MBC5 | `MBC5` | 9-bit bank register split across two ranges, no bank-0 quirk |

Anything else raises `RomLoader::UnsupportedCartridgeType` at load time rather than failing
obscurely later. Battery-backed cartridges persist their RAM to a `.sav` next to the ROM
(`lib/mbc/external_ram.rb`).

### PPU — `lib/ppu.rb`

Scanline-based renderer driven by the same cycle count as the CPU.

- 160×144 pixels — 4 shades of green in DMG, RGB555 (32768 colors, 8 BG + 8 OBJ palettes of 4
  colors each) in CGB. 154 scanlines per frame (144 visible plus 10 of VBlank), 456 T-cycles per
  scanline, 70224 per frame.
- Mode cycle per visible line: mode 2 (OAM scan, 80 cycles) → mode 3 (pixel transfer, 172) →
  mode 0 (HBlank, 204), then mode 1 (VBlank) for lines 144-153.
- Pixels are produced one dot at a time during mode 3; tile and sprite lookups are cached per
  column and invalidated by a VRAM version counter.
- `LY`/`LYC` comparison is edge-triggered, not level-triggered — a handler rewriting `LYC`
  before its `RETI` would otherwise re-arm the same interrupt.
- `LCDC` can be memoised for a whole tick, `STAT` cannot: the PPU rewrites `STAT` mid-tick, so
  a cached copy is already stale when the interrupt checks read it back.
- With `LCDC` bit 7 cleared the PPU is frozen: `LY` forced to 0, no interrupts, VRAM and OAM
  freely accessible. Games rely on this while bulk-loading VRAM.
- Per-dot pixel compositing lives in `PPU::DotDrawer` (`lib/ppu/dot_drawer/`), split into
  `Base`/`DMG`/`CGB` and picked once at construction (`DotDrawer.for_model`) rather than
  branching per pixel. CGB adds per-tile attributes (bank, flip, palette, BG-to-OBJ priority)
  read from VRAM bank 1 at the same address as the tile index in bank 0, and resolves color
  through `PPU::CGBPalette` (`BCPS/BCPD`, `OCPS/OCPD`) instead of the DMG `BGP/OBP0/OBP1`
  monochrome palettes. Sprite priority ordering (`SpriteScanner`) follows `OPRI` (`$FF6C`):
  DMG-style (smallest X wins, OAM index breaks ties) or CGB-style (OAM index only).
- `DMA` (`lib/dma.rb`) implements GDMA (instant) and HDMA (16 bytes per HBlank, driven by a
  `PPU#handle_mode_change` hook) VRAM transfers (`HDMA1-5`, CGB only). The OAM DMA at `$FF46`
  (both DMG and CGB) stays a simplified instant copy in `MMU#execute_dma`.

### APU — `lib/apu.rb`, `lib/apu/`

Four channels — two pulse (the first with frequency sweep), one wave, one noise (LFSR) —
mixed to stereo. The frame sequencer is clocked by a falling edge on `DIV` (bit 12, or bit 13 in
CGB double speed — `Timer#apply_speed!`), not by the APU itself, so turning the APU off and on
does not restart it from a clean slate. `NR51` routes each channel
to left/right, `NR50` applies the master volume, and a per-side high-pass filter mimics the
DMG capacitor.

### Screen — `lib/screen.rb`

SDL2 through `sdl2-bindings` (Fiddle, no compiled extension). The window is the 160×144
framebuffer at 2× scale plus a 30px border used for two text overlays (emulation speed / FPS,
audio buffer depth). `SDL_RenderPresent` is bound as a blocking function so it releases the
GVL while waiting for vsync.

### Motherboard — `lib/motherboard.rb`

Struct holding `cpu, ppu, apu, mmu, dma, model` — the wiring hub `Motherboard.build` assembles
from a cartridge, and the one object that fully determines a run.

`#dump` / `.load` round-trip the whole struct through `Marshal`, in memory (a `String`, not a
file — callers write it out themselves if they want persistence). Two fields don't survive
`Marshal` on their own: `CPU#@opcode_handlers` (bound `Method` objects, rebuilt via
`CPU#build_opcodes`) and `APU#@audio_queue` (a `Thread::Queue`, replaced with a fresh one) — both
nil'd out around the dump and restored/rebuilt around the load.

`#run_steps(count)` steps `count` *instructions* and returns the T-cycles consumed — it is not
cycle-accurate-targeted. `#run_cycles(target_cycles)` builds a cycle target on top of it, calling
`#run_steps` in small chunks until at least `target_cycles` T-cycles have passed (bounded
overshoot, never undershoot); conflating the two — passing a cycle count where an instruction
count is expected — is a real bug class, so a caller wanting "N frames" should reach for
`#run_cycles`/`Driver#advance_frames`, not `#run_steps`.

### Driver — `lib/driver.rb`

Headless driving surface over a `Motherboard`: press/release/tap buttons (via `FakeKeys`,
`lib/fake_keys.rb` — a `KeyState` stand-in with no SDL dependency), advance by cycles or frames,
read memory, export the framebuffer, snapshot/restore. `Driver.build` wires everything from a
ROM path; `Driver.new`/`.restore` wrap an already-built or reloaded `Motherboard` directly, still
reachable through `#motherboard` for anything the driver API doesn't cover.

## Key design decisions

**Cycles as the single source of truth.** No component owns a clock; they all consume the
T-cycles returned by `cpu.step`. Timing bugs therefore show up as wrong cycle counts in one
place rather than as drift between independent clocks.

**Threads split by blocking behaviour.** SDL's event loop and audio device both block; the
emulation must not. Queues are the only shared state, and the emulation thread yields once per
frame (`Thread.pass`) so a CPU-heavy ROM cannot starve the display.

## Performance

Ruby is not the obvious choice for an emulator, so a few things matter:

- YJIT is enabled programmatically at startup (`lib/emugb.rb`); it is worth roughly a factor
  of two here.
- Hot paths avoid allocation: preallocated arrays and structs, palettes and tile columns
  cached, sentinel values chosen so types stay monomorphic for YJIT.
- `PPU#tick` has a fast path for ticks that cannot cross a mode boundary.
- Target is 4.194304 MHz (about 59.7 frames per second); `SpeedLimiter` throttles the
  emulation thread and the current ratio is shown in the top overlay.

Profiling:

```bash
ruby profiling/run_profiling.rb <stackprof|vernier> <rom>  # warmed-up loop under a profiler
ruby profiling/read_profiling.rb <stackprof|vernier>       # top 25 self-time offenders
```
