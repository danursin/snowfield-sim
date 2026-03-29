# Rectangular Snow Shoveling by Pushing, A Simple Baseline Model

This repo is an exploration of ways to clear a rectangular snowfield using a _pushing_ method.

There are many complex behaviors and physics we could layer on (overflow, compaction, friction, fatigue, turning costs, realistic dumping constraints, etc.). We will start with extremely simple (and sometimes unrealistic) assumptions to establish a base case, then add complexity over time.

---

## Scenarios

We begin with two scenarios that share the same assumptions and the same base snow model:

1. **Scenario A (Optimal path):** The most efficient path, minimizing:
    - distance traveled by the shoveler, and
    - total volume moved (equivalently, avoiding re-moving the same snow).

2. **Scenario B (Common but inefficient path):** A typical approach (a central "down-the-middle" lane, then working outward) and a demonstration of why it wastes movement.

---

## Initial Assumptions

Let the snowfield be a rectangle of length $L$ and width $W$, with $L \ge W$.

- Can dump snow at any boundary
- Upon reaching any boundary, the snow is automatically removed with no additional effort and can be dumped infinitely at any boundary
- No overflow mechanics in the shovel pushing when volume exceeds shovel's physical capacity
- No force penalty; it does not get harder to push as volume increases
- No turning penalty or penalty for changing direction
- Shovel paths are straight line segments only, parallel to the axes
- Start and end in any position
- The shovel width $S$ divides $L$ and $W$ evenly: $S \mid L$ and $S \mid W$
- The shoveler moves with the shovel, so the distance traveled by the person equals the total path length of the shovel

---

## Mathematical Setup

### Snowfield

A snowfield is described by a depth function:

```math
d(x, y), \quad x \in [0, W],\; y \in [0, L], \quad \text{with } L \ge W.
```

### Shovel

- $S$ is the _width_ of the shovel (the width of the swept strip).
- We treat the shovel as sweeping a perfect rectangle of width $S$ along each straight segment.

### Base Depth Model (Constant Depth)

In the first two scenarios, we assume constant depth:

```math
d(x, y) = C \quad \text{for all } (x,y).
```

So the total volume of snow in the field is:

```math
V_{\text{field}} = \int_0^W \int_0^L C \, dy\, dx = C L W.
```

This value is a hard lower bound on volume moved if every unit of snow is moved exactly once and never re-moved.

### Path Geometry and Volume on a Segment

For an axis-parallel segment:

- Horizontal segment from $(x_0, y_0)$ to $(x_1, y_0)$ has length:
    ```math
    D = |x_1 - x_0|.
    ```
- Vertical segment from $(x_0, y_0)$ to $(x_0, y_1)$ has length:
    ```math
    D = |y_1 - y_0|.
    ```

Given shovel width $S$ and constant depth $C$, a segment of length $D$ sweeps:

- area:
    ```math
    A = D S,
    ```
- volume:
    ```math
    V = A C = D S C.
    ```

---

## Scenario A: Optimal Clearing Path (Snake Pattern)

### Description

The snake-pattern sweep minimizes both total distance traveled and total volume moved by ensuring the shovel passes over each point exactly once, achieving the lower bound $V_{\min} = CLW$ with no rework.

![Scenario A: optimal snake path](images/scenario_a_snake.svg)

### Construction

- Start at any corner.
- Sweep a strip of width $S$ across the width $W$.
- Shift by $S$ in the $y$ direction.
- Sweep back across the width $W$.
- Repeat until the full length $L$ is covered.

Since $S \mid L$, the number of passes is:

```math
N = \frac{L}{S}.
```

Each pass has length $W$, so the total distance is:

```math
D_{\text{opt}} = N \cdot W = \frac{L}{S} \, W = \frac{LW}{S}.
```

### Analysis

For each pass:

- distance:
    ```math
    D_{\text{pass}} = W,
    ```
- swept area:
    ```math
    A_{\text{pass}} = S W,
    ```
- moved volume:
    ```math
    V_{\text{pass}} = C S W.
    ```

Total volume moved across all passes:

```math
V_{\text{opt}} = N \cdot V_{\text{pass}}
= \frac{L}{S} \cdot (C S W)
= C L W,
```

which matches the lower bound. This pattern is optimal under the baseline assumptions.

---

## Scenario B: A Common but Inefficient Path (Center Lane Then Outward)

### Description

A common approach to clearing a rectangular snowfield is to first create a long path down the middle of the field and then push snow outward from this center lane to the boundaries.

The methodology analyzed here is:

1. Clear a single center lane of width $S$ along the full length $L$ of the snowfield.
2. Clear the entire left side of the field by repeatedly pushing snow from the edge of the center lane to the left boundary.
    - After each push, walk back to the center lane without clearing any additional snow.
    - After returning to the center lane, advance to the next stripe in the length direction.
3. Once the left side is fully cleared, repeat the same process for the right side.

