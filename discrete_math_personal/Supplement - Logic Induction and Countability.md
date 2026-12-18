---
title: "Discrete Mathematics 1 — Second Midterm Supplement"
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - logic
  - induction
  - cardinality
  - set-theory
  - order-relations
  - countability
  - second-midterm
---

# Discrete Mathematics 1 — Second Midterm Supplement

A consolidated supplementary revision note accompanying the lectures of [19 November](DM%202026-11-19%20-%20Propositional%20Logic%20and%20Open%20Formulas.md), [26 November](DM%202026-11-26%20-%20Characteristic%20Sets%20Quantifiers%20and%20Proofs.md), [3 December](DM%202026-12-03%20-%20Existential%20Proofs%20and%20Mathematical%20Induction.md), [10 December](DM%202026-12-10%20-%20Strong%20Induction%20and%20Cardinality.md), [17 December](DM%202026-12-17%20-%20Cardinal%20Ordering%20and%20Countable%20Sets.md) and [18 December 2026](DM%202026-12-18%20-%20Countable%20Products%20and%20Cantors%20Theorem.md).

This supplement combines selected results and proof strategies for the Second Midterm. It is intended for revision alongside the full lecture notes, not as an exhaustive syllabus or a prediction of particular examination questions.

Throughout, $\mathbb N=\{0,1,2,\ldots\}$ and countable means finite or countably infinite. Write $T(P)$ for the truth value of a proposition or a formula evaluated at a specified assignment.

> [!important] Revision focus
> Be able to prove the logical De Morgan laws and justify their set-theoretic analogue; state the theoretical induction principle and derive its practical formulation; explain cardinal ordering and its justification; and prove that the integers are countably infinite by applying the countable-union theorem. These are revision priorities rather than a guarantee of examination content.

