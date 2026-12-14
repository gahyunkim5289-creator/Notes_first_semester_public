---
title: "Discrete Mathematics 1 — Generalized Induction, Strong Induction and Cardinality"
date: 2026-12-10
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - induction
  - strong-induction
  - prime-factorization
  - cardinality
  - set-theory
  - second-midterm
aliases:
  - "DM 12-10"
source: "Handwritten lecture notes, pages 1–12"
---

# Discrete Mathematics 1 — 10 December 2026

> [!abstract] Lecture outline
> Induction with an arbitrary integer starting point; an inequality proved by induction; strong induction and its derivation from ordinary induction; the fundamental theorem of arithmetic; equinumerosity; finite and infinite sets; the beginning of the proof that finite cardinality is well-defined.

Previous lecture: [[DM 2026-12-04 - Applications of Induction and Inductive Sets]].

Notation: $\mathbb N=\{0,1,2,\ldots\}$. Source-page references refer to the numbered handwritten pages. Editorial completions are identified where necessary. The final proposition is not fully proved in the supplied lecture pages.

## 1. Induction with a Base Case Different from Zero

*Source: pp. 1–2.*

> [!important] Theorem — Generalized induction
> Let $a\in\mathbb Z$ and let $P(n)$ be a formula whose universe includes
> $$
> S:=\{n\in\mathbb Z:n\geq a\}.
> $$
> If
> 1. $P(a)$ holds;
> 2. $(\forall n\in S)(P(n)\Rightarrow P(n+1))$ holds;
>
> then $(\forall n\in S)P(n)$ holds.

**Proof.** For $n\in\mathbb N$, define the auxiliary formula

$$
Q(n):=P(n+a).
$$

In particular, $Q(0)=P(a)$, $Q(1)=P(a+1)$, and so forth. The strategy is to prove $Q(n)$ for every natural number using standard induction.

**(i) Base case.** By hypothesis (1), $P(a)$ holds. Therefore $Q(0)$ holds.

**(ii) Inductive step.** Let $n\in\mathbb N$ be arbitrary and suppose that $Q(n)$ holds, i.e., $P(n+a)$ holds.

Since $n+a\geq a$ and $n+a\in\mathbb Z$, we have $n+a\in S$. By hypothesis (2), $P(n+a+1)$ holds. Thus $Q(n+1)$ holds.

By ordinary induction,

$$
(\forall n\in\mathbb N)Q(n).
$$

Every $m\in S$ can be written as $m=n+a$ for some $n=m-a\in\mathbb N$. Consequently $P(m)=Q(n)$ holds, and hence

$$
(\forall m\in S)P(m).\qquad\square
$$

> [!note] Role of the auxiliary formula
> The translation of the variable makes the starting point $a$ correspond to $0$. The induction principle itself is unchanged.

## 2. Application: An Inequality

*Source: pp. 2–3.*

> [!example] Exercise
> Prove that
> $$
> n^{n+1}>(n+1)^n
> $$
> for every integer $n\geq 3$.

The inequality fails for $n=1,2$. At $n=0$, the expression is outside the chosen positive-integer formulation (and the right-hand side is $1^0=1$, so the inequality fails there as well).

**Proof.** Let $P(n)$ denote the stated inequality. For $n\geq3$, division by the positive number $n^n$ gives the equivalent formulation

$$
P(n)\iff \left(1+\frac1n\right)^n<n.
$$

**(i) Base case.** For $n=3$,

$$
3^4=81>64=4^3.
$$

Hence $P(3)$ holds.

**(ii) Inductive step.** Let $n\geq3$ be an arbitrary integer and assume $P(n)$, equivalently

$$
\left(1+\frac1n\right)^n<n.
$$

We wish to prove $P(n+1)$, namely

$$
(n+1)^{n+2}>(n+2)^{n+1},
$$

or, equivalently,

$$
\left(1+\frac1{n+1}\right)^{n+1}<n+1.
$$

Since $n+1>n>0$, we have $1/(n+1)<1/n$. Therefore,

$$
\begin{aligned}
\left(1+\frac1{n+1}\right)^{n+1}
&<\left(1+\frac1n\right)^{n+1}\\
&=\left(1+\frac1n\right)^n\left(1+\frac1n\right)\\
&<n\left(1+\frac1n\right)\quad\text{(inductive hypothesis)}\\
&=n+1.
\end{aligned}
$$

