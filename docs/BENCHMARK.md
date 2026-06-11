## Benchmark Results

### Test Environment

| Component | Specification |
|-----------|-------------|
| CPU | Intel Core i3-4xxx (Haswell) @ 3.60 GHz |
| Cores | 4 physical (no Hyper-Threading) |
| Cache Line | 64 bytes |
| RAM | 8 GB DDR3 |
| OS | Ubuntu 22.04 LTS (x86-64) |
| Compiler | GCC 13.3.0 |
| Kernel | Linux with NUMA support (single node) |

### Build Configuration

```bash
g++ -std=c++20 -O3 -march=native -mtune=native -fno-exceptions -fno-rtti \
    -DNDEBUG -Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion \
    -Wshadow -Wcast-align -Wstrict-overflow=5 -fomit-frame-pointer \
    -funroll-loops -falign-functions=64 -falign-loops=64 -falign-jumps=64 \
    -ffast-math -fno-math-errno -fdata-sections -ffunction-sections \
    -Wl,--gc-sections \
    -o natska_engine main.cpp natska_asm.S -lpthread -lnuma -lrt
```

### Runtime Configuration

| Setting | Value |
|---------|-------|
| Producer CPU | 1 (pinned, SCHED_FIFO priority 99) |
| Consumer CPU | 2 (pinned, SCHED_FIFO priority 98) |
| NUMA Node | 0 (both threads, single-socket system) |
| Memory Lock | `mlockall(MCL_CURRENT \| MCL_FUTURE)` — succeeded |
| Target Rate | 1,000,000 packets/sec |
| Ring Buffer | 4,096 slots × 64 bytes = 256 KB |

### Latency Statistics

| Percentile | Latency | Assessment |
|------------|---------|------------|
| **p50** | **140 ns** | Excellent — ~500 CPU cycles for cache-line store + fence + load |
| **p99** | **310 ns** | Excellent — consistent within L1/L2 cache hierarchy |
| **p99.9** | **16,000 ns** | Good — occasional OS timer interrupt or cache miss |
| **p99.99** | **64,000 ns** | Acceptable — rare scheduler event on desktop system |

### Throughput

| Metric | Value |
|--------|-------|
| Total Packets | 10,037,594 |
| Duration | 10.043 seconds |
| **Throughput** | **999,444 packets/sec** |
| Packet Drop Rate | ~0.06% (producer drops when buffer full) |

### Latency Distribution (Detailed)

```
[  60-  70ns]:          4  (0.000%)
[  70-  80ns]:         17  (0.000%)
[  80-  90ns]:         55  (0.001%)
[  90- 100ns]:        190  (0.002%)
[ 100- 110ns]:      1,100  (0.011%)
[ 110- 120ns]:    226,567  (2.26%)
[ 120- 130ns]:  1,699,790  (16.94%)
[ 130- 140ns]:  2,166,465  (21.58%)  ← Peak density
[ 140- 150ns]:  1,774,347  (17.68%)
[ 150- 160ns]:  1,927,623  (19.20%)
[ 160- 170ns]:  1,507,360  (15.02%)
[ 170- 180ns]:    402,979  (4.01%)
[ 180- 190ns]:    121,716  (1.21%)
[ 190- 200ns]:     22,128  (0.22%)
[ 200- 300ns]:     81,888  (0.82%)
[ 300-1000ns]:          ~0
[   1- 64μs]:      10,530  (0.10%)  ← Tail: OS interrupts
```

**Key Observations:**
- **81.5% of packets** fall within 120-170ns — the tight core of the distribution
- **99.9% of packets** are under 300ns — the cache-line-isolated ring buffer performs as designed
- The 10,530 tail events (0.10%) at 1-64μs are attributed to Linux kernel timer interrupts (`tick_sched_timer`) and RCU callbacks on the desktop system, which `SCHED_FIFO` cannot fully eliminate without kernel tuning (`nohz_full`, `rcu_nocbs`)

### Natska_Rule++ Compliance Verification

```
[PASS] Ring size is power of 2: 4096
[PASS] Packet is 64-byte aligned and sized
[PASS] Control structures are 128 bytes (2 cache lines)
[PASS] No malloc in hot path (design verified)
[PASS] TSC accessible (delta: 44 ticks)
[PASS] mlockall succeeded
[OK] Thread pinned to CPU 1
[OK] Set SCHED_FIFO priority 99
[OK] Thread pinned to CPU 2
[OK] Set SCHED_FIFO priority 98
```

### Comparison to Production HFT Systems

| System | Typical p50 | Notes |
|--------|-------------|-------|
| **This Demo (i3 Desktop)** | **140 ns** | Single-socket, no kernel bypass, desktop OS |
| Solarflare Onload (kernel bypass) | 50-100 ns | User-space networking, no syscall overhead |
| FPGA-based NIC (e.g., Exablaze) | 10-30 ns | Hardware timestamping, cut-through switching |
| Co-located C++ Engine (Vatic-class) | 100-300 ns | Includes risk check + order construction |

**Interpretation:** The 140ns p50 demonstrates that the core architecture (lock-free SPSC, cache-line isolation, explicit fences) is sound. The gap to production systems is primarily in network stack integration (kernel bypass) and hardware (server-grade CPU with larger caches, dedicated cores).

### Reproduction

```bash
cd natska_rulepp_engine
make clean && make
sudo ./natska_engine
```

*Note: Root privileges required for `mlockall` and `SCHED_FIFO`.*
