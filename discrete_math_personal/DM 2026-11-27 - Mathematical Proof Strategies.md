---
title: "Discrete Mathematics 1 — Mathematical Proof Strategies"
date: 2026-11-27
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - logic
  - proofs
  - set-theory
  - second-midterm
aliases:
  - "DM 11-27"
source: "Handwritten lecture notes, pages 1–9 (replacement photographs for pages 5 and 9)"
---

# Discrete Mathematics 1 — 27 November 2026

> [!abstract] Lecture outline
> Mathematical results and proofs; universal statements; direct proof; proofs consisting of several parts; chains of equivalent statements; contrapositive proof; proof by contradiction; introduction to induction and existential statements; constructive proof.

Previous lecture: [[DM 2026-11-26 - Characteristic Sets, Quantifiers and Proofs]].

## 1. Mathematical Results

*Source: p. 1.*

In mathematics, we aim to establish mathematical claims by proof or to refute them by showing that they are false.

Mathematical results are commonly presented as theorems, propositions, corollaries and lemmas.

> [!definition] Theorem
> A theorem is a main mathematical result on which we want the reader to focus.

> [!definition] Proposition
> A proposition is a partial or preparatory result, which may also be mathematically independent of the main result.

> [!definition] Corollary
> A corollary is an immediate consequence of a proposition or a theorem.

> [!definition] Lemma
> A lemma is a technical result that helps us prove a theorem or a proposition.

> [!note] Terminology
> These names describe the role of a result in a mathematical exposition. A proposition or lemma is not logically less valid than a theorem. The distinction is a matter of mathematical organization, rather than a formal hierarchy of truth.
> 
> This clarification is editorial; the four descriptions above follow the lecture.

## 2. Axioms, Conjectures and Proofs

*Source: p. 2.*

> [!definition] Axiom
> An axiom is a mathematical statement that is assumed to be true without proof in the given mathematical system.

> [!definition] Conjecture
> A conjecture is a mathematical statement that is expected to be true, possibly on the basis of computations or predictions, but has not yet been established by proof.

### 2.1 Definition of a proof

> [!definition] Proof
> A proof is a sequence of statements such that each statement is an axiom, an assumption, or follows from definitions and/or previous results by the rules of logical deduction.

The sequence establishes the desired conclusion. Temporary assumptions in a proof must be used and discharged in accordance with the relevant logical rules.

### 2.2 Types of statements

The lecture distinguishes two basic types of statements for the purpose of organizing proof strategies:

- Universal statements.
- Existential statements.

## 3. Universal Statements

*Source: p. 3.*

A universal implication has the form

$$
(\forall x\in U)[H(x)\Rightarrow P(x)],
$$

where $H$ and $P$ are formulas in the variable $x$ with universe $U$.

It asserts that every element satisfying the property $H$ also satisfies the property $P$.

- $H(x)$ is the hypothesis.
- $P(x)$ is the property to be established (the conclusion).

> [!example] Divisibility by 4 and evenness
> If $x$ is a natural number and $x$ is a multiple of $4$, then $x$ is even.
> $$
> (\forall x\in\mathbb N)(4\mid x\Rightarrow 2\mid x).
> $$
> Here $H(x)$ is $4\mid x$, and $P(x)$ is $2\mid x$.

The corresponding characteristic sets are

$$
\begin{aligned}
X_H&=\{x\in\mathbb N:4\mid x\},\\
X_P&=\{x\in\mathbb N:2\mid x\}.
\end{aligned}
$$

> [!important] Arbitrary elements
> It is not sufficient to check a universal statement for a few particular cases, such as $4,8,12,\ldots$. We need an argument that works for an arbitrary element satisfying the hypothesis.

The principal proof strategies for universal statements introduced in this lecture are direct proof, contrapositive proof and proof by contradiction.

## 4. Direct Proof

*Source: p. 4.*

