# OAI32 Static Gate Design (Complex & Non-Complex)

## Project Overview

This project, completed by **Group Number 7** at **Indraprastha Institute of Information Technology Delhi (IIIT-Delhi)**, focuses on the design and implementation of an **OAI32 (Or-And-Invert) static gate**. The gate is implemented in two variants: **Complex** and **Non-Complex** layouts. The work includes schematic design, sizing, layout generation, DRC/LVS verification, and delay/power analysis across multiple PVT corners.

## Group Members

- Hariom Tiwari (20222194)
- Harsh (2022195)
- Himeksh Malhotra (2022218)
- Mohit Mehra (2022301)

## Project Title

**OAI 32 Static**

## Design Variants

### 1. Complex OAI32 (Static)
- **Layout Height:** 2.65 μm (13 tracks)
- **Area:** 7.42 μm²
- **Status:** DRC & LVS Clean

### 2. Non-Complex OAI32 (Static)
- **Layout Height:** 2.6 μm (13 tracks)
- **Area:** 14.144 μm²
- **Status:** DRC & LVS Clean

> **Note:** The Complex version achieves nearly **50% area reduction** (7.42 μm² vs. 14.144 μm²) compared to the Non-Complex version.

## Key Metrics

| Variant       | Height     | Tracks | Area (μm²) |
| :------------ | :--------- | :----- | :--------- |
| Complex       | 2.65 μm    | 13     | 7.42       |
| Non-Complex   | 2.6 μm     | 13     | 14.144     |

## Simulation Results (Delay & Power)

### Pre-Layout Simulations

#### PVT: SS, 1.08V, 125°C

| Metric      | Complex (ps) | Non-Complex (ps) |
| :---------- | :----------: | :--------------: |
| Tpd (Propagation Delay) | 514.31 | 759.12 |
| Tcd (Contamination Delay) | 206.95 | 49.77 |

### Post-Layout Simulations

#### PVT: SS, 1.08V, 125°C

| Metric      | Complex (ps) | Non-Complex (ps) |
| :---------- | :----------: | :--------------: |
| Tpd         | 659.43       | 818.23           |
| Tcd         | 293.06       | 28.38            |

#### PVT: TT, 1.2V, 25°C

| Metric      | Complex (ps) | Non-Complex (ps) |
| :---------- | :----------: | :--------------: |
| Tpd         | 187.29       | 540.18           |
| Tcd         | 113.01       | 303.89           |

#### PVT: TT, 1.2V, 25°C (Repeat/Alternate)

| Metric      | Complex (ps) | Non-Complex (ps) |
| :---------- | :----------: | :--------------: |
| Tpd         | 249.30       | 628.98           |
| Tcd         | 98.54        | 278.67           |

#### PVT: FF, 1.28V, -40°C

| Metric      | Complex (ps) | Non-Complex (ps) |
| :---------- | :----------: | :--------------: |
| Tpd         | 124.52       | 300.95           |
| Tcd         | 120.47       | 204.67           |

#### PVT: TT, 1.28V, -40°C

| Metric      | Complex (ps) | Non-Complex (ps) |
| :---------- | :----------: | :--------------: |
| Tpd         | 112.98       | 288.29           |
| Tcd         | 97.89        | 196.12           |

## Performance Summary

- **Complex OAI32** consistently shows better (lower) propagation delay (Tpd) across all PVT corners compared to Non-Complex.
- **Non-Complex OAI32** shows significantly lower contamination delay (Tcd) in some corners (e.g., 28.38 ps vs. 293.06 ps post-layout at SS, 1.08V, 125°C), indicating faster unintended output changes.
- **Post-layout** delays are higher than pre-layout due to parasitic extraction (e.g., Complex Tpd increases from 514.31 ps to 659.43 ps at SS corner).

## Verification

### DRC (Design Rule Check)
- **Complex OAI32:** Passed
- **Non-Complex OAI32:** Passed

### LVS (Layout vs. Schematic)
- **Complex OAI32:** Passed
- **Non-Complex OAI32:** Passed

## Contributions

| Team Member | Responsibility |
| :---------- | :------------- |
| Hariom Tiwari | Non-Complex Schematic, Layout, and Simulations |
| Himeksh Malhotra | Non-Complex Schematic, Layout, and Simulations |
| Harsh | Complex Schematic, Layout, and Simulations |
| Mohit Mehra | Complex Schematic, Layout, and Simulations |

## Tools Used

- Cadence Virtuoso (Schematic & Layout)
- DRC/LVS verification tools
- Simulator for delay/power analysis across PVT corners

## Conclusion

The OAI32 static gate was successfully designed in both Complex and Non-Complex forms. The Complex variant offers a significantly smaller area (7.42 μm² vs. 14.144 μm²) and better propagation delay performance. Both designs passed DRC and LVS verification. The team gained practical experience in static CMOS logic design, layout optimization, and PVT corner simulation.

## Acknowledgments

Thank you to the course instructors and teaching assistants at IIIT-Delhi for their guidance and support throughout this project.
