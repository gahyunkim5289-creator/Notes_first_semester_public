---
title: "Discrete Mathematics 1 — Existential Proofs and Mathematical Induction"
date: 2026-12-03
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - proofs
  - pigeonhole-principle
  - well-ordering
  - induction
  - set-theory
  - second-midterm
aliases:
  - "DM 12-03"
source: "Handwritten lecture notes, pages 1–10"
---

# Discrete Mathematics 1 — 3 December 2026

> [!abstract] Lecture outline
> Constructive proofs; counting proofs and the pigeonhole principle; existential proofs by contradiction; infinitude of primes; well-ordered sets; the successor property; theoretical and practical formulations of mathematical induction.

Previous lecture: [[DM 2026-11-27 - Mathematical Proof Strategies]].

Notation: throughout this lecture, $\mathbb N=\{0,1,2,\ldots\}$. Source-page references refer to the numbered handwritten pages. Editorial clarifications and supplementary material are explicitly marked.

## 1. Existential Statements and Constructive Proofs

*Source: p. 1; continuation of the previous lecture.*

An existential statement has the form

$$
(\exists x\in U)P(x),
$$

where $P(x)$ is a formula and $U$ is its universe.

The three proof strategies listed in the lecture are:

- Constructive proof.
- Counting proof.
- Proof by contradiction.

> [!definition] Constructive proof
> To establish the existence of an object satisfying prescribed properties, exhibit or construct such an object and verify that it satisfies those properties.

### 1.1 Example — Positive first derivative and negative second derivative

> [!example] Exercise 1
> Prove that there exists a real function whose first derivative is everywhere positive and whose second derivative is everywhere negative.

**Proof.** Consider the function

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=1-e^{-x}.
$$

For every $x\in\mathbb R$,

$$
f'(x)=e^{-x}>0
$$

and

$$
f''(x)=-e^{-x}<0.
$$

Thus $f$ satisfies both prescribed properties. $\square$

### 1.2 Example — A continuous but non-differentiable function

> [!example] Exercise 2
> Find a function that is nonnegative on $\mathbb R$, continuous on $\mathbb R$, but not differentiable at $0$.

**Construction.** Consider

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=|x|.
$$

Clearly, $f(x)\geq 0$ for every $x\in\mathbb R$, and the absolute-value function is continuous on $\mathbb R$.

For $x\neq 0$,

$$
f'(x)=\frac{x}{|x|}=\begin{cases}
-1,&x<0,\\
1,&x>0.
\end{cases}
$$

> [!note] Editorial completion — Non-differentiability at zero
> The derivative formula for $x\neq 0$ does not, by itself, establish non-differentiability at $0$. Verify the defining difference quotient:
>
> $$
> \frac{f(h)-f(0)}{h}=\frac{|h|}{h},\qquad h\neq0.
> $$
>
> The one-sided limits are
>
> $$
> \lim_{h\to0^-}\frac{|h|}{h}=-1,
> \qquad
> \lim_{h\to0^+}\frac{|h|}{h}=1.
> $$
>
> They are unequal, so $f'(0)$ does not exist. Hence all three required properties hold. Continuity also follows from the reverse triangle inequality $||x|-|y||\leq |x-y|$.

> [!todo] Lecture exercise note (p. 2)
> Find other examples of constructive proofs. The handwritten note appears to request examples other than continuous functions; this wording is not entirely clear. No particular additional exercise is specified.

## 2. Counting Proofs

*Source: p. 2.*

> [!definition] Counting proof
> The existence of an object with a prescribed property can sometimes be established by counting elements of a set or comparing the numbers of elements in different sets.

### 2.1 Example — Students and initial letters of surnames

The lecture considers a class of 30 students and a set of 26 letters. Each student is associated with a letter, as indicated by the diagram in the handwritten notes.

> [!example] Corrected statement of the lecture example
> Suppose that there are 30 students in a class and that each student's surname begins with one of the 26 English letters. Show that at least two students have surnames beginning with the same letter.

**Proof.** Let $S$ be the set of students and let $L$ be the set of 26 letters. Define

$$
f:S\to L,\qquad f(s)=\text{the initial letter of the surname of }s.
$$

Since

$$
|S|=30>26=|L|,
$$

$f$ cannot be injective. Consequently, there exist distinct students $s,t\in S$ such that $f(s)=f(t)$.

Thus at least two students have surnames beginning with the same letter. $\square$