Thus $P(n+1)$ holds. By generalized induction, $P(n)$ holds for every integer $n\geq3$. $\square$

> [!note] Proof strategy
> Rewriting a statement in an equivalent form may make the inductive hypothesis easier to use. The equivalence here is valid because the denominator is strictly positive.

## 3. Strong Induction

*Source: pp. 3–4.*

Ordinary induction proves the next case using the immediately preceding case. Strong induction permits the use of any of the preceding cases, rather than only the immediately preceding one.

> [!important] Theorem — Strong induction
> Let $P(n)$ be a formula on $\mathbb N$. Suppose that
> 1. $P(0)$ holds;
> 2. for every $k\in\mathbb N$,
> $$
> [P(0)\land P(1)\land\cdots\land P(k)]\Rightarrow P(k+1).
> $$
> Then $(\forall n\in\mathbb N)P(n)$ holds.

The second hypothesis can also be written as

$$
(\forall k\in\mathbb N)\left[
\big((\forall i\in\mathbb N)(i\leq k\Rightarrow P(i))\big)
\Rightarrow P(k+1)\right].
$$

### 3.1 Proof from standard induction

**Proof.** Define the auxiliary formula

$$
Q(n):=P(0)\land P(1)\land\cdots\land P(n).
$$

Observe that

$$
Q(0)=P(0),\qquad Q(k+1)=Q(k)\land P(k+1).
$$

We prove $Q(n)$ for every $n\in\mathbb N$ by ordinary induction.

**(i) Base case.** By hypothesis (1), $P(0)$ holds. Thus $Q(0)$ holds.

**(ii) Inductive step.** Let $k\in\mathbb N$ be arbitrary and assume $Q(k)$ holds. By hypothesis (2),

$$
Q(k)\Rightarrow P(k+1).
$$

Since $Q(k)$ holds and $P(k+1)$ holds, their conjunction holds. Equivalently,

$$
Q(k)\Rightarrow[Q(k)\land P(k+1)]=Q(k+1).
$$

By ordinary induction, $Q(n)$ holds for every $n\in\mathbb N$. In particular, $P(n)$ holds for every $n\in\mathbb N$. $\square$

### 3.2 Logical equivalence used in the proof

*Source: p. 4. See also [[DM 2026-11-19 - Propositional Logic and Open Formulas]].*

> [!note] Propositional equivalence
> For statements $P$ and $Q$,
> $$
> (P\Rightarrow Q)\equiv(P\Rightarrow(P\land Q)).
> $$

**Proof (truth-value evaluation).** Fix an arbitrary truth assignment. Using the formulas for implication and conjunction,

$$
\begin{aligned}
T(P\Rightarrow(P\land Q))
&=1-T(P)+T(P)T(P\land Q)\\
&=1-T(P)+T(P)^2T(Q)\\
&=1-T(P)+T(P)T(Q)\\
&=T(P\Rightarrow Q).
\end{aligned}
$$

The third equality follows from $T(P)^2=T(P)$, since $T(P)\in\{0,1\}$. Since the truth assignment was arbitrary, the two statements are propositionally equivalent. $\square$

The notes also indicate the direct logical interpretation: under the assumption $P$, obtaining $Q$ is sufficient to obtain $P\land Q$; conversely, obtaining $P\land Q$ implies $Q$.

## 4. Fundamental Theorem of Arithmetic

*Source: pp. 5–7.*

> [!important] Theorem — Fundamental theorem of arithmetic
> Every natural number $N>1$ can be written as a product of primes, uniquely up to the order of the factors.

Two claims must be established: **existence** of a prime factorization and **uniqueness** up to permutation.

### 4.1 Proof by strong induction

Let $P(N)$ be the statement that $N$ has a prime factorization which is unique up to the order of the prime factors. We use strong induction starting at $N=2$.

**(i) Base case.** The number $2$ is prime. Its only prime factorization is the single factor $2$. Thus $P(2)$ holds.

**(ii) Strong inductive step.** Let $N>2$ and assume that $P(k)$ holds for every integer $k$ with $2\leq k<N$. We prove $P(N)$.

