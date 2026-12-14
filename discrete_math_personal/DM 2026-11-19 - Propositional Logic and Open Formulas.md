---
title: "Discrete Mathematics 1 — Propositional Logic and Open Formulas"
date: 2026-11-19
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - propositional-logic
  - set-theory
  - second-midterm
aliases:
  - "DM 11-19"
source: "Handwritten lecture notes, pages 1–11"
---

# Discrete Mathematics 1 — 19 November 2026

> [!abstract] Lecture outline
> Logical connectives; atomic, well-formed and compound statements; truth-value evaluation; propositional equivalence as an equivalence relation; contraposition; double negation; De Morgan's laws and their set-theoretic analogue; converse and biconditional; necessary and sufficient conditions; open formulas and substitution.

> [!important] Second Midterm — explicit lecture indication
> On page 8, the lecturer assigned De Morgan's laws for logical statements and the proof of their analogy with set operations, indicating that this material would appear on the Second Midterm (as confirmed by the note-taker). See [[#7. De Morgan's Laws — Homework and Second Midterm]]. This does not establish the exact wording of the examination question.

## 1. Logical Connectives

*Source: p. 1.*

A mathematical statement has a truth value of either $0$ (false) or $1$ (true). Write $T(P)$ for the truth value of a statement $P$ under the given truth assignment.

$$
T:\{\text{statements}\}\longrightarrow\{0,1\}.
$$

The truth values of compound statements can be computed algebraically as follows.

| Connective | Name | Truth-value equation |
| --- | --- | --- |
| $\land$ | Conjunction | $T(P\land Q)=T(P)T(Q)$ |
| $\lor$ | Disjunction | $T(P\lor Q)=T(P)+T(Q)-T(P)T(Q)$ |
| $\neg$ | Negation | $T(\neg P)=1-T(P)$ |
| $\Rightarrow$ | Implication | $T(P\Rightarrow Q)=1-T(P)+T(P)T(Q)$ |

> [!note] Arithmetic of truth values
> For any statement $P$, $T(P)\in\{0,1\}$, so $T(P)^2=T(P)$. This identity is used explicitly in the distributive-law proof in Section 3.

## 2. Atomic, Well-Formed and Compound Statements

*Source: pp. 1–2.*

### 2.1 Atomic statement

> [!definition] Definition — Atomic statement
> An **atomic statement** is a statement without explicit logical connectives. We use capital letters $P,Q,R,S,\ldots$ to refer to atomic statements.

### 2.2 Well-formed statement

> [!definition] Definition — Well-formed statement
> Well-formed statements are defined recursively as follows:
>
> 1. Every atomic statement is well-formed.
> 2. If $P$ and $Q$ are well-formed statements, then the following statements are also well-formed:
>    $$
>    \neg P,\qquad P\Rightarrow Q,\qquad P\lor Q,\qquad P\land Q.
>    $$

Expressions with connectives arranged inconsistently, such as a disjunction with a missing operand or $R\land\Rightarrow PQ$, are not well-formed.

> [!note] Precision of the recursive definition
> The lecture lists the base and recursive construction rules. Formally, the set of well-formed statements is the smallest set containing the atomic statements and closed under these rules, with parentheses used to remove ambiguity. This is a clarification of the recorded definition, not an additional lecture topic.

### 2.3 Compound statement

> [!definition] Definition — Compound statement
> A **compound statement** is a well-formed statement composed of atomic statements and logical connectives, with at least one connective.

Examples: $P\Rightarrow Q$, $\neg P$, $P\lor Q$.

### 2.4 Truth table for implication

The truth-value equation

$$
T(P\Rightarrow Q)=1-T(P)+T(P)T(Q)
$$

can be visualized through its truth table.

| $P$ | $Q$ | $P\Rightarrow Q$ |
| --- | --- | --- |
| 1 | 1 | 1 |
| 1 | 0 | 0 |
| 0 | 1 | 1 |
| 0 | 0 | 1 |

The implication is false exactly when $P$ is true and $Q$ is false.

### 2.5 Example — Divisibility and implication

*Source: p. 3.*

Let $x\in\mathbb N$. Consider the statement:

> If $6$ divides $x$, then $x$ is even.

