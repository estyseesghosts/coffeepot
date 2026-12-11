# CTR glossary

Terms specific to the Nintendo 3DS family. General terms live in [the global glossary](../glossary.md). Each entry points at the canonical page for the full story.

<a name="ctr"></a>

### CTR
Nintendo's internal codename for the Nintendo 3DS family, used here as this platform's directory name and adjective (CTR CPU, CTR OS). See [CTR overview](index.md).

<a name="old-new-3ds"></a>

### Old 3DS and New 3DS
Community shorthand used throughout this wiki. **Old 3DS** means the Nintendo 3DS models sold from 2011 before the 2014 revision; **New 3DS** means the revised models sold from 2014, which have more cores, more memory and a faster mode; the longer box names for the larger-screen variants are not used as labels here. Unmarked statements describe the Old 3DS; New 3DS facts appear as **New 3DS:** notes. See [CTR models](hardware/models.md).

<a name="arm11"></a>

### ARM11
The 32-bit [ARM](../glossary.md#arm) processor architecture running 3DS games and apps (a dual-core MPCore; **New 3DS:** quad-core). See [CTR CPU](hardware/cpu.md).

<a name="mpcore"></a>

### MPCore
ARM's multi-core packaging of the ARM11: several "MP11" cores plus a shared cache-coherency unit, interrupt controller and per-core timers. See [CTR CPU](hardware/cpu.md).

<a name="arm9"></a>

### ARM9
The older 32-bit [ARM](../glossary.md#arm) processor used in the 3DS as a separate system/security processor, also providing Nintendo DS backwards compatibility. See [CTR CPU](hardware/cpu.md).

<a name="arm7"></a>

### ARM7
The Game Boy Advance–era ARM processor, kept for DS/DSi/GBA backwards compatibility and switched off in normal 3DS mode. See [CTR CPU](hardware/cpu.md).

<a name="appcore-syscore"></a>

### Appcore and syscore
The names for the first two ARM11 cores. The **appcore** runs the game; the **syscore** runs system services and can lend part of its time to the game. See [CTR OS](software/os.md).

<a name="pica200"></a>

### PICA200
The graphics chip family used by the 3DS (a DMP design). Fixed-function hardware with some programmable stages, driving the stereoscopic display. See [CTR GPU](hardware/gpu.md).

<a name="fcram"></a>

### FCRAM
"Fast Cycle RAM": the 3DS's main memory (128 MB; **New 3DS:** 256 MB). See [CTR memory](hardware/memory.md).

<a name="vram"></a>

### VRAM
The 6 MB of fast memory inside the [SoC](../glossary.md#soc), used mainly by the GPU. See [CTR memory](hardware/memory.md).

<a name="axi-wram"></a>

### AXI WRAM
512 KB of fast on-chip memory attached to the ARM11 over the AXI bus; the ARM11 kernel lives here. See [CTR memory](hardware/memory.md).

<a name="csnd"></a>

### CSND
The Nintendo DS–style sound hardware (32 channels) kept in the 3DS for backwards compatibility. See [CTR audio](hardware/audio.md).

<a name="lgyfb"></a>

### LgyFb
"Legacy framebuffer": the block that receives DS/GBA screen output and passes it on for display. See [CTR displays](hardware/display.md).

<a name="pdc"></a>

### PDC
The "primitive display controller" registers that time and feed each LCD. See [CTR displays](hardware/display.md).

<a name="pxi"></a>

### PXI
The FIFO message channel between the ARM11 and ARM9. See [CTR OS](software/os.md).

<a name="firm"></a>

### FIRM
The 3DS family name for versioned [firmware](../glossary.md#firmware) partitions loaded at boot. See [CTR firmware](software/firmware.md).

<a name="firm-types"></a>

### NATIVE_FIRM, TWL_FIRM, AGB_FIRM, SAFE_MODE_FIRM
The four firmware images: normal 3DS mode, DS/DSi mode, GBA mode and the maintenance/updater mode. See [CTR firmware](software/firmware.md).

<a name="boot9-boot11"></a>

### Boot9 and Boot11
The unchangeable boot ROMs of the ARM9 and ARM11. See [CTR boot process](software/boot-process.md).

<a name="kernel9-11"></a>

### Kernel9, Process9, Kernel11
The ARM9 kernel, the single ARM9 userland process that does storage and cryptography, and the ARM11 kernel. See [CTR OS](software/os.md).

<a name="horizon"></a>

### Horizon
Nintendo's OS name; for the 3DS see [CTR OS](software/os.md). The global glossary entry covers both consoles: [Horizon](../glossary.md#horizon).

<a name="svc"></a>

### SVC
"Supervisor call": the 3DS's [system call](../glossary.md#syscall) instruction. See [CTR kernel](software/kernel.md).

<a name="service"></a>

### Service
A system [process](../glossary.md#process) that answers requests from other processes by name (for example `fs:USER`). See [CTR services](software/services.md).

<a name="title"></a>

### Title
3DS unit of installable software (a game, system module, DLC or update) identified by a 64-bit title ID. See [CTR titles](software/titles.md).

<a name="tmd-ticket"></a>

### TMD and ticket
The **title metadata** lists a title's contents and hashes; the **ticket** carries the (encrypted) key and the right to use it. See [CTR titles](software/titles.md).

<a name="containers"></a>

### NCSD, NCCH, CCI, CIA
The container formats for firmware/NAND/cartridges (NCSD), executable or data packages (NCCH), cartridge images (CCI) and installable packages (CIA). See [CTR file formats](software/file-formats.md).

<a name="3dsx"></a>

### 3DSX and SMDH
The homebrew executable format and its icon/title metadata file. See [CTR development workflow](homebrew/development-workflow.md).

<a name="dev-unit"></a>

### Dev unit
Nintendo's non-retail development hardware and its extra software. See [CTR development units](software/dev-unit-software.md).

<a name="emunand"></a>

### emuNAND
A copy of the system's internal storage kept on the SD card so custom firmware can boot a separate system install. See [CTR custom firmware](homebrew/custom-firmware.md).

<a name="primary-secondary"></a>

### Primary and secondary exploit
A **primary** (entry-point) exploit works on an untouched console; a **secondary** exploit needs an earlier one to install it first. See [CTR exploits](homebrew/exploits.md).

<a name="sighax"></a>

### Sighax
A flaw in the boot ROM's signature check that lets anyone craft a firmware the console accepts as genuine. See [boot9strap](homebrew/boot9strap.md).

<a name="boot9strap"></a>

### boot9strap
The standard bootloader built on [sighax](#sighax) that runs custom code with full privileges at startup. See [boot9strap](homebrew/boot9strap.md).

<a name="luma3ds"></a>

### Luma3DS
The most widely used 3DS custom firmware. See [Luma3DS](homebrew/luma3ds.md) and [CTR custom firmware](homebrew/custom-firmware.md).

<a name="rosalina"></a>

### Rosalina
Luma3DS's overlay menu and system module: screenshots, screen filters, cheats, a debugger, and a loader for `.3dsx` apps. See [Luma3DS](homebrew/luma3ds.md).

<a name="layeredfs-3gx"></a>

### LayeredFS and 3GX
Luma3DS game-modding features: **LayeredFS** replaces a game's files by redirecting paths to the SD card; **3GX** is the game-plugin format. See [Luma3DS](homebrew/luma3ds.md).

<a name="cro"></a>

### CRO, CRS, CRR
Dynamic code modules (`.cro`), the static module's symbol file (`.crs`) and the module verification list (`.crr`), loaded by the RO service. See [CTR dynamic modules](software/cro-modules.md).

<a name="cec"></a>

### CEC / StreetPass
The system module that carries StreetPass messages between consoles through per-game mailboxes. See [StreetPass (CEC)](software/streetpass-cec.md).

<a name="qtm"></a>

### QTM
**New 3DS only:** the service that tracks the viewer's head and positions the 3D screen's parallax barrier. See [CTR displays](hardware/display.md).

<a name="linear-heap"></a>

### Linear heap
Physically contiguous process memory (the "LINEAR" region) used for buffers the GPU, DSP or DMA must read. See [CTR memory](hardware/memory.md) and [libctru](homebrew/libctru.md).

<a name="shbin"></a>

### SHBIN, picasso
`.shbin` is the compiled GPU shader container; **picasso** is the assembler that makes it. See [picasso and citro3d](homebrew/picasso-and-citro3d.md).

<a name="libctru"></a>

### libctru, citro3d
The standard homebrew user library and the GPU wrapper built on it. See [libctru](homebrew/libctru.md) and [picasso and citro3d](homebrew/picasso-and-citro3d.md).

<a name="gsp"></a>

### GSP
The system service (`gsp::Gpu`) through which applications use the GPU: it runs command lists, memory fills and display transfers, swaps the screens' framebuffers and reports completion events. Homebrew reaches it through libctru's `gspgpu` and `gx` functions. See [CTR GPU](hardware/gpu.md) and [performance](engineering/performance.md#per-operation-gpu-times-the-gsp-performance-log).

<a name="tev"></a>

### TEV (texture combiner)
The six fixed-function "texture environment" stages of the PICA200's fragment pipeline. Each stage combines up to three inputs (texture colours, vertex colour, a constant, the previous stage, lighting results) with one function such as multiply or interpolate; they replace programmable pixel shaders. See [GPU rendering](engineering/PICA200/gpu-rendering.md#colour-combiners-tev-recipes).

<a name="hbmenu"></a>

### Homebrew Menu and hb:ldr
The **Homebrew Menu** (`3ds-hbmenu`, file `boot.3dsx`) lists and starts `.3dsx` programs and includes the 3dslink netloader. 3dbrew lists this current devkitPro menu as the **Homebrew Launcher** ("Compatible with Rosalina") and lists the ninjhax 1.x loader separately as "Homebrew Launcher (v1.x)" (discontinued); the latter is the "Homebrew Launcher" the [exploits](homebrew/exploits.md) page means for the 2014 GSPWN-era chain, so the two names are related but not the same program version. **`hb:ldr`** is the Luma3DS loader service that actually loads a 3DSX into a taken-over title's process. See [development workflow](homebrew/development-workflow.md#5-run-it) and [Luma3DS](homebrew/luma3ds.md#homebrew-loading-hbldr).

<a name="3dslink"></a>

### 3dslink
A devkitPro protocol and PC tool that sends a `.3dsx` to the Homebrew Menu over Wi-Fi and can relay the program's text output back to the PC. See [debugging](engineering/debugging.md#logging-over-the-network-3dslink).


<a name="exheader"></a>

### Extended header (exheader)
The part of an executable title (NCCH) that declares what the program may do: its memory mode, CPU cores and clock, thread priority, the system services and filesystem areas it may use, memory mappings and kernel calls. The kernel and loader enforce it. Luma3DS generates one for `.3dsx` homebrew. See [file formats](software/file-formats.md) and [development workflow](homebrew/development-workflow.md#3dsx-versus-cia).

<a name="apt"></a>

### Applet manager (APT)
The system service that tells each running program whether it is in front, suspended, asleep or ordered to close, and that launches applets such as the HOME Menu and the software keyboard. libctru wraps it as `aptMainLoop` and the APT hooks. See [application lifecycle](engineering/application-lifecycle.md).

<a name="fs-archive"></a>

### FS archive
One storage area (SD card, save data, extdata, RomFS) opened through the file service, then mounted by libctru as a device name such as `sdmc:`. See [files and saves](engineering/filesystem-and-saves.md).

<a name="romfs"></a>

### RomFS
The read-only file tree bundled inside a program. A `.3dsx` can embed one, and `romfsMountSelf` mounts it. See [files and saves](engineering/filesystem-and-saves.md).

<a name="save-data"></a>

### Save data
Private per-title storage on an installed title. Changes must be committed explicitly (`ARCHIVE_ACTION_COMMIT_SAVE_DATA`). See [CTR savegames](software/savegames.md) and [files and saves](engineering/filesystem-and-saves.md).

<a name="extdata"></a>

### Extdata
Larger storage that a title creates on the SD card. libctru's stdio layer treats it as read-only. See [files and saves](engineering/filesystem-and-saves.md).

<a name="command-buffer"></a>

### Command buffer
The 64-word per-thread area at TLS offset `0x80` where an IPC request is written and the reply is read back. See [IPC and services](engineering/ipc-and-services.md).

<a name="session"></a>

### Session
A private client/server message channel to a service, referred to by a handle and opened through `srv:` `GetServiceHandle`. See [IPC and services](engineering/ipc-and-services.md).

<a name="httpc"></a>

### httpc (http:C)
The system HTTP/HTTPS service; libctru wraps it in `httpc.h`. See [networking](engineering/networking.md).

<a name="command-list"></a>

### Command list
A buffer of register writes that the GPU's command processor (P3D) executes to draw. citro3d builds one per frame. See [PICA200 command pipeline](engineering/PICA200/pica200-command-pipeline.md).

<a name="p3d"></a>

### P3D
The part of the PICA200 that reads and runs a command list; it raises an interrupt when the list ends. See [PICA200 command pipeline](engineering/PICA200/pica200-command-pipeline.md).

<a name="gx-command"></a>

### GX command
A request queued to the GSP service, such as processing a command list or copying a framebuffer. See [PICA200 command pipeline](engineering/PICA200/pica200-command-pipeline.md).

<a name="finalize"></a>

### FINALIZE
The `GPUREG_FINALIZE` register write that ends a command list. See [PICA200 command pipeline](engineering/PICA200/pica200-command-pipeline.md).

<a name="operand-descriptor"></a>

### Operand descriptor
A table entry in a shader binary giving the swizzle and negation for an instruction's operands. See [PICA200 shader programming](engineering/PICA200/pica200-shader-programming.md).

<a name="dvlb"></a>

### DVLB / DVLE / DVLP
The container parts of a compiled shader (`.shbin`): the bundle, each entry point, and the shared program and descriptor data. See [PICA200 shader programming](engineering/PICA200/pica200-shader-programming.md).

<a name="uniform"></a>

### Uniform
A shader constant set by the CPU before drawing. See [PICA200 shader programming](engineering/PICA200/pica200-shader-programming.md).

<a name="address-register"></a>

### Address register
The shader registers `a0.x`, `a0.y` and `aL` used for indexed register access and loops. See [PICA200 shader programming](engineering/PICA200/pica200-shader-programming.md).

<a name="geometry-shader"></a>

### Geometry shader
An optional shader stage after the vertex shader that can emit extra vertices. See [PICA200 shader programming](engineering/PICA200/pica200-shader-programming.md).

<a name="outmap"></a>

### Outmap
The configuration that maps shader output registers to position, colour, texture coordinates and so on. See [PICA200 shader programming](engineering/PICA200/pica200-shader-programming.md).

<a name="mvd"></a>

### MVD
**New 3DS only:** the hardware video decoder block (H.264 and MJPEG, plus YUV-to-RGB conversion), reached through the MVD services. See [I/O and peripherals](hardware/io-and-peripherals.md).

<a name="stubbed-svc"></a>

### Stubbed SVC
A system call that exists in the kernel's call table but only returns an error code (for example `0xF8C007F4`) instead of doing anything. Several ARM11 kernel calls are stubs, some since a given firmware version. See [kernel](software/kernel.md).

<a name="scu"></a>

### Snoop Control Unit (SCU)
The MPCore block that keeps the cores' data caches coherent. See [ARM11 MPCore internals](hardware/arm11-mpcore.md#snoop-control-unit-scu).

<a name="btac"></a>

### BTAC
Branch target address cache, the ARM11's 128-entry dynamic branch predictor. See [ARM11 MPCore internals](hardware/arm11-mpcore.md#branch-prediction).

<a name="runfast"></a>

### RunFast mode
The VFP11 mode with flush-to-zero, default NaN and all exception enables off, so every operation finishes in hardware. libctru sets it. See [ARM11 MPCore internals](hardware/arm11-mpcore.md#vfp11-floating-point-unit).

<a name="card-cipher"></a>

### Card cipher (SNOW 2.0 / RC4)
The stream ciphers used on 3DS game card command traffic. See [game cards](hardware/gamecard.md).

<a name="kernel-object"></a>

### Kernel object
A structure the kernel keeps for something it manages (process, thread, event, session). Programs hold handles that refer to it. See [kernel objects](software/kernel-objects.md).

<a name="class-token"></a>

### Class token
A one-byte code the kernel gives each kernel object class, marking for example whether the object can be waited on. See [kernel objects](software/kernel-objects.md).

<a name="appmemtype"></a>

### APPMEMTYPE
The number that picks how FCRAM is split between the application, system and base regions. See [CTR memory](hardware/memory.md).

<a name="cetk"></a>

### cetk
The common ticket shared by every console, for titles not sold in the eShop. See [title metadata and tickets](software/title-metadata-and-tickets.md).

<a name="gspwn"></a>

### Gspwn
Using the GPU's DMA to read and write physical memory from a userland exploit. See [system flaws](software/system-flaws.md).

<a name="seedminer"></a>

### Seedminer
Brute force of the `movable.sed` key Y. See [system flaws](software/system-flaws.md).

<a name="nver-cver"></a>

### NVer / CVer
System data archives that hold the installed system version. See [titles](software/titles.md).

<a name="3gx"></a>

### 3GX
Luma3DS's game-plugin file format (magic `3GX$0002`), loaded from `/luma/plugins`. See [Luma3DS](homebrew/luma3ds.md).

<a name="hax-payload"></a>

### *hax payload
The second-stage payload that most old userland exploits boot to start the Homebrew Launcher. No longer needed since Luma3DS 8.0. See [exploits](homebrew/exploits.md).

<a name="inputredirection"></a>

### InputRedirection
A Rosalina feature that receives controller input from a PC over UDP port 4950. See [Luma3DS](homebrew/luma3ds.md).

<a name="hid"></a>

### Human interface device service (HID)
The system service (`hid:USER`) that delivers buttons, Circle Pad, touch and motion-sensor data through shared memory. See [input and sensors](engineering/input-and-sensors.md).

<a name="irrst"></a>

### IRRST
`ir:rst`, the service for the C-Stick and ZL/ZR on a New 3DS; libctru starts it from HID. See [input and sensors](engineering/input-and-sensors.md).

<a name="cam-y2r"></a>

### CAM / Y2R
The camera service and the hardware YUV-to-RGB converter. See [cameras and Y2R](engineering/camera-and-y2r.md).

<a name="mic"></a>

### MIC
The microphone service. See [microphone](engineering/microphone.md).

<a name="nfc"></a>

### NFC
The contactless reader service used for amiibo. Built in on a New 3DS; an Old 3DS needs an accessory. See [NFC and infrared](engineering/nfc-and-infrared.md).

<a name="uds"></a>

### UDS
`nwm::UDS`, local-wireless communication between 3DS consoles. It is not DS Wireless. See [local wireless](engineering/local-wireless.md).

<a name="ndm"></a>

### NDM exclusive state
A mode of the network daemon manager that UDS enters. See [local wireless](engineering/local-wireless.md).

<a name="cfg"></a>

### CFG
The configuration service (model, language, region). See [system information and power](engineering/system-info-and-power.md).

<a name="ptm"></a>

### PTM
The power and play-time service (battery, lid, steps, play history). See [system information and power](engineering/system-info-and-power.md).

<a name="service-group"></a>

### Service group
libctru's one-header, one-init/exit-pair wrapper around a system service. See [libctru service groups](engineering/service-groups.md).

<a name="atlas"></a>

### Atlas (sprite sheet)
One texture that holds many small images (sprites or tiles), so they can be drawn together without switching textures. tex3ds builds one with `--atlas` and gives each image its own texture coordinates. See [2D rendering](engineering/PICA200/rendering-2d.md).

<a name="draw-call"></a>

### Draw call
One request to the GPU to draw a list of triangles with the current state. On the 3DS each call also makes the CPU write changed state into the command buffer, so fewer, larger calls are cheaper. See [GPU rendering](engineering/PICA200/gpu-rendering.md).

<a name="batch"></a>

### Batch
A run of quads that citro2d submits in one draw call; it ends when the texture, tint, fade, view or drawing mode changes. See [2D rendering](engineering/PICA200/rendering-2d.md).

<a name="quad"></a>

### Quad
A rectangle made of two triangles with four corners; the unit of 2D drawing on the PICA200. See [2D rendering](engineering/PICA200/rendering-2d.md).

<a name="render-target"></a>

### Render target
A buffer the GPU draws into: a screen's colour and depth buffers, or a texture used for render-to-texture. citro3d creates them in VRAM. See [GPU rendering](engineering/PICA200/gpu-rendering.md).

<a name="morton-order"></a>

### Morton order
The interleaved-bits pixel order inside each 8x8 block of a 3DS texture (x bits at even positions, y bits at odd); the blocks themselves are row-major. See [2D rendering](engineering/PICA200/rendering-2d.md).

<a name="wide-mode"></a>

### Wide mode
A top-screen mode (`gfxSetWide`) that shows 800x240 non-square pixels; exclusive with stereoscopic 3D and not available on every model. See [2D rendering](engineering/PICA200/rendering-2d.md).

<a name="cpi"></a>

### CPI (cycles per instruction)
Average CPU cycles spent per executed instruction; lower is better. A rise at larger code footprints is a sign of instruction-cache misses. See [case studies: large ports](engineering/case-studies/case-studies-ports.md).

<a name="i-cache"></a>

### Instruction cache (I-cache)
The small, fast memory on each ARM11 core that holds recently executed instructions. On an Old 3DS it is reported as 16 KB per core with no L2 behind it, so code that runs more than that between reuses is fetched from main memory again. See [CPU optimisation](engineering/cpu-optimization.md#instruction-cache-pressure).

<a name="display-list"></a>

### Display list
The N64's stream of drawing commands, which ports translate into PICA200 work. See [case studies: large ports](engineering/case-studies/case-studies-ports.md).

<a name="reference-plane"></a>

### Reference plane (zero-parallax plane)
The depth at which an object has no horizontal shift between the left-eye and right-eye images, so it appears at the screen surface. See [stereo engineering](engineering/PICA200/stereo-engineering.md).

<a name="parallax"></a>

### Parallax
The horizontal shift of an object between the two eye images; larger shifts look nearer or farther from the screen plane. See [stereo engineering](engineering/PICA200/stereo-engineering.md).

<a name="retained-rendering"></a>

### Retained rendering
Drawing from geometry buffers built once and kept, changing only small data (matrices, camera) each frame, instead of rebuilding vertices every frame. Contrast immediate rendering. See [renderer architecture](engineering/PICA200/renderer-architecture.md).

<a name="flush-range-tracking"></a>

### Flush-range tracking
Recording which memory ranges the CPU wrote for the GPU, and flushing only those from the CPU cache instead of the whole linear heap. See [memory and cache](engineering/memory-and-cache.md#flush-range-tracking).

<a name="ntrboot"></a>

### ntrboot
A way to boot a crafted firmware from a DS flash cartridge in the game-card slot, using the boot ROM's DS-card boot path when a key combination is held with the shell closed. Precisely, it supplies a sighax-signed FIRM from the cartridge instead of NAND, which also makes it a recovery route when NAND boot is broken. See [boot9strap, sighax and ntrboot](homebrew/boot9strap.md#ntrboot).

<a name="ndma"></a>

### NDMA
The simple DMA engine on the ARM9 side of the 3DS bus (at 0x10002000), distinct from the DMA-330 controllers (XDMA/CDMA) next to the processors. Precisely, it can copy to and from memory-mapped I/O that the ARM9 itself cannot write, which boot9strap uses to overwrite the exception vectors. See [I/O and peripherals](hardware/io-and-peripherals.md) and [boot9strap](homebrew/boot9strap.md).

<a name="ndsp"></a>

### ndsp
libctru's driver for the 3DS audio [DSP](../glossary.md#dsp): the game queues sample buffers on up to 24 channels and the DSP resamples, mixes and plays them. Precisely, ndspInit needs the dumped DSP firmware file (sdmc:/3ds/dspfirm.cdc) unless the homebrew environment hands one over. See [audio programming with ndsp](engineering/audio.md).

<a name="spotpass-boss"></a>

### SpotPass (BOSS)
Nintendo's background-download system for the 3DS: a title registers a BOSS task and the system fetches its content over Wi-Fi in the background. Precisely, the boss:U/boss:P services (bossInit) register and run tasks and expose the downloaded data. See [services](software/services.md) and the network/boss example in [3ds-examples](homebrew/3ds-examples.md).

<a name="rednand"></a>

### redNAND
The original name for booting a copy of the system NAND from the SD card, demonstrated by Smealum in 2013 and later sold as emuNAND. Precisely, Luma3DS still recognises the original RedNAND layout (an NCSD header at +1 sector) alongside its legacy/default/minsize layouts. See [custom firmware](homebrew/custom-firmware.md) and [Luma3DS](homebrew/luma3ds.md).

<a name="disa"></a>

### DISA
The container format that holds a 3DS save (and extdata) as a small FAT filesystem inside one file. Precisely, SD and NAND saves are plain DISA once the console's SD/NAND encryption layer is removed; game-card saves add AES-CTR and wear-levelling underneath. See [savegames](software/savegames.md).

<a name="dpfs"></a>

### DPFS
The journaling tree layer inside a DISA save container. Precisely, save tools such as 3ds-save-tool reconstruct the file hierarchy from the DPFS tree; its byte layout is not documented in this wiki's sources. See [savegames](software/savegames.md).

<a name="srl"></a>

### SRL
The executable image format for Nintendo DS(i) programs (.srl), used on the 3DS for TWL titles. Precisely, a CIA can carry .SRL content for installation to TWL NAND, and TMD content type 0000 is a .SRL for TWL titles. See [title metadata and tickets](software/title-metadata-and-tickets.md).

<a name="titlekey"></a>

### titlekey
The per-title AES key (16 bytes) that decrypts a title's contents, carried encrypted in its ticket. Precisely, the ticket's titlekey is decrypted with AES-128-CBC using the ticket common key (keyslot selected at ticket offset 0xB1) and the big-endian title ID as IV, then decrypts CDN content with the content index as IV. See [title metadata and tickets](software/title-metadata-and-tickets.md#decrypting-the-titlekey-and-the-content).

<a name="keyslot"></a>

### keyslot
One numbered hardware key register in a crypto engine (the 3DS AES engine has slots such as 0x2F and 0x3F), holding a key the CPU can use but never read back. Precisely, a slot's key can be derived by combining key X and key Y through the key scrambler, and the slot a partition or title uses is set by its headers (NCSD FS/encryption types, ticket common-key index). See [security hardware](hardware/security-hardware.md) and [savegames](software/savegames.md).

<a name="download-play"></a>

### Download Play
The 3DS feature that sends a small demo or playable child app from one console to another over local wireless, so the receiver can try it without a card. Precisely, the dlp: services (dlp:CLNT/dlp:SRVR) handle client/server transfer, and the received title is a Download Play child (category 00040001). See [local wireless](engineering/local-wireless.md).

<a name="errdisp"></a>

### ErrDisp
The system's fatal-error viewer: the screen shown when a process dies unrecoverably, naming the process, title ID, address and error code. Precisely, it is system title 00008A02 (and 20008A03 in SAFE_MODE on a New 3DS); Rosalina reimplements it, and programs raise it with ERRF_Throw*. See [debugging](engineering/debugging.md).

<a name="circle-pad"></a>

### Circle Pad
The 3DS's analogue stick on the left of the lower half: a sliding pad that reports a two-axis deflection, unlike the digital D-pad. Precisely, libctru reads it with hidCircleRead as circlePosition {s16 dx, dy} through the HID service. See [input and sensors](engineering/input-and-sensors.md).

<a name="gateway"></a>

### Gateway
Gateway-3DS, the first commercial 3DS flashcart (2013): a DS card plus a 3DS card with an FPGA and microSD slot, sold with an exploit chain through System Settings and its own custom firmware in Launcher.dat. Precisely, it required the red Gateway card to run and introduced emuNAND as a selling point. See [history](homebrew/history.md) and [custom firmware](homebrew/custom-firmware.md).

<a name="kip"></a>

### KIP
"Kernel initial process": a process the kernel loads directly as part of boot, rather than a normal title loaded from storage. Precisely, Luma3DS's loader reimplementation loads non-KIP processes and is where process patches happen. See [Luma3DS](homebrew/luma3ds.md) and [CTR OS](software/os.md).

<a name="frustum-culling"></a>

### Frustum culling
Skipping objects whose bounding volume lies completely outside the camera's view volume (the frustum), so they are never submitted for drawing. Precisely, the test checks a bounding sphere or box against the six frustum planes and skips the draw if it is outside any of them. See [3D scene optimisation](engineering/PICA200/3d-scene-optimisation.md#visibility-do-not-send-what-cannot-be-seen).

<a name="lod"></a>

### LOD (level of detail)
A cheaper version of an asset (fewer triangles, fewer bones, a smaller texture) used when the original is far away or small on screen. Precisely, games switch between two or three mesh or skeleton LODs by distance, trading storage and authoring effort against per-frame vertex and skinning cost. See [3D scene optimisation](engineering/PICA200/3d-scene-optimisation.md#level-of-detail-and-animation-budgets).

<a name="overdraw"></a>

### Overdraw
Drawing the same screen pixel more than once because geometry overlaps on screen. Precisely, each extra layer repeats the fragment work for that pixel, so reducing layers and ordering opaque draws front to back can cut shaded pixels. See [3D scene optimisation](engineering/PICA200/3d-scene-optimisation.md#front-to-back-ordering-and-the-depth-test).

<a name="ocp"></a>

### OCP (Open Core Protocol)
The bus protocol on the GPU side of the PICA200's chip interconnect. Precisely, the GPU speaks OCP internally and is bridged to [AXI](../glossary.md#axi), the chip-wide bus interconnecting cores and interfaces. See [CTR GPU](hardware/gpu.md).

<a name="psc0-psc1"></a>

### PSC0 and PSC1
The PICA200's two memory-fill units (external registers at 0x10 and 0x20): hardware blocks that fill a VRAM range with a value, like memset. Precisely, they take start and end addresses shifted right by 3, a fill value, control bit 0 to start (busy while running) and bit 1 for finished, and bits 8-9 for a 16/24/32-bit fill width; addresses must be inside VRAM. See [GPU external registers](hardware/gpu-external-registers.md#memory-fill).

<a name="ppf"></a>

### PPF
The PICA200 transfer-engine block that copies and converts display data between framebuffers and textures, including tiled-to-linear conversion. Precisely, its busy flag is bit 30 of the GPU busy register (0x34); completion is what libctru reports as the display-transfer-finished event, and the GSP performance log records it as GSPGPU_EVENT_PPF. See [GPU external registers](hardware/gpu-external-registers.md#transfer-engine) and [CTR GPU](hardware/gpu.md).

<a name="local-friend-code-seed"></a>

### LocalFriendCodeSeed
A per-console seed value (stored on NAND as sys/LocalFriendCodeSeed_B) from which the console's friend code is derived, reachable in userland. Precisely, about half of movable.sed's 128-bit keyY leaks through it (LFCS), leaving Seedminer about 2^40 uncertainty to brute-force. See [system flaws](software/system-flaws.md) and [exploits](homebrew/exploits.md).


