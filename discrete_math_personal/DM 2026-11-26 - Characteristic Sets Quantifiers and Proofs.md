---
title: "Discrete Mathematics 1 — Characteristic Sets, Quantifiers and Proofs"
date: 2026-11-26
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - set-theory
  - logic
  - quantifiers
  - proofs
  - second-midterm
aliases:
  - "DM 11-26"
source: "Handwritten lecture notes, pages 1–8"
---

# Discrete Mathematics 1 — 26 November 2026

> [!abstract] Lecture outline
> Characteristic sets; correspondence between propositional connectives and set operations; universal, existential and unique existential quantifiers; open and bound variables; order of quantifiers; negation of quantifiers and De Morgan's laws; introduction to mathematical proofs.

Previous lecture: [[DM 2026-11-19 - Propositional Logic and Open Formulas]].

## 1. Characteristic Sets

*Source: p. 1.*

> [!definition] Definition — Characteristic set
> Consider an open formula $P(x)$ in a variable $x$ with universe $U$. The set of elements of $U$ for which the formula holds is called its **characteristic set**:
> $$
> X_P:=\{x\in U:T(P(x))=1\}.
> $$

Equivalently, $X_P=\{x\in U:P(x)\}$, where the condition $P(x)$ means that the resulting statement is true.

### 1.1 Negation and complement

The characteristic set of $\neg P$ is

$$
\begin{aligned}
X_{\neg P}
&=\{x\in U:T(\neg P(x))=1\}\\
&=\{x\in U:1-T(P(x))=1\}\\
&=\{x\in U:T(P(x))=0\}\\
&=U\setminus X_P\\
&=X_P^c.
\end{aligned}
$$

Here the complement is taken relative to $U$.

> [!note] Correspondence
> Negation of a formula corresponds to taking the complement of its characteristic set:
> $$
> \boxed{X_{\neg P}=X_P^c.}
> $$
> This gives the intuition for a correspondence between propositional connectives and set operations.

The lecture diagram represents $X_P$ as a region inside $U$, with the region outside $X_P$ shaded.

### 1.2 Conjunction and intersection

Let $P(x)$ and $Q(x)$ be formulas with the same universe $U$, and define

$$
R(x):=P(x)\land Q(x).
$$

Using the truth-value equation for conjunction,

$$
T(R(x))=T(P(x))T(Q(x)).
$$

Since both factors belong to $\{0,1\}$, their product equals $1$ if and only if both factors equal $1$. Hence

$$
\begin{aligned}
X_R
&=\{x\in U:T(R(x))=1\}\\
&=\{x\in U:T(P(x))T(Q(x))=1\}\\
&=\{x\in U:T(P(x))=1,\ T(Q(x))=1\}\\
&=X_P\cap X_Q.
\end{aligned}
$$

Therefore,

$$
\boxed{X_{P\land Q}=X_P\cap X_Q.}
$$

## 2. Disjunction and Union

*Source: p. 2.*

Let

$$
R(x):=P(x)\lor Q(x).
$$

The truth-value equation for disjunction is

$$
T(R(x))=T(P(x))+T(Q(x))-T(P(x))T(Q(x)).
$$

Thus

$$
X_R=\{x\in U:T(P(x))+T(Q(x))-T(P(x))T(Q(x))=1\}.
$$

The expression on the right equals $1$ in exactly three cases:

| $T(P(x))$ | $T(Q(x))$ | Corresponding region |
| --- | --- | --- |
| 1 | 1 | $X_P\cap X_Q$ |
| 1 | 0 | $X_P\setminus X_Q$ |
| 0 | 1 | $X_Q\setminus X_P$ |

Consequently,

$$
\begin{aligned}
X_R
={}&\{x\in U:T(P(x))=T(Q(x))=1\}\\
&\cup\{x\in U:T(P(x))=1,\ T(Q(x))=0\}\\
&\cup\{x\in U:T(P(x))=0,\ T(Q(x))=1\}\\
={}&(X_P\cap X_Q)\cup(X_P\setminus X_Q)
\cup(X_Q\setminus X_P)\\
={}&X_P\cup X_Q.
\end{aligned}
$$