> [!definition] Direct proof
> To establish $(\forall x\in U)[H(x)\Rightarrow P(x)]$, let $x$ be an arbitrary element of $U$ satisfying $H(x)$. By interpreting the hypothesis in mathematical language and applying logical deductions, show that $P(x)$ holds.
> Since $x$ was arbitrary, the implication holds for every $x\in U$.

The logical starting point is $H(x)$, and the intended conclusion is $P(x)$.

### 4.1 Example — A multiple of 4 is even

> [!example] Proposition
> For every $x\in\mathbb N$, if $4\mid x$, then $2\mid x$.

**Proof.** Let $x\in\mathbb N$ be arbitrary and suppose that $4\mid x$.

By the definition of divisibility, there exists $k\in\mathbb N$ such that

$$
x=4k=2(2k).
$$

Since $2k\in\mathbb N$, we have $2\mid x$. Therefore $x$ is even.

As $x$ was arbitrary, the statement holds for every $x\in\mathbb N$. $\square$

## 5. Proofs Consisting of Several Parts

*Source: p. 4.*

Some mathematical results require several separate arguments. The precise proof obligations depend on the statement to be established.

### 5.1 Double-inclusion principle

To prove that two sets are equal, it is sufficient to prove both inclusions:

$$
A=B\iff(A\subseteq B\land B\subseteq A).
$$

### 5.2 Biconditional statements

To prove a biconditional, establish both implications:

$$
(P\Leftrightarrow Q)\equiv((P\Rightarrow Q)\land(Q\Rightarrow P)).
$$

To establish propositional equivalence by this method, both implications must hold under every relevant truth assignment.

### 5.3 Equivalence relations

To prove that a relation $\mathcal R$ on a set $X$ is an equivalence relation, prove that it is:

- Reflexive: $(\forall x\in X)(x\mathcal R x)$.
- Symmetric: $(\forall x,y\in X)(x\mathcal R y\Rightarrow y\mathcal R x)$.
- Transitive: $(\forall x,y,z\in X)((x\mathcal R y\land y\mathcal R z)\Rightarrow x\mathcal R z)$.

## 6. Chains of Equivalent Statements

*Source: p. 5 (replacement photograph).*

> [!note] Chaining biconditional results
> When several statements are to be shown equivalent, it is not necessary to establish every pair of implications separately. It is sufficient to prove a closed chain of implications.

### 6.1 Example — Equivalence classes

Let $\mathcal R$ be an equivalence relation on a set $X$, and let $x,y\in X$.

Consider the following statements:

1. $(i)$ $x\mathcal R y$.
2. $(ii)$ $[x]\cap[y]\neq\varnothing$.
3. $(iii)$ $[x]=[y]$.

Rather than establishing separately

$$
(i)\Leftrightarrow(ii),\qquad
(i)\Leftrightarrow(iii),\qquad
(ii)\Leftrightarrow(iii),
$$

we may prove the cycle

$$
\boxed{(i)\Rightarrow(ii)\Rightarrow(iii)\Rightarrow(i).}
$$

By transitivity of logical implication, this establishes all three pairwise equivalences.

```mermaid
graph LR
    A["(i) Related"] --> B["(ii) Nonempty intersection"]
    B --> C["(iii) Equal classes"]
    C --> A
```

> [!example]- Supplement — Complete proof of the three implications
> The lecture notes give the statements and cyclic proof strategy, not the detailed proof below.
>
> Use the convention $[x]=\{z\in X:z\mathcal R x\}$.
>
> **$(i)\Rightarrow(ii)$.** Suppose $x\mathcal R y$. By reflexivity, $x\mathcal R x$. Hence $x\in[x]\cap[y]$, so the intersection is nonempty.
>
> **$(ii)\Rightarrow(iii)$.** Suppose $z\in[x]\cap[y]$. Then $z\mathcal R x$ and $z\mathcal R y$. Symmetry and transitivity give $x\mathcal R y$ and $y\mathcal R x$. For arbitrary $w\in[x]$, we have $w\mathcal R x$, hence $w\mathcal R y$ by transitivity, so $w\in[y]$. Thus $[x]\subseteq[y]$. Interchanging $x$ and $y$ gives $[y]\subseteq[x]$. By double inclusion, $[x]=[y]$.
>
> **$(iii)\Rightarrow(i)$.** Suppose $[x]=[y]$. Reflexivity gives $x\in[x]$, so $x\in[y]$. Therefore $x\mathcal R y$. $\square$

