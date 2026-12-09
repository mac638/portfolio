---
layout: project
title: Bridge Analysis
description: ENGRD 2020 Statics and Mechanics of Solids Design Project
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/Warren.png
imagealt: Warren truss design
---

**Problem Statement**
---
The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.
You have been hired to develop a suitable truss design.
You are responsible for:
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements.

**Design Requirements**
---

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |


• The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.

• The loading must be transferred symmetrically to the two longitudinal trusses.

• Include the self-weight of the truss members in your final design verification.

In addition your design must be:

• Rigid.

• Constructed from straight members connected by idealized pin joints.

• Symmetrical about the centerline of the bridge.

---
**Methodology**

1. Choose 2-3 simple bridge truss designs
2. Model distributed load as a point load to solve for reaction forces
3. Distribute loading across all bottom pins to solve for internal member forces
4. Select optimal truss design, considering maximum internal loads and length of members
5. Choose 2-3 potential construction materials for truss members
6. Analyze axial loading of members to find required cross-section area for each material
7. Analyze vertical deflection for another constraint on cross-section area
8. Analyze buckling of compression members to design cross-sections, considering area and bending moment of intertia 
9. Select best material(s) considering axial loading, vertical deflection, buckling, and mass of truss

**Pratt Truss vs. Howe Truss**
---
The Pratt and Howe truss configurations are similar in that they make use of both vertical and diagonal members. The primary difference is that the diagonal members of a Pratt truss act in tension, while the diagonal members of a Howe truss are oriented oppositely to act in compression. The proposed trusses are both composed of 2 m long vertical and horizontal members along with 2.83 m diagonal members, for a total member length of 44.14 m. For this analysis, the total load of 30kN is represented by distributed loads of 15 kN on each of the two trusses on the sides of the bridge, where a downward force of 1.25 kN is applied at both end pins and a force of 2.5 kN at the other pins on the bottom chord, simulating a uniformly distributed load concentrated away from the supports. From the FBDs, the reactions at both supports for both trusses are 7.5 kN upwards due to the symmetry of the truss and loading conditions. Positive internal loads are tensile, and negative internal loads are compressive.

|Member|Length (m)|Pratt truss internal load (kN)|Howe truss internal load (kN)|
|---|---|---|---|
| BD/HJ | 2.00 | -10.00 | -6.25 |
| DF/FH | 2.00 | -11.25 | -10.00 |
| AC/KL | 2.00 | +6.25 | +6.25 |
| CE/IK | 2.00 | +6.25 | +10.00 |
| EG/GI | 2.00 | +10.00 | +11.25 |
| AB/JL | 2.83 | -8.84 | -8.84 |
| BE/IJ | 2.83 | +5.30 |-|
| DG/GH | 2.83 | +1.77 |-|
| CD/HK | 2.83 |-| -5.30 |
| EF/FI | 2.83 |-| -1.77 |
| BC/JK | 2.00 | +2.50 | +6.25 |
| DE/HI | 2.00 | -1.25 | +3.75 |
| FG | 2.00 | 0.00 | 0.00 |

Based on the data, the diagonal members indeed act in tension on the Pratt truss and in compression on the Howe truss. Both trusses have the same magnitude of maximum internal load of 11.25 kN, and while both designs also have member FG taking on no loading, this is due the particular loading conditions of the truss bridge, and the member is still necessary for the structural integrity of the truss. Although buckling exists only for compressive loads, the critical load for bending is inversely proportional to the square of length, so buckling will first occur in members AB/JL despite not having the highest internal load. Therefore, those members would be considered for buckling while the members with the greatest internal load (DF/FH for Pratt, EG/GI for Howe) would be considered for yield stress. 

**Warren Truss**
---

The Warren Truss differs from the Pratt and Howe trusses because it does not utilize any vertical members, instead being composed of equilateral or isosceles triangles. The proposed truss utilizes equilateral triangles composed 3 m long members and stands at a height of 2.6 m, with a total meber length of 45 m. The load is once again distributed across the bottom pins, this time with 1.875 kN on the ends and 3.75 kN in the center, accounting for the increased length of members. The reaction forces remain at 7.5 kN on each end due to symmetry.

|Member|Internal load (kN)|
|---|---|
| AB/HI | -6.50 |
| AC/GI | +3.25 |
| BC/GH | +6.50 |
| BD/FH | -6.50 |
| CD/FG | -2.17 |
| CE/EG | +7.58 |
| DE/EF | +2.17 |
| DF | -8.66 |

From the data, member DF has both the greatest compressive load as well as the greatest overall load, so it would be considered in all analyses. Compared to the Pratt and Howe trusses, the maximum internal load decreased by about 23% for only a 2% increase in total member length. Therefore, the Warren truss will be utilized for the remainder of the analysis.

---
**Calculation of Internal Loads**

![Truss calculations](/assets/images/Scratch%20Work.jpeg)

---

|Material option|Elastic Modulus (GPa)|Yield stress (mPa)|Density (kg/m<sup>3</sup>)|
|---|---|---|---|
|Structural Steel (ASTM-A-36)|200|250|7680|
|Aluminum (Alloy-2024-T4)|73|325|2800|
|Red Oak|12| 47*|700|

*Values for yield stress of wood parallel to the grain were only well-documented for compression, so Red Oak will only be considered for compressive loads in the final design, as wood is generally stronger in compression than tension.

**Yield Stress Analysis**
---

P=8.66 kN, σ<sub>s</sub>=250 mPa, σ<sub>a</sub>=73 mPa, σ<sub>c</sub>=47 mPa, η=2

A<sub>min</sub> (steel)=ηP/σ<sub>s</sub>=69.28 mm<sup>2</sup>

A<sub>min</sub> (aluminum)=ηP/σ<sub>a</sub>=53.29 mm<sup>2</sup>

A<sub>min</sub> (oak)=ηP/σ<sub>c</sub>=368.52 mm<sup>2</sup>

All three materials are strong enough to withstand the maximum theoretical load by a large margin, given the magnitudes of the minimum areas.

**Deflection Analysis**
---

When considering deflection, the unit load method was utilized for calculating the deflection of pin E, the pin with the larges theoretical vertical deflection. The calculation involved summing the product of a member's length, its internal load under the proposed conditions, and its internal load when a unit load of 1 kN is applied at pin E for each member, then dividing the result by the elastic modulus, cross-section area, and magnitude of the unit load to obtain the deflection in the direction of the unit load (The values for the internal loads under the unit load were calculated using a simulation software, shown in the image below). 

![Unit load analysis](/assets/images/Unit%20Load.png)

Using the given maximum deflection constraint, the minimum area for steel was calculated to be 31.5 mm<sup>2</sup>, and the minumum area for aluminum was calculated to be 86.30 mm<sup>2</sup>. Though the wood is only being considered for compressive loads, its minimum area for an entire truss was still calculated to be 525 mm<sup>2</sup>. These values show that all materials can withstand vertical deflection by a significant margin, though it is notable that while steel is constrained by yield stress, aluminum and oak are constrained by vertical deflection.

**Buckling Analysis**
---

The truss only uses pinned connections, so the effective length is equivalent to the actual length of the members. 

E<sub>s</sub>=200 GPa, E<sub>a</sub>=73 GPa, E<sub>w</sub>=12 GPa, L=3 m, P=8.66 kN, η=2

I<sub>min</sub> (steel)=nPL<sup>2</sup>/π<sup>2</sup>E<sub>s</sub>=0.79×10<sup>-7</sup> m<sup>4</sup>

I<sub>min</sub> (aluminum)=nPL<sup>2</sup>/π<sup>2</sup>E<sub>a</sub>=2.16×10<sup>-7</sup> m<sup>4</sup>

I<sub>min</sub> (oak)=nPL<sup>2</sup>/π<sup>2</sup>E<sub>w</sub>=13.16×10<sup>-7</sup> m<sup>4</sup>

From the bending moment of inertia, various cross-section designs can be chosen. For this analysis, a hollow cylinder is the chosen cross-section design, as bending moment increases when material is displaced far from the centroid. For a steel cylinder, an outer diameter of 40 mm and an inner diameter of 20mm would create a sufficient bending moment of 1.18×10<sup>-7</sup> m<sup>4</sup> and a cross-section area of 942.48 mm<sup>4</sup>. For an aluminum cylinder, an outer diameter of 50 mm and an inner diameter of 30mm would create a sufficient bending moment of 2.67×10<sup>-7</sup> m<sup>4</sup> and a cross-section area of 1256.64 mm<sup>4</sup>. For an oak cylinder, an outer diameter of 80 mm and an inner diameter of 60 mm would create a sufficient bending moment of 13.74×10<sup>-7</sup> m<sup>4</sup> and a cross-section area of 2199.11 mm<sup>4</sup>.These cross-section areas are significantly larger than the minimum areas for yield stress and vertical deflection, making buckling the primary failure mode of the truss. 

**Mass Analysis and Material Selection**
---

Although some members of the truss could have smaller dimensions and still achieve the same factors of safety, all members will be given the same cross-section for simplicity in the comparison. The total mass of one truss made of steel is 325.72 kg, and the total mass of one truss made of aluminum is 158.34 kg. The lower density of aluminum leads to its weight being under half of the steel truss despite the cross-section being 33% larger. For the top chord specifically, red oak would have a mass of 21.77 kg, aluminum would have a mass of 52.78 kg, and steel would have a mass of 108.57 kg. The even lower density of oak compared to aluminum allows for a cross-section of doubled size while once again cutting the weight in half. Ignoring the factor of cost, oak is the optimal design material for the top chord where compressive loads are greatest, while aluminum is more efficient than steel for the remainder of the truss.

**Final Member Dimensions**
---

Since the top chord of the truss has significant compressive loads, its cross-sections will remain as stated before, with 80 mm outer diameter and 60 mm inner diameter. The bottom chord only acts in tension and thus cannot buckle, so its cross section can simply be a 10 mm diameter solid aluminum cylinder with a cross-section area of 78.54 mm<sup>2</sup>. For the diagonal members, two are in compression (less loading than the top chord) while the rest are in tension, so they can all be constructed as hollow aluminum cylinders with outer diameter of 40 mm, inner diameter of 30 mm, and cross-section area of 549.78 mm<sup>2</sup>. Revisiting the vertical deflection analysis considering multiple cross-sections and materials yields a deflection of 11.73 mm, well within the 25 mm constraint. The total mass of one truss is 52.12 kg, the factor of safety against yielding is 3.37 with members CE and EG closest to yielding, and the factor of safety against buckling is 2.09 with member DF closest to buckling.

|Member|Internal load (kN)|Material|Cross-section area (mm<sup>2</sup>)|
|---|---|---|---|
| AB/HI | -6.50 | Red oak | 2199.11 | 
| AC/GI | +3.25 | Aluminum | 78.54 | 
| BC/GH | +6.50 | Aluminum | 549.78 | 
| BD/FH | -6.50 | Red oak | 2199.11 | 
| CD/FG | -2.17 | Aluminum | 549.78 | 
| CE/EG | +7.58 | Aluminum | 78.54 | 
| DE/EF | +2.17 | Aluminum | 549.78 | 
| DF | -8.66 | Red oak | 2199.11 | 

![Final design](/assets/images/trussfinal.jpeg)