Therefore,

$$
\boxed{X_{P\lor Q}=X_P\cup X_Q.}
$$

The three regions in the derivation are pairwise disjoint; their union is $X_P\cup X_Q$.

## 3. Implication and Set Operations

*Source: p. 3.*

Let

$$
R(x):=P(x)\Rightarrow Q(x).
$$

Recall that

$$
\begin{aligned}
T(R(x))
&=1-T(P(x))+T(P(x))T(Q(x))\\
&=T(\neg P(x))+T(P(x)\land Q(x)).
\end{aligned}
$$

The two summands in the last expression cannot both equal $1$.

We obtain

$$
\begin{aligned}
X_R
&=\{x\in U:T(R(x))=1\}\\
&=\{x\in U:1-T(P(x))+T(P(x))T(Q(x))=1\}\\
&=\{x\in U:T(P(x))-T(P(x))T(Q(x))=0\}.
\end{aligned}
$$

The last equation holds for the following truth-value combinations:

| $T(P(x))$ | $T(Q(x))$ | Corresponding region |
| --- | --- | --- |
| 0 | 0 | $(X_P\cup X_Q)^c$ |
| 1 | 1 | $X_P\cap X_Q$ |
| 0 | 1 | $X_Q\setminus X_P$ |

Therefore,

$$
\begin{aligned}
X_R
={}&\{x\in U:T(P(x))=T(Q(x))=0\}\\
&\cup\{x\in U:T(P(x))=T(Q(x))=1\}\\
&\cup\{x\in U:T(P(x))=0,\ T(Q(x))=1\}\\
={}&(X_P\cup X_Q)^c\cup(X_P\cap X_Q)
\cup(X_Q\setminus X_P)\\
={}&(X_P\setminus X_Q)^c\\
={}&X_P^c\cup X_Q.
\end{aligned}
$$

Another equivalent expression, boxed in the handwritten notes, is

$$
X_R=X_P^c\cup(X_P\cap X_Q).
$$

Indeed,

$$
X_P^c\cup(X_P\cap X_Q)
=(X_P^c\cup X_P)\cap(X_P^c\cup X_Q)
=X_P^c\cup X_Q.
$$

Thus

$$
\boxed{X_{P\Rightarrow Q}=(X_P\setminus X_Q)^c
=X_P^c\cup X_Q.}
$$

This corresponds to the logical equivalences

$$
\begin{aligned}
(P\Rightarrow Q)&\equiv(\neg P\lor Q),\\
(P\Rightarrow Q)&\equiv(\neg P\lor(P\land Q)).
\end{aligned}
$$

> [!summary] Connectives and characteristic sets
>
> | Logical connective | Set operation |
> | --- | --- |
> | $\neg P$ | $X_P^c$ |
> | $P\land Q$ | $X_P\cap X_Q$ |
> | $P\lor Q$ | $X_P\cup X_Q$ |
> | $P\Rightarrow Q$ | $X_P^c\cup X_Q$ |
>
> All complements are relative to the common universe $U$.

## 4. Quantifiers

*Source: pp. 4–5.*

Consider an open formula $P(x)$ with universe $U$, and let $X\subseteq U$.

The elements of $X$ can be separated into two disjoint regions according to the truth value of $P(x)$:

$$
X=(X\cap X_P)\cup(X\cap X_P^c).
$$

The first region contains the elements satisfying $P$; the second contains those not satisfying $P$. Either region may be empty.

The lecture introduces three quantifiers:

$$
\forall,\qquad \exists,\qquad \exists!.
$$

### 4.1 Universal quantifier

> [!definition] Definition — Universal quantifier
> We write
> $$
> (\forall x\in X)\,P(x)
> $$
> and say that this statement holds if $P(a)$ holds for every $a\in X$.

In terms of characteristic sets,

$$
\boxed{
(\forall x\in X)\,P(x)
\iff X\subseteq X_P
\iff X\cap X_P=X.
}
$$

### 4.2 Existential quantifier

