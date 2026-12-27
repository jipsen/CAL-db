# Integral residuated lattices

Abbreviation: **IRL**

## Definition
An ***integral residuated lattice*** is a [residuated lattice](residuated_lattices.md) $\mathbf{L}=\langle L, \vee, \wedge, \cdot, 1, \backslash, /\rangle$ that is

***integral***:  $x\le 1$

### Morphisms
Let $\mathbf{A}$ and $\mathbf{B}$ be integal residuated lattices. A morphism from $\mathbf{A}$ to $\mathbf{B}$ is a function $h:A\rightarrow B$ that is a homomorphism: $h(x\vee y)=h(x)\vee h(y)$, $h(x\wedge y)=h(x)\wedge h(y)$, $h(x\cdot y)=h(x)\cdot h(y)$, $h(x\backslash
y)=h(x)\backslash h(y)$, $h(x/y)=h(x)/h(y)$, $h(1)=1$

## Examples
Example 1: The negative cone of any l-group, e.g., $\mathbb Z^-$

## Basic results


## Properties



|Property|Value|
|---|---|
|[Classtype](classtype.md)                        |variety  |
|[Equational theory](equational_theory.md)                |decidable |
|[Quasiequational theory](quasiequational_theory.md)           |decidable |
|[First-order theory](first-order_theory.md)               |undecidable |
|[Locally finite](locally_finite.md)                   |no  |
|[Residual size](residual_size.md)                    |unbounded  |
|[Congruence distributive](congruence_distributive.md)          |yes  |
|[Congruence modular](congruence_modular.md)               |yes  |
|[Congruence n-permutable](congruence_n-permutable.md)        |yes  |
|[Congruence regular](congruence_regular.md)               |no  |
|[Congruence $e$-regular](congruence_$e$-regular.md)           |yes  |
|[Congruence uniform](congruence_uniform.md)               |no  |
|[Congruence extension property](congruence_extension_property.md)    |no  |
|[Definable principal congruences](definable_principal_congruences.md)  |no  |
|[Equationally def. pr. cong.](equationally_def._pr._cong.md)      |no |
|[Amalgamation property](amalgamation_property.md)            | |
|[Strong amalgamation property](strong_amalgamation_property.md)     | |
|[Epimorphisms are surjective](epimorphisms_are_surjective.md)      | |

## Finite members

Number of members with $n$ elements, counted up to isomorphism.

| $n$ | members | SI | simple |
|--:|--:|--:|--:|
| 1 | 1 | 0 | 0 |
| 2 | 1 | 1 | 1 |
| 3 | 2 | 2 | 1 |
| 4 | 9 | 8 | 4 |
| 5 | 49 | 48 | 24 |
| 6 | 364 | — | — |

SI and simple counts exclude the trivial algebra.
A dash indicates that a count is not supplied here.
The SI and simple counts through order 5 are obtained
from the computationally verified catalogue in
Universal Algebra in Lean, version 0.14.1.

See [small residuated lattices](small_residuated_lattices.md)
for the catalogue, counting conventions and verification
methods.

## Subclasses
[commutative integral residuated lattices](commutative_integral_residuated_lattices.md)

[bounded integral residuated lattices](bounded_integral_residuated_lattices.md)


## Superclasses
[residuated lattices](residuated_lattices.md)

[integral lattice-ordered monoids](integral_lattice-ordered_monoids.md)


## References





