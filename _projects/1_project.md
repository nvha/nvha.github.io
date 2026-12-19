---
layout: page
title: Multi-Vendor FPGA Ethernet Switch, Inline Packet Filter & HITL Platform
description: "Timing-closed 400 MHz 5-port Ethernet switch (1024-bit internal fabric) and 58-cycle (145 ns) inline L2/L3/VLAN/QinQ filter on Intel Agilex 5 bridged live to AMD Kintex UltraScale+ over 2.5GBASE-X SerDes and PCIe Gen3 x4 XDMA — hardware-verified up to 57.54 Gbps frame-level egress under 5→1 overload (0-delta drop conservation), 182.5–312.5 ns measured port-to-port latency, and 58.39M-frame zero-error soak. <br><br>**Keywords:** FPGA Architecture, SystemVerilog, 400 MHz Timing Closure, Packet Switching & Filtering, VLAN/QinQ, SerDes, PCIe Gen3 x4 DMA, APB3 CSRs, HW/SW Co-Design, HITL"
img: assets/img/projects/HITL/figure2.png
importance: 1
category: "FPGA & Hardware Acceleration"
related_publications: false
---

## 1. Executive Summary

Full-lifecycle RTL design, timing closure, and live silicon verification of a **5-port 1024-bit Ethernet switch, inline L2/L3/VLAN/QinQ packet filter, and multi-vendor Hardware-in-the-Loop (HITL) platform** bridging an **Intel Agilex 5 (Terasic DE25-Standard)** and an **AMD/Xilinx Kintex UltraScale+ (KU5P)** over 2.5GBASE-X SerDes and PCIe Gen3 x4 XDMA.

| Engineering Dimension      | Measured Hardware / Post-Fit Sign-Off Result                                                                                                                                                                                                                                                                                          |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **FPGAs & Toolchains**     | Intel Agilex 5 (`A5ED013BB32AE4SCS`, Quartus Prime Pro 25.3.1) ↔ AMD Kintex UltraScale+ (`xcku5p`, Vivado 2026.2)                                                                                                                                                                                                                     |
| **400 MHz Timing Closure** | **0 failing paths, 0 critical warnings** — DE25 HITL (`g25`) **Setup +0.003 ns / Hold +0.007 ns / Rec +0.524 ns** (DA 14/85, `CDC-50004/50102=0`); DE25 Bench `g2`/`g3` **+0.043 / +0.002 ns**; KU5P **WNS +0.154 ns** across 312.5 / 400 / 250 MHz                                                                                   |
| **Silicon Utilization**    | DE25 HITL (`g25`): **41,909 ALMs (90%)**, 103,436 regs, 263 M20K (73%) · DE25 5-Port Bench (`g3`): **22,882 ALMs (49%)**, 180 M20K (50%) · KU5P: **39,068 Regs (9.0%)**, 104 BRAM (21.7%)                                                                                                                                             |
| **Measured Throughput**    | **57.54 Gbps frame-level (56.02 Gbps payload)** single-port egress under 5→1 overload on DE25 (1024-bit @ 400 MHz raw bus = 409.6 Gbps, bound by `BUFFER_MODE=1` shared-pool read pacing); live external I/O over **2.5GBASE-X SerDes + PCIe Gen3 x4 XDMA**                                                                           |
| **Measured Latency**       | **58 cycles (145 ns)** inline pipeline (`20 + 9 + 29`); **73–125 cycles (182.5–312.5 ns)** hardware-timestamped full-switch port-to-port (100–1400 B, **0 jitter** unloaded; bounded **1.485 / 1.940 µs** max under 5→1 overload)                                                                                                     |
| **Hardware Stress Proof**  | **51/51** 5→1 overload (**exact `delta = 0` frame conservation**, 0 verify err) · **25/25** corrupt-frame injection (**1,000,335 bad IPv4 csum dropped, 0 leaked**) · **58.39M-frame** 5-min soak (0 err/drops) · **4× 16/16** `g25` DE25 loopback (incl. same-boot daemon restart) · **15/15** live 2-board L2/L3/VLAN/QinQ rewrites |

_(RTL and verification scripts are maintained in a private repository; sanitized STA/benchmark logs, RTL microarchitecture diagrams, and live Web GUI captures are provided in the Appendices below, and full artifacts are available upon request.)_

---

## 2. System Architecture & Clock Domains

