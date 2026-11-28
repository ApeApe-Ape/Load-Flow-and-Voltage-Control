# Network Data

Equipment parameters used to build the model. All custom types are stored in the project library. Any parameter not listed here keeps the PowerFactory default.

## 1. 110 kV Transmission Network

### 1.1 External Grid

| Name | Bus type | Voltage setpoint | Angle | Sk''max | Sk''min |
|------|----------|------------------|-------|---------|---------|
| Ext-380kV | Slack (SL) | 1.02 p.u. | 0° | 8000 MVA | 7000 MVA |

### 1.2 Cable Type — `N2XS(FL)2Y 1x300RM` (110 kV XLPE)

| Parameter | Value |
|-----------|-------|
| Rated voltage / current | 110 kV / 0.594 kA |
| R′ (20 °C) / R′ (90 °C) | 0.061 / 0.078 Ω/km |
| R0′ | 0.245 Ω/km |
| X′ / X0′ | 0.144 / 0.578 Ω/km |
| C′ | 0.15 µF/km |
| Earth-fault current | 9.002 A/km |
| Max. operating / end temperature | 90 °C / 240 °C |
| Rated short-time current (1 s) | 42.9 kA |

### 1.3 Lines

| Line | From – To | Model | Length |
|------|-----------|-------|--------|
| L 2-1 | SS1 – SS3 | Cable `N2XS(FL)2Y 1x300RM` | 25 km |
| L 1-1, L 1-2 | SS2 – SS1 | Cable `N2XS(FL)2Y 1x300RM` | 10 km |
| L 3-1, L 3-2 | SS2 – SS3 | Double-circuit OHL, library tower `110 kV x2 - Donaumast - 2x Al/St 435/55` (line coupling) | 50 km |

### 1.4 Transformers

| Parameter | T-1 (`T-380/110-150MVA`) | T PP1, T PP2 (`T-110/10-60MVA`) |
|-----------|--------------------------|---------------------------------|
| Rated power | 150 MVA | 60 MVA |
| Rated voltage | 380 / 110 kV | 110 / 10 kV |
| Vector group | YNyn0 | Dyn5 |
| uk / uk0 | 16.94 % / 14 % | 12.5 % / 10.5 % |
| Copper losses | 1030 kW | 144 kW |
| No-load current / losses | 0.15 % / 150 kW | 0.08 % / 31.51 kW |
| Tap changer | HV side, 0.62 %/tap, taps 1–27, neutral 14 | — |
| Tap-dependent uk (min / max tap) | 18.73 % / 15.91 % | — |
| Tap-dependent Pcu (min / max tap) | 1020 kW / 1107 kW | — |
| Initial tap position | 14 | 0 |

### 1.5 Busbar Type — `SS 110 kV`

| Rated voltage | Rated current | Short-time thermal current | Peak short-circuit current |
|---------------|---------------|----------------------------|----------------------------|
| 110 kV | 1.02 kA | 16 kA (1 s) | 30 kA |

### 1.6 Synchronous Generators — Gen1, Gen2 (`46 MVA Gen`)

| Parameter | Value |
|-----------|-------|
| Rated apparent power / voltage | 46.55 MVA / 10.5 kV |
| Rated power factor | 0.8 |
| Connection / rotor type | YN / salient pole |
| xd″ / xd″sat / xd′ | 0.175 / 0.15 / 0.27 p.u. |
| x2 / rstr | 0.29 / 0.0132 p.u. |
| Dispatch | 30 MW, local controller Const. V at 1.0 p.u. |

**Reactive capability curve** (P-dependent, per unit of rated power):

| P (p.u.) | Qmin (p.u.) | Qmax (p.u.) |
|----------|-------------|-------------|
| 0.00 | −0.50 | 0.86 |
| 0.30 | −0.40 | 0.83 |
| 0.60 | −0.29 | 0.72 |
| 0.80 | −0.22 | 0.60 |
| 0.90 | −0.18 | 0.40 |
| 0.95 | −0.16 | 0.30 |
| 1.00 | −0.10 | −0.04 |

### 1.7 Loads

| Load | Substation | P | Power factor |
|------|------------|---|--------------|
| L SS 1 | SS1 | 22.0 MW | 0.86 ind. |
| L SS 2 | SS2 | 35.0 MW | 0.86 ind. |
| L SS 3.1 | SS3 | 46.4 MW | 0.85 ind. |
| L SS 3.2 | SS3 | 50.0 MW | 0.85 ind. |

### 1.8 Controllers

| Controller | Configuration |
|------------|---------------|
| Station control (Gen1 + Gen2) | Controls SS1/BB1 at 1.02 p.u.; reactive power shared in proportion to rated power |
| OLTC on T-1 | Discrete steps, controls the LV node, V-control setpoint 1.03 p.u., band 1.02–1.04 p.u. |

## 2. 20 kV Distribution Network Extension

| Element | Parameters |
|---------|------------|
| New feeder SS1 (20 kV) – SS3 (20 kV) | `N2XS(F)2Y 1x500RM/35 12/20kV`, 10 km; loads tapped along the line with switches inserted on both sides |
| S-Wind | Single busbar, type `T-SS-20`, 20 kV |
| L Wind | `N2XS(F)2Y 1x500RM/35 12/20kV`, 2.0 km |
| T Wind | 2 × `T-20/0.69kV-6MVA` in parallel, modelled as unit transformer |
| Wind LV | Short busbar, 0.69 kV |
| WT | Onshore wind, full-size converter, 5 MVA, rated pf 0.9, Const. Q, dispatch 4.5 MW at pf 1.0, Ik″(3PF) = 0.144 kA |

## 3. Geographic Coordinates

| Substation | Latitude | Longitude |
|------------|----------|-----------|
| SS1 | −31.80° | 115.80° |
| SS2 | −32.00° | 116.00° |
| SS3 | −32.50° | 115.75° |