> [!warning] Source clarification
> The handwritten wording says that two students share the same last name, but the diagram maps students to letters. The argument establishes equality of initial letters, not equality of complete surnames. The corrected statement also makes explicit the assumption that the initials belong to the 26-letter alphabet.

## 3. Pigeonhole Principle

*Source: pp. 2–3.*

> [!theorem] Pigeonhole principle
> If there are more pigeons than pigeonholes, and each pigeon is assigned to one pigeonhole, then at least two pigeons must share a pigeonhole.

### 3.1 Mathematical formulation

The following function-based formulation makes the lecture's diagram precise. Let $A$ and $B$ be finite sets. If $|A|>|B|$, then every function $f:A\to B$ is non-injective. Equivalently,

$$
|A|>|B|\implies
(\forall f:A\to B)(\exists a,b\in A)
\bigl(a\neq b\land f(a)=f(b)\bigr).
$$

**Justification (editorial completion).** If $f$ were injective, it would give a bijection from $A$ to its image $f[A]\subseteq B$. Therefore,

$$
|A|=|f[A]|\leq |B|,
$$

contrary to $|A|>|B|$. Hence $f$ is not injective. $\square$

### 3.2 Counting proof versus constructive proof

The lecture emphasizes that a counting proof, unlike a proof exhibiting a particular witness, need not describe or identify the object whose existence it establishes.

In the student example, we know that there exist two students with the same surname initial, but the numerical argument alone does not tell us which two students they are.

> [!note] Scope of the distinction
> A counting argument can sometimes be combined with a constructive procedure. The point here is that establishing existence does not necessarily require explicitly exhibiting a witness.

## 4. Existential Proof by Contradiction

*Source: p. 3.*

An alternative to the previous methods is to assume that the existential statement is false and derive a contradiction, as in the case of universal statements.

To prove

$$
(\exists x\in U)P(x),
$$

assume its negation:

$$
\neg[(\exists x\in U)P(x)]
\equiv
(\forall x\in U)\neg P(x).
$$

If this assumption leads to a contradiction, the original existential statement is true in classical logic.

The quantified expression is an editorial formalization of the lecture's verbal explanation, using the negation rules from [[DM 2026-11-26 - Characteristic Sets, Quantifiers and Proofs]].

### 4.1 Example — Infinitude of primes

*Source: p. 4.*

> [!theorem] Infinitude of primes
> There are infinitely many prime numbers.

**Proof (by contradiction).** Suppose that the set of all prime numbers is finite, and write

$$
\mathcal P=\{p_1,p_2,\ldots,p_m\},
\qquad |\mathcal P|=m<\infty.
$$

Since $2$ is prime, $m\geq1$. Consider

$$
q=\prod_{i=1}^{m}p_i+1.
$$

Each $p_i$ is at least $2$, so $q>p_i$ for every $i$. In particular, $q\notin\mathcal P$.

Moreover, for every $i\in\{1,\ldots,m\}$,

$$
q\equiv1\pmod{p_i}.
$$

Thus no $p_i$ divides $q$.

Since $q>1$, it has a prime divisor $r$. Under the assumption that $\mathcal P$ contains every prime, we must have $r=p_i$ for some $i$. But no $p_i$ divides $q$. This is a contradiction.

Therefore, $\mathcal P$ cannot be finite. $\square$

> [!note] Editorial clarification of the lecture proof
> The handwritten proof concludes that $q$ has no positive divisors other than $1$ and itself, and hence is prime, contradicting $q\notin\mathcal P$. This conclusion can be justified under the assumption that all primes are in the list, using the fact that every integer greater than $1$ has a prime divisor. The version above makes that fact explicit and obtains the contradiction directly.
>
> Without the assumption that the list is exhaustive, a product of primes plus one need not be prime. The essential conclusion is the existence of a prime divisor outside any proposed finite complete list.

## 5. The Principle of Mathematical Induction

*Source: p. 5.*

Induction depends on the order structure of the natural numbers and provides a powerful method for proving universal statements over $\mathbb N$.

The notes mention that the method can be extended to $\mathbb Z$. The precise extension is not developed here; see the separately labelled clarification in Section 10.3.

## 6. Well-Ordered Sets

*Source: pp. 5–6.*

> [!definition] Well-ordered set
> Let $(X,\preceq)$ be a totally ordered set. We say that $X$ is well-ordered with respect to $\preceq$ if every nonempty subset of $X$ has a least element with respect to $\preceq$.

In symbols,

$$
(\forall Y\subseteq X)
\left[Y\neq\varnothing\implies
(\exists a\in Y)(\forall y\in Y)(a\preceq y)\right].
$$

