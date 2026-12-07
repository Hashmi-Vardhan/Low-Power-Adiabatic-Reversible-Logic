# Low Power Adiabatic Reversible Logic for VLSI Circuits

Transistor-level design and comparative performance analysis of reversible logic gates, sequential storage and a Reversible Linear Feedback Shift Register (RLFSR) using conventional CMOS and Positive Feedback Adiabatic Logic (PFAL) in 180 nm technology.

Undergraduate project work at NIT Andhra Pradesh, completed in 2024.

`Cadence Virtuoso` `180 nm` `CMOS` `PFAL` `Reversible Logic` `RLFSR`

---

## Contents

- [Project overview](#project-overview)
- [Reversible logic fundamentals](#reversible-logic-fundamentals)
- [Design methodology](#design-methodology)
- [Feynman gate](#feynman-gate)
- [Fredkin gate](#fredkin-gate)
- [Toffoli gate](#toffoli-gate)
- [Reversible D flip-flop](#reversible-d-flip-flop)
- [Reversible linear feedback shift register](#reversible-linear-feedback-shift-register)
- [Comparative performance analysis](#comparative-performance-analysis)
- [Key findings](#key-findings)
- [Conclusion](#conclusion)

---

## Project overview

This study combines the information-preserving logical mappings of reversible gates with the energy-recovery approach of adiabatic logic. The objective is to evaluate power consumption, propagation delay and power-delay product (PDP) of individual reversible gates, and extend the circuit implementations to sequential logic and an RLFSR key-generation circuit.

Five circuit types were implemented in both conventional CMOS and PFAL: Feynman, Fredkin, Toffoli, reversible D flip-flop and RLFSR.

---

## Reversible logic fundamentals

Reversible Boolean gates have a one-to-one mapping between input and output vectors, allowing inputs to be reconstructed from outputs. This property alone does not guarantee zero physical energy dissipation.

PFAL combines positive feedback with a time-varying power clock to support gradual charging and partial energy recovery. The comparison uses conventional CMOS as the reference implementation.

---

## Design methodology

| Parameter | Configuration |
| :--- | :--- |
| EDA environment | Cadence Virtuoso |
| Technology | 180 nm |
| Technology library | GPDK180 |
| Simulation environment | ADE L |
| Analysis | Transient |
| Logic styles | Conventional CMOS and PFAL |
| Quantitative metrics | Power, propagation delay and PDP |

The design workflow included transistor-level schematic entry, check-and-save, transient testbench configuration, output waveform analysis, power and delay measurements using the Cadence calculator, and symbol creation for hierarchical circuit integration.

The schematics and waveforms below document the original circuit implementations. Expand each implementation to view its evidence.

---

## Feynman gate

The Feynman gate (controlled XOR) maps (A, B) to (A, A XOR B). The unchanged control output and XOR output allow the input pair to be reconstructed.

<details>
<summary><b>Conventional CMOS implementation</b> — schematic and transient waveform</summary>

**Schematic**

![Conventional CMOS Feynman gate schematic](schematics/cmos/feynman.png)

**Transient waveform**

![Conventional CMOS Feynman gate waveform](waveforms/cmos/feynman.png)

</details>

<details>
<summary><b>PFAL implementation</b> — schematic and transient waveform</summary>

**Schematic**

![PFAL Feynman gate schematic](schematics/pfal/feynman.png)

**Transient waveform**

![PFAL Feynman gate waveform](waveforms/pfal/feynman.png)

</details>

---

## Fredkin gate

The Fredkin gate is a three-input, three-output controlled swap. When the control is 0, the other two inputs pass through unchanged; when it is 1, they are exchanged.

<details>
<summary><b>Conventional CMOS implementation</b> — schematic and transient waveform</summary>

**Schematic**

![Conventional CMOS Fredkin gate schematic](schematics/cmos/fredkin.png)

**Transient waveform**

![Conventional CMOS Fredkin gate waveform](waveforms/cmos/fredkin.png)

</details>

<details>
<summary><b>PFAL implementation</b> — schematic and transient waveform</summary>

**Schematic**

![PFAL Fredkin gate schematic](schematics/pfal/fredkin.png)

**Transient waveform**

![PFAL Fredkin gate waveform](waveforms/pfal/fredkin.png)

</details>

---

## Toffoli gate

The Toffoli gate (controlled-controlled NOT) preserves both control inputs and inverts the target only when both controls are 1. The logical mapping is (A, B, C) to (A, B, C XOR (A AND B)).

<details>
<summary><b>Conventional CMOS implementation</b> — schematic and transient waveform</summary>

**Schematic**

![Conventional CMOS Toffoli gate schematic](schematics/cmos/toffoli.png)

**Transient waveform**

![Conventional CMOS Toffoli gate waveform](waveforms/cmos/toffoli.png)

</details>

<details>
<summary><b>PFAL implementation</b> — schematic and transient waveform</summary>

**Schematic**

![PFAL Toffoli gate schematic](schematics/pfal/toffoli.png)

**Transient waveform**

![PFAL Toffoli gate waveform](waveforms/pfal/toffoli.png)

</details>

---

## Reversible D flip-flop

The sequential circuit study extends the reversible gate designs to one-bit data storage. Both conventional CMOS and PFAL versions are documented with transient waveforms.

![Reversible D flip-flop architecture](architecture/reversible_d_flip_flop.png)

<details>
<summary><b>Conventional CMOS implementation</b> — schematic and transient waveform</summary>

**Schematic**

![Conventional CMOS Reversible D flip-flop schematic](schematics/cmos/d_flip_flop.png)

**Transient waveform**

![Conventional CMOS Reversible D flip-flop waveform](waveforms/cmos/d_flip_flop.png)

</details>

<details>
<summary><b>PFAL implementation</b> — schematic and transient waveform</summary>

**Schematic**

![PFAL Reversible D flip-flop schematic](schematics/pfal/d_flip_flop.png)

**Transient waveform**

![PFAL Reversible D flip-flop waveform](waveforms/pfal/d_flip_flop.png)

</details>

---

## Reversible linear feedback shift register

The RLFSR combines sequential storage and feedback logic to investigate reversible pseudorandom sequence generation, motivated by hardware key-generation applications. This is a circuit-level simulation study, not a validation of cryptographic security or of the full state-space reversibility.

![RLFSR block diagram](architecture/rlfsr_block_diagram.png)

<details>
<summary><b>Conventional CMOS implementation</b> — schematic and transient waveform</summary>

**Schematic**

![Conventional CMOS Reversible linear feedback shift register schematic](schematics/cmos/rlfsr.png)

**Transient waveform**

![Conventional CMOS Reversible linear feedback shift register waveform](waveforms/cmos/rlfsr.png)

</details>

<details>
<summary><b>PFAL implementation</b> — schematic and transient waveform</summary>

**Schematic**

![PFAL Reversible linear feedback shift register schematic](schematics/pfal/rlfsr.png)

**Transient waveform**

![PFAL Reversible linear feedback shift register waveform](waveforms/pfal/rlfsr.png)

</details>

---

## Comparative performance analysis

Original reported numerical results from Table 4.2 of the project thesis (page 36).

| Logic style | Gate | Power (µW) | Delay (ns) | PDP (fJ) |
| :--- | :--- | ---: | ---: | ---: |
| CMOS | Feynman | 12.80 | 9.97 | 127.616 |
| CMOS | Fredkin | 11.40 | 0.290 | 3.306 |
| CMOS | Toffoli | 1.90 | 5.06 | 9.614 |
| PFAL | Feynman | 0.801 | 1.501 | 1.202 |
| PFAL | Fredkin | 0.634 | 0.038 | 0.024 |
| PFAL | Toffoli | 0.128 | 1.156 | 0.148 |

[Download performance data (CSV)](results/performance_comparison.csv)

PDP is the product of power and delay; the reported PDP values are retained at the original precision.

### Power consumption

![CMOS and PFAL power comparison](results/power_comparison.png)

### Propagation delay

![CMOS and PFAL delay comparison](results/delay_comparison.png)

### Power-delay product

![CMOS and PFAL PDP comparison](results/pdp_comparison.png)

---

## Key findings

Percentage reductions calculated relative to the corresponding CMOS reference, using the reported values above.

| Gate | Power reduction | Delay reduction | PDP reduction |
| :--- | ---: | ---: | ---: |
| Feynman | 93.74% | 84.94% | 99.06% |
| Fredkin | 94.44% | 86.90% | 99.27% |
| Toffoli | 93.26% | 77.15% | 98.46% |

- PFAL reduced all three reported metrics for each evaluated reversible gate under the original simulation conditions.
- Fredkin exhibited the largest relative reductions: 94.44% in power, 86.90% in delay and 99.27% in PDP.
- The D flip-flop and RLFSR implementations extend the study to sequential circuits; separate numerical power-delay results for these complete circuits are not reported in Table 4.2.

---

## Conclusion

The comparative study demonstrates the potential of PFAL for low-power reversible logic design. The original transistor-level simulations report substantial improvements in power consumption, delay and PDP across the Feynman, Fredkin and Toffoli gates, alongside schematic and waveform documentation of reversible sequential circuits.

This repository presents the circuit-design and simulation study through figures and reported results. Native Cadence design databases, licensed PDK files and simulation databases are not distributed.

---

[Back to top](#low-power-adiabatic-reversible-logic-for-vlsi-circuits)
