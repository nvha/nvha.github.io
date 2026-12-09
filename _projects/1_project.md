---
layout: page
title: 400 Gbps-Class Multi-Vendor FPGA Switch & Inline Packet Filter
description: "Timing-closed 400 MHz (409.6 Gbps) 5-port Ethernet switch and inline L2/L3/VLAN/QinQ filter on Intel Agilex 5 bridged live to AMD Kintex UltraScale+ over 2.5GBASE-X SerDes and PCIe Gen3 x4 XDMA. <br><br>**Keywords:** FPGA Architecture, SystemVerilog, 400 MHz Timing Closure, Packet Switching & Filtering, VLAN/QinQ, SerDes, PCIe Gen3 x4 DMA, APB3 CSRs, HW/SW Co-Design, HITL"
img: assets/img/projects/HITL/figure2.png
importance: 1
category: "FPGA & Hardware Acceleration"
related_publications: false
---

## 1. Executive Summary

Heterogeneous multi-vendor field-programmable gate array (FPGA) environments present significant physical and logical alignment challenges for high-throughput, low-latency inter-chip communication. This project presents a timing-closed, hardware-verified **5-port 2.5GBASE-X Ethernet packet switch, inline L2/L3/VLAN/QinQ filter, and Hardware-in-the-Loop (HITL) link emulation platform** bridging an **Intel Agilex 5 FPGA (Terasic DE25-Standard)** and an **AMD/Xilinx Kintex UltraScale+ FPGA (KU5P)**.

The physical link utilizes an external Texas Instruments LMK62E2 low-jitter oscillator delivering a **156.25 MHz** reference clock to lock heterogeneous SerDes transceivers across vendors. On the DE25, a **1024-bit @ 400 MHz** switch fabric (yielding **409.6 Gbps** internal pipeline capacity) feeds a deterministic **58-cycle** inline packet-processing pipeline (`header_deparser` → `header_align_fifo` → `packet_filtering` → `header_parser`). On the KU5P, a bi-directional **PCIe Gen3 x4 XDMA** (C2H + H2C) ↔ **2.5G SFP** transport streams frames between host memory and the live SerDes link.

---

## 2. End-to-End Architecture & Clock Domains

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/HITL/figure1.png" title="Conceptual Block Diagram" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 1: Conceptual system block diagram illustrating end-to-end data pipelines, physical interconnects, and external SerDes clock distribution.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/HITL/figure2.png" title="Physical Laboratory Hardware Setup" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 2: Physical laboratory hardware-in-the-loop setup demonstrating inter-board coaxial differential cabling and form-factor converters.
</div>

* **DE25 5-Port Switch Fabric (1024-bit @ 400 MHz = 409.6 Gbps):**
  * **Port 0:** HPS ARM + 256-bit duplex mSGDMA (`h2f` / `f2h`).
  * **Port 1:** GTS CH3 (XTS SMA `J9/J11` TX, `J10/J12` RX) ↔ KU5P 2.5GBASE-X link.
  * **Port 2:** GTS CH2 (XTS SMA `J13/J15` TX, `J14/J16` RX) independent 2.5G port.
  * Buffered via per-port 8-beat skid FIFOs and a 4 KB shared cell pool (`MAX_FRAME_BYTES = 2048`).
* **58-Cycle Inline Packet-Processing Pipeline:**
  1. **`header_deparser` (13 cycles):** Extracts L2 MAC, 802.1Q/QinQ VLAN tags, EtherType, and IPv4 headers while evaluating FCS/IPv4 checksums.
  2. **`header_align_fifo` (20 cycles):** Store-and-forward alignment releasing five FIFOs together after the FCS/checksum verdict.
  3. **`packet_filtering` (9 cycles):** 8-rule L2/L3/VLAN/QinQ/16-port-ingress filter with per-side wildcard masks (`((data ^ match) & ~wild) == 0`) and priority-encoded action/rewrite bundle.
  4. **`header_parser` (29 cycles):** Applies dynamic MAC/IPv4/802.1Q/QinQ insert, edit, or remove rewrites with automatic frame-length adjustment, IPv4 header checksum recomputation, and Ethernet FCS generation.
* **KU5P Bi-Directional PCIe ↔ SFP Transport:**
  * **RX (SFP → PC):** 2.5G GTY PCS (8-bit GMII @ 312.5 MHz) → `avalon_SP_cdc` (8→1024) → optional deparser @ 400 MHz → `avalon_PS_cdc` (1024→128) → 64 KB FIFO → XDMA C2H (128-bit @ 250 MHz).
  * **TX (PC → SFP):** XDMA H2C (128-bit @ 250 MHz) → `1024×145` async FIFO → GMII TX framer @ 312.5 MHz → GTY PCS → SFP.
* **HW/SW Control Plane:** HPS `lwhps2fpga` → custom `apb_pd_bridge` (APB3 CSRs at `0x2000_0100`) with full rule/mask/action readback and match-vector debug, driven by a unified Python/HTTP/JSON Web GUI and `filter_config` daemon.

---

## 3. Hardware Component Inventory

| Component Category | Device / Part Model | Vendor / Model ID | Primary Functional Role & Interconnect |
| :--- | :--- | :--- | :--- |
| **Switch & Filter Platform** | Terasic DE25-Standard | Intel Agilex 5 (`A5ED013BB32AE4SCS`) | Executes 400 MHz 5-port switch fabric, 58-cycle L2/L3/VLAN/QinQ filter, and HPS APB3 control. |
| **High-Speed Breakout** | Terasic HSMC-XTS | Terasic | Adapts HSMC bank 1A GTS transceiver lanes to coaxial SMA ports (`J9–J16`). |
| **Clock Reference Source** | LMK62E2-156M25EVM | Texas Instruments | Generates differential 156.25 MHz low-jitter reference clock for SerDes PLL locking. |
| **Coaxial to SFP+ Adapter** | TE0422-03 Module | Trenz Electronic | Adapts 4x SMA differential coax cables (2x TX, 2x RX) to an SFP+ footprint. |
| **Form-Factor Adapter** | WADQS-28-MEL | 10GTek | Passive adapter converting SFP+ to QSFP28 form factor for KU5P ingress/egress. |
| **PCIe ↔ SFP Platform** | RK-XCKU5P-F V1.2 | OpenSourceSDRLab (`xcku5p-ffvb676-2-i`) | Receives/transmits 2.5GBASE-X streams via GTY PCS and bridges to host via PCIe Gen3 x4 XDMA. |

---

## 4. Silicon Utilization, Timing Closure & Verification

| Target / Suite | Measured Result |
| :--- | :--- |
| **DE25 (Quartus Prime Pro 25.3.1)** | **31,590 / 46,800 ALMs (68%)**, 226 / 358 RAM blocks (63%), **400 MHz WNS +0.155 ns** (TNS 0, 0 failing paths; persistent QSPI boot verified) |
| **KU5P (Vivado 2026.2)** | **39,068 registers (9.00%)**, 104 BRAM (21.67%), **WNS +0.099 ns**, WHS +0.010 ns (0 errors, 0 critical warnings) |
| **Verilator 5.032 Regressions** | `sim/filtering` **43 checks, 0 errors**; `sim/packet_processing` **13/13 PASS** + `tb_stress` **8/8 PASS**; `sim/ku5p_tx` **5/5 PASS** |
| **Live DE25 ↔ KU5P Suite (`hw_test_rules.py`)** | **15/15 PASS** (MAC/IPv4 rewrites, 802.1Q/QinQ insert/edit/remove, explicit DROP, and unmatched L2 forwarding across physical SerDes links) |
