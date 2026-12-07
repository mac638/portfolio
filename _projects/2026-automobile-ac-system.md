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

**State 1 Table Values (saturated vapor at 5◦C)**

P1=3.73 bar=P4 (isobaric expansion)

h1=366.52 kJ/kg

v1=0.0482 m^3/kg

s1=1.5987 kJ/kg*K

**State 3 Table Values (saturated liquid at 50◦C)**

P3=13.02 bar=P2 (isobaric compression)

h3=269.85 kJ/kg

**Expansion-valve Outlet Quality**

h4=h3=269.85 kJ/kg (isenthalpic throttling condition)

hf=206.51 kJ/kg, hg=366.52 kJ/kg, from saturated mixture table at 5◦C/3.73 bar

x4=(h4-hf)/(hg-hf)=0.396

Since state 4 is a saturated mixture at 3.73 bar, the expansion-valve outlet temperature is 5◦C

**Compressor Outlet Enthalpy**

First assume isentropic compression where s2=s1 for same target pressure P2

sf=1.2312 kJ/kgK, sg=1.6092 kJ/kgK, from saturated mixture table at 50◦C/13.02 bar since s2 is between sf and sg

hf=269.7354 kJ/kg, hg=391.9461 kJ/kg, from saturated mixture table at 50◦C/13.02 bar

h2s=hf+(hg-hf)*(s2-sf)/(sg-sf)=388.55 kJ/kg

h2=h1+(h2s-h1)/ηc=395.90kJ/kg

**Compressor Outlet Temperature**

Since h2 is greater than hg at 50◦C/13.02 bar, state 2 is superheated vapor

h50=392.0 kJ/kg, h55=398.3 kJ/kg, from superheated vapor table at 13 bar (reasonably close to P2)

T2=50+(55-50)*(h2-h50)/(h55-h50)=53.1◦C

Since h2s is between hf and hg at 50◦C/13.02 bar, an isentropic compressor would discharge at 50◦C

**R-1234yf State Properties**
| State | Description | P (bar abs) | T (◦C)| h (kJ/kg) |
|---|---|---|---|---|
|1 |Saturated vapor, compressor inlet |3.73| 5.0| 366.52|
|2s |Isentropic compressor outlet |13.02 |  50.0| 388.55|
|2 |Actual compressor outlet |13.02 |  53.1| 395.90|
|3 |Saturated liquid, condenser outlet| 13.02 |50.0 |269.85|
|4 |Expansion-valve outlet |3.73 |  5.0|269.85|

**Other Calculations**

Refrigeration effect qe=h1-h4=96.67 kJ/kg

Mass flow rate m=Qe/qe=0.06724 kg/s

Compressor power W=m(h2-h1)=1.98 kW

Cooling coefficient of performance (COP)=Qe/W=3.29

Condenser heat rejection Qc=Qe+W=8.47 kW

Condenser inlet volumetric flow rate V1=mv1=11.67 m^3/hr

Compressor pressure ratio rp=P2/P1=3.49

---

**Comparison of Performance**
| Quantity | R-134a result | R-1234yf result|% Increase|
|---|---|---|---|
| Evaporator pressure (bar absolute)| 3.626|3.73|2.87|
| Condenser pressure (bar absolute) |13.189|13.02|-1.28|
| Refrigeration effect (kJ/kg) |129.20|96.67|-25.18|
| Refrigerant mass flow rate (kg/s) |0.05031|0.06724|33.65|
| Compressor discharge enthalpy (kJ/kg) |286.22|395.90|38.32|
| Compressor power (kW) |1.79|1.98|10.34|
| Cooling COP |3.63|3.29|-9.34|
| Condenser heat rejection (kW) |8.29|8.47|2.23|
| Compressor inlet volume flow (m^3/hr) |10.19|11.67|14.50|
| Compressor pressure ratio |3.64|3.49|-4.10|
---

**Discussion**

If the refrigerant was changed from R-134a to R-1234yf with the same cooling capacity and other given parameters, the most impactful changes would be a 9.34% decrease in cooling COP, a 33.65% increase in required mass flow rate, a 10.34% increase in required compressor power, and a 14.5% increase in compressor inlet volumetric flow rate. Due to the volumetric flow increase, the compressor dislplacement would also need to increase by 14.5% for the same volumetric efficiency and rotational speed. Furthermore, the different thermodynamic properties of refrigerant R-1234yf compared to R-134a at the specified temperatures lead to a 25.18% decrease in refrigeration effect. Because of these differences, it may be necessary to alter the compressor and/or expansion valve, even though the evaporator parameters are unchanged.