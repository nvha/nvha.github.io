---
layout: page
title: Multi-Stream Shared-Core AWGN FPGA Emulator
description: "High-speed, multi-stream AWGN FPGA emulator verified on Intel Agilex 5 DE25 (portable RTL for AMD Kintex UltraScale+) using a single shared processing core and shared memory to serve up to 64 concurrent streams—slashing DSP/logic usage (38 physical DSPs, 18,543 ALMs) while closing 375 MHz (+0.106 ns) and 400 MHz STA (+0.001 ns, 413.56 MHz Fmax ceiling) across a 74 dB verified SNR range (−33 to +41 dB). <br><br>**Keywords:** Multi-Stream FPGA, Shared-Memory Architecture, Resource Optimization, Fixed-Point DSP, Wide SNR Range, SystemVerilog, AXI4-Stream, APB3, Intel Agilex 5, Embedded Linux, HW/SW Co-Design"
img: assets/img/projects/awgn_emulator/HPS-to-FPGA.jpg
importance: 2
category: "FPGA & Hardware Acceleration"
related_publications: false
---

## 1. Executive Summary

This project implements a **high-speed, multi-stream Additive White Gaussian Noise (AWGN) Hardware Emulation System** using a **single shared processing core with time-interleaved shared memory** to serve **up to 64 concurrent streams** without per-channel hardware duplication. Verified on **Intel Agilex 5 DE25** (Quartus Prime Pro 25.3.1) using 100% custom self-authored RTL architected for portability to **AMD Kintex UltraScale+**, the system delivers **3.0–6.0 GSPS** (up to **6.4 GSPS** at 400 MHz) across a **74 dB verified SNR range (−33 to +41 dB)** in only **38 physical DSP blocks** and **18,543 ALMs**.

### At-a-Glance Scorecard

| Dimension                        | Verified Specification & Evidence                                                                                                                                                                                                                             |
| :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Target Platform & Toolchain**  | **Intel Agilex 5 DE25** (Quartus Prime Pro 25.3.1); 100% custom self-authored RTL portable to **AMD Kintex UltraScale+** (KU5P/Vivado build planned)                                                                                                          |
| **Timing Closure & Headroom**    | Designed for **350 MHz**; **375 MHz** PLL baseline closed (**+0.106 ns** WNS, **394.01 MHz** $F_{\max}$, **+0.420 ns** MPW); **400 MHz** SDC sweep **PASS** (**+0.001 ns** WNS, `0.000 ns` TNS, **400.16 MHz** $F_{\max}$); **413.56 MHz** $F_{\max}$ ceiling |
| **Silicon Footprint**            | **18,543 ALMs**, **40,027 registers**, **38 physical DSP blocks** (`76` raw $18\times 18$ placements densely merged; `67/76` fully registered)                                                                                                                |
| **Throughput & Latency**         | **375 MSPS** (1-lane) to **3.0 GSPS** (256-bit, 8 I/Q samples/cyc) / **6.0 GSPS** (512-bit, 16 I/Q samples/cyc) @ 375 MHz (up to **6.4 GSPS** @ 400 MHz); deterministic **61-cycle** latency (`162.7 ns` @ 375 MHz)                                           |
| **SNR Accuracy & Dynamic Range** | **74 dB** verified range (**−33 to +41 dB**), **75/75 PASS** over 10M samples/pt (**0.287 dB** max error; **0.034 dB** max across 8 simultaneous channels)                                                                                                    |
| **Control Plane & Diagnostics**  | Embedded Linux HPS user-space C drivers (`/dev/uioX`) over 32-bit APB3 CSRs, 2.0-sigma auto-headroom scaling (`2^-s`, `s = 0..7`), online shared EMA power telemetry, live 64-bin Gaussian histogram                                                          |

---

## 2. Shared-Core Multi-Stream Architecture & Fixed-Point DSP Pipeline

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/APB.jpg" title="Agilex FPGA / HPS SoC Architecture" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Figure 1: Top-level Agilex FPGA/HPS SoC architecture connecting Linux UIO drivers, Framer/Deframer pipelines, and the shared AWGN engine.</div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/DesignBlock_AWGN_Adder-001-001.jpg" title="System Architecture" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Figure 2: Shared-core multi-stream AWGN datapath, adder/limiter/rounding trees, and multi-channel resource sharing.</div>
    </div>
</div>