<div class="row">
    <div class="col-sm-12 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/HITL/figure1.png" title="Conceptual Block Diagram" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Figure 1: End-to-end multi-vendor data pipelines and 156.25 MHz SerDes clock distribution.
        </div>
    </div>
    <div class="col-sm-12 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/HITL/figure2.png" title="Physical Laboratory Hardware Setup" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Figure 2: Physical DE25 ↔ KU5P hardware-in-the-loop testbench.
        </div>
    </div>
</div>

- **DE25 5-Port Switch Fabric (Agilex 5 — 400 MHz Datapath / 100 MHz Control):**
  - **Rule-Driven Forwarding Scope:** Intentionally architected as a **deterministic, rule-driven L2/L3/VLAN/QinQ steering fabric** (packet-broker / SmartNIC data plane rather than a full L2 MAC-learning, QoS, or PFC switch); **only frames passing both Ethernet CRC/FCS (when `CHECK_FCS=1`) and IPv4 header checksum validation are forwarded**.
  - **Ports:** 5 homogeneous 1024-bit ports (`multiple_port_packet_handling`). The 2-board HITL build wires **Port 0** to HPS ARM 256-bit duplex mSGDMA (`h2f`/`f2h`) and **Ports 1–2** to 2.5GBASE-X GTS lanes (`CH3`/`CH2`, locked via external TI LMK62E2 **156.25 MHz** refclk); the on-chip benchmark build drives all **5 ports (0–4)** concurrently at 1024-bit @ 400 MHz.
  - **Shared-Pool Buffering & Backpressure:** Per-port ingress skid FIFOs feed a shared cell pool (`simple_fifo_MultipleStreams_multiports`, `BUFFER_MODE=1`, `PORT_DROP_ON_FULL=0`): **64 cells × 128 B (8 KB)** (DE25 demo-sized pool, ~5× 1400 B frames, parameterized via `SHARED_CELLS_LOG2` for larger dies) with **`ADMISSION_BYTES=2048`** per-open-frame reservation + `ram_alloc_valid` guard in the `g25` HITL build (128 cells / 16 KB in `g2`/`g3` bench). Under saturation, the shared pool backpressures cleanly so drops occur deterministically in the ingress FIFOs (`FIFO_DROP32[0..4]`, `SWITCH_DROP32=0`); shared-pool inter-beat read pacing sets the single-port ceiling at 57.54 Gbps (~5 cycles per additional 128 B beat).
- **58-Cycle (145 ns) Inline Packet-Processing Pipeline (@ 400 MHz, SOP → SOP):**
  1. **`header_deparser` (13 cyc, inside align window):** Extracts MAC, 802.1Q/QinQ VLAN, EtherType, and IPv4 fields; verifies IPv4 header checksum (and optional FCS when `CHECK_FCS=1`), with non-IPv4/truncated payload+EOP pass-through and per-frame EtherType/verdict alignment (valid-aware delays, csum gating).
  2. **`header_align_fifo` (`i_ena` gated, event-driven release):** Store-and-forward alignment releasing 5 parallel header/payload FIFOs together once checksum verdicts settle (replacing fixed `REL_DELAY=19` to eliminate sparse multi-beat underflow).
  3. **`packet_filtering` (9 cyc, overlapped with parser-copy hold):** 8-rule priority-encoded L2/L3/VLAN/QinQ filter with per-side wildcard masks (`((data ^ match) & ~wild) == 0`). Filter IP supports up to **16 ingress ports** (4-bit mask; 5 ports active on DE25).
  4. **`header_parser` (29 cyc):** Dynamic MAC/IPv4/802.1Q/QinQ insert/edit/remove rewrites (`pulse | held` latch until EOP), automatic frame-length adjustment, IPv4 checksum recomputation, and Ethernet FCS generation (`ADD_FCS=1`).
  - _Latency Reconciliation:_ `20` (align window covering 13c deparser) + `9` (filter) + `29` (parser) = **58 cycles (145 ns)** fixed inline pipeline delay under `CHECK_FCS=0` (header-only verdict; enabling `CHECK_FCS=1` defers release until EOP). Full-switch port-to-port latency (**73–125 cycles = 182.5–312.5 ns** hardware-measured across 100–1400 B) grows with frame size due to `BUFFER_MODE=1` shared-pool buffering and read-pacing.
