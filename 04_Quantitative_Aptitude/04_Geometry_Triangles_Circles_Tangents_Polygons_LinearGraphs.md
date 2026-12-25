# 04. Geometry — Linear Graphs, Triangles, Circles, Tangents, Quadrilaterals & Polygons

*(Syllabus 4.ii — Quantitative Aptitude)*

## 1. Graphs of Linear Equations ($a_1x + b_1y + c_1 = 0$ and $a_2x + b_2y + c_2 = 0$)
| Ratio Condition | Graph | Solutions | Consistency |
|---|---|---|---|
| $\frac{a_1}{a_2} \neq \frac{b_1}{b_2}$ | **Intersecting lines** | **Unique (1)** | Consistent |
| $\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}$ | **Coincident lines** | **Infinitely many** | Dependent/Consistent |
| $\frac{a_1}{a_2} = \frac{b_1}{b_2} \neq \frac{c_1}{c_2}$ | **Parallel lines** | **No solution (0)** | Inconsistent |

- **Slope-Intercept Form:** $y = mx + c$ ($m$ = slope, $c$ = y-intercept).
- **Distance Formula:** $\sqrt{(x_2-x_1)^2 + (y_2-y_1)^2}$ · **Midpoint:** $\left(\frac{x_1+x_2}{2}, \frac{y_1+y_2}{2}\right)$.
- **x-intercept:** put $y=0$ · **y-intercept:** put $x=0$.

## 2. Triangles — Centers, Congruence & Similarity
- **Angle Sum:** $\angle A + \angle B + \angle C = 180°$. Exterior angle = sum of 2 interior opposite angles.
- **Triangle Inequality:** Sum of any 2 sides > 3rd side.

### The 4 Centers of a Triangle (VERY Frequently Tested!)
| Center | Intersection of | Key Property |
|---|---|---|
| **Centroid (G)** | 3 **Medians** | Divides each median in ratio **2 : 1** (vertex : base); divides area into **6 equal parts** |
| **Incenter (I)** | 3 **Angle Bisectors** | Equidistant from **sides**; inradius $r = \frac{\text{Area}}{s}$; **$\angle BIC = 90° + \frac{\angle A}{2}$** |
| **Circumcenter (O)** | 3 **Perpendicular Bisectors** | Equidistant from **vertices**; **$\angle BOC = 2\angle A$**; in right $\triangle$, lies at **midpoint of hypotenuse** ($R = H/2$) |
| **Orthocenter (H)** | 3 **Altitudes** | **$\angle BHC = 180° - \angle A$**; in right $\triangle$, lies at the **90° vertex** |

- **Equilateral Triangle** (side $a$): Height $= \frac{\sqrt{3}}{2}a$ · Area $= \frac{\sqrt{3}}{4}a^2$ · $r = \frac{a}{2\sqrt{3}}$ · $R = \frac{a}{\sqrt{3}}$ · **$R : r = 2 : 1$**!
- **Right Triangle** ($a, b, c$ with $c$ hypotenuse): $a^2 + b^2 = c^2$ · $R = \frac{c}{2}$ · $r = \frac{a + b - c}{2}$.
- **Famous Pythagorean Triplets:** `(3,4,5)`, `(5,12,13)`, `(7,24,25)`, `(8,15,17)`, `(9,40,41)`, `(20,21,29)`.
- **Congruence Rules:** SSS, SAS, ASA, AAS, RHS *(same shape & same size)*.
- **Similarity Rules:** AA/AAA, SSS, SAS *(same shape, proportional sides)*:
  - Ratio of Perimeters = $k$ · **Ratio of Areas = $k^2$** · Ratio of Volumes = $k^3$.
- **Basic Proportionality (Thales) Theorem:** Line parallel to base divides other 2 sides in same ratio.

## 3. Circles, Chords & Tangents
- **Chord Properties:** Perpendicular from center **bisects the chord**. Equal chords are equidistant from center and subtend **equal angles** at center.
- **Angle Subtended Theorem:** Angle at **center = 2 × Angle at circumference** on same arc.
- **Angle in a Semicircle = 90°**. Angles in the **same segment** are equal.
- **Cyclic Quadrilateral:** Opposite angles sum to **180°** ($\angle A + \angle C = 180°$).
- **Tangent Properties:**
  - Tangent $\perp$ Radius at point of contact ($90°$).
  - Tangents from an external point $P$ are **equal** ($PA = PB$).
  - **Alternate Segment Theorem:** Angle between tangent and chord = angle in alternate segment.
  - **Power of a Point:**
    - Intersecting chords (inside/outside): $PA \cdot PB = PC \cdot PD$.
    - Tangent–Secant: **$PT^2 = PA \cdot PB$**.
- **Common Tangents to Two Circles** (radii $r_1, r_2$; center distance $d$):
  - **Direct Common Tangent (DCT):** $\sqrt{d^2 - (r_1 - r_2)^2}$
  - **Transverse Common Tangent (TCT):** $\sqrt{d^2 - (r_1 + r_2)^2}$
  - **Number of common tangents:** Disjoint ($d > r_1+r_2$): **4** · Externally touching ($d=r_1+r_2$): **3** · Intersecting: **2** · Internally touching ($d=|r_1-r_2|$): **1** · Concentric/one inside: **0**.

## 4. Quadrilaterals & Regular Polygons ($n$ sides)
- **Quadrilaterals:** Sum of interior angles = **360°**.
  - Parallelogram (opp sides $\parallel$ & $=$, diagonals bisect) · Rectangle (angles $90°$, diagonals $=$, bisect) · Rhombus (all sides $=$, diagonals $\perp$ bisect) · Square (all sides $=$, angles $90°$, diagonals $=$, $\perp$) · Trapezium (1 pair $\parallel$).
- **Regular Polygon ($n$ sides):**
  - Sum of interior angles $= (n - 2) \times 180°$
  - Each interior angle $= \frac{(n - 2) \times 180°}{n}$
  - Sum of exterior angles = **ALWAYS 360°** · Each exterior angle $= \frac{360°}{n}$
  - Number of diagonals $= \frac{n(n - 3)}{2}$.
  - *(Hexagon $n=6$: interior $120°$, 9 diagonals, Area $= \frac{3\sqrt{3}}{2}a^2$.)*
