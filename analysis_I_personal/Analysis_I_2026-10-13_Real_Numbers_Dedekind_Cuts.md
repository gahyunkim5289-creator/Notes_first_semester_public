---
title: "Analysis I — Real Numbers via Dedekind Cuts"
course: "Analysis I"
date: 2026-10-13
language: en
tags:
  - analysis
  - real-numbers
  - dedekind-cuts
  - order
  - supremum
  - infimum
  - intervals
  - addition
---

# Analysis I — Real Numbers via Dedekind Cuts

**Lecture date:** Tuesday, 13 October 2026  
**Sections on the board:** I-5-1 (Dedekind Cut), I-5-2 (Real Numbers), I-5-3 (Basic Operations)

> [!info] Reconstruction policy
> This note follows the chronological order visible in the lecture photographs (approximately 13:08–14:31, 13 October 2026). The definitions, examples, theorem statements, and principal proof constructions are taken from the board. Explanatory steps and proofs not fully written on the board are explicitly labeled **Supplement**. The **Infimum Property** was assigned as an exercise; the **Addition** proof was requested as a verification, not shown as completed in the available photographs.
>
> Throughout, the elements of a Dedekind cut are **rational numbers**, whereas a Dedekind cut itself is regarded as a **real number**. These are different levels of objects.

## Lecture outline

1. **I-5-1:** Definition of a Dedekind cut; two examples and verification of the four axioms.
2. **I-5-2:** Definition of the real numbers as cuts; embedding of rational numbers; ordering and its properties.
3. Upper and lower bounds; supremum and infimum.
4. **Supremum Property:** existence and uniqueness, proved using the union of cuts.
5. **Infimum Property:** exercise.
6. Interval notation, including unbounded intervals.
7. **I-5-3:** Definition of addition of real numbers; verification that the result is a cut.

---

# I-5-1. Dedekind Cuts

## 1. Definition

**Definition (Dedekind cut).** A set $A\subseteq\mathbb Q$ is a **Dedekind cut** if it satisfies all four conditions:

1. **Nonempty:** $A\neq\varnothing$.
2. **Proper:** $A\neq\mathbb Q$.
3. **Downward closed:** For all $x,y\in\mathbb Q$,

   $$
   x<y\ \text{and}\ y\in A\quad\Longrightarrow\quad x\in A.
   $$

4. **No greatest element:** For every $x\in A$ there exists $y\in A$ such that $x<y$:

   $$
   \forall x\in A\ \exists y\in A:\ x<y.
   $$

**Interpretation.** A cut is a nonempty, proper *initial segment* of the ordered rational numbers, with no largest rational element. Condition 3 says that once a rational number belongs to the cut, every smaller rational number belongs to it as well. Condition 4 prevents the cut from containing its own greatest rational element.

> [!important] Do not confuse the last two conditions
> **Downward closed** means that elements *below* an included rational number must also be included. **No greatest element** means that from *every* included rational number one can move a little to the right while remaining in the cut.

## 2. Example 1: the cut at $3$

Let

$$
A=\{x\in\mathbb Q\mid x<3\}.
$$

We check each condition.

**(1) Nonempty.** For example, $0\in A$.

**(2) Proper.** $3\notin A$, so $A\neq\mathbb Q$.

**(3) Downward closed.** If $y\in A$ and $x<y$, then $x<y<3$; hence $x\in A$.

**(4) No greatest element.** Given $x\in A$, define

$$
y=\frac{x+3}{2}.
$$

Because $x<3$,

$$
x<\frac{x+3}{2}<3.
$$

Thus $y\in\mathbb Q$, $y\in A$, and $y>x$. Therefore $A$ is a Dedekind cut.

The construction $y=(x+3)/2$ uses the midpoint between $x$ and the excluded endpoint $3$.

## 3. Example 2: the cut associated with $\sqrt 2$

The board defines

$$
A=\{x\in\mathbb Q\mid x<0\ \text{or}\ x^2<2\}.
$$

This is the cut conventionally associated with $\sqrt2$. At this stage, the **cut itself** is the constructed real number; one need not assume that $\sqrt2$ has already been constructed as a real number.

### (1) Nonempty

Since $1^2=1<2$, we have $1\in A$. Therefore $A\neq\varnothing$.

### (2) Proper

Since $\frac32>0$ and

$$
\left(\frac32\right)^2=\frac94>2,
$$

we have $\frac32\notin A$. Thus $A\neq\mathbb Q$.

