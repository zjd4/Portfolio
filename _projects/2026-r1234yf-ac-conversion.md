---
layout: project
title: Automotive A/C Conversion from R-134a to R-1234yf
description: Vapor-compression refrigeration cycle redesign and thermodynamic evaluation
technologies:
- Thermodynamics
- Vapor-Compression Cycles
- Refrigerant Property Tables
- Engineering Analysis
featured: true   # change to false to show only the three newest projects on your home page
image: /assets/images/r1234yf-hero.png
imagealt: Horizontal bar chart showing percent changes across the six Part C refrigeration cycle performance metrics when converting from R-134a to R-1234yf
---

## Project Overview

This project evaluates the thermodynamic and component-level consequences of redesigning an automotive vapor-compression air-conditioning system to replace R-134a with low-GWP R-1234yf. Holding cooling capacity and both saturation temperatures constant isolates how refrigerant properties alter operating pressures, mass and volumetric flow rates, compressor work, efficiency, and hardware sizing.

| Design Parameter | Specified Value |
| :--- | :--- |
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C (0 K suction superheat) |
| Condenser saturation temperature | 50°C (0 K liquid subcooling) |
| Compressor isentropic efficiency | 75% |
| Expansion valve | Isenthalpic throttle (h₄ = h₃) |
| Cycle assumptions | Steady-state; negligible line pressure losses and KE/PE changes |

---

## Part A: Operating Pressures and Pressure Ratio

From the R-1234yf saturated-temperature table, the evaporator saturation pressure at 5°C is **3.731 bar abs** and the condenser saturation pressure at 50°C is **13.023 bar abs**, yielding a compressor pressure ratio of **3.49**—a **4.10% reduction** compared with the R-134a baseline (3.64).

![Handwritten calculations for R-1234yf evaporator pressure, condenser pressure, and compressor pressure ratio]({{ '/assets/images/r1234yf-part-a.png' | relative_url }})
*Figure 1: Part A — Operating pressure lookup and compressor pressure ratio comparison.*

---

## Part B: Thermodynamic States

All R-1234yf state properties were determined using the supplied ASHRAE saturated-temperature table and Chemours Opteon YF superheated-vapor tables. At the condenser pressure of 13.023 bar abs, the ideal isentropic discharge entropy (s₂ₛ = 1.59870 kJ/(kg·K)) falls below the saturated-vapor entropy (s_g = 1.60920 kJ/(kg·K)), placing State 2s inside the two-phase saturation dome (x₂ₛ = 0.972). Accounting for the 75% compressor isentropic efficiency pushes the actual discharge State 2 into the superheated-vapor region at 53.16°C, where T₂, s₂, and v₂ were found via double linear interpolation across pressure (13–14 bar at 55°C) and enthalpy along the 13.023 bar isobar.

| State | Phase / Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) | Quality x |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | Saturated vapor, compressor inlet | 3.731 | 5.00 | 366.52 | 1.59870 | 0.048235 | 1.000 |
| **2s** | Two-phase mixture, isentropic outlet | 13.023 | 50.00 | 388.59 | 1.59870 | 0.012842 | 0.972 |
| **2** | Superheated vapor, actual outlet | 13.023 | 53.16 | 395.94 | 1.62156 | 0.013552 | — |
| **3** | Saturated liquid, condenser outlet | 13.023 | 50.00 | 269.85 | 1.23120 | 0.001010 | 0.000 |
| **4** | Two-phase mixture, valve outlet | 3.731 | 5.00 | 269.85 | — | — | 0.396 |

![Handwritten calculations for R-1234yf thermodynamic states 1 through 4 and double linear interpolation for State 2]({{ '/assets/images/r1234yf-part-b.png' | relative_url }})
*Figure 2: Part B — State property evaluation, saturation-dome check for State 2s, and superheated interpolation for State 2.*

---

## Part C: System Performance Calculations

Using the state enthalpies and suction specific volume from Part B at the required 6.50 kW cooling load, the R-1234yf cycle delivers a refrigerating effect of **96.67 kJ/kg**, requiring **0.06724 kg/s** of refrigerant mass flow, **1.98 kW** of compressor power, a cooling COP of **3.29**, **8.48 kW** of condenser heat rejection, and **11.68 m³/h** (0.003243 m³/s) of compressor inlet volumetric flow.

![Handwritten calculations for refrigerating effect, mass flow rate, compressor power, COP, condenser duty, and volumetric flow rate]({{ '/assets/images/r1234yf-part-c.png' | relative_url }})
*Figure 3: Part C — Cycle energy balance and flow-rate calculations for R-1234yf.*

---

## Part D: Baseline Comparison and Engineering Evaluation

### R-134a vs. R-1234yf Performance Summary

| Quantity | R-134a Baseline | R-1234yf Redesign | Absolute Change | Percent Change |
| :--- | :---: | :---: | :---: | :---: |
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +0.105 bar | +2.89% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | -0.166 bar | -1.26% |
| Compressor pressure ratio | 3.64 | 3.49 | -0.15 | -4.10% |
| Expansion-valve outlet quality | 0.329 | 0.396 | +0.067 | +20.32% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -32.53 kJ/kg | -25.18% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +0.01693 kg/s | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | —* | —* |
| Compressor power (kW) | 1.79 | 1.98 | +0.19 kW | +10.52% |
| Cooling COP | 3.63 | 3.29 | -0.34 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +0.19 kW | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +1.49 m³/h | +14.58% |

