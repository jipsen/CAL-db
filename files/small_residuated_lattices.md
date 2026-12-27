# Small residuated lattices

This page accompanies the entry on [residuated lattices](residuated_lattices.md).

## Scope and counting conventions

The catalogue contains residuated lattices of orders 1–5, up to isomorphism, in the signature consisting of join, meet, multiplication, the monoid identity, and the two residuals.

Multiplication need not be commutative, and the monoid identity need not be the greatest element. There are no additional named bounds or designated constants. Opposite algebras are counted separately unless they are isomorphic in this signature.

An algebra is counted as subdirectly irreducible (SI) if it is nontrivial and has a least nonzero congruence. A simple algebra has exactly two congruences. The one-element algebra is counted among all members, but not among SI or simple members.

## Enumeration

| Order | All | SI | Simple |
|--:|--:|--:|--:|
| 1 | 1 | 0 | 0 |
| 2 | 1 | 1 | 1 |
| 3 | 3 | 3 | 2 |
| 4 | 20 | 19 | 13 |
| 5 | 149 | 148 | 97 |
| Total | 174 | 171 | 113 |

The three entries excluded from the SI catalogue are RL1-001, RL4-005 and RL5-065. The first is trivial. The other two have distinct minimal nonzero congruences whose intersection is the identity congruence.

## Catalogues

The following files are from Universal Algebra in Lean, version 0.14.1.

- [Searchable HTML catalogue](https://github.com/jipsen/Universal-Algebra-in-Lean/blob/v0.14.1/Catalogue/RL-si.html) (download and open locally in a browser).
- [SI catalogue (CSV)](https://github.com/jipsen/Universal-Algebra-in-Lean/blob/v0.14.1/Catalogue/RL-si.csv).
- [SI catalogue (JSON)](https://github.com/jipsen/Universal-Algebra-in-Lean/blob/v0.14.1/Catalogue/RL-si.json).
- [Complete catalogue (JSON)](https://github.com/jipsen/Universal-Algebra-in-Lean/blob/v0.14.1/Catalogue/RL-all.json).

The universe of an algebra of order $n$ is labelled $0,\ldots,n-1$. Binary operation tables are flattened in row-major order, with the entry for $(i,j)$ at offset $ni+j$.

The catalogue includes the monoid identity, operation tables, congruence counts and, for SI algebras, the monolith.

## Subclass counts

The following counts are for SI members.

| Class | 2 | 3 | 4 | 5 | Total |
|---|--:|--:|--:|--:|--:|
| RL | 1 | 3 | 19 | 148 | 171 |
| Commutative | 1 | 3 | 15 | 99 | 118 |
| Integral | 1 | 2 | 8 | 48 | 59 |
| Distributive | 1 | 3 | 19 | 114 | 137 |
| Commutative integral | 1 | 2 | 6 | 25 | 34 |
| Commutative distributive | 1 | 3 | 15 | 69 | 88 |
| Idempotent | 1 | 2 | 7 | 31 | 41 |

The corresponding simple counts are:

| Class | 2 | 3 | 4 | 5 | Total |
|---|--:|--:|--:|--:|--:|
| RL | 1 | 2 | 13 | 97 | 113 |
| Commutative | 1 | 2 | 9 | 58 | 70 |
| Integral | 1 | 1 | 4 | 24 | 30 |
| Distributive | 1 | 2 | 13 | 68 | 84 |
| Commutative integral | 1 | 1 | 2 | 7 | 11 |
| Commutative distributive | 1 | 2 | 9 | 33 | 45 |

These subclasses overlap. Their counts are not additive.

For subvarieties in the same signature, congruences are unchanged, so SI and simplicity can be determined in the ambient variety of residuated lattices.

Adding named constants, as in FL-algebras, does not change the congruence lattice but can change the number of isomorphism types. Such expanded-signature counts are not included in these tables.

## Computational and formal verification

The enumeration uses finite lattice reducts and join-preserving multiplication translations. Associativity and the unit laws are imposed, and the residuals are computed from the adjunctions.

A separate Python verifier uses a different search procedure and checks the resulting labelled algebras against the relabelling orbits of the catalogue. It also checks congruences by testing set partitions.

The labelled counts with bottom and top fixed are 1, 1, 3, 39 and 870 for orders 1–5.

The Lean development proves general algebraic lemmas and checks the individual catalogue tables by evaluation, including the defining equations, congruence counts and subdirect irreducibility decisions.

The completeness of the enumeration and the removal of isomorphic duplicates are computationally verified. No formal Lean theorem of global exhaustion is claimed.

## Reproduction

See the [release documentation](https://github.com/jipsen/Universal-Algebra-in-Lean/tree/v0.14.1#residuated-lattices-through-order-five).

From the root of the released repository, using Python 3.10 or later and the pinned Lean toolchain, run:

    python3 tools/residuated.py
    python3 tools/verify_rl.py
    python3 tools/rl_view.py
    lake build
    lake env lean Optional/Audit.lean

## Reference

Peter Jipsen (2026). *Universal Algebra in Lean*, version 0.14.1.
Software, released December 26, 2026. Apache License 2.0.

[Release](https://github.com/jipsen/Universal-Algebra-in-Lean/releases/tag/v0.14.1) |
[Citation metadata](https://github.com/jipsen/Universal-Algebra-in-Lean/blob/v0.14.1/CITATION.cff).

## Related classes

- [Residuated lattices](residuated_lattices.md)
- [Commutative residuated lattices](commutative_residuated_lattices.md)
- [Integral residuated lattices](integral_residuated_lattices.md)
- [Distributive residuated lattices](distributive_residuated_lattices.md)
- [FL-algebras](fl-algebras.md)
