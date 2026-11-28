# Technical Report — Load Flow and Voltage Control Study

**Software:** DIgSILENT PowerFactory 2024 (SP2)
**Study type:** Steady-state (balanced load flow, Newton-Raphson)
**Planning criteria:** busbar voltage within 1.00 ± 0.05 p.u.; branch loading flagged above 80 % and treated as overloaded above 100 %

---

## Contents

1. [Network Modelling](#1-network-modelling)
2. [Base-Case Load Flow](#2-base-case-load-flow)
3. [Voltage Control Strategies](#3-voltage-control-strategies)
4. [Medium-Voltage Grid Enhancement and Wind Integration](#4-medium-voltage-grid-enhancement-and-wind-integration)
5. [HV/MV Grid Interconnection](#5-hvmv-grid-interconnection)
6. [Conclusions](#6-conclusions)

---

## 1. Network Modelling

The study network is a 110 kV meshed transmission system supplied from a 380 kV external grid through a 150 MVA tap-changing transformer (T-1). It has three substations:

- **SS2**, a double busbar substation, is the infeed point from T-1 and supplies a 35 MW load.
- **SS1**, a double busbar substation, hosts two 46.55 MVA synchronous generators connected through 60 MVA 110/10 kV unit transformers, and supplies a 22 MW load.
- **SS3**, a single busbar substation, is the main load centre with 96.4 MW and is the electrically most remote node.

SS1 and SS2 are linked by two parallel 10 km XLPE cables. SS2 and SS3 are linked by a 50 km double-circuit overhead line. SS1 and SS3 are linked by a 25 km cable.

**Modelling approach**

- Substations are modelled with busbar systems (single and double busbar) so that bay-level switching detail is kept.
- Custom equipment types (cable, two transformer types, busbar and synchronous machine) were created from manufacturer datasheets, including zero-sequence data and the transformer's tap-dependent impedance.
- The double-circuit overhead line uses a library tower geometry and a line coupling element, which captures the mutual coupling between the two circuits instead of modelling them as independent lines.
- The model was validated with input-parameter and topology checks before any calculation was run.

All parameters are listed in [network-data.md](network-data.md).

## 2. Base-Case Load Flow

The Newton-Raphson load flow converged in **3 iterations** with no errors.

![Base-case load flow](../figures/01_base_case_load_flow.png)

### 2.1 Power Balance

| Grid | Generation | Load | Total losses | Line losses |
|------|-----------|------|--------------|-------------|
| 110 kV | 60.0 MW | 153.4 MW | 1.6 MW | 0.8 MW |

The deficit of about 95 MW is imported from the 380 kV system through T-1, which carries **95.0 MW / 50.8 Mvar** on its HV side.

### 2.2 Voltage Profile

| Busbar | Nominal | U (kV) | u (p.u.) |
|--------|---------|--------|----------|
| SS1/BB1 | 110 kV | 106.1 | 0.96 |
| SS2/BB1 | 110 kV | 106.2 | 0.97 |
| SS3/BB1 | 110 kV | 104.3 | **0.948** |

SS3 falls outside the ±0.05 p.u. band, which the *Voltage and Loading Violations* report confirms:

![Under-voltage report](../figures/01b_undervoltage_report.png)

### 2.3 Equipment Loading

The following elements are loaded above 60 %:

| Element | Loading |
|---------|---------|
| Gen1, Gen2 | 74.5 % |
| T-1 | 70.4 % |
| L 2-1 | 64.7 % (highest-loaded line) |

**Assessment.** The network is thermally adequate, but SS3 is voltage-weak. It sits at the end of long circuits, carries the largest load at a lagging power factor of 0.85, and the generators at SS1 regulate only their own terminal voltage. That makes the base case a good candidate for testing voltage-control measures.

## 3. Voltage Control Strategies

### 3.1 Station Control

A station controller was configured to regulate **SS1/BB1 to 1.02 p.u.** using Gen1 and Gen2, with reactive power shared in proportion to rated power.

- The setpoint is reached: SS1/BB1 = 1.02 p.u.
- Generator loading rises from **74.5 % to 107.5 %**, an increase of 33 percentage points, because each machine now produces about 40 Mvar.

![Station control](../figures/02_station_control.png)

A *Comparison of Results* run (case B minus case A, with and without station control) isolates the effect of the controller:

![Comparison with and without station control](../figures/03_station_control_comparison.png)

### 3.2 Generator Reactive Power Limits

Fixed reactive limits of **−12 / +30 Mvar** were applied. With the station control still active, the load flow reports that each generator's operating point (≈ 40 Mvar) exceeds Qmax:

![Qmax warning](../figures/04b_qmax_warning.png)

On the PQ diagram, the operating point (q ≈ 0.86 p.u., p ≈ 0.64 p.u.) lies clearly outside the fixed Qmax line at 0.64 p.u.:

![Operating point with fixed limits](../figures/05a_pq_operating_point_fixed_limits.png)

With **"Consider reactive power limits"** enabled in the load flow:

- The generators are clamped at Qmax, and their loading drops by about 15 %.
- Busbar voltages fall by about 2.2–2.3 % (SS1, SS2 and SS3).
- **The station-control setpoint can no longer be held.** SS1/BB1 settles at 0.997 p.u. instead of 1.02 p.u., because the controller has no reactive reserve left.

![Reactive power limits enforced](../figures/04_reactive_power_limits.png)

### 3.3 P-Dependent Capability Curve

Fixed Q limits are conservative. The real reactive capability of a machine depends on its active power output, so a capability curve (see [network-data.md](network-data.md#16-synchronous-generators--gen1-gen2-46-mva-gen)) was applied to both generators.

- At the 30 MW dispatch (p ≈ 0.64 p.u.), the available Qmax rises to about **0.69 p.u. (≈ 32.3 Mvar)**.
- The operating point moves onto the capability boundary, so the machines are fully used:

![Operating point on capability curve](../figures/05b_pq_operating_point_capability_curve.png)

- The voltage setpoint is still not reached (1.002 p.u. against 1.02 p.u.):

![Setpoint warning](../figures/05c_setpoint_warning.png)

### 3.4 On-Load Tap Changer (OLTC) on T-1

Automatic tap changing was enabled on T-1 with the station controller kept in service:

| Setting | Value |
|---------|-------|
| Mode | Discrete, voltage control |
| Controlled node | LV side (110 kV) |
| Setpoint / band | 1.03 p.u. (1.02–1.04 p.u.) |

**Results**

- The OLTC settles at **tap position 8**, moving from the neutral position 14 and raising the voltage on the 110 kV side.
- No branch is overloaded. However, the **10 kV generator busbars reach 1.059 p.u.** (10.6 kV), which is above the 1.05 p.u. limit:

![OLTC overvoltage](../figures/05d_oltc_overvoltage.png)

### 3.5 Comparison

| Strategy | Voltage target met? | New issue introduced |
|----------|---------------------|----------------------|
| Station control (unconstrained) | Yes | Generators overloaded (107.5 %) |
| Station control + fixed Q limits | No (0.997 p.u.) | None, but there is no reactive reserve |
| Station control + capability curve | No (1.002 p.u.) | Machines run at the capability boundary |
| Station control + OLTC | Yes, 110 kV inside the band | 10 kV overvoltage (1.059 p.u.) |

**Discussion.** The generators at SS1 do not have enough reactive capability to support the whole 110 kV network on their own. The OLTC moves the voltage problem rather than removing it: once the 110 kV level is raised, the generators' local busbars rise above the limit. A sustainable solution needs either coordinated setpoints (a lower generator voltage reference combined with OLTC control) or **local reactive compensation at SS3**, which corrects the voltage at the point where the deficit actually occurs.

## 4. Medium-Voltage Grid Enhancement and Wind Integration

A 20 kV distribution network was extended in three steps.

1. **New feeder.** A 10 km XLPE cable (`N2XS(F)2Y 1x500RM/35`) was added between SS1 (20 kV) and SS3 (20 kV). New loads were tapped along the line with switches inserted on both sides, and the circuit breaker on the right of load L S2 was opened to keep the network operated radially.
2. **Wind park.** A 20 kV collector busbar (S-Wind) was connected through a 2 km cable. It feeds two parallel 6 MVA 20/0.69 kV step-up transformers and a 5 MVA full-converter onshore wind turbine dispatched at 4.5 MW and unity power factor.
3. **Plant template.** The wind turbine, step-up transformers and LV busbar were saved as a reusable *Wind Park* template, which was then used to connect a second wind park to S-Wind in a single step.

The loading heatmap was used to screen equipment ratings after the extension. Green areas are lightly loaded. The highlighted zones around the wind park and the PV connection points show where branch loading is highest, so those branches should be checked first in any further expansion.

![MV grid heatmap](../figures/06_mv_grid_loading_heatmap.png)

## 5. HV/MV Grid Interconnection

The 20 kV grid originally represented its two 110 kV supply points (SS1 and SS3) with external-grid equivalents. These were replaced with real connections to the 110 kV model, using two different techniques:

- **Graphical reference.** The 110 kV busbar SS1/S1 is pasted into the MV diagram as a graphic only, so a single electrical object appears in both diagrams. The voltage at SS1/S1 is identical in both views.
- **Cross-diagram connection.** Transformer T-SS3 is connected directly to busbar SS3/S1 in the HV diagram.

Both grids are now active in the same study case and are solved together.

![Interconnected grid](../figures/07_interconnected_grid.png)

### 5.1 Violations After Coupling

![Voltage and loading violations](../figures/08_voltage_loading_violations.png)

| Issue | Detail |
|-------|--------|
| Generator overload | Gen1 and Gen2 at **150.3 %** (70 MVA each); reactive demand of 63.2 Mvar against a Qmax of 32.3 Mvar |
| Transformer overload | T PP1 and T PP2 at **102.7 %** |
| Overvoltage | 10 kV generator terminals at **1.136 p.u.** (11.4 kV) |
| High loading (>80 %) | Wind turbines WT and WT 2 at 90 %, PV AZ-1 at 90 %, PV SW-4 at 87.5 %, L 2-1 at 80.4 % |

Coupling the grids adds the MV reactive demand to the HV generators, which pushes them far beyond their capability. This confirms that the HV system needs additional reactive support.

### 5.2 Area Interchange

| Grid | Gen P | Load P | Loss P | Export P | Import P | Net interchange |
|------|-------|--------|--------|----------|----------|-----------------|
| 110 kV | 60.0 MW | 153.4 MW | 2.3 MW | 24.0 MW | 9.8 MW | **+14.2 MW** |
| 20 kV | 50.0 MW | 63.5 MW | 0.7 MW | 9.8 MW | 24.0 MW | −14.2 MW |

![Interchange diagram](../figures/08b_grid_interchange.png)

### 5.3 Geographic Representation

Substation coordinates were added to the 110 kV model and displayed on a geographic diagram with an OpenStreetMap base layer. In this view, line lengths can be measured directly and kept consistent with the schematic diagrams.

![Geographic diagram](../figures/09_geographic_diagram.png)

## 6. Conclusions

1. A complete multi-voltage network model was built from datasheets and validated, and it converges reliably with Newton-Raphson.
2. The base case is thermally sound but has an **under-voltage at SS3 (0.948 p.u.)**.
3. Generator-based voltage support is limited by reactive capability. Once realistic limits are applied, the 1.02 p.u. target cannot be met.
4. The OLTC restores the 110 kV voltage but creates a **10 kV overvoltage (1.059 p.u.)**, so OLTC and generator setpoints have to be coordinated.
5. Interconnecting the MV grid makes generator overloading much worse (150 %), so **dedicated reactive compensation** is needed.

### Recommended Next Steps

- Size a capacitor bank or STATCOM at SS3 and re-run the voltage-control cases.
- Run an N-1 contingency analysis on L 2-1, one OHL circuit and one generator.
- Run IEC 60909 short-circuit studies to verify the busbar ratings.
- Run a quasi-dynamic simulation with wind and load time series.
