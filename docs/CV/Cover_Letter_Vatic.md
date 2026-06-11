NATSAGNYAM NAMKHAI (NATSKA)
nanyam22@gmail.com | +44 7510 268289 | github.com/Natsagnyam

June 11, 2025

Vatic Labs Hiring Team
Low Latency C++ Engineer — New York

---

Dear Hiring Manager,

I am writing to apply for the Low Latency C++ Engineer position at Vatic Labs. Over the past two decades, I have built deterministic execution infrastructure—from bare-metal power grid controllers to custom kernel-bypass network data planes—by eliminating every abstraction that stands between software and silicon. Your job posting describes exactly the kind of work I have spent my career doing, and I am eager to bring that systems-level discipline to Vatic's trading platform.

**What I built for this application:**

Last week, I designed and implemented the **Natska_Rule++ HFT Engine**, a kernel-bypass-ready lock-free SPSC ring buffer in C++20 with hand-written x86-64 assembly. It is not a toy. It is a structural demonstration of the exact constraints your team faces daily:

- **No malloc in the hot path.** The entire ring buffer is a static `alignas(64) Packet[4096]`—256 KB, L2-cache-resident.
- **No modulo operator.** Index wrapping uses bitwise masking: `index &= (size-1)`.
- **No atomic battle.** Producer and consumer controls sit on independent 128-byte cache lines with `alignas(128)` padding, eliminating false sharing under MESI.
- **Explicit memory ordering.** `std::atomic_thread_fence` with `release`/`acquire` semantics, backed by assembly `sfence`/`lfence` in the critical sections.
- **Zero kernel noise.** `mlockall`, `SCHED_FIFO` priority 99, physical core pinning via `pthread_setaffinity_np`, and NUMA-aware allocation.
- **x86-64 assembly primitives.** Hand-written `natska_asm.S` with `pause`, `rdtscp`, `mfence`, `clflush`, and prefetch hints—15 routines total.

**Measured performance on an Intel i3-4xxx @ 3.60 GHz (desktop hardware, Ubuntu 22.04, GCC 13.3.0):**

| Metric | Result |
|--------|--------|
| **p50 Latency** | **140 ns** |
| **p99 Latency** | **310 ns** |
| **Throughput** | 999,444 packets/sec (rate-limited, 1M pps target) |
| **CPU Pinning** | Producer: CPU 1, Consumer: CPU 2 |
| **Scheduling** | SCHED_FIFO priority 99/98 |

81.5% of packets fall within 120–170 ns. The 0.10% tail at 1–64 μs is attributable to Linux timer interrupts on a desktop system—something `isolcpus` and `nohz_full` would eliminate on a production trading server.

The architecture is structured for **Solarflare Onload/TCPDirect** integration: the producer loop is ready to replace `try_push()` with `onload_recv()`, and the consumer loop is ready to replace `try_pop()` with `onload_send()` using hardware timestamping via PTP. The repository is live at **github.com/Natsagnyam/vatic-Labs-hft-zeroKernelNoise**.

**Why Vatic Labs:**

I have spent my career building systems where a missed deadline means physical damage—generator protection relays, infant ventilator PID loops, power grid excitation controllers. The stakes in HFT are different, but the engineering discipline is identical: eliminate jitter, measure everything, and never trust the OS to do the right thing in the hot path.

Your posting mentions x86 assembly as "desirable." For me, it is not optional. When the compiler cannot guarantee that a `std::atomic_thread_fence` will not be reordered with adjacent instructions, I write the fence in assembly. When `std::this_thread::yield()` costs 500 ns, I use `pause` and calibrate the spin count against TSC. When a cache line is 64 bytes but the control structure is 128, I pad to 128 because the next generation of CPUs might have 128-byte lines, and I do not want to revisit this decision in three years.

I am also deeply familiar with the hardware stack from a latency perspective. My previous work includes a **driverless user-space NIC data plane** using Linux VFIO and IOMMU, with 1GB hugepages to eliminate TLB misses, and a custom DMA descriptor ring with 124-byte structural isolation between software tracking pointers and hardware DMA registers. I have built proprietary RTOS schedulers in assembly and C, and I have ported Yocto Linux images from scratch for ARM SoCs. I understand the full spectrum—from FPGA timing constraints to kernel module debugging to C++20 memory model semantics.

**What I bring:**

- **Systems intuition:** I know why `memory_order_relaxed` is safe on x86-64 TSO but dangerous on ARM, and why `volatile` is insufficient for C++11+.
- **Measurement discipline:** I do not optimize without `perf`, `rdtscp`, and nanosecond-scale histograms. Averages lie; percentiles tell the truth.
- **Production pragmatism:** I know when to drop a packet rather than block, when to burn CPU rather than yield, and when a 10 ns optimization is worth a week of work.
- **Cross-domain experience:** From 78K microcontrollers to 32-bit V850 to ARM Cortex-M0+ to Intel x86-64, I have translated control logic across architectures and maintained deterministic timing throughout.

I am currently based in London and hold dual British-Mongolian citizenship. I am prepared to relocate to New York immediately for this role. My references include Prof. Peter Crossley (Director of EPSRC, University of Manchester), Richard Ierna (pioneer of digital AVR systems), and Douglas Cope (Engineering Manager, EES Ltd).

I would welcome the opportunity to discuss how my infrastructure-first approach—proven in power grids, medical devices, and now in a kernel-bypass HFT engine—can contribute to Vatic Labs' trading systems. The Natska_Rule++ repository is available for your review, and I am happy to walk through the code, the benchmarks, or the design trade-offs at your convenience.

Thank you for your time and consideration.

Sincerely,

Natsagnyam Namkhai (Natska)
nanyam22@gmail.com
+44 7510 268289
github.com/Natsagnyam

---

**Attachments:**
- CV: Natska_CV_Low_Latency.pdf
- Technical Addendum: Natska_Vatic_Addendum.md
- Live Repository: github.com/Natsagnyam/vatic-Labs-hft-zeroKernelNoise
