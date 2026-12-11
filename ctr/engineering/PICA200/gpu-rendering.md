# GPU rendering with citro3d: a practical guide

This page is a cookbook for drawing with the 3DS's **[PICA200](../../glossary.md#pica200)** GPU through **citro3d**, the standard homebrew GPU library: how a frame is put together, what each draw call really costs, how to batch, how to set up textures and the colour combiners, how to handle the stereoscopic and wide screen modes, and what the hardware simply cannot do. It assumes you have built one of the `3ds-examples` GPU samples.

Per-call details for lighting, fog, procedural textures, gas and render state are on [citro3d fixed-function API](../citro3d-fixed-function-api.md); the choice between rendering strategies (retained or immediate, batching, specialised commands, effect reformulation) is on [renderer architecture](renderer-architecture.md). Background lives elsewhere: the pipeline and registers on [GPU](../../hardware/gpu.md), lighting/procedural textures on [GPU shading features](../../hardware/gpu-shading-features.md), the shader assembler and library overview on [picasso and citro3d](../../homebrew/picasso-and-citro3d.md), and buffer placement and flushing on [memory and cache](../memory-and-cache.md).

## Before you start

- Checked against citro3d 1.7.1, citro2d 1.7.0, libctru 2.7.1, picasso 2.7.2, tex3ds 2.3.0 and the `3ds-examples` repository (January 2026). Code fragments use real API names from those versions; they are fragments, not complete programs, and have not been timed on hardware.

## Anatomy of a frame

The minimal program (`graphics/gpu/simple_tri`) shows the order of operations:

```c
gfxInitDefault();                                  // LCD framebuffers (linear memory)
C3D_Init(C3D_DEFAULT_CMDBUF_SIZE);                 // command buffer, 0x40000 bytes

// Render target: note 240×400 — the top LCD is a portrait panel turned sideways.
C3D_RenderTarget *top = C3D_RenderTargetCreate(240, 400, GPU_RB_RGBA8, GPU_RB_DEPTH24_STENCIL8);
C3D_RenderTargetSetOutput(top, GFX_TOP, GFX_LEFT, DISPLAY_TRANSFER_FLAGS);
// DISPLAY_TRANSFER_FLAGS in the examples: RGBA8 in, RGB8 out, no flip, not tiled, no scaling

/* once: load shader (DVLB_ParseFile on the .shbin), shaderProgramInit/SetVsh, C3D_BindProgram,
   describe vertex attributes (C3D_GetAttrInfo / AttrInfo_AddLoader),
   point at vertex buffers (C3D_GetBufInfo / BufInfo_Add), configure combiners (C3D_GetTexEnv) */

while (aptMainLoop()) {
    hidScanInput();
    update();                                       // outside the frame: overlaps with GPU work
    C3D_FrameBegin(C3D_FRAME_SYNCDRAW);
        C3D_RenderTargetClear(top, C3D_CLEAR_ALL, 0x68B0D8FF, 0);
        C3D_FrameDrawOn(top);
        C3D_FVUnifMtx4x4(GPU_VERTEX_SHADER, uLoc_projection, &projection);
        C3D_DrawArrays(GPU_TRIANGLES, 0, vertex_count);
    C3D_FrameEnd(0);
}
C3D_Fini();
gfxExit();
```

What happens underneath [documented: citro3d `renderqueue.c`, `base.c`, `framebuffer.c`]:

1. `C3D_FrameBegin` waits for the previous frame's GPU work, then starts recording into the command buffer.
2. `C3D_RenderTargetClear` queues a hardware memory fill (`GX_MemoryFill`) of the colour and depth buffers.
3. Each draw call writes the *changed* GPU state plus the draw command into the command buffer.
4. `C3D_FrameEnd` closes the command list, (by default) flushes the linear heap from the CPU cache, queues a display transfer from each used render target to its screen's LCD framebuffer, and starts the queue. The buffers are swapped when the queue finishes.

