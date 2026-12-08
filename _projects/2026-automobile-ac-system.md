---
layout: project
title: Automobile Air-Conditioning System
description: ENGRD 2210 Thermodynamics Design Project
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/refrigerator.png
imagealt: Simplified vapor-compression refrigeration cycle
---
**Problem Statement**
---
An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a.
The redesigned system must provide the same evaporator cooling capacity while operating at
the same evaporator temperature. First, a complete R-134a baseline is specified. You will
then use the supplied R-1234yf property tables to determine the operating conditions and
performance of the replacement system.
The purpose is to determine what changes when the refrigerant is changed, even though the
required cooling service remains the same

**Assumptions & Design Requirements**
---
• Steady-state operation.

• Negligible pressure losses in the evaporator, condenser, and connecting lines.

• Saturated vapor enters the compressor (zero suction superheat).

• Saturated liquid leaves the condenser (zero liquid subcooling).

• The expansion valve is isenthalpic: h<sub>4</sub> = h<sub>3</sub>.

• Compressor isentropic efficiency is 75% for both refrigerants.

• Changes in kinetic and potential energy are negligible.

| Parameter | Specified value |
|---|---|
| Evaporator cooling capacity, Q<sub>e</sub> | 6.50 kW |
| Evaporator saturation temperature, T<sub>e</sub> | 5<sup>◦</sup>C |
| Condenser saturation temperature, T<sub>c</sub> | 50<sup>◦</sup>C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency, η<sub>c</sub> | 0.75 |
| Expansion valve | Isenthalpic |

---
**State 1 Table Values (saturated vapor at 5<sup>◦</sup>C)**

P<sub>1</sub>=3.73 bar=P<sub>4</sub> (isobaric expansion)

h<sub>1</sub>=366.52 kJ/kg

v<sub>1</sub>=0.0482 m<sup>3</sup>/kg

s<sub>1</sub>=1.5987 kJ/kgK

**State 3 Table Values (saturated liquid at 50<sup>◦</sup>C)**

P<sub>3</sub>=13.02 bar=P<sub>2</sub> (isobaric compression)

h<sub>3</sub>=269.85 kJ/kg

**Expansion-valve Outlet Quality**

h<sub>4</sub>=h<sub>3</sub>=269.85 kJ/kg (isenthalpic throttling condition)

h<sub>f</sub>=206.51 kJ/kg, h<sub>g</sub>=366.52 kJ/kg, from saturated mixture table at 5<sup>◦</sup>C/3.73 bar

x<sub>4</sub>=(h<sub>4</sub>-h<sub>f</sub>)/(h<sub>g</sub>-h<sub>f</sub>)=0.396

Since state 4 is a saturated mixture at 3.73 bar, the expansion-valve outlet temperature is 5<sup>◦</sup>C

**Compressor Outlet Enthalpy**

First assume isentropic compression where s<sub>2</sub>=s<sub>1</sub> for same target pressure P<sub>2</sub>

s<sub>f</sub>=1.2312 kJ/kgK, s<sub>g</sub>=1.6092 kJ/kgK, from saturated mixture table at 50<sup>◦</sup>C/13.02 bar since s<sub>2</sub> is between s<sub>f</sub> and s<sub>g</sub>

h<sub>f</sub>=269.7354 kJ/kg, h<sub>g</sub>=391.9461 kJ/kg, from saturated mixture table at 50<sup>◦</sup>C/13.02 bar

h<sub>2s</sub>=h<sub>f</sub>+(h<sub>g</sub>-h<sub>f</sub>)×(s<sub>2</sub>-s<sub>f</sub>)/(s<sub>g</sub>-s<sub>f</sub>)=388.55 kJ/kg

h<sub>2</sub>=h<sub>1</sub>+(h<sub>2s</sub>-h<sub>1</sub>)/η<sub>c</sub>=395.90kJ/kg

**Compressor Outlet Temperature**

