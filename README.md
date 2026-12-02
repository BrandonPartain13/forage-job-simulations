# Forage Job Simulations Portfolio

A collection of hands-on technical projects, diagnostic analyses, and engineering deliverables completed independently through [Forage](https://www.theforage.com/) virtual job simulations.

> **Simulation Disclaimer:** All projects, initial datasets, and system metrics in this repository reflect independent simulated training scenarios and do not represent official company work or proprietary systems.

---

## Completed Simulations

| Simulation | Focus Area | Tools & Standards Used | Deliverables |
| :--- | :--- | :--- | :--- |
| **Robotics & Control Engineering** | Diagnostic Analysis & Optimization | Python, Jupyter Notebook | [Diagnostic Report (.ipynb)](./RoboticArmDiagnosticReportGitHub/) |
| **GE Aerospace — Explore Electrical Engineering** | Aircraft Power Distribution & Navigation Diagnostics | Systems Architecture, 14 CFR / CS 25, RTCA DO-160G, Fault Isolation | [Power Distribution (.pptx)](./GEAerospaceElectricalEngineering/GE_Aerospace_Task_1_Completed.pptx) · [Navigation Assessment (.docx)](./GEAerospaceElectricalEngineering/GE_Aerospace_Task_2_Assessment.docx) · [Certificate (.pdf)](./GEAerospaceElectricalEngineering/GE_Aerospace_Completion_Certificate.pdf) |

---

## Project Highlights

### 1. GE Aerospace — Explore Electrical Engineering Job Simulation
* **Date:** December 2, 2026
* **Simulated Role / Context:** Aerospace Electrical & Systems Engineering (`Horizon Project`)
* **Standards & Frameworks:** 14 CFR / CS 25.1309, 25.1351, 25.1357, 25.1709 (EWIS); RTCA DO-160G environmental testing; hardware-in-the-loop (HIL) fault isolation

#### Task 1: Aircraft Power Distribution System Design
Designed a conceptual dual-generator, fault-tolerant aircraft power distribution architecture with independent sources, protected feeders, and prioritized load shedding:
* **Architecture & Redundancy:** Segregated Primary Panels A & B supplied independently by Engine 1 (`G1`) and Engine 4 (`G4`) generators, linked via a normally open controlled contactor (`Tie K`) to prevent cross-bus fault propagation.
* **Essential DC & Load Prioritization:** Dual isolated Transformer Rectifier Units (`TRU A` / `TRU B`) plus an isolated forward battery backup feed the **Essential DC Bus** (pitch trim, yaw damper, fire extinguisher, navigation memory), while shedding nonessential comfort loads (air conditioner, windshield anti-ice) under limited capacity.
* **Verification Matrix:** Outlined bench and environmental test procedures across normal/overload injection, single/dual source loss, DO-160G temperature/humidity cycling, and vibration profiles.

#### Task 2: Horizon Project — Navigation System Malfunction Assessment
Authored a structured engineering diagnostic plan to investigate a reported navigation malfunction during low-visibility and heavy-fog operations without risking flight safety:
* **Baseline & Controlled Simulation:** Established clear-weather reference trajectory baselines paired with progressive visibility reduction, environmental chamber testing (humidity, condensation, temperature), and recorded/HIL sensor replay.
* **Hypothesis Isolation:** Separated hardware/environmental contributors (antenna paths, moisture intrusion, power stability) from software/sensor-fusion issues (validity flags, timing, integrity alerts) using single-variable isolation criteria.
* **Safety Escalation & Traceability:** Defined test-matrix KPIs, raw data preservation rules, and mandatory safety-lead escalation protocols for misleading navigation or missing integrity alerts.

---

### 2. Robotics & Control Engineering Job Simulation
* **Date:** November 22, 2026
* **Simulated Environment:** Simulated surgical robotic arm (`RoboMed-X200`)
* **Tools & Techniques:** Python, Jupyter Notebook, timing measurements, iterative testing

#### Problem & Investigation
Investigated the root cause of delayed operational performance in a simulated robotic arm by benchmarking three core control commands (`move_arm`, `rotate_joint`, and `activate_tool`). Initial testing revealed that `rotate_joint` had the largest response time at `0.151 seconds`, caused by a programmed `0.1-second` processing delay.

#### Optimization & Results
Modified the `rotate_joint` function to remove the artificial `0.1-second` delay in the main control loop while leaving other safety-critical delays unchanged:

| Command | Expected Time | Initial Measured | Optimized Measured | Net Change |
| :--- | :--- | :--- | :--- | :--- |
| `move_arm` | `0.100 s` | `0.105 s` | `0.105 s` | `0.000 s` (`0%`) |
| `rotate_joint` | `0.050 s` | `0.151 s` | `0.051 s` | `-0.100 s` (`-66.23%`) |
| `activate_tool` | `0.080 s` | `0.081 s` | `0.081 s` | `0.000 s` (`0%`) |

* **Impact:** Reduced total multi-action cycle response time by approximately `100 milliseconds` (`~30%` improvement).
* **Next Steps:** Run full physics-based simulation scenarios to validate trajectory accuracy and verify performance against defined surgical safety limits.

---

## Author
**Brandon Partain**  
[GitHub Profile](https://github.com/BrandonPartain13)