- **Shared-Memory Multi-Stream Engine ($N \le 64$):** Time-interleaves per-channel state (`8` time-interleaved AWGN blocks in 256-bit mode), a shared Exponential Moving Average (EMA) power estimator (`AVG_SHIFT = 20 / 24`), and multiplexed adder/scaler trees using AXI4-Stream `tkeep` lane masking—avoiding per-channel hardware duplication.
- **Fixed-Point Numeric Contract & 61-Cycle Deterministic Pipeline:**
  - **PRNG & Box-Muller:** Taus258 combined $5 \times 64$-bit LFSR PRNG ($2^{258}-1$ period) $\rightarrow$ Box-Muller transform (Exponent/Mantissa LUTs, Digit-Recurrence Sqrt, Quarter-Wave Sin/Cos LUT) $\rightarrow$ **55 cycles** to generator input.
  - **Adder / Limiter / Rounding (`6` cycles):** `1` cyc summation + `1` cyc top-10-bit sign-extension/range limiter + `1` cyc trim + `3` cyc unbiased rounding = **61 cycles** total data-in to data-out latency.
  - **Q-Format Contract:** `16-bit Q2.14` signal input, `23-bit signed Q9.14` noise, `18-bit unsigned Q5.13` gain (max `31.999`), `16-bit Q2.14` output digitally scaled by `2^-s` (`num_shift_bit` `0..7`, internal range `±2^(s+1)`). True output amplitude is `2^s` times the Q2.14 word, preserving SNR without exposing a sideband shift.
- **Embedded Linux HPS Control Plane:** User-space C drivers (`awgn_config.c`, `awgn_monitor.c`) communicate over Linux UIO (`/dev/uioX`) and 32-bit APB3 CSRs for per-stream SNR tuning, 2.0-sigma automatic headroom scaling, online power telemetry, and live 64-bin Gaussian histogram plotting (`16` scale modes, explicit `i_hist_rst_n`).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/HPS-to-FPGA.jpg" title="HW/SW Co-Design Interface" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 3: HW/SW co-design interface detailing Linux HPS user-space C drivers communicating with FPGA memory-mapped APB3 CSRs via UIO.
</div>

---

## 3. Silicon Optimization, Timing Closure & Verification

### Key RTL Engineering Fixes

- **DSP Packing & Minimum-Period Fix:** Eliminated per-lane `keep_reg1[i]` clock-enable overuse on the DSP pipeline by moving lane masking to `power_stage1` via `keep_reg3`. This improved DSP registration from `57/76` partially registered to **`67/76` (88%) fully registered** and resolved **48 minimum-period violations (`−1.085 ns → +0.420 ns PASS`)**.
- **Reset Discipline & CDC:** Removed unnecessary datapath self-resets (`data_IQ`, `u0_k`, rounding/ROM data registers, wide `o_tdata`) while retaining valid/control resets, and added an inline 2-FF synchronous reset synchronizer (`50 MHz → 375 MHz`, `ASYNC_REG = "TRUE"`).
- **Quasi-Static Timing Exceptions:** Documented false paths for `num_shift_bit → SignalAddNoise_*_lim_trim` and histogram counter clear (`awgn_rst_n / r_hist_rst_n_core → count_hi/count_lo`) under explicit idle/frame-boundary contracts.

### Verification Summary

| Verification Suite               | Scope & Sample Count                                                    | Measured Result                                                                                              |
| :------------------------------- | :---------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **10M-Sample 79-Point Sweep**    | CH8, `−36 to +42 dB` (1 dB step, `±0.5 dB` pass band)                   | **75/75 PASS** across **−33 to +41 dB** (**0.287 dB** max error; typical `< 0.02 dB` across `−33 to +20 dB`) |
| **8-Channel Simultaneous Proof** | `10,000,000` samples/ch across 8 active channels                        | **0.0061 dB** max error (`−8 to +6 dB`, 2 dB step); **0.034 dB** max error (`−20 to +15 dB`, 5 dB step)      |
| **RTL vs. Golden Reference**     | `100,000` samples, 8 channels (`current_100k` vs. `after_61cycle_100k`) | **Byte-identical** across all 8 `.hex` files; Gaussian variance **1.00072** (ref `1.00026`), MAE **0.00051** |

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/Result_Sim_SNRvsError_Final.png" title="SNR Error Sweep" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Figure 4: CH8, 10M samples: measured-minus-target SNR error over −36 to +42 dB (±0.5 dB pass band; −33 and +41 dB validity limits).</div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/awgn_emulator/hist.jpg" title="Live Terminal Histogram" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Figure 5: Live terminal output displaying the real-time 64-bin Gaussian PDF histogram monitored via the embedded Linux C driver.</div>
    </div>
</div>

### Verification Boundaries & Open Risks

