# 03. Non-Verbal & Spatial Reasoning — Space Orientation, Visualization, Paper Folding & Patterns

*(Syllabus 3.i & 3.ii — General Intelligence & Reasoning)*

## 1. Space Orientation & Direction Rotation
- **Clockwise (CW)** vs **Anticlockwise (ACW)** turns:
  - Always sum net angles! *e.g., 135° CW + 90° ACW + 45° CW = (135 + 45) − 90 = **90° CW** net.*
- **Mirror vs Water Image Rules:**
  - **Vertical Mirror Image (Left ↔ Right):** Top & Bottom stay SAME; Left & Right flip!
    - *Unchanged capital letters (11):* **`A, H, I, M, O, T, U, V, W, X, Y`**.
  - **Horizontal / Water Image (Top ↔ Bottom):** Left & Right stay SAME; Top & Bottom flip!
    - *Unchanged capital letters (9):* **`B, C, D, E, H, I, K, O, X`**.
- **Clock Mirror Trick:** Mirror time of `H:MM` = subtract from **`11:60`** (or `23:60`). *Example:* Mirror of `3:25` = `11:60 − 3:25` = **`8:35`**.

## 2. Space Visualization — Cubes & Dice
- **Standard Dice:** Opposite faces always sum to **7** (`1↔6`, `2↔5`, `3↔4`).
- **General / Two-Position Dice Rules:**
  1. **One common face:** Write faces **clockwise** starting from the common face for both dice → aligned positions are opposite!
     - *Dice 1:* `3-5-2` · *Dice 2:* `3-1-6` → `5↔1`, `2↔6`, and remaining `3↔4`!
  2. **Two common faces:** The **two remaining unshared faces** are ALWAYS opposite to each other!
- **Open Cube Net Folding (Opposite Face Rule):** In any straight line of 3 squares, **alternate squares are opposite** (`A — B — C` → `A ↔ C`). Opposite faces can **NEVER** be adjacent in the folded cube!
- **Painted Cube Cuts ($n \times n \times n$ where $n = \frac{\text{Big Side}}{\text{Small Side}}$):**
  - Total small cubes $= n^3$
  - **3 faces painted (corners):** ALWAYS **8**
  - **2 faces painted (edges):** **$12(n - 2)$**
  - **1 face painted (faces):** **$6(n - 2)^2$**
  - **0 faces painted (interior):** **$(n - 2)^3$**

## 3. Punched Hole / Paper Folding & Unfolding
### Golden "Unfold Backwards Like a Mirror" Rule
1. Track the **fold sequence** (e.g., Fold 1: Bottom→Top, Fold 2: Left→Right, then Punch).
2. **Unfold in REVERSE order** (Last fold unfolded FIRST!).
3. Across every fold crease, every hole reflects as a **mirror image across that crease line**.
4. **Quick Count Check:** If paper is folded in half $k$ times (non-overlapping layers) and 1 hole is punched *not on a crease*, unfolding produces up to **$2^k$ holes**! (Halved along the crease if punched ON a crease/edge.)
5. **Fast Elimination:** Check the **final quadrant where the punch was actually made** — any option missing that exact hole pattern is instantly WRONG!

## 4. Figural Pattern Folding, Completion & Embedded Figures
- **Pattern Completion (2×2 or 3×3 Grid):** Look for **symmetry** (mirror, rotational 90°/180°), diagonal continuity, shading alternation, and line-count progression. Always zoom into **corner joints** first!
- **Figural Analogy & Classification:** Track 5 attributes ("**C-N-R-S-P**"):
  - **C**ount (number of sides, dots, lines, shaded regions)
  - **N**ature (open vs closed, straight vs curved, odd vs even sides)
  - **R**otation (45°, 90° CW/ACW)
  - **S**ize / Shading (filled ↔ hollow, inside ↔ outside swap)
  - **P**osition (element movement step-by-step around corners/edges)
- **Counting Triangles & Squares Quick Tricks:**
  - *Triangle divided from apex into $n$ vertical parts:* Total $= \frac{n(n+1)}{2}$. (If $h$ horizontal layers, multiply by $h$!)
  - *Square with both diagonals + cross (8 small triangles):* Total triangles = **`2 × small pieces` = 16**.
  - *Squares in an $n \times n$ grid:* $1^2 + 2^2 + \dots + n^2$.
  - *Rectangles (incl. squares) in an $m \times n$ grid:* $\frac{m(m+1)}{2} \times \frac{n(n+1)}{2}$.