> [!definition] Definition — Existential quantifier
> We write
> $$
> (\exists x\in X)\,P(x)
> $$
> if there is some $a\in X$ such that $P(a)$ holds.

In terms of characteristic sets,

$$
\boxed{
(\exists x\in X)\,P(x)
\iff X\cap X_P\neq\varnothing.
}
$$

The lecture diagram represents $X$ and $X_P$ as two overlapping regions, with their intersection shaded.

### 4.3 Unique existential quantifier

> [!definition] Definition — Unique existence
> We write
> $$
> (\exists! x\in X)\,P(x)
> $$
> if there is exactly one element of $X$ for which $P$ is true.

In terms of characteristic sets,

$$
\boxed{
(\exists! x\in X)\,P(x)
\iff X\cap X_P=\{a\}\text{ for some }a\in X.
}
$$

Equivalently, $|X\cap X_P|=1$.

## 5. Open and Bound Variables

*Source: p. 5.*

> [!definition] Definition — Open variable and bound variable
> An **open variable** (also called a free variable) is a variable whose occurrence is not governed by a quantifier. Otherwise, that occurrence is **bound** (quantified).

Examples recorded in the lecture:

| Formula | Bound variables | Open variables |
| --- | --- | --- |
| $P(x)$ | None | $x$ |
| $(\forall x)P(x)$ | $x$ | None |
| $(\exists x)P(x)$ | $x$ | None |
| $(\forall x)Q(x,y)$ | $x$ | $y$ |
| $(\exists y)Q(x,y)$ | $y$ | $x$ |

The table makes the variables in the recorded examples explicit.

> [!note] Precision
> Strictly speaking, free and bound describe occurrences of variables relative to the scope of quantifiers. Quantifying only one variable of a formula with several free variables does not necessarily produce a closed statement.

## 6. Order of Quantifiers

*Source: pp. 5–6.*

The order of quantifiers can make a difference in a combined statement. In general,

$$
[(\forall x\in X)(\exists y\in Y)P(x,y)]
\not\equiv
[(\exists y\in Y)(\forall x\in X)P(x,y)].
$$

The first statement allows the choice of $y$ to depend on $x$. The second requires a single $y$ that works for every $x$.

### 6.1 Example — A parabola

Consider the formula $y=x^2$ with $x,y\in\mathbb R$.

**First statement:**

$$
(\forall x\in\mathbb R)(\exists y\in\mathbb R)(y=x^2).
$$

This is true. Given any $x\in\mathbb R$, choose $y=x^2$.

Different values $x_1,x_2,x_3,\ldots$ can have corresponding values $y_1,y_2,y_3,\ldots$, giving pairs

$$
(x_1,y_1),\ (x_2,y_2),\ (x_3,y_3),\ldots.
$$

These pairs lie on the parabola $y=x^2$.

**Second statement:**

$$
(\exists y\in\mathbb R)(\forall x\in\mathbb R)(y=x^2).
$$

This is false. A single fixed $y$ would have to work for every $x$.

For example, substituting $x=0$ forces $y=0$, whereas substituting $x=1$ forces $y=1$. No such real number $y$ exists.

### 6.2 Example — Multiplicative identity

$$
(\exists y\in\mathbb R)(\forall x\in\mathbb R)(yx=xy=x).
$$

This statement is true: choose $y=1$.

The corresponding pairs have the form

$$
(x_1,1),\ (x_2,1),\ (x_3,1),\ldots.
$$

### 6.3 Example — Additive identity

$$
(\exists y\in\mathbb R)(\forall x\in\mathbb R)(x+y=y+x=x).
$$

This statement is true: choose $y=0$.

The corresponding pairs have the form

$$
(x_1,0),\ (x_2,0),\ (x_3,0),\ldots.
$$

These two examples show that an existential quantifier preceding a universal quantifier can also yield a true statement. Its validity depends on the formula in question.

## 7. Negation of Quantifiers

*Source: p. 6.*

