---
title: "Discrete Mathematics 1 — Applications of Induction and Inductive Sets"
date: 2026-12-04
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - induction
  - inductive-sets
  - natural-numbers
  - set-theory
  - second-midterm
aliases:
  - "DM 12-04"
source: "Handwritten lecture notes, pages 1–6"
---

# Discrete Mathematics 1 — 4 December 2026

> [!abstract] Lecture outline
> Applications of ordinary induction to sums; inductive subsets of the real numbers; intersections of inductive sets; the natural numbers as the smallest inductive set; characterization of the natural numbers; induction with a different starting point.

Previous lecture: [[DM 2026-12-03 - Existential Proofs and Mathematical Induction]].

Notation: $\mathbb N=\{0,1,2,\ldots\}$. Source-page references refer to the numbered handwritten pages. Editorial completions and supplementary explanations are identified separately.

## 1. Applications of Mathematical Induction

*Source: pp. 1–3.*

Recall the practical formulation of induction from the previous lecture: let $P(n)$ be a formula with universe $\mathbb N$. If

1. $P(0)$ holds;
2. $(\forall n\in\mathbb N)(P(n)\Rightarrow P(n+1))$ holds;

then $(\forall n\in\mathbb N)P(n)$ holds.

### 1.1 Sum of natural numbers

*Source: p. 1.*

> [!example] Exercise
> Prove by induction that, for every $n\in\mathbb N$,
> $$
> \sum_{i=0}^{n}i=\frac{n(n+1)}{2}.
> $$

**Proof.** Let $P(n)$ denote the stated formula.

**(i) Base case.** For $n=0$,

$$
\sum_{i=0}^{0}i=0=\frac{0(0+1)}{2}.
$$

Hence $P(0)$ holds.

**(ii) Inductive step.** Let $n\in\mathbb N$ be arbitrary and assume that $P(n)$ holds, i.e.,

$$
\sum_{i=0}^{n}i=\frac{n(n+1)}{2}.
$$

We wish to prove $P(n+1)$:

$$
\sum_{i=0}^{n+1}i=\frac{(n+1)(n+2)}{2}.
$$

By the inductive hypothesis,

$$
\begin{aligned}
\sum_{i=0}^{n+1}i
&=\underbrace{\sum_{i=0}^{n}i}_{\text{inductive hypothesis}}+(n+1)\\
&=\frac{n(n+1)}{2}+(n+1)\\
&=\frac{(n+1)(n+2)}{2}.
\end{aligned}
$$

Thus $P(n+1)$ holds. By mathematical induction, the formula holds for all $n\in\mathbb N$. $\square$

### 1.2 Sum of squares

*Source: p. 2.*

> [!example] Exercise
> Prove by induction that, for every $n\in\mathbb N$,
> $$
> \sum_{i=0}^{n}i^2=\frac{n(n+1)(2n+1)}{6}.
> $$

**Proof.** Let $P(n)$ denote the stated formula.

**(i) Base case.** For $n=0$,

$$
\sum_{i=0}^{0}i^2=0^2=0=\frac{0(0+1)(2\cdot0+1)}{6}.
$$

Hence $P(0)$ holds.

**(ii) Inductive step.** Let $n\in\mathbb N$ be arbitrary and suppose that

$$
\sum_{i=0}^{n}i^2=\frac{n(n+1)(2n+1)}{6}.
$$

We wish to prove that

$$
\sum_{i=0}^{n+1}i^2=\frac{(n+1)(n+2)(2n+3)}{6}.
$$

By the inductive hypothesis,

$$
\begin{aligned}
\sum_{i=0}^{n+1}i^2
&=\sum_{i=0}^{n}i^2+(n+1)^2\\
&=\frac{n(n+1)(2n+1)}{6}+(n+1)^2\\
&=\frac{n+1}{6}\left[n(2n+1)+6(n+1)\right]\\
&=\frac{n+1}{6}(2n^2+7n+6)\\
&=\frac{(n+1)(n+2)(2n+3)}{6}.
\end{aligned}
$$

Thus $P(n+1)$ holds. By mathematical induction, the formula holds for all $n\in\mathbb N$. $\square$

### 1.3 Sum of odd natural numbers

*Source: p. 3 (the statement is slightly blurred).* 

> [!example] Exercise
> Prove that, for every $n\in\mathbb N$,
> $$
> \sum_{i=0}^{n}(2i+1)=(n+1)^2.
> $$