![Scenario B: center lane then outward](images/scenario_b_center_lane.svg)

> **Note:** Advancing from one stripe to the next along the edge of the already-cleared center lane is assumed to incur zero distance cost.

---

### Definitions

Two quantities specific to this scenario:

- Number of stripes along the length:
    ```math
    N = \frac{L}{S}
    ```
- Remaining half-width on each side after clearing the center lane:
    ```math
    \Delta = \frac{W - S}{2}
    ```

---

### Step 1: Initial pass down the middle

A single pass is made along the center of the snowfield.

- Shoveling distance:
    ```math
    D_{\text{mid}} = L
    ```
- Walking-not-shoveling distance:
    ```math
    D^*_{\text{mid}} = 0
    ```
- Area swept:
    ```math
    A_{\text{mid}} = SL
    ```
- Volume moved:
    ```math
    V_{\text{mid}} = CSL
    ```

---

### Step 2: One side (left), entire length

At each stripe, snow is pushed from the edge of the center lane to the boundary over a distance $\Delta$, after which the shoveler walks back to the center lane without clearing any additional snow.

For one stripe on one side:

- Shoveling distance:
    ```math
    D_{\text{side,1}} = \Delta
    ```
- Walking-not-shoveling distance:
    ```math
    D^*_{\text{side,1}} = \Delta
    ```
- Area swept:
    ```math
    A_{\text{side,1}} = S\Delta
    ```
- Volume moved:
    ```math
    V_{\text{side,1}} = CS\Delta
    ```

Summed over all $N$ stripes on the left side:

- Shoveling distance:
    ```math
    D_{\text{left}} = N\Delta
    ```
- Walking-not-shoveling distance:
    ```math
    D^*_{\text{left}} = N\Delta
    ```
- Area swept:
    ```math
    A_{\text{left}} = NS\Delta = L\Delta
    ```
- Volume moved:
    ```math
    V_{\text{left}} = CL\Delta
    ```

---

### Step 3: Other side (right), entire length

The right side is symmetric to the left side:

```math
D_{\text{right}} = N\Delta,\quad
D^*_{\text{right}} = N\Delta,\quad
A_{\text{right}} = L\Delta,\quad
V_{\text{right}} = CL\Delta
```

---

### Analysis

#### Total distance traveled

##### Shoveling distance $D$

```math
\begin{aligned}
D &= D_{\text{mid}} + D_{\text{left}} + D_{\text{right}} \\
  &= L + 2N\Delta \\
  &= L + 2\left(\frac{L}{S}\right)\left(\frac{W-S}{2}\right) \\
  &= L + \frac{L}{S}(W-S) \\
  &= \frac{LW}{S}
\end{aligned}
```

##### Walking-not-shoveling distance $D^*$

```math
\begin{aligned}
D^* &= D^*_{\text{left}} + D^*_{\text{right}} \\
    &= 2N\Delta \\
    &= 2\left(\frac{L}{S}\right)\left(\frac{W-S}{2}\right) \\
    &= \frac{L}{S}(W-S)
\end{aligned}
```

#### Total volume moved

Total swept area:

```math
\begin{aligned}
A &= A_{\text{mid}} + A_{\text{left}} + A_{\text{right}} \\
  &= SL + L\Delta + L\Delta \\
  &= SL + 2L\left(\frac{W-S}{2}\right) \\
  &= SL + L(W-S) \\
  &= LW
\end{aligned}
```

Total volume moved:

```math
V = CA = CLW
```

---

### Inefficiency

The optimal snake-path total travel distance is:

```math
D_{\text{opt}} = \frac{LW}{S}
```

For this center-lane-then-outward method, total travel is:

```math
D + D^* = \frac{LW}{S} + \frac{L}{S}(W-S)
```

The ratio of total travel to the optimal path is:

```math
\frac{D + D^*}{D_{\text{opt}}}
= \frac{2W - S}{W}
= 2 - \frac{S}{W}
```

As $S \ll W$, the total distance traveled approaches twice the optimal value, with all inefficiency arising from walking that does not remove additional snow.

---

## Planned Extensions

This baseline ignores several real-world effects. Future sections can incrementally relax assumptions, for example:

- finite shovel capacity and overflow mechanics
- force penalty as pushed volume increases
- turning penalty and maneuver constraints
- constrained dumping boundaries (only some edges usable)
- non-constant depth $d(x,y)$ (gradients, drifts, piles)
- separating shovel path length from shoveler travel (drop shovel, reposition, etc.)

---

## Notation Summary

- $L$ = length of snowfield, $W$ = width of snowfield, with $L \ge W$
- $S$ = shovel width
- $d(x,y)$ = snow depth function
- $C$ = constant depth in base model
- $D$ = shoveling distance traveled along a path
- $D^*$ = walking-not-shoveling distance (repositioning without clearing snow)
- $A$ = swept area
- $V$ = moved volume

---
