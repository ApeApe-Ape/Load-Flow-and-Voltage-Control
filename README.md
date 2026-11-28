# Transmission & Distribution Network Study — Load Flow and Voltage Control in DIgSILENT PowerFactory

![Software](https://img.shields.io/badge/DIgSILENT-PowerFactory%202024-0a5c8c)
![Domain](https://img.shields.io/badge/Domain-Power%20Systems-2e7d32)
![Analysis](https://img.shields.io/badge/Analysis-Load%20Flow%20%7C%20Voltage%20Control%20%7C%20DER%20Integration-6a1b9a)

Steady-state modelling and analysis of a multi-voltage power network (380 / 110 / 20 / 10 / 0.69 kV) in **DIgSILENT PowerFactory 2024**. The project covers the full study workflow: building the network from equipment datasheets, validating it, running Newton-Raphson load flow, diagnosing voltage and loading problems, testing voltage-control strategies, integrating wind generation into a medium-voltage grid, and coupling the HV and MV grids into a single interconnected model.

<p align="center">
  <img src="figures/01_base_case_load_flow.png" width="720" alt="110 kV network single-line diagram with load flow results">
  <br><em>110 kV network single-line diagram with base-case load flow results</em>
</p>

---

## Highlights

- **Built a 110 kV transmission model from scratch**: 1 external grid, 3 substations, 6 circuits, 3 transformers, 2 synchronous generators and 4 loads, with custom equipment types created from manufacturer datasheets.
- **Diagnosed an under-voltage problem**: base-case load flow showed SS3 at **0.948 p.u.**, below the 0.95 p.u. planning limit.
- **Compared three voltage-support strategies**: generator station control, P-dependent reactive capability limits, and on-load tap changing (OLTC). Quantified the trade-off between voltage support and generator loading for each.
- **Integrated distributed generation**: extended a 20 kV distribution grid with a new feeder, new loads and a 5 MVA wind park, then built a reusable **plant template** to deploy more wind parks.
- **Coupled HV and MV grids** into one model, identified post-coupling overloads (generators at **150 %**, unit transformers at **103 %**) and calculated the **14.2 MW** net power interchange between the grids.
- **Automated results reporting** with Flexible Data tables, ASCII violation reports, heatmaps and a GIS-based geographic diagram.

## Network Overview

```mermaid
flowchart TB
    EXT["External Grid 380 kV<br/>Sk'' = 7000–8000 MVA"] --> B380["380 kV Busbar"]
    B380 -->|"T-1 · 150 MVA · 380/110 kV · OLTC"| SS2["SS2 · 110 kV<br/>Double busbar"]
    SS2 -->|"L 1-1, L 1-2 · cable · 10 km"| SS1["SS1 · 110 kV<br/>Double busbar"]
    SS2 -->|"L 3-1, L 3-2 · double-circuit OHL · 50 km"| SS3["SS3 · 110 kV<br/>Single busbar"]
    SS1 -->|"L 2-1 · cable · 25 km"| SS3
    SS1 -->|"T PP1, T PP2 · 60 MVA · 110/10 kV"| GEN["Gen1, Gen2<br/>2 × 46.55 MVA, 10.5 kV"]
    SS1 --> LD1["L SS1 · 22 MW"]
    SS2 --> LD2["L SS2 · 35 MW"]
    SS3 --> LD3["L SS3.1, L SS3.2 · 96.4 MW"]
```

Full equipment parameters: [`docs/network-data.md`](docs/network-data.md)

## Study Scope

| # | Study | What was done | Key result |
|---|-------|---------------|------------|
| 1 | **Network modelling** | Built HV network, defined line, transformer, busbar and machine types from datasheets, used a library tower geometry for the double-circuit OHL, and ran data and topology verification | Clean model, no input or topology errors |
| 2 | **Base-case load flow** | Newton-Raphson load flow, result formatting, Flexible Data tables and ASCII reports | Converged in 3 iterations; SS3 at 0.948 p.u. (under-voltage) |
| 3 | **Voltage control** | Station controller, generator reactive limits, PQ capability curve, OLTC on T-1 | Each method improves voltage but shifts stress to generators or 10 kV busbars |
| 4 | **MV grid enhancement** | New 20 kV feeder, load insertion with switches, wind park (WTG + 2 × 6 MVA step-up), heatmap loading review, plant template | Wind park integrated and reusable as a template |
| 5 | **Grid interconnection** | Replaced external-grid equivalents with real HV/MV coupling, area interchange analysis, GIS geographic diagram | 14.2 MW net export from 110 kV to 20 kV grid |

## Key Findings

**Base case.** Total generation is 60 MW against 153.4 MW of load, so about 95 MW (50.8 Mvar) is imported through T-1. SS3 sits at the remote end of the network and drops to **0.948 p.u.** The most heavily loaded components are Gen1 and Gen2 (74.5 %), T-1 (70.4 %) and cable L 2-1 (64.7 %).

**Voltage-control trade-offs.**

| Strategy | Effect on voltage | Side effect |
|----------|------------------|-------------|
| Station control, SS1 setpoint 1.02 p.u. | Setpoint reached; all 110 kV busbars rise | Generator loading rises from 74.5 % to **107.5 %** (each machine produces about 40 Mvar) |
| + fixed Q limits (−12 / +30 Mvar) enforced | Generators clamp at Qmax, so the setpoint **cannot be held** (0.997 p.u.) | Bus voltages fall about 2.2–2.3 % relative to unconstrained control |
| + P-dependent capability curve | Usable Qmax rises to about 32.3 Mvar at 30 MW, but the setpoint is still not held (1.002 p.u.) | Operating point sits on the capability boundary, so there is no reactive margin left |
| + OLTC on T-1 (LV control, 1.03 p.u. ± 0.01) | Transformer settles at **tap 8**, holding the T-1 110 kV side inside the 1.02–1.04 p.u. band | 10 kV generator busbars reach **1.059 p.u.**, above the 1.05 p.u. limit |

**Takeaway:** generator reactive capability alone cannot support SS3. A robust solution would coordinate OLTC and generator voltage setpoints, or add local reactive compensation at SS3 (see [Future Work](#future-work)).

**Interconnected HV + MV grid.** Once the grids are coupled, Gen1 and Gen2 are each asked for 63.2 Mvar, almost twice their 32.3 Mvar capability limit. Their loading reaches 150.3 % (70 MVA each), the unit transformers reach 102.7 %, and the 10 kV generator terminals rise to 1.136 p.u. The 110 kV grid exports 24.0 MW to the 20 kV grid and imports 9.8 MW from it, a net interchange of **14.2 MW**.

<p align="center">
  <img src="figures/02_station_control.png" width="49%" alt="Station control load flow">
  <img src="figures/06_mv_grid_loading_heatmap.png" width="40%" alt="20 kV grid loading heatmap">
  <br><em>Left: 110 kV grid under station control (generators overloaded, shown in red). Right: 20 kV grid loading heatmap after the wind park was integrated.</em>
</p>

The full analysis with all figures and result tables is in [`docs/technical-report.md`](docs/technical-report.md).

## Skills Demonstrated

- **Power system modelling**: equipment parameterisation (positive and zero sequence), vector groups, tap changers, tower geometries and line couplings
- **Steady-state analysis**: Newton-Raphson load flow, voltage profile and loading assessment, loss analysis
- **Voltage and reactive power control**: station controllers, generator PQ capability curves, OLTC control bands
- **DER integration**: full-converter wind turbine modelling, step-up transformers and reusable plant templates
- **Multi-area studies**: grid coupling, area interchange and geographic (GIS) network representation
- **Engineering reporting**: Flexible Data tables, automated violation reports, results comparison (case A vs. case B) and heatmaps

## Repository Structure

```
.
├── README.md
├── docs/
│   ├── technical-report.md   # Full methodology, results and discussion
│   └── network-data.md       # Equipment datasheets and model parameters
└── figures/                  # Single-line diagrams, result plots and reports
```

## Future Work

- **Reactive compensation sizing** at SS3 (capacitor bank or STATCOM) to hold 0.95–1.05 p.u. without overloading the generators
- **Coordinated voltage control** between the OLTC and the generator AVR setpoints, to avoid 10 kV overvoltage
- **N-1 contingency analysis**: outage of L 2-1, one OHL circuit or one generator
- **Short-circuit studies** (IEC 60909) to verify busbar ratings (16 kA / 1 s, 30 kA peak)
- **Quasi-dynamic simulation** with time-series wind and load profiles

## Tools

- DIgSILENT PowerFactory 2024 (SP2)
- OpenStreetMap base layer for the geographic diagram
