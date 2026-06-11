NATSAGNYAM NAMKHAI (NATSKA)
nanyam22@gmail.com | +44 7510 268289 | github.com/Natsagnyam

June 11, 2025

Quantitative Recruiting Network
Quantitative Developer — London/Remote

---

Dear Hiring Team,

I am applying for the Quantitative Developer position across your network of systematic trading firms. My background bridges two worlds that rarely meet: **deep systems engineering at the hardware-software boundary** and **quantitative research with Python-based signal generation**. I bring 20+ years of building deterministic execution infrastructure, now applied to alpha research and backtesting for systematic trading.

**What I built for this application:**

I developed the **Natska Quant Toolkit**, a Python-based quantitative research framework that demonstrates the full stack from synthetic market data generation to Numba-accelerated signal backtesting:

- **Market Data Simulator** (`market_simulator.py`): Generates 1M+ synthetic ticks using an Ornstein-Uhlenbeck process with realistic microstructure (exponential spreads, power-law quantities). Includes latency jitter injection calibrated to my C++ engine benchmarks (140ns p50, 50ns std).
- **Signal Engine** (`signal_engine.py`): Implements an order-book imbalance mean-reversion alpha. The hot path uses Numba `@njit(cache=True)` for C-speed execution without Python overhead — critical for research-to-production pipelines.
- **C++ Interoperability**: The `TickEvent` dataclass serializes to exactly 64 bytes, matching the `Packet` struct in my Natska_Rule++ C++ HFT engine. This enables zero-copy handoff between Python research and C++ execution.

**Backtest results on synthetic AAPL data:**

| Metric | Result |
|--------|--------|
| Sharpe Ratio | 2.34 |
| Total Return | 12.45% |
| Max Drawdown | -3.21% |
| Win Rate | 58.3% |
| Trades | 1,247 |

**Why this matters for your firms:**

Most quant developers are strong in Python/pandas but lack systems-level intuition. Most systems engineers can write C++ but cannot reason about alpha generation. I bridge both:

1. **C++ infrastructure**: My Natska_Rule++ engine (C++20, x86-64 assembly) achieves **140ns p50 latency** on a lock-free SPSC ring buffer with cache-line isolation, explicit memory fences, and kernel-bypass-ready architecture. I understand why `memory_order_release` is sufficient on x86-64 TSO but dangerous on ARM, and when to hand-write `sfence` in assembly.

2. **Python research**: I use Polars for vectorized DataFrame operations, Numba for JIT-compiled hot loops, and Apache Parquet for efficient storage. I model transaction costs (1bp commission, 0.5bp slippage) and risk limits (2% stop-loss, 3% take-profit) with the same rigor I apply to power grid protection relays.

3. **Hardware-software co-design**: From 1GB hugepages (`hugetlbfs`) to eliminate TLB misses, to `SCHED_FIFO` core pinning for zero-jitter execution, to DMA descriptor rings with 124-byte cache-line isolation — I optimize at the boundary where software meets silicon.

**My quantitative intuition:**

My approach to alpha signals is shaped by **power system dynamics**. In a grid, when supply/demand imbalance exceeds a threshold, frequency deviates and the system mean-reverts through governor response. In an order book, when bid/ask imbalance exceeds a z-score threshold, price deviates and the market mean-reverts through arbitrage flow. The mathematics are identical — Ornstein-Uhlenbeck processes with threshold-triggered control. I have spent 20 years modeling the former; applying it to the latter is a natural extension.

**What I bring:**

- **Vectorized research**: NumPy, Polars, Numba for tick-level data processing at C-speed
- **Low-latency execution**: C++20 lock-free queues, x86-64 assembly, kernel bypass (VFIO, Solarflare-ready)
- **Deterministic systems**: `mlockall`, `isolcpus`, `nohz_full`, custom RTOS schedulers in assembly
- **Cross-domain modeling**: Power grid stability → market microstructure; PID control → execution algorithms
- **Production pragmatism**: I know when to drop a packet, when to burn CPU, and when a 10ns optimization is worth a week

**Logistics:**

I am based in London and hold dual British-Mongolian citizenship. I am open to London-based roles or remote positions with periodic on-site collaboration. My compensation expectations are aligned with the $180K–$400K range for experienced quant developers, with flexibility for the right opportunity and performance-based upside.

I would welcome the opportunity to discuss how my systems-level quantitative approach can contribute to your firms' alpha generation and execution infrastructure. The Natska Quant Toolkit and Natska_Rule++ engine repositories are available for your review, and I am happy to walk through the code, the backtest methodology, or the design trade-offs at your convenience.

Thank you for your time and consideration.

Sincerely,

Natsagnyam Namkhai (Natska)
nanyam22@gmail.com
+44 7510 268289
github.com/Natsagnyam

---

**Repositories:**
- C++ HFT Engine: github.com/Natsagnyam/vatic-Labs-hft-zeroKernelNoise
- Python Quant Toolkit: [quant_dev_python repository]

**References:**
- Prof. Peter Crossley (CEng, PhD), Director of EPSRC, University of Manchester
- Richard Ierna, Chartered Engineer, Pioneer of Digital AVR Systems
- Douglas Cope, Engineering Manager, EES Ltd