*\*Absolute enthalpies cannot be compared directly.*

### Engineering Discussion

#### Refrigerant Selection: Performance vs. Environmental Impact
Refrigerant selection balances three competing factors: performance (providing adequate cooling capacity cost-effectively by maximizing Q̇_in for a given Ẇ_c), safety (avoiding human hazards such as toxicity and flammability), and environmental impact (minimizing harm to the stratospheric ozone layer and global climate). Early refrigerants such as sulfur dioxide posed toxicity and flammability hazards, motivating the development of synthetic chlorofluorocarbons (CFCs). Automotive systems transitioned to chlorine-free hydrofluorocarbons (HFCs) such as R-134a (CH₂FCF₃), which does not deplete stratospheric ozone but still has a high Global Warming Potential (approx. GWP = 1,430, compared with CO₂ defined as GWP = 1). Transitioning to the chlorine-free HFO R-1234yf (CF₃CF=CH₂, approx. GWP = 4) reduces the refrigerant's GWP by 99.7%—illustrating why it is selected despite the thermodynamic performance trade-off shown in this analysis.

#### Cycle Efficiency and Refrigerating Effect
On a pressure–enthalpy (p–h) diagram, the refrigeration coefficient of performance is β = (h₁ − h₄) / (h₂ − h₁), which favors a large enthalpy difference during evaporation (h₁ − h₄, tied to latent heat) relative to the compressor enthalpy rise (h₂ − h₁). Switching to R-1234yf decreases the refrigerating effect (h₁ − h₄) by 25.18% (from 129.20 to 96.67 kJ/kg). Although R-1234yf also requires 17.25% less specific work per kilogram (29.42 vs. 35.56 kJ/kg), the reduction in refrigerating effect outweighs the lower specific work, reducing β by 9.49% (from 3.63 to 3.29) and raising total compressor power by 10.52% (from 1.79 to 1.98 kW) for the same 6.50 kW (1.85 tons of refrigeration, at 3.52 kW/ton) cooling capacity.


#### Operating Pressures and Fluid Selection Trade-Offs
In a vapor-compression cycle, the cold and warm temperatures are set by the application, while the corresponding saturation pressures are set by the working fluid. Low evaporator pressures reduce vapor density and risk ambient leakage into the system if pressure falls below atmospheric, whereas excessively high condenser pressures increase the chances of  refrigerant leakage and require heavier lines. R-1234yf's condenser pressure drops by −1.26% (13.023 vs. 13.189 bar abs), lowering the compressor pressure ratio by 4.10% (3.49 vs. 3.64) without increasing high-pressure leakage or requiring heavier lines.

#### Why Component Redesign Is Still Required
Even when cooling capacity and both saturation temperatures remain unchanged, replacing R-134a with R-1234yf requires component changes rather than a simple refrigerant swap:

- **Compressor displacement and vapor compression:** Because the refrigerating effect drops by 25.18%, refrigerant mass flow must increase by **33.65%** (0.05031 to 0.06724 kg/s) to deliver 6.50 kW of cooling. R-1234yf's lower suction specific volume only partially offsets this jump, raising compressor inlet volumetric flow rate by **14.6%** (10.19 to 11.68 m³/h). Holding compressor speed and volumetric efficiency constant, required compressor displacement scales directly with inlet volume flow (V<sub>d,yf</sub> / V<sub>d,134a</sub> = 11.68 / 10.19 = 1.146), so displacement must increase by **14.6%** to maintain cooling capacity. In addition, the vapor-compression model assumes vapor compression, because ideal isentropic compression of R-1234yf enters the saturation dome (x₂ₛ = 0.972) and actual discharge exits only 3.16°C above saturation, practical systems use suction superheat to keep the refrigerant in the vapor phase during compression. 
- **Expansion valve redesign:** The expansion valve uses friction and turbulence to intentionally generate entropy (s₄ > s₃) at constant enthalpy (h₄ = h₃), reducing refrigerant pressure from P₃ to P₄ without a turbine. With R-1234yf, the valve must pass **33.65% more mass flow** across a **2.83% smaller pressure drop** (9.292 vs. 9.563 bar) while producing a higher exit two-phase quality (x₄ = 0.396 vs. 0.329). Because the flow rate, pressure drop, and exit vapor fraction all shift, an expansion valve sized for R-134a will generally need to be redesigned for R-1234yf.
- **Condenser heat rejection and real-cycle temperature gaps:** By the First Law energy balance on the cycle (Q̇_out = Q̇_in + Ẇ_c), the extra 0.19 kW of compressor work increases condenser heat rejection by **+2.27%** (8.29 to 8.48 kW). In an actual automobile, condenser temperature is not fixed—it depends on ambient temperature, condenser airflow, and heat-rejection rate, and real heat transfer requires the condensing refrigerant temperature to remain above the warm ambient temperature (T_cond > T_H). If the slightly higher heat-rejection load raises the condensing temperature relative to T_H, compressor work will increase further and reduce COP beyond the 9.49% drop calculated at fixed saturation temperatures.