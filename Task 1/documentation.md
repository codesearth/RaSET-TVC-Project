# (not) A Pipe Bomb Enhanced

## 1. Dimensions

### Propellant Grain (Moon Burner)
| Parameter | Dimension |
| :--- | :--- |
| **Grain Type** | Moon Burner (1 Grain) |
| **Outer Diameter** | 70.0 mm |
| **Grain Length** | 172.0 mm |
| **Core Diameter** | 16.0 mm |
| **Core Offset** | 22.0 mm |
| **Minimum Wall Thickness (Thin Side)** | 5.0 mm |
| **Maximum Radial Web** | 49.0 mm |
| **Inhibited Ends** | Both |

### Nozzle
| Parameter | Dimension |
| :--- | :--- |
| **Throat Diameter** | 7.7 mm |
| **Exit Diameter** | 18.5 mm |
| **Expansion Ratio (Ae / At)** | 5.77 |
| **Throat Length** | 2.2 mm |
| **Convergence Half-Angle** | 45.0° |
| **Divergence Half-Angle** | 15.0° |
| **Nozzle Efficiency** | 0.83 |
| **Erosion / Slag Coefficient** | 0.0 / 0.0 |

---

## 2. Simulated Performance

| Metric | Value | Metric | Value |
| :--- | :--- | :--- | :--- |
| **Motor Designation** | **J183 (80%)** | **Propellant** | Nakka - KNSB (65/35) |
| **Total Impulse** | 1,152.94 N·s | **Propellant Mass** | 1.09 kg |
| **Burn Time** | 6.31 s | **Volume Loading** | 94.51% |
| **Delivered Isp** | 107.38 s | **Port-to-Throat Ratio** | 4.53 |
| **Average Pressure** | 471.16 psi | **Peak Mass Flux** | 559.94 kg/(m²·s) |
| **Peak Pressure** | 553.90 psi | **Delivered / Ideal Cf** | 1.21 / 1.51 |
| **Initial / Peak Kn** | 194.72 / 321.18 | **Simulation Timestep** | 0.005 s |
| **openMotor Warnings** | 0 | **Ambient Pressure** | 101,325 Pa |

Thrust starts at ~122 N, crosses 150 N within ~0.2 s, peaks near ~218 N mid-burn, and stays **above 150 N for ~5.3 seconds (~84% of the burn)** before a clean burnout at 6.31 s—remaining well below the Class K (1,280 N·s) ceiling.

---

## 3. Propellant Selection & Feasibility

KNSB uses sorbitol instead of KNDX's dextrose in the same 65/35 potassium nitrate mix, changing how the propellant burns. At normal operating pressures, KNSB burns about 12–13% slower than KNDX, producing a longer burn time with lower peak pressure and thrust for the same grain shape. It also burns around 110 K cooler—reducing heat wear on the nozzle and casing—while keeping almost the same specific impulse due to its lighter exhaust gases. Alongside baseline KNSB, other tuning options explored include burn rate suppressants (such as calcium carbonate or oxamide) to slow regression and tame peak pressure at a slight cost to specific impulse, and KNSB-Al (aluminized KNSB) to boost propellant density and theoretical specific impulse, though it produces a hotter, more erosive exhaust and requires empirical characterization to determine its burn-rate parameters. RNX-57 (an epoxy-based potassium nitrate formulation) is also a strong option for significantly slower burn rates (~5–8 mm/s) suited to long-duration thrust profiles, though as noted by Nakka, it requires static testing to reliably establish its burn properties.

**Local Procurement Feasibility (Kanpur):** Baseline KNSB was chosen because it has a validated Nakka burn-rate curve and both ingredients are locally available in Kanpur—98%+ dry crystalline D-Sorbitol powder (distinct from 70% liquid sorbitol) via local chemical wholesalers and 99%+ lab/agricultural-grade KNO₃ via institutional chemical or fertilizer suppliers.

---

## 4. Design & Safety Notes

- **Grain Geometry:** Offsetting the 16.0 mm core by 22.0 mm yields a 49.0 mm web for a 6.31 s burn while keeping a castable 5.0 mm thin wall. Inhibiting both ends keeps regression strictly radial.
- **Nozzle Sizing:** The 7.7 mm throat locks chamber pressure inside KNSB's stable burn-rate plateau (471–554 psi) with zero erosive-burning risk (port-to-throat ratio 4.53, peak mass flux 559.94 kg/(m²·s)). The 18.5 mm exit (5.77 expansion ratio) avoids sea-level flow separation.
- **Thermal & Balance Mitigation:** Because the 5.0 mm thin wall burns through around ~0.6 s, a 2.5–3.0 mm phenolic thermal liner is required to protect the casing for the remaining ~5.7 s. The slight mid-burn radial CG shift (~1.5–3.0 mm on a full rocket) is easily trimmed by active flight control (<0.5° TVC or fin deflection).