Let $P$ denote $6\mid x$ and $Q$ denote $2\mid x$. The statement has the form $P\Rightarrow Q$.

**Proof.** Suppose $6\mid x$. Then there exists $\ell\in\mathbb Z$ such that

$$
x=6\ell=2(3\ell).
$$

Hence $2\mid x$, so $x$ is even. $\square$

## 3. Truth-Value Evaluation and Distributivity

*Source: pp. 3–5.*

### 3.1 Truth table for $(P\lor Q)\land R$

| $P$ | $Q$ | $R$ | $P\lor Q$ | $(P\lor Q)\land R$ |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 |

*The handwritten table records the first four rows; the remaining four are supplied here to complete it.*

### 3.2 Distributive law — Algebraic proof

> [!theorem] Proposition — Distributivity
> $$
> (P\lor Q)\land R\equiv(P\land R)\lor(Q\land R).
> $$

**Proof.** Fix an arbitrary truth assignment to the atomic statements involved. By the truth-value equations for conjunction and disjunction,

$$
\begin{aligned}
T((P\lor Q)\land R)
&=T(P\lor Q)T(R)\\
&=T(R)\big(T(P)+T(Q)-T(P)T(Q)\big).
\end{aligned}
$$

On the other hand,

$$
\begin{aligned}
&T((P\land R)\lor(Q\land R))\\
&=T(P\land R)+T(Q\land R)\\
&\qquad-T(P\land R)T(Q\land R)\\
&=T(P)T(R)+T(Q)T(R)\\
&\qquad-T(P)T(Q)T(R)^2.
\end{aligned}
$$

Since $T(R)\in\{0,1\}$, we have $T(R)^2=T(R)$. Therefore,

$$
\begin{aligned}
&T((P\land R)\lor(Q\land R))\\
&=T(R)\big(T(P)+T(Q)-T(P)T(Q)\big)\\
&=T((P\lor Q)\land R).
\end{aligned}
$$

Since the truth assignment was arbitrary, the two compound statements are propositionally equivalent. $\square$

## 4. Propositional Equivalence

*Source: pp. 5–6.*

### 4.1 Definition

> [!definition] Definition — Propositional equivalence
> Two well-formed statements $P$ and $Q$ are **propositionally equivalent** if and only if $T(P)=T(Q)$ for every truth assignment to the atomic statements occurring in $P$ or $Q$.
>
> Notation: $P\equiv Q$ (or $P\sim Q$ when regarded as a relation).

Equivalently, writing $T_v$ for evaluation under a truth assignment $v$,

$$
P\equiv Q\iff \forall v,\ T_v(P)=T_v(Q).
$$

*The explicit subscript $v$ is added for precision; the lecture uses $T$.*

### 4.2 Propositional equivalence as an equivalence relation

> [!theorem] Proposition
> Propositional equivalence is an equivalence relation on the set of well-formed statements.

**Proof.** Let $\mathcal S$ be the set of well-formed statements and let $P,Q,S\in\mathcal S$.

**Reflexivity.** For every truth assignment, $T(P)=T(P)$. Hence $P\sim P$.

**Symmetry.** Suppose $P\sim Q$. Then $T(P)=T(Q)$ for every truth assignment. Thus $T(Q)=T(P)$ for every truth assignment, and consequently $Q\sim P$.

**Transitivity.** Suppose $P\sim Q$ and $Q\sim S$. For every truth assignment to the atomic statements involved,

$$
T(P)=T(Q),\qquad T(Q)=T(S).
$$

Hence $T(P)=T(S)$ for every truth assignment, so $P\sim S$.

Therefore, $\sim$ is reflexive, symmetric and transitive, and hence is an equivalence relation on $\mathcal S$. $\square$

## 5. Contraposition

*Source: p. 7.*

The contrapositive of $P\Rightarrow Q$ is $\neg Q\Rightarrow\neg P$.

Example: the implication $6\mid x\Rightarrow2\mid x$ has contrapositive $2\nmid x\Rightarrow6\nmid x$.

> [!theorem] Proposition
> $$
> (P\Rightarrow Q)\equiv(\neg Q\Rightarrow\neg P).
> $$

### 5.1 Proof using a truth table

| $P$ | $Q$ | $P\Rightarrow Q$ | $\neg Q\Rightarrow\neg P$ |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 0 | 0 | 1 | 1 |

