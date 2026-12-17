---
title: euclidean geometry
area: pure geometry
rigor: city
---

The village of Euclidean Geometry lies in the planes of pure geometry. The founder and first mayor of this village is Euclid, though back when the village was first founded it was simply called "geometry" as it was thought to be the only system. Nowadays, the people who live here are aware of several other geometric systems, but they choose to focus on "flat" problems, breaking them into 

- Points (locations) and Vectors (directions)
- Lines (location and direction) and Segments (location and location)
- Angles between lines

These elements (formalized in ~20 axioms) are the most basic building blocks of Euclidean Geometry, which makes it a field of pure geometry as there are no numbers involved. For example, given these two mugs of root beer:

![root_beer_geometry](../media/root_beer.svg)

As a field of pure geometry, locals can figure out "_when_ does the mug on the right have more root beer?". They cannot generally answer the question "how much more root beer?", because the answer requires a number which cannot be constructed out of any of our primitives.

The local economy of pure geometry revolves around tourism, where students often come to visit to learn the first bits of proof theory since it's more tangible than other fields, as well as hard engineering where the locals partner with [logisticians](./logic_zero_order.md) to build SAT solvers for Computer Aided Design (CAD) and Machining (CAM) programs.

This village has a large (but friendly) rivalry with the village of Cartesian Geometry across number theory range, where the primitives are assigned numeric representations, leading to analytic geometry.

## Other Types of Geometry

Modern day pure geometry has several systems, depending on the problem being modeled. None are seen as more or less "right" (or complete), and instead it's up to the mathematician to determine which one is appropriate:

**Euclidean Geometry** assumes that the surface we're doing geometry on is flat. This means that parallel lines never intersect, and given a line ($l$) and a point ($p$), there is only one line passing through $p$ parallel to $l$.

**Spherical Geometry** assumes that the surface we're doing geometry on is a sphere, which means that two parallel lines always intersect exactly twice (think about two lines of longitude that meet at the poles). This is super useful to anyone doing math over large distances on the earth, such as pilots.

**Hyperbolic Geometry** assumes that the surface we're doing geometry on is a cone, which means that given a line ($l$) and a point ($p$), there are many lines that are parallel to $l$ at $p$. This is mostly used in advanced mathematics.

Because these spaces differ by foundational assumption, there is no way to cleanly map between them, hence there is no definitive way to unwrap a globe onto a map.


---

<details markdown="1">
<summary><em>In <a href="/mapth/appendix/mathlib.html">Mathblib</a>...</em></summary>

Mathlib has a definition of euclidean geometry [over here](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Geometry/Euclidean/Basic.html). Note that the points/lines/etc are built from numbers, which really makes this more of an analytic (Cartesian) geometry. A lot of the geometric primitives are also defined elsewhere, as they are shared with other fields of geometry.

The implementation notes that `P` points and `V` vectors are defined as

```lean
[NormedAddCommGroup V] [InnerProductSpace ℝ V] [MetricSpace P] [NormedAddTorsor V P]
```

This is a fancy way of saying that `V` and `P` are any types that meet certain requirements:

- "[NormedAddCommGroup](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Group/Defs.html#NormedAddCommGroup) V" says that V must meet several properties. Notably
    - There is an addition function, that is
        - Associative
        - Commutative
    - There is a zero element, that is a left- and right- identity under addition, and a right-identity under subtraction
    - There is a "length" function that converts a V into a ℝ
    - There is a distance function that tells you "how different" two V's are
- "[InnerProductSpace](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/InnerProductSpace/Defs.html#InnerProductSpace) ℝ V" says that there is an inner (dot) product between V's that produces an ℝ
- "[MetricSpace](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/MetricSpace/Defs.html#MetricSpace) P" says that there is a distance function that tells you "how far apart" two P's are
- "[NormedAddTorsor](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Group/AddTorsor.html#NormedAddTorsor) V P" says that there is a way to obtain a "distance" between a V and a P as a ℝ

Together, this gives a formalization that lines up with the usual notion of `P`oints being locations, and `V`ectors being directions with magnitude. We can then construct the euclidean primitives here by defining

- Points as $P$
- Lines as a $P \times V$
- Angles in terms of $V \circ V$

The lack of choice for types is important, as consumers are free to represent points and vectors however they want, as long as they behave "nicely".

</details>
