# Threads and multiple cores on the 3DS

A 3DS program starts with one thread on the application core, and most homebrew never needs more. Extra threads help when work can run *beside* the main loop — audio decoding, asset loading, geometry preparation — but the 3DS's cores are not equal: on an [Old 3DS](../glossary.md#old-new-3ds) the second core (the **[syscore](../glossary.md#appcore-syscore)**) is shared with the operating system and only lends your program a time slice, and **New 3DS:** a third core is fully usable while the fourth is not. This page explains which cores you can use and how, how the scheduler treats priorities, which synchronisation primitives libctru offers, and a worker-thread pattern that avoids the usual stalls and shutdown hangs.

Background: [kernel scheduling](../software/kernel.md#scheduling), [CPU](../hardware/cpu.md). Measuring the effect: [performance](performance.md).

## Before you start

- Checked against libctru 2.7.1 and Luma3DS v13.5 source. Code fragments use real API names; they have not been run on hardware for this page (Old 3DS: not run; New 3DS: not run).
- The scheduling details marked `[reverse-engineered]` come from comments by TuxSH in Luma3DS's process-manager reimplementation, which their author describes as untested.

## Which cores you can use

| Core | Old 3DS | New 3DS | Notes |
| ---- | ------- | ------- | ----- |
| 0 (application core) | Yours | Yours | Always available; the main thread runs here |
| 1 (system core) | One thread, after `APT_SetAppCpuTimeLimit` | Same | Time-sliced with system modules |
| 2 | — | Yours, if the exheader allows it (`.3dsx` under Luma3DS: yes) | Not time-sliced with system modules [reverse-engineered] |
| 3 | — | Not for applications | |

[documented: libctru `thread.h`; Luma3DS `hbldr.c`]

`threadCreate(entry, arg, stack_size, prio, core_id, detached)` takes `core_id` 0–1 on an Old 3DS (**New 3DS:** 0–3), `-1` for "any core in the process's affinity" or `-2` for the exheader's default; it returns `NULL` on failure — always check. Detect the model at run time with `APT_CheckNew3DS(&isNew)`.

### Core 1: borrowing the system core

1. Call `APT_SetAppCpuTimeLimit(percent)` once, early, before creating the thread; read back the granted value with `APT_GetAppCpuTimeLimit(&p)`.
2. Create **one** thread with `core_id` 1. libctru documents that, with a time limit set, "it is possible to create a single thread on this core".
3. Without step 1, the kernel refuses application threads on core 1 (since system version 2.1) [reverse-engineered: Luma3DS `pm/source/reslimit.c`].

For a `.3dsx` under Luma3DS the maximum is 89% [documented: `hbldr.c`]. How the share is applied [reverse-engineered]: in the "single" scheduling mode used for applications, core 1's time is cut into 25 ms slices; your thread gets *percent*% of each slice, system modules share (90 − *percent*)%, and 10% is left for other threads. Luma3DS's own comments on this model warn that the durations might be off by a factor of 2, that nothing was tested, and that "single" mode is half-broken because of a kernel bug, so treat the 25 ms slice as an untested model, not a measured fact. Practical consequences:

- Work handed to a core-1 thread can wait up to a slice before it starts. Use core 1 for throughput (decoding ahead, building next frame's data with a frame of slack), not for anything that must finish within a few milliseconds.
- A large share slows the system modules your program talks to. A third-party measurement on an Old 3DS saw `DSP_FlushDataCache` rise from ~0.1 ms to 1–5 ms at 80% [reported: libctru issue #556]. Prefer the kernel's `svcFlushProcessDataCache` from code that runs while a share is active ([memory and cache](memory-and-cache.md#the-functions)), and tune the percentage by measurement.

> Note: how many threads fit on core 1. libctru's `thread.h` says that with `APT_SetAppCpuTimeLimit` set "it is possible to create a single thread on this core". This page follows libctru: plan for **one** application thread on core 1 on an Old 3DS, check `threadCreate` for `NULL`, and put multiple jobs on that one thread's queue. With the "single" scheduling mode enabled, Luma3DS's `reslimit.c` is explicit that only one application thread is allowed to be created on core 1, so a second creation fails [reverse-engineered: Luma3DS `pm/source/reslimit.c`].

Two well-known ports illustrate a common placement: the Super Mario 64 3DS port runs its audio thread on core 1 on Old 3DS and core 2 on New 3DS `[reported]` (its README, quoted [below](#when-borrowing-core-1-can-make-the-game-slower)). That is a design choice for that program, not a rule; measure your own.

### When borrowing core 1 can make the game slower

The share you request is taken from the system modules, and your program depends on some of them (GPU service, DSP, file system, APT). The mechanism is `[reverse-engineered]` from Luma3DS's `pm/source/reslimit.c` comments: in the single scheduling mode applications get, core 1 is cut into 25 ms slices; your thread gets *percent*% of each slice, system modules share (90 - *percent*)%. A bigger *percent* therefore means longer waits for every system request you make. The one number this wiki has is third-party: `DSP_FlushDataCache` rose from ~0.1 ms to 1-5 ms at 80% (libctru issue #556, Old 3DS) `[reported]`. The issue is about `DSP_FlushDataCache` only; do not read it as the cost of every service.

> Unknown: 3dbrew's wording on this trade-off was not checked for this page.

The trade-off is therefore: a worker on core 1 removes work from core 0, but starves services that core 0 calls. Only a total-frame-time measurement shows which wins (see [the protocol](#proving-a-worker-improves-frame-time)).

One real port as a data point, `[reported]`: the G-Diffuser F-Zero X port's postmortem lists its Old 3DS layout as core 0 for the game plus **core 1 with a 30% share for audio**, and core 0 plus core 2 on a New 3DS ([source](https://hypnotize.works/gdx-3ds/postmortem/native.html), read directly; entry on scheduling, 2026). It gives no study of other percentages, so 30% is a choice, not a finding. The Super Mario 64 3DS port README (Wyatt-James) says its audio thread runs on core 1 on an Old 3DS and core 2 on a New 3DS and needs Luma 10.1.1 or higher; the README does not mention `APT_SetAppCpuTimeLimit` or a percentage `[reported]`.

### Choosing a worker workload and a percentage

Good candidates share three properties: the work is **independent** of the frame being built (audio mixing, decoding ahead, next-frame vertex data), it is **bounded** (a known maximum per job), and its result is needed **a frame or more later**. Poor candidates: anything the main thread waits for in the same frame (the slice delay can be up to 25 ms [reverse-engineered]), and anything that makes many service calls itself.

A starting procedure, all `[hypothesis]` until run:

1. Measure the job's CPU time on core 0 first (ticks around it, worst and median).
2. Estimate the share needed: job time per frame / frame time. A job of 3 ms in a 16.7 ms frame needs about 18% of core 1 as a floor; add slack because the slices are 25 ms and the thread cannot run while system modules hold theirs.
3. Start at the smallest share above that (or 30%, the G-Diffuser audio choice above, for audio); never default to the maximum of 89.
4. Raise it only while the worker misses its deadline *and* the main thread's service calls (GPU flush, file reads, DSP calls) stay at their baseline.

### Avoiding contention with the main thread

- **Share nothing hot.** Pass work by value or through a single-producer queue; keep data written by one core on its own 32-byte lines ([false sharing](cpu-optimization.md#memory-access-patterns)).
- **Keep lock hold times tiny, and never hold a lock across a service call.** libctru's locks have no priority inheritance, so a low-priority holder blocks higher-priority waiters (see [primitives](#synchronisation-primitives)).
- **Audio locks.** `[reported]` G-Diffuser's 09-29 entries record a case where the game thread waited on a lock the audio thread held while synthesising: its `aud` metric was 25.8 ms, which the page says was confirmed on Old 3DS hardware as audio-lock wait, and after the lock was narrowed it fell to 0.2 ms; the page's wall-time figures for the two runs were 88 ms (gameplay) and 67.8 ms (race), which differ in scene and other changes, so they are not a controlled before/after of the lock. Takeaway for any port: hold an audio lock only to copy parameters or swap a buffer pointer; synthesise outside it. Other stalls recorded there (a synchronous SD log flush of 26-270 ms on the main thread) are covered in [performance](performance.md#real-hardware-profiling-cookbook).

### Proving a worker improves frame time

A worker that makes the profile look better can still make the game slower. The protocol (record fields as in [testing on hardware](testing-on-hardware.md#running-a-performance-experiment)):

1. **Fix the scene** (a recorded input script or a save state) and the build. Warm up 5 seconds.
2. **Variants:** A = no worker (the job runs inline on core 0); B = worker on core 1 at percentage P1; C = worker at P2; and D = worker on core 0 at lower priority (a control: shows the benefit of threading itself versus just changing the order). **New 3DS:** add the core 2 variant, separately.
3. **Metric:** the frame-time distribution (p50, p95, p99, worst) from the [cookbook](performance.md#real-hardware-profiling-cookbook), the count of missed frames, **and** the per-stage times of main-thread service calls (GPU flush, file reads, DSP calls), so a regression hidden by an overall improvement is visible.
4. **Runs:** at least 5 per variant, alternating A and B, with a fresh boot noted separately.
5. **Accept** B only if its median and p99 improve by more than the run-to-run spread of A *and* the missed-frame count does not rise *and* the output is identical. Otherwise keep A, or try a different P.

[`membench`](../benchmarks/README.md#membench) has no built-in variant with `APT_SetAppCpuTimeLimit(80)`; the benchmark README lists that call as a variant to add by hand before a run, and it has not been run. A scene-level worker benchmark is a [planned experiment](../benchmarks/README.md#planned-experiments), not written.

### Core 2 (New 3DS only)

> **New 3DS:** this section applies only to a New 3DS; an Old 3DS has no core 2.

A `.3dsx` may create threads on core 2 because Luma3DS's generated exheader sets the "access core 2" flag (`0x2000`) [documented: `hbldr.c`, `thread.h`]. The portable plan is a core-1 worker on an Old 3DS; **New 3DS:** you may use core 2 for the main worker instead, with the core-1 or core-0 fallback elsewhere.

## Priorities and scheduling

- Userland priorities run from `0x18` to `0x3F`; **lower numbers mean higher priority**. The main thread usually has `0x30`; read it with `svcGetThreadPriority(&p, CUR_THREAD_HANDLE)` and set workers relative to it [documented: `thread.h`].
- On each core the kernel runs the highest-priority ready thread. A thread keeps the core until it blocks, sleeps or makes a call that reschedules; a higher-priority thread becoming ready can preempt it ([kernel](../software/kernel.md#scheduling)). Threads of equal priority are not time-sliced against each other.
- Consequences: a high-priority thread that never blocks starves everything below it on its core, including the main loop; and a worker at the same priority as the main thread on core 0 only runs when the main thread blocks (for example while `C3D_FrameBegin` waits for the GPU).
- Never wait by spinning or by `svcSleepThread(0)` in a loop; block on a synchronisation object.

## Synchronisation primitives

libctru provides lightweight user-mode primitives built on the kernel's address arbiter (a futex-like wait on a memory word), plus the kernel objects themselves [documented: `synchronization.h`]:

| Primitive | Use |
| --------- | --- |
| `LightLock` | Mutex for short critical sections (`LightLock_Init/Lock/TryLock/Unlock`) |
| `RecursiveLock` | Mutex the same thread may take repeatedly |
| `CondVar` | Wait for a condition while holding a `LightLock` (`CondVar_Wait`, `CondVar_WaitTimeout`, `CondVar_Signal`, `CondVar_Broadcast`) |
| `LightEvent` | Signal another thread to wake (`RESET_ONESHOT` or `RESET_STICKY`; `LightEvent_Wait`, `WaitTimeout`, `Signal`, `Clear`, `Pulse`) |
| `LightSemaphore` | Counted resource (`Acquire`, `TryAcquire`, `Release`) |
| `__ldrex`/`__strex` (and `h`/`b` variants), C11 `<stdatomic.h>` | Lock-free counters and flags |
| `__dmb()`, `__dsb()`, `__isb()` | Memory barriers (CP15 operations on ARMv6K) |
| Kernel events, mutexes, semaphores, timers (`svcCreateEvent`, …) | Waiting on several objects at once (`svcWaitSynchronizationN`), or waiting together with service handles |

The libctru primitives do not implement priority inheritance ([kernel](../software/kernel.md#synchronization)): keep critical sections short when threads of different priorities share a lock. Standard `pthread`, C11 threads and `std::thread` are supported experimentally since libctru 2.3.0.

## A worker-thread pattern

A job queue with one worker, woken by an event, with a synchronised, bounded shutdown. All state lives under one lock; the stop flag is only read or written while holding it, so no `volatile` is needed.

```c
#include <3ds.h>
#include <stdbool.h>
#include <stdint.h>

#define QUEUE_LEN 16
typedef struct { void (*fn)(void *); void *arg; } Job;

typedef enum { JOBS_IDLE, JOBS_RUNNING, JOBS_STOPPING, JOBS_STOPPED } JobsState;

static Job queue[QUEUE_LEN];
static int q_head, q_tail;            // protected by q_lock
static JobsState q_state = JOBS_IDLE; // protected by q_lock
static LightLock q_lock;
static LightEvent q_wake;             // RESET_ONESHOT
static Thread worker;

static void worker_main(void *unused)
{
    (void)unused;
    for (;;) {
        LightEvent_Wait(&q_wake);
        for (;;) {
            LightLock_Lock(&q_lock);
            if (q_head == q_tail) {
                bool quit = q_state != JOBS_RUNNING; // checked under the lock
                LightLock_Unlock(&q_lock);
                if (quit) return;                    // queue drained and stopping
                break;
            }
            Job job = queue[q_head];
            q_head = (q_head + 1) % QUEUE_LEN;
            LightLock_Unlock(&q_lock);
            job.fn(job.arg);                         // run outside the lock
        }
    }
}

bool jobs_start(int core, int prio)
{
    LightLock_Init(&q_lock);
    LightEvent_Init(&q_wake, RESET_ONESHOT);
    q_head = q_tail = 0;
    q_state = JOBS_RUNNING;
    worker = threadCreate(worker_main, NULL, 32 * 1024, prio, core, false);
    if (!worker) { q_state = JOBS_IDLE; return false; } // caller falls back to another core
    return true;
}

bool jobs_push(void (*fn)(void *), void *arg)
{
    LightLock_Lock(&q_lock);
    int next = (q_tail + 1) % QUEUE_LEN;
    bool ok = q_state == JOBS_RUNNING && next != q_head; // refuse when stopping or full
    if (ok) { queue[q_tail] = (Job){ fn, arg }; q_tail = next; }
    LightLock_Unlock(&q_lock);
    if (ok) LightEvent_Signal(&q_wake);
    return ok;
}

// Returns true if the worker exited and was freed. Returns false on timeout:
// the thread is still running, so its stack and the queue must stay valid.
bool jobs_stop(s64 timeout_ns)
{
    LightLock_Lock(&q_lock);
    if (q_state != JOBS_RUNNING) { LightLock_Unlock(&q_lock); return q_state == JOBS_STOPPED; }
    q_state = JOBS_STOPPING;                         // from now on jobs_push fails
    LightLock_Unlock(&q_lock);
    LightEvent_Signal(&q_wake);

    if (R_FAILED(threadJoin(worker, (u64)timeout_ns))) return false; // do NOT threadFree
    threadFree(worker);
    worker = NULL;
    LightLock_Lock(&q_lock);
    q_state = JOBS_STOPPED;
    LightLock_Unlock(&q_lock);
    return true;
}
```

Verification: builds (compile only, `-Wall -Wextra -O2 -mtp=soft`, no warnings) with devkitARM r68 GCC 16.1.0 and libctru 2.7.1-1, inside a stub `main` that starts, pushes one job and stops. Not run on hardware or an emulator.

Shutdown contract:

- **Ownership.** The thread that called `jobs_start` owns `worker` and is the only one that may call `jobs_stop`. Jobs already queued when stopping begins are still run; later `jobs_push` calls return `false`, so the caller must free any argument it did not hand over.
- **Timeout.** `threadJoin` with a finite timeout returns a failure result if the worker has not finished. Then the worker may still be running a job. Do not `threadFree` it (that would free the stack it runs on), and do not kill it: libctru has no safe thread-cancel, and forcible killing can leave a lock held or a job half-finished. Instead keep the queue, the lock, the event and every buffer a job uses alive (static or leaked on purpose), report the failure, and either retry `jobs_stop` later or exit the process, where the kernel reclaims everything. A leaked worker must never touch memory you freed.
- **Jobs must be bounded too.** A join can only time out sensibly if jobs finish in finite time; long jobs should poll their own cancel flag.
- Evidence: the semantics of `threadJoin`, `threadFree` and `LightEvent` are read from libctru `source/thread.c` and `source/synchronization.c` `[documented]` (see Thread lifetime below). The stop-flag-under-lock argument is ordinary mutex reasoning; it has not been stress-tested on hardware `[hypothesis]` that no lost wakeup occurs: `LightEvent_Signal` after setting state is sticky until the worker's next wait, and the worker re-checks the queue and state after every wake.

Design notes:

- The worker blocks in `LightEvent_Wait` when there is nothing to do, so it costs no CPU time and does not hold back system modules on core 1.
- Jobs report completion through their own mechanism (a flag the main loop checks, or a second event); never let the main loop wait on a job it needs *this* frame if the worker is on core 1.
- Keep thread stacks modest: libctru allocates each thread's stack, together with its control block and thread-local storage, from the application heap with `memalign` [documented: `source/thread.c`].

## Thread lifetime

[documented: libctru `source/thread.c`]

- A thread ends by returning from its function or calling `threadExit(rc)` — never `svcExitThread` directly. libctru marks the thread *finished* just before the kernel exit call.
- `threadJoin(t, timeout_ns)` returns at once if the thread is already marked finished; otherwise it waits on the kernel thread handle.
- `threadFree(t)` releases the handle and the memory, including the stack, and does nothing if the thread has not finished. Never free a thread whose join timed out.
- A detached thread (`detached = true`, or `threadDetach`) frees itself; do not join or free it.
- Before tearing down anything a worker uses (GPU buffers, audio, files), stop it, wait for it, and only then release the resources.
- Only one thread should run `aptMainLoop()` and react to HOME, sleep and exit requests.

A producer/consumer queue also constrains exit order. Stop new production, drain pending work while the required consumer is alive, signal workers and join them before freeing their state. A timeout is not evidence that a thread has stopped: do not free its handle or shared resources while it may still run. HGSS documented a hang from joining its geometry worker before a drain that depended on it [reported: project S16, November 2026; [case study](case-studies/case-study-hgss-port.md#interrupts-callbacks-and-shutdown)].

For a port that emulates a burst of scanline interrupts, measure handler execution and scheduling separately. The HGSS port reported many costly thread switches during its H-blank walk and deferred them while preserving dispatch. This is application-specific: validate event ordering and all intermediate-state requirements before attempting it [reported: Old 3DS session 20, November 2026; same case study].

## Lessons from ported games

- **Move GPU command recording to a worker.** SRB2 3DS has the game thread push draw packets into a ring of 8,192 slots and a worker thread issue the citro3d calls; it chooses the worker's priority by trying `0x32` upward until `threadCreate` succeeds, then raises the main thread's priority ([SRB2](case-studies/case-study-srb2-3ds.md)). The worker runs on core 2 on a New 3DS and on core 1 on an Old 3DS, after calling `APT_SetAppCpuTimeLimit(30)` and then `APT_SetAppCpuTimeLimit(40)` on an Old 3DS [documented: `srb2_3ds/src/nds/i_video.c`]. **New 3DS:** core 2 is the default there; the core-1 path is the Old 3DS path.
- **Overlap the present with the next tick.** sm64ds-enhanced builds frame N on a worker (core 2, a New 3DS core) while the game thread ticks N+1; on an Old 3DS the worker is on core 0 at one priority below the game thread (`prio + 1`, a higher number and so lower priority). It moves the bottom-screen scan (about 7 ms by its comment) to its own double-buffered worker `[documented]` ([SM64 DS](case-studies/case-study-sm64ds-enhanced.md)).
- **A watchdog thread must outrank the thread it watches.** A spinning game thread starves a lower-priority log writer, so sm64ds-enhanced runs a watchdog that wakes once a second, reports a stall after 4 seconds and flushes the SD log itself (see [debugging](debugging.md)). The watchdog priority is capped at `0x19` (`wprio = prio > 0x19 ? 0x19 : prio`), so for a game thread at `0x30` it runs at `0x19`, far above the game thread, not one step above it [documented: `watchdog3ds.cpp`].
- **Optional audio worker.** Daedalus runs audio decoding on an 8 KB-stack worker at priority `0x18` on core 2 on a New 3DS and inline on the calling thread on an Old 3DS ([Daedalus](case-studies/case-study-daedalus-3ds.md)).
- **Vril keeps the frame on the main thread, and still creates threads.** Vril runs `Host_Frame` inside `aptMainLoop` on the application core, and it also creates an `iruserThread` (priority `0x28`, core 0) for the Circle Pad Pro and a `music_thread` (priority `0x2C`, core -2) for music [documented: `circle_pad_pro.c`, `music.c`] ([Vril](case-studies/case-study-vril-engine.md)).

## Technical details

- `threadCreate` rounds the stack size up to 8 bytes (more if the TLS alignment requires) and copies initialised TLS data into the new thread's block; standard input/output streams are inherited.
- Core-1 CPU-time limit (kernel resource limit type 9): 0 forbids application threads on core 1; 1–89 is a percentage; values of 10000 and above exempt applets; the kernel reschedules when the value is set below 90 ([kernel](../software/kernel.md#resource-limits-and-arbitration)).
- `LightLock` and the other light primitives use `syncArbitrateAddress` → `svcArbitrateAddressNoTimeout` on a process-wide arbiter created by libctru (the with-timeout forms use `svcArbitrateAddress`).

## Pitfalls

- **Creating the core-1 thread before `APT_SetAppCpuTimeLimit`**: `threadCreate` returns `NULL`.
- **Two application threads on core 1**: the second creation fails.
- **Assuming core 2 exists** (it exists only on a New 3DS): always check the model and the return value.
- **A worker at higher priority than the main thread that polls**: the main loop stalls.
- **Sharing a cache line between threads on different cores** that both write it: slow, because the line moves between the cores' caches.
- **Freeing a thread after a timed-out join**: use-after-free of its stack.

## Open questions

- Measured scheduling delay for a core-1 thread at several time-limit percentages (a thread recording gaps in `svcGetSystemTick`).
- Whether threads on core 2 see any interference from system activity.

## Sources

- [libctru](https://github.com/devkitPro/libctru) — `thread.h`, `source/thread.c`, `synchronization.h`, `source/synchronization.c`, `services/apt.h`.
- [Luma3DS](https://github.com/LumaTeam/Luma3DS) — `sysmodules/loader/source/hbldr.c` (3DSX core access and CPU-time descriptor), `sysmodules/pm/source/reslimit.c` (scheduling and CPU-time notes).
- [libctru issue #556](https://github.com/devkitPro/libctru/issues/556) — DSP flush latency under a core-1 share.
- [sm64-port (3DS branch) README](https://github.com/thearst3rd/sm64-port/blob/3ds-port/README.md) — core placement of the audio thread in a real port.
- [Wyatt-James/sm64-3ds-port](https://github.com/Wyatt-James/sm64-3ds-port) — README fetched for this update: audio thread on core 1 (Old 3DS) / core 2 (New 3DS), Luma 10.1.1+, no mention of `APT_SetAppCpuTimeLimit`.
- [G-Diffuser: Road to 60, All Over Again](https://hypnotize.works/gdx-3ds/postmortem/native.html) — `[reported]` Old 3DS core layout (core 1 at 30% for audio), audio-lock wait figures.
