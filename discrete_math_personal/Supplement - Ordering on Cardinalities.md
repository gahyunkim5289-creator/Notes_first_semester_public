---
title: "Ordering on Cardinalities — Summary"
course: "Discrete Mathematics 1"
tags:
  - discrete-mathematics
  - cardinality
  - set-theory
  - order-relations
---

# Ordering on Cardinalities

A short supplementary note to the [lecture of 17 December 2026](DM%202026-12-17%20-%20Cardinal%20Ordering%20and%20Countable%20Sets.md), Sections 1–2.

## From sets to cardinals

For sets $X,Y$, define

$$
X\preceq Y\iff \exists f:X\to Y\text{ injective}.
$$

If $A\sim A'$ and $B\sim B'$ (equinumerosity), choose bijections $\theta:A\to A'$ and $\varphi:B\to B'$. An injection $f:A\to B$ gives an injection

$$
h=\varphi\circ f\circ\theta^{-1}:A'\to B'.
$$

Conversely, an injection $h:A'\to B'$ gives the injection $\varphi^{-1}\circ h\circ\theta:A\to B$. Hence $A\preceq B$ if and only if $A'\preceq B'$.

Therefore the relation

$$
|X|\leq |Y|\iff X\preceq Y
$$

is well-defined: it does not depend on the representative sets.

## Justification of the ordering

- **Reflexivity.** The identity map on $X$ is injective, so $|X|\leq |X|$.
- **Transitivity.** If $|X|\leq|Y|$ and $|Y|\leq|Z|$, compose the corresponding injections to obtain $|X|\leq|Z|$.
- **Antisymmetry.** If $|X|\leq|Y|$ and $|Y|\leq|X|$, then $|X|=|Y|$ by the **Schröder–Bernstein theorem**.

Thus $\leq$ is a partial ordering on cardinals.

Furthermore, the comparability of arbitrary cardinals follows from the **Axiom of Choice**:

$$
|X|\leq|Y|\quad\text{or}\quad |Y|\leq|X|.
$$

Consequently, under the Axiom of Choice, the ordering on cardinals is total.

> [!important] Key observation
> Reflexivity and transitivity follow directly from the properties of injections. Antisymmetry follows from the Schröder–Bernstein theorem, whereas total comparability follows from the Axiom of Choice. When explaining the ordering, state these justifications explicitly.

## Distinguishing the two relations

On sets themselves, $\preceq$ is a preorder, not a partial order: $\{0\}\preceq\{1\}$ and $\{1\}\preceq\{0\}$, although $\{0\}\ne\{1\}$.

On cardinals, mutual comparison implies equality of cardinalities, not necessarily equality of the representative sets. Schröder–Bernstein requires no Axiom of Choice; total comparability is a separate result.

[Back to the lecture notes](DM%202026-12-17%20-%20Cardinal%20Ordering%20and%20Countable%20Sets.md) · [Main page](https://gahyunkim5289-creator.github.io/Notes_first_semester_public/#dm)