Equivalently, every nonempty $Y\subseteq X$ has an element $\min_{\preceq}Y$.

> [!note] Editorial clarification
> The written definition says nonempty subset; this restriction must also appear in its symbolic formulation. The empty set has no least element. The least element must belong to the subset itself, not merely to $X$.

### 6.1 Example — Integers

The ordered set $(\mathbb Z,\leq)$ is not well-ordered under the usual order.

Indeed, $\mathbb Z$ is a nonempty subset of itself and has no least element: for each $z\in\mathbb Z$, the element $z-1\in\mathbb Z$ satisfies $z-1<z$.

### 6.2 Example — Natural numbers

The ordered set $(\mathbb N,\leq)$ is well-ordered under the usual order.

> [!theorem] Well-ordering principle of the natural numbers
> Every nonempty subset of $\mathbb N$ has a least element.

In this lecture, this property is used as a known property of $\mathbb N$ in order to derive mathematical induction.

> [!warning] Editorial clarification
> The notes observe that $0$ is the least element of $\mathbb N$ and a lower bound of every subset of $\mathbb N$. This observation alone is not a proof of well-ordering: a lower bound need not belong to the subset. The well-ordering principle is the additional property used here. We do not derive it from induction in this lecture, since that would make the subsequent derivation circular.

### 6.3 Counterexample — A bounded-below subset of the reals

Consider

$$
X=\{x\in\mathbb R:x\geq2\}=[2,\infty).
$$

Although $X$ has a least element, namely $2$, it is not well-ordered with respect to the usual order.

Indeed, take the nonempty subset $Y=(3,5)\subseteq X$ used in the lecture. For every $y\in Y$,

$$
3<\frac{3+y}{2}<y<5.
$$

Thus there is always a smaller element of $Y$, and $Y$ has no least element. Hence $X$ is not well-ordered. $\square$

The midpoint argument is an editorial completion of the lecture's counterexample.

## 7. Structural Properties of the Natural Numbers

*Source: pp. 6–7.*

The lecture identifies two key properties that make the subsequent proof of induction possible:

1. Well-ordering.
2. The successor property.

The handwritten note also observes that such properties may be taken as assumptions or axioms in certain treatments of the natural numbers. The lecture does not present a complete axiomatic construction of $\mathbb N$ here.

### 7.1 Successor property

> [!definition] Successor property — as used in the proof of induction
> Every nonzero natural number is the successor of some natural number.
>
> $$
> (\forall n\in\mathbb N\setminus\{0\})
> (\exists m\in\mathbb N)(n=m+1).
> $$

Equivalently, every nonzero natural number $n$ has a predecessor $n-1\in\mathbb N$.

> [!warning] Correction of the handwritten formulation
> Page 7 writes the equation $m=n+1$ for $n\neq0$. This asserts the existence of a successor of $n$, rather than the existence of a predecessor. The proof on page 8 explicitly uses $a=b+1$ for a nonzero natural number $a$.
>
> Accordingly, the displayed definition above preserves the lecture's intended use of the property, correcting the equation to $n=m+1$. The photograph cannot establish whether the reversal occurred during the lecture or in transcription.
>
> Separately, $n+1\in\mathbb N$ for every $n\in\mathbb N$, including $0$. Both facts hold for the ordinary natural numbers, but the latter alone does not provide a predecessor.

## 8. Theoretical Formulation of Induction

*Source: pp. 7–8.*

> [!theorem] Theoretical formulation of induction
> Let $X$ be a set. Suppose that
>
> 1. $X\subseteq\mathbb N$;
> 2. $0\in X$;
> 3. $(\forall n\in\mathbb N)(n\in X\implies n+1\in X)$.
>
> Then $X=\mathbb N$.

### 8.1 Proof

The lecture proves this implication by contradiction.

**Proof.** Suppose that the three hypotheses hold and that $X\neq\mathbb N$.

Since $X\subseteq\mathbb N$, the set

$$
Y:=\mathbb N\setminus X
$$

is nonempty.

By the well-ordering principle, $Y$ has a least element $a$. Thus

$$
a\in Y,\qquad (\forall y\in Y)(a\leq y).
$$

Since $0\in X$ and $X\cap Y=\varnothing$, we have $a\neq0$.

By the successor property, there exists $b\in\mathbb N$ such that

$$
a=b+1.
$$

Consequently, $b=a-1<a$. Since $a$ is the least element of $Y$, it follows that $b\notin Y$. As $b\in\mathbb N$ and $Y=\mathbb N\setminus X$, we obtain $b\in X$.

