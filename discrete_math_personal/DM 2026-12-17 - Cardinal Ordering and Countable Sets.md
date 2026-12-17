---
title: "Discrete Mathematics 1 — Cardinal Ordering and Countable Sets"
date: 2026-12-17
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - cardinality
  - set-theory
  - countability
  - axiom-of-choice
  - second-midterm
aliases:
  - "DM 12-17"
source: "19 whiteboard photographs and 11 numbered pages of the student's handwritten lecture notes"
---

# Discrete Mathematics 1 — 17 December 2026

> [!abstract] Lecture outline
> Comparison of sets by injections; reflexivity and transitivity; Schröder–Bernstein theorem and the Axiom of Choice; independence of cardinal comparison from representatives; infinitude of the natural numbers; comparison of an infinite set with $\mathbb N$; aleph-zero and countable sets; surjections and cardinality; countable unions and Cantor's first diagonal argument.

Previous lecture: [[DM 2026-12-11 - Finite Cardinality and Ordering Between Sets]].

Notation: $\mathbb N=\{0,1,2,\ldots\}$ and $\ulcorner n\urcorner=\{0,\ldots,n-1\}$, with $\ulcorner0\urcorner=\varnothing$. We use $\preceq$ for comparison of sets by injections, and $\leq$ for comparison of their cardinalities, as in the previous note.

> [!note] Sources and date
> The archive is named `2026 12 16 dm.zip`, but the whiteboard photographs display 17 December 2026. The note uses the photographed lecture date, provisionally. The 11 handwritten pages and 19 board photographs are in reverse order in the archive. References below use the handwritten page numbers and board identifiers B01–B19 in chronological order (see the source register). Board evidence takes priority when the same calculation is recorded in both sources. Handwritten material fills gaps in the photographs. Editorial corrections and supplementary arguments are distinguished from the recorded lecture. No new exercise set is added.

## 1. Ordering Between Sets

*Source: B01; handwritten p. 1. Continuation of the lecture of 11 December.*

> [!definition] Comparison by injections
> For sets $X,Y$, write
> $$
> X\preceq Y\iff (\exists f:X\to Y)(f\text{ is injective}).
> $$

For finite sets, this corresponds to ordinary numerical comparison:

$$
X\preceq Y\iff |X|\leq |Y|.
$$

The lecture begins by asking two questions.

1. Is $\preceq$ a partial ordering? Is it total?
2. Can we define an order between cardinals, i.e. between the equivalence classes determined by equinumerosity, in such a way that the definition does not depend on the representative sets?

The first question requires care about the objects being compared. We begin with properties of the relation on sets; the precise order on cardinalities is established after answering the second question.

### 1.1 Reflexivity

*Source: B02; handwritten p. 1.*

For every set $X$, the identity map

$$
\operatorname{id}_X:X\to X,\qquad x\mapsto x
$$

is injective. Hence $X\preceq X$. This proves reflexivity.

### 1.2 Transitivity

*Source: B02 and handwritten p. 2 (completion of the argument).* 

Suppose $X\preceq Y$ and $Y\preceq Z$. There are injections

$$
f:X\to Y,\qquad g:Y\to Z.
$$

Their composition

$$
X\xrightarrow{f}Y\xrightarrow{g}Z,
\qquad h:=g\circ f:X\to Z
$$