The last two columns agree for every possible pair of truth values. Therefore, the statements are propositionally equivalent. $\square$

### 5.2 Proof using truth-value equations

**Proof.** Under an arbitrary truth assignment,

$$
\begin{aligned}
T(\neg Q\Rightarrow\neg P)
&=1-T(\neg Q)+T(\neg Q)T(\neg P)\\
&=1-(1-T(Q))\\
&\qquad+(1-T(Q))(1-T(P))\\
&=1-T(P)+T(P)T(Q)\\
&=T(P\Rightarrow Q).
\end{aligned}
$$

The equality holds for every truth assignment. Hence $(P\Rightarrow Q)\equiv(\neg Q\Rightarrow\neg P)$. $\square$

## 6. Double Negation

*Source: p. 8.*

> [!theorem] Proposition
> $$
> P\equiv\neg\neg P.
> $$

### 6.1 Algebraic proof

**Proof.** For every truth assignment,

$$
\begin{aligned}
T(\neg\neg P)
&=1-T(\neg P)\\
&=1-(1-T(P))\\
&=T(P).
\end{aligned}
$$

Therefore, $P\equiv\neg\neg P$. $\square$

### 6.2 Truth table

| $P$ | $\neg P$ | $\neg\neg P$ |
| --- | --- | --- |
| 1 | 0 | 1 |
| 0 | 1 | 0 |

## 7. De Morgan's Laws — Homework and Second Midterm

*Source: p. 8.*

> [!important] Explicit examination indication
> The handwritten note marks this homework as being on the Second Midterm. The note-taker confirmed that the lecturer said it would appear on the examination.

### 7.1 De Morgan's laws for logical statements

$$
\neg(P\lor Q)\equiv(\neg P)\land(\neg Q).
$$

$$
\neg(P\land Q)\equiv(\neg P)\lor(\neg Q).
$$

### 7.2 Analogue in set theory

Let $A$ and $B$ be subsets of a universe $U$. Then

$$
(A\cup B)^c=A^c\cap B^c,
$$

$$
(A\cap B)^c=A^c\cup B^c.
$$

> [!todo] Lecture homework
> - [ ] Prove the logical De Morgan laws.
> - [ ] Prove the analogy between the logical laws and the corresponding set-theoretic laws.

The lecture notes assign this work rather than record a solution. The following solution is placed separately for revision.

> [!example]- Supplementary solution — Truth-value equations
> **First law.** Under an arbitrary truth assignment,
> $$
> \begin{aligned}
> T(\neg(P\lor Q))
> &=1-T(P\lor Q)\\
> &=1-T(P)-T(Q)+T(P)T(Q)\\
> &=(1-T(P))(1-T(Q))\\
> &=T(\neg P\land\neg Q).
> \end{aligned}
> $$
> Hence $\neg(P\lor Q)\equiv\neg P\land\neg Q$.
>
> **Second law.** Under an arbitrary truth assignment,
> $$
> \begin{aligned}
> T(\neg P\lor\neg Q)
> &=T(\neg P)+T(\neg Q)\\
> &\qquad-T(\neg P)T(\neg Q)\\
> &=(1-T(P))+(1-T(Q))\\
> &\qquad-(1-T(P))(1-T(Q))\\
> &=1-T(P)T(Q)\\
> &=T(\neg(P\land Q)).
> \end{aligned}
> $$
> Hence $\neg(P\land Q)\equiv\neg P\lor\neg Q$. $\square$

