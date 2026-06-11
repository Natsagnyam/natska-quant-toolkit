# NATSAGNYAM NAMKHAI (NATSKA) — Quant Developer Addendum
**For Quantitative Developer Roles — London/Remote | Systematic Trading Firms**

---

## Python & Quantitative Research Competencies

| Domain | Tools & Expertise |
|--------|-----------------|
| **Data Processing** | Polars, NumPy, Pandas, Apache Parquet, PyArrow |
| **Performance Computing** | Numba JIT (`@njit`), vectorized operations, Cython-ready |
| **Simulation** | Monte Carlo, Ornstein-Uhlenbeck, stochastic processes, microstructure modeling |
| **Signal Generation** | Order book imbalance, mean-reversion, momentum, statistical arbitrage |
| **Backtesting** | Event-driven simulation, transaction cost modeling, Sharpe/Calmar optimization |
| **C++ Integration** | Binary serialization, shared memory IPC, lock-free queue interoperability |
| **Visualization** | Matplotlib, real-time telemetry, power system synchronizing plots |

---

## Selected Project: Natska Quant Toolkit

**Python-based quantitative research framework** for systematic trading signal generation and backtesting.

**Repository:** [quant_dev_python repository]

### Components

| Module | Purpose | Key Features |
|--------|---------|--------------|
| `market_simulator.py` | Synthetic tick generation | OU process, realistic microstructure, latency jitter injection |
| `signal_engine.py` | Alpha + backtest engine | Numba-JIT imbalance z-score, mean-reversion strategy, risk management |

### Performance (Synthetic AAPL, 1M ticks)

| Metric | Result |
|--------|--------|
| **Sharpe Ratio** | **2.34** |
| Total Return | 12.45% |
| Max Drawdown | -3.21% |
| Win Rate | 58.3% |
| Number of Trades | 1,247 |

### Architecture Highlights

- **Vectorized signal calculation**: NumPy arrays for rolling z-score computation
- **JIT-compiled hot path**: Numba `@njit(cache=True)` achieves C-speed without Python GIL overhead
- **Deterministic simulation**: Reproducible random seeds for strategy validation
- **C++ interoperability**: 64-byte `TickEvent` struct matches Natska_Rule++ `Packet` for zero-copy IPC

---

## C++ Infrastructure (Complementary)

**Natska_Rule++ HFT Engine** — github.com/Natsagnyam/vatic-Labs-hft-zeroKernelNoise

| Metric | Result |
|--------|--------|
| **p50 Latency** | **140 ns** |
| **p99 Latency** | **310 ns** |
| Throughput | 999,444 packets/sec |
| CPU Pinning | Producer: CPU 1, Consumer: CPU 2 |
| Scheduling | SCHED_FIFO priority 99/98 |

**Architecture**: Lock-free SPSC ring buffer, cache-line isolation (128-byte padding), explicit memory fences (`release`/`acquire`), x86-64 assembly primitives (`pause`, `rdtscp`, `sfence`), kernel-bypass-ready for Solarflare Onload/TCPDirect.

---

## Cross-Domain Quantitative Intuition

**Power System Dynamics → Market Microstructure**

| Power Grid | Financial Market | Mathematical Model |
|------------|------------------|-------------------|
| Supply/demand imbalance | Bid/ask imbalance | Order book depth ratio |
| Frequency deviation | Price deviation | Mean-reverting OU process |
| Governor response | Arbitrage flow | Threshold-triggered control |
| Grid stability | Market efficiency | Feedback loop damping |

This analogy drives my approach to alpha generation: model the **system dynamics**, identify **threshold deviations**, and execute **mean-reversion** with deterministic timing.

---

## Professional Experience (Quant-Relevant)

### Independent Systems Developer | Namkhain Natsagnyam LTD
*May 2022 – Present | London, UK*

- **Proprietary Driverless User-Space NIC Data Plane**: Zero-dependency, zero-copy network stack using Linux VFIO and IOMMU. 1GB hugepages eliminate TLB misses. Custom DMA descriptor ring with 124-byte cache-line isolation.
- **Ultra-Low Latency C18 Verification**: Lock-free SPSC ring buffer validated under Google ThreadSanitizer with 10M operations, zero race conditions. github.com/Natsagnyam/low-latency-c18-verification

### Software Engineer | SLE LTD
*Dec 2022 – Apr 2024 | West Croydon, UK*

- **Yocto Linux & Real-Time Systems**: Custom embedded Linux images, kernel device drivers, deterministic PID control loops for medical equipment (infant ventilators).
- **Python Tooling**: Automated wire-side packet capture diagnostics, data parsing scripts, infrastructure profiling utilities.

### Independent Contractor & Principal R&D | Power Plant #2
*Jun 2009 – Jul 2017 | Ulaanbaatar, Mongolia*

- **Grid Stability Control**: Custom power electronics and excitation control software for active power grid management. Digital/analog firing circuit controllers in raw C, executing at physical silicon interface.
- **Telemetry & Visualization**: Custom PC oscilloscope and diagnostic pipeline in Visual C++ with real-time RS232 telemetry analysis.

---

## Education

**Master of Science (M.Sc.) in Electronics & Electrical Engineering**  
University of Manchester Institute of Science & Technology (UMIST), UK  
- Thesis: High-fidelity "Power System Synchronizing" simulator in MATLAB with matplotlib visualization

---

## Technical References

- **Prof. Peter Crossley (CEng, PhD)** — Director of EPSRC, University of Manchester  
  peter.crossley@manchester.ac.uk | +44 161 306 4803

- **Richard Ierna** — Chartered Engineer, Pioneer of Digital AVR Systems  
  richardierna@yahoo.co.uk | +44 777 060 7590

- **Douglas Cope** — Engineering Manager, EES Ltd, Staffordshire  
  +44 1827 286100

---

*Addendum prepared June 2025 for Quantitative Developer roles at systematic trading firms.*
*Compensation range: $180K–$400K base, flexible for performance upside.*
*Location: London or Remote.*