Only the exercise statement is recorded on the source page. The following solution is supplementary, not a transcription of a lecture proof.

> [!success]- Supplementary solution
> **Proof.** For $n=0$, the left-hand side is $1=(0+1)^2$.
>
> Let $n\in\mathbb N$ be arbitrary and assume that $\sum_{i=0}^{n}(2i+1)=(n+1)^2$. Then
> $$
> \begin{aligned}
> \sum_{i=0}^{n+1}(2i+1)
> &=\sum_{i=0}^{n}(2i+1)+2(n+1)+1\\
> &=(n+1)^2+2(n+1)+1\\
> &=(n+2)^2.
> \end{aligned}
> $$
> The result follows by induction. $\square$

## 2. Inductive Sets

*Source: p. 3.*

> [!definition] Inductive set
> A set $S\subseteq\mathbb R$ is said to be **inductive** if
>
> 1. $0\in S$;
> 2. $(\forall k\in\mathbb R)(k\in S\Rightarrow k+1\in S)$.

Equivalently, the second condition can be written as

$$
(\forall k\in S)(k+1\in S).
$$

An inductive set contains zero and is closed under the operation of adding one.

> [!note] Universe
> The lecture defines inductive sets as subsets of $\mathbb R$, not only as subsets of $\mathbb N$. The operation used here is $k\mapsto k+1$ on real numbers.

### 2.1 Examples and counterexamples

The examples in the lecture are:

- $X=\{x\in\mathbb R:x>0\}$ is not inductive, since $0\notin X$.
- $Y=\{x\in\mathbb R:x\geq0\}$ is inductive: $0\in Y$, and $x\geq0$ implies $x+1\geq0$.
- $\mathbb Z$ is inductive: $0\in\mathbb Z$, and $k\in\mathbb Z$ implies $k+1\in\mathbb Z$.
- $\mathbb N$ is inductive: $0\in\mathbb N$, and $k\in\mathbb N$ implies $k+1\in\mathbb N$.

### 2.2 Intersection of inductive sets

> [!theorem] Proposition
> The intersection of a nonempty family of inductive subsets of $\mathbb R$ is inductive.

**Proof.** Let $\mathcal F$ be a nonempty family of inductive subsets of $\mathbb R$, and put

$$
I:=\bigcap_{S\in\mathcal F}S.
$$

Since each $S\in\mathcal F$ is a subset of $\mathbb R$, so is $I$.

**(i)** Since each $S\in\mathcal F$ is inductive, $0\in S$ for every $S\in\mathcal F$. Thus

$$
0\in\bigcap_{S\in\mathcal F}S=I.
$$

**(ii)** Let $x\in I$. By definition of intersection,

$$
(\forall S\in\mathcal F)(x\in S).
$$

Since every $S\in\mathcal F$ is inductive,

$$
(\forall S\in\mathcal F)(x+1\in S).
$$

Hence $x+1\in I$.

Both conditions of the definition are satisfied. Therefore, $I$ is inductive. $\square$

> [!note] Editorial clarification
> The handwritten argument uses an intersection of inductive sets. The family notation and the nonempty-family assumption make the argument explicit. If the empty intersection is taken relative to $\mathbb R$, it equals $\mathbb R$, which is also inductive.

## 3. The Natural Numbers as the Smallest Inductive Set

*Source: pp. 3–4.*

Define the family of all inductive subsets of the real numbers by

$$
\mathcal I:=\{S\in\mathcal P(\mathbb R):S\text{ is inductive}\}.
$$

This family is nonempty because $\mathbb N\in\mathcal I$. Write

$$
I:=\bigcap_{S\in\mathcal I}S.
$$

By the preceding proposition, $I$ is inductive.

### 3.1 Observation 1 — First inclusion

By definition of intersection,

$$
(\forall S\in\mathcal I)(I\subseteq S).
$$

In particular, since $\mathbb N\in\mathcal I$,

$$
I\subseteq\mathbb N.
$$

This is the general property of intersections illustrated in the lecture by $A\cap B\subseteq A$ and $A\cap B\subseteq B$.

### 3.2 Observation 2 — Reverse inclusion

Pick an arbitrary inductive set $S\subseteq\mathbb R$. Since $0\in S$ and $S$ is closed under adding one, the lecture observes that