- **KU5P Bi-Directional PCIe ↔ 2.5G SFP Transport (Kintex UltraScale+ — Multi-Clock Closed):**
  - **RX (SFP → Host):** 2.5G GTY PCS (8-bit GMII @ **312.5 MHz**) → `avalon_SP_cdc` (8→1024) → optional deparser @ **400 MHz** → `avalon_PS_cdc` (1024→128) → 64 KB FIFO → PCIe Gen3 x4 XDMA C2H (128-bit @ **250 MHz**).
  - **TX (Host → SFP):** XDMA H2C (128-bit @ **250 MHz**) → `1024×145` async CDC FIFO → GMII TX framer @ **312.5 MHz** → GTY PCS → SFP.
- **HW/SW Control Plane:** HPS `lwhps2fpga` → `apb_pd_bridge` (APB3 CSRs at `0x2000_0100`, **100 MHz**) exposing rule/mask/action readback, match-vector debug, and hardware latency/drop telemetry to a Python/HTTP/JSON Web GUI and `filter_config` daemon.

### Design Decisions & Trade-Offs

- **Store-and-Forward vs. Cut-Through:** `header_align_fifo` holds the frame until Ethernet CRC/FCS (when `CHECK_FCS=1`) and IPv4 header checksum verdicts settle—supporting mixed port rates, rule-driven header rewrites, and zero bad-IPv4-checksum frame forwarding (hardware-verified; bad-FCS gating when `CHECK_FCS=1` is not yet hardware-tested) at a fixed 58-cycle (145 ns) pipeline latency under `CHECK_FCS=0`.
- **Shared-Pool Pacing vs. Full Bus Rate:** `BUFFER_MODE=1` (`simple_fifo_MultipleStreams_multiports`) trades peak single-port throughput (`57.54 Gbps`, ~5 cyc/beat read pacing) for compact shared M20K utilization and deterministic ingress backpressure (`SWITCH_DROP32=0`); scaling to the full 409.6 Gbps bus rate would use banked multi-read cell RAMs or Mode-0 per-port queues.
- **Timing Margin (`g25` `+0.003 ns` vs. earlier 2-board build `+0.155 ns`):** Adding `ADMISSION_BYTES=2048` per-frame reservation, event-driven `header_align_fifo`, and mixed-traffic `header_deparser` increased DE25 utilization from 68% to **90% ALMs (41,909 / 46,800)**, tightening fixed-seed setup slack to `+0.003 ns` (`+0.007 ns` hold, `+0.524 ns` recovery, 0 CW); additional margin is recoverable via an extra pipeline stage or larger Agilex 5/7 die.

---

## 3. Timing Closure, Utilization & Hardware Verification

### 3.1 Post-Fit Static Timing Sign-Off & Silicon Utilization

| Build / Target                                | Utilization                                                        | Post-Fit STA Sign-Off (Fixed Seed, 0 Unconstrained Paths)                                                                               |
| :-------------------------------------------- | :----------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **DE25 2-Board HITL (`g25`, Quartus 25.3.1)** | **41,909 / 46,800 ALMs (90%)**, 103,436 regs, 263 / 358 M20K (73%) | **400 MHz Setup +0.003 ns** / Hold `outclk400` +0.007 ns (global 0.000 ns) / Rec +0.524 ns; DA 14/85 (`CDC-50004/50102=0`), 0 err, 0 CW |
| **DE25 5-Port Bench `g2` (Quartus 25.3.1)**   | **22,437 / 46,800 ALMs (48%)**, 178 / 358 M20K (50%)               | **400 MHz Setup WNS +0.043 ns / Hold +0.007 ns** (worst Hold 0.000 ns on 100 MHz; 0 CW)                                                 |
| **DE25 5-Port Bench `g3` (Quartus 25.3.1)**   | **22,882 / 46,800 ALMs (49%)**, 180 / 358 M20K (50%)               | **400 MHz Setup WNS +0.002 ns** (Fmax 400.32 MHz) / Hold 0.000 ns (TNS 0, 0 err, 0 CW)                                                  |
| **KU5P PCIe ↔ 2.5G SFP (Vivado 2026.2)**      | **39,068 registers (9.0%)**, 104 BRAM (21.7%)                      | **WNS +0.154 ns**, WHS +0.010 ns across 312.5 / 400 / 250 MHz (0 err, 0 CW)                                                             |

### 3.2 Live Hardware & Simulation Verification Summary