> [!example]- Supplementary solution — Connection to set theory
> Let $x\in U$. Define $P(x)$ by $x\in A$ and $Q(x)$ by $x\in B$. By the definitions of the set operations,
> $$
> \begin{aligned}
> x\in A\cap B&\iff P(x)\land Q(x),\\
> x\in A\cup B&\iff P(x)\lor Q(x),\\
> x\in A^c&\iff\neg P(x).
> \end{aligned}
> $$
> Consequently, by the first logical De Morgan law,
> $$
> \begin{aligned}
> x\in(A\cup B)^c
> &\iff\neg(P(x)\lor Q(x))\\
> &\iff\neg P(x)\land\neg Q(x)\\
> &\iff x\in A^c\cap B^c.
> \end{aligned}
> $$
> Similarly, by the second law,
> $$
> \begin{aligned}
> x\in(A\cap B)^c
> &\iff\neg(P(x)\land Q(x))\\
> &\iff\neg P(x)\lor\neg Q(x)\\
> &\iff x\in A^c\cup B^c.
> \end{aligned}
> $$
> Since $x\in U$ was arbitrary, equality of sets gives both set-theoretic De Morgan laws. $\square$
>
> Conversely, for a fixed domain $U$ and predicates $P,Q$, one can read the set identities as identities of their truth sets. To recover the propositional identities for all assignments, consider each possible assignment to $P,Q$ (or use $U=\{0,1\}^2$ and the coordinate truth sets).

## 8. Converse and Biconditional

*Source: pp. 9–10.*

### 8.1 An implication and its converse

The converse of $P\Rightarrow Q$ is $Q\Rightarrow P$. In general, the two are not propositionally equivalent.

| $P$ | $Q$ | $P\Rightarrow Q$ | $Q\Rightarrow P$ |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 0 | 0 | 1 | 1 |

The second and third rows show that $(P\Rightarrow Q)\not\equiv(Q\Rightarrow P)$ in general.

### 8.2 Biconditional

> [!definition] Definition — Biconditional
> The biconditional $P\Leftrightarrow Q$ means that $P$ implies $Q$ and $Q$ implies $P$.
> $$
> (P\Leftrightarrow Q)\equiv((P\Rightarrow Q)\land(Q\Rightarrow P)).
> $$

Its truth value is given by

$$
\begin{aligned}
T(P\Leftrightarrow Q)
&=T(P\Rightarrow Q)T(Q\Rightarrow P)\\
&=T((P\Rightarrow Q)\land(Q\Rightarrow P)).
\end{aligned}
$$

The notes suggest computing this expression using the previously introduced truth-value equations.

> [!example]- Supplementary calculation
> Write $p=T(P)$ and $q=T(Q)$. Since $p^2=p$ and $q^2=q$,
> $$
> \begin{aligned}
> T(P\Leftrightarrow Q)
> &=(1-p+pq)(1-q+pq)\\
> &=1-p-q+2pq.
> \end{aligned}
> $$
> The biconditional is true precisely when the two constituent statements have the same truth value under the given assignment.
>
> | $P$ | $Q$ | $P\Leftrightarrow Q$ |
> | --- | --- | --- |
> | 1 | 1 | 1 |
> | 1 | 0 | 0 |
> | 0 | 1 | 0 |
> | 0 | 0 | 1 |

> [!note] Precision — Biconditional versus propositional equivalence
> The biconditional $P\Leftrightarrow Q$ is a compound statement. Propositional equivalence $P\equiv Q$ is a relation between statements, asserting agreement under **every** truth assignment.
> $$
> P\equiv Q\iff \forall v,\ T_v(P\Leftrightarrow Q)=1.
> $$
> Truth of a biconditional under just one assignment is not enough to establish propositional equivalence. This clarification makes explicit the distinction implicit in the recorded notation.

## 9. Necessary and Sufficient Conditions

*Source: p. 10.*

> [!definition] Necessary condition
> "$Q$ is necessary for $P$" means that if $P$ holds, then $Q$ must hold.
> $$P\Rightarrow Q.$$

> [!definition] Sufficient condition
> "$Q$ is sufficient for $P$" means that if $Q$ holds, then $P$ must hold.
> $$Q\Rightarrow P.$$

> [!definition] Necessary and sufficient condition
> "$Q$ is necessary and sufficient for $P$" means that $P$ holds if and only if $Q$ holds.
> $$P\Leftrightarrow Q.$$

| Expression | Logical form |
| --- | --- |
| $Q$ is necessary for $P$ | $P\Rightarrow Q$ |
| $Q$ is sufficient for $P$ | $Q\Rightarrow P$ |
| $Q$ is necessary and sufficient for $P$ | $P\Leftrightarrow Q$ |

## 10. Variables, Formulas and Quantifiers — Introduction

*Source: pp. 10–11.*

### 10.1 Open formula