By hypothesis (3),

$$
b\in X\implies b+1\in X.
$$

Hence $a=b+1\in X$. This contradicts $a\in Y=\mathbb N\setminus X$.

Therefore the supposition $X\neq\mathbb N$ is false, and $X=\mathbb N$. $\square$

### 8.2 Role of the hypotheses (editorial commentary)

| Hypothesis or property | Role in the proof |
| --- | --- |
| $X\subseteq\mathbb N$ | Ensures that $X\neq\mathbb N$ implies $\mathbb N\setminus X\neq\varnothing$. |
| Well-ordering | Supplies a least missing element $a$. |
| $0\in X$ | Ensures that $a\neq0$. |
| Successor property | Supplies a predecessor $b$ with $a=b+1$. |
| Minimality of $a$ | Forces $b\in X$. |
| Closure under successor | Forces $a=b+1\in X$, producing the contradiction. |

## 9. Practical Formulation of Induction

*Source: pp. 9–10.*

The practical formulation is the version commonly used in applications. The lecture presents it as a corollary of the theoretical formulation, rather than as an independent assumption.

> [!theorem] Corollary — Practical formulation of induction
> Let $P(x)$ be a formula in one variable with universe $\mathbb N$. Suppose that
>
> 1. $P(0)$ holds;
> 2. $(\forall x\in\mathbb N)(P(x)\implies P(x+1))$ holds.
>
> Then $(\forall x\in\mathbb N)P(x)$ holds.

### 9.1 Proof via the characteristic set

**Proof.** Consider the characteristic set of $P$,

$$
X_P:=\{x\in\mathbb N:T(P(x))=1\}\subseteq\mathbb N.
$$

We will show that $X_P=\mathbb N$ by applying the theoretical formulation of induction to $X_P$.

First, by hypothesis (1), $P(0)$ holds. Therefore $T(P(0))=1$ and $0\in X_P$.

Next, let $x\in X_P$ be arbitrary. By definition of $X_P$, $T(P(x))=1$, so $P(x)$ holds. Hypothesis (2) then implies that $P(x+1)$ holds. Thus

$$
T(P(x+1))=1,
$$

and therefore $x+1\in X_P$.

Since $x\in X_P$ was arbitrary, we have proved

$$
(\forall x\in\mathbb N)(x\in X_P\implies x+1\in X_P).
$$

The set $X_P$ satisfies all three hypotheses of the theoretical formulation of induction. Consequently,

$$
X_P=\mathbb N.
$$

By the definition of the characteristic set, this is equivalent to

$$
(\forall x\in\mathbb N)P(x).
$$

This completes the proof. $\square$

### 9.2 Base case and inductive step

*Source: p. 10.*

In applications, to prove a formula $P(x)$ for every natural number $x$ by induction, we must establish the following.

**Base case.** Prove that $P(0)$ holds.

**Inductive step.** Choose an arbitrary but fixed $n\in\mathbb N$. Assume that $P(n)$ holds (the **inductive hypothesis**), and deduce that $P(n+1)$ holds.

These two parts establish

$$
P(0)\land(\forall n\in\mathbb N)(P(n)\implies P(n+1)).
$$

By the practical formulation of induction, we conclude that

$$
(\forall n\in\mathbb N)P(n).
$$

> [!note] Inductive hypothesis
> In the inductive step, $n$ is arbitrary but fixed. We assume $P(n)$ only for the purpose of proving the implication $P(n)\implies P(n+1)$. We do not assume the universal statement that we are trying to establish. This clarification makes the lecture's explanation of the inductive hypothesis explicit.

This is the end of the supplied lecture on 3 December. No worked numerical induction example or strong induction theorem appears in these ten pages.

## 10. Supplementary Structural Connections

> [!info] Supplementary material
> The following observations are added for conceptual understanding and revision. They are not presented as additional statements made by the lecturer on this date.

### 10.1 Existential proofs through characteristic sets

For a formula $P(x)$ with universe $U$, let

$$
X_P=\{x\in U:T(P(x))=1\}.
$$

For $A\subseteq U$,

$$
(\exists x\in A)P(x)\iff A\cap X_P\neq\varnothing.
$$

| Strategy | What is established |
| --- | --- |
| Construction | Exhibit an element of $A\cap X_P$. |
| Counting | Use cardinality information to establish that $A\cap X_P$ is nonempty. |
| Contradiction | Assume $A\cap X_P=\varnothing$ and derive an impossibility. |

