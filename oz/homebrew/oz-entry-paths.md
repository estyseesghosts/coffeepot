# Switch 2 homebrew entry paths

A Switch 2 homebrew entry path is a way to start code or a program that Nintendo did not ship. What that program can do depends on *where it runs*: inside a game's scripting environment, as native code in that game's process, or in a separate system process. This guide compares demonstrated paths with research ideas, explains how to turn an entry into a usable developer environment, and then walks the hypothetical road from the demonstrated ns2jb session toward something like NX-Atmosphère, stage by stage with its blockers.

As of 12 November 2026, [CivHomebrew](https://github.com/XITRIX/CivHomebrew) provides game-hosted applications, and [ns2jb](https://pepsipu.com/blog/2026-10-switch2-jailbreak-ns2jb/) demonstrated native system-process execution on firmware 23.0.1. These outcomes are different; neither establishes a persistent, unrestricted custom firmware. See [homebrew environments](state-and-workflow.md) for current project prerequisites and [why NX entry paths differ](nx-entry-paths.md) for the original Switch comparison.

## What you need

Choose a path matching the console's **installed firmware**, available title and update, entry method and intended application. The game version can matter independently of the console's firmware. Check the upstream project's current instructions and supported configurations before acquiring software or changing the system.

For a research result, record console model, firmware, game and version, process context, entry point, launcher and library revisions, build options and whether it ran on physical hardware. Keep a known-good upstream example and an independent backup of any save used for testing. A game sandbox does not become a system-process session merely because both can run custom code.

## Choose a path

| Path | Evidence and prerequisites | Result and limitation |
| ---- | -------------------------- | --------------------- |
| Game-hosted app | [Documented] CivHomebrew requires an established CivSwitch setup using the physical Switch 1 edition of Civilization VII, version 1.0.0; check upstream for the console firmware and host requirements. | Runs CivSwitch JavaScript applications in the host environment. The project's `.civapp` format is not an NX `.nro`. |
| Game save and script runtime | [Documented] The [Balatro project](https://github.com/Luminger/balatro-switch-rce) describes a Lua environment entered through game save data; obtaining and installing the required save is a separate prerequisite. | Runs within the game process. Its permissions and library access are the host's, not a general system loader. |
| Privileged native session | [Reverse-engineered] ns2jb demonstrated a tethered SmileBASIC-to-system-process chain on Switch 2 firmware 23.0.1. | Native execution in the demonstrated process contexts, not a kernel or boot compromise. The filesystem escalation was patched in 23.5.0; other versions require separate verification. |
| Application-slot takeover | [Hypothesis] Investigate ns2jb loader substitution with a native application descriptor on a supported 23.0.1 session. | Hardware process creation, foreground status, resource budget and lifecycle are unverified; see [Path B1](#path-b1-investigate-an-nx-like-application-takeover). |
| Game plus a new service flaw | [Hypothesis] The demonstrated ns2jb chain makes this a credible *class* of research. No new post-patch escalation is established here. | A separate reachable flaw and a reliable way to use the resulting privileges would still be required. |
| Compatibility or hardware research | [Hypothesis] Compatibility layers and boot interfaces are distinct potential research surfaces. | Neither an NX compatibility feature nor NX hardware tooling establishes an OZ exploit. |
| Atmosphère-like environment | [Hypothesis] A staged decomposition of the goal, grounded in the demonstrated 23.0.1 session; see the [roadmap](#from-ns2jb-to-an-atmosphere-like-environment-the-staged-roadmap). | Not established; the chain reaches system-module level only, and persistence is the unsolved core. |

## Path A: make a game-hosted application

[Documented] CivHomebrew packages scripts, metadata and an optional icon into `.civapp` files. Its project provides a small sample and a host-side build and preview workflow. [Moonlight-CivSwitch](https://github.com/XITRIX/Moonlight-CivSwitch) is an example of a larger application adapted to the same environment. These are project-reported capabilities, not a guarantee that other runtimes or versions expose identical interfaces.

1. **Establish the control.** Use the upstream instructions to launch its smallest unmodified example. Record the firmware, game and update, launcher commit and build tools. A browser preview tests host-side presentation and logic, not console input, audio or timing.
2. **Inventory the host.** Add one independent check at a time for logging, input, drawing, audio, storage and networking. Log initialization, one operation, the result and cleanup. Mark each capability supported, denied, absent, failed or untested; do not conflate a missing wrapper with a missing system feature.
3. **Build a small complete application.** Separate update logic and data from host-specific input, rendering, audio and save adapters. Start with a deterministic scene and a versioned settings file. Use the host's documented package and save interfaces.
4. **Exercise lifecycle.** Test repeated launch, controller disconnect and reconnect, suspend and resume, normal exit, and recovery from an incomplete application-level save using disposable data. Record whether the host actually exposes each operation.
5. **Package and reproduce.** Build the same source twice using pinned dependencies; record package hashes and any generated assets. On a second supported setup, if available, test the package and record differences.

A host-based runtime can be useful even if no process boundary is crossed. [Hypothesis] A shared application interface for multiple suitable hosts could preserve portable game logic while providing separate adapters for each title. It would still need to negotiate features per host and cannot promise native GPU or filesystem access.

**Failure diagnosis:** An app that previews on a computer but fails on the console may depend on an unavailable host API, different timing or packaging. A successful launcher bootstrap only establishes that the bootstrap ran; test application imports and each subsystem separately. A save-triggered launch persists as game data, not as system-wide firmware modification.

## Path B: work within the demonstrated native session

[Reverse-engineered] The original ns2jb research describes a game-process entry, a filesystem-service flaw and a loader/filesystem trust-boundary attack, ending in native execution with system-process privileges on 23.0.1. The [maintained fork](https://gitlab.com/kurumuz/ns2jb/-/blob/main/README.md) documents SmileBASIC 4.4.9, a compatible host computer and a timing-sensitive setup; consult its README for the exact revision and other requirements. The fork describes its native probe as a debugging tool, not a stable general-purpose SDK.

1. **Reproduce upstream first.** Run the documented control unmodified and retain the run log, revision, process context and observed memory-layout information. Do not infer support for an untested firmware from a successful build.
2. **Classify the result.** Record the last completed stage, exact error, whether the remote session remains active and whether upstream cleanup completed. The fork warns that the filesystem stage is timing-sensitive and that interrupted cleanup may require a restart. A timed-out operation can have an unknown outcome; do not blindly replay it.
3. **Probe a narrow capability.** Using an interface explicitly exposed by the chosen session, test a simple return value or log, then allocation and orderly release. Add a documented read-only service operation only if the process and runtime permit it. Capture both service acquisition and command results.
4. **Verify the application interface.** If a launcher claims to support the same entry and firmware, first run its own sample. Record launcher and app commits, required imports, application format, service access, graphics initialization and shutdown. A native session is not by itself an `.nro` loader or a stable graphics interface.
5. **Turn a result into a developer contract.** Publish a small reproducible example, required toolchain versions, expected output, known failure modes, and separate build and physical-hardware verification. Keep native code, game-hosted code and host-PC helpers clearly identified.

[Reported] The fork's README describes a hardware test with failed acquisition attempts before a successful run; it also describes layout changes associated with a microSD Express support update. These observations are not a reliability estimate for every console. See the [project inventory](project-inventory.md) for other launchers and their stated scope.

## Path B1: investigate an NX-like application takeover

[Hypothesis] The most direct candidate for an NX-like experience on 23.0.1 is to investigate whether the demonstrated loader substitution can start a custom executable as a native OZ application using that application's existing signed metadata. This has **not** been demonstrated by Coffeepot or established by the sources reviewed. The ns2jb author describes substituting an executable while preserving signed metadata and demonstrates ordinary system-module execution; an application launch has additional process-manager, resource and lifecycle requirements. See [ns2jb](ns2jb.md) for the actual chain.

On NX, Atmosphère title override runs homebrew in place of a full application rather than an applet. That provides an application-class budget, not all physical system memory or unrestricted hardware control. A port reports roughly 3 GB of heap on NX, not all 4 GB; see [Atmosphère and running](../../nx/homebrew/atmosphere-and-running.md) and [NX memory](../../nx/hardware/memory.md). On OZ the target is a **measured native application budget**, not a promise of all 12 GB of physical memory.

### Gate 1: reproduce the existing helper

Use the exact supported firmware, entry, fork and instructions for [ns2jb](ns2jb.md). Reproduce the unmodified `ro`-policy helper and its cleanup on a research console. Record process identity, launch result, session state, failures and restoration. Keep an independent known-good control; do not alter the only working configuration while investigating a different target.

**Pass:** Repeated fresh launches demonstrate the documented helper and cleanup under recorded conditions. **Failure means:** Investigate acquisition, layout, connection or cleanup first; it says nothing about whether an application target can work.

### Gate 2: compare the application policy and launch context

With researcher-owned material and supported read access, compare one native application's signed program descriptor with the `ro` helper's descriptor: process type, service permissions, system calls, address-space type, core affinity and priorities. Inspect how an ordinary title reaches the application process manager, obtains its resource limit and becomes foreground. Distinguish metadata that describes allowed resources from allocations actually granted by the running system.

[Reported] The saved Eglantine-related Eden experiment examined four native executables and observed a 39-bit address-space type, core mask `0x3f` and priorities 28–59. The samples and local experiment do not establish a universal policy or an OZ hardware result; see [CPU and memory](../hardware/cpu-and-memory.md). A game's descriptor is not a general-purpose grant of every system capability.

**Pass:** A documented comparison and identified path for observing application creation and its resource limit. **Blocker:** If access to the target descriptor or the appropriate process-manager operation is denied, identify the missing privilege; a readable descriptor alone cannot create a process.

### Gate 3: test a minimal application-slot launch

[Hypothesis] If the existing authorized research session can supply a replacement executable for a valid native application descriptor and the process manager permits an application launch, test a minimal custom program for that *one* researcher-owned title. Reproduce the ordinary title launch as a control. Record the process-manager result, process identity, signed descriptor, foreground status, actual memory limit and allocation results, thread/core permissions, service access and orderly termination. Do not infer an application-class allocation merely from a 39-bit virtual address space.

**Pass:** A reproducible physical-console log showing that the custom executable actually occupies an application context, receives a measured application-class budget and exits so the normal title can launch again. Record all firmware and tool revisions, repetitions and cleanup. **If it starts under `ro` or a different context:** that is useful native execution, but it is not application takeover. **If creation or foreground activation fails:** preserve the exact stage and result; the selected session may lack permissions, or additional lifecycle and process-manager work may be needed. No reviewed source establishes that changing the target descriptor alone is sufficient.

### Gate 4: make the application usable

Only after measuring the application context, bring up one subsystem at a time: runtime entry and logging; heap and threads; application-manager lifecycle; controller input; a display clear and triangle; audio; application-owned save data; suspend, resume and clean exit. For each, compare against the same runtime's existing supported example and log the first failure. [OZ graphics services](../software/services.md) and [GPU](../hardware/gpu.md) describe why the graphics memory, synchronization and presentation stack requires separate work from NX.

**Pass:** A small complete program runs on hardware with the measured budget, accepts input, draws, plays audio, saves and exits, with suspend/resume behavior documented. A successful CPU-only launch does not prove the graphics services, application lifecycle or save system work. The [benchmark plan](../engineering/benchmark-plan.md) records how to measure without treating emulator timings as hardware performance.

### Gate 5: loader, applications and recovery

Once a repeatable application process exists, define a small homebrew loader and application ABI: executable format and relocation, imports, startup arguments, memory ownership, service and GPU resource ownership, error reporting and exit. First use a minimal test application; record the toolchain versions and build, emulator and hardware status separately. Compatibility with NX `.nro` and `libnx` is a later porting task, not a property of the executable file extension.

Add title selection, application launch interception and recovery only after the manual control is repeatable. Record what remains in memory, what is restored, and what requires re-acquiring ns2jb after a host disconnect or cold boot. The saved ns2jb demonstration uses a constrained helper and cleanup; it is not a general title-takeover loader. [Path B](#path-b-work-within-the-demonstrated-native-session) describes its control and failure boundaries.

### What an Atmosphère-like environment adds

[Documented] On NX, Atmosphère combines boot components, a secure monitor, system modules and application-level features; see [Atmosphère and running](../../nx/homebrew/atmosphere-and-running.md). An OZ project can pursue individual features without assuming that an NX component or its privileges port unchanged:

| Feature goal | Separate OZ question | Current evidence |
| ------------ | -------------------- | ---------------- |
| Application-slot loader | Can a supported session start a custom program as a foreground application with the target's real budget? | [Hypothesis] Gate 3; not demonstrated in this wiki. |
| Homebrew ABI and libraries | Can the actual process initialize input, audio, storage, display and GPU safely? | [Hypothesis] Needs per-interface hardware tests and a working loader. |
| Content overlays | Can a compatible held filesystem session redirect the desired title's content and cleanly restore state? | [Reported] [ns2jb-modloader](https://github.com/SebaaMG/ns2jb-modloader) describes a specific session-based implementation; see [project inventory](project-inventory.md). |
| More reliable or untethered startup | Can the required session be acquired and recovered without the host connection? | Unknown; the published ns2jb demonstration is tethered. A game-save trigger does not establish system-wide persistence. |
| Kernel or early-boot modifications | Is an independently demonstrated path available with the required privilege and startup point? | Not established by ns2jb; a new boundary would have to be demonstrated. Kernel access, secure-monitor access and persistent boot control are distinct. |

[Hypothesis] A useful application loader and some overlay features might be achievable without duplicating every NX boot component. Conversely, a feature that requires kernel or early-boot authority cannot be assumed available from a filesystem or ordinary system-module compromise. On 23.5.0 the documented filesystem escalation is patched; a new or different verified entry would be needed for this research on that firmware.

### Use emulation to prepare, hardware to decide

The supplied private `switch2/NX2_NOTES.md` describes a local Eden-derived Switch 2 experiment; it says that work was not upstreamed or pushed. The file is not part of the published wiki. It can guide a researcher toward metadata parsing, application startup and graphics initialization questions, but the recorded runs used automatic success stubs and include deliberately approximate behavior. Do not attribute all local changes to upstream Eglantine or treat a simulated process launch as a hardware authorization result.

Use the emulator to construct a minimal test and locate the first missing initialization step. Then run the equivalent supported probe on hardware and compare process identity, return codes, memory allocation, event order and output. Retain emulator commit, configuration, enabled stubs and firmware context. A matching result is evidence only for the tested operation; emulator frame times are never console measurements. See [differential research](../engineering/research-questions.md#9-which-emulator-assumptions-match-hardware).

The [staged roadmap](#from-ns2jb-to-an-atmosphere-like-environment-the-staged-roadmap) below decomposes the whole ns2jb-to-Atmosphère hypothetical into stages, each with its own blockers and pass conditions.

## From ns2jb to an Atmosphere-like environment: the staged roadmap

[Hypothesis] "Running something like NX-Atmosphere on OZ" is a useful research goal precisely because it forces one question apart into several. On NX, [Atmosphère](../../nx/homebrew/atmosphere-and-running.md) is not one program but components at different privilege levels: Fusée loads a custom **[secure monitor](../../glossary.md#secure-monitor)** and patched boot software each boot; Exosphère replaces the secure monitor; Stratosphère provides custom system modules injected at boot; Troposphère applies code patches; title override then runs homebrew in an application slot. Each component requires the privileges of its own level in the [five-level compromise framing](../software/security.md#five-levels-of-compromise). The demonstrated ns2jb chain reaches level 2 only: a privileged system-module session, tethered to a host, on 23.0.1.

The hypothetical therefore decomposes into six stages. Walk them in order: each stage's outcome says nothing about the later ones, each stage produces research value on its own, and each stage's blocker is a separate, falsifiable question.

### Stage overview

| Stage | Delivers | Compromise level | Principal blocker | State |
| ----- | -------- | ---------------- | ----------------- | ----- |
| [0. Reliable session](#stage-0-make-session-acquisition-boring) | A repeatable privileged session | 2 | Acquisition is timing- and layout-sensitive; the known escalation is patched in 23.5.0 | [Reported] partially demonstrated |
| [1. Capability inventory](#stage-1-inventory-what-the-session-grants) | A true map of what the session may do | 2 | Methodical effort only | Method exists |
| [2. Application slot](#stage-2-from-a-session-to-an-application-slot) | A custom program running as a real application | 2, possibly higher — undetermined | Process-manager authority, foreground status, lifecycle | [Hypothesis] Path B1 |
| [3. Homebrew ABI](#stage-3-a-homebrew-abi-and-libraries) | A loader and ABI others can build against | — | Engineering volume; every assumption hardware-tested | [Hypothesis] |
| [4. Subsystem bring-up](#stage-4-subsystem-bring-up-especially-graphics) | Input, audio, storage, display, GPU | — | The gsv/vi2/NVN2 service surface | [Hypothesis], with [Reported] emulator evidence |
| [5. Persistence](#stage-5-persistence-the-unsolved-core) | A session that returns after reboot | 3–5 | No boot-chain authority of any documented kind | Not established |
| [6. Kernel and secure monitor](#stage-6-kernel-and-secure-monitor) | Kernel patches; an Exosphère analog | 4–5 | No known vulnerability; new mitigations | Not established |

### Stage 0: make session acquisition boring

[Reported] The kurumuz fork's README describes a hardware test where acquisition failed several times before one successful run, notes that the filesystem stage is timing-sensitive, and reports memory-layout changes tied to a microSD Express support update. The public PPPwn write-up makes the same point from the other direction: the underlying memory-corruption defect was simple, but arranging the kernel heap around it reliably was not. **Acquisition reliability is its own engineering artifact, separate from the vulnerability.**

First questions, before any new escalation:

- **Measure, do not assume.** Log a fixed number of fresh acquisition attempts under recorded conditions — console, firmware, game and update, launcher revision, network path, host build — and publish the success rate and the stage at which each attempt failed. That becomes a [measured] result, and it is the prerequisite for everything else on this page.
- **Treat the 23.5.0 patch as a stage boundary.** SwitchBrew documents the `fs` escalation as fixed there. Game-process entries may remain usable on newer firmware, but the privileged outcome then requires a separately verified escalation.
- **Handle interrupted cleanup.** A timed-out operation has an unknown outcome; follow [Path B](#path-b-work-within-the-demonstrated-native-session) step 2 and the fork's cleanup guidance before any retry.

**Pass:** acquisition statistics with a failure taxonomy on named conditions — not a single successful demonstration.

### Stage 1: inventory what the session grants

A privileged system-process session is powerful but bounded, and the bound is written down. Every program — privileged or not — runs under a signed **[NPDM](../glossary.md#npdm)** descriptor constrained by an **[ACID](../glossary.md#acid)** in the current firmware's format. The PS4 record is the cautionary example: processes with root-like identity still met sandbox, syscall and executable-authentication walls, so jailbreak payloads had to patch several kernel functions instead of simply "becoming root". Assume the demonstrated session's descriptor limits which services it can acquire and which syscalls it may use; test each before building on it.

Treat identity binding as a question, not an assumption. On early NX firmware, the service manager treated an uninitialized session as privileged because identity defaulted to zero (`smhax`); the fix was an explicit initialization state machine, not a patch to one input. Whether OZ service authorization is initialization-order safe is one of the open questions [why NX entry paths differ](nx-entry-paths.md) sets for any existing session.

**Deliverable:** the [Path B](#path-b-work-within-the-demonstrated-native-session) capability matrix — absent wrapper, denied session, unknown command and failed initialization kept as four different results — plus the session's own descriptor facts: process type, service list, syscall mask, address-space type, core affinity, priorities.

### Stage 2: from a session to an application slot

This is [Path B1](#path-b1-investigate-an-nx-like-application-takeover): reproduce the helper (Gate 1), compare the application descriptor and launch context (Gate 2), attempt a minimal application-slot launch (Gate 3). The distinction that carries the whole stage:

- **Loader substitution** is demonstrated. The ns2jb author describes substituting an executable while preserving signed metadata, and the demo runs ordinary system-module code. [Reverse-engineered: pepsipu]
- **Application takeover** is not demonstrated. An application launch additionally involves the process manager, a resource limit, foreground activation and lifecycle that a `ro`-context substitution does not touch. No reviewed source establishes that changing the target descriptor alone is sufficient.

Blockers:

- Whether the privileged session can observe — let alone drive — the process-manager path for an application launch is unverified. Establish that with read-only controls before attempting creation.
- The application's real budget must be **measured**, not inferred from a 39-bit address space. NX precedent: a title-override port reports roughly 3 GB of heap under a 4 GB system [reported]; on OZ the target is a measured application-class budget, not all 12 GB (see [CPU and memory](../hardware/cpu-and-memory.md)).
- Entry privileges differ between contexts, and the same holds for chains: what a substitution can do depends on which process it runs in. A PS4 example is `sys_netcontrol`, reachable only from processes with the right syscall access — a working game-save entry did not automatically include it.

### Stage 3: a homebrew ABI and libraries

This is [Path B1 Gate 5](#path-b1-investigate-an-nx-like-application-takeover). Once a repeatable application process exists, the work is definitional: executable format and relocation, imports, startup arguments, memory ownership, service and GPU resource ownership, error reporting, exit. NX `.nro` and `libnx` compatibility is a later porting task, not a property of the file extension (see **[NRO](../glossary.md#nro)**).

Two OZ data points already exist:

- [Reported] The saved Eglantine-related Eden experiment recorded four native OZ executables with a 39-bit address-space type, core mask `0x3f` and priorities 28–59, and an ACID with a ~0x300-byte signature area. Small sample, emulator context; not a policy conclusion or a hardware result.
- [Reported] [libnx-ounce](https://github.com/alula/libnx-ounce) ports the NX `libnx` API toward OZ, and [Ozone](https://github.com/alula/Ozone) ports selected Atmosphère components; Ozone's README states it is not full Switch 2 custom firmware and very likely never will be. See [NX comparison](../engineering/nx-comparison.md).

**Blocker:** engineering volume, plus the rule that every ABI assumption — relocations, thread-local storage, exception handling, heap ownership — needs a hardware test before it counts as supported.

### Stage 4: subsystem bring-up, especially graphics

[Reported] The saved Eglantine-related notes are the best available map of what a Switch 2 title touches on its way to drawing: they record on the order of 140 distinct boot blockers in an emulator context, before rendering work even began. A selection, restated as the concrete questions an OZ homebrew runtime would have to answer on hardware:

| Surface | Question, grounded in the notes |
| ------- | ------------------------------- |
| Service surface | Which of `gsv`, `gpu` and `vi2` are needed, and which sessions are exclusive? One recorded title opens the video decoder through gsv 906 with a library-version parameter rather than the older 902 interface. |
| Synchronization | What are the exact syncpoint event semantics? In one recorded case a cancel command had to always signal its event and clear it first, or a reused slot looked pre-signalled. |
| GPU memory | How are mapping kinds set for compressible pools? One texture landed at GPU address 0 because the mapping-modify call was refused: the allocation's characteristics flags lacked one support bit. |
| CPU-visible GPU output | Compute-shader results the GPU writes were invisible to the CPU until the buffer was downloaded or a read trap re-enabled the page. How does a real OZ runtime expose this? |
| Named unknowns | The notes' own next steps: syncpoint page layout, the semaphore mirror page, gsv 214 (GPU-only memory), vi2 present-buffer availability, gsv 1510 formats, svcGetInfo 29–33. |

These runs used automatic success stubs and deliberately approximate behavior; emulator evidence is preparation, not hardware truth (see [differential research](../engineering/research-questions.md#9-which-emulator-assumptions-match-hardware)). Do not attribute the local experiment's changes to upstream Eglantine, whose public notes the wiki cites on [graphics and system services](../software/services.md). The NX lesson that maps directly is `nvhax`: when a driver was ported out of the kernel into a separate **[IPC](../../glossary.md#ipc)** process, every pointer-bearing operation became a trust-boundary question. The OZ analog is the gsv/GPU command surface: for each operation, who supplies the pointers, who owns buffer lifetime, and what happens on cancel, reconnect and destruction.

**Blockers:** exclusive graphics sessions; mapping kinds and compressible pools; syncpoint and event semantics; command-processor macro handling; and the absence of any public NVN2 homebrew graphics library. [OZ graphics services](../software/services.md) and [GPU](../hardware/gpu.md) hold the underlying facts.

### Stage 5: persistence, the unsolved core

Everything above lives in a held session: it dies at reboot. Three historical reference points bound the problem differently:

- **PS4 kernel chains** patched the running kernel in memory; a reboot restored stock enforcement, and every jailbreak generation was re-run per boot. Useful, never persistent.
- **NX software-only custom firmware** (Nereba, Caffeine) reached a custom-firmware (**[CFW](../../glossary.md#cfw)**) boot through the wake-up path on early firmware, and had to be re-triggered after every full power cycle. They were not cold-boot compromises.
- **NX Atmosphère** injects Fusée hardware-side, over USB recovery mode, every boot. That per-boot injection is exactly the capability OZ has shown neither a software nor a hardware equivalent of.

For OZ, no source reviewed documents any boot-time code path with attacker-influenceable content at the required privilege: not the wake-up path, not module update or installation, not title selection, not the [compatibility-mode](../software/compatibility.md) module loader. Each is a hypothesis, and each would need three separate demonstrations: the path executes early; its content or parameters are influenceable; and the required privileges follow. One cautionary precedent: NX firmware 8.1.0 added module version checks because filesystem-privileged attackers could otherwise restore old, vulnerable modules — patching a component is incomplete if the platform cannot prevent restoring the old one. Whether OZ has equivalent enforcement is unknown.

**Realistic near-term shape** [hypothesis]: a per-boot re-run model — a game save or game entry re-triggers the chain after every restart, the way PS4 chains and early NX software CFW were used. That is legitimate research output, but it is not Atmosphère and should be described as exactly that.

### Stage 6: kernel and secure monitor

The last two levels are distinct capabilities from everything above and are not publicly established on OZ. NX precedents show how small primitives became kernel power: on 1.0.0, kernel data structures that the GPU could reach (the [handle](../../glossary.md#handle) table's free list) were turned into kernel read/write and then execution; gaps in the GPU memory carveouts made privileged memory device-visible. OZ changes the calculus in the opposite direction: pointer authentication on the A78C cores, control-flow integrity, execute-only memory and memory encryption are described on the [OZ security model](../software/security.md) page — mitigations aimed precisely at the corruption-to-execution step — and the kernel's actual memory-protection posture is unknown.

Two distinctions from the PS4 record apply directly to any OZ kernel research:

- **Patch versus reach.** Sony repeatedly removed one exploitation technique without repairing the underlying defect (BPF: write operations disabled first, driver access restricted later, the double-free surviving both), and a numeric check once left a related overflow alive (exFAT). Applied to OZ: SwitchBrew describes the 23.5.0 `fs` fix as a changed allocation size for the affected path. Whether that is a root-cause repair or a reach restriction, and which neighboring contracts still assume the old arithmetic, is exactly the [patch and neighboring contracts](#research-leads-where-to-look-next) research lead.
- **Object lifetime is the recurring class.** Use-after-free, double-free, double release of a reference, races during replacement and cancellation: BPF, IPv6, Lapse and Netctrl on PS4; driver and service bugs on NX. The OZ audit targets have the same shape — exclusive sessions whose holder dies, asynchronous operations, GPU buffer and syncpoint ownership, loader/filesystem hand-offs.

### What the earlier consoles teach, as OZ audit questions

| Failure class | Historical case | OZ audit question |
| ------------- | ---------------- | ------------------ |
| Uninitialized or default identity | NX `smhax`: identity zero treated as privileged | How does each OZ service bind caller identity, and are any checks order-dependent? |
| Exclusive session without ownership checks | NX `expLDR`: `fsp-ldr` taken over after its holder crashed | Which OZ services are single-session, and what happens when the holder dies? |
| Cross-process pointer contract | NX `nvhax`: driver ported out of the kernel with pointer operations intact | Which gsv/GPU/driver operations take raw pointers instead of IPC buffers? |
| Loader and filesystem trust disagreement | NX `nspwn` and ROhan; PS4 BD-JB path confusion; the demonstrated ns2jb loader/fs boundary | What does OZ's loader assume `fs` has verified, and can a path or format change that assumption? |
| One component trusting another's shared state | PS4 mast1c0re: the PS2 emulator's compiler trusted shared memory | Which OZ components read state that a lower-privilege process can write? |
| Asynchronous and reference-counted lifetime | PS4 Lapse, Netctrl and BPF: cancellation and replacement races | Cancellation, close and reconnect paths of every reachable OZ service |
| Privileged compatibility software | PS4 PS2 emulator and PlayStation Vue: old code in privileged positions | What NX-era code runs with system privileges in [compatibility mode](../software/compatibility.md), and what does it trust? |

The last row converts [Path D](#path-d-compare-compatibility-behavior) from a behavior-comparison exercise into a security-relevant surface: compatibility modules are, by design, older Horizon code running in new, privileged positions — the same structural situation that produced mast1c0re and Vue After Free on PS4.

[Hypothesis] The honest summary of the whole roadmap: stages 0–1 are measurement work on a demonstrated result; stage 2 is a single well-defined experiment (Path B1); stages 3–4 are large engineering efforts that pay off only after stage 2; stage 5 is the actual gap between "useful homebrew sessions" and "something like Atmosphère"; and stage 6 is beyond the current public record. A researcher who completes only stages 0–1, or who turns a game entry into a dependable per-boot re-run, has produced real results — and naming the stage a claim belongs to is the discipline that keeps such results comparable.

## Path C: investigate a new service boundary

[Hypothesis] The strongest software research direction suggested by the sources is a repeatable game entry combined with a *different* reachable system-service vulnerability. The known 23.0.1 chain proves that one such composition existed; it does not establish that another is present on 23.5.0 or any other firmware.

### 1. Map the actual foothold

Start with a working entry point and determine whether it exposes scripts, native calls or a project-specific bridge. Identify the process and its documented permissions. For each candidate service, separately record whether the game can acquire a session and whether a harmless documented query succeeds. An absent wrapper, denied session, unknown command and failed initialization are different results.

**Deliverable:** A capability matrix tied to the game, firmware, entry and library revision. If the bridge cannot perform the necessary operation, that is a blocker for this route; it is not evidence that the service is globally inaccessible.

### 2. Select a boundary worth investigating

Prioritize a service only when the entry can reach it, its operation crosses into a separate process, and its documented behavior can be tested with a valid client. Shared buffers, asynchronous requests, resource ownership, parser inputs and cancellation are useful *questions* because they require agreement between components. Determine the service process's permissions before assuming a compromise there would help load homebrew.

The published ns2jb chain is a real example of a game-reachable service boundary and later loader/filesystem trust boundary. [ReSwitched's account](https://reswitched.github.io/ReswitchedWeekly15/) gives a separate historical NX example of filesystem and loader assumptions. Neither is evidence that their specific defects remain on OZ.

### 3. Establish and vary a control

Build the smallest legitimate client for one documented operation. Record the session setup, identity available to the caller, input and output lengths, result, events, timeout and teardown. Then vary one documented condition at a time: a valid boundary-sized buffer, a permitted cancellation, a reconnect, or an equivalent path within a disposable test filesystem. Compare with the unchanged control and retain exact inputs and raw results. The [research questions](../engineering/research-questions.md) specify concrete experiments and what their outcomes would establish.

**Deliverable:** A minimal reproducible behavior difference, including negative results and inaccessible cases. A crash or changed return code is not yet proof of memory corruption, a privilege escalation or a usable loader. If a result differs between firmware versions, keep process context, entry, input and tool revision constant where possible; otherwise name the confounder.

### 4. Demonstrate the claimed capability

For any candidate finding, distinguish control of the initiating game from control of the receiving process. Establish the affected component, target version, prerequisites, repeatability, effective permissions and cleanup behavior. A useful research report states what was observed and what remains unknown; a successful request or crash alone cannot establish code execution.

### 5. Engineer the missing pieces

Even a demonstrated service-process compromise leaves work: a repeatable acquisition path, process-safe execution, a launcher and application interface, memory and graphics access where permitted, and correct cleanup. Build each against a working control. An existing game sandbox can continue to host useful apps while this longer investigation proceeds.

## Path D: compare compatibility behavior

[Reverse-engineered] SwitchBrew describes Switch 1 compatibility modules and selective adaptations on Switch 2. [Hypothesis] Their boundary between an older game's assumptions and newer services is a useful place to compare behavior; no particular new vulnerability is established by that observation.

Use a researcher-owned NX test program or suitable host that can run an equivalent benign operation on both generations. Compare one documented result at a time—such as timer behavior, a supported thread-affinity request, or an input lifecycle event—and record game, firmware, controller and process context. Where a native OZ implementation of the same operation is available, use it as an additional control. Trace a difference to a wrapper, service or application only after eliminating version and test-input differences.

**Useful result:** A minimal test plus logs that show where application-visible behavior differs. A discrepancy can be an intentional adaptation and does not establish an escape. This route may instead produce valuable porting documentation and emulator tests; see [compatibility mode](../software/compatibility.md).

## Research leads: where to look next

These are hypotheses and research priorities, not claims of new or untried vulnerabilities. The detailed controls and reporting requirements are on the [research questions page](../engineering/research-questions.md). For each idea, establish the entry, reachable interface, receiving process, required privileges and useful result before investing in a chain.

| Lead | Evidence and first useful investigation | What remains unproved |
| ---- | -------------------------------------- | -------------------- |
| Capability-rich game host | [Documented] CivSwitch and Balatro provide different game-process entries. Test a host's input, rendering, audio, networking and save interfaces using a harmless sample; compare supported game and firmware versions. | A game entry is not a system escape. An old title or embedded runtime is not necessarily vulnerable or launchable on every firmware. |
| Alternate entry to a known escalation | [Documented] [IZCIVSwitch](https://github.com/byizmysh/IZCIVSwitch/blob/main/DISCLAIMER.md) describes combining Civ7 entry with the known ns2jb filesystem stage. Compare which requests each entry can actually make. | Reusing the same escalation does not make its patched `fs` flaw work on 23.5.0. Different entry paths may have different privileges. |
| Driver and buffer boundaries | [Reverse-engineered] Historical NX [nvhax research](https://hexkyz.blogspot.com/2018/12/the-switch-memoir.html) found a pointer contract problem in a driver service. Start with a reachable, documented OZ interface and map client, service and buffer ownership; compare normal completion and supported cleanup. | No analogous OZ defect is established. A crash or permission error is not proof of a controlled write. |
| Patch and neighboring contracts | [Reverse-engineered] SwitchBrew records the ns2jb filesystem fix in 23.5.0. Compare the documented old and new behavior, then examine related reachable operations using a disposable filesystem and bounded, valid controls. | A changed check does not establish a second vulnerability, affected version or usable escalation. |
| Object identity across components | [Reverse-engineered] The ns2jb author describes a loader/filesystem trust boundary after `fs` compromise. Trace who supplies a researcher's own test object's identity, permissions and content through each supported operation. | A rename or different result is not proof of an authorization bypass; a test requiring an already-privileged `fs` session is not an unprivileged entry. |
| Asynchronous ownership | [Hypothesis] For a documented operation reachable from the chosen host, compare completion, permitted cancellation and clean close; log event order and buffer ownership. | A timeout or delayed event may be expected. A usable escalation requires a separately demonstrated defect, control and privilege. |
| Independently reachable input | [Documented] Historical PS4 [PPPwn](https://github.com/TheOfficialFloW/PPPwn) and NX wireless research illustrate different input boundaries. Inventory only interfaces actually present and reachable on the researcher's OZ device; begin with a normal exchange and documented controls. | The PS4 protocol and vulnerability are not evidence of an OZ equivalent. An accessible parser is not an exploit or homebrew loader. |
| Module version enforcement | [Reverse-engineered] NX added metadata-based module version checks in 8.1.0 after researchers showed that filesystem-privileged attackers could restore old, vulnerable modules. Check whether OZ enforces module versions and what a privileged session can observe about them. | No OZ result is established; enforcement and visibility are unknown. |
| Privileged compatibility code | [Documented] SwitchBrew describes Switch 1 compatibility modules running on Switch 2. With valid read-only controls, inventory what they trust, which services they hold and what an entry could observe. | Old privileged code is a structural risk, not a demonstrated flaw; no OZ vulnerability is established. |

The same host can be useful as a game-scoped development environment even if no escalation is found. A reusable capability probe, a minimal reproducer and negative results are valuable outcomes in their own right. [Hypothesis] For an NX-like environment, the application-slot experiment in [Path B1](#path-b1-investigate-an-nx-like-application-takeover) is the most direct next test on a supported ns2jb session.

## Path E: investigate hardware separately

[Hypothesis] A new physical fault or boot-interface research path is possible in principle, but the sources reviewed do not establish a generally available OZ equivalent of Fusée Gelée. A researcher would first need evidence for the target chip's actual boot stages, reachable interface and security state; an NX payload, fault timing or T210 memory map is not such evidence. Physical instrumentation, board access and repeatability are separate engineering problems. See [NX entry paths](nx-entry-paths.md) for the historical distinction.

This path is a long-term research question, not a prerequisite for developing a game-hosted app and not a promised consumer installation method.

## Technical details: a reusable probe

A useful common harness has a small portable core and one adapter per execution environment. Each probe should return a structured record containing a stable test name, input description, environment, setup result, operation result, observed output, cleanup result and verification level. Keep raw numeric results alongside human-readable decoding. Use timeouts for waits and label an interrupted operation **outcome unknown** rather than automatically retrying it.

| Layer | Responsibility |
| ----- | -------------- |
| Host adapter | Launch, logging, input and available timing for that game or native runtime. |
| Capability probe | Test one documented operation with a known-good control and bounded inputs. |
| Collector | Store environment and raw results; remove personal data and console-specific secrets before sharing. |
| Comparison | Compare equivalent inputs and contexts; flag unavailable or incomparable cases instead of reporting them as failures. |

No such harness is provided or verified by Coffeepot. A host-PC preview, emulator run, hardware run and measured performance result are different verification levels. Never use emulator timing as console timing.

## Limits and risks

Firmware, game versions and launcher projects change. An update may remove an entry or escalation; do not change a working research console's firmware just to compare versions. Exploit attempts can crash the console, and a failed cleanup or modified save can leave data in an unexpected state. Follow the original project's backup and recovery instructions and use disposable test data.

Do not infer that an application-process entry grants kernel privileges, that a system-process session gives boot control, or that any of these methods persists after a restart. The [staged roadmap](#from-ns2jb-to-an-atmosphere-like-environment-the-staged-roadmap) is a decomposition of a hypothesis, not a plan with known feasibility: do not cite any stage as demonstrated that is not, and remember that the demonstrated chain is tethered and firmware-specific. Report unexpected security findings responsibly and exclude personal data, keys and proprietary content from published logs.

## Sources

- [CivSwitch](https://github.com/Gezine/CivSwitch) — Civilization VII game entry and host prerequisites.
- [CivHomebrew](https://github.com/XITRIX/CivHomebrew) — game-hosted applications, `.civapp` packaging and example build workflow.
- [Moonlight-CivSwitch](https://github.com/XITRIX/Moonlight-CivSwitch) — an application adapted to the game-hosted environment.
- [Balatro RCE](https://github.com/Luminger/balatro-switch-rce) — game-save entry and Lua environment.
- [ns2jb technical write-up](https://pepsipu.com/blog/2026-10-switch2-jailbreak-ns2jb/) — demonstrated 23.0.1 game-to-system-process chain and loader boundary.
- [kurumuz/ns2jb README](https://gitlab.com/kurumuz/ns2jb/-/blob/main/README.md) — version-specific prerequisites, debugging, observed layouts and cleanup.
- [SwitchBrew system flaws](https://switchbrew.org/wiki/Switch_System_Flaws) — documented filesystem flaw and 23.5.0 fix.
- [SwitchBrew compatibility mode](https://switchbrew.org/wiki/Switch_2:_Compatibility_Mode) — observed compatibility modules and adjustments.
- [ReSwitched Weekly 15](https://reswitched.github.io/ReswitchedWeekly15/) — historical NX service and loader-boundary research.
- [HBLauncher](https://github.com/ravensclawx/HBLauncher) — native launcher and project-specific application examples.
- [IZCIVSwitch disclaimer](https://github.com/byizmysh/IZCIVSwitch/blob/main/DISCLAIMER.md) — project-described Civ7 entry and reuse of the known filesystem stage.
- [The Switch: a memoir](https://hexkyz.blogspot.com/2018/12/the-switch-memoir.html) — historical NX driver process and pointer-boundary research.
- [SciresM — kernel exploitation write-up](https://gist.github.com/SciresM/425aa51f34f2dec68c97848e45dd17d9) — historical NX kernel primitive chain, used for the level-6 comparison.
- [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) — NX custom firmware components (Fusée, Exosphère, Stratosphère, Troposphère) used to decompose the roadmap.
- [Ozone](https://github.com/alula/Ozone) — Atmosphère component porting attempt and its stated limits.
- [libnx-ounce](https://github.com/alula/libnx-ounce) — libnx port toward OZ, referenced by the NX comparison.
- [Nereba](https://github.com/pixel-stuck/nereba) and [Caffeine](https://github.com/liuervehc/caffeine) — historical software-only NX custom-firmware boots re-triggered after cold boot.
- [SwitchBrew 8.1.0](https://switchbrew.org/wiki/8.1.0) — module version enforcement added after selective downgrading.
- [CTurt — mast1c0re, part 2](https://cturt.github.io/mast1c0re-2.html) — PS4 emulator compiler shared-state trust failure.
- [SpecterDev — PS4 5.05 BPF write-up](https://specterdev.ca/2018/ps4-505-kern-exploit-writeup/) — patch-versus-reach and object-lifetime case history.
- [PS4 vulnerability registry](https://www.psdevwiki.com/ps4/Vulnerabilities) — patch-versus-reach and object-lifetime case history used for comparison.
- [PPPwn](https://github.com/TheOfficialFloW/PPPwn) — historical PS4 network entry methodology, not an OZ vulnerability.
