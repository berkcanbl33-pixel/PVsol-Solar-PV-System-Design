# 6 kWp Residential Solar PV System — PV*SOL Simulation

**Location:** Antalya, Türkiye  
**Software:** PV*SOL premium 2027 (R4), trial edition  
**Project type:** Academic photovoltaic-system design and simulation  
**Status:** Simulation completed; engineering documentation in progress

## Overview

This project presents a simulated **6.0 kWp, grid-connected rooftop photovoltaic system** designed for a detached residential building in Antalya, Türkiye. The PV*SOL model covers rooftop module placement, shading objects, two-MPPT inverter configuration, DC cable routing, system losses, annual electricity yield, and energy exchange with the utility grid.

> **Scope:** All performance figures are **software simulation outputs**, not measured results from an installed system. Numerical values are taken from the PV*SOL project screens; manufacturer and database parameters should be cross-checked before using the design for a real installation.

## Building and PV Array

| Parameter | Model configuration |
|---|---|
| Site | Antalya, Türkiye |
| Building | Two-story detached house |
| Building footprint | Approximately 12 × 10 m |
| Roof inclination | 30° |
| PV module | Jinko Solar JKM500N-60HL4-V |
| Module nominal power | 500 Wp |
| Number of modules | 12 |
| **Total DC installed power** | **6.00 kWp** |
| Array mounting | South-facing roof area |
| Shading scene | Trees and chimney modeled in 3D |
| Battery storage | None |

Installed PV capacity:

**PV capacity calculation:** `12 x 500 Wp = 6,000 Wp = 6.00 kWp`

## Inverter Selection and String Configuration

| Parameter | Selected design |
|---|---|
| Inverter | Ginlong (Solis) S5-GR3P5K |
| Rated AC active power | 5.0 kW |
| Maximum AC apparent power (PV*SOL) | 5.5 kVA |
| Number of MPPT trackers | 2 |
| MPPT 1 | One string of 6 series-connected modules |
| MPPT 2 | One string of 6 series-connected modules |

The DC/AC sizing ratio is:

**DC/AC sizing calculation:** `6.00 kWp / 5.00 kW = 1.20 (120%)`

This ratio was accepted by PV*SOL's configuration checker. The checker also reported approximately **27.2 A under STC across the two input branches combined**, and displayed green configuration checks. These results describe the **software database assessment**, not certification of a physical installation.

### Electrical verification caveat

The PV*SOL inverter record displays a **30 kW maximum DC power** value that should not be assumed to be the manufacturer's recommended PV array limit for the specific **S5-GR3P5K** model. Similarly, documentation for other Solis models or generations (for example, the **G6** series or **S5-GR3P15K**) must not be treated as the datasheet for the selected **S5-GR3P5K**. Before hardware design, verify the *exact model's* rated input power, MPPT voltage window, operating/input current limits, short-circuit current limits, and the PV module's temperature-adjusted string voltage.

## DC Cable Design and Losses

The following cable quantities are reported by the PV*SOL **Cable List**:

| Cable category | Cross-section | Material | Listed length |
|---|---:|---|---:|
| Module cables | 4 mm² | Copper | 21 m |
| String cables — positive | 4 mm² | Copper | 6 m |
| String cables — negative | 4 mm² | Copper | 8 m |
| Main DC cable — positive | 4 mm² | Copper | 21 m |
| Main DC cable — negative | 4 mm² | Copper | 21 m |

- **Calculated DC cable loss in PV*SOL: 1.05%** (rounded to 1.1% in the 3D cable-plan summary).
- **Modeled AC cable loss: 0.00%** in this project configuration; this does not imply that real AC wiring has zero losses.
- The software's cable quantities should not be added blindly as independent end-to-end runs; the route topology and the way module cable lengths are counted matter.
- Practical cable suitability additionally depends on current-carrying capacity, installation method, voltage drop, temperature, protection, and applicable electrical codes.

## Annual Simulation Results