> [!theorem] De Morgan's laws for quantifiers
> $$
> \neg[(\forall x\in X)P(x)]
> \equiv[(\exists x\in X)\neg P(x)]
> $$
> $$
> \neg[(\exists x\in X)P(x)]
> \equiv[(\forall x\in X)\neg P(x)].
> $$

The lecture relates these equivalences to the De Morgan laws for propositional statements:

$$
\begin{aligned}
\neg(P\land Q)&\equiv\neg P\lor\neg Q,\\
\neg(P\lor Q)&\equiv\neg P\land\neg Q.
\end{aligned}
$$

### 7.1 Homework — The two-element case

> [!question] Lecture homework
> Assume that the universe of quantification is $X=\{a_1,a_2\}$. Verify the correspondence between De Morgan's laws for quantifiers and De Morgan's laws for propositional statements.

> [!example]- Solution (added, not transcribed from the lecture)
> For $X=\{a_1,a_2\}$,
> $$
> (\forall x\in X)P(x)\equiv P(a_1)\land P(a_2)
> $$
> and
> $$
> (\exists x\in X)P(x)\equiv P(a_1)\lor P(a_2).
> $$
> Negating the first statement gives
> $$
> \begin{aligned}
> \neg[(\forall x\in X)P(x)]
> &\equiv\neg[P(a_1)\land P(a_2)]\\
> &\equiv\neg P(a_1)\lor\neg P(a_2)\\
> &\equiv(\exists x\in X)\neg P(x).
> \end{aligned}
> $$
> Negating the second statement gives
> $$
> \begin{aligned}
> \neg[(\exists x\in X)P(x)]
> &\equiv\neg[P(a_1)\lor P(a_2)]\\
> &\equiv\neg P(a_1)\land\neg P(a_2)\\
> &\equiv(\forall x\in X)\neg P(x).
> \end{aligned}
> $$
> This verifies the required analogy for the two-element universe. $\square$

## 8. Proofs — Recall from Logic

*Source: p. 7.*

Before introducing proofs, the lecture recalls the following material.

### 8.1 Formulas and variables

A formula (or open statement) is a mathematical expression involving variables with specified universes, such that substituting admissible values for all its free variables yields a mathematical statement.

Free variables can be bound by introducing quantifiers. A formula with no free variables is a closed statement.

### 8.2 Useful logical equivalences

The lecture recalls the following equivalences as useful for the subsequent study of proofs:

$$
\begin{aligned}
\neg(\neg P)&\equiv P,\\
\neg(P\lor Q)&\equiv\neg P\land\neg Q,\\
\neg(P\land Q)&\equiv\neg P\lor\neg Q,\\
(P\Rightarrow Q)&\equiv(\neg Q\Rightarrow\neg P),\\
(P\Rightarrow Q)&\equiv(\neg P\lor Q).
\end{aligned}
$$

## 9. Introduction to Mathematical Proofs

*Source: p. 8.*

A primary activity of mathematical research is to establish mathematical claims and results by means of logical deduction.

The lecture introduces the terminology:

- Theorems
- Propositions
- Corollaries
- Lemmas
- Axioms
- Conjectures

> [!note] End of recorded lecture
> The handwritten notes introduce these terms but do not yet develop specific proof strategies or define each term individually. Direct proof, proof by contraposition and proof by contradiction are therefore not presented here as material from this date.

## 10. Supplementary Structural Connections

*Added clarification and study material; not a transcription of the lecture.*

### 10.1 Truth-value evaluation as a characteristic function

For a fixed universe $U$ and an interpreted formula $P(x)$, define

$$
\chi_P:U\to\{0,1\},\qquad \chi_P(x):=T(P(x)).
$$

Then

$$
X_P=\chi_P^{-1}(\{1\}),\qquad X_P^c=\chi_P^{-1}(\{0\}).
$$

Thus $\chi_P$ is the characteristic (indicator) function of the characteristic set $X_P$.

### 10.2 Set-theoretic interpretation of quantifier negation

The laws in Section 7 also follow directly from the characteristic-set interpretation, for arbitrary $X\subseteq U$.

**First law.**

