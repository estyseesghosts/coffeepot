# CTR GPU

The 3DS draws its graphics with a chip licensed from a small company, Digital Media Professionals (DMP): the **[PICA200](../glossary.md#pica200)**. It is a mid-point between the old fixed-function style (fixed circuits for lighting and texture blending) and modern programmable graphics (shaders for geometry). Games feed it lists of commands; it draws up to three images per frame: with the 3D slider off, one top-screen image and one bottom-screen image (two); with 3D on, a left-eye and a right-eye top image plus the bottom image (three). A screen whose contents have not changed does not need to be redrawn.

The effects it can do in hardware — lighting, shadows, procedural textures, subdivision — are described on [GPU shading features](gpu-shading-features.md). The PICA200 only works with [framebuffers](../../glossary.md#framebuffer): there are no hardware sprites or background layers as on the DS. For DS and GBA games, a separate legacy path produces the picture instead (see [displays](display.md)).

## Where it fits

The [ARM11 CPU](cpu.md) builds a **command list** and a **vertex buffer** in [memory](memory.md) and tells the GPU to run it, usually through the `gsp::Gpu` [system service](../software/services.md). The GPU renders into a buffer in [VRAM](../glossary.md#vram) or main memory; the result is then copied into an *LCD framebuffer* that the [display hardware](display.md) scans out. Audio has its own processor ([audio](audio.md)).

## How it works

### The pipeline in plain terms

1. **Commands.** The GPU reads a buffer of register writes. Vertex data can be embedded in the buffer (immediate mode) or, much more efficiently, kept in separate arrays the GPU reads directly — in homebrew usually in the linear part of FCRAM, optionally in VRAM.
2. **Vertex stage.** Small programs ([shaders](../../glossary.md#shader)) transform every corner of every shape. There are four shader processors; one can be turned into a **geometry shader** that creates new shapes from the others' output, which leaves three for vertex work.
3. **Rasteriser.** Shapes are converted to pixels, with culling and clipping.
4. **Fragment stage.** Four texture units fetch textures; six *colour combiners* blend texture, vertex colour and constants in a chain. This stage is **not** programmable; instead DMP added fixed "Maestro" features (per-pixel lighting, shadows, bump mapping, fog, procedural textures).
5. **Post-processing.** Alpha, stencil and depth tests, then blending into the render target, optionally with 2× supersampling anti-aliasing.
6. **Copy-out.** A separate "transfer engine" converts the tiled render target into the linear LCD framebuffer format (and can downscale for anti-aliasing).

### What games must do themselves

The GPU is not stereoscopic-aware. A game renders the top screen twice (slightly shifted cameras), then the bottom screen. Games manage buffer placement in the 6 MB of VRAM themselves; a hardware block that copies data between memories without the CPU doing the copying (**direct memory access**, or **[DMA](../../glossary.md#dma)**) moves data between VRAM and FCRAM. Copetti describes four graphics libraries in the official SDK, from simple to bare-metal: GL (OpenGL ES style, slowest), GD (faster, emits PICA commands), GR (closest to metal) and GX (general GPU management).

## Technical details

### Summary

| Item | Value |
| ---- | ----- |
| Chip | DMP PICA200 ("Maestro-2G" architecture), 268 MHz |
| API compatibility | OpenGL ES 1.1 with extras; some OpenGL ES 2.0 ideas |
| Vertex processors | 4 (3 vertex + 1 "Primitive Engine"/geometry unit when enabled) |
| Shader number format | 24-bit floats (not IEEE 754), 4-component vectors (96 bits) |
| Shader program limits | ≤ 512 instructions, ≤ 128 operand descriptors (3dbrew, Shader Instruction Set: debug information in the `code.bin` of *Ironfall: Invasion* "suggests" these maximums; a single-game inference, not a documented limit) |
| Shader registers | 16 inputs (`v0`–`v15`), 16 outputs, 16 scratch (`r0`–`r15`), 96 float uniforms (`c0`–`c95`), 4 integer and 16 boolean uniforms (per picasso) |
| Vertex output cache | "Sync control" block, 384 bytes (32 × 96-bit vectors, 32 × 12 B = 384) — Copetti's figure; 3dbrew does not state it |
| Texture units | 4: three can do 2D textures; one of those (unit 0 — per fincs's PICA200 RE notes only unit 0 supports shadow textures) also does shadow, cube and projective mapping; the fourth (unit 3) is used only for procedural textures |
| Texture cache | 256 B L1 per unit, 8 KB shared L2 |
| Colour combiners | 6 (each takes 3 inputs: previous combiner, texture unit or constant) |
| Memory | 6 MB VRAM + FCRAM; on-chip DMA between them |
| Bus | Open Core Protocol (**OCP**, a chip-internal bus protocol) on the GPU side, bridged to AXI (the chip-wide bus interconnecting cores and interfaces) |
| Output | 2 × 400×240 (top left/right eye), 1 × 320×240 (bottom); 8-bit-per-channel colour |

> Conflict: Copetti says the shader instruction set is very similar to Microsoft's `vs_2_0`; 3dbrew says it was heavily inspired by `vs_3_0`/Direct3D shader code. Both agree it is Direct3D-shader-like. This page follows 3dbrew's wording for the hardware and uses neither version as a compatibility claim, because the PICA instruction set is documented directly on 3dbrew's Shader Instruction Set page. Unresolved.

> Unknown: the 3dbrew GPU pages and the DMP talk do not say whether any behaviour in them differs on the New 3DS. The only model flag in these sources is bit 2 ("new model") of the hardware-ID external register. Treat the register and pitfall information as measured on an unspecified model, and test on both before relying on a quirk.

### Maestro features (DMP extensions)

| Name | Capability |
| ---- | ---------- |
| Lighting Maestro | Per-fragment lighting through lookup tables; Blinn-Phong, Cook-Torrance, Ward and microfacet-style models. The vertex shader outputs a quaternion describing the surface frame, interpolated across the triangle |
| Shadow Maestro | Hard and soft shadows |
| Figure Maestro | Polygon subdivision (variable-size primitives via the Primitive Engine) |
| Mapping Maestro | Bump mapping and procedural textures (noise generated from a random source plus a colour lookup table, fed to texture unit 3) |
| Particle Maestro | Rendering of gaseous/particle effects |

### Registers

The GPU has two register spaces.

**External registers** (ARM11 physical `0x10400000`, user VA `0x1EF00000`) control basic operation ([full map](gpu-external-registers.md#map)). Key blocks:

| Offset | Block |
| ------ | ----- |
| `0x000` | Hardware ID (bit 2: "new model" per 3dbrew; the source does not say which models set it) |
| `0x010`, `0x020` | Memory fill units **PSC0**/**PSC1** (hardware blocks that fill a memory range with a value, like `memset`; see [memory fill](gpu-external-registers.md#memory-fill)): start/end address ≫ 3, fill value, control bit 0 start/busy, 1 finished, 8–9 width 16/24/32-bit; VRAM only |
| `0x030` | VRAM bank control |
| `0x034` | GPU busy flags (bit 26 PSC0, 27 PSC1, 30 PPF (the transfer-engine block whose completion libctru reports as the display-transfer-finished event; see [transfer engine](gpu-external-registers.md#transfer-engine)), 31 P3D) |
| `0x0C0` | Backlight control |
| `0x400`, `0x500` | Display controller registers for the top/bottom LCD ([PDC](../glossary.md#pdc)) |
| `0xC00` | Transfer engine (DisplayTransfer, TextureCopy, tiled↔linear conversion with box-filter downscale) |
| `0x1000–0x1C00` | Window onto the internal registers |
| `0x18E0` | Command-list processor "P3D" (size ≫ 3, address ≫ 3, bit 0 start) |

**Internal registers** (`GPUREG_*`, `0x000–0x2FF`) are written through the command list, not directly. They are grouped:

| Range | Group |
| ----- | ----- |
| `0x000–0x03F` | Miscellaneous (e.g. `GPUREG_FINALIZE`) |
| `0x040–0x07F` | Rasterizer (face culling, viewport, clipping) |
| `0x080–0x0FF` | Texturing |
| `0x100–0x13F` | Framebuffer |
| `0x140–0x1FF` | Fragment lighting |
| `0x200–0x27F` | Geometry pipeline (attribute buffers, draw commands) |
| `0x280–0x2DF` | Shader processors |

Field-level tables for both spaces are on [GPU internal registers](gpu-internal-registers.md) and [GPU external registers](gpu-external-registers.md). Draws use `GPUREG_DRAWARRAYS` or `GPUREG_DRAWELEMENTS`.

**Fixed vertex attributes.** An attribute that is constant for a whole draw call needs no array or uniform: set its bit in the fixed-attribute mask of `GPUREG_ATTRIBBUFFERS_FORMAT_HIGH`, make sure no vertex array is configured for it (an array always overrides the fixed value, whatever the bit says), and still count it in the "active attributes" field of the same register. Then write the attribute index to `GPUREG_FIXEDATTRIB_INDEX` and the value as one packed float24 4-tuple to the three `GPUREG_FIXEDATTRIB_DATA` registers. The value is always a 4-component float vector; the configured attribute type is ignored `[reverse-engineered: 3dbrew GPU/Programming Guide]`.

**Immediate mode.** Small draws (UI quads, debug lines) can put vertices directly into the command list. Set the number of attributes per vertex in `GPUREG_VSH_NUM_ATTR` (every vertex-loader register is ignored), set up the pipeline as for a normal draw, but instead of writing `DRAWARRAYS`/`DRAWELEMENTS` write `0xF` to `GPUREG_FIXEDATTRIB_INDEX` and then stream attributes to `GPUREG_FIXEDATTRIB_DATA`, one 3-word write per attribute and all attributes of a vertex in order. Each complete set of attributes submits a vertex; drawing proceeds as vertices are supplied, with primitive assembly determined by the selected topology. Finish with the same writes used after a normal draw. With strips or fans, write `GPUREG_RESTART_PRIMITIVE` before or while drawing to end the previous strip. `citro3d`'s version is `C3D_ImmDrawBegin`/`C3D_ImmSendAttrib`/`C3D_ImmDrawEnd` ([API page](../engineering/citro3d-fixed-function-api.md#render-targets-and-immediate-mode)).

**Draw sequence (official SDK).** 3dbrew's Programming Guide lists 18 writes across 17 numbered rows for the SDK's GL layer around a `DRAWELEMENTS` (row 0 and rows 3-17 contain one write each; row 1-2 contains two `GEOSTAGE_CONFIG2` writes); the order and its conflict with citro3d's own sequence are on the [command pipeline page](../engineering/PICA200/pica200-command-pipeline.md#what-a-draw-call-writes). Briefly, in order: `GEOSTAGE_CONFIG`, two `GEOSTAGE_CONFIG2` writes, two `PRIMITIVE_CONFIG` writes, `RESTART_PRIMITIVE`, a `GEOSTAGE_CONFIG2` write with function indicator = 0, `INDEXBUFFER_CONFIG`, `NUMVERTICES`, `START_DRAW_FUNC0` = drawing, the `DRAWELEMENTS` trigger, `START_DRAW_FUNC0` = configuration, `VTX_FUNC`, `FRAMEBUFFER_FLUSH`, then clears of `GEOSTAGE_CONFIG`, `GEOSTAGE_CONFIG2`, `PRIMITIVE_CONFIG` and `VSH_ENTRYPOINT`.

**Primitive Engine.** One of the four vertex processors is the Primitive Engine (PE), which provides the geometry-shader stage and variable-size primitives. Variable-size primitives are implemented by prefixing each per-primitive run of indices in an index array with its size, which subdivision schemes (Catmull-Clark, Loop) use. How the feature is switched on is unknown, and the PE's full function is not reverse-engineered `[reverse-engineered: 3dbrew GPU/Primitive Engine]`. The registers `GPUREG_GSH_MISC0` (`0x252`) and `GPUREG_GSH_MISC1` (`0x254`), `GEOSTAGE_CONFIG` bit 31 and `GPUREG_GSH_INPUTBUFFER_CONFIG` bits 8-15 mark a "reserved geometry-shader subdivision" in use (type 2 Loop, 3 Catmull-Clark), and `GSH_MISC0 = 0x01004302` marks the particle system `[reverse-engineered: 3dbrew GPU/Internal Registers]`.

### Design notes from DMP

DMP's CEDEC 2012 talk gives the reasoning: the PICA200 was announced in 2006 as a low-power core; reconfigurable fixed-function fragment hardware runs the effects in 1–4 cycles per fragment (tens of cycles on a Shader Model 3.0-class programmable unit), and the whole chip uses deep pipelining and fine-grained clock gating to save power. Its geometry stage caches processed vertices in a *secondary vertex cache* that also allows variable-size primitives for subdivision. A lower-end version, the "PICA200 Lite", appeared in a compact camera (the 4Gamer report names the Olympus Tough TG-1). The geometry unit cannot read textures, so displacement mapping is impossible `[documented: DMP CEDEC 2012 talk]`. Details: [shading features](gpu-shading-features.md).

### Known pitfalls

- Vertex attributes are read aligned to their element size, and padding attributes (component type > 11) are always aligned to 4 bytes. The stride passed to the GPU is the *unaligned* size, and the stride in `GPUREG_ATTRIBBUFFERi_CONFIG2` must exactly equal the real vertex size (use padding attributes) or the GPU hangs or draws nothing.
- Output map registers (`GPUREG_SH_OUTMAP_O*`) consume slots only for outputs enabled in `GPUREG_SH_OUTMAP_MASK`; `GPUREG_SH_OUTMAP_TOTAL` is the number of consecutive slots used. Example: `TOTAL = 2`, `MASK = 0x11` (o0 and o4), `O0 = 0x03020100` (position xyzw), `O1 = 0x0B0A0908` (colour rgba) ([semantics table](gpu-internal-registers.md#shader-output-semantics)).
- Texture unit 1 (`TEXUNIT1`): per 3dbrew's Pitfalls page, binding an L4-format (4-bit, probably any 4-bit format) texture located in **VRAM** can make the GPU unstable (freezing after a random time). If the texture is 8×16 or larger the display also shows corrupt visuals until reboot, even in other software. It was not seen with other texture units or with FCRAM textures. `[reverse-engineered]` in one 3dbrew author's account: consistent reproduction in a real application (swapping L4/L8 textures), then loss of reproduction after rewriting the test program months later. 3dbrew marks it as needing further investigation, so treat the conditions as unconfirmed.
- Two consecutive `MOVA` (address-register) instructions freeze the GPU; a `NOP` between them (or reordering) avoids it.
- Every shader output component that is configured must be written exactly once, or the GPU freezes.
- After changing a shader program, the attribute-buffer and vertex-input registers must be configured again, and a draw-elements sequence must end with two dummy writes to `GPUREG_PRIMITIVE_CONFIG`, otherwise the GPU can crash (fincs's notes report the crash; citro3d's `DrawElements` makes the two writes — see [shading features](gpu-shading-features.md#behaviours-and-quirks-found-while-reverse-engineering)).

### Rasterisation behaviour measured on hardware

From [PICA Lab](../benchmarks/pica-lab/README.md) (one Old 3DS, firmware 023A0000, runs 003-017 with harness v0.3-v0.6, 2026-11; new to the wiki, the 3dbrew pages do not describe these). All of it is `[measured]` on that one console, with a 256x256 RGBA8 offscreen target, citro3d's tilted orthographic projection, and depth, blending and texturing off. These are image results, which the harness reads back only after the GPU has finished; they do not depend on the timing fault fixed in PICA Lab v0.7. The captures of run 015 are [published](../benchmarks/pica-lab/README.md#published-captures) so each item can be checked pixel by pixel.

- **Pixel centres, no coarse snap.** Coverage in 1/64-pixel translation sweeps matches an exact pixel-centre rasteriser, and so do 1/256-pixel sweeps in 21 windows around predicted transitions. The earlier "1/4-pixel snap grid" idea was retracted. Quantisation finer than 1/256 pixel is not ruled out.
- **Deterministic.** All 753 captures of runs 015, 016 and 017 are byte-identical; forward and reverse sweep order give identical images; shared-edge triangle fans (including slanted edges, 40 additive-coverage cases) have no gaps or overlaps.
- **Tie rule (pixel centre exactly on an edge).** Not "ties outside". Keyed on the edge's inward normal (in program coordinates, independent of vertex order and winding): a tie pixel is covered iff ny>0, or ny==0 and nx<0. The rule was fitted to runs 009-012, which had no data for normals (-,0), (0,-) and (+,+); it predicted those three, and runs 015-017 then measured them as predicted ((-,0) 256 covered / 0 not, (0,-) 0 / 192, (+,+) 128 / 0). All eight normal classes now have data and none is mixed. Not yet checked on a second console, a New 3DS, another firmware, another render-target size or format, or against an emulator.
- **Readback layout.** With citro3d's tilted ortho projection, program x is the framebuffer's raw row and program y its raw column, so the raw word index of program pixel (x, y) is `x*256+y`; words are `0xRRGGBBAA` (R byte at `raw[i*4+3]`). Checked with an asymmetric right triangle (96-pixel x leg along raw rows 80-175, 128-pixel y leg along raw columns 48-174, no flip).
- **TEV and blend** matched the expected arithmetic to about 1 LSB (red steps by 8 per step in the constant-multiplier test); not yet compared with an emulator.
- **Registers.** `GSPGPU_ReadHWRegs` is readable from homebrew. GSP HWID read `0x00010002` and busy register `0x80000000`; meaning of both unknown.

GPU *timing* figures from the same project (triangle and fill cost, the P3D anomaly) are provisional until PICA Lab v0.7 re-runs them; see [performance](../engineering/performance.md#reliability-of-gpu-timers-measured).

## Homebrew notes

Homebrew normally uses `citro3d` (state-tracking wrapper; the call-to-register mapping for lighting, fog and render state is on [citro3d fixed-function API](../engineering/citro3d-fixed-function-api.md)) and `citro2d`, with shaders written in `picasso` assembly ([picasso and citro3d](../homebrew/picasso-and-citro3d.md), [development workflow](../homebrew/development-workflow.md)). How to use it efficiently — frame structure, draw-call costs, batching, texture formats, combiner recipes, stereo — is on [GPU rendering](../engineering/PICA200/gpu-rendering.md); measuring GPU time and diagnosing hangs on [performance](../engineering/performance.md) and [debugging](../engineering/debugging.md#gpu-hangs). The [`3ds-examples` repository](../homebrew/3ds-examples.md) contains ready GPU samples (cube map, fragment lighting, geometry shader, loop subdivision, procedural texture, toon shading, normal mapping, particles, stereoscopic 2D, wide mode 3D and more). Emulator work needs the register-level pages on 3dbrew.

## Open questions

- Primitive Engine and variable-size primitives are only partly reverse-engineered; how they are enabled is unknown.
- Sub-1/256-pixel vertex quantisation is untested, and the rasteriser tie rule has been measured on one Old 3DS only ([PICA Lab state log](../benchmarks/pica-lab/STATE-LOG-2026-11-13.md)). A second console, a New 3DS and a full-screen target would show whether it generalises.
- Unknown registers in the external map ("writes `0x22221200` on init", etc.) are undocumented.

## Sources

- 3dbrew subpages: [External Registers](https://www.3dbrew.org/wiki/GPU/External_Registers), [Internal Registers](https://www.3dbrew.org/wiki/GPU/Internal_Registers), [Programming Guide](https://www.3dbrew.org/wiki/GPU/Programming_Guide), [Pitfalls](https://www.3dbrew.org/wiki/GPU/Pitfalls), [Primitive Engine](https://www.3dbrew.org/wiki/GPU/Primitive_Engine), [Shader Instruction Set](https://www.3dbrew.org/wiki/GPU/Shader_Instruction_Set), [Fragment Lighting](https://www.3dbrew.org/wiki/GPU/Fragment_Lighting), [Procedural Texture Generation](https://www.3dbrew.org/wiki/GPU/Procedural_Texture_Generation) — registers, shaders, lighting, pitfalls.
- [3dbrew: Hardware](https://www.3dbrew.org/wiki/Hardware) — chip identification and Maestro feature list.
- [4Gamer.net: CEDEC 2012 PICA200 report](https://www.4gamer.net/games/017/G001762/20120822007/) — DMP's design rationale, cycle counts, secondary vertex cache, power saving (Japanese).
- [PICA Lab](../benchmarks/pica-lab/README.md) — this wiki's own real-hardware rasteriser, blend and (provisional) timing measurements, Old 3DS, with published captures.
- [picasso manual](https://github.com/devkitPro/picasso) — shader register file and caveats.
- [fincs, "Random PICA200 RE Notes"](https://gist.github.com/fincs/543f7e1375815f495f10020a053f14e9) — texture-unit restrictions and other quirks.
- [Rodrigo Copetti, Nintendo 3DS Architecture: Graphics](https://www.copetti.org/writings/consoles/nintendo-3ds/) — pipeline walk-through, cache and combiner counts, SDK graphics layers.