$$
0\in S,\quad1\in S,\quad2\in S,\quad\ldots
$$

and consequently $\mathbb N\subseteq S$.

> [!note] Rigorous completion of the lecture argument
> The ellipsis can be justified by the theoretical formulation of induction proved on 3 December. Let $X=S\cap\mathbb N$. Then $X\subseteq\mathbb N$, $0\in X$, and if $n\in X$, both $n+1\in S$ and $n+1\in\mathbb N$, so $n+1\in X$. The theoretical formulation of induction gives $X=\mathbb N$. Hence $\mathbb N\subseteq S$.

Since $S\in\mathcal I$ was arbitrary,

$$
(\forall S\in\mathcal I)(\mathbb N\subseteq S).
$$

Therefore,

$$
\mathbb N\subseteq\bigcap_{S\in\mathcal I}S=I.
$$

### 3.3 Observation 3 — Equality and minimality

By Observations 1 and 2, we have

$$
I\subseteq\mathbb N\subseteq I.
$$

By the double-inclusion principle,

$$
\boxed{\mathbb N=\bigcap_{S\in\mathcal I}S.}
$$

> [!theorem] The smallest inductive set
> $\mathbb N$ is the least inductive subset of $\mathbb R$ with respect to inclusion: it is inductive and is contained in every inductive subset of $\mathbb R$.

The lecture connects this fact to the theoretical formulation of induction:

$$
(X\subseteq\mathbb N\ \land\ X\text{ is inductive})\Rightarrow X=\mathbb N.
$$

Indeed, the minimality of $\mathbb N$ gives $\mathbb N\subseteq X$, and the hypothesis gives the reverse inclusion.

## 4. Set-Theoretic Characterization of Natural Numbers

*Source: p. 5.*

The preceding property characterizes the natural numbers: a real number is natural if and only if it is contained in every inductive subset of $\mathbb R$.

In symbols, for every $x\in\mathbb R$,

$$
\boxed{x\in\mathbb N\iff(\forall S\in\mathcal I)(x\in S).}
$$

Equivalently,

$$
\mathbb N=\{x\in\mathbb R:(\forall S\in\mathcal I)(x\in S)\}.
$$

> [!note] Characterization versus construction
> The lecture mentions that this property can be used to define natural numbers. In the present development, however, the existence of $\mathbb N$ and the theoretical formulation of induction have already been used. Thus the result is first established as a characterization. Using the intersection as a definition in a foundational construction would require specifying the ambient structure and its axioms independently.

## 5. Starting Induction Somewhere Else

*Source: pp. 5–6.*

The base case of an induction argument need not be $0$. The lecture introduces this generalization through an inequality that holds on a tail of $\mathbb N$.

> [!theorem] Shifted induction — explicit formulation (editorial completion)
> Let $k\in\mathbb N$, and let $P(n)$ be a formula defined for all natural numbers $n\geq k$. If
> 1. $P(k)$ holds;
> 2. $(\forall n\in\mathbb N)(n\geq k\Rightarrow(P(n)\Rightarrow P(n+1)))$ holds;
>
> then $(\forall n\in\mathbb N)(n\geq k\Rightarrow P(n))$ holds.

The source introduces the generalization and works the example below; a separate proof of this formulation is not recorded. See the supplementary section for its derivation.

### 5.1 Example — Exponential versus polynomial

> [!example] Exercise
> Prove that
> $$
> 2^n>n^3
> $$
> for every natural number $n\geq10$.

**Proof.** Let $P(n)$ denote the inequality $2^n>n^3$.

**(i) Base case.** For $n=10$,

$$
2^{10}=1024>1000=10^3.
$$

Hence $P(10)$ holds.

**(ii) Inductive step.** Fix an arbitrary natural number $n\geq10$ and assume that

$$
2^n>n^3.
$$

We wish to show $P(n+1)$, namely

$$
2^{n+1}>(n+1)^3.
$$

Using the inductive hypothesis and $n\geq10$, we obtain

$$
\begin{aligned}
2^{n+1}
&=2\cdot2^n\\
&=2^n+2^n\\
&>n^3+n^3\\
&=n^3+n\cdot n^2\\
&\geq n^3+10n^2\\
&=n^3+6n^2+3n^2+n^2\\
&\geq n^3+3n^2+3n+1\\
&=(n+1)^3.
\end{aligned}
$$

