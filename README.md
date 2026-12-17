<div align="center">

# Hi, I'm Priyanshu Patel 👋

**M.E. in VLSI & Microelectronics Design** · **Cryogenic CMOS, Open-Source Silicon & FPGA Quantum Hardware**

[![GitHub](https://img.shields.io/badge/GitHub-@priyanshu0915-181717?style=flat-square&logo=github)](https://github.com/priyanshu0915)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Priyanshu%20Patel-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/priyanshu-patel-a41903268/)

</div>

---

### About Me

I’m an **M.E. student in VLSI and Microelectronics Design** at **The Maharaja Sayajirao University of Baroda** (with a B.Tech. in Electronics and Communication Engineering from **Dharmsinh Desai University**).

My work focuses on **building the hardware stack for scalable quantum processors and open-source silicon**—bridging **cryogenic CMOS device & IC design (300 K → 4.2 K)**, **frontend/backend VLSI & physical verification**, and **low-latency FPGA qubit readout architectures**.

---

### What I'm Working On

- **Cryogenic CMOS & Device Modeling:** Calibrating open-source PDKs (`SKY130` BSIM4) and exploring `16 nm` FinFET (`bsimcmg.osdi`) scaling down to `4.2 K` for quantum control and readout ICs within strict `~1 mW/qubit` thermal budgets.
- **FPGA Quantum Readout & DSP:** Designing pipelined SystemVerilog architectures for real-time multi-qubit state classification (Dual Linear Optimal filtering + NG-RC polynomial classifiers) targeting RFSoC / QICK and Zynq-7000 platforms.
- **Open-Source EDA & PDK Verification:** Contributing to and running DRC, LVS, and parasitic extraction (PEX) regression workflows across `SKY130A`, `IHP-SG13G2`, `IHP-SG13CMOS5L`, and `GF180MCU`.
- **Quantum Information & Cryptography:** Exploring quantum visual secret sharing and quantum circuit protocols using Python and IBM Qiskit.

---

### Featured Projects

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| **[Cryogenic CMOS: SKY130 → 16 nm FinFET](https://github.com/priyanshu0915/cryo-cmos-sky130-to-finfet)** | Cryo-CMOS / Analog & Digital IC | End-to-end `300 K → 77 K → 4.2 K` workflow in `iic-osic-tools`: SKY130 BSIM4 calibration, 5-stage RO PEX, `L = 0.5 µm` 5T-OTA layout (`Magic` DRC=0, `Netgen` LVS, `ngspice-47`) with 4.2 K shot/1/f/Pelgrom noise overlays, and `16 nm` FinFET (`bsimcmg.osdi`) comparison. |
| **[FPGA Quantum Readout](https://github.com/priyanshu0915/FPGA-Quantum-Readout)** | Quantum Hardware / RTL | Pipelined SystemVerilog multi-mode qubit state classifier (up to 5 qubits, fixed 17-cycle latency). Architected for `500 MHz` on Zynq UltraScale+ RFSoC (QICK) and verified post-synthesis at `285.7 MHz` (`xc7z045`) in Vivado. |
| **[Quantum Visual Secret Sharing](https://github.com/priyanshu0915/Quantum-Visual-Secret-Sharing)** | Quantum Cryptography / Qiskit | Quantum visual secret sharing protocol exploration and circuit simulation built with Python and IBM Qiskit. |
| **[16-Bit ALU in VHDL](https://github.com/priyanshu0915/16-bit-Arithmetic-Logic-Unit-ALU-Design-in-VHDL)** | Digital VLSI / RTL | 15-operation 16-bit ALU in VHDL (including Hamming weight & parity checking) with testbench verification and timing optimization up to `~70 MHz`. |

---

### Open-Source Contributions

- **[iic-jku/open-pdks-regression-tests — PR #41 (Merged)](https://github.com/iic-jku/open-pdks-regression-tests/pull/41):** Added `ihp-sg13g2` bipolar transistor cells to the open-source DRC/LVS/PEX PDK regression test suite.

---

### Tech Stack & EDA Toolchain

- **HDLs & Verification:** SystemVerilog, VHDL, Verilog, Vivado, GHDL, GTKWave
- **Custom IC, SPICE & Layout:** `ngspice`, `Magic`, `Netgen`, `KLayout`, `OpenVAF / OSDI`, `LTspice`
- **PDKs & Open-Source Flows:** `SKY130`, `IHP-SG13G2`, `GF180MCU`, `iic-osic-tools`
- **Languages & Scientific Computing:** Python, C/C++, MATLAB, Scilab, IBM Qiskit
- **Environment:** Linux (Ubuntu / WSL), Docker, Git

---

### Open to Collaborating On

- **Frontend & Backend VLSI:** RTL design, verification, synthesis, physical design (RTL-to-GDSII), and DRC/LVS/PEX signoff
- **Quantum Hardware Circuits:** Cryogenic CMOS (`300 K → 4.2 K`), qubit readout pipelines, and qubit control circuits (ASIC & FPGA)
- **Open-Source Silicon & PDKs:** `SKY130`, `IHP-SG13G2`, `GF180MCU`, compact modeling (`BSIM4` / `BSIM-CMG OSDI`), and EDA regression suites

---

### Connect With Me

- **LinkedIn:** [Priyanshu Patel](https://www.linkedin.com/in/priyanshu-patel-a41903268/)
- **GitHub:** [@priyanshu0915](https://github.com/priyanshu0915)
