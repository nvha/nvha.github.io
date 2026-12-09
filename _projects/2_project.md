---
layout: page
title: Multi-Stream Shared-Core AWGN FPGA Emulator
description: "High-speed, multi-stream AWGN FPGA emulator (Intel Agilex 5 & AMD Kintex UltraScale+) using a single shared processing core and shared memory to serve up to 64 concurrent streams—slashing DSP/logic usage (38 DSPs) while achieving 394 MHz Fmax and a 74 dB verified SNR range (−33 to +41 dB). <br><br>**Keywords:** Multi-Stream FPGA, Shared-Memory Architecture, Resource Optimization, High-Speed DSP, Wide SNR Range, SystemVerilog, AXI4-Stream, APB3, Intel Agilex 5, AMD Kintex UltraScale+, Embedded Linux, HW/SW Co-Design"
img: assets/img/projects/awgn_emulator/HPS-to-FPGA.jpg
importance: 2
category: "FPGA & Hardware Acceleration"
related_publications: false
---

## 1. Executive Summary

This project presents a **high-speed, multi-stream Additive White Gaussian Noise (AWGN) Hardware Emulation System** architected for maximum silicon efficiency. Rather than duplicating full noise-generation pipelines for every user, the design uses a **single shared high-speed processing engine with shared memory** (time-interleaved per-channel state, shared EMA power estimation, and multiplexed adder/scaler trees) to inject frame-synchronized Gaussian noise across **up to 64 concurrent streams** simultaneously.

Integrated with an **AXI4 Crossbar**, **Framer/Deframer pipelines**, and an embedded **Linux HPS** control plane targeting **Intel Agilex 5 DE25** (Quartus Prime Pro 25.3.1) and **AMD Kintex UltraScale+**, the architecture delivers **high-speed throughput** (**375 MHz** timing-closed, **394.01 MHz $F_{\max}$**, supporting **375 MSPS–6 GSPS**) and an **ultra-wide 74 dB verified SNR range (−33 dB to +41 dB)** while keeping silicon overhead remarkably low (**18,543 ALMs** and **38 physical DSP blocks**).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/APB.jpg" title="Agilex FPGA / HPS SoC Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 1: Top-level Agilex FPGA/HPS SoC architecture diagram illustrating the interaction between the Linux kernel drivers, Framer/Deframer pipelines, and the shared multi-lane AWGN engine.
</div>

### Key Highlights

* **Single Shared Core + Shared Memory for Multi-Stream Scaling:** Decouples physical AWGN hardware from active user counts ($N \le 64$) via time-interleaved shared memory, AXI4-Stream `tkeep` lane masking, and shared EMA power tracking—slashing resource utilization to **18,543 ALMs** and **38 physical DSP blocks**.
* **High-Speed, Multi-Rate Datapath:** 256-bit and 512-bit AXI4-Stream pipelines timing-closed at **375 MHz (+0.106 ns WNS, 394.01 MHz $F_{\max}$)** with deterministic **61-cycle** latency, supporting variable sample rates from **375 MSPS up to 6 GSPS**.
* **Ultra-Wide 74 dB Dynamic SNR Range (−33 dB to +41 dB):** Automatic per-channel digital headroom scaling (`2^-s`, `num_shift_bit` 0..7) prevents fixed-point clipping across extreme noise/signal ratios—verified over **10,000,000 samples** (**75/75 PASS**, **0.287 dB** max error; **0.0061 dB** max error across 8 simultaneous streams).
* **Linux-HPS HW/SW Co-Design:** Controlled via user-space C applications over memory-mapped APB3 registers (`/dev/uioX`) for real-time per-stream SNR tuning, automatic headroom scaling, power telemetry, and live 64-bin Gaussian histogram plotting.

---

## 2. Shared-Core Multi-Stream Architecture & Linux HPS Control

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/DesignBlock_AWGN_Adder-001-001.jpg" title="System Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 2: Shared-core multi-stream AWGN datapath, adder trees, and multi-channel resource distribution.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/HPS-to-FPGA.jpg" title="HW/SW Co-Design Interface" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 3: HW/SW co-design architecture detailing Linux HPS user-space C drivers communicating with FPGA memory-mapped APB3 registers via UIO.
</div>

* **Shared-Memory Multi-Stream Engine ($N \le 64$):** Time-interleaves per-channel state, shared Exponential Moving Average (EMA) power estimation, and multiplexed adder/scaler trees using AXI4-Stream `tkeep` lane masking—avoiding per-channel hardware duplication.
* **DSP Pipeline (61-Cycle Deterministic Latency):** Taus258 combined $5 \times 64$-bit LFSR PRNG ($2^{258}-1$ period) $\rightarrow$ Box-Muller transform (Exponent/Mantissa LUTs, Digit-Recurrence Sqrt, Quarter-Wave Sin/Cos LUT) $\rightarrow$ **61-cycle** fixed-point Q2.14 pipeline (23-bit signed Q9.14 noise, 18-bit unsigned Q5.13 gain, per-channel `num_shift_bit` 0..7 automatic $2^{-s}$ headroom scaling).
* **Linux HPS HW/SW Control Plane:** User-space C drivers (`awgn_config.c`, `awgn_monitor.c`) communicate over Linux UIO (`/dev/uioX`) and 32-bit APB3 CSRs for per-stream SNR configuration, 2.0-sigma auto-headroom scaling, online power telemetry, and live 64-bin histogram plotting.

---

## 3. Silicon Utilization & Timing Closure

| Metric / Optimization | Measured Result (Intel Agilex 5 DE25, Quartus Prime Pro 25.3.1) |
| :--- | :--- |
| **Silicon Footprint** | **18,543 ALMs**, **40,027 registers**, **38 physical DSP blocks** (76 raw $18\times 18$ placements densely merged) |
| **Timing Closure** | **375 MHz** setup **WNS +0.106 ns** (0 failing endpoints), min-period **+0.420 ns**, **$F_{\max} = 394.01\text{ MHz}$** |
| **Dense DSP Packing** | Eliminated per-lane `keep_reg1[i]` clock-enable overuse, improving DSP registration from 57/76 to **67/76 fully registered** |
| **Reset Discipline & Portability** | Inline 2-FF synchronous reset CDC (`50 MHz → 375 MHz`), quasi-static APB false paths, 100% custom self-authored RTL IP portable to **AMD Kintex UltraScale+** |

---

## 4. Verification & Live Hardware Diagnostics

| Verification Suite | Measured Result |
| :--- | :--- |
| **10M-Sample 75-Point Sweep (−33 to +41 dB, 1 dB step)** | **75/75 PASS**, max error **0.287 dB** (typical $< 0.02\text{ dB}$ across −33 to +20 dB) |
| **8-Channel Simultaneous Proof (10M samples/ch)** | **0.0061 dB** max error (−8 to +6 dB, 2 dB step); **0.034 dB** max error (−20 to +15 dB, 5 dB step) |
| **RTL vs. Golden Reference (100k, 8-channel)** | **Byte-identical** to golden reference; Gaussian variance **1.00072** (ref 1.00026), MAE **0.00051** |

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/Result_Sim_SNRvsError_Final.png" title="SNR Error Sweep" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 4: Case 2, CH8, 10M samples: measured-minus-target SNR error over −36 to +42 dB. Shaded band is the ±0.5 dB pass region; dashed lines mark the −33 and +41 dB validity limits.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/hist.jpg" title="Live Terminal Histogram" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 5: Live terminal output displaying the real-time 64-bin Gaussian PDF histogram monitored via the embedded Linux C driver.
</div>
