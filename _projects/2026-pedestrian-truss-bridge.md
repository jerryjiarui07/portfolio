---
layout: project
title: "Designing a 12 m Pedestrian Truss Bridge"
description: "My ENGRD 2020 bridge project"
technologies: ["Statics", "Mechanics of Materials", "Truss Design"]
image: /assets/images/cover.jpg
imagealt: "Side view of a four-panel Pratt truss"
featured: true
permalink: /projects/pedestrian-truss-bridge/
---

# Pedestrian Truss Bridge

## 1. Executive Summary and Design Objectives

My goal for this project is to design a pedestrian truss bridge across a 12 m gorge in Ithaca. The bridge must be 2 m wide, between 2 and 3 m tall, support a 30 kN uniformly distributed pedestian load, have a factor of safety of at least 2.0, and limit vertical deflection to 25 mm.

I selected a four-panel Pratt truss with two identical side trusses that are 2 m tall. The truss members are straight and connected by pin joints.

I used 6061-T6 aluminum square hollow tubes as members because aluminum has a relatively low density that contributes to lightness, and hollow tubes have higher torsional rigidity and greater bending stiffness, although these are not considered for 2-force members.

The design process consists of calculating internal forces from the pedestrian load, checking the minimum cross-section area from axial stress and deflection, choosing the cross-section design, adding the members' self-weight, and repeating the stress and deflection checks.

The final design uses 25 × 25 × 2 mm hollow square section as the member cross-sections. The total combined mass of both trusses is 38.18 kg, the minimum factor of safety for yielding stress is 3.87, and the maximum vertical deflection is 21.17 mm. These results satisfy the requirements.

## 2. Initial Sketches and Geometry

I conducted some research and learnt that Pratt truss has longer members in tension and shorter members in compression, which reduces the chances of buckling. To minimize weight, I chose a four-panel Pratt truss with the lowest height.

The figure below shows the side view of my truss. It has a total span of 12 m, a height of 2 m, and four panels of 3 m each. The truss is supported by a pin and a roller.

![Truss side view]({{ '/assets/images/truss-side-view.jpg' | relative_url }})

*Figure 1. Side view of four-panel Pratt truss*

The figure below shows the top view. The bridge has a width of 2 m two side trusses on the side, and a walkway in between.

![Truss top view]({{ '/assets/images/truss-top-view.jpg' | relative_url }})

*Figure 2. Top view of four-panel Pratt truss*

## 3. Loading and Initial FBD

The bridge must hold 30 kN of pedestrian load, so each side truss holds 15 kN. Over the 12 m span, this gives a distributed load of 1.25 kN/m. 

An ideal pin jointed truss carries loads at its joints, so the three joints in the middle (B, C, D) receive a distance of 3 m, while the endpoint joints (A, E) receive a distance of 1.5 m.

The picture below shows the calculations of turning the pedestrian load into point loads.

![How the uniformly distributed pedestrian load becomes joint loads]({{ '/assets/images/distributed-to-point-load.jpg' | relative_url }})

*Figure 3. Turning distributed load to point loads.*

After using vertical equilibrium and symmetry, I calculated the reaction forces at A and E to be 7.5 kN upward. The figure below shows the truss FBD under pedestrian load only:

![Truss FBD pedestrian load only]({{ '/assets/images/truss-fbd-pedestrian.jpg' | relative_url }})

*Figure 4. FBD of truss under pedestrian load only.*

## 4. Initial Internal Forces

To find the internal forces in each member, I used the method of joints. The calculation below shows the process on the left side of the truss:

![Method of joints pedestrian load only]({{ '/assets/images/method-of-joints-1.jpg' | relative_url }})

Due to symmetry, F<sub>AB</sub> = F<sub>DE</sub>, F<sub>BC</sub> = F<sub>CD</sub>, F<sub>FG</sub> = F<sub>GH</sub>, F<sub>AF</sub> = F<sub>EH</sub>, F<sub>BF</sub> = F<sub>DH</sub>, F<sub>CF</sub> = F<sub>CH</sub>. The internal forces for all members are summarized into the table below:

| Members | Internal force (kN) | T/C |
|:---|---:|:---:|
| AB, BC, CD, DE | 8.44 | T |
| FG, GH | 11.25 | C |
| AF, EH | 10.14 | C |
| BF, DH | 3.75 | T |
| CF, CH | 3.38 | T |
| CG | 0 | N/A |

## 5. Material and Cross-Section Design

### 5.1 Material choice

I chose to use the popular 6061-T6 aluminum because of it's balance of lightness and strength. The following is the material properties:

| Material property | Value |
|:---|---:|
| Density ρ | 2700 kg/m³ |
| Young's modulus E | 69 GPa |
| Yield strength σ<sub>y</sub> | 240 MPa |

### 5.2 Minimum cross-section area from stress

Since the bridge requires a minimum FoS of 2.0, the allowable stress can be found through:

**σ<sub>all</sub> = σ<sub>y</sub> / FoS = 240 / 2 = 120 MPa**

Using the stress equation, I can rearrange to get the minimum cross-section area:

**A<sub>min</sub> = \| F \|  / σ<sub>all</sub>**

where F is the internal force in newtons, and σ<sub>all</sub> = 120 MPa.

The table below summarizes the mininum cross-section areas of all members:

| Member | Internal force (N) | A<sub>min</sub> (mm²) |
|---|---:|---:|
| AB, BC, CD, DE | 8,440 | 70.33 |
| FG, GH | -11,250 | 93.75 |
| AF, EH | -10,140 | 84.50 |
| BF, DH | 3,750 | 31.25 |
| CF, CH | 3,380 | 28.17 |
| CG | 0 | 0 |

The largest required area is 93.75 mm².

### 5.3 Minimum cross-section area from deflection

The vertical deflection limit also constrains the cross-section area. For my design, I assumed that all members have the same cross-section area to simplify the analysis. 

To test the minimum area due to the deflection constraint of 25 mm, I used the unit-load method formula and rearranged to get A<sub>min</sub>:

![Unit-load method setup]({{ '/assets/images/unit-load-method-setup.jpg' | relative_url }})

Next, I need to calculate n, the internal force of each member due to a unit load. Since the bridge is symmetrical, I expect the maximum vertical deflection to occur at the center. Therefore, I chose to check joints C and G. The following figure shows the FBDs when 1 N is applied at C and G:

![Unit-load FBD C]({{ '/assets/images/unit-load-fbd-C.jpg' | relative_url }})

*Figure 5. FBD of a unit load at C*

![Unit-load FBD G]({{ '/assets/images/unit-load-fbd-G.jpg' | relative_url }})

*Figure 6. FBD of a unit load at G*

Once again, I used the method of joints for C and G:

![Method of joints unit-load C]({{ '/assets/images/method-of-joints-C.jpg' | relative_url }})

![Method of joints unit-load G]({{ '/assets/images/method-of-joints-G.jpg' | relative_url }})

The same symmetry mentioned in Section 4 applies here. The table below summarizes the member lengths, internal forces, and the internal forces due to the imaginary 1 N load at C and G:

| Members | Length (mm) | N (N) | n at C | n at G |
|:---|---:|---:|---:|---:|
| AB, BC, CD, DE | 3000 | 8440 | 0.750 | 0.750 |
| FG, GH | 3000 | -11250 | -1.500 | -1.500 |
| AF, EH | 1000√13 | -10140 | -0.901 | -0.901 |
| BF, DH | 2000 | 3750 | 0 | 0 |
| CF, CH | 1000√13 | 3380 | 0.901 | 0.901 |
| CG | 2000 | 0 | 0 | -1.000 |

Finally, we can calculate the minimum area by plugging all the values into the rearranged unit-load deflection equation (both C and G give the same answer):

![Minimum area from deflection]({{ '/assets/images/minimum-area-from-deflection.jpg' | relative_url }})

Since 153.65 > 93.75 mm², deflection dictates A<sub>min</sub>.

### 5.4 Cross-section design

I decided to use a 25 x 25 x 2 mm square hollow aluminum tube that has a cross-section area of 184 mm², because the additional area provides leeway for the members' self-weights that I didn't include in the initial calculations. It is also a common standard metric size. 

The figure below shows the design:

![Cross-section design]({{ '/assets/images/cross-section-design.jpg' | relative_url }})

*Figure 7. Cross-section design*

## 6. Member Self-Weight and Updated FBD

After knowing the cross-section area and material, I calculated the weight of each member. Since ideal pin-jointed truss takes load at its joints, I applied half of each member's self-weight at endpoints as shown:

![Members weight calculations]({{ '/assets/images/member-self-weight.jpg' | relative_url }})

The table below summarizes the self-weight of each member:

| Members | Self-weight (N) |
|:---|---:|
| AB, BC, CD, DE, FG, GH | 14.62 |
| AF, EH, CF, CH | 17.57 |
| BF, CG, DH | 9.75 |

I then added the new load on each joint and updated the truss FBD. The reaction forces are found using vertical equilibrium and symmetry:

![Truss FBD self-weights]({{ '/assets/images/truss-fbd.jpg' | relative_url }})

*Figure 8. FBD of truss including self-weights*

## 7. Updated Internal Loads

After getting the complete FBD, I underwent the same process of method of joints. The calculations are shown below:

![Method of joints self-weight]({{ '/assets/images/method-of-joints-3.jpg' | relative_url }})

Through symmetry, the finding is summarized into the table below:

| Members | Internal Force (kN) | T/C |
|:---|---:|:---:|
| AB, BC, CD, DE | 8.554 | T |
| FG, GH | 11.409 | C |
| AF, EH | 10.280 | C |
| BF, DH | 3.769 | T |
| CF, CH | 3.431 | T |
| CG | 0.019 | C |

## 8. Final Stress and FoS Verification

The stress, σ, in each member can be found through F / A, where F is the internal force in newtons and A is 184 mm². The FoS for yield of each member can be calculated through σ<sub>y</sub> / \| σ \|. The findings are summarized into the table below:

| Members | σ (MPa) | FoS |
|:---|---:|---:|
| AB, BC, CD, DE | 46.49 | 5.16 |
| FG, GH | -62.00 | 3.87 |
| AF, EH | -55.87 | 4.30 |
| BF, DH | 20.48 | 11.72 |
| CF, CH | 18.65 | 12.87 |
| CG | -0.10 | 2400 |

The lowest FoS for yielding is 3.87 in FG and GH. Since this exceeds the minimum of 2.0, all members satisfy the axial yielding requirement.

## 9. Final Vertical Deflection Verification

Using the same unit-load method formula as section 5.3, I incorporated the new internal load for each member and calculated the deflection:

![Final vertical deflection]({{ '/assets/images/final-vertical-deflection.jpg' | relative_url }})

Both C and G give nearly identical deflection of around 21.17 mm, which is within the limit of 25 mm, so the cross-section and material pass the deflection requirement.

## 10. Total Structural Mass

The total mass of the truss can be calculated using:

**m = ρ × A × L**

where ρ = 2700 kg/m³, A = 184 mm², L = total length of all members

The total length of all the members on one truss is 6(3) + 3(2) + 4√13 = 38.42 m.

The mass for one truss is thus 2700 × (184 × 10⁻⁶) × 38.42 = 19.09 kg.

The mass for both trusses is 19.09 × 2 = 38.18 kg.

This calculation only includes the truss members on each side and excludes the walkway and other supporting components.

## 11. Final Design Drawing and Engineering Recommendation

![Final design drawing]({{ '/assets/images/final-design-drawing.jpg' | relative_url }})

My final design parameters and specifications are summarized below:

| Parameters | Design specification | Final design |
|---|---|---|
| Bridge span | 12 m | 12 m |
| Truss Height | 2–3 m | 2 m |
| Bridge width | 2 m | 2 m |
| Maximum vertical load | 30 kN | 30 kN |
| Minimum FoS | 2.0 | 3.87 |
| Maximum vertical deflection | 25 mm | 21.17 mm |
| Total mass | Minimize | 38.18 kg |

The most important design lesson I learnt was that deriving the minimum area from the allowable stress was insufficient for selecting cross-section design.

Unlike structural steel, aluminum has a relatively low Young's modulus E, so it tends to deflect more. Thus, the deflection limit required a larger minimum area than axial stress.

I recommend this design as a preliminary model because it satisfies the required factor of safety and deflection limit. If I continued developing it, I would consider using different cross-section areas for each member to lower the weight, because each member experiences different internal forces, so some members require less cross-section area to meet the stress requirement.
