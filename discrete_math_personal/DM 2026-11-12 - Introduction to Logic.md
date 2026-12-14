---
date: 2026-11-12
course: Discrete Mathematics 1
tags:
  - discrete-mathematics
  - logic
---

# Introduction to Logic

*Final part of the lecture (pp. 7–8).*

## 1. Statements and truth values

> [!definition] Statement
> A statement is a declarative sentence that has a truth value: either true ($1$) or false ($0$).

Statements are denoted by capital letters $P,Q,R,S,\ldots$.

The **truth-value function** assigns a truth value to each statement:

$$
T:\{\text{statements}\}\to\{0,1\},\qquad P\mapsto T(P).
$$

$$
T(P)=\begin{cases}
1,&\text{if }P\text{ is true},\\
0,&\text{if }P\text{ is false}.
\end{cases}
$$

Questions, commands, subjective opinions and uncertain expressions such as “perhaps” or “maybe” are not treated as statements in the introductory examples of this lecture unless they express a definite truth-evaluable proposition.

The main ingredients of logic are statements, truth values and connectives used to compose statements.

## 2. Logical connectives

| Connective | Meaning | Name | Expression |
| --- | --- | --- | --- |
| $\land$ | and | Conjunction | $P\land Q$ |
| $\lor$ | or | Disjunction | $P\lor Q$ |
| $\neg$ | not | Negation | $\neg P$ |
| $\Rightarrow$ | implies | Implication | $P\Rightarrow Q$ |

In $P\Rightarrow Q$, $P$ is the **hypothesis (antecedent)** and $Q$ is the **thesis (consequent)**.

## 3. Truth-value formulas

The meaning of the connectives is defined through their respective truth-value formulas:

$$
\begin{aligned}
T(P\land Q)&=T(P)T(Q),\\
T(P\lor Q)&=T(P)+T(Q)-T(P)T(Q),\\
T(\neg P)&=1-T(P),\\
T(P\Rightarrow Q)&=1-T(P)+T(P)T(Q).
\end{aligned}
$$

> [!note] Editorial clarification
> The arithmetic is ordinary arithmetic on the values $0$ and $1$. Disjunction is inclusive. The lecture's informal remark about opinions and uncertain expressions has been qualified above; the defining criterion is whether the sentence has a truth value.

**Continued in:** [[DM 2026-11-19 - Propositional Logic and Open Formulas]]
