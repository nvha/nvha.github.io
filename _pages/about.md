---
layout: about
title: About
permalink: /
subtitle: Network Modeling & FPGA Systems Engineer | Ph.D.

profile: false # Disables the profile image/card

selected_papers: true
social: true

announcements:
  enabled: false
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

**Phoenix, Arizona** &nbsp;|&nbsp; [nvha.dtvt@gmail.com](mailto:nvha.dtvt@gmail.com) &nbsp;|&nbsp; _U.S. Permanent Resident_

---

I am a **Network Modeling & FPGA Systems Engineer (Ph.D.)** focused on system-level design, protocol architecture, and hardware dataflow optimization—bridging discrete-event network simulation (`ns-3`, C++, P4, TDMA) with live **Intel Agilex 5** and **AMD Kintex UltraScale+** FPGA systems.

| <i class="fa-solid fa-network-wired"></i> Network Modeling & Protocol Systems | <i class="fa-solid fa-microchip"></i> Networking & Satellite FPGA Systems                       | <i class="fa-solid fa-wave-square"></i> Model-Based & Fixed-Point FPGA                                    |
| :---------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **Protocols:** TCP/NC, Deterministic TDMA + GF(2⁸) EC, AQM, SDN               | **RTL & Fabric:** SystemVerilog, 409.6 Gbps @ 400 MHz internal switch, 58-cycle L2/L3/VLAN/QinQ | **Shared-Core AWGN:** 64 streams, 38 DSPs, 400 MHz STA (413.56 MHz $F_{\max}$), 74 dB SNR (−33 to +41 dB) |
| **Data Planes:** P4-16, INT Telemetry, BMv2, P4Runtime/gRPC                   | **High-Speed I/O & Debug:** PCIe Gen3 x4 XDMA, 2.5GBASE-X SerDes, APB3, SignalTap / Vivado ILA  | **Model-Based Flows:** MATLAB/Simulink, DSP Builder, Synopsys Synphony                                    |
| **Simulation:** `ns-3` (10 yrs), Custom C++ Engines, Python, Mininet          | **Silicon & Bring-Up:** Intel Agilex 5, AMD Kintex UltraScale+, HPS Linux UIO, Verilator        | **Legacy (2011–2015):** 4×4 MU-MIMO Channel Emulator, 2×2 MIMO-OFDM STBC                                  |

> **Cross-Functional Leadership:** Operating natively across traditional functional boundaries—capable of leading dedicated protocol/software groups, RTL design teams, or cross-functional HW/SW Co-Design divisions to transform complex protocol mathematics into production hardware & software architectures.

<div class="row justify-content-center">
    <div class="col-sm-10 col-md-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/dual_architect.jpg" title="Networking & FPGA Synergy" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption text-center">
Figure 1: The HW/SW Co-Design Engine: Fusing scale-out network transport protocol architecture directly with physical FPGA silicon acceleration. <em>(Illustration generated via Gemini AI)</em>.
</div>

---

### Key Metrics at a Glance

- **8+ Years** of Advanced R&D Leadership in Full-Stack HW/SW Co-Design & Protocol Architecture
- **409.6 Gbps** Internal FPGA Switch Fabric Capacity (1024-bit @ 400 MHz, timing-closed on Intel Agilex 5 & AMD Kintex UltraScale+)
- **Multi-Board HITL Link Emulation** Real-time AWGN hardware generators (−33 to +41 dB SNR) & SerDes interconnects
- **>99% Reliability in Low-Power WSNs** Sustained under severe 50% link-loss via joint TDMA & Erasure Coding
- **7x SDN Load Balancing** over OSPF & **36% Multicast Transfer Time Reduction** via P4 data planes
- **40+ Peer-Reviewed Publications** (3 Best Paper Awards) & **14+ Funded R&D Grants (\$100k+)**

---

### Core Engineering Pillars

#### 1. Network Systems, Protocols & SDN (Primary Focus)