The render target is **tiled** (8×8 blocks, [glossary](../../../glossary.md#tiling)) and in VRAM; the LCD framebuffer is linear and in FCRAM. The display transfer converts between them, can drop alpha (RGBA8 → RGB8 in the examples) and can downscale 2×1 or 2×2 for anti-aliasing (`GX_TRANSFER_SCALING`), so rendering at 480×800 and downscaling 2×2 gives supersampled anti-aliasing at four times the fill cost.

For projection matrices, citro3d provides "tilt" variants (`Mtx_OrthoTilt`, `Mtx_PerspTilt`, `Mtx_PerspStereoTilt`) that include the 90° rotation, so you can think in landscape 400×240 coordinates.

## What a draw call costs

A citro3d draw is not free even if the GPU is idle. Calling `C3D_DrawArrays`, `C3D_DrawElements` or `C3D_ImmDrawBegin` first runs `C3Di_UpdateContext`, which writes every piece of state marked dirty since the last draw into the command buffer [documented: citro3d `base.c`]. Costs that follow:

| Action | What citro3d emits | Advice |
| ------ | ------------------ | ------ |
| `C3D_TexBind(unit, tex)` | Marks the unit dirty **even when `tex` is already bound**; the next draw rewrites the unit's texture registers *and requests a texture-cache clear* | Keep your own "currently bound" record and skip redundant binds; sort draws by texture |
| `C3D_FrameDrawOn` to a different target after drawing | A framebuffer flush and early-depth clear, then the new target's setup | Draw everything for one target before switching |
| Changing the shader program (`C3D_BindProgram`) | Reconfigures the shader units, attribute and buffer setup | Group draws by shader |
| Uniform updates | Only dirty uniform ranges are uploaded, at draw time | Upload a matrix once per object, not per triangle |
| Combiner (`C3D_TexEnv*`), depth/blend/alpha (`C3D_DepthTest`, `C3D_AlphaBlend`, `C3D_AlphaTest`, …) | Only the changed stages/state | Cheap per change; still group by material |
| The draw itself | Primitive config, vertex count, offset, kick | Fewer, larger draws |

`[measured]` on an Old 3DS (2011 unit, system 11.17.0-50U, Luma3DS 13.0.2, citro3d 1.7.1; [`drawbench`](../../benchmarks/README.md#drawbench), 1000 4x4-pixel quads per frame, two sessions differing by at most 0.012 ms; **New 3DS:** this standalone table was not run there, but the later suite sweep below was run on a New 2DS XL at the default 268 MHz clock). CPU time per frame for recording plus `C3D_FrameEnd`, and the difference from one `C3D_DrawArrays` call per quad:

| Variant (1000 quads) | CPU time per frame | Extra per quad | Command buffer per quad |
| -------------------- | ------------------ | -------------- | ----------------------- |
| One draw call for all quads | 0.21 ms | | |
| One draw call per quad | 9.91 ms | 9.7 µs | about 88 bytes |
| Plus a uniform update before each draw | 11.12 ms | +1.2 µs | +32 bytes |
| Plus `C3D_TexBind` of the same texture | 12.00 ms | +2.1 µs | +56 bytes |
| Plus alternating between two combiner setups | 10.84 ms | +0.9 µs | +24 bytes |
| Plus alternating between two textures | 11.98 ms | +2.1 µs | +56 bytes |

So a separate draw costs about 9.7 µs of CPU, about 2,600 cycles, and 1000 of them use 60% of a 16.7 ms frame before the game does anything else. Each state change on top is 1-2 µs, a tenth of the draw itself. A redundant texture bind costs as much as a real texture swap. The GPU side stays small: 1.0 ms for the batched frame (most of it the display transfer) and 1.3-1.55 ms for the per-quad variants. That settles the order of the advice in the table above: **batching is the large win** (about 47 times for these quads), skipping redundant binds and uniform updates is worth only a few microseconds each. The cost is linear in the draw count: a later sweep (3 sessions) over 125, 250, 500, 1000, 2000 and 4096 quads gives 1.42, 9.81 and 39.5 ms per frame at 125, 1000 and 4096 per-quad draws (about 9.6-9.8 µs per draw plus a fixed 0.2 ms), while the batched variant stays at 0.21 ms from 125 to 4096 quads. About 1,700 separate draws fill a 16.7 ms frame. On a New 2DS XL at the default 268 MHz clock every variant is within 1% of the Old 3DS ([suite runs](../../benchmarks/README.md#suite-runs-old-3ds-and-new-3ds)); the cost is the CPU clock, not the model. 4x4 quads were used, so the figure for larger quads or other shaders is not established.

The practical rule: **one draw per material, not per object**. Put many objects that share a texture, shader and combiner setup into the same vertex buffer and draw them with one call. The CPU cost of a thousand tiny draws (10 ms on an Old 3DS, above) is far larger than the GPU cost of drawing the triangles. Use the [performance](../performance.md#a-frame-level-breakdown) breakdown to see where your frame goes.

### Vertex data

- Up to **12 attributes** per vertex (`AttrInfo_AddLoader` returns -1 beyond that) and up to 12 buffer configurations (`C3D_BufInfo`) [documented: `attribs.c`, `buffers.h`].
- Attribute component types are `GPU_BYTE`, `GPU_UNSIGNED_BYTE`, `GPU_SHORT` and `GPU_FLOAT`. Bytes and shorts arrive in the shader as numbers you scale with a uniform: a 16-bit position plus a scale/offset uniform, a byte normal and byte colours can make a vertex a third the size of an all-float one. Fewer bytes means less CPU writing (for dynamic data) and less memory traffic for the GPU.
- The two bits next to the type in each attribute's format nibble hold the component count minus one, not a bit width, even though 3dbrew labels them 8/16/24/32 bits ([conflict and resolution](pica200-command-pipeline.md#technical-details)).
- The buffer stride must exactly equal the real vertex size, including padding — otherwise the GPU hangs ([GPU pitfalls](../../hardware/gpu.md#known-pitfalls)).
- **Fixed attributes** (`AttrInfo_AddFixed` + `C3D_FixedAttribSet`) supply a value that is constant for a draw (a tint colour, a normal) without storing it per vertex.
- **Indexed drawing** (`C3D_DrawElements` with 8- or 16-bit indices in linear memory) avoids transforming shared vertices twice and shrinks meshes; it does not reduce the per-draw cost above.
- **Immediate mode** (`C3D_ImmDrawBegin`, `C3D_ImmSendAttrib`, `C3D_ImmDrawEnd`) writes vertices into the command buffer itself — fine for a few debug quads, wasteful for real geometry because every attribute costs a command word on the CPU.
- Static meshes: build once into linear memory at load time. Dynamic geometry: write it after `C3D_FrameBegin` returns, or double-buffer it ([memory and cache](../memory-and-cache.md#buffer-lifetime)).

### Do work in the vertex shader

The vertex shader units do 4-wide math on 24-bit floats in parallel with the CPU. Transforming vertices on the CPU and uploading screen positions every frame wastes the 268 MHz CPU on what the GPU does for free; upload object-space vertices once and pass the matrix as a uniform. A geometry shader can expand one point into a quad (sprites, particles — see `graphics/gpu/geoshader`, `particles`, `gpusprites`), trading vertex-buffer size for shader time.

### Measured GPU cost of triangles and fill (superseded v0.3-v0.6 figures, one configuration)

From [PICA Lab](../../benchmarks/pica-lab/README.md), one Old 3DS, firmware 023A0000, CFW unknown `[measured]`, **superseded**: these are v0.3-v0.6 P3D times, read with the harness's pre-v0.7 synchronisation, which did not check that a sample belonged to its frame ([timer caveats](../performance.md#reliability-of-gpu-timers-measured); PICA Lab `STATE-LOG-2026-11-13.md` marks the v0.6 timing superseded). They are historical observations pending a corrected rerun; v0.7, which fixes the synchronisation, has not run on hardware (PICA Lab README). Medians within ±2 µs over runs 003-005.

The configuration is narrow, and the figures describe only it: a 256x256 RGBA8 offscreen target, a 9-instruction vertex shader (a 4x4 position transform and a colour pass-through), float positions only (12-byte vertices) with the colour as a fixed attribute, white through one combiner stage (`GPU_REPLACE`), no texture, depth test off, blending off (`GPU_ONE`, `GPU_ZERO`), no stereo, non-overlapping 9x9-pixel right triangles or full-target quads.

| Workload | P3D |
| -------- | --- |
| 192 / 768 / 3072 triangles (9x9 px) | 92 / 422 / 1746 µs |
| 1 / 16 full-target quads (65,536 px each) | 301 µs / 5.06 ms |

The superseded estimate in that configuration was about 0.575 µs per 9x9-pixel triangle, and about 4.8 ns per pixel for full-target quads (equivalent to roughly 207 Mpixel/s). **This is not a general PICA200 fill rate.** Texturing, blending, depth and stencil tests, more combiner stages, other colour formats and a full-screen target were not measured, and each may change it. Triangle cost is not simply per-triangle either: 3-4 pixel-leg triangles measured about 0.14 µs each and 47.6 ns per pixel, falling to 4.4 ns per pixel at 64-pixel legs, and a linear `p3d = c + a*tris + b*pixels` fit (runs 009-011, reproduced in 015) left residuals up to ±100 µs. The split of the 0.575 µs into fill and setup is an estimate.

## Textures

- Dimensions are powers of two from 8 to 1024 per side ([picasso and citro3d](../../homebrew/picasso-and-citro3d.md#citro3d-gpu-library)); data is stored **tiled** in 8×8 blocks, not in rows — use `tex3ds` to convert at build time ([asset pipeline](asset-pipeline.md)).
- Load `.t3x` files with `Tex3DS_TextureImport` (from memory), `Tex3DS_TextureImportStdio` or `Tex3DS_TextureImportFD` (from a file); the last argument chooses VRAM instead of linear memory. For atlases, `Tex3DS_GetSubTexture` returns per-image coordinates.
- Pick the smallest format that looks right: RGB565 for opaque art, RGBA5551 for cut-out sprites, RGBA4 for soft alpha, LA8/L8/A8/LA4/L4/A4 for masks, fonts and lightmaps, **ETC1/ETC1A4** (compressed, 4 or 8 bits per pixel) for photographic and large textures. RGBA8 is eight times the memory and bandwidth of a 4-bit ETC1 texture (32 bits per pixel against 4). ETC1 is lossy: not for pixel art.
- Mipmaps (`tex3ds -m`, `C3D_TexInitMipmap`) cost a third more memory but reduce texture-cache misses for minified textures.
- Three units sample ordinary textures (units 0–2); unit 0 also does cube, shadow and projection textures; unit 3 is procedural ([GPU](../../hardware/gpu.md#summary)).

## Colour combiners (TEV) recipes

The fragment stage has six combiner stages ([glossary](../../glossary.md#tev)). Each takes up to three sources (`GPU_PRIMARY_COLOR` = interpolated vertex colour, `GPU_TEXTURE0..3`, `GPU_CONSTANT`, `GPU_PREVIOUS`, `GPU_PREVIOUS_BUFFER`, fragment-lighting outputs), applies operand selectors and one function, for RGB and alpha separately [documented: libctru `gpu/enums.h`, citro3d `texenv.h`].

```c
C3D_TexEnv *env = C3D_GetTexEnv(0);
C3D_TexEnvInit(env);

/* Textured and tinted by vertex colour: tex0 × primary */
C3D_TexEnvSrc(env, C3D_Both, GPU_TEXTURE0, GPU_PRIMARY_COLOR, 0);
C3D_TexEnvFunc(env, C3D_Both, GPU_MODULATE);

/* Flat colour from a constant (e.g. a fade overlay): */
C3D_TexEnvSrc(env, C3D_Both, GPU_CONSTANT, 0, 0);
C3D_TexEnvFunc(env, C3D_Both, GPU_REPLACE);
C3D_TexEnvColor(env, 0x80000000);      // ABGR: half-transparent black

/* Blend two textures by the second texture's alpha: */
C3D_TexEnvSrc(env, C3D_Both, GPU_TEXTURE1, GPU_TEXTURE0, GPU_TEXTURE1);
C3D_TexEnvOpAlpha(env, GPU_TEVOP_A_SRC_ALPHA, GPU_TEVOP_A_SRC_ALPHA, GPU_TEVOP_A_SRC_ALPHA);
C3D_TexEnvFunc(env, C3D_RGB, GPU_INTERPOLATE);   // src0 * src2 + src1 * (1 - src2)
```

Unused stages must pass the previous result through; `C3D_TexEnvInit` sets a stage to "replace with previous". Other functions include `GPU_ADD`, `GPU_ADD_SIGNED`, `GPU_SUBTRACT`, `GPU_DOT3_RGB`/`GPU_DOT3_RGBA`, `GPU_MULTIPLY_ADD` and `GPU_ADD_MULTIPLY`. Use `C3D_AlphaTest` to discard transparent texels of cut-out sprites (cheaper than blending and needs no back-to-front sort), and `C3D_AlphaBlend` for real translucency.

## 2D games: citro2d

citro2d sits on citro3d and batches sprites, images, text and shapes: `C2D_Init(C2D_DEFAULT_MAX_OBJECTS)` (4096), `C2D_Prepare()`, `C2D_CreateScreenTarget(GFX_TOP, GFX_LEFT)`, then per frame `C2D_SceneBegin(target)` and `C2D_Draw*` calls between `C3D_FrameBegin`/`C3D_FrameEnd`; sprite sheets come from `tex3ds` atlas files (`.t3s` → `.t3x`, loaded with `C2D_SpriteSheetLoad`) [documented: citro2d `base.h`, `3ds-examples/graphics/printing`, `graphics/gpu/gpusprites`]. citro2d collects quads in a vertex/index buffer and submits them with one `C3D_DrawElements` per run; a run ends when the texture, blend mode, fade/tint or view transform changes, or at `C2D_Flush`, `C2D_TargetClear` and frame end [documented: citro2d `source/base.c`]. So **put sprites that are drawn together in the same atlas** and draw them consecutively. The buffer holds the `maxObjects` given to `C2D_Init` for the whole frame; once it is full, further draw calls return `false` and draw nothing — size it for your worst frame. You can mix citro2d and your own citro3d drawing on the same target (`composite_scene` example); call `C2D_Prepare()` again after changing citro3d state yourself.

## Stereoscopic 3D and wide mode

- Enable with `gfxSet3D(true)`, create a second top render target for `GFX_RIGHT`, and render the scene once per eye with opposite camera offsets (`Mtx_PerspStereoTilt` takes the interocular distance). Read the slider each frame with `osGet3DSliderState()`.
- When the slider is at zero, **skip the right eye**: the `composite_scene` example does exactly this, and citro3d then presents the top screen in 2D (it only swaps in stereo when a right-eye target was used that frame) [documented: example, `renderqueue.c`]. That halves top-screen GPU work for players who play in 2D.
- Stereo doubles the top screen's fill cost and VRAM for render targets. Budget it from the start.
- **Wide mode** (`gfxSetWide(true)`) drives the top LCD at 800×240 with non-square pixels — sharper 2D, at twice the fill. It is mutually exclusive with stereo and **does not work on the Nintendo 2DS** (**New 3DS:** it does work on the New Nintendo 2DS XL) [documented: libctru `gfx.h`]. See the `wide_mode_3d` example.

## What the PICA200 cannot do

Plan around these instead of discovering them late:

- **No programmable fragment shaders.** Per-pixel effects are built from the six combiner stages, lighting LUTs, fog and procedural textures ([shading features](../../hardware/gpu-shading-features.md)). A desktop pixel shader must be redesigned, not ported.
- **No palette lookup in hardware.** A texel cannot index another texture. Expand palettised art to direct-colour texture formats when the art or the palette changes, and cache the result.
- **No instancing, no compute.** Batch geometry yourself; use the geometry shader for simple expansion.
- **Small VRAM.** 6 MB holds render targets and a few textures; most textures live in linear FCRAM.
- **24-bit floats in shaders.** Large world coordinates lose precision; keep coordinates relative to the camera or object.

### Render-target memory budget

Work out the VRAM bill before choosing resolutions. The numbers below are plain arithmetic from the formats (4 bytes per pixel for `GPU_RB_RGBA8` and for `GPU_RB_DEPTH24_STENCIL8`), not measurements:

| Target | Colour RGBA8 | Depth24/stencil8 | Total |
| ------ | ------------ | ---------------- | ----- |
| Top, one eye, 400x240 | 384,000 B | 384,000 B | 768,000 B |
| Top, both eyes | 768,000 B | 768,000 B | 1,536,000 B |
| Bottom, 320x240 | 307,200 B | 307,200 B | 614,400 B |
| Top 2x2 supersampled (800x480), one eye | 1,536,000 B | 1,536,000 B | 3,072,000 B |

> Unknown: whether the stereo and render-target budget figures below were checked on an Old 3DS or a New 3DS; they come from libctru/citro3d source and format sizes, not a run. A VRAM allocation test on each model would settle it.

VRAM is 6 MiB = 6,291,456 bytes, so a stereo top plus a bottom target (about 2.15 MB) leaves room for textures, while a supersampled top plus bottom (about 3.7 MB) leaves much less, and both eyes supersampled do not fit with a bottom target. A 16-bit colour format (`GPU_RB_RGB565`, `GPU_RB_RGBA5551`, `GPU_RB_RGBA4`) halves the colour column. Whether 6 MiB is split in two banks that constrain placement is covered on [memory](../../hardware/memory.md); how `C3D_RenderTargetCreate` places the buffers is in Technical details below.

### 16-bit or 24-bit depth

The table above assumes the examples' `GPU_RB_DEPTH24_STENCIL8`. citro2d's `C2D_CreateScreenTarget` instead creates a 16-bit depth buffer with no stencil ([2D rendering](rendering-2d.md#2-screens-coordinates-and-depth)), and the [2D tile renderer](2d-tile-renderer.md) passes `GPU_RB_DEPTH16`. The difference by arithmetic (2 bytes versus 4 bytes per pixel, formats from libctru `gpu/enums.h` and `framebuffer.c`; not a measurement):

| Depth format | Bytes per pixel | 400x240 | 320x240 | Distinct depth values |
| ------------ | --------------- | ------- | ------- | --------------------- |
| `GPU_RB_DEPTH16` | 2 | 192,000 B | 153,600 B | 65,536 (2^16) |
| `GPU_RB_DEPTH24` | 3 | 288,000 B | 230,400 B | 16,777,216 (2^24) |
| `GPU_RB_DEPTH24_STENCIL8` | 4 | 384,000 B | 307,200 B | 16,777,216 plus an 8-bit stencil |

So a top-screen RGBA8 target with 16-bit depth is 576,000 B instead of 768,000 B (192,000 B saved per eye), and depth clears and reads move half as many bytes. Choose 16-bit depth for 2D layers and shallow scenes where depth only orders layers and ties are acceptable; choose 24-bit for 3D scenes with a deep range, where fewer than 65,536 levels across the range may make nearby surfaces tie (z-fighting). Whether the memory saving or the cheaper depth traffic changes frame time is not measured `[hypothesis]`. Shadow maps need the 24-bit-plus-8 layout described on [shading features](../../hardware/gpu-shading-features.md#shadows).

## Render to texture

`C3D_RenderTargetCreateFromTex(&tex, GPU_TEXFACE_2D, 0, depthFmt)` makes a texture a render target, for shadows, reflections, post-processing or a 2D layer you redraw only when it changes. A static background or UI that is redrawn into a texture once and then drawn as one quad per frame saves both CPU and GPU time [documented API; benefit depends on the scene]. Do not sample a texture in the same pass that renders into it.

## Comparing rendering strategies

The same scene can be built several ways. Each row is a strategy; the cost columns say where the CPU or GPU pays. Nothing in the table is measured; the mechanisms are read from citro3d `9f21cf7` and the open question is the size of each difference. [Renderer architecture](renderer-architecture.md) is the decision guide, with evidence labels and the planned measurements.

| Strategy | CPU work per frame | GPU / memory cost | Fails when |
| -------- | ------------------ | ----------------- | ---------- |
| Immediate (`C3D_Imm*`) | One command word per attribute written into the command buffer | Command buffer grows with vertex count | Anything beyond debug shapes |
| Dynamic buffer, one draw per object | Vertex writes plus a draw and any dirty state per object | Buffer ring or double buffer | Many small objects |
| Batched dynamic buffer, one draw per material | Vertex writes, sort by material | One draw per material | Translucent sorting conflicts with batching |
| Retained geometry, uniform-driven | Uniform updates, one draw per material | Persistent linear/VRAM buffers | Geometry changes often |
| citro2d sprites | Quads collected into a buffer, one draw per run | Atlas textures | Many texture or blend changes break runs |
| Specialised compact commands | Fixed loops writing precomputed register words | Same as retained | You must own state and correctness ([warnings](renderer-architecture.md#warnings-for-bypassing-citro3d)) |

To compare two strategies on the same scene, record for each: draw calls per frame, command-buffer use (`C3D_GetCmdBufUsage`), CPU recording time (`C3D_GetProcessingTime`), `C3D_FrameEnd` time, GPU time (`C3D_GetDrawingTime`) and time blocked in `C3D_FrameBegin`, on an Old 3DS first. The planned experiments are G1 to G6 in [renderer architecture](renderer-architecture.md#planned-gpu-workload-characterisation-benchmarks); [`drawbench`](../../benchmarks/README.md#drawbench) already covers part of G1.

## Lessons from ported games

- **Render in the panel's native orientation.** The 3DS screens are physically 240 wide by 400 tall, rotated from how games think of them; OpenLara and SRB2 3DS render into 240x400 targets (and SRB2 into a 240x800 wide target) with a rotated viewport path `[documented]` (`OpenLara` `src/gapi/c3d.h`; `srb2_3ds` `src/nds/r_nds3d.c` lines 188-190; [OpenLara](../case-studies/case-study-openlara-3ds.md), [SRB2](../case-studies/case-study-srb2-3ds.md)).
- **Make render-target format a setting.** SRB2 offers RGBA8 or RGB565 targets, and its comment records the trade: RGB565 halves colour-write bandwidth but can expose small mismatches between adjacent regions `[documented]`. No speed result is stated.
- **Cache textures with ageing and precache at level start.** SRB2 keeps 2,048 texture entries with ageing, and stops precaching when free linear heap is low `[documented]`.
- **Alias depth buffers.** OpenLara allocates a single aliased depth buffer group shared by its targets `[documented]` (`MAX_DEPTH_ALIAS_GROUPS 1`).
- **Stereo and wide mode are runtime choices.** SRB2 recreates its render targets only between frames when 3D or wide mode changes; the Sonic CD port offers stereo only in its GPU build `[documented]`/`[reported]`. See [stereo engineering](stereo-engineering.md).
- **Pick one fixed output size and build around it.** Quake2CTR, Vril, Sonic CD, SRB2 and OpenLara all fix 400x240; DXX uses 320x240 (80% of the top screen's pixels) `[documented]`.

## Technical details

- `C3D_DEFAULT_CMDBUF_SIZE` = `0x40000` bytes (256 KiB) in linear memory; pass a larger size to `C3D_Init` for heavy frames.
- Render target creation: colour buffer from `vramAlloc`; depth buffer from the opposite VRAM bank if possible, else the same bank.
- `C3D_FrameEnd` presents targets in index order 2, 1, 0 (bottom, top-right, top-left) and only those drawn to during the frame.
- Texture unit configuration writes set bit 16 of `GPUREG_TEXUNIT_CONFIG` to clear the texture cache whenever any texture binding was marked dirty.
- `C3D_RenderTargetClear` → `C3D_FrameBufClear` → `GX_MemoryFill` on colour and depth buffers (the PSC0/PSC1 fill units).

- Colour-buffer pixel sizes written by `C3Di_FrameBufBind`: 4 bytes for RGBA8, 3 for RGB8, 2 for the 16-bit formats; depth buffers 2, 3 or 4 bytes (`framebuffer.c`). The register encoding is on [GPU internal registers](../../hardware/gpu-internal-registers.md#framebuffer-gas-and-shadow-registers-0x100-0x130).
- Indexed drawing only saves vertex bytes when many triangles share *identical* post-transform vertices (same position, texture coordinates, colour and material). A port that had to expand each triangle with per-corner data found `C3D_DrawElements` copied as many vertex bytes as `C3D_DrawArrays` plus the index bytes `[hypothesis]`: not independently measured; settle it with `drawbench` on an Old 3DS and a New 3DS.

## Pitfalls

- **Forgetting the 240×400 orientation** or using non-tilt matrices: the picture appears rotated.
- **Clearing with the wrong colour format**: the clear colour is packed as RGBA (`0xRRGGBBAA`) for an RGBA8 target.
- **Binding the same texture before every draw** (common in naïve sprite loops): extra state writes and texture-cache clears every draw.
- **Alpha blending without sorting**: translucent geometry must be drawn back to front after the opaque geometry.
- **Assuming an emulator's tolerance**: a configuration that renders in an emulator can still hang a real GPU ([debugging](../debugging.md#gpu-hangs)).

## Open questions

- Draw-call CPU cost in citro3d per state change: measured on an Old 3DS and a New 2DS XL at 268 MHz over 125-4096 quads ([above](#what-a-draw-call-costs)); **New 3DS at 804 MHz:** not measured, and the dependence on quad size and shader is not established.
- Fill-rate figures for RGBA8 vs RGB565 targets and for each texture format, with and without the texture cache warm. The only hardware fill figure so far is the untextured, unblended [PICA Lab estimate](#measured-gpu-cost-of-triangles-and-fill-superseded-v03-v06-figures-one-configuration), pending its v0.7 re-run.
- Whether placing static textures in VRAM gives a measurable speed-up over linear FCRAM for typical scenes.

## Sources

- [citro3d](https://github.com/devkitPro/citro3d) — `source/base.c` (`C3Di_UpdateContext`), `source/renderqueue.c`, `source/texture.c` (`C3D_TexBind`), `source/attribs.c`, `include/c3d/*.h`.
- [citro2d](https://github.com/devkitPro/citro2d) — `include/c2d/base.h` (init, scene API), `source/base.c` (batch flushing, buffer-full behaviour).
- [libctru](https://github.com/devkitPro/libctru) — `gfx.h` (stereo, wide mode restrictions), `gpu/enums.h` (attribute formats, combiner sources and functions).
- [3ds-examples](https://github.com/devkitPro/3ds-examples) — `graphics/gpu/simple_tri`, `textured_cube`, `composite_scene` (stereo, slider, citro2d mixing), `wide_mode_3d`, `gpusprites`, `geoshader`, `particles`.
- [Renderer architecture](renderer-architecture.md) — decision guide built on the mechanisms above.
- [3dbrew: GPU](https://www.3dbrew.org/wiki/GPU) — hardware limits referenced from the GPU page.