## 7. Contrapositive Proof

*Source: pp. 5–7.*

Sometimes it is easier to show that failure of $P(x)$ implies failure of $H(x)$.

> [!definition] Contrapositive proof
> To establish $(\forall x\in U)[H(x)\Rightarrow P(x)]$, prove instead $(\forall x\in U)[\neg P(x)\Rightarrow\neg H(x)]$.

This strategy is justified by the propositional equivalence

$$
(H\Rightarrow P)\equiv(\neg P\Rightarrow\neg H).
$$

Consequently,

$$
(\forall x\in U)[H(x)\Rightarrow P(x)]
\iff
(\forall x\in U)[\neg P(x)\Rightarrow\neg H(x)].
$$

### 7.1 Example — A multiple of 4 is even

*Source: pp. 5–6.*

**Statement:** $(\forall x\in\mathbb N)(4\mid x\Rightarrow 2\mid x)$.

**Contrapositive:** If $x$ is odd, then $x$ is not a multiple of $4$.

$$
(\forall x\in\mathbb N)(2\nmid x\Rightarrow 4\nmid x).
$$

**Proof.** Let $x\in\mathbb N$ be arbitrary and suppose that $x$ is odd. Then there exists an integer $k$ such that

$$
x=2k+1.
$$

By the division algorithm, $x$ has a unique representation

$$
x=4q+r,\qquad 0\leq r<4,
$$

where $q,r\in\mathbb Z$.

As $4q$ is even and $x$ is odd, $r$ must be odd. Hence

$$
r\in\{1,3\}.
$$

In particular, $r\neq 0$, and therefore $4\nmid x$.

The contrapositive holds for every $x\in\mathbb N$, so the original implication holds. $\square$

### 7.2 Example — If the square of an integer is even, then the integer is even

*Source: pp. 6–7.*

> [!example] Proposition
> For every $x\in\mathbb Z$, if $x^2$ is even, then $x$ is even. Prove the statement by contraposition.

$$
(\forall x\in\mathbb Z)(2\mid x^2\Rightarrow 2\mid x).
$$

The contrapositive is

$$
(\forall x\in\mathbb Z)(2\nmid x\Rightarrow 2\nmid x^2).
$$

**Proof.** Let $x\in\mathbb Z$ be arbitrary and suppose that $x$ is odd. There exists $k\in\mathbb Z$ such that $x=2k+1$.

Then

$$
\begin{aligned}
x^2&=(2k+1)^2\\
&=4k^2+4k+1\\
&=4k(k+1)+1\\
&=2[2k(k+1)]+1.
\end{aligned}
$$

Since $2k(k+1)\in\mathbb Z$, $x^2$ is odd.

Thus the contrapositive holds, and therefore the original implication holds. $\square$

## 8. Proof by Contradiction

*Source: p. 7.*

To prove a statement, we may show that its negation cannot be true. In classical logic, this is justified by double negation.

Consider the implication $H(x)\Rightarrow P(x)$. We know that

$$
[H(x)\Rightarrow P(x)]\equiv[\neg H(x)\lor P(x)].
$$

By De Morgan's law and double negation,

$$
\begin{aligned}
\neg[H(x)\Rightarrow P(x)]
&\equiv\neg[\neg H(x)\lor P(x)]\\
&\equiv H(x)\land\neg P(x).
\end{aligned}
$$

> [!definition] Contradiction assumption for a universal implication
> To prove $(\forall x\in U)[H(x)\Rightarrow P(x)]$ by contradiction, assume that there exists an element $x\in U$ such that both $H(x)$ and $\neg P(x)$ hold, and derive a contradiction.
> $$
> \boxed{H(x)\land\neg P(x).}
> $$
> The contradiction shows that no such counterexample exists.