- **TDMA & Deterministic MAC Protocols:** Time Division Multiple Access (TDMA) dynamic slot allocation architectures, microsecond-level frame synchronization protocols, and collision-free channel access scheduling for bounded-latency wireless and mesh networks.
- **High-Speed Transport Protocols:** Loss-masking transport frameworks (TCP/NC), custom ACK accumulation state machines, proactive FEC, duplicate ACK generators, and tail-latency elimination.
- **Programmable Data Planes (P4) & Observability:** P4-16 in-band telemetry (INT) in ns-3 and BMv2 with custom 8-byte control headers (`Success_Check`) for microsecond-precision queue/jitter tracking and localized recirculation port fast-reroute packet recovery.
- **SDN & Control Planes:** Self-healing dynamic routing protocols (SDN-FEDRP on RYU OpenFlow controllers) yielding a 7x load-balancing improvement over standard OSPF, paired with discrete-event network modeling in **ns-3** and **Mininet**.

<div class="row justify-content-center">
    <div class="col-sm-10 col-md-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/sdn_fedrp/Fig-Case2-OSPF-001-001.jpg" title="SDN-FEDRP on RYU OpenFlow controllers" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption text-center">
    Figure 2: Path allocation using the Fairness-Enhanced Dynamic Routing Protocol (SDN-FEDRP).
</div>

#### 2. Hardware Architecture & FPGA Acceleration

- **Full-Stack RTL & Logic Design:** SystemVerilog/Verilog, high-speed DSP pipelines, 512-bit wide AXI4-Stream interfaces (operating at 375MHz+), APB interfaces, and pre/post-silicon validation.
- **FPGA Datapaths & Offloading:** Ultra-wide 1024-bit packet processing pipelines, host-to-FPGA PCIe 3.0x4 DMA streaming, and custom protocol offload engines.
- **Silicon Platforms & Emulation:** Heterogeneous Hardware-in-the-Loop (HITL) multi-board link emulation, real-time AWGN hardware generators (sweeping SNR from −33 dB to +41 dB), 4×4 MU-MIMO channel emulators, and 2×2 MIMO-OFDM baseband transceivers across **Intel Agilex 5 (DE25)**, **Intel Agilex 7**, **Stratix II/III/IV**, and **AMD Xilinx Kintex UltraScale+ (KU5P)** FPGAs with **TI LMK62E2** SerDes reference clocking.

<div class="row justify-content-center">
    <div class="col-sm-12 col-md-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/HITL/figure1.png" title="Conceptual Block Diagram" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption text-center">
    Figure 3: Conceptual system block diagram illustrating Heterogeneous Hardware-in-the-Loop (HITL) multi-board link emulation.
</div>

---

### Research Leadership & Academic Background

I earned my Ph.D. in Computer Science & Systems Engineering from **Kyushu Institute of Technology** (Japan), serving as Principal Investigator (PI) and key researcher across **15 competitive national and international R&D grants** focusing on resilient protocol stacks, network reliability, low-latency industrial WLAN, and MAC-PHY cross-layer design.

As Laboratory Supervisor and Co-founder of [<img src="assets/img/ICTLAB_Logo.jpg" style="height: 24px; vertical-align: middle; margin-right: 4px;" alt="ICTLAB Logo">**ICTLAB**](https://sites.google.com/view/ictlabvn) at the **University of Science** (Vietnam), I directed 20+ graduate and undergraduate researchers, managed multi-year government and industry R&D grants ($100,000+ funded), and authored **40+ peer-reviewed international publications** earning 3 international Best Paper Awards.

Additionally, I have designed and delivered specialized graduate-level lectures on SDN architectures, OpenFlow control mechanisms, and Ryu/Mininet network topologies for the **City College of New York (CCNY)**.

<div class="row justify-content-center">
    <div class="col-sm-10 col-md-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/ictlab_mem.jpg" title="ICTLAB Team" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption text-center">
    Figure 4: ICTLAB research group and laboratory members at the University of Science.
</div>

---

### Technical Instruction & Industry Certifications

- **Cisco Certified Academy Instructor (CCAI — CCNA & CCNA Security)** and **MCSE/MCSA**: Architected departmental networking curricula and mentored student teams to a **2nd-place national finish** in the Cisco NetRiders Competition.

---

<img src="assets/img/skills/cpp_logo.webp" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/sv_logo.jpg" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/python_logo.webp" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/ns-3_logo.png" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/packettracer_logo.webp" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/wireshark_logo.webp" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/Linux_logo.png" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/Quartus_logo.png" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/vivado_logo.png" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/Matlab_logo.png" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/P4_logo.webp" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/openflow_icon.webp" style="height: 32px; vertical-align: middle; margin-right: 16px;"><img src="assets/img/skills/ryu_logo.png" style="height: 32px; vertical-align: middle;">

---