Since h<sub>2</sub> is greater than h<sub>g</sub> at 50<sup>◦</sup>C/13.02 bar, state 2 is superheated vapor

h<sub>50<sup>◦</sup>C</sub>=392.0 kJ/kg, h<sub>55<sup>◦</sup>C</sub>=398.3 kJ/kg, from superheated vapor table at 13 bar (reasonably close to P<sub>2</sub>)

T<sub>2</sub>=50+(55-50)×(h<sub>2</sub>-h<sub>50<sup>◦</sup>C</sub>)/(h<sub>55<sup>◦</sup>C</sub>-h<sub>50<sup>◦</sup>C</sub>)=53.1<sup>◦</sup>C

Since h<sub>2s</sub> is between h<sub>f</sub> and h<sub>g</sub> at 50<sup>◦</sup>C/13.02 bar, an isentropic compressor would discharge at 50<sup>◦</sup>C

---
**R-1234yf State Properties**

| State | Description | P (bar abs) | T (<sup>◦</sup>C)| h (kJ/kg) |
|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5.0 | 366.52 |
| 2s | Isentropic compressor outlet | 13.02 |  50.0 | 388.55 |
| 2 | Actual compressor outlet | 13.02 | 53.1 | 395.90 |
| 3 | Saturated liquid, condenser outlet| 13.02 | 50.0 | 269.85 |
| 4 | Expansion-valve outlet | 3.73 | 5.0 | 269.85 |

**Other Calculations**

Refrigeration effect q<sub>e</sub>=h<sub>1</sub>-h<sub>4</sub>=96.67 kJ/kg

Mass flow rate m=Q<sub>e</sub>/q<sub>e</sub>=0.06724 kg/s

Compressor power W=m(h<sub>2</sub>-h<sub>1</sub>)=1.98 kW

Cooling coefficient of performance (COP)=Q<sub>e</sub>/W=3.29

Condenser heat rejection Q<sub>c</sub>=Q<sub>e</sub>+W=8.47 kW

Condenser inlet volumetric flow rate V<sub>1</sub>=mv<sub>1</sub>=11.67 m<sup>3</sup>/hr

Compressor pressure ratio r<sub>p</sub>=P<sub>2</sub>/P<sub>1</sub>=3.49

**Comparison of Performance**
---

| Quantity | R-134a result | R-1234yf result|% Increase|
|---|---|---|---|
| Evaporator pressure (bar absolute)| 3.626|3.73|2.87|
| Condenser pressure (bar absolute) |13.189|13.02|-1.28|
| Refrigeration effect (kJ/kg) |129.20|96.67|-25.18|
| Refrigerant mass flow rate (kg/s) |0.05031|0.06724|33.65|
| Compressor discharge enthalpy (kJ/kg) |286.22|395.90|38.32|
| Compressor power (kW) | 1.79 | 1.98 |10.34|
| Cooling COP |3.63|3.29|-9.34|
| Condenser heat rejection (kW) |8.29|8.47|2.23|
| Compressor inlet volume flow (m<sup>3</sup>/hr) |10.19|11.67|14.50|
| Compressor pressure ratio |3.64|3.49|-4.10|

**Discussion**
---
If the refrigerant was changed from R-134a to R-1234yf with the same cooling capacity and other given parameters, the most impactful changes would be a 9.34% decrease in cooling COP, a 33.65% increase in required mass flow rate, a 10.34% increase in required compressor power, and a 14.5% increase in compressor inlet volumetric flow rate. Due to the volumetric flow increase, the compressor dislplacement would also need to increase by 14.5% for the same volumetric efficiency and rotational speed. Furthermore, the different thermodynamic properties of refrigerant R-1234yf compared to R-134a at the specified temperatures lead to a 25.18% decrease in refrigeration effect. Because of these differences, it may be necessary to alter the compressor and/or expansion valve, even though the evaporator parameters are unchanged.