| Verification Suite (Build)                                                         |          Result           | Key Measured Hardware Proof                                                                                                                                                                                                                                                                                                            |
| :--------------------------------------------------------------------------------- | :-----------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **5→1 Full-Rate Overload** (`g3`, `benchmark_overload_test.py`)                    |      **51/51 PASS**       | 6 cases (100/1400 B × gap 0/4/16, 2 s/case): **57.54 Gbps** frame-level / **56.02 Gbps** payload (1400 B) and **44.18 / 32.01 Gbps** (100 B, incl. 38 B L2/IPv4/FCS, excl. preamble/IFG); **exact frame conservation (`delta = 0` all 6)**: `5×G = VERIFY_OK[0] + ΣFIFO_DROP32`; **`VERIFY_ERR = 0`**; clean recovery to 80 Mbps/flow. |
| **Corrupt-Frame Injection** (`g3`, `benchmark_negative_tests.py`)                  |      **25/25 PASS**       | `CHECK_FCS=0, ADD_FCS=1` — **Bad IPv4 csum:** `VERIFY_OK = 0` (0 leaked), `PROC_DROP = 1,000,335` (`= 5×G`). **Corrupt payload (valid IPv4 hdr):** egress verifier catches all `VERIFY_ERR = 200,098`/port (5/5). **Recovery:** `VERIFY_OK = 200,076`/port, 0 err.                                                                     |
| **HW-Timestamped Latency** (`g3`, `benchmark_latency_test.py`)                     |      **74/74 PASS**       | Timestamped `Port 0 ingress SOP → bench_frame_verify egress SOP`: unloaded `0→1` & `5→1` contention **73 / 73 / 85 / 100 / 125 cyc (182.5–312.5 ns)** for 100–1400 B (**0 jitter**); full-rate 5→1 overload **73–594 cyc (1.485 µs)** @ 100 B, **125–776 cyc (1.940 µs)** @ 1400 B.                                                    |
| **5-Min Multi-Port Soak & Fan-In** (`g2`, `benchmark_test.py` + `filter_tests.py`) |  **44/44 & 68/68 PASS**   | **58,392,985 frames verified byte-for-byte** (incl. parser-generated FCS) across 5 flows × 5 sizes (60 s/size, 400 Mbps payload, 0 err/drops); 8 routing/fan-in cases incl. **5→1** (2.50M frames) & **5→3** (`[2×G, 2×G, 1×G, 0, 0]`). (`g3` also passed 44/44 regression.)                                                           |
| **2-Board DE25 ↔ KU5P & Loopbacks** (`hw_test_rules.py`, `hw_test_loopback.py`)    | **15/15 & 4× 16/16 PASS** | Live SerDes + PCIe XDMA MAC/IPv4 rewrites, 802.1Q/QinQ insert/edit/remove, DROP, L2 fwd, 1 kB Mode-0 C2H; `g25` CH3 SMA loopback **4× consecutive 16/16** (`Run1–3` same daemon + `Run4` after same-boot daemon restart, 0 malformed HPS frames); GTS **290,384/290,384**; HPS mSGDMA **335/335**.                                     |
| **Verilator 5.032 Regressions**                                                    |    **6/6 SUITES PASS**    | `sim/fifo_v2` **102/0** (64-cell/2048 B); `sim/switch_golden` **10/10** (Mode 0 & 1 incl. 16-beat); `sim/packet_processing` **20/20** (incl. zero-gap mixed traffic); `sim/filtering` **43/0**; `sim/ku5p_tx` **5/5**; `sim/benchmark_tb` **PASS**.                                                                                    |

- **Verification Boundaries:** On-chip benchmark suites run with `CHECK_FCS=0, ADD_FCS=1` on untagged Ethernet + IPv4 frames (constant payload, ingress-port rules), while VLAN/QinQ and header rewrites are verified on the live 2-board DE25 ↔ KU5P link. Timing margins on `g25` HITL (`+0.003 ns` setup) and `g3` benchmark (`+0.002 ns` setup, fixed seed) are tight; ingress bad-FCS injection (`CHECK_FCS=1`), mixed-size traffic, and multi-seed timing optimization remain optional follow-ups.

---

## Appendix A: RTL Microarchitecture Block Diagrams

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/arch_main_top.svg" title="Main Top Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure A1: Main Top (<code>packet_switch_top</code> / <code>packet_switch_de25_top</code>) — 100 MHz APB3 control plane, 5× 1024-bit @ 400 MHz switch fabric, and 58-cycle inline packet-processing loop.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/arch_multiport_switch.svg" title="Multi-Port Switch Fabric" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure A2: Multi-Port Switch Fabric (<code>multiple_port_packet_handling</code>) — Mode 1 Shared Cell Pool (<code>BUFFER_MODE=1</code>, 128 cells (bench) / 64 cells (g25) × 128 B with backpressure) vs. Mode 0 Port-Based Dedicated Packet RAMs.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/arch_header_deparser.svg" title="Header Deparser" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure A3: Header Deparser (<code>header_deparser</code>, 13 cycles inside the 20-cycle <code>header_align_fifo</code> window) — parallel L2/VLAN/QinQ extraction, IPv4 checksum check, optional FCS check, and header stripping.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/arch_packet_filtering.svg" title="Packet Filtering" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure A4: Packet Filtering (<code>packet_filtering</code>, 9 cycles overlapped with parser-copy hold) — 8-rule parallel Ethernet, IPv4/proto, and 16-port ingress mask engines feeding the priority encoder and APB3 debug.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/arch_header_parser.svg" title="Header Parser" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure A5: Header Parser (<code>header_parser</code>, 29 cycles) — dynamic MAC/IPv4/802.1Q/QinQ rewrite mux, IPv4 header checksum recomputation, and Ethernet FCS generation.
</div>

---

## Appendix B: Live HW/SW Control-Plane Web GUI Demo

The Python/HTTP/JSON Web GUI drives DE25 HPS APB3 CSRs (`0x2000_0100`) and KU5P PCIe XDMA streams for interactive TX injection, live 8-rule filter/rewrite programming, and real-time RX packet inspection:

<div class="row">
    <div class="col-sm-12 mt-3">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/GUI_WEB_TX.png" title="Web GUI — TX Frame Configuration" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-12 mt-3">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/GUI_WEB_FILTER.png" title="Web GUI — APB3 Filter & Header-Rewrite Rules" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-12 mt-3">
        {% include figure.liquid loading="lazy" path="assets/img/projects/HITL/GUI_WEB_RX.png" title="Web GUI — Live RX Packet Capture & Checksum Verdicts" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Figure B1: Live Web GUI control plane — (top) TX Ethernet/IPv4/VLAN/QinQ frame builder, (middle) APB3 8-rule filter & rewrite editor with wildcard masks and match-vector debug, and (bottom) live RX capture table with Ethernet FCS and IPv4 checksum (IPC) badges.
</div>

---

## Appendix C: Sanitized STA & Hardware Verification Excerpts

### C.1 DE25 `g25` HITL & `g3` Bench Post-Fit STA Summary (Quartus Prime Pro 25.3.1)

| Build / Clock Domain       | Setup WNS (ns) | Hold WNS (ns) | Fmax / Recovery | Failing Paths |
| :------------------------- | :------------: | :-----------: | :-------------: | :-----------: |
| **`g25` HITL `outclk400`** |    `+0.003`    |   `+0.007`    | `Rec +0.524 ns` |      `0`      |
| **`g3` Bench `outclk400`** |    `+0.002`    |    `0.000`    |  `400.32 MHz`   |      `0`      |
| **`g3` Bench `outclk100`** |    `+2.728`    |    `0.000`    |        —        |      `0`      |

### C.2 On-Board Hardware Latency (`g3`, `sw/benchmark_latency_test.py` — 74/74 PASS)

_Measurement points: `Port 0 ingress SOP` (`packet_switch_top`) → `egress SOP` (`bench_frame_verify`)._

| Payload Size | Unloaded `0→1` (cyc / ns) | `5→1` Contention (cyc / ns) | `5→1` Full-Rate Overload Min..Max (cyc / µs) |
| :----------: | :-----------------------: | :-------------------------: | :------------------------------------------: |
|  **100 B**   |     `73` / `182.5 ns`     |      `73` / `182.5 ns`      |           `73 .. 594` (`1.485 µs`)           |
|  **200 B**   |     `73` / `182.5 ns`     |      `73` / `182.5 ns`      |                      —                       |
|  **400 B**   |     `85` / `212.5 ns`     |      `85` / `212.5 ns`      |                      —                       |
|  **800 B**   |    `100` / `250.0 ns`     |     `100` / `250.0 ns`      |                      —                       |
|  **1400 B**  |    `125` / `312.5 ns`     |     `125` / `312.5 ns`      |          `125 .. 776` (`1.940 µs`)           |

### C.3 On-Board `5→1` Overload, Negative Injection & 5-Min Soak Summary

| Suite (Build)              |     Result     | Key Measured Hardware Proof                                                       |
| :------------------------- | :------------: | :-------------------------------------------------------------------------------- |
| **Overload 1400 B (`g3`)** | **51/51 PASS** | `57.54 Gbps` frame-level (`56.02 Gbps` payload) on `dst0`, `delta = 0`, `ERR = 0` |
| **Overload 100 B (`g3`)**  | **51/51 PASS** | `44.18 Gbps` frame-level (`32.01 Gbps` payload) on `dst0`, `delta = 0`, `ERR = 0` |
| **Bad IPv4 Csum (`g3`)**   | **25/25 PASS** | `VERIFY_OK = 0` (0 leaked), `PROC_DROP = 1,000,335` (`= 5×G`), `ERR = 0`          |
| **Corrupt Payload (`g3`)** | **25/25 PASS** | `CHECK_FCS=0`: egress verifier catches all `VERIFY_ERR = 200,098`/port (`5/5`)    |
| **5-Min Soak (`g2`)**      | **44/44 PASS** | `58,392,985` frames verified byte-for-byte, `0` ERR / SW / FIFO drops             |

### C.4 Clock Domains & CDC Checks Summary

| Clock Domain / Crossing                  | Target & Role                                           | CDC Mechanism & Check Result                                                                |
| :--------------------------------------- | :------------------------------------------------------ | :------------------------------------------------------------------------------------------ |
| **`outclk400` (400 MHz, DE25)**          | Core 5-port switch & 58-cycle pipeline                  | Quartus 25.3.1 STA + Design Assistant (`14/85` rules flagged, `CDC-50004=0`, `CDC-50102=0`) |
| **`outclk100` ↔ `outclk400` (DE25)**     | 100 MHz APB3 CSRs & telemetry (`apb_pd_bridge`)         | Quasi-static CSRs / async sync; Quartus STA (`+2.728 ns` setup) + DA CDC clean              |
| **`156.25 MHz` ↔ `400 MHz` (DE25)**      | 2.5GBASE-X GTS SerDes (`CH2`/`CH3`, TI LMK62E2)         | Async CDC FIFOs; Quartus STA + live 2-board & 4× 16/16 loopback PASS                        |
| **`312.5 MHz` ↔ `400 MHz` (KU5P)**       | 8-bit GTY GMII ↔ 1024-bit datapath (`avalon_SP/PS_cdc`) | Vivado 2026.2 STA (`WNS +0.154 ns`, `WHS +0.010 ns`, 0 CW)                                  |
| **`250 MHz` ↔ `312.5 / 400 MHz` (KU5P)** | PCIe Gen3 x4 XDMA (128-bit) ↔ TX/RX                     | `1024×145` async CDC FIFO & 64 KB C2H FIFO; Vivado STA (0 err, 0 CW) + 15/15 HW PASS        |

---

## Appendix D: Physical Hardware Component BOM

| Component Category           | Device / Part Model   | Vendor / Model ID                       | Primary Functional Role & Interconnect                                                            |
| :--------------------------- | :-------------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------ |
| **Switch & Filter Platform** | Terasic DE25-Standard | Intel Agilex 5 (`A5ED013BB32AE4SCS`)    | Executes 400 MHz 5-port switch fabric, 145 ns L2/L3/VLAN/QinQ filter, and HPS APB3 control.       |
| **High-Speed Breakout**      | Terasic HSMC-XTS      | Terasic                                 | Adapts HSMC bank 1A GTS transceiver lanes to coaxial SMA ports (`J9–J16`).                        |
| **Clock Reference Source**   | LMK62E2-156M25EVM     | Texas Instruments                       | Generates differential 156.25 MHz low-jitter reference clock for cross-vendor SerDes PLL locking. |
| **Coaxial to SFP+ Adapter**  | TE0422-03 Module      | Trenz Electronic                        | Adapts 4x SMA differential coax cables (2x TX, 2x RX) to an SFP+ footprint.                       |
| **Form-Factor Adapter**      | WADQS-28-MEL          | 10GTek                                  | Passive adapter converting SFP+ to QSFP28 form factor for KU5P ingress/egress.                    |
| **PCIe ↔ SFP Platform**      | RK-XCKU5P-F V1.2      | OpenSourceSDRLab (`xcku5p-ffvb676-2-i`) | Receives/transmits 2.5GBASE-X streams via GTY PCS and bridges to host via PCIe Gen3 x4 XDMA.      |