is injective. Indeed, if $h(x)=h(x')$, then $g(f(x))=g(f(x'))$; injectivity of $g$ gives $f(x)=f(x')$, and injectivity of $f$ gives $x=x'$.

Therefore $X\preceq Z$, proving transitivity. $\square$

### 1.3 Schröder–Bernstein theorem

*Source: B03–B04, B06; handwritten pp. 2–3.*

> [!important] Theorem — Schröder–Bernstein (stated)
> For any sets $X$ and $Y$,
> $$
> (X\preceq Y\land Y\preceq X)\implies |X|=|Y|.
> $$
> Equivalently, if there are injections $X\to Y$ and $Y\to X$, then there exists a bijection $X\to Y$.

The converse follows immediately because a bijection and its inverse are injective.

The board directs students to the textbook for the proof. The handwritten note also records that the proof will not be developed in this lecture. Thus this result is used without proof here.

> [!warning] Source clarification — Antisymmetry
> The board describes this as showing antisymmetry of the comparison relation and subsequently calls the resulting structure a poset. Its displayed conclusion, however, is equality of **cardinalities**, not equality of sets. On arbitrary sets $\preceq$ is only a preorder (reflexive and transitive), because mutual injections do not imply literal equality of sets.
>
> For example, $\{0\}\preceq\{1\}$ and $\{1\}\preceq\{0\}$, but $\{0\}\ne\{1\}$. Schröder–Bernstein supplies antisymmetry on cardinalities once comparison of cardinalities is well-defined. This matches the board's remark that the conclusion will be clarified after the second question.

### 1.4 Total comparability

*Source: B04; handwritten p. 3.*

The next question is whether every two sets are comparable, i.e. whether

$$
X\preceq Y\quad\text{or}\quad Y\preceq X.
$$

The lecturer answers affirmatively using the Axiom of Choice. No proof of total comparability is recorded here; the board indicates that the meaning of the axiom will be discussed later.

> [!note] Foundational clarification (supplementary)
> Schröder–Bernstein holds in ZF without the Axiom of Choice. Total comparability of arbitrary cardinalities is a different result: in ZF it is equivalent to the Axiom of Choice. These roles should not be conflated. The relation on sets remains a preorder even when it is total.

## 2. Passing from Sets to Cardinalities

*Source: B05–B07; handwritten pp. 3–4.*

Suppose $A\preceq B$. If $A'$ and $B'$ are other representatives of the equinumerosity classes of $A$ and $B$, respectively, does $A'\preceq B'$ hold as well?

An affirmative answer allows us to compare the cardinalities $|A|$ and $|B|$ rather than the particular sets chosen to represent them.

> [!important] Proposition — Independence of representatives
> Let $A,A',B,B'$ be sets with $|A|=|A'|$ and $|B|=|B'|$. Then
> $$
> A\preceq B\iff A'\preceq B'.
> $$
> Equivalently, an injection $A\to B$ exists if and only if an injection $A'\to B'$ exists.

### 2.1 Construction of the injection

**Proof ($\Rightarrow$).** Suppose $f:A\to B$ is injective. By the hypotheses, there are bijections

$$
\theta:A\to A',\qquad \varphi:B\to B'.
$$

The diagram in the lecture is reconstructed as follows:

$$
\begin{array}{ccc}
A & \xrightarrow{f} & B\\
\downarrow\scriptstyle\theta & & \downarrow\scriptstyle\varphi\\
A' & \xrightarrow{h} & B'
\end{array}
$$

We want to construct $h:A'\to B'$. Start with an element of $A'$, use the inverse bijection $\theta^{-1}$ to enter $A$, apply the given injection $f$, and finally apply $\varphi$.

Thus define

$$
\boxed{h=\varphi\circ f\circ\theta^{-1}.}
$$

Every factor in this composition is injective, so $h$ is injective. Hence $A'\preceq B'$.

### 2.2 Recovering the original injection

**Proof ($\Leftarrow$).** Conversely, suppose $h:A'\to B'$ is injective. Using the same bijections, define

$$
f=\varphi^{-1}\circ h\circ\theta:A\to B.
$$

Again, every factor is injective, so $f$ is injective. Consequently $A\preceq B$. Both directions have been proved. $\square$

> [!note] Why composition is the natural construction
> The goal is not to compare the elements of $A$ directly with those of $A'$. The bijections transport the injection between the representatives. The inverse on the left and the direct bijection on the right are forced by the required domain and codomain of $h$. The reverse implication uses the opposite transport.

### 2.3 The induced order on cardinalities

> [!definition] Comparison of cardinalities
> We define
> $$
> |A|\leq |B|\iff A\preceq B.
> $$

The proposition establishes that this is independent of the chosen representatives. Reflexivity and transitivity follow from the corresponding properties of $\preceq$. Schröder–Bernstein gives

$$
(|A|\leq|B|\land |B|\leq|A|)\implies |A|=|B|.
$$

Thus the relation on cardinalities is a partial order, and with the Axiom of Choice it is total.

> [!note] Terminology
> The lecture refers informally to equivalence classes of equinumerous sets. As explained in the 10 and 11 December notes, the collection of all sets is a proper class; this language does not require the collection itself to be a set. On any set-sized collection the ordinary quotient by equinumerosity is available, and the same independence-of-representatives proof applies.

## 3. The Natural Numbers Are Infinite

*Source: B08–B09; handwritten p. 5.*

> [!important] Theorem
> $\mathbb N$ is infinite.

Recall that a set $X$ is finite precisely when it admits a bijection from $\ulcorner n\urcorner$ for some $n\in\mathbb N$. For finite $X$, the natural number $n$ is unique and equals $|X|$, by the previous lecture.

The strategy in this lecture is stronger than merely ruling out a particular bijection: show that **every** map from a canonical finite set to $\mathbb N$ fails to be surjective.

**Proof.** Fix an arbitrary $n\in\mathbb N$ and a function

$$
f:\ulcorner n\urcorner\to\mathbb N.
$$

To disprove surjectivity, we must exhibit an element of $\mathbb N$ which is not the image of any element of $\ulcorner n\urcorner$.

Define, as on the board,

$$
a:=1+\sum_{i=0}^{n-1}f(i)
=1+f(0)+f(1)+\cdots+f(n-1).
$$

Here the sum is $0$ if $n=0$. Since all the terms belong to $\mathbb N$, $a\in\mathbb N$. Moreover, for every $j\in\ulcorner n\urcorner$,

$$
a-f(j)=1+\sum_{\substack{0\leq i<n\\i\ne j}}f(i)\geq1.
$$

Therefore $a>f(j)$ for every such $j$, so

$$
a\notin\operatorname{Ran}(f)
=\{f(i):i\in\ulcorner n\urcorner\}.
$$

If $n=0$, the range is empty and $a=1$ also lies outside it.

Hence $f$ is not surjective. Because both $n$ and $f$ were arbitrary, there is no bijection $\ulcorner n\urcorner\to\mathbb N$ for any $n\in\mathbb N$. Thus $\mathbb N$ is infinite. $\square$

> [!note] Why add $1$?
> The handwritten note specifically questions the purpose of this term. The sum without $1$ is merely at least as large as each summand, and may equal one of them (for example if all other summands are zero). Adding $1$ gives a strict inequality with every possible image. The construction provides a witness for the negation of surjectivity, not just a numerical estimate.

> [!warning] Notation correction
> The board and notebook write the range using a union of $f(i)$ without singleton braces. The range is $\{f(i):0\leq i<n\}$, equivalently $\bigcup_{i=0}^{n-1}\{f(i)\}$. We retain the sum-plus-one proof rather than substituting a different proof using a maximum.

## 4. Every Infinite Set Contains a Copy of the Natural Numbers

*Source: handwritten p. 6 (inclusion observation); B10–B12 and handwritten pp. 6–7 (theorem and proof).* 

If $X\subseteq Y$, the inclusion map $i:X\to Y$, $i(x)=x$, is injective. Consequently

$$
X\subseteq Y\implies X\preceq Y\implies |X|\leq|Y|.
$$

This works for both finite and infinite sets. The converse does not assert literal inclusion: an injection identifies $X$ with a subset of $Y$, namely its image.

> [!important] Theorem — Comparison with $\mathbb N$
> Assuming the Axiom of Choice, if $X$ is infinite, then
> $$
> \mathbb N\preceq X,
> \qquad\text{equivalently}\qquad
> |\mathbb N|\leq |X|.
> $$

### 4.1 The inductive construction in the lecture

**Proof.** We construct an injection $f:\mathbb N\to X$ by choosing distinct elements of $X$ successively.

**(i) Base case.** Since $X$ is infinite, $X\ne\varnothing$. Choose $x_0\in X$ and define $f(0)=x_0$.

**(ii) Extension step.** Suppose $x_0,\ldots,x_m$ have already been chosen in such a way that the partial map

$$
f_m:\{0,1,\ldots,m\}\to X,
\qquad f_m(i)=x_i
$$

is injective.

As the domain is finite and $X$ is infinite, $f_m$ cannot be surjective: otherwise $f_m$ would be a bijection, contradicting infinitude of $X$. Hence

$$
X\setminus\{x_0,\ldots,x_m\}\ne\varnothing.
$$

Choose

$$
x_{m+1}\in X\setminus\{x_0,\ldots,x_m\}
$$

and extend the map by defining $f_{m+1}(m+1)=x_{m+1}$ and $f_{m+1}(i)=f_m(i)$ for $0\leq i\leq m$. The resulting map is again injective, because the new image differs from every earlier image.

Continuing these compatible extensions gives a map $f:\mathbb N\to X$ with $f(i)=x_i$. Whenever $i<j$, the choice of $x_j$ ensures $x_i\ne x_j$. Thus $f$ is injective, proving $\mathbb N\preceq X$. $\square$

### 4.2 The role of the Axiom of Choice

> [!note] Rigorous completion of the recursive construction (supplementary)
> The board marks the Axiom of Choice at the first selection $x_0\in X$. Choosing a single element of a nonempty set does not require the axiom. The issue is making a coherent sequence of infinitely many choices. Induction establishes that each finite injective partial map can be extended; induction alone does not generally supply an entire infinite compatible chain in ZF.
>
> Under the Axiom of Choice, fix a choice function
> $$
> c:\mathcal P(X)\setminus\{\varnothing\}\to X,
> \qquad c(S)\in S.
> $$
> Then use recursion on $\mathbb N$:
> $$
> x_0=c(X),\qquad
> x_{m+1}=c\bigl(X\setminus\{x_0,\ldots,x_m\}\bigr).
> $$
> Every argument of $c$ is nonempty by the extension step. The recursive construction is therefore defined for every index, and gives the required injection. Equivalently, the union of the compatible partial maps is a function on $\mathbb N$.
>
> Dependent Choice suffices for this particular construction; full Choice is not claimed to be necessary for this theorem. Without a suitable choice principle, ZF does not in general establish that every infinite set is Dedekind-infinite (contains a countably infinite subset).

The proof uses the infinitude of $X$ to ensure that no finite list exhausts it. It does not claim that the resulting injection is surjective.

## 5. Cardinality of the Natural Numbers and Countable Sets

*Source: B13; handwritten p. 8 (countability definition and classification).* 

> [!definition] Aleph-zero
> The cardinality of $\mathbb N$ is denoted by the first Hebrew letter aleph with subscript zero:
> $$
> |\mathbb N|:=\aleph_0.
> $$
> It is pronounced *aleph-zero* or *aleph-nought*.

The board places the finite cardinals before the first infinite cardinal:

$$
0<1<2<\cdots<\aleph_0.
$$

Indeed, for each $n\in\mathbb N$ the inclusion $\ulcorner n\urcorner\hookrightarrow\mathbb N$ is injective, while Section 3 rules out a bijection between them. The preceding theorem shows that, in the choice framework of the lecture, no infinite cardinal is smaller than $\aleph_0$.

### 5.1 Countability

*Source: handwritten p. 8; the definition itself is not visible in the supplied board photographs.*

> [!definition] Countable set
> A set $X$ is countable if it is finite or equinumerous with $\mathbb N$.

Under the comparison results just established (and Choice), this is equivalent to

$$
\boxed{|X|\leq\aleph_0.}
$$

The classification is:

- $|X|<\aleph_0$: $X$ is finite;
- $|X|=\aleph_0$: $X$ is countably infinite, i.e. there exists a bijection $\mathbb N\to X$.

> [!note] Verification of the equivalence (editorial completion)
> Every finite set is equinumerous with a canonical finite set, so its cardinality is smaller than $\aleph_0$. Every set equinumerous with $\mathbb N$ has cardinality $\aleph_0$. Conversely, if $|X|\leq\aleph_0$ and $X$ is infinite, Section 4 gives $\aleph_0\leq|X|$. Schröder–Bernstein then gives $|X|=\aleph_0$.
>
> In the terminology of this course, countable includes the empty set and all finite sets. Some texts reserve the word for countably infinite sets; that is not the convention used here.

## 6. Summary of Cardinal Comparison Notation

*Source: B14 (right panel); handwritten p. 8.*

The lecture summarizes the notation as follows:

$$
\begin{aligned}
X\prec Y
&\iff X\preceq Y\ \land\ |X|\ne|Y|,\\
|X|\leq|Y|&\iff X\preceq Y,\\
|X|<|Y|&\iff X\prec Y.
\end{aligned}
$$

In particular, $X\subsetneq Y$ need not imply $|X|<|Y|$. Recall $\mathbb N\subsetneq\mathbb Z$ with $|\mathbb N|=|\mathbb Z|$ from 11 December.

## 7. Surjections and Cardinality

*Source: B14 (left panel); handwritten p. 9.*

The lecture asks how surjective maps affect cardinality, after considering injections and bijections.

The board states that there exists a surjection $f:X\to Y$ if and only if $|Y|\leq|X|$. The proof is described as involving the Axiom of Choice, equivalence relations induced by functions, and the so-called pseudo-functions. No complete proof appears on the supplied pages.

> [!important] Proposition — Surjections and comparison (statement, with the necessary qualification)
> Let $X,Y$ be sets with $Y\ne\varnothing$. Under the Axiom of Choice,
> $$
> (\exists f:X\to Y)(f\text{ is surjective})
> \iff |Y|\leq|X|.
> $$

> [!warning] Empty-codomain exception
> Without the assumption $Y\ne\varnothing$, the displayed biconditional from the board is false in general. For example, $|\varnothing|\leq|\{0\}|$, but no function $\{0\}\to\varnothing$ exists. If $X=Y=\varnothing$, the empty map is a surjection. Thus for arbitrary sets the implication from surjection to cardinal inequality remains valid under Choice, while the reverse requires $Y\ne\varnothing$ or $X=\varnothing$.

### 7.1 Equivalence relation induced by a function

The relation mentioned in the lecture is

$$
x\sim_f x'\iff f(x)=f(x'),\qquad x,x'\in X.
$$