More explicitly, with the quantifier included,

$$
\begin{aligned}
\neg[(\forall x\in U)(H(x)\Rightarrow P(x))]
&\equiv(\exists x\in U)\neg(H(x)\Rightarrow P(x))\\
&\equiv(\exists x\in U)(H(x)\land\neg P(x)).
\end{aligned}
$$

A contradiction can be a conflict with the hypothesis, an established mathematical fact, or another valid consequence of the assumptions.

## 9. Examples of Proof by Contradiction

*Source: p. 8.*

The lecture applies this method to the two preceding examples.

### 9.1 A multiple of 4 is even

**Proof.** Suppose, for contradiction, that there is some $x\in\mathbb N$ such that $x$ is a multiple of $4$ and $x$ is odd.

There exist integers $k,\ell$ such that

$$
x=4k=2\ell+1.
$$

It follows that

$$
2(2k-\ell)=1,
$$

which is impossible, since the left-hand side is even and the right-hand side is odd.

Hence there is no natural number that is a multiple of $4$ and is odd. Therefore every multiple of $4$ in $\mathbb N$ is even. $\square$

### 9.2 If the square of an integer is even, then the integer is even

**Proof.** Suppose, for contradiction, that there is some $x\in\mathbb Z$ such that $x^2$ is even but $x$ is odd.

Since $x$ is odd, there exists $k\in\mathbb Z$ such that $x=2k+1$. Then

$$
\begin{aligned}
x^2&=(2k+1)^2\\
&=4k^2+4k+1\\
&=2(2k^2+2k)+1.
\end{aligned}
$$

Thus $x^2$ is odd, contradicting the hypothesis that $x^2$ is even.

Therefore, if the square of an integer is even, the integer itself is even. $\square$

## 10. Induction — Preview

*Source: p. 9 (replacement photograph).*

Another important tool for proving universal statements over $\mathbb N$ is the **principle of mathematical induction**.

The lecture only mentions induction here; its formulation and proof are not developed in these nine pages.

The marginal question concerning $\mathbb Z$ is not a general induction principle for all integers. Ordinary forward induction from a fixed starting integer establishes statements for integers at or above that starting point. This is an editorial clarification.

## 11. Existential Statements

*Source: p. 9 (replacement photograph).*

An existential statement has the form

$$
(\exists x\in X)P(x),
$$

where $X$ is a given set in a universe and $P(x)$ is a formula.

It asserts that there exists an element $x$ of $X$ satisfying $P$.

The lecture lists three principal strategies:

1. Constructive proof.
2. Counting proof.
3. Proof by contradiction.

Only constructive proof is introduced in detail on this page.

### 11.1 Constructive proof

> [!definition] Constructive proof
> The most direct way to show that an object with prescribed properties exists is to provide or construct an object satisfying the required properties.

In particular, for $(\exists x\in X)P(x)$, give an element $a\in X$ and verify that $P(a)$ holds.

### 11.2 Example — Existence of a function

> [!example] Exercise from the lecture
> Prove that there is a function whose first derivative is everywhere positive and whose second derivative is everywhere negative.

The handwritten lecture ends with this exercise. No solution is recorded on the supplied pages, and the domain is not specified.

> [!example]- Supplement — One constructive solution
> Taking the domain to be $\mathbb R$, define
> $$
> f:\mathbb R\to\mathbb R,\qquad f(x)=-e^{-x}.
> $$
> For every $x\in\mathbb R$,
> $$
> f'(x)=e^{-x}>0,\qquad f''(x)=-e^{-x}<0.
> $$
> Thus $f$ has both required properties everywhere on $\mathbb R$. This establishes the existential statement. $\square$
> 
> This solution is added for independent revision; it is not transcribed from the lecture.

## 12. Supplementary Structural Connections

> [!note] Scope
> This section connects the lecture to the characteristic-set approach from 26 November. It is additional revision material, not a reconstruction of further lecture pages.

