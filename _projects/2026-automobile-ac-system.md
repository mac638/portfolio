---
layout: project
title: Automobile Air-Conditioning System
description: ENGRD 2210 Thermodynamics Design Project
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/refrigerator.png
imagealt: Simplified vapor-compression refrigeration cycle
---

**Problem Statement**

An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a.
The redesigned system must provide the same evaporator cooling capacity while operating at
the same evaporator temperature. First, a complete R-134a baseline is specified. You will
then use the supplied R-1234yf property tables to determine the operating conditions and
performance of the replacement system.
The purpose is to determine what changes when the refrigerant is changed, even though the
required cooling service remains the same

**Assumptions & Design Requirements**

• Steady-state operation.

• Negligible pressure losses in the evaporator, condenser, and connecting lines.

• Saturated vapor enters the compressor (zero suction superheat).

• Saturated liquid leaves the condenser (zero liquid subcooling).

• The expansion valve is isenthalpic: h4 = h3.

• Compressor isentropic efficiency is 75% for both refrigerants.

• Changes in kinetic and potential energy are negligible.

| Parameter | Specified value |
|---|---|
| Evaporator cooling capacity, ˙Qe | 6.50 kW |
| Evaporator saturation temperature, Te | 5 ◦C |
| Condenser saturation temperature, Tc | 50 ◦C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency, ηc | 0.75 |
| Expansion valve | Isenthalpic |
---

**R-1234yf State Properties**
| State | Description | P (bar abs) | T (◦C)| h (kJ/kg) |
|---|---|---|---|---|
|1 |Saturated vapor, compressor inlet |3.73| 5| 366.52|
|2s |Isentropic compressor outlet |13.02 |  | 388.55|
|2 |Actual compressor outlet |13.02 |  | 395.90|
|3 |Saturated liquid, condenser outlet| 13.02 |50 |269.85|
|4 |Expansion-valve outlet |3.73 |  |269.85|
Other relevant values: v1=0.0482 m^3/kg, s1=1.5987 kJ/kg*K, x4=0.396

**Comparison of Performance**
| Quantity | R-134a result | R-1234yf result|% Change|
|---|---|---|---|
| Evaporator pressure (bar absolute)| 3.626|3.73|2.87|
| Condenser pressure (bar absolute) |13.189|13.02|-1.28|
| Refrigeration effect (kJ/kg) |129.20|96.67|-25.18|
| Refrigerant mass flow rate (kg/s) |0.05031|0.06724|33.65|
| Compressor discharge enthalpy (kJ/kg) |286.22|395.90|38.32|
| Compressor power (kW) |1.79|1.98|10.34|
| Cooling COP |3.63|3.29|-9.34|
| Condenser heat rejection (kW) |8.29|8.47|2.23|
| Compressor inlet volume flow (m3/h) |10.19|11.67|14.50|
| Compressor pressure ratio |3.64|3.49|-4.10|