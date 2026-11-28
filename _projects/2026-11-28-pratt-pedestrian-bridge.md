---
layout: project
title: "Designing a 12 m Pedestrian Truss Bridge"
description: "My ENGRD 2020 bridge project: truss layout, forces, steel sizes, stress checks, deflection, and weight comparison."
technologies: ["Statics", "Mechanics of Materials", "Truss Design", "Steel Structures"]
image: /assets/images/bridge_side_elevation.png
imagealt: "Side view of a four-panel Pratt truss with a 12-meter span and a 2-meter height"
featured: true
permalink: /projects/pedestrian-truss-bridge/
---

# Designing a Lightweight Pedestrian Bridge

**ENGRD 2020 | Fall 2026 | Portfolio Project**

## 1. What I was trying to do

For this project, I had to design a pedestrian bridge across a **12 m gorge in Ithaca**. The main challenge was making a truss that could carry the required loads without using more steel than necessary. Instead of being given a truss to solve, I had to pick a layout, figure out the forces, choose member sizes, and then check whether those sizes worked.

I picked a **four-panel Pratt-style truss**, with two identical side trusses supporting a 2 m-wide walkway. This report shows my design choices and the calculations behind them. The final numbers are for a simplified **pin-jointed, two-dimensional truss model**, not a fully designed real-world bridge.

![Concept of a bridge with two side trusses, a deck, and railings]({{ '/assets/images/bridge_3d_concept.png' | relative_url }})

*Figure 1. Concept image to show the general idea. The deck, railing, foundations, and connections in this image are illustrative, not parts that I have fully designed or checked.*

### Main requirements and results

| Requirement | Required | Result from my model |
|---|---:|---:|
| Bridge span | 12 m | 12 m |
| Bridge width | 2 m | 2 m |
| Truss height | 2–3 m | 2 m |
| Total pedestrian load | 30 kN | 30 kN |
| Minimum factor of safety | 2 | 2.73 (idealized controlling member check) |
| Maximum vertical deflection | 25 mm | 4.95 mm (truss joints) |
| Total weight | Keep low | 161.5 kg of steel side-truss members |

**What that last row means:** 161.5 kg is **not the weight of the entire finished bridge**. It includes the steel members in the two side trusses, but not the deck, floor beams, railings, bracing, bolts, or foundations. The truss members' self-weight **is** included in the final force and deflection checks.

---

## 2. Why I chose this truss

### Warren or Pratt?

My first thought was to use a Warren truss because its repeating triangles are simple. But I also looked at a **Pratt truss**. For the kind of downward pedestrian loads in this problem, the Pratt's *inside diagonals* end up mainly in **tension**. That means they pull on the joints instead of pushing on them. A long member in compression can bend sideways (buckle), even before it yields, so having more of the smaller diagonals in tension can be useful.

This does **not** mean that all Pratt members are in tension. My top horizontal members and outer inclined members are in compression. I worked out the actual signs using the method of joints in Section 5.

### Why 2 m high, not 3 m?

The bridge has four 3 m panels. Each diagonal goes 3 m horizontally and 2 m vertically, so its angle is:

`angle = tan^(-1)(2/3) = 33.69 degrees`

If I made the bridge 3 m tall, those diagonals would be at **45 degrees**, but 45 degrees is not automatically better. Taller trusses usually reduce some chord forces and deflection, but also need longer steel members.

I compared the same four-panel member sizes at different heights:

| Truss height | Two-side-truss member mass | Maximum joint deflection |
|---|---:|---:|
| **2.0 m** | **161.5 kg** | **4.95 mm** |
| 2.5 m | 172.0 kg | 3.42 mm |
| 3.0 m | 183.2 kg | 2.61 mm |

All three were below the 25 mm deflection limit in the ideal model. Since the 2 m version was already stiff enough and used less steel with these sizes, I kept **2 m**.

![Side-by-side comparison of the four-panel truss at 2 m and 3 m heights]({{ '/assets/images/bridge_height_comparison.png' | relative_url }})

*Figure 2. Changing the height changes the diagonal angle, member forces, and total steel length. This is a comparison with the same member sizes, not proof that 2 m is the best possible height with every possible size.*

### Why four panels, not six?

With four panels, the 12 m span is divided into **four 3 m sections**. With six panels, it is divided into **six 2 m sections**. Six panels mean shorter top-chord pieces and more frequent floor supports, but also more members and more joints to connect.

![Alternative six-panel Pratt truss]({{ '/assets/images/bridge_six_panel_option.png' | relative_url }})

*Figure 3. Six-panel option studied as a comparison, not the selected design.*

I calculated both options using a separate set of tube sizes for each one. The four-panel version was lighter for the **side trusses alone**: 161.5 kg versus 168.5 kg. I chose four panels because it met the force and deflection checks using fewer members. I still recognize that six panels could help make the *floor system* lighter, which has not been sized yet.

---

## 3. My final geometry (side view and top view)

![Dimensioned elevation of selected four-panel Pratt truss]({{ '/assets/images/bridge_side_elevation.png' | relative_url }})

*Figure 4. Side view of one truss. There are five bottom joints, three top joints, one pin at B0, and one roller at B4.*

For one side truss:

| Joint | x (m) | y (m) |
|---|---:|---:|
| B0 | 0 | 0 |
| B1 | 3 | 0 |
| B2 | 6 | 0 |
| B3 | 9 | 0 |
| B4 | 12 | 0 |
| T1 | 3 | 2 |
| T2 | 6 | 2 |
| T3 | 9 | 2 |

The horizontal chords are each **3 m** long. Vertical members are each **2 m** long. Inclined end posts and inner diagonals have the length:

`L_diagonal = sqrt(3^2 + 2^2) = 3.606 m`

So for diagonal-force calculations:

`sin(angle) = 2 / sqrt(13) = 0.5547`

`cos(angle) = 3 / sqrt(13) = 0.8321`

The structure has **8 joints, 13 members, and 3 external support reaction components**. As a quick statics check, `m + r = 13 + 3 = 16 = 2j`. That count alone does not prove stability, but the triangulated layout is stable in the ideal planar truss analysis.

![Top view of two longitudinal trusses 2 m apart]({{ '/assets/images/bridge_top_plan.png' | relative_url }})

*Figure 5. Top view. Two identical trusses sit 2 m apart. The transverse floor-support lines show the assumed load path into the bottom joints; their actual beam sizes and connection details have not been designed.*

---

## 4. Loading and free-body diagrams

The bridge must hold **30 kN of pedestrian load** spread along the length. Since the two side trusses are identical and the assignment says to share the load symmetrically:

`Load on one truss = 30 / 2 = 15 kN`

`Equivalent load along one side = 15 / 12 = 1.25 kN/m`

An ideal pin-jointed truss gets its loads at the *joints*. I assumed the walkway and transverse floor members transfer the distributed pedestrian load into the five bottom joints.

![How the uniformly distributed pedestrian load becomes joint loads]({{ '/assets/images/bridge_load_transfer.png' | relative_url }})

*Figure 6. Assumed load path: the walkway transfers its load to floor supports and then to the bottom joints of the two side trusses.*

The interior joints each receive the load from 3 m of walkway:

`P_B1 = P_B2 = P_B3 = 1.25 x 3 = 3.750 kN`

The end joints each receive only half that length:

`P_B0 = P_B4 = 1.25 x 1.5 = 1.875 kN`

Check: `2(1.875) + 3(3.750) = 15.000 kN`.

### Reactions (pedestrian load only)

Because the loads are symmetric:

`R_B0 = R_B4 = 15/2 = 7.500 kN upward`

### Reactions after adding the steel members' own weight

The selected steel members weigh about **80.77 kg per side truss**, or **0.792 kN per side**. For the final model, I assigned half of each member's weight to each of its end joints. That makes the total downward force on each side:

`15.000 + 0.792 = 15.792 kN`

So the final reactions are:

`R_B0 = R_B4 = 15.792/2 = 7.896 kN upward`

![Complete FBDs without and with steel member self-weight]({{ '/assets/images/bridge_load_FBDs.png' | relative_url }})

*Figure 7. The top FBD is the simple pedestrian-only case used for hand calculations. The bottom FBD includes steel-member self-weight and is used for the final table.*

---

## 5. How I found tension and compression (method of joints)

This part uses the same method of joints as in statics. At each joint:

- `sum(Fx) = 0`
- `sum(Fy) = 0`

I first assume that an unknown member is in **tension**, so its force arrow points **away from the joint**. If the number comes out negative, the member is actually in **compression** and pushes into the joint.

### Example 1: Left end joint B0

I'll first use the **pedestrian-only load case** because the numbers are simpler. The reaction at B0 is 7.500 kN upward and the downward joint load is 1.875 kN. The two unknown member forces are in B0–T1 (diagonal) and B0–B1 (horizontal bottom chord).

Vertical equilibrium:

```text
sum(Fy) = 0
7.500 - 1.875 + F_B0T1(0.5547) = 0
F_B0T1 = -10.14 kN
```

The answer is **negative**. That means **B0–T1 is in compression**, not tension.

Horizontal equilibrium:

```text
sum(Fx) = 0
F_B0B1 + F_B0T1(0.8321) = 0
F_B0B1 + (-10.14)(0.8321) = 0
F_B0B1 = +8.44 kN
```

The answer is **positive**, so **B0–B1 is in tension**.

### Example 2: Joint B1

The horizontal bottom-chord forces cancel. The pedestrian load at B1 is 3.75 kN downward, so the vertical member T1–B1 must pull up on the joint:

```text
sum(Fy) = 0
F_T1B1 - 3.750 = 0
F_T1B1 = +3.750 kN (tension)
```

### Example 3: Joint T1 — why the inside diagonal is in tension

Now I know the end post B0–T1 is in compression and vertical T1–B1 is in tension. There are two unknowns left at T1: T1–B2 (diagonal) and T1–T2 (top chord).

Vertical equilibrium:

```text
10.14(0.5547) - 3.750 - F_T1B2(0.5547) = 0
F_T1B2 = +3.38 kN
```

So **T1–B2 is in tension**. It doesn't have that sign just because the name is "Pratt"—the force comes out positive from the equilibrium equation.

Horizontal equilibrium:

```text
10.14(0.8321) + 3.38(0.8321) + F_T1T2 = 0
F_T1T2 = -11.25 kN
```

So **T1–T2 is in compression**. The forces on the right side match by symmetry.

![Individual joint FBDs showing the direction of compression and tension forces]({{ '/assets/images/bridge_joint_FBDs.png' | relative_url }})

*Figure 8. More detailed joint FBDs using the final loads, including self-weight. These forces are slightly different from the simple hand examples above.*

### All 13 member forces — final model including self-weight

A positive force means **tension**; a negative force means **compression**.

![Member force diagram with compression and tension highlighted]({{ '/assets/images/bridge_member_forces.png' | relative_url }})

*Figure 9. Calculated member forces for one side truss after adding the steel members' self-weight.*

| Member | Length (m) | Axial force (kN) | Type |
|---|---:|---:|---|
| B0–B1 | 3.000 | +8.903 | Tension |
| B1–B2 | 3.000 | +8.903 | Tension |
| B2–B3 | 3.000 | +8.903 | Tension |
| B3–B4 | 3.000 | +8.903 | Tension |
| T1–T2 | 3.000 | −11.874 | Compression |
| T2–T3 | 3.000 | −11.874 | Compression |
| B0–T1 | 3.606 | −10.700 | Compression |
| T3–B4 | 3.606 | −10.700 | Compression |
| T1–B1 | 2.000 | +3.807 | Tension |
| T2–B2 | 2.000 | −0.103 | Small compression (from self-weight) |
| T3–B3 | 2.000 | +3.807 | Tension |
| T1–B2 | 3.606 | +3.570 | Tension |
| T3–B2 | 3.606 | +3.570 | Tension |

The top chords are in compression, and the bottom chords are in tension. This makes sense: when a bridge bends downward overall, the upper part tends to shorten and the lower part tends to stretch. The truss chords resist that tendency using axial forces.

---

## 6. Material and steel tube sizes — where the dimensions came from

### Material choice

I assumed **structural steel** with the following properties:

| Property | Assumed value |
|---|---:|
| Young's modulus `E` | 200 GPa |
| Yield strength `sigma_y` | 250 MPa |
| Density `rho` | 7,850 kg/m³ |

These are **model assumptions**, not a verified commercial steel grade or supplier specification. I chose steel because it has high strength and stiffness and is available as hollow structural tubing.

### First, calculate the *minimum area* using stress = force / area

The assignment requires a safety factor of 2. Using the assumed 250 MPa yield strength:

`sigma_allow = 250/2 = 125 MPa`

Since `1 MPa = 1 N/mm²`, the minimum required area against *axial yielding* is:

`A_min = |F| / 125`

Here is what that means for the largest force in each member group:

| Member group | Force `|F|` | Minimum area `|F|/125` |
|---|---:|---:|
| Bottom chord | 8,903 N | 71.2 mm² |
| Top chord | 11,874 N | 95.0 mm² |
| Inclined end posts | 10,700 N | 85.6 mm² |
| Outer verticals | 3,807 N | 30.5 mm² |
| Inside diagonals | 3,570 N | 28.6 mm² |
| Center vertical | 103 N | 0.8 mm² |

**Important:** These are the *minimum areas for yielding only*. They don't yet include stiffness or the tendency of long compression members to buckle. They are the starting point for choosing a tube, not automatically the final member sizes.

### Next, choose a real shape to test

I used **square hollow tubes**, because their areas are easy to calculate and they put material away from the center of the cross-section. For an idealized tube with outside width `a` and wall thickness `t`:

`A = a² - (a - 2t)²`

Three tube sizes were used:

```text
25 x 25 x 2 mm : A = 25² - 21² = 184 mm²
50 x 50 x 2 mm : A = 50² - 46² = 384 mm²
60 x 60 x 2 mm : A = 60² - 56² = 464 mm²
```

![Three square hollow tube cross-section drawings with dimensions]({{ '/assets/images/bridge_tube_cross_sections.png' | relative_url }})

*Figure 10. These are cross-sections cut perpendicular to the member length. For simplicity, the calculations treat the tube corners as sharp; actual manufactured tube properties may differ.*

![Chosen tube size for each truss member group]({{ '/assets/images/bridge_member_sizes.png' | relative_url }})

*Figure 11. Chosen preliminary tube size for each member group.*

I chose:

- **25×25×2 mm** for the bottom chords, verticals, and inside diagonals. Their calculated axial forces are relatively small, and this tube is already larger than the yielding-only minimum area.
- **50×50×2 mm** for the two top chords. These are 3 m long and carry the largest compression forces, so I kept more stiffness here instead of sizing from `F/A` alone.
- **60×60×2 mm** for the two inclined end posts. They are longer than the top chords (**3.606 m**) and also carry substantial compression. The larger tube gives some extra margin against sideways instability.

These sizes are a **tested preliminary choice**, not the absolute smallest sizes possible. In particular, a smaller 50 mm end-post tube came close to the minimum stability margin in this ideal model; keeping the 60 mm end posts trades a little extra mass for more margin.

### Finally, check the *actual stress* for every group

The axial normal stress is:

`sigma = F/A`

For example, the bottom chord B0–B1 has `F = +8,903 N` and uses a `25×25×2 mm` tube, so:

```text
sigma = 8,903 / 184 = +48.39 MPa
FoS_yield = 250 / 48.39 = 5.17
```

This is tension. It passes because `48.39 MPa < 125 MPa`.

For a top chord, `F = -11,874 N` and `A = 384 mm²`:

```text
sigma = -11,874 / 384 = -30.92 MPa
FoS_yield = 250 / 30.92 = 8.09
```

This is compression, and it also passes the axial yielding check.

| Member group | Tube size (mm) | Actual `|sigma|` (MPa) | Yielding FoS |
|---|---|---:|---:|
| Bottom chords | 25×25×2 | 48.39 | 5.17 |
| Top chords | 50×50×2 | 30.92 | 8.09 |
| Inclined end posts | 60×60×2 | 23.06 | 10.84 |
| Outer verticals | 25×25×2 | 20.69 | 12.08 |
| Inside diagonals | 25×25×2 | 19.40 | 12.88 |
| Center vertical | 25×25×2 | 0.56 | Much greater than 2 |

Every member passes the **axial yielding** condition. The smallest yielding factor of safety is **5.17**, in the bottom chord.

### Small extra check: why not make all the compression members tiny?

A long thin member under compression can bend sideways before reaching its yield stress. That is called **buckling**. We didn't focus on this in class, but it matters when picking real dimensions.

For an *ideal straight member pinned at both ends*, a basic buckling estimate is:

`P_cr = pi² E I / L²`

For the **50×50×2 mm top chord**, the idealized cross-sectional moment of inertia is:

`I = (50⁴ - 46⁴)/12 = 147,712 mm⁴`

and its length is 3,000 mm. Thus:

```text
P_cr = pi² (200,000)(147,712) / 3,000²
P_cr = 32.40 kN

FoS_buckling = 32.40 / 11.874 = 2.73
```

The **60×60×2 mm inclined end post** has an ideal buckling factor of safety of about **3.70**. The **lowest modeled member factor of safety is 2.73**, which is above the required 2. This is a simplified check that assumes perfect members and adequate restraint at joints; it is **not a full real-world compression-member design**.

---

## 7. Will the bridge bend down too far? (deflection)

The assignment allows a maximum vertical deflection of **25 mm**. To estimate how much the truss joints move, I used the **unit-load method** mentioned in the assignment.

I already know the extension of one axial bar is:

`delta_L = F L / (A E)`

A truss has many members, so the unit-load method combines their extensions and contractions to find how much a particular joint moves:

`delta = sum( N_i n_i L_i / (A_i E) )`

Here:

- `N_i` is the **real** member force, including pedestrian loading and the side truss's weight.
- `n_i` is the member-force coefficient when I imagine applying a **1 N downward test force** at the joint whose deflection I'm finding.
- `L_i`, `A_i`, and `E` are that member's length, area, and elastic modulus.

### Example: center bottom joint B2

For top chord T1–T2, the real axial force is `N = -11,873.7 N`. The unit-load coefficient is `n = -1.5`. The length is 3,000 mm, the area is 384 mm², and `E = 200,000 N/mm²`.

```text
delta_T1T2 = [(-11,873.7)(-1.5)(3,000)] / [(384)(200,000)]
            = +0.696 mm
```

I repeated this for all 13 members. Some contributions are zero for this specific virtual load.

| Members (symmetric groups) | Count | Contribution per member (mm) |
|---|---:|---:|
| Bottom chords | 4 | +0.5444 |
| Top chords | 2 | +0.6957 |
| Inclined end posts | 2 | +0.3747 |
| Outside verticals | 2 | 0 |
| Center vertical | 1 | 0 |
| Inside diagonals | 2 | +0.3153 |

Adding them:

`delta_B2 = 4(0.5444) + 2(0.6957) + 2(0.3747) + 2(0.3153)`

`delta_B2 = 4.949 mm downward`

The largest vertical displacement **among the modeled truss joints** was approximately **4.955 mm**, at the top-center joint T2.

**Check: 4.955 mm < 25 mm, so the idealized truss passes this requirement.** This result does *not* include deflection of the deck or floor beams between joints.

---

## 8. How much steel does my design use?

To get the mass of each member, I used:

`mass = density x cross-sectional area x member length`

For example, one bottom chord member uses a 25×25×2 mm tube (184 mm²), is 3 m long, and has assumed steel density 7,850 kg/m³:

```text
A = 184 x 10^(-6) m²
mass = 7,850 x (184 x 10^(-6)) x 3
mass = 4.333 kg per bottom-chord member
```

The total for **one side truss** is:

| Member group | Total member length (m) | Mass (kg) |
|---|---:|---:|
| Four bottom chords | 12.000 | 17.33 |
| Two top chords | 6.000 | 18.09 |
| Two inclined end posts | 7.211 | 26.27 |
| Three verticals | 6.000 | 8.67 |
| Two inside diagonals | 7.211 | 10.42 |
| **One side truss** | | **80.77** |

Because there are two identical side trusses:

`Two-side-truss member mass = 2 x 80.767 = 161.534 kg`

So **161.5 kg is the amount of steel in the modeled side-truss members**, not the complete bridge mass.

---

## 9. Did I actually improve the design?

I compared a few alternatives rather than assuming my first idea was the best.

| Design | Two-truss member mass | Lowest modeled FoS | Center deflection | What happened |
|---|---:|---:|---:|---|
| Four panels, all 40×40×2 mm | 183.4 kg | 1.03 | 4.65 mm | Didn't meet the simplified compression check |
| Four panels, all 50×50×2 mm | 231.6 kg | 2.04 | 3.74 mm | Passed, but heavier |
| **Four panels, different member sizes (chosen)** | **161.5 kg** | **2.73** | **4.95 mm** | Passed and lighter than those options |
| Six panels, different member sizes | 168.5 kg | 3.04 | 5.11 mm | Passed, but more side-truss steel and joints |

![Graph comparing the four-panel and six-panel options]({{ '/assets/images/bridge_4_vs_6_comparison.png' | relative_url }})

*Figure 12. Comparison for the selected sets of member dimensions. A fair full-bridge comparison would also need a designed floor system and connection details.*

The four-panel choice saves about **7.0 kg** of side-truss steel relative to the six-panel model, about **4.1%** of the six-panel mass. It also has fewer joints and members.

I also tested a smaller **50×50×2 mm** tube for the inclined end posts. In the ideal model that reduced side-truss mass to about **152.5 kg**, but the lowest modeled factor of safety dropped to **2.10**, only slightly above the required 2. I kept the **60 mm end posts** in this version for additional margin given the simplified buckling assumptions. This is a conscious trade-off: **the selected 161.5 kg design is not the absolute minimum mass that the simplified model could produce**.

Overall, I chose the four-panel mixed-size design because it balances material use, member forces, deflection, and a reasonable safety margin. I cannot claim it is the lightest possible bridge without testing more sizes, connections, and floor systems.

---

## 10. What these results mean, and what is still missing

A few things stood out to me:

- **Top and bottom members do different jobs.** The top horizontal members carry compression, and the bottom ones carry tension. The inside diagonals help move vertical loads to the supports.
- **The biggest force does not mean the biggest stress.** The top chord carries a larger force than the bottom chord, but it also has a larger cross-sectional area. Because `sigma = F/A`, the smaller bottom chord actually has a higher normal stress.
- **Changing panel count is a trade-off.** More panels make individual sections shorter, but add material and joints. Fewer panels reduce the number of pieces, but require more widely spaced floor supports.
- **The deflection limit was not the controlling part of this design.** Even the lighter models had truss-joint deflections well below 25 mm. Compression stability was more restrictive in the simplified comparison.

### Important limitations

The calculated results apply to a **flat 2D truss model**. A real pedestrian bridge would need more work before anyone could build it. In particular, this report has **not** designed or verified:

- The deck and transverse floor beams that transfer the people load into the truss joints.
- Lateral bracing and out-of-plane stability of the full 2 m-wide bridge.
- Bolt/weld/gusset-plate connections and how they affect real member behavior.
- Actual manufactured tube properties, local buckling, imperfections, and realistic compression strength.
- Foundations, railing, wind, uneven loading, vibration, fatigue, or applicable bridge-code checks.

The assignment asks for a lightweight **planar truss**, and that is what the calculations cover. The **entire bridge weight and construction safety are not verified here**.

## 11. Final choice

My final preliminary design is a **four-panel, 2 m-high Pratt-style side truss**, used in a pair to form a 2 m-wide pedestrian bridge across a 12 m span. I used structural steel square hollow tubes and chose different sizes based on member forces and the need for reasonable compression stability. Under the idealized model, the selected side trusses meet the minimum factor of safety and maximum truss-joint deflection requirements while using less member mass than the main four-panel and six-panel alternatives I compared.

If I continued this design, the next step would be to design the **walkway, cross beams, connections, and lateral bracing**, add their weights and loading effects, and then compare the total mass of the four- and six-panel bridge options. Only after that could I make a stronger claim about which entire bridge is most economical.

---

## 12. References and AI-use notes

- ENGRD 2020 (Fall 2026), *Portfolio Problem: Pedestrian Truss Bridge*, assignment handout.
- Cornell MAE portfolio setup: [Portfolio README](https://github.com/Cornell-MAE-UG/portfolio/blob/main/README.md).
- Unit-load method for truss deflection: see the method described in the assignment handout and the axial-deformation relationship `delta_L = FL/(AE)`.
- Steel properties listed here are **assumptions** for this simplified model. No specific commercial steel tube product has been verified.

**AI-use disclosure:** I used ChatGPT to help plan the bridge concept, explore four- and six-panel Pratt alternatives, generate drawings, work through member forces and stress calculations, check deflection numerically, and draft this page. The reported figures were checked in a computational pin-jointed truss model, including an equilibrium check and a comparison of unit-load and stiffness-method deflections. Those checks are **not the same as personal verification or third-party review**. Before submitting, I need to record which calculations I checked myself and any changes I made. The assignment asks for AI prompts, outputs, iterations, and verification to be documented.

**My own verification record (complete before submission):**

- [ ] Recalculate the support reactions from the final FBD.
- [ ] Recalculate at least joints B0, B1, and T1 by hand and check the signs.
- [ ] Verify the tube areas and selected `sigma = F/A` examples.
- [ ] Verify the unit-load deflection calculation and final mass sum.
- [ ] Record actual changes, prompts, and checks in my AI-use documentation.
