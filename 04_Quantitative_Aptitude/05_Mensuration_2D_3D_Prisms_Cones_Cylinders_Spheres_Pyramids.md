# 05. Mensuration — 2D & 3D (Prisms, Cones, Cylinders, Spheres, Hemispheres, Parallelepiped & Pyramids)

*(Syllabus 4.ii — Quantitative Aptitude)*

## 1. 2D Plane Figures
| Figure | Area | Perimeter / Key Formula |
|---|---|---|
| **Triangle** | $\frac{1}{2}bh$ · Heron: $\sqrt{s(s-a)(s-b)(s-c)}$ | $s = \frac{a+b+c}{2}$ |
| **Equilateral Triangle** | $\frac{\sqrt{3}}{4}a^2$ | $P = 3a$, $h = \frac{\sqrt{3}}{2}a$ |
| **Rectangle** | $l \times b$ | $P = 2(l + b)$, Diagonal $= \sqrt{l^2 + b^2}$ |
| **Square** | $a^2 = \frac{d^2}{2}$ | $P = 4a$, Diagonal $= a\sqrt{2}$ |
| **Parallelogram** | $b \times h$ | $P = 2(a + b)$ |
| **Rhombus** | $\frac{1}{2} d_1 d_2$ | $P = 4a$, $a = \frac{1}{2}\sqrt{d_1^2 + d_2^2}$ |
| **Trapezium** | $\frac{1}{2}(a + b) \times h$ | Sum of all 4 sides |
| **Circle** | $\pi r^2$ | Circumference $= 2\pi r$ ($\pi \approx \frac{22}{7} \approx 3.1416$) |
| **Semicircle** | $\frac{1}{2}\pi r^2$ | Perimeter $= \pi r + 2r = r(\pi + 2)$ |
| **Sector (angle $\theta$)** | $\frac{\theta}{360°}\pi r^2 = \frac{1}{2}lr$ | Arc length $l = \frac{\theta}{360°}2\pi r$ |
| **Ring (Annulus)** | $\pi(R^2 - r^2)$ | — |

## 2. 3D Solids — Complete Master Table
| Solid | Lateral / Curved Surface Area (CSA/LSA) | Total Surface Area (TSA) | Volume |
|---|---|---|---|
| **Cube** (side $a$) | $4a^2$ | $6a^2$ | $a^3$ *(Diagonal $= a\sqrt{3}$)* |
| **Cuboid / Rectangular Parallelepiped** ($l, b, h$) | $2h(l + b)$ | $2(lb + bh + hl)$ | $l \times b \times h$ *(Diagonal $= \sqrt{l^2 + b^2 + h^2}$)* |
| **Right Circular Cylinder** ($r, h$) | $2\pi rh$ | $2\pi r(r + h)$ | $\pi r^2 h$ |
| **Hollow Cylinder** ($R, r, h$) | $2\pi h(R + r)$ | $2\pi(R+r)(h + R - r)$ | $\pi h(R^2 - r^2)$ |
| **Right Circular Cone** ($r, h, l=\sqrt{r^2+h^2}$) | $\pi rl$ | $\pi r(r + l)$ | $\frac{1}{3}\pi r^2 h$ |
| **Frustum of Cone** ($R, r, h, l$) | $\pi(R + r)l$ | $\pi(R+r)l + \pi(R^2+r^2)$ | $\frac{1}{3}\pi h(R^2 + r^2 + Rr)$ |
| **Sphere** ($r$) | $4\pi r^2$ | $4\pi r^2$ | $\frac{4}{3}\pi r^3$ |
| **Hemisphere** ($r$) | $2\pi r^2$ | **$3\pi r^2$** *(don't forget flat base!)* | $\frac{2}{3}\pi r^3$ |
| **Right Prism** | $\text{Perimeter}_{\text{base}} \times h$ | $\text{LSA} + 2 \times \text{Area}_{\text{base}}$ | **$\text{Area}_{\text{base}} \times h$** |
| **Regular Right Pyramid** | $\frac{1}{2} \times \text{Perimeter}_{\text{base}} \times l_{\text{slant}}$ | $\text{LSA} + \text{Area}_{\text{base}}$ | **$\frac{1}{3} \times \text{Area}_{\text{base}} \times h$** |

### Special Pyramid Cases (Explicitly Named in Syllabus!)
- **Square-base Pyramid** (base side $a$, vertical height $h$):
  - Slant height of triangular face: $l = \sqrt{h^2 + \left(\frac{a}{2}\right)^2}$
  - Volume: $\frac{1}{3}a^2 h$ · LSA: $2al$ · TSA: $2al + a^2$.
- **Triangular-base Regular Pyramid** (equilateral base side $a$, height $h$):
  - Base area: $\frac{\sqrt{3}}{4}a^2$ · Volume: $\frac{1}{3} \cdot \frac{\sqrt{3}}{4}a^2 h = \frac{\sqrt{3}}{12}a^2 h$.
  - Slant height: $l = \sqrt{h^2 + r^2}$ where $r = \frac{a}{2\sqrt{3}}$.
  - **Regular Tetrahedron** (all 4 faces equilateral $\triangle$ of side $a$): TSA $= \sqrt{3}a^2$ · Height $= \sqrt{\frac{2}{3}}a$ · Volume $= \frac{a^3}{6\sqrt{2}}$.

## 3. High-Yield Exam Shortcut
- **Recasting / Melting:** When a solid is melted and reshaped, **TOTAL VOLUME stays constant!**
  - *e.g., 1 cone of same $r, h$ = **$\frac{1}{3}$** of cylinder volume. 1 hemisphere = **$\frac{1}{2}$** of sphere volume.*
- **Scaling Rule:** If every linear dimension scales by $k$, **Area scales by $k^2$** and **Volume scales by $k^3$**!