### (3) Downward closed

Suppose $x,y\in\mathbb Q$, $x<y$, and $y\in A$. We must prove $x\in A$.

- If $y<0$, then $x<y<0$, so $x\in A$.
- If $y\geq0$, membership $y\in A$ gives $y^2<2$.
  - If $x<0$, then $x\in A$ directly.
  - If $0\leq x<y$, then $x^2<y^2<2$, so $x\in A$.

Hence $A$ is downward closed.

### (4) No greatest element — the lecturer's contradiction argument

Assume, for contradiction, that $x_0$ is the **greatest element** of $A$.

Because $1\in A$, maximality implies $x_0\geq1>0$. Since $x_0\in A$ and $x_0>0$, its membership must come from

$$
x_0^2<2.
$$

Consider the rational number

$$
\boxed{x_1=\frac{2x_0+2}{x_0+2}.}
$$

We show both $x_1>x_0$ and $x_1\in A$.

**First, $x_1>x_0$.** Compute

$$
\begin{aligned}
x_1-x_0
&=\frac{2x_0+2}{x_0+2}-x_0\\
&=\frac{2x_0+2-x_0(x_0+2)}{x_0+2}\\
&=\frac{2-x_0^2}{x_0+2}>0.
\end{aligned}
$$

The numerator is positive because $x_0^2<2$; the denominator is positive because $x_0\geq1$.

**Second, $x_1\in A$.** Compute

$$
\begin{aligned}
x_1^2-2
&=\left(\frac{2x_0+2}{x_0+2}\right)^2-2\\
&=\frac{(2x_0+2)^2-2(x_0+2)^2}{(x_0+2)^2}\\
&=\frac{2(x_0^2-2)}{(x_0+2)^2}<0.
\end{aligned}
$$

Thus $x_1^2<2$. Also $x_1\in\mathbb Q$, so $x_1\in A$.

But $x_1\in A$ and $x_1>x_0$ contradict the assumption that $x_0$ is the greatest element of $A$. Therefore $A$ has no greatest element.

Consequently, $A$ is a Dedekind cut. $\square$

> [!note] Why this proof is interesting
> The transformation $x\mapsto(2x+2)/(x+2)$ produces a *larger rational approximation* that still satisfies $x^2<2$. The argument does not need a previously defined real number $\sqrt2$.

**Supplement — direct verification for negative inputs.** If one wants a direct witness for condition 4 instead of a contradiction argument, take $y=x/2$ when $x<0$. Then $x<y<0$, hence $y\in A$. For $x\geq0$, the lecturer's formula above gives a suitable $y$.

---

# I-5-2. Real Numbers

## 4. Constructing $\mathbb R$

**Definition (real numbers).** The set of real numbers is defined by

$$
\boxed{\mathbb R=\{A\subseteq\mathbb Q\mid A\text{ is a Dedekind cut}\}.}
$$

Thus, in this construction, **a real number is a particular subset of $\mathbb Q$** satisfying the four axioms above.

### Identification of rational numbers

Every rational number $q\in\mathbb Q$ defines a Dedekind cut

$$
\boxed{\widehat q=\{x\in\mathbb Q\mid x<q\}.}
$$

The map

$$
\iota:\mathbb Q\longrightarrow\mathbb R,
\qquad q\longmapsto\widehat q
$$

identifies the rational numbers with a subset of the constructed real numbers. The hat $\widehat q$ is used **in these notes** to distinguish the rational number $q$ from its corresponding cut; the board used an identification notation.

**Supplement — why $\widehat q$ is a cut.** It is nonempty (for example $q-1\in\widehat q$), proper ($q\notin\widehat q$), and downward closed. For $x<q$, the rational midpoint $(x+q)/2$ belongs to $\widehat q$ and is greater than $x$, so there is no greatest element.

From now on, as in the lecture, we may write $q\in\mathbb R$ informally instead of $\widehat q\in\mathbb R$, once this identification is understood.

## 5. Order on the real numbers

**Definition (strict order).** For $\alpha,\beta\in\mathbb R$, define

$$
\boxed{\alpha<\beta\quad\Longleftrightarrow\quad\alpha\subsetneq\beta.}
$$

Here $\alpha\subsetneq\beta$ means $\alpha\subseteq\beta$ and $\alpha\neq\beta$: **proper inclusion**, not mere inclusion.

**Definition (nonstrict order).** Set

$$
\boxed{\alpha\leq\beta\quad\Longleftrightarrow\quad
\alpha<\beta\ \text{or}\ \alpha=\beta.}
$$