### 12.1 Universal implication as inclusion

Let $H(x)$ and $P(x)$ have common universe $U$, and define

$$
X_H=\{x\in U:H(x)\},\qquad X_P=\{x\in U:P(x)\}.
$$

Then

$$
\begin{aligned}
(\forall x\in U)(H(x)\Rightarrow P(x))
&\iff X_H\subseteq X_P\\
&\iff X_P^c\subseteq X_H^c\\
&\iff X_H\cap X_P^c=\varnothing.
\end{aligned}
$$

Complements are relative to $U$.

| Strategy | Starting assumption for an element | Intended deduction | Set-theoretic condition |
| --- | --- | --- | --- |
| Direct proof | $H(x)$ | $P(x)$ | $X_H\subseteq X_P$ |
| Contrapositive proof | $\neg P(x)$ | $\neg H(x)$ | $X_P^c\subseteq X_H^c$ |
| Proof by contradiction | $H(x)\land\neg P(x)$ | A contradiction | $X_H\cap X_P^c=\varnothing$ |

These are equivalent mathematical conditions, but the proof strategies differ in their assumptions and intermediate objectives. A direct proof may also establish an inclusion by other arguments, and a contradiction proof need not use one particular form of contradiction.

### 12.2 Existential statements as nonempty sets

For $X\subseteq U$, let $X_P=\{x\in U:P(x)\}$. Then

$$
(\exists x\in X)P(x)\iff X\cap X_P\neq\varnothing.
$$

A constructive proof exhibits an element of this intersection and verifies its membership.

### 12.3 Proof obligations and mathematical exposition

| Requested result | Necessary logical content |
| --- | --- |
| $A=B$ via double inclusion | Both $A\subseteq B$ and $B\subseteq A$ |
| $P\Leftrightarrow Q$ via implications | Both directions |
| $P_1,\ldots,P_n$ are equivalent | A closed implication chain is sufficient |
| $\mathcal R$ is an equivalence relation | Reflexivity, symmetry and transitivity |
| A universal implication | A general argument, not merely selected examples |
| An existential statement by construction | A witness and verification of its required properties |

> [!tip] Exam-writing reminder
> A definition states what must be verified; it does not, by itself, verify that a given object satisfies the definition. Identify each independent requirement of the question and explicitly discharge it. This reminder is supplementary, not an announced examination question.

## 13. Editorial Notes and Source Checks

- All nine pages are represented in their original order. The clearer replacement photographs of pages 5 and 9 supersede the earlier photographs.
- Pages 1–2: grammatical repairs and short clarifications distinguish the roles of mathematical results and make explicit that a conjecture is not yet proved. The descriptions follow the handwritten notes rather than imposing a formal hierarchy.
- Page 3: the handwritten expressions for the sets of multiples of 4 and 2 have been written as characteristic sets $X_H$ and $X_P$, rather than identifying formulas $H(x)$ and $P(x)$ with sets.
- Page 4: the witness $2k$ and the arbitrary-element conclusion are made explicit. The equivalence-relation conditions are written with their quantifiers.
- Page 5: the retaken photograph confirms the three equivalence-class statements and the cyclic proof. The full proof of these statements is separately labelled as a supplement.
- Pages 6–8: divisibility and parity witnesses are taken in $\mathbb Z$ where convenient, so the proofs do not depend on whether $0$ belongs to $\mathbb N$. The remainder argument and the square expansions follow the handwritten examples.
- Page 7: the negation of the complete universal statement includes an existential quantifier. This is an explicit completion of the lecture's pointwise negation argument. The contradiction need not be solely with the initial hypothesis.
- Page 9: induction is recorded only as a preview. The constructive-proof exercise is retained, and an independent solution on $\mathbb R$ is clearly marked as supplementary. Counting proofs and existential contradiction proofs are listed but not developed, since their explanations are not present in the supplied notes.
- No new explicit Second Midterm question is identified in these nine pages. Exam-writing connections in Section 12 are added revision guidance.
