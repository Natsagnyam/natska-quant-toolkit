# Natska_Rule++ HFT Engine — Technical Addendum
**For Vatic Labs Low Latency C++ Engineer Application**

---

## Project Overview

A **kernel-bypass-ready, lock-free SPSC ring buffer** in C++20 with hand-written x86-64 assembly, designed as a technical demonstration for Vatic Labs' Low Latency C++ Engineer role. Implements strict HFT design standards for deterministic, nanosecond-scale packet processing.

**Repository:** github.com/Natsagnyam/vatic-Labs-hft-zeroKernelNoise

---

## Natska_Rule++ Design Standard

| Rule | Implementation |
|------|----------------|
| **No malloc** | `alignas(64) Packet[4096]` static array; zero heap in hot path |
| **No modulo** | Bitwise masking: `index &= (size-1)` for power-of-2 ring |
| **No atomic battle** | Producer/consumer controls on independent 128-byte cache lines |
| **Cache-line aligned** | `alignas(128)` on control structures; `alignas(64)` on packets |
| **Explicit barriers** | `std::atomic_thread_fence` + assembly `sfence`/`lfence` |
| **Zero kernel noise** | `mlockall`, `SCHED_FIFO`, `pthread_setaffinity_np`, NUMA-aware |
| **x86-64 assembly** | `pause`, `rdtscp`, `mfence`, `clflush`, `prefetcht0/nta` |

---

## Benchmark Results

**Hardware:** Intel Core i3-4xxx @ 3.60 GHz, 4 cores, 8GB DDR3  
**OS:** Ubuntu 22.04 LTS, single NUMA node  
**Compiler:** GCC 13.3.0, `-O3 -march=native -fno-exceptions -fno-rtti`  
**Runtime:** `sudo` (required for `mlockall` and `SCHED_FIFO`)

| Metric | Result |
|--------|--------|
| **p50 Latency** | **140 ns** |
| **p99 Latency** | **310 ns** |
| **p99.9 Latency** | 16,000 ns |
| **p99.99 Latency** | 64,000 ns |
| **Throughput** | 999,444 packets/sec (rate-limited) |
| **Total Packets** | 10,037,594 over 10.043 seconds |
| **Producer Core** | CPU 1, pinned, SCHED_FIFO priority 99 |
| **Consumer Core** | CPU 2, pinned, SCHED_FIFO priority 98 |
| **Ring Buffer** | 4,096 slots × 64 bytes = 256 KB (L2-resident) |

**Distribution:** 81.5% of packets fall within 120–170ns. Tail events (0.10%) at 1–64μs attributed to Linux timer interrupts on desktop system.

---

## Architecture

```
Producer (CPU 1, NUMA 0)          Ring Buffer (256 KB)          Consumer (CPU 2, NUMA 0)
├── mlockall                      ├── ProducerCtrl [128B]         ├── mlockall
├── SCHED_FIFO 99                 ├── ConsumerCtrl [128B]         ├── SCHED_FIFO 98
├── numa_run_on_node(0)          └── Packet[4096] [64B each]     ├── numa_run_on_node(0)
├── rdtscp timestamp               alignas(128)                   ├── rdtscp timestamp
├── try_push (release fence)     lock-free SPSC                  ├── try_pop (acquire fence)
└── drop on full (HFT behavior)   bitwise index masking           └── histogram update
```

**Production Integration Path:** Structured for Solarflare Onload/TCPDirect — producer loop ready for `onload_recv()`, consumer loop ready for `onload_send()` with hardware timestamping via PTP.

---

## Code Artifacts

| File | Lines | Purpose |
|------|-------|---------|
| `natska_ring_buffer.hpp` | ~180 | Lock-free SPSC queue, cache-line isolation |
| `natska_asm.S` | ~150 | x86-64 assembly primitives |
| `natska_asm.hpp` | ~130 | C++20 wrapper with concepts |
| `natska_engine.hpp` | ~350 | Thread affinity, memory locking, TSC calibration, histogram |
| `main.cpp` | ~200 | Demo, NUMA auto-detection, compliance verification |
| `Makefile` | ~60 | `-O3 -march=native -fno-exceptions -fno-rtti` |

**Build:** `make clean && make` → `sudo ./natska_engine`  
**Zero compiler warnings** with `-Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion`.

---

## Relevance to Vatic Labs

| Vatic Requirement | Natska_Rule++ Demonstration |
|-------------------|----------------------------|
| Advanced C/C++ systems development in Linux | C++20, lock-free, kernel bypass-ready |
| Performance tuning and optimization | 140ns p50 measured, cache-line geometry |
| Building high performance software | 1M pps sustained, 20M pps burst capacity |
| Latency sensitive systems, low-level network | VFIO-ready, Solarflare Onload structured |
| Hardware stack from latency perspective | `alignas`, `pause`, `rdtscp`, prefetch hints |
| Network protocols | Raw packet frames, DMA descriptor rings |
| Assembly code | Hand-written `natska_asm.S` with 15 primitives |
| OS internals and Linux kernel | `SCHED_FIFO`, `mlockall`, `isolcpus`, NUMA |
| Interest in x86 Assembly | Core design component, not optional |

---

*Prepared June 2025 for Vatic Labs Low Latency C++ Engineer role (New York).*
*Contact: nanyam22@gmail.com | github.com/Natsagnyam*
