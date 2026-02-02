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

Later sections will revisit these scenarios under relaxed assumptions (overflow limits, force penalties, turning costs, non-constant depth, constrained dumping boundaries, etc.).

---

## Initial Assumptions

Let the snowfield be a rectangle of length $L$ and width $W$, with $L \ge W$.

- Snow field is a rectangle with a length $L$ and width $W$, where $L \ge W$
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

## Definitions

### Snowfield

A snowfield is described by a depth function:

$$
d(x, y), \quad x \in [0, W],\; y \in [0, L], \quad \text{with } L \ge W.
$$

### Shovel

- $S$ is the _width_ of the shovel (the width of the swept strip).
- We treat the shovel as sweeping a perfect rectangle of width $S$ along each straight segment.

---

## Base Depth Model (Constant Depth)

In the first two scenarios, we assume constant depth:

$$
d(x, y) = C \quad \text{for all } (x,y).
$$

So the total volume of snow in the field is:

$$
V_{\text{field}} = \int_0^W \int_0^L C \, dy\, dx = C L W.
$$

This value is a hard lower bound on volume moved if every unit of snow is moved exactly once and never re-moved.

---

## Path Geometry and Volume Moved on a Segment

For an axis-parallel segment:

- Horizontal segment from $(x_0, y_0)$ to $(x_1, y_0)$ has length:
    $$
    D = |x_1 - x_0|.
    $$
- Vertical segment from $(x_0, y_0)$ to $(x_0, y_1)$ has length:
    $$
    D = |y_1 - y_0|.
    $$

Given shovel width $S$ and constant depth $C$, a segment of length $D$ sweeps:

- area:
    $$
    A = D S,
    $$
- volume:
    $$
    V = A C = D S C.
    $$

---

## Scenario A: Optimal Clearing Path (Snake Pattern)

### Objective

We aim to minimize:

1. total distance traveled by the shoveler, and
2. total volume moved.

Because all snow must be removed, the total volume in the snowfield gives a lower bound:

$$
V_{\min} \ge C L W.
$$

Under the baseline assumptions, the lower bound is achievable when the shovel passes over each point exactly once (no overlap, no rework).

### Construction

A snake-like sweep achieves this:

- Start at any corner.
- Sweep a strip of width $S$ across the width $W$.
- Shift by $S$ in the $y$ direction.
- Sweep back across the width $W$.
- Repeat until the full length $L$ is covered.

Since $S \mid L$, the number of passes is:

$$
N = \frac{L}{S}.
$$

Each pass has length $W$, so the total distance is:

$$
D_{\text{opt}} = N \cdot W = \frac{L}{S} \, W = \frac{LW}{S}.
$$

### Per-pass accounting

For each pass:

- distance:
    $$
    D_{\text{pass}} = W,
    $$
- swept area:
    $$
    A_{\text{pass}} = S W,
    $$
- moved volume:
    $$
    V_{\text{pass}} = C S W.
    $$

Total volume moved across all passes:

$$
V_{\text{opt}} = N \cdot V_{\text{pass}}
= \frac{L}{S} \cdot (C S W)
= C L W,
$$

which matches the lower bound. So this pattern is optimal under the baseline assumptions.

---

## Scenario B: A Common but Inefficient Path (Center Lane Then Outward)

### Description

A common approach is:

1. Make a long path down the middle of the field (parallel to $L$).
2. Clear strips outward to one boundary on one side.
3. Return to the center line.
4. Repeat for the next strip, eventually working to the edge.
5. Do the same on the other side.

Intuition: this "feels organized" because you always return to a known reference line (the center), but returning to the center often adds distance without removing new snow.

### What makes it inefficient in this model

Under the baseline assumptions:

- returning to the center line can contribute distance with **zero additional cleared area**, depending on how the path is executed, and
- even when returning does clear a strip, the organization can force **extra travel** compared to the snake that never needs to traverse an already-cleared corridor.

### Quantifying the inefficiency (template)

Insert amazing analysis here.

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
- $D$ = distance traveled along a segment
- $A$ = swept area
- $V$ = moved volume

---