If $N$ is prime, its prime factorization consists of $N$ itself. Any product of two or more primes would make $N$ composite, so this factorization is unique.

Suppose therefore that $N$ is composite.

#### Existence

There exist integers $a,b$ such that

$$
N=ab,\qquad 1<a,b<N.
$$

By the strong inductive hypothesis, both $a$ and $b$ admit prime factorizations. Multiplying the two factorizations yields a prime factorization of $N$.

#### Uniqueness

Suppose that $N$ has two prime factorizations:

$$
N=\prod_{i=1}^{n}p_i=\prod_{j=1}^{m}q_j,
$$

where all $p_i$ and $q_j$ are prime. Since

$$
p_1\mid\prod_{j=1}^{m}q_j,
$$

Euclid's lemma implies that $p_1\mid q_j$ for some $j\in\{1,\ldots,m\}$.

> [!note] Euclid's lemma — recalled result
> If $p$ is prime and $p\mid ab$, then $p\mid a$ or $p\mid b$. Repeated application gives the corresponding result for any nonempty finite product.

Because $p_1$ and $q_j$ are both prime, $p_1=q_j$. Reordering the second factorization if necessary, assume $p_1=q_1$.

Cancel this common factor to obtain

$$
M:=\frac{N}{p_1}=\prod_{i=2}^{n}p_i=\prod_{j=2}^{m}q_j.
$$

Since $N$ is composite, $1<M<N$. By the strong inductive hypothesis applied to $M$, its two prime factorizations are identical up to the order of their factors.

Thus $p_2,\ldots,p_n$ and $q_2,\ldots,q_m$ agree up to permutation. Restoring the common factor $p_1=q_1$, the original factorizations also agree up to permutation; in particular, $n=m$.

Therefore $P(N)$ holds. By strong induction, every natural number $N>1$ admits a unique prime factorization up to the order of the factors. $\square$

> [!note] Why strong induction is useful here
> The factors $a,b$ and the quotient $N/p_1$ are smaller than $N$, but need not be equal to $N-1$. The hypothesis supplies the result for all relevant smaller integers.

## 5. Cardinality and Equinumerosity

*Source: p. 8.*

We now consider the problem of measuring sets: what is meant by the size of a set, and how can the sizes of infinite sets be compared? The central idea is to compare sets by means of functions, in particular bijections.

> [!definition] Equinumerosity — same cardinality
> Let $X$ and $Y$ be sets. We say that $X$ and $Y$ have the same cardinality, or are equinumerous, if there exists a bijection from $X$ to $Y$.
> $$
> |X|=|Y|\iff \exists f:X\to Y\text{ such that }f\text{ is bijective}.
> $$

At this stage, the notation $|X|=|Y|$ expresses the existence of a bijection. The numerical interpretation of finite cardinality is justified later.

## 6. Equinumerosity as an Equivalence Relation

*Source: pp. 9–10.*

> [!important] Proposition
> Equinumerosity is an equivalence relation on the collection of all sets.

Define the relation $\mathcal R$ by

$$
X\mathcal RY\iff |X|=|Y|.
$$

**Proof.** We verify reflexivity, symmetry and transitivity.

**(i) Reflexivity.** Let $X$ be a set. The identity function

$$
\operatorname{id}_X:X\to X,\qquad x\mapsto x
$$

is bijective. Therefore $|X|=|X|$, i.e., $X\mathcal RX$.

**(ii) Symmetry.** Suppose $X\mathcal RY$. Then there exists a bijection $f:X\to Y$. Since $f$ is bijective, it is invertible, and its inverse

$$
f^{-1}:Y\to X
$$

is also bijective. Hence $|Y|=|X|$, i.e., $Y\mathcal RX$.

**(iii) Transitivity.** Suppose $X\mathcal RY$ and $Y\mathcal RZ$. There exist bijections

$$
f:X\to Y,\qquad g:Y\to Z.
$$

Their composition

$$
h:=g\circ f:X\to Z
$$

is bijective, since the composition of two bijections is bijective. Therefore $|X|=|Z|$, i.e., $X\mathcal RZ$.

Thus equinumerosity is an equivalence relation. $\square$