Equivalently,

$$
\boxed{\alpha\leq\beta\quad\Longleftrightarrow\quad\alpha\subseteq\beta.}
$$

### Properties of $<$

The board lists **transitivity**, **irreflexivity**, and **trichotomy**.

1. **Transitivity:** If $\alpha<\beta$ and $\beta<\gamma$, then $\alpha<\gamma$.
2. **Irreflexivity:** $\alpha\not<\alpha$ for every $\alpha\in\mathbb R$.
3. **Trichotomy:** For every $\alpha,\beta\in\mathbb R$, exactly one holds:

   $$
   \alpha<\beta,\qquad\alpha=\beta,\qquad\beta<\alpha.
   $$

**Supplement — why trichotomy holds for cuts.** Transitivity and irreflexivity follow immediately from strict inclusion. Trichotomy is more substantial: arbitrary subsets need not be comparable by inclusion, but Dedekind cuts are.

Suppose $\alpha\not\subseteq\beta$. Choose $a\in\alpha\setminus\beta$. For any $b\in\beta$, we must have $b<a$: otherwise $a\leq b$, and downward closure of $\beta$ would imply $a\in\beta$, a contradiction. Since $b<a$ and $a\in\alpha$, downward closure of $\alpha$ gives $b\in\alpha$. Thus $\beta\subseteq\alpha$, and the inclusion is strict because $a\in\alpha\setminus\beta$. Therefore $\beta<\alpha$. Consequently, two cuts are always comparable.

### Properties of $\leq$

The board explicitly lists **reflexivity** and **transitivity**. In addition, antisymmetry follows from inclusion:

- **Reflexivity:** $\alpha\leq\alpha$.
- **Transitivity:** $\alpha\leq\beta\leq\gamma\Rightarrow\alpha\leq\gamma$.
- **Antisymmetry (Supplement):** If $\alpha\leq\beta$ and $\beta\leq\alpha$, then $\alpha=\beta$.

Thus $\leq$ is a total order on $\mathbb R$.

### Compatibility with rational order (Supplement)

If $p,q\in\mathbb Q$, then

$$
p<q\quad\Longleftrightarrow\quad\widehat p\subsetneq\widehat q.
$$

Therefore the ordering just defined on $\mathbb R$ agrees with the usual ordering of rational numbers under the identification $q\leftrightarrow\widehat q$.

---

# Bounds, Supremum, and Infimum

## 6. Upper and lower bounds

Let $S\subseteq\mathbb R$.

**Definition (bounded above).** The set $S$ is **bounded above** if there exists $\beta\in\mathbb R$ such that

$$
\forall\alpha\in S,\qquad\alpha\leq\beta.
$$

Such a $\beta$ is an **upper bound** of $S$. An upper bound need not belong to $S$.

**Definition (bounded below).** The set $S$ is **bounded below** if there exists $\gamma\in\mathbb R$ such that

$$
\forall\alpha\in S,\qquad\gamma\leq\alpha.
$$

Such a $\gamma$ is a **lower bound** of $S$.

**Examples from the board.** The finite set $S=\{1,2,3\}$ is bounded above (e.g. by $3$ or $4$). The set $\mathbb N$, regarded as a subset of $\mathbb R$, is not bounded above. The latter uses the Archimedean fact that arbitrarily large natural numbers exist; a proof of that fact was not visible in this lecture's photographs.

## 7. Supremum and infimum

**Definition (supremum).** Suppose $S\subseteq\mathbb R$ is bounded above. A real number $M$ is the **supremum** (least upper bound) of $S$ if

1. $M$ is an upper bound of $S$; and
2. $M\leq B$ for every upper bound $B$ of $S$.

We write

$$
\boxed{M=\sup S.}
$$

**Definition (infimum).** Suppose $S\subseteq\mathbb R$ is bounded below. A real number $m$ is the **infimum** (greatest lower bound) of $S$ if

1. $m$ is a lower bound of $S$; and
2. $L\leq m$ for every lower bound $L$ of $S$.

We write

$$
\boxed{m=\inf S.}
$$

> [!important] Greatest element vs. supremum
> A **greatest element** of $S$ must belong to $S$. A **supremum** is a real upper bound and need not belong to $S$. For example, $\sup(0,1)=1$, but $(0,1)$ has no greatest element.

## 8. The Supremum Property

**Theorem (Supremum Property / Least Upper Bound Property).**

> Every **nonempty** subset $S\subseteq\mathbb R$ that is **bounded above** has a **unique supremum** in $\mathbb R$.

The central construction written on the board is

$$
\boxed{\mu:=\bigcup_{\alpha\in S}\alpha.}
$$

Because each $\alpha\in S$ is a subset of $\mathbb Q$, the union $\mu$ is also a subset of $\mathbb Q$. We must prove (i) $\mu$ is a Dedekind cut and hence a real number, and (ii) it is the least upper bound of $S$.

### Proof, Part I: $\mu$ is a Dedekind cut

Let $S\neq\varnothing$ and choose an upper bound $\beta\in\mathbb R$ of $S$. Then

$$
\forall\alpha\in S,\quad\alpha\subseteq\beta.
$$

**(1) $\mu\neq\varnothing$.** Since $S$ is nonempty, choose $\alpha_0\in S$. As $\alpha_0$ is a Dedekind cut, it contains some rational $q$. Then

$$
q\in\alpha_0\subseteq\mu,
$$

so $\mu$ is nonempty.

**(2) $\mu\neq\mathbb Q$.** Since $\beta$ is an upper bound,

$$
\mu=\bigcup_{\alpha\in S}\alpha\subseteq\beta.
$$

But $\beta$ is a Dedekind cut, hence $\beta\neq\mathbb Q$. Therefore $\mu\neq\mathbb Q$.

**(3) $\mu$ is downward closed.** Suppose $x,y\in\mathbb Q$, $x<y$, and $y\in\mu$. By the definition of union, there is some $\alpha_0\in S$ such that $y\in\alpha_0$. Because $\alpha_0$ is downward closed,

$$
x\in\alpha_0\subseteq\mu.
$$

Thus $\mu$ is downward closed.

**(4) $\mu$ has no greatest element.** Let $x\in\mu$. There is some $\alpha_0\in S$ with $x\in\alpha_0$. Since $\alpha_0$ has no greatest element, there exists $y\in\alpha_0$ with $x<y$. Hence

$$
y\in\alpha_0\subseteq\mu,
$$

so $\mu$ has no greatest element.

All four axioms hold. Consequently,

$$
\boxed{\mu\in\mathbb R.}
$$

### Proof, Part II: $\mu$ is the least upper bound

**(5) $\mu$ is an upper bound of $S$.** For every $\alpha\in S$,

$$
\alpha\subseteq\bigcup_{\gamma\in S}\gamma=\mu.
$$

Thus $\alpha\leq\mu$ for every $\alpha\in S$.

**(6) $\mu$ is the least upper bound.** Let $\gamma\in\mathbb R$ be any upper bound of $S$. Then $\alpha\subseteq\gamma$ for every $\alpha\in S$. Taking the union gives

$$
\mu=\bigcup_{\alpha\in S}\alpha\subseteq\gamma.
$$

Therefore $\mu\leq\gamma$. Since this holds for every upper bound $\gamma$, the upper bound $\mu$ is the **least** one. Hence

$$
\boxed{\mu=\sup S=\bigcup_{\alpha\in S}\alpha.}
$$

### Proof, Part III: uniqueness

Suppose $M_1$ and $M_2$ are both suprema of $S$. Since $M_1$ is the least upper bound and $M_2$ is an upper bound,

$$
M_1\leq M_2.
$$

Interchanging their roles gives $M_2\leq M_1$. By antisymmetry,

$$
\boxed{M_1=M_2.}
$$

This completes the proof. $\square$

> [!important] Main mathematical idea of the lecture
> **Completeness is built into the construction:** for a nonempty bounded-above family of real numbers (cuts), the union of all their rational members is again a cut, and it is exactly their supremum. This is why the construction gives the real numbers a property that the rational numbers alone do not have.

## 9. Exercise: Infimum Property

The board marks the **Infimum Property** as an exercise, rather than showing its full proof.

**Claim.** Every nonempty subset $S\subseteq\mathbb R$ that is bounded below has a unique infimum.

### Supplement — solution using the Supremum Property

Let

$$
L:=\{\ell\in\mathbb R\mid \ell\leq s\text{ for every }s\in S\}
$$

be the set of all lower bounds of $S$.

Because $S$ is bounded below, $L\neq\varnothing$. Since $S\neq\varnothing$, choose $s_0\in S$. Every $\ell\in L$ satisfies $\ell\leq s_0$, so $L$ is bounded above.

By the Supremum Property, $m:=\sup L$ exists. For each $s\in S$, the number $s$ is an upper bound of $L$, hence $m\leq s$. Thus $m$ is a lower bound of $S$, so $m\in L$. Furthermore, by the definition of supremum, every $\ell\in L$ satisfies $\ell\leq m$. Therefore $m$ is the greatest lower bound of $S$:

$$
\boxed{m=\inf S=\sup L.}
$$

Uniqueness follows from antisymmetry, exactly as for the supremum. $\square$

> [!warning] A tempting but incorrect formula
> In general, $\inf S$ is **not** simply $\bigcap_{\alpha\in S}\alpha$: the intersection may have a greatest rational element and thus fail to be a Dedekind cut. For example, if $S=\{\widehat{1/n}:n\in\mathbb N\}$, then $\bigcap S=\{q\in\mathbb Q:q\leq0\}$, which contains its greatest element $0$. The correct infimum is $\widehat0=\{q\in\mathbb Q:q<0\}$.

---

# Intervals

## 10. Finite intervals

Let $a,b\in\mathbb R$ with $a<b$.

| Name | Notation | Set-builder definition |
|---|---|---|
| **Closed interval** | $[a,b]$ | $\{x\in\mathbb R\mid a\leq x\leq b\}$ |
| **Left-closed, right-open** | $[a,b)$ | $\{x\in\mathbb R\mid a\leq x<b\}$ |
| **Left-open, right-closed** | $(a,b]$ | $\{x\in\mathbb R\mid a<x\leq b\}$ |
| **Open interval** | $(a,b)$ | $\{x\in\mathbb R\mid a<x<b\}$ |

Square brackets mean that the corresponding endpoint is included; round parentheses mean that it is excluded.

## 11. Unbounded intervals

For $a\in\mathbb R$:

$$
\begin{aligned}
[a,+\infty)&=\{x\in\mathbb R\mid a\leq x\},\\
(a,+\infty)&=\{x\in\mathbb R\mid a<x\},\\
(-\infty,a]&=\{x\in\mathbb R\mid x\leq a\},\\
(-\infty,a)&=\{x\in\mathbb R\mid x<a\}.
\end{aligned}
$$

Also,

$$
(-\infty,+\infty)=\mathbb R.
$$

The board notes that $+\infty$ and $-\infty$ are **not real numbers**. They are symbols indicating that an interval extends indefinitely; consequently, infinity is never enclosed in a square bracket.

**Boundedness reminder.** The intervals $[a,+\infty)$ and $(a,+\infty)$ are bounded below but not bounded above; the intervals $(-\infty,a]$ and $(-\infty,a)$ are bounded above but not bounded below.

---

# I-5-3. Basic Operations

## 12. Addition of real numbers

The final board section begins the construction of arithmetic on Dedekind cuts.

**Definition (addition).** If $\alpha,\beta\in\mathbb R$, define

$$
\boxed{
\alpha+\beta
:=\{a+b\mid a\in\alpha,\ b\in\beta\}.
}
$$

Here $a,b\in\mathbb Q$, so $a+b\in\mathbb Q$. The board explicitly asks us to **verify that $\alpha+\beta$ is a Dedekind cut**. The available photographs show this definition and the verification request, not a completed verification.

### Supplement — verification that $\alpha+\beta$ is a Dedekind cut

Put

$$
C:=\{a+b\mid a\in\alpha,\ b\in\beta\}.
$$

**(1) Nonempty.** Choose $a\in\alpha$ and $b\in\beta$, possible because both cuts are nonempty. Then $a+b\in C$, so $C\neq\varnothing$.

**(2) Proper.** Since $\alpha\neq\mathbb Q$ and $\beta\neq\mathbb Q$, choose rational numbers $A\notin\alpha$ and $B\notin\beta$. Every $a\in\alpha$ satisfies $a<A$: otherwise, if $a\geq A$, downward closure (or equality) would force $A\in\alpha$. Likewise, every $b\in\beta$ satisfies $b<B$. Therefore

$$
a+b<A+B\qquad(a\in\alpha,\ b\in\beta).
$$

In particular, $A+B\notin C$, so $C\neq\mathbb Q$.

**(3) Downward closed.** Let $t\in C$ and $s\in\mathbb Q$ satisfy $s<t$. Write $t=a+b$ for some $a\in\alpha$, $b\in\beta$. Set $a':=s-b$. Then

$$
a'=s-b<t-b=a,
$$