| Metric | PV*SOL output |
|---|---:|
| **Annual AC PV energy generated** | **10,097 kWh/year** |
| **Specific annual yield** | **1,682.18 kWh/kWp/year** |
| **Performance ratio (PR)** | **87.3%** |
| Building electricity consumption | 5,475 kWh/year |
| PV energy exported to the grid | 8,025 kWh/year |
| Electricity imported from the grid | 3,407 kWh/year |
| Approximate PV energy used on-site | 2,072 kWh/year |

### Energy balance interpretation

The PV production balance is approximately:

**Annual generation balance:** `10,097 kWh = 8,025 kWh exported + 2,072 kWh used on-site`

The software's energy-flow diagram additionally shows approximately **4 kWh/year of inverter standby consumption**, explaining small differences between the building's load-flow figures and the reported total grid import. Values shown in graphics are rounded.

The system's *annual PV generation* exceeds the home's annual energy demand, but this **does not mean the home is continuously self-sufficient**. Generation and consumption occur at different times, and the model therefore still imports energy from the grid.

Estimated annual self-sufficiency based on rounded figures:

**Estimated self-sufficiency:** `(5,475 - 3,403) / 5,475 x 100 = approximately 37.8%`

## Simulation and Modeling Activities

1. Created the residential building and 3D rooftop layout in PV*SOL.
2. Placed 12 PV modules on the roof and modeled nearby shading objects.
3. Configured the 5 kW three-phase inverter and two six-module strings.
4. Planned copper DC wiring and reviewed modeled electrical losses.
5. Checked inverter configuration within PV*SOL.
6. Simulated annual energy generation, building consumption, and grid exchange.
7. Interpreted energy flow, specific yield, and system performance ratio.

## Screenshots and Project Files
## Simulation Screenshots and Technical Design

The following screenshots were captured from the original PV*SOL simulation project.

### 1. 3D Rooftop PV System Design
![3D rooftop solar PV layout](01_3D_Rooftop_Layout.png)

3D modeling of the residential building, 12 photovoltaic modules, roof geometry, and nearby shading objects.

### 2. Electrical System Schematic
![Electrical system schematic](02_Electrical_System_Schematic.png)

Grid-connected system configuration with two six-module strings and a three-phase inverter.

### 3. Inverter and MPPT Configuration
![Inverter and MPPT configuration](03_Inverter_MPPT_String_Configuration.png)

Solis S5-GR3P5K inverter configuration with two independent MPPT inputs.

### 4. DC Cable Routing
![DC cable layout](04_DC_Cable_Layout.png)

DC cable routing across the rooftop photovoltaic array.

### 5. DC Cable Sizing and Losses
![DC cable list](05_DC_Cable_List.png)

Copper conductors with a 4 mm² cross-section and a calculated DC cable loss of 1.05%.

### 6. Annual Energy Simulation
![Annual PV simulation results](06_Annual_Simulation_Results.png)

Simulated annual electricity generation of approximately 10,097 kWh and a performance ratio of 87.3%.

### 7. Energy Flow Analysis
![Annual energy flow diagram](07_Energy_Flow_Diagram.png)

Annual electricity generation, on-site consumption, grid import, and grid export.

### 8. Inverter Configuration Check
![PV inverter configuration check](08_Inverter_Configuration_Check.png)

PV*SOL configuration check showing a 6 kWp PV array, a 5 kW inverter, and a DC/AC sizing ratio of 1.20.

**Technical note:** PV*SOL software validation is not equivalent to independent equipment certification or approval for physical installation.

The original PV*SOL project file and technical report may be added after final review.


## Limitations and Next Steps

- This is an **academic simulation**, not an installed or independently tested PV system.
- Confirm specifications using manufacturer datasheets corresponding to the **exact selected component models**.
- Check string voltages at site temperature extremes and verify inverter input-current limits.
- Review conductor sizing, protective devices, and AC-side losses before any practical installation.
- Add screenshots and, where appropriate, a redacted simulation report to the repository.

## Author

**Berkcan Demircan**  
Electrical and Electronics Engineering Student  
Karabük University

*Academic project — 2026.*