The penultimate inequality follows from $6n^2\geq3n$ and $n^2\geq1$ for $n\geq10$.

Thus $P(n+1)$ holds. By induction starting at $10$, the inequality holds for all natural numbers $n\geq10$. $\square$

> [!note] Why not start at zero?
> The lecture observes that $2^0>0^3$ is true, but the desired inequality does not hold throughout $\mathbb N$. More precisely, it holds at $n=0,1$, fails at each integer $2\leq n\leq9$, and holds for every $n\geq10$ by the proof above. A true base case alone is insufficient: the inductive implication must also be established over the entire intended range.

## 6. Supplementary Structural Connections

*The following material is supplementary, not additional recorded lecture content.*

### 6.1 Inductive sets and the principle of induction

The following two statements are equivalent, assuming the usual natural numbers and successor operation.

- **Theoretical induction:** every inductive subset of $\mathbb N$ equals $\mathbb N$.
- **Least inductive set property:** every inductive subset of $\mathbb R$ contains $\mathbb N$.

**Proof.** The forward implication is the argument of Section 3.2: intersect an arbitrary inductive subset of $\mathbb R$ with $\mathbb N$, then apply theoretical induction.

Conversely, let $X\subseteq\mathbb N$ be inductive. The least inductive set property gives $\mathbb N\subseteq X$. Since $X\subseteq\mathbb N$, double inclusion gives $X=\mathbb N$. $\square$

Notice that the least inductive set property concerns the order $\subseteq$ on subsets of $\mathbb R$, not the numerical order $\leq$ on $\mathbb R$.

### 6.2 Derivation of shifted induction

**Proof.** Assume the two hypotheses of shifted induction with starting point $k$. Define the formula

$$
Q(m):=P(k+m),\qquad m\in\mathbb N.
$$

The base case $P(k)$ gives $Q(0)$. For an arbitrary $m\in\mathbb N$, if $Q(m)$ holds, then $P(k+m)$ holds. Since $k+m\geq k$, the shifted inductive hypothesis on the implication yields $P(k+m+1)$, i.e., $Q(m+1)$.

By ordinary induction, $Q(m)$ holds for every $m\in\mathbb N$. Each natural number $n\geq k$ can be written as $n=k+m$ for some $m\in\mathbb N$. Hence $P(n)$ holds for every such $n$. $\square$

### 6.3 Exam-writing reminders

- When asked to show that a set is inductive, verify both defining conditions. To disprove inductivity, it suffices to show that one condition fails.
- When asked to prove that an intersection is inductive, establish membership of $0$ and closure under adding one separately.
- When asked to show that $\mathbb N$ is the smallest inductive set, establish its inductivity and its inclusion in every inductive set. When asked for the intersection equality, prove both inclusions.
- When using induction, specify the formula, base case, arbitrary index in the correct range, inductive hypothesis, inductive conclusion, and final application of induction.

These are revision suggestions, not announced examination questions.

## 7. Editorial Notes and Source Checks

- All six numbered pages are represented in their original order.
- Page 1: the original sum formula and its induction proof are retained. The arbitrary index and final application of induction are explicit.
- Page 2: the sum-of-squares proof follows the original factorization. The unclear intermediate denominator is normalized to the mathematically correct expression.
- Page 3: the slightly blurred exercise is read as $\sum_{i=0}^{n}(2i+1)=(n+1)^2$. Its proof is not recorded in the source, so a separate collapsed supplementary solution is provided. The inductive-set definition preserves the real-number universe. The examples and intersection argument are retained; family notation is made explicit.
- Page 4: the three observations are preserved. The step from $0,1,2,\ldots\in S$ to $\mathbb N\subseteq S$ is justified using the previously established theoretical formulation of induction rather than treating the ellipsis as a proof.
- Page 5: the natural-number characterization is distinguished from a foundational construction. The general shifted-induction statement is an editorial completion of the introduction. The observation about small values of $n$ in the inequality is corrected: $n=1$ also satisfies it, whereas $2\leq n\leq9$ do not.
- Page 6: the original inequality proof using $n\geq10$ and the decomposition of $10n^2$ is preserved. Crossed-out intermediate calculations are replaced with a consistent chain of inequalities.
- No new explicit Second Midterm announcement is identifiable in these pages. Strong induction is not included because it is not developed in the source.