### 6.1 Equivalence classes and cardinals

The lecture describes the induced classification of sets into equivalence classes, known informally as cardinals. Sets in the same class are precisely those which admit a bijection between them. Further details are deferred to later lectures.

> [!note] Foundational clarification (supplementary)
> The collection of all sets is a proper class in standard ZFC, not a set. Equinumerosity can be regarded as a class relation, and on any set-sized collection of sets it is an ordinary equivalence relation inducing a partition. The equivalence class of all sets equinumerous to a given nonempty set is generally a proper class. The lecture's description captures the classification by size, but does not require adopting these classes literally as set-valued cardinals.

## 7. Finite and Infinite Sets

*Source: p. 11.*

For $n\in\mathbb N$, write

$$
\ulcorner n\urcorner:=\{k\in\mathbb N:k<n\}.
$$

In particular,

$$
\ulcorner0\urcorner=\varnothing,\qquad
\ulcorner n\urcorner=\{0,1,\ldots,n-1\}\quad(n\geq1).
$$

> [!definition] Finite and infinite sets
> A set $X$ is finite if there exists $n\in\mathbb N$ and a bijection
> $$
> f:\ulcorner n\urcorner\to X.
> $$
> Equivalently, $|\ulcorner n\urcorner|=|X|$ for some $n\in\mathbb N$.
>
> A set $X$ is infinite if it is not finite, i.e., if there is no such bijection for any $n\in\mathbb N$.

> [!important] Existence versus uniqueness
> The definition of finiteness guarantees the existence of a natural number $n$ such that $\ulcorner n\urcorner$ and $X$ are equinumerous. It does not by itself guarantee the uniqueness of $n$.
>
> Before using $|X|=n$ as a well-defined numerical value, we must prove that two different natural numbers cannot represent the same finite cardinality.

## 8. Equinumerosity of Canonical Finite Sets

*Source: pp. 11–12.*

> [!important] Proposition
> For all $n,m\in\mathbb N$,
> $$
> |\ulcorner n\urcorner|=|\ulcorner m\urcorner|\iff n=m.
> $$

This is a universal biconditional statement. As in [[DM 2026-11-27 - Mathematical Proof Strategies]], the proof is divided into two implications.

### 8.1 Reverse implication

**Proof ($\Leftarrow$).** Suppose $n=m$. Then $\ulcorner n\urcorner=\ulcorner m\urcorner$. The identity function gives a bijection between these sets, so

$$
|\ulcorner n\urcorner|=|\ulcorner m\urcorner|.
$$

### 8.2 Forward implication — beginning of the proof

**Proof ($\Rightarrow$).** We use induction on $m$. Define

$$
P(m):=(\forall n\in\mathbb N)\left(
|\ulcorner n\urcorner|=|\ulcorner m\urcorner|\Rightarrow n=m
\right).
$$

**(i) Base case.** Let $m=0$. Suppose that

$$
|\ulcorner n\urcorner|=|\ulcorner0\urcorner|.
$$

> [!warning] End of the supplied lecture
> Page 12 ends at this equality. The lecturer's written argument has not yet finished the base case or started the inductive step. The proof is therefore intentionally left unfinished in the lecture-content section.

## 9. Supplementary Structural Connections

*The following explanations are added for study; they are not a transcription of the supplied pages.*

### 9.1 Two reductions to ordinary induction

In generalized induction, the auxiliary formula translates the argument:

$$
Q(n)=P(n+a).
$$

The map $t_a:\mathbb N\to S$ defined by $t_a(n)=n+a$ is a bijection with inverse $m\mapsto m-a$, and satisfies $t_a(n+1)=t_a(n)+1$. Thus it preserves the successor structure.

In strong induction, the auxiliary formula accumulates the preceding assertions:

$$
Q(n)=\bigwedge_{i=0}^{n}P(i).
$$

If $X_P=\{n\in\mathbb N:P(n)\}$, then the characteristic set of $Q$ is

$$
X_Q=\{n\in\mathbb N:\{0,1,\ldots,n\}\subseteq X_P\}.
$$

Both constructions enable ordinary induction to be applied to an auxiliary formula, but they serve different purposes: translating the starting point and retaining all preceding cases, respectively.