> [!definition] Definition — Open formula
> An **open formula** is a mathematical expression in variables $x_1,\ldots,x_m$ such that replacing each $x_i$ with a specific value from a set $U_i$ (the universe for $x_i$) produces a mathematical statement that can be true or false.

### 10.2 Example — Pythagorean equation

Consider the open formula

$$
x^2+y^2=z^2,
$$

where $x,y,z$ take values in $\mathbb N$.

Replacing the variables with specific natural numbers yields mathematical statements:

- $3^2+4^2=5^2$ — a true mathematical statement.
- $1^2+1^2=2^2$ — a false mathematical statement.

### 10.3 Notation and substitution

We denote an open formula in $m$ variables by

$$
P(x_1,\ldots,x_m).
$$

For $a_i\in U_i$ for each $i=1,\ldots,m$, the expression

$$
P(a_1,\ldots,a_m)
$$

is the corresponding mathematical statement.

In compact notation, let

$$
\mathbf x=(x_1,\ldots,x_m),\qquad
\mathbf a=(a_1,\ldots,a_m),
$$

and define the universe of tuples by the Cartesian product

$$
U=\prod_{i=1}^{m}U_i=U_1\times\cdots\times U_m.
$$

We can then write the open formula as $P(\mathbf x)$ and the corresponding mathematical statement as $P(\mathbf a)$, where $\mathbf a\in U$.

---

## 11. Supplementary structural connections — Not additional lecture content

> [!note] Set-theoretic viewpoint
> This section is a revision aid derived from the recorded material. It is not a transcription of new results taught on 19 November.

### 11.1 From open formulas to truth sets

Given a fixed universe $U$ and an open formula $P(x)$, define

$$
A_P=\{x\in U\mid P(x)\}.
$$

For two predicates on the same universe,

$$
\begin{aligned}
A_{P\land Q}&=A_P\cap A_Q,\\
A_{P\lor Q}&=A_P\cup A_Q,\\
A_{\neg P}&=U\setminus A_P,\\
A_{P\Rightarrow Q}&=(U\setminus A_P)\cup A_Q.
\end{aligned}
$$

Thus $P(x)\Rightarrow Q(x)$ holds for every $x\in U$ precisely when $A_P\subseteq A_Q$; both directions hold for every $x\in U$ precisely when $A_P=A_Q$.

For propositional formulas, the same construction applies with $U$ the set of all truth assignments to a common set of atomic statements. In that case propositional equivalence is exactly equality of truth sets.

### 11.2 Exam preparation checklist

- [ ] State the truth-value equations for the four basic connectives.
- [ ] Define atomic, well-formed and compound statements and distinguish them.
- [ ] Prove a propositional equivalence using truth-value equations, not only a truth table.
- [ ] Define propositional equivalence with the universal condition on truth assignments.
- [ ] Show reflexivity, symmetry and transitivity of propositional equivalence.
- [ ] Prove the equivalence of an implication and its contrapositive.
- [ ] Prove double negation.
- [ ] Prove both De Morgan laws and explain their set-theoretic analogue (explicit exam indication).
- [ ] Distinguish an implication from its converse and explain why they are not equivalent in general.
- [ ] Define a biconditional and distinguish it from propositional equivalence.
- [ ] Distinguish necessary, sufficient, and necessary and sufficient conditions.
- [ ] Define an open formula, explain substitution, and use tuple notation and the Cartesian product of universes.

## Editorial notes

- The source consists of eleven handwritten pages from the lecture of 19 November 2026, supplied by the student. The main text follows their order, with English grammar and notation normalized and recorded arguments written as complete mathematical proofs.
- The apparent $P(P)$ or similar slip in the handwritten negation equation is rendered as $T(P)$, consistent with the surrounding equations. The necessary-condition parenthetical on p. 10 is rendered according to its main sentence and implication: $Q$ is necessary for $P$ when $P\Rightarrow Q$.
- The notes' abbreviated equivalence proofs are made explicit about arbitrary truth assignments. The unfinished truth table on p. 3 is completed and marked as such.
- Homework solutions, the expanded biconditional calculation, and the final structural connections/checklist are marked as supplementary. The heading on variables, formulas and quantifiers is retained, but the supplied lecture ends at open formulas and Cartesian-product notation; no unrecorded quantifier rules are attributed to this lecture.