Its equivalence classes are the nonempty fibers of $f$; for any $x\in X$,

$$
[x]_{\sim_f}=f^{-1}(\{f(x)\}).
$$

If $f$ is surjective, every $y\in Y$ has a nonempty fiber. Choosing a representative from each fiber provides the connection to the Axiom of Choice.

> [!note] Supplementary clarification
> The expression pseudo-functions is visible on the board, but a precise definition is not supplied. It is not assigned a new definition here. The following optional proof explains the relevant selection of preimages without attributing that proof to the lecture.

> [!example]- Supplementary proof of the proposition
> **Forward implication.** Let $f:X\to Y$ be surjective. For every $y\in Y$, the fiber $F_y=f^{-1}(\{y\})$ is nonempty. By Choice, select $s(y)\in F_y$ for all $y\in Y$. This defines $s:Y\to X$ with $f\circ s=\operatorname{id}_Y$.
>
> If $s(y)=s(y')$, applying $f$ gives $y=y'$. Hence $s$ is injective and $|Y|\leq |X|$.
>
> **Reverse implication.** Let $i:Y\to X$ be injective. Choose one fixed $y_0\in Y$ (possible since $Y\ne\varnothing$). Define
> $$
> p:X\to Y,\qquad p(x)=\begin{cases}
> i^{-1}(x),&x\in i(Y),\\
> y_0,&x\notin i(Y),
> \end{cases}
> $$
> where $i^{-1}:i(Y)\to Y$ is the inverse of the bijection obtained by restricting the codomain of $i$ to its image. For each $y\in Y$, $p(i(y))=y$. Thus $p$ is surjective. This direction requires no choice principle beyond selecting one element of a single nonempty set. $\square$

## 8. Intersections, Unions and Cartesian Products — Motivation

*Source: B15; handwritten p. 9.*

In preparation for defining operations between the new numbers (cardinals), the lecture turns to cardinalities of unions and Cartesian products of countable sets.

As a preliminary observation,

$$
A\cap B\subseteq A,\qquad A\cap B\subseteq B.
$$

The inclusion maps yield

$$
|A\cap B|\leq|A|,\qquad |A\cap B|\leq|B|.
$$

In particular, an intersection is countable if at least one of the two sets is countable. The second inequality and this consequence are editorial completions of the displayed inclusion argument.

The lecture then develops the union result below. No separate theorem on Cartesian products or definition of cardinal arithmetic is recorded in the supplied material.

## 9. Cantor's Theorem for Unions of Countable Sets

*Source: handwritten p. 10 (theorem statement); B16–B19 and handwritten pp. 10–11 (proof).* 

> [!important] Theorem — Countable union of countable sets
> Let $(X_n)_{n\in\mathbb N}$ be a family of countable sets and put
> $$
> X=\bigcup_{n\in\mathbb N}X_n.
> $$
> Then $X$ is countable, i.e.
> $$
> |X|\leq\aleph_0.
> $$

The handwritten theorem calls this Cantor's theorem for the union of countable sets. The proof uses what the lecturer calls the *first diagonal argument*.

### 9.1 Choosing enumerations of the sets

By countability, $|X_n|\leq\aleph_0=|\mathbb N|$. The preceding proposition therefore supplies, for every nonempty $X_n$, a surjection

$$
f_n:\mathbb N\to X_n.
$$

Thus for every $y\in X_n$ there is some $m\in\mathbb N$ such that $f_n(m)=y$. The aim is to construct one surjective map

$$
g:\mathbb N\to X
$$

by combining the maps $f_n$.

> [!note] Editorial completion — Empty members and simultaneous choices
> If $X=\varnothing$, it is finite, and the conclusion holds immediately. Otherwise fix $y_0\in X$. For each nonempty $X_n$, choose a surjection $f_n:\mathbb N\to X_n$; the simultaneous selection of these maps is permitted in the lecture's Choice framework. For an empty $X_n$, use a constant column with value $y_0$ instead. For convenience define maps $F_n:\mathbb N\to X$ by $F_n(m)=f_n(m)$ if $X_n\ne\varnothing$, and $F_n(m)=y_0$ otherwise. This handles empty members without changing the array-and-diagonal strategy.
>
> When all $X_n$ are nonempty, we may simply write $F_n=f_n$ (viewed as maps into $X$). The board presents this latter situation directly. A finite nonempty set can be listed with repetition; injectivity of these enumerations is not required.

### 9.2 The infinite matrix

The lecture arranges the images of the maps in an infinite array. In the nonempty case, its columns have the following form:

$$
\begin{array}{c|ccccc}
 &X_0&X_1&X_2&X_3&\cdots\\ \hline
0&f_0(0)&f_1(0)&f_2(0)&f_3(0)&\cdots\\
1&f_0(1)&f_1(1)&f_2(1)&f_3(1)&\cdots\\
2&f_0(2)&f_1(2)&f_2(2)&f_3(2)&\cdots\\
3&f_0(3)&f_1(3)&f_2(3)&f_3(3)&\cdots\\
\vdots&\vdots&\vdots&\vdots&\vdots&\ddots
\end{array}
$$

All elements of each $X_n$ occur in column $n$ because $f_n$ is surjective. If empty members are present, use the $F_n$ described above.

We cannot enumerate the columns one at a time: an infinite first column would never be completed. Instead, the lecturer crosses the array along its north-east to south-west diagonals.

### 9.3 First diagonal argument

The enumeration on the board begins

$$
\begin{aligned}
g(0)&=F_0(0),\\
g(1)&=F_1(0),\qquad g(2)=F_0(1),\\
g(3)&=F_2(0),\qquad g(4)=F_1(1),\qquad g(5)=F_0(2),\\
g(6)&=F_3(0),\qquad g(7)=F_2(1),\qquad g(8)=F_1(2),\qquad g(9)=F_0(3),\\
&\hspace{1em}\vdots
\end{aligned}
$$

The first three diagonals are explicitly listed on B19, and the continuation is indicated on B18. The position of $F_n(m)$ in the enumeration is made clear by the index array (editorial reconstruction):

$$
\begin{array}{c|rrrrr}
m\backslash n&0&1&2&3&4\\ \hline
0&0&1&3&6&10\\
1&2&4&7&11&16\\
2&5&8&12&17&23\\
3&9&13&18&24&31\\
4&14&19&25&32&40
\end{array}
$$

Every entry belongs to a finite diagonal determined by $n+m$. Reading these diagonals in increasing order covers every cell.

> [!note] Explicit indexing (supplementary)
> The diagonal $s=n+m$ contains $s+1$ entries. Its starting index is
> $$
> T_s=\sum_{j=1}^{s}j=\frac{s(s+1)}2.
> $$
> Along that diagonal, the row index $m$ increases from $0$ to $s$. Thus the board's traversal is expressed by
> $$
> \boxed{g(T_{n+m}+m)=F_n(m).}
> $$
> This defines a function on every natural number: given $k\in\mathbb N$, there is a unique $s$ such that $T_s\leq k<T_{s+1}$, since the triangular numbers increase strictly and are unbounded. Set $m=k-T_s$ and $n=s-m$. Then $0\leq m\leq s$, and $k=T_{n+m}+m$ with a unique pair $(n,m)$. The formula is an explicit completion of the photographed diagonal traversal, not a separate theorem attributed to the lecturer.

### 9.4 Surjectivity of the combined enumeration

**Proof (completion of the lecture argument).** Let $y\in X$ be arbitrary. By the definition of union, there is some $n\in\mathbb N$ such that $y\in X_n$. In particular, $X_n$ is nonempty. Surjectivity of $f_n$ gives $m\in\mathbb N$ such that

$$
F_n(m)=f_n(m)=y.
$$

The first diagonal argument visits this entry. More explicitly, with $k=T_{n+m}+m$,

$$
g(k)=F_n(m)=y.
$$

Since $y$ was arbitrary, $g:\mathbb N\to X$ is surjective. Applying the surjection proposition gives

$$
|X|\leq|\mathbb N|=\aleph_0.
$$

Thus the union is countable. $\square$

> [!note] Why a surjection is enough
> Elements may repeat within a column (finite sets), or appear in several different columns (overlap between sets). Consequently $g$ need not be injective. The goal is only to show $|X|\leq\aleph_0$, and surjectivity from $\mathbb N$ is sufficient. If the union is infinite, Section 4 and Schröder–Bernstein additionally give $|X|=\aleph_0$.

> [!warning] Source correction — One index in the handwritten sequence
> The student's final page appears to record $g(2)=f_1(1)$. B18–B19 clearly place the second noninitial entry at $f_0(1)$ and $f_1(1)$ at $g(4)$. The sequence above follows the board. The order of the diagonal entries, not the numerical values of the images, determines the indexing.

**End of recorded lecture.** The supplied board and handwritten notes end with this countable-union proof. No subsequent theorem about Cartesian products, uncountability or Cantor's second diagonal argument is recorded.

## 10. Supplementary Structural Connections

*The following observations clarify connections already present in the lecture. They are not additional recorded lecture results.*

### 10.1 Three maps and three cardinal comparisons

For sets $X,Y$, in the Choice framework and with the empty-set qualification for surjections:

| Type of map $X\to Y$ | Consequence |
| --- | --- |
| Injective | $\lvert X\rvert\leq\lvert Y\rvert$ |
| Surjective | $\lvert Y\rvert\leq\lvert X\rvert$ |
| Bijective | $\lvert X\rvert=\lvert Y\rvert$ |

These inequalities concern cardinalities, not literal inclusion or equality of the sets.

The independence-of-representatives proposition ensures that the choice of the particular sets does not matter. Schröder–Bernstein turns inequalities in both directions into equality of cardinalities. The surjection result makes enumeration a convenient way to establish upper bounds on cardinalities.

### 10.2 Two constructions in the lecture

The construction of $\mathbb N\to X$ for an infinite $X$ and the construction of $\mathbb N\to\bigcup_n X_n$ for countable $X_n$ have different goals.

| Construction | Required property | Reason |
| --- | --- | --- |
| Successively choose new elements of $X$ | Injective | Establish $\aleph_0\leq\lvert X\rvert$ |
| Traverse all diagonals of an array of enumerations | Surjective | Establish $\lvert\bigcup_nX_n\rvert\leq\aleph_0$ |

In the first construction, repetition is forbidden but covering all of $X$ is unnecessary. In the second, repetitions are harmless but every element must be covered.

### 10.3 The role of choice in the arguments

- Schröder–Bernstein: no Choice is required; the theorem is stated without proof in the lecture.
- Total comparison of arbitrary cardinalities: the lecture invokes the Axiom of Choice.
- Injection from $\mathbb N$ into an arbitrary infinite set: a choice principle ensures that the successive choices can be made coherently.
- Surjection to injection: choosing a representative in each nonempty fiber uses Choice for arbitrary families.
- Countable union: simultaneous selection of enumerations is legitimate under Choice. Given enumerations already, the diagonal traversal itself is explicit and requires no further choice.

## 11. Editorial Notes and Source Checks

The photographs were sorted by their filename order, which is reversed relative to the lecture. Board labels below run chronologically. Handwritten photographs were sorted by the circled page numbers. The following register identifies every photograph by its original filename suffix; all filenames begin with `179753671`.

| Board ID | Filename suffix | Recorded content |
| --- | --- | --- |
| B01 | 4380.jpg | Injection comparison; two motivating questions |
| B02 | 4368.jpg | Reflexivity and beginning of transitivity |
| B03 | 4358.jpg | Schröder–Bernstein statement and textbook reference |
| B04 | 4346.jpg | Poset discussion; totality and Choice |
| B05 | 4335.jpg | Motivation for independence of representatives |
| B06 | 4324.jpg | Proposition and beginning of proof; overlap with B03 |
| B07 | 4311.jpg | Composition diagram, forward and reverse constructions |
| B08 | 4298.jpg | Infinitude of $\mathbb N$; no finite surjection |
| B09 | 4286.jpg | Sum-plus-one witness and range argument |
| B10 | 4274.jpg | Injection into an arbitrary infinite set; base case |
| B11 | 4264.jpg | Finite partial injection and choice of a new element |
| B12 | 4253.jpg | Extension step and conclusion |
| B13 | 4232.jpg | Aleph-zero and finite cardinals |
| B14 | 4212.jpg | Strict cardinal comparison; surjection proposition and induced relation |
| B15 | 4196.jpg | Motivation for unions/products; intersection observation |
| B16 | 4184.jpg | Enumerations and infinite array |
| B17 | 4173.jpg | Close-up of surjectivity of individual enumerations |
| B18 | 4151.jpg | Diagonal markings and enumeration indices |
| B19 | 4139.jpg | First diagonal argument and final surjectivity conclusion |

| Handwritten page | Filename suffix | Main contribution |
| --- | --- | --- |
| 1 | 4130.jpg | Opening questions and reflexivity |
| 2 | 4121.jpg | Full transitivity argument; proof of S–B deferred |
| 3 | 4110.jpg | Totality and representative-independence motivation |
| 4 | 4099.jpg | Bijection diagram and transport of injections |
| 5 | 4087.jpg | Infinitude proof; question about adding $1$ |
| 6 | 4078.jpg | Inclusion observation; beginning of infinite-set construction |
| 7 | 4069.jpg | Inductive extension and student's Choice question |
| 8 | 4060.jpg | Aleph-zero; countable-set definition; notation summary |
| 9 | 4050.jpg | Surjections, induced equivalence relation, motivation for unions |
| 10 | 4039.jpg | Countable-union theorem statement and array construction |
| 11 | 4029.jpg | Diagonal traversal and conclusion |

Principal editorial decisions:

- The literal poset wording is qualified: the comparison on sets is a preorder, and antisymmetry applies to cardinalities. The board explicitly anticipates clarification after the representative-independence question.
- The transitivity completion and countability definition are recovered from the student's notes where the photographed boards do not contain the full text. The countable-union theorem's heading and hypothesis are recovered from p. 10.
- The range in the infinitude proof is written as a set of images, and the sum-plus-one witness is justified also for the empty domain.
- The infinite-set construction preserves the lecture's successive extension strategy. The choice-function formulation is explicitly supplementary, separating one finite selection from infinitely many compatible selections.
- The surjection proposition is corrected for the empty codomain; the full proof is kept in a collapsed supplement because it is not recorded on the board or in the notebook.
- The countable-union proof treats empty members separately, states the simultaneous-choice assumption, and follows the exact north-east to south-west traversal on the board. The triangular indexing formula is additional formalization of that traversal. The quantifiers for an individual $f_n$ are restricted to $y\in X_n$ rather than arbitrary $y\in X$.
- No proof of Schröder–Bernstein, total cardinal comparability, or cardinal arithmetic is inserted as lecture content. No new explicit examination announcement is visible in the supplied material.
- The date is provisionally 17 December, based on board photo watermarks rather than the ZIP title. The sources recover written content, not all oral explanations. Some edge text in photographs is cropped or faint; the numbered notebook pages and overlapping board photographs support the reconstruction.