Strong induction also implies ordinary induction: if $P(k)\Rightarrow P(k+1)$ holds for every $k$, then the conjunction $P(0)\land\cdots\land P(k)$ implies $P(k)$ and hence $P(k+1)$. Together with $P(0)$, strong induction proves all cases. Thus the two principles are equivalent in the present setting.

### 9.2 Strong induction starting at an arbitrary integer

The arithmetic example uses strong induction starting at $2$, not at $0$. Its general formulation is as follows. For $a\in\mathbb Z$, suppose $P(a)$ holds and for every integer $k\geq a$,

$$
[P(a)\land P(a+1)\land\cdots\land P(k)]\Rightarrow P(k+1).
$$

Then $P(n)$ holds for every integer $n\geq a$. This follows by applying strong induction on $\mathbb N$ to $Q(n)=P(n+a)$.

### 9.3 The three operations underlying equinumerosity

| Property | Witness |
|---|---|
| Reflexivity | Identity function |
| Symmetry | Inverse of a bijection |
| Transitivity | Composition of bijections |

The argument uses properties of functions established earlier in the course. No assumption of finiteness is needed.

### 9.4 Completing only the base case of the final proposition

> [!note]- Optional editorial completion of the base case
> If $|\ulcorner n\urcorner|=|\ulcorner0\urcorner|$, there is a bijection from $\ulcorner n\urcorner$ to $\varnothing$. A function from a nonempty set to the empty set cannot exist, so $\ulcorner n\urcorner=\varnothing$. If $n>0$, then $0\in\ulcorner n\urcorner$, a contradiction. Hence $n=0$. This proves $P(0)$.
>
> The inductive step is not supplied here. The next lecture should be used to continue the proof.

### 9.5 Exam-oriented conceptual connections

These are study priorities inferred from the lecture, not explicit examination announcements.

- State generalized and strong induction precisely and derive them from ordinary induction.
- Explain the role of the two auxiliary formulas and distinguish the inductive hypotheses.
- Separate existence from uniqueness in the fundamental theorem of arithmetic; explain why strong induction is suitable.
- Define equinumerosity and verify each equivalence-relation property using an explicit bijection.
- Distinguish the definition of a finite set from the theorem ensuring that its numerical cardinality is unique.

## 10. Editorial Notes and Source Checks

- **Pages 1–2:** Standardized the bound variable in the generalized induction theorem and made the translation back to the original universe explicit.
- **Pages 2–3:** The equivalent inequality has denominator $(n+1)^{n+1}$ when proving the next case. The intermediate comparison using the inductive hypothesis must be strict, not an equality. The intended algebraic strategy is retained.
- **Page 3:** The handwritten strong-induction hypothesis appears to include $P(k+1)$ among the assumptions. This would make the implication tautological and would not suffice to prove the theorem. The corrected hypothesis ends at $P(k)$, as the auxiliary-formula proof on page 4 requires.
- **Page 4:** Made the last ordinary-induction conclusion and the truth-value quantification explicit. The direct logical interpretation at the bottom of the page is condensed because the handwritten reasoning is abbreviated.
- **Pages 5–7:** Explicitly stated uniqueness up to permutation, the prime hypothesis of Euclid's lemma, and the composite-case condition ensuring $N/p_1>1$. The final conclusion is restricted to integers greater than one. The lecture's strong-induction and cancellation argument is preserved.
- **Page 9:** Identity being bijective establishes equinumerosity, rather than the other way around. The proper-class qualification is supplementary, not part of the recorded lecture.
- **Page 10:** Standardized composition as $h=g\circ f$ (or $h(x)=g(f(x))$).
- **Page 11:** Used corner-bracket notation $\ulcorner n\urcorner$ for the canonical finite set, as the handwritten brackets appear to indicate. The case $n=0$ is explicitly included. The definition of infinite is the negation of existence of any finite representative, not the failure of one particular candidate bijection.
- **Page 12:** The induction predicate binds $n$ universally while $m$ remains the induction variable. The lecture ends during the base case; only a clearly separated optional completion of the base case is added. Neither the inductive step nor the subsequent finite-cardinality uniqueness corollary is attributed to this lecture.
- No new explicit examination announcement is visible in the supplied pages.