The pigeonhole principle is a special instance: for $f:A\to B$, the existence of distinct inputs with equal outputs means the set

$$
\{(a,b)\in A\times A:a\neq b\land f(a)=f(b)\}
$$

is nonempty.

### 10.2 The relation between the two induction formulations

For the natural-number characteristic set $X_P$, the hypotheses and conclusions correspond exactly:

| Logical formulation | Set-theoretic formulation |
| --- | --- |
| $P(0)$ | $0\in X_P$ |
| $(\forall n\in\mathbb N)(P(n)\implies P(n+1))$ | $(\forall n\in\mathbb N)(n\in X_P\implies n+1\in X_P)$ |
| $(\forall n\in\mathbb N)P(n)$ | $X_P=\mathbb N$ |

Conversely, given $X\subseteq\mathbb N$, the formula $P(n):\iff n\in X$ allows the practical formulation to recover the theoretical formulation. Thus each formulation can be obtained from the other (allowing predicates with set parameters).

The lecture proves the direction from the theoretical formulation to the practical formulation; the reverse direction is added here for revision.

### 10.3 Induction starting at another integer

The notes mention an extension to $\mathbb Z$, without giving its detailed formulation. A standard precise extension is induction over an integer tail, not induction over all integers from one base case with only a forward step.

For a fixed $k\in\mathbb Z$, if $P(k)$ holds and

$$
(\forall n\in\mathbb Z)(n\geq k\implies(P(n)\implies P(n+1))),
$$

then $P(n)$ holds for every integer $n\geq k$.

Indeed, define $Q(m):=P(k+m)$ for $m\in\mathbb N$ and apply ordinary induction to $Q$.

To establish a statement on all of $\mathbb Z$ from a base case at $0$, a sufficient method is to prove both forward and backward steps and apply ordinary induction separately to $P(n)$ and $P(-n)$ for $n\in\mathbb N$.

> [!note] Lower bound versus least element
> A lower bound of $Y$ need not be a member of $Y$. A least element of $Y$ must be a member of $Y$. Well-ordering concerns least elements, not merely lower bounds.

### 10.4 Exam-writing reminder

- A constructive proof must provide a witness and verify **every** required property.
- A counting proof must specify the objects being counted or the relevant function and explain the cardinality argument.
- A definition of a well-ordered set must include both nonemptiness of the subset and membership of the least element in that subset.
- If asked to prove the theoretical formulation of induction, give the least-counterexample argument rather than merely restating the principle.
- If asked to derive the practical formulation, introduce $X_P$ and verify all hypotheses before invoking theoretical induction.

These are revision suggestions, not announced examination questions.

## 11. Editorial Notes and Source Checks

- All ten numbered pages are represented in their original order.
- Page 1: the two original functions are preserved. The domain of the derivative formula for $|x|$ and the difference-quotient proof at $0$ are explicitly clarified.
- Page 2: the student/letter diagram establishes equality of surname initials, not surnames. The statement is corrected and the alphabet assumption made explicit. The brief exercise note at the top is retained with a caveat about its uncertain wording.
- Pages 2–3: the pigeonhole principle and the distinction between counting and constructive proofs are preserved. The finite-set formulation and its justification are editorial completions of the example. The crossed-out/deleted fragment on p. 3 is not treated as lecture content.
- Page 4: the prime-divisor argument is made explicit. The original construction $q=\prod_{i=1}^m p_i+1$ and the contradiction approach are retained.
- Page 5: the symbolic well-ordering definition is corrected to include the nonempty-subset restriction and least-element membership.
- Page 6: the three original examples are preserved, including $(3,5)$ as a counterexample subset. The phrase implying that every subset lacks a least element is corrected to the existence of one nonempty subset without a least element. The lower-bound observation for $\mathbb N$ is not treated as a sufficient proof of well-ordering.
- Page 7: the handwritten equation $m=n+1$ is corrected to $n=m+1$ to match the predecessor argument in p. 8. No claim is made about where the reversal originated.
- Page 8: the least missing element $a$ belongs to $Y=\mathbb N\setminus X$, not $X$; an inconsistent membership in the handwritten intermediate line is corrected. All other steps follow the original contradiction proof.
- Pages 9–10: the characteristic-set derivation of practical induction and the distinction between base case and inductive hypothesis are retained. The scope of the universal quantifier in the inductive step is made explicit.
- No new explicit Second Midterm question is identified in these pages. Strong induction is not included because it is not developed in the source.