$$
\begin{aligned}
\neg[(\forall x\in X)P(x)]
&\iff X\not\subseteq X_P\\
&\iff X\setminus X_P\neq\varnothing\\
&\iff X\cap X_{\neg P}\neq\varnothing\\
&\iff(\exists x\in X)\neg P(x).
\end{aligned}
$$

**Second law.**

$$
\begin{aligned}
\neg[(\exists x\in X)P(x)]
&\iff X\cap X_P=\varnothing\\
&\iff X\subseteq X_P^c\\
&\iff X\subseteq X_{\neg P}\\
&\iff(\forall x\in X)\neg P(x).
\end{aligned}
$$

These arguments do not require $X$ to be finite.

### 10.3 Implication as inclusion

For formulas $P(x)$ and $Q(x)$ with a common universe $U$,

$$
\begin{aligned}
(\forall x\in U)(P(x)\Rightarrow Q(x))
&\iff X_{P\Rightarrow Q}=U\\
&\iff X_P^c\cup X_Q=U\\
&\iff X_P\subseteq X_Q.
\end{aligned}
$$

Similarly,

$$
(\forall x\in U)(P(x)\Leftrightarrow Q(x))
\iff X_P=X_Q.
$$

This describes equivalence over the fixed interpreted universe $U$; it does not by itself establish propositional equivalence under every possible truth assignment.

### 10.4 Quantifier order through a relation

Let $R=\{(x,y)\in X\times Y:P(x,y)\}$, and for each $x\in X$ define $R_x=\{y\in Y:(x,y)\in R\}$.

$$
\begin{aligned}
(\forall x\in X)(\exists y\in Y)P(x,y)
&\iff(\forall x\in X)(R_x\neq\varnothing),\\
(\exists y\in Y)(\forall x\in X)P(x,y)
&\iff\bigcap_{x\in X}R_x\neq\varnothing.
\end{aligned}
$$

For the second equivalence, the intersection is understood relative to $Y$ (and equals $Y$ if $X=\varnothing$).

The second statement implies the first, but the converse does not hold in general, as the parabola example demonstrates.

### 10.5 Compact revision table

| Logical statement | Set-theoretic condition |
| --- | --- |
| $(\forall x\in X)P(x)$ | $X\subseteq X_P$ |
| $(\exists x\in X)P(x)$ | $X\cap X_P\neq\varnothing$ |
| $(\exists!x\in X)P(x)$ | $|X\cap X_P|=1$ |
| $(\forall x\in X)\neg P(x)$ | $X\cap X_P=\varnothing$ |
| $(\exists x\in X)\neg P(x)$ | $X\setminus X_P\neq\varnothing$ |
| $(\forall x\in U)(P(x)\Rightarrow Q(x))$ | $X_P\subseteq X_Q$ |

## 11. Editorial Notes and Source Checks

- All eight handwritten pages are represented in Sections 1–9, in their original order.
- Page 3: the intermediate line appears to read $X_{\neg P}\cup X_P$, which would equal $U$ and is not the characteristic set of implication in general. It has been corrected to $X_{\neg P}\cup X_Q$. The boxed expression $X_{\neg P}\cup(X_P\cap X_Q)$ is retained and justified.
- Page 4: the separation of $X$ into true and false regions is written as a disjoint decomposition. Either region can be empty, so this need not be a partition into two nonempty blocks.
- Page 5: the notation for exchanging mixed quantifiers is written as non-equivalence **in general**, not as a claim that the two statements always have distinct truth values.
- Pages 5 and 7: free and bound variables are clarified in terms of scope, and a statement is closed only when no free variables remain.
- Page 6: the sideways photograph was read after rotation. The multiplicative and additive identity examples are retained, and the homework solution is separately marked as added material.
- Page 8: the introductory list of mathematical terminology is retained without inventing subsequent lecture content.
- Algebraic transitions and brief justifications omitted in the handwritten notes are supplied where needed; Section 10 is explicitly supplementary.
- No new explicit Second Midterm prediction is attributed to the lecturer on the basis of these eight pages. The homework on page 6 is recorded as homework, not as a confirmed examination question.