- [1. Logic](#1-logic)
- [2. Mathematical induction](#2-mathematical-induction)
- [3. Ordering on cardinalities](#3-ordering-on-cardinalities)
- [4. Countability](#4-countability)
- [5. Final revision checklist](#5-final-revision-checklist)

## 1. Logic

### De Morgan's laws

For arbitrary propositions $P,Q$,

$$
\neg(P\lor Q)\equiv\neg P\land\neg Q,
\qquad
\neg(P\land Q)\equiv\neg P\lor\neg Q.
$$

**Proof.** Write $p=T(P)$ and $q=T(Q)$ under an arbitrary truth assignment. Using

$$
T(\neg P)=1-p,\qquad T(P\land Q)=pq,\qquad T(P\lor Q)=p+q-pq,
$$

we obtain

$$
\begin{aligned}
T(\neg(P\lor Q))
&=1-p-q+pq\\
&=(1-p)(1-q)\\
&=T(\neg P\land\neg Q).
\end{aligned}
$$

Similarly,

$$
\begin{aligned}
T(\neg P\lor\neg Q)
&=(1-p)+(1-q)-(1-p)(1-q)\\
&=1-pq\\
&=T(\neg(P\land Q)).
\end{aligned}
$$

Since both equalities hold under every truth assignment, the corresponding propositions are logically equivalent.

Equivalently, both laws follow by comparing the indicated columns in the truth table:

| $P$ | $Q$ | $\neg(P\lor Q)$ | $\neg P\land\neg Q$ | $\neg(P\land Q)$ | $\neg P\lor\neg Q$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 |

### The set-theoretic analogue

Let $A,B\subseteq U$, where complements are taken relative to $U$. Then

$$
(A\cup B)^c=A^c\cap B^c,
\qquad
(A\cap B)^c=A^c\cup B^c.
$$

**Proof.** Let $x\in U$ be arbitrary, and write $P(x)$ for $x\in A$ and $Q(x)$ for $x\in B$. By the definitions of union, intersection and complement and the logical De Morgan laws,

$$
\begin{aligned}
x\in(A\cup B)^c
&\iff\neg(P(x)\lor Q(x))\\
&\iff\neg P(x)\land\neg Q(x)\\
&\iff x\in A^c\cap B^c,
\end{aligned}
$$

and

$$
\begin{aligned}
x\in(A\cap B)^c
&\iff\neg(P(x)\land Q(x))\\
&\iff\neg P(x)\lor\neg Q(x)\\
&\iff x\in A^c\cup B^c.
\end{aligned}
$$

As $x$ was arbitrary, equality of sets gives both identities.

> [!important] Key observation
> Negation corresponds to complement, conjunction to intersection, and disjunction to union. Logical equivalence under every truth assignment corresponds to equality of characteristic (truth) sets. The logical laws justify the set identities, not merely a resemblance of notation.

### Negation of quantifiers

For a formula $P(x)$ with universe $U$,

$$
\neg(\forall x\in U)P(x)\equiv(\exists x\in U)\neg P(x),
$$

$$
\neg(\exists x\in U)P(x)\equiv(\forall x\in U)\neg P(x).
$$

The first equivalence says that a universal statement fails precisely when there is a counterexample. The second says that an existential statement fails precisely when every element fails to satisfy the formula.

For a formula $R(x,y)$ over $X\times Y$, successive applications give

$$
\begin{aligned}
\neg(\forall x\in X)(\exists y\in Y)R(x,y)
&\equiv(\exists x\in X)\neg(\exists y\in Y)R(x,y)\\
&\equiv(\exists x\in X)(\forall y\in Y)\neg R(x,y).
\end{aligned}
$$

> [!important] Key observation
> Moving a negation through a quantifier switches $\forall$ and $\exists$. The order of the variables does not change.

## 2. Mathematical induction

### The theoretical formulation of the induction principle

A set $S\subseteq\mathbb R$ is inductive if $0\in S$ and $(\forall s\in S)(s+1\in S)$.

**Theorem.** Let $X$ be a set such that

1. $X\subseteq\mathbb N$;
2. $0\in X$;
3. $(\forall n\in\mathbb N)(n\in X\Rightarrow n+1\in X)$.

Then $X=\mathbb N$.

**Proof.** Suppose, for contradiction, that $X\ne\mathbb N$. Since $X\subseteq\mathbb N$, the set $Y=\mathbb N\setminus X$ is nonempty. By the well-ordering principle, let $a=\min Y$.

Since $0\in X$, we have $a\ne0$. Thus there exists $b\in\mathbb N$ such that $a=b+1$. As $b<a$, the minimality of $a$ implies $b\notin Y$, hence $b\in X$. By the third hypothesis, $b+1=a\in X$.

This contradicts $a\in Y$. Therefore $X=\mathbb N$.

### The practical formulation as a corollary

**Corollary.** Let $P(n)$ be a formula with universe $\mathbb N$. Suppose

$$
P(0)\quad\text{and}\quad
(\forall n\in\mathbb N)(P(n)\Rightarrow P(n+1)).
$$

Then $(\forall n\in\mathbb N)P(n)$.

**Proof.** Consider the characteristic set

$$
X_P=\{n\in\mathbb N:T(P(n))=1\}.
$$

By construction $X_P\subseteq\mathbb N$. Since $P(0)$ holds, $0\in X_P$. Moreover, for an arbitrary $n\in\mathbb N$,

$$
n\in X_P\Rightarrow P(n)\Rightarrow P(n+1)\Rightarrow n+1\in X_P.
$$

Thus $X_P$ is an inductive subset of $\mathbb N$. By the theoretical formulation of induction, $X_P=\mathbb N$. Hence, by definition of $X_P$,

$$
(\forall n\in\mathbb N)P(n).
$$

This proves the corollary.

### Distinguishing the two formulations

- **Theoretical formulation:** a statement about sets, membership and closure under successor. Every inductive subset of $\mathbb N$ equals $\mathbb N$.
- **Practical formulation:** a statement about formulas and quantifiers. Truth at zero and preservation of truth under successor imply truth for all natural numbers.

The characteristic set connects the two languages: $n\in X_P$ if and only if $P(n)$ holds. Conversely, to recover the theoretical formulation from the practical one, take $P(n)$ to be the formula $n\in X$; the hypotheses give $P(0)$ and the inductive implication, and the conclusion gives $\mathbb N\subseteq X$. Together with $X\subseteq\mathbb N$ this gives equality.

Induction proves universal statements indexed by the natural numbers. The starting element, successor operation and well-ordering of $\mathbb N$ explain why the method works: a least counterexample would have a smaller predecessor satisfying the formula.

### Standard and strong induction

Standard induction assumes $P(n)$ to establish $P(n+1)$. Strong induction assumes all $P(k)$ for $0\leq k\leq n$:

$$
\left[P(0)\land
(\forall n\in\mathbb N)
\left((\forall k\in\mathbb N)(k\leq n\Rightarrow P(k))
\Rightarrow P(n+1)\right)\right]
\Rightarrow(\forall n\in\mathbb N)P(n).
$$

Strong induction is equivalent to ordinary induction: apply ordinary induction to the formula $Q(n):=(\forall k\in\mathbb N)(k\leq n\Rightarrow P(k))$. The base hypothesis gives $Q(0)$. If $Q(n)$ holds, the strong inductive implication gives $P(n+1)$; together these give $Q(n+1)$. Ordinary induction yields $Q(n)$ for every $n$, hence $P(n)$ for every $n$. Conversely, assuming $P(k)$ for all $k\leq n$ in particular gives $P(n)$, so an ordinary inductive step is also a valid strong inductive step.

> [!important] Key observation
> When deriving the practical formulation, explicitly verify all three hypotheses of the theoretical formulation for $X_P$. Do not merely state that induction works, and do not use the practical formulation itself to prove this implication.

## 3. Ordering on cardinalities

### From sets to cardinals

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

### Justification of the ordering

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

### Distinguishing the two relations

On sets themselves, $\preceq$ is a preorder, not a partial order: $\{0\}\preceq\{1\}$ and $\{1\}\preceq\{0\}$, although $\{0\}\ne\{1\}$.

On cardinals, mutual comparison implies equality of cardinalities, not necessarily equality of the representative sets. Schröder–Bernstein requires no Axiom of Choice; total comparability is a separate result.

## 4. Countability

### Alternative proof of the countability of the integers

*Lecture of 18 December, Section 6. The lecturer drew attention to this alternative proof orally, according to the note-taker; the wording of that explanation was not recorded. The proof below follows the recorded mathematical argument.*

Recall the countable-union theorem (called Cantor's theorem for countable unions in the lecture): under the course's Choice assumptions, a union of a family of countable sets indexed by $\mathbb N$ is countable.

**Corollary.** $|\mathbb Z|=\aleph_0$.

**Alternative proof.** For every $n\in\mathbb N$, let $X_n=\{n,-n\}$. Since $|X_n|\leq2$, every $X_n$ is countable. Moreover,

$$
\mathbb Z=\bigcup_{n\in\mathbb N}X_n
=\bigcup_{n\in\mathbb N}\{n,-n\}.
$$

Indeed, each $X_n\subseteq\mathbb Z$. Conversely, if $z\in\mathbb Z$ then $|z|\in\mathbb N$ and $z\in X_{|z|}$, proving the reverse inclusion.

By the countable-union theorem,

$$
|\mathbb Z|\leq\aleph_0.
$$

On the other hand, $\mathbb N\subseteq\mathbb Z$ and the inclusion is injective, so

$$
\aleph_0=|\mathbb N|\leq|\mathbb Z|.
$$

By antisymmetry of cardinal comparison, $|\mathbb Z|=\aleph_0$.

### Relation to the original proof

In the first lecture proof, define $f:\mathbb N\to\mathbb Z$ by $f(n)=-n$. Since $f$ is injective, its corestriction to $f(\mathbb N)$ is bijective. Therefore $f(\mathbb N)$ is countable. The identity

$$
\mathbb Z=\mathbb N\cup f(\mathbb N)
$$

allows us to conclude that $\mathbb Z$ is countable by the finite-union case of the countable-union theorem. As $\mathbb N\subseteq\mathbb Z$, again $|\mathbb Z|=\aleph_0$.

Both proofs are valid. The alternative uses countably many finite sets directly; the original uses two countably infinite sets. The numbering of the corollary in the board's alternative-proof heading is inconsistent with its earlier numbering, so the result is identified here by its statement.

> [!important] Key observation
> To prove countability it suffices to obtain the upper bound $|\mathbb Z|\leq\aleph_0$. To prove countable *infinitude*, also give the lower bound. If a question specifically asks for an application of the countable-union theorem, make the family, its index set and the countability of every member explicit.

### Related application: finite Cartesian products

**Theorem.** The Cartesian product of any finite family of countable sets is countable.

For the two-factor case, let $A,B$ be countable. For each $b\in B$, the projection $(a,b)\mapsto a$ is a bijection from $A\times\{b\}$ onto $A$. Also,

$$
A\times B=\bigcup_{b\in B}(A\times\{b\}).
$$

Since the index set $B$ and every slice are countable, the countably indexed union theorem yields countability of $A\times B$. If $B$ is empty, the product is empty and hence countable.

Now let $P(n)$, for $n\geq1$, mean that the product of **any** $n$ countable sets is countable.

- **Base case:** $P(1)$ holds by the assumption on the single factor.
- **Inductive step:** assume $P(n)$ for arbitrary $n\geq1$, and take countable sets $A_1,\ldots,A_{n+1}$. Then $Y=\prod_{i=1}^{n}A_i$ is countable by $P(n)$. By the two-factor result, $Y\times A_{n+1}$ is countable. Grouping the first $n$ coordinates gives a bijection between $\prod_{i=1}^{n+1}A_i$ and $Y\times A_{n+1}$. Hence $P(n+1)$ holds.

By induction the theorem holds for all positive integers $n$. With the usual convention, the product of zero sets is a singleton, so that case is countable as well.

> [!important] Key observation
> The induction is on the number of factors, not on their cardinalities. The inductive predicate must quantify over every family of $n$ countable sets. This theorem concerns finite products, not arbitrary countably infinite products.

## 5. Final revision checklist

- [ ] State both De Morgan laws, prove them under arbitrary truth assignments, and explain the corresponding identities of sets.
- [ ] Negate a quantified formula, changing each quantifier crossed by the negation and keeping the order of variables.
- [ ] State the theoretical induction principle with all three hypotheses and reconstruct the least-counterexample proof.
- [ ] Derive the practical formulation using the characteristic set; explain the roles of the base case and the inductive implication, and distinguish ordinary from strong induction.
- [ ] Show why cardinal comparison is independent of representatives, prove reflexivity and transitivity, and identify the theorems responsible for antisymmetry and totality.
- [ ] Prove the countability of $\mathbb Z$ by both lecture arguments; establish both cardinal inequalities for countable infinitude.
- [ ] Establish the two-factor product result and formulate the inductive predicate for any finite number of factors.

When a question asks for several tasks (state, prove, explain, give an example, or prove an equivalence), address each separately. For an equivalence, justify both directions unless a chain of reversible equivalences already does so.

[Main page](https://gahyunkim5289-creator.github.io/Notes_first_semester_public/#dm)