so $a'\in\alpha$ by downward closure. As $s=a'+b$ with $a'\in\alpha$ and $b\in\beta$, we have $s\in C$.

**(4) No greatest element.** Let $t=a+b\in C$, where $a\in\alpha$ and $b\in\beta$. Since $\alpha$ has no greatest element, choose $a'\in\alpha$ with $a'>a$. Then

$$
t'=a'+b\in C,\qquad t'>t.
$$

Thus $C$ has no greatest element.

All four conditions hold, so

$$
\boxed{\alpha+\beta\in\mathbb R.}
$$

This proves that addition is **well-defined** on the constructed real numbers. $\square$

### Supplement — consistency with rational addition

For $p,q\in\mathbb Q$, the construction agrees with ordinary rational addition:

$$
\boxed{\widehat p+\widehat q=\widehat{p+q}.}
$$

To see $\widehat p+\widehat q\subseteq\widehat{p+q}$, note that $a<p$ and $b<q$ imply $a+b<p+q$.

Conversely, if $t<p+q$, then $t-q<p$. By density of $\mathbb Q$, choose a rational $a$ with

$$
t-q<a<p.
$$

Put $b=t-a$. Then $b<q$ and $t=a+b$. Thus $t\in\widehat p+\widehat q$, proving the reverse inclusion.

---

# Final Review

## 13. Definitions and theorems to know

| Term | Precise mathematical content |
|---|---|
| **Dedekind cut** | Nonempty proper subset of $\mathbb Q$; downward closed; no greatest element |
| **Real number** | A Dedekind cut of $\mathbb Q$ |
| **Rational identification** | $q\mapsto\widehat q=\{x\in\mathbb Q:x<q\}$ |
| **Strict order** | $\alpha<\beta\iff\alpha\subsetneq\beta$ |
| **Nonstrict order** | $\alpha\leq\beta\iff\alpha\subseteq\beta$ |
| **Upper bound** | $\beta\in\mathbb R$ with $\alpha\leq\beta$ for all $\alpha\in S$ |
| **Lower bound** | $\gamma\in\mathbb R$ with $\gamma\leq\alpha$ for all $\alpha\in S$ |
| **Supremum** | Least upper bound |
| **Infimum** | Greatest lower bound |
| **Supremum Property** | Every nonempty bounded-above $S\subseteq\mathbb R$ has a unique supremum |
| **Supremum construction** | $\sup S=\bigcup_{\alpha\in S}\alpha$ |
| **Addition** | $\alpha+\beta=\{a+b:a\in\alpha,\ b\in\beta\}$ |

## 14. Proofs and exercises covered

- **Board example:** Verify that $\{q\in\mathbb Q:q<3\}$ is a cut.
- **Board example:** Verify that $\{q\in\mathbb Q:q<0\text{ or }q^2<2\}$ is a cut, including the rational transformation $x\mapsto(2x+2)/(x+2)$.
- **Board-listed properties, proofs supplemented here:** Order is transitive, irreflexive, and satisfies trichotomy; $\leq$ is reflexive and transitive.
- **Board theorem and proof:** The Supremum Property, using a union of cuts; uniqueness of the supremum.
- **Board exercise, solution supplemented here:** The Infimum Property.
- **Board definition and verification prompt, proof supplemented here:** Addition of Dedekind cuts.

## 15. Lecture boundaries and transcription notes

1. The photographs are dated **13 October 2026**; this is the lecture date used here.
2. The first two cut examples, the rational approximation $x_1=(2x_0+2)/(x_0+2)$, the union construction of the supremum, the interval definitions, and the definition of addition are legible and mathematically consistent.
3. The order properties were **listed** on the board. The complete comparability/trichotomy proof in Section 5 is a **Supplement**, not a verbatim transcription.
4. The **Infimum Property** appears as an **exercise** on the board; its proof in Section 9 is a **Supplement**.
5. The available photographs end with the definition of addition and the instruction to verify that it defines a cut. The verification and rational-addition compatibility proofs in Section 12 are **Supplements**.
6. No subsequent definitions of subtraction, multiplication, division, or field axioms were legibly shown in the supplied photographs; none are attributed to this lecture.

---

**Central logical progression:**

$$
\boxed{
\text{Dedekind cuts of }\mathbb Q
\ \longrightarrow\ \mathbb R
\ \longrightarrow\ \text{order by inclusion}
\ \longrightarrow\ \text{Supremum Property}
\ \longrightarrow\ \text{arithmetic on cuts}.
}
$$