- **KU5P / Vivado Portability:** The 100% custom self-authored RTL is vendor-neutral, but Vivado synthesis, DSP inference, and reset mapping on AMD Kintex UltraScale+ have not yet been built.
- **400 MHz SDC Sweep vs. PLL:** `iopll_0` remains configured at `375 MHz` (`+0.106 ns` WNS); the `400 MHz` (`+0.001 ns`) and `425 MHz` (`−0.066 ns`) runs used a temporary `create_generated_clock` SDC override to characterize $F_{\max}$ headroom (`413.56 MHz`).
- **SNR Saturation Boundaries:** In the 10M-sample 79-point sweep, `−36/−35/−34 dB` saturate at `−33.115 dB` and `+42 dB` fails at `−0.769 dB` error; the verified operating range is `−33 to +41 dB`.
- **Testbench Scope & Open Audit Item:** `source_gen` and APB status telemetry are compile-verified only (not exercised in the 100k golden testbench). A latent Box-Muller pre-rounding truncation (`ff[34:0]`, `o_data0/1_temp[35:0]`) is logged for extreme-value guard-bit review.

---

## Appendix A: Post-Fit STA Sweep & DSP Packing Summary (Intel Agilex 5 DE25)

### A.1 Quartus Prime Pro 25.3.1 Timing & Utilization Sweep

| Target (`outclk_375`)      |   Setup WNS   |     TNS      |   $F_{\max}$   |    MPW WNS    |  ALMs  | Registers | Physical / Raw DSP | Verdict  |
| :------------------------- | :-----------: | :----------: | :------------: | :-----------: | :----: | :-------: | :----------------: | :------: |
| **375 MHz** (PLL baseline) | **+0.106 ns** | **0.000 ns** | **394.01 MHz** | **+0.420 ns** | 18,543 |  40,027   |      38 / 76       | **PASS** |
| **400 MHz** (SDC sweep)    | **+0.001 ns** | **0.000 ns** | **400.16 MHz** | **+0.254 ns** | 18,578 |  38,315   |      38 / 76       | **PASS** |
| **425 MHz** (SDC sweep)    |  `−0.066 ns`  |      —       | **413.56 MHz** | **+0.106 ns** | 18,534 |  37,290   |      38 / 76       | **FAIL** |

_Note: 50 MHz control domain setup closes at **+0.105 ns** (PASS) on the baseline build._

### A.2 DSP Packing Optimization (Before vs. After)

| Metric                        |  Before (`keep_reg1[i]` CE overuse)  |    After (`keep_reg3` at `power_stage1`)     |
| :---------------------------- | :----------------------------------: | :------------------------------------------: |
| **Fully Registered DSPs**     |    `57 / 76` partially registered    |     **`67 / 76` (88%) fully registered**     |
| **Control-Signal Overuse**    |              `56 / 76`               |                   `8 / 76`                   |
| **Minimum-Period Violations** | `48` failing endpoints (`−1.085 ns`) | **`0` failing endpoints (`+0.420 ns` PASS)** |

---

## Appendix B: 10M-Sample Verification Proof (8-Channel & Boundary Points)

### B.1 8-Channel Simultaneous Proof (10,000,000 Samples / Channel)

| Channel | Target SNR (dB) | Measured SNR (dB) | Error (dB) | Verdict  |
| :-----: | :-------------: | :---------------: | :--------: | :------: |
| **CH1** |       −20       |      −19.966      |   +0.034   | **PASS** |
| **CH2** |       −15       |      −15.000      |   +0.000   | **PASS** |
| **CH3** |       −10       |      −10.000      |   +0.000   | **PASS** |
| **CH4** |       −5        |      −4.996       |   +0.004   | **PASS** |
| **CH5** |        0        |      −0.005       |   −0.005   | **PASS** |
| **CH6** |       +5        |      +5.000       |   −0.000   | **PASS** |
| **CH7** |       +10       |      +10.002      |   +0.002   | **PASS** |
| **CH8** |       +15       |      +14.971      |   −0.029   | **PASS** |

### B.2 Single-Channel (CH8) Dynamic Range & Saturation Boundaries (10M Samples / Point)

| Target SNR (dB) | Measured SNR (dB) | Error (dB) |           Verdict            |
| :-------------: | :---------------: | :--------: | :--------------------------: |
|     **−36**     |      −33.115      |   +2.885   |       FAIL (saturated)       |
|     **−34**     |      −33.115      |   +0.885   |       FAIL (saturated)       |
|     **−33**     |      −32.984      |   +0.016   |    **PASS (lower limit)**    |
|     **−20**     |      −19.997      |   +0.003   |           **PASS**           |
|      **0**      |      +0.007       |   +0.007   |           **PASS**           |
|     **+20**     |      +19.960      |   −0.040   |           **PASS**           |
|     **+35**     |      +34.713      |   −0.287   | **PASS (max in-band error)** |
|     **+41**     |      +40.744      |   −0.256   |    **PASS (upper limit)**    |
|     **+42**     |      +41.231      |   −0.769   |             FAIL             |
