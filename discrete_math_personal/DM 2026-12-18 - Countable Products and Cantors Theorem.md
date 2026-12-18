---
title: "Discrete Mathematics 1 — Countable Products and Cantor's Theorem"
date: 2026-12-18
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - set-theory
  - cardinality
  - countability
  - cartesian-products
  - power-sets
  - diagonal-argument
  - second-midterm
aliases:
  - "DM 12-18"
source: "13 whiteboard photographs and 8 numbered pages of the student's handwritten lecture notes"
---

# Discrete Mathematics 1 — 18 December 2026

> [!abstract] Lecture outline
> Recall of Cantor's theorem for countable unions; unions indexed by arbitrary countable sets; countability of the integers; finite Cartesian products of countable sets; countability of the rational numbers; an alternative proof for the integers; uncountable sets and the construction of larger cardinals; Cantor's theorem on power sets and the diagonal contradiction.

Previous lecture: [[DM 2026-12-17 - Cardinal Ordering and Countable Sets]].

Notation: $\mathbb N=\{0,1,2,\ldots\}$, $|\mathbb N|=\aleph_0$, and $\mathcal P(X)$ denotes the power set of $X$. As in the previous lecture, $\preceq$ denotes comparison of sets by injections, while $\leq$ denotes comparison of their cardinalities. Countable means finite or countably infinite. The preceding cardinal comparison and countable-union results are used within the Choice framework of the course.

> [!note] Sources and date
> The archive is named `2026 12 17 dm.zip`, but all photographs display 18 December 2026. We use the photographed lecture date, which also agrees with the student's description of today's lecture. The archive contains 13 board photographs (10:18–11:34) and eight numbered handwritten pages (photographed at 11:47–11:48), both in reverse order. References below use board identifiers B01–B13 in chronological order and handwritten page numbers. The board takes priority when the same calculation appears in both sources; the notebook supplies missing statements and steps. The raw transcription is preserved separately. Editorial completions and supplementary explanations are identified, and no new exercise set is added.

## 1. Recall — Cantor's Theorem for Countable Unions

*Source: handwritten p. 1; B01 begins with the proof of its corollary. Continuation of the lecture of 17 December.*

> [!important] Cantor's theorem for the union of countable sets (recall)
> Let $(X_n)_{n\in\mathbb N}$ be a family of countable sets, i.e.
> $$
> (\forall n\in\mathbb N)(|X_n|\leq\aleph_0).
> $$
> If
> $$
> X=\bigcup_{n\in\mathbb N}X_n,
> $$
> then $X$ is countable:
> $$
> |X|\leq\aleph_0.
> $$

This is the result established at the end of the preceding lecture using Cantor's first diagonal argument. Its proof is not repeated in the surviving photographs of today's lecture.

In that proof, one combines enumerations of the sets $X_n$ into a single enumeration of their union by traversing the finite diagonals of an infinite array. The resulting map needs to be surjective, not necessarily injective.

Today the lecturer first extends the indexing of the union from $\mathbb N$ to an arbitrary countable set.

## 2. Unions Indexed by a Countable Set

*Source: handwritten p. 1 (corollary statement); B01 and handwritten p. 1 (proof).*

> [!important] Corollary (1) — Countable union with a countable index set
> Let $A$ be a countable set and let $\{X_\alpha:\alpha\in A\}$ be a family of countable sets indexed by $A$.
>
> Then
> $$
> \boxed{\left|\bigcup_{\alpha\in A}X_\alpha\right|\leq\aleph_0.}
> $$
> In other words, the union of countably many countable sets is countable, even when the index set is not literally $\mathbb N$.

### 2.1 Enumerating the index set

**Proof.** First suppose $A\ne\varnothing$. Since $A$ is countable,

$$
|A|\leq\aleph_0=|\mathbb N|.
$$

By the proposition on surjective maps from the previous lecture, there is a surjection

$$
f:\mathbb N\longrightarrow A.
$$

Recall that for a nonempty set $A$,

$$
|A|\leq|\mathbb N|
\iff(\exists f:\mathbb N\to A)(f\text{ is surjective}).
$$

By the definition of surjectivity,

$$
(\forall\alpha\in A)(\exists m\in\mathbb N)(f(m)=\alpha).
$$

Thus every index $\alpha$ appears somewhere among the values $f(0),f(1),f(2),\ldots$. Different natural numbers may determine the same index.

> [!note] Empty index set (editorial completion)
> If $A=\varnothing$, then $\bigcup_{\alpha\in A}X_\alpha=\varnothing$, which is countable. The board writes the surjection criterion directly, without separating this case. As explained in the previous note, there is no function from $\mathbb N$ to the empty set.

### 2.2 Rewriting the union

We can now rewrite the union taken over $A$ as follows:

$$
\boxed{
\bigcup_{\alpha\in A}X_\alpha
=
\bigcup_{m\in\mathbb N}X_{f(m)}.
}
$$

The indexing has changed, but the union itself has not changed.

The equality used on the board can be verified by double inclusion (editorial completion):

- If $x\in\bigcup_{\alpha\in A}X_\alpha$, there is an $\alpha\in A$ with $x\in X_\alpha$. Since $f$ is surjective, there is an $m\in\mathbb N$ with $f(m)=\alpha$. Hence $x\in X_{f(m)}$, so $x\in\bigcup_{m\in\mathbb N}X_{f(m)}$.
- Conversely, if $x\in\bigcup_{m\in\mathbb N}X_{f(m)}$, then $x\in X_{f(m)}$ for some $m\in\mathbb N$. Since $f(m)\in A$, we have $x\in\bigcup_{\alpha\in A}X_\alpha$.

Each set $X_{f(m)}$ is countable by hypothesis. Thus the right-hand side is a union of countable sets indexed by $\mathbb N$, to which Cantor's theorem applies:

$$
\begin{aligned}
\left|\bigcup_{\alpha\in A}X_\alpha\right|
&=\left|\bigcup_{m\in\mathbb N}X_{f(m)}\right|\\
&\leq\aleph_0.
\end{aligned}
$$

Therefore $\bigcup_{\alpha\in A}X_\alpha$ is countable. $\square$

> [!note] Role of the two countability assumptions
> Countability of $A$ provides a natural-number indexing of the family. Countability of each $X_\alpha$ permits application of Cantor's theorem after the reindexing. These are different hypotheses.
>
> The surjection $f$ is used only to ensure that no index is missed. Repeated indices cause no problem, because repeating a member of a family does not change its union.

## 3. Countability of the Integers

*Source: B02–B03; handwritten p. 2.*

> [!important] Corollary (2)
> The set $\mathbb Z$ of integers is countable. In fact,
> $$
> |\mathbb Z|=|\mathbb N|=\aleph_0.
> $$

The lecture observes immediately that $\mathbb N\subsetneq\mathbb Z$. Hence $\mathbb Z$ is infinite. Once we prove countability, its cardinality must therefore equal $\aleph_0$.

### 3.1 Construction of an injective map

**Proof.** Define

$$
\begin{array}{rcl}
f:\mathbb N&\longrightarrow&\mathbb Z\\
n&\longmapsto&-n.
\end{array}
$$

Let's verify that $f$ is injective. For $n,m\in\mathbb N$,

$$
\begin{aligned}
f(n)=f(m)
&\iff -n=-m\\
&\iff n=m.
\end{aligned}
$$

In particular, $f(n)=f(m)\Rightarrow n=m$. Thus $f$ is injective.

### 3.2 Why this map is not surjective onto the integers

The board next asks whether every integer $z$ has a preimage under $f$.

Fix $z\in\mathbb Z$. The required condition is

$$
(\exists n\in\mathbb N)(f(n)=z).
$$

Solving the equation,

$$
f(n)=z\iff -n=z\iff n=-z.
$$

Because $n$ must be a natural number, this solution is allowed precisely when $-z\in\mathbb N$, i.e. $z\leq0$. Consequently,

$$
\boxed{(\exists n\in\mathbb N)(f(n)=z)\iff z\leq0.}
$$

Thus the range of $f$ is

$$
f(\mathbb N)=\{z\in\mathbb Z:z\leq0\}
=\{0,-1,-2,\ldots\}.
$$

In particular, $1$ has no preimage. So $f$ is not surjective as a map $\mathbb N\to\mathbb Z$, and hence is not a bijection between these two sets.

> [!warning] Source correction — Sign of the preimage condition
> Both B02 and handwritten p. 2 write $z\geq0$ at the end of this calculation. The map is $f(n)=-n$, so the correct condition is $z\leq0$. For example, $f(1)=-1$, and no natural number maps to $1$.
>
> The pointwise condition for each $z$ has been separated from the universal quantifier used in the test for surjectivity. The conclusion that the map is not surjective is correct.

### 3.3 Bijection onto the range

Recall that every function is surjective onto its own range. Since the map $f$ is also injective, it becomes a bijection when its codomain is restricted to that range:

$$
\widetilde f:\mathbb N\longrightarrow f(\mathbb N),
\qquad \widetilde f(n)=f(n)=-n.
$$

The injectivity is unchanged, and surjectivity follows from the definition of $f(\mathbb N)$.

Therefore

$$
\boxed{|f(\mathbb N)|=|\mathbb N|=\aleph_0.}
$$

This does not mean that the original function $f:\mathbb N\to\mathbb Z$ is bijective. It means that $\mathbb N$ and the image of $f$ are equinumerous.

### 3.4 Applying the countable-union result

The integers can be written as

$$
\mathbb Z=\mathbb N\cup f(\mathbb N).
$$

Indeed, all nonnegative integers belong to $\mathbb N$, and all nonpositive integers belong to $f(\mathbb N)$. Both sets contain $0$; their overlap causes no difficulty.

The two sets on the right are countable, and a family of two sets is indexed by a finite (hence countable) set. By Corollary (1),

$$
|\mathbb Z|=|\mathbb N\cup f(\mathbb N)|\leq\aleph_0.
$$

On the other hand, $\mathbb N\subseteq\mathbb Z$, so inclusion gives an injection and therefore

$$
\aleph_0=|\mathbb N|\leq|\mathbb Z|.
$$

Combining the two inequalities,

$$
\aleph_0\leq|\mathbb Z|\leq\aleph_0.
$$

By antisymmetry of the cardinal ordering (Schröder–Bernstein),

$$
\boxed{|\mathbb Z|=\aleph_0.}
$$

This proves the corollary. $\square$

> [!note] Proof strategy
> The lecturer does not directly construct a bijection $\mathbb N\to\mathbb Z$. Instead, an injection provides a countably infinite image containing the nonpositive integers. Together with the nonnegative integers, that image covers all of $\mathbb Z$. The union theorem then gives the upper bound; inclusion of $\mathbb N$ provides the lower bound.

## 4. Finite Cartesian Products of Countable Sets

*Source: B03 (notation at lower left), B04–B06; handwritten pp. 3–4. The notebook supplies the inductive hypothesis and definition of the auxiliary set that are not fully visible in B06.*

Having considered unions indexed by a countable set,

$$
\bigcup_{\alpha\in A}X_\alpha,
$$

the lecture turns to finite Cartesian products,

$$
\prod_{i=1}^{n}X_i
=X_1\times X_2\times\cdots\times X_n.
$$

> [!important] Theorem — Finite Cartesian product of countable sets
> Let $n\in\mathbb N$, with $n\geq1$, and let $X_1,X_2,\ldots,X_n$ be countable sets.
>
> Then the Cartesian product
> $$
> \boxed{\prod_{i=1}^{n}X_i=X_1\times X_2\times\cdots\times X_n}
> $$
> is countable, i.e.
> $$
> \left|\prod_{i=1}^{n}X_i\right|\leq\aleph_0.
> $$

The proof is by mathematical induction on the number of factors, using Corollary (1).

The case $n=1$ is immediate since $X_1$ is countable. The lecturer chooses $n=2$ as the base case of the main induction because this is the first nontrivial Cartesian product (the lecture describes it as the first case where the product is “visible”).

> [!note] About the starting index (editorial clarification)
> The board states $n\in\mathbb N$ and later writes the conclusion for all $n\in\mathbb N$, although the proof starts at $2$ and separately observes $n=1$. The argument below proves the theorem for $n\geq1$. If the empty product is defined by the usual convention, $\prod_{i=1}^{0}X_i=\{()\}$, it is a singleton, and the theorem also holds for $n=0$. This convention is not discussed in the supplied lecture.

### 4.1 Base case: writing the product as a union

**Proof ($n=2$).** Let $X_1$ and $X_2$ be countable sets. The key observation on the board is

$$
\boxed{
X_1\times X_2
=\bigcup_{x\in X_2}(X_1\times\{x\}).
}
$$

For every fixed second coordinate $x\in X_2$, the set $X_1\times\{x\}$ consists of exactly the ordered pairs whose first coordinate belongs to $X_1$ and whose second coordinate is $x$.

The displayed identity follows directly from membership in a Cartesian product (editorial expansion):

$$
\begin{aligned}
(u,v)\in X_1\times X_2
&\iff u\in X_1\land v\in X_2\\
&\iff (\exists x\in X_2)(u\in X_1\land v=x)\\
&\iff (\exists x\in X_2)((u,v)\in X_1\times\{x\})\\
&\iff (u,v)\in\bigcup_{x\in X_2}(X_1\times\{x\}).
\end{aligned}
$$

Thus the product is a union of sets indexed by the countable set $X_2$.

In order to apply Corollary (1), we still have to verify that each member of this family, $X_1\times\{x\}$, is countable.

### 4.2 The product with a singleton is equinumerous with the first factor

Fix an arbitrary $x\in X_2$.

Consider the map in the lecture,

$$
\begin{array}{rcl}
f_x:X_1\times\{x\}&\longrightarrow&X_1\\
(x_1,x)&\longmapsto&x_1.
\end{array}
$$

The subscript $x$ simply records which second coordinate is fixed. The board uses $f$ for this map.

It is well-defined because every pair in the domain has its first coordinate in $X_1$.

The lecturer describes this as a bijection by construction and checks its two defining properties in a box on the board.

**Injectivity.** Let $(x'_1,x),(x_1,x)\in X_1\times\{x\}$ and suppose

$$
f_x((x'_1,x))=f_x((x_1,x)).
$$

By the definition of $f_x$,

$$
x'_1=x_1.
$$

The second coordinate is the same in both pairs, so

$$
(x'_1,x)=(x_1,x).
$$

This proves injectivity.

**Surjectivity.** Take any $y\in X_1$. We need an ordered pair in the domain which maps to $y$:

$$
(\exists (x_1,x)\in X_1\times\{x\})
(f_x((x_1,x))=y).
$$

Choose the pair $(y,x)\in X_1\times\{x\}$. Then

$$
f_x((y,x))=y.
$$

Since $y$ was arbitrary, $f_x$ is surjective.

The two checks give a bijection, and therefore

$$
|X_1\times\{x\}|=|X_1|\leq\aleph_0.
$$

Since $x\in X_2$ was arbitrary, every member of the family $(X_1\times\{x\})_{x\in X_2}$ is countable.

> [!note] Why fixing the coordinate matters
> When the second coordinate is fixed, projecting a pair onto its first coordinate loses no information about that pair. The inverse of $f_x$ is $u\mapsto(u,x)$.
>
> The projection $X_1\times X_2\to X_1$ is not in general injective if $X_2$ contains several different elements and $X_1$ is nonempty. The lecture deliberately uses the smaller domain $X_1\times\{x\}$, not the whole product.

### 4.3 Completion of the base case

We now know that

- $X_2$ is a countable index set;
- for every $x\in X_2$, the set $X_1\times\{x\}$ is countable.

Corollary (1) applied to this family yields

$$
|X_1\times X_2|
=\left|\bigcup_{x\in X_2}(X_1\times\{x\})\right|
\leq\aleph_0.
$$

Thus the case $n=2$ is proved.

This includes the possibility that either $X_1$ or $X_2$ is empty: the product is then empty, so is countable. The indexed-union formula also remains valid.

### 4.4 Inductive hypothesis and step

*Source: handwritten p. 4 (hypothesis and definition of $Y$); B06 and p. 4 (final step).*

Fix $n\geq2$. Assume that the theorem holds for an arbitrary collection of $n$ countable sets. We will prove that it holds for $n+1$ countable sets.

Let $X_1,X_2,\ldots,X_{n+1}$ be countable sets. By grouping the first $n$ factors,

$$
\begin{aligned}
\prod_{i=1}^{n+1}X_i
&=X_1\times X_2\times\cdots\times X_n\times X_{n+1}\\
&=(X_1\times X_2\times\cdots\times X_n)\times X_{n+1}.
\end{aligned}
$$

Following the board and notebook, define

$$
Y:=\prod_{i=1}^{n}X_i.
$$

By the inductive hypothesis, $Y$ is countable:

$$
|Y|=\left|\prod_{i=1}^{n}X_i\right|\leq\aleph_0.
$$

The set $X_{n+1}$ is countable by the hypothesis of the theorem. Thus

$$
\prod_{i=1}^{n+1}X_i
=\underbrace{Y}_{\text{countable by I.H.}}\times
\underbrace{X_{n+1}}_{\text{countable by hypothesis}}.
$$

We are now again in the case of two countable sets. Applying the established $n=2$ case gives

$$
|Y\times X_{n+1}|\leq\aleph_0.
$$

Hence

$$
\boxed{
\left|\prod_{i=1}^{n+1}X_i\right|
=|Y\times X_{n+1}|\leq\aleph_0.
}
$$

This proves the inductive step. The principle of induction starting at $2$, together with the immediate case $n=1$, establishes the theorem. $\square$

> [!note] Associativity of the Cartesian product (editorial clarification)
> The notebook recalls that Cartesian products are associative. In ordinary tuple notation we use the conventional identification of a nested tuple $((x_1,\ldots,x_n),x_{n+1})$ with the $(n+1)$-tuple $(x_1,\ldots,x_n,x_{n+1})$.
>
> More formally, the two sets are canonically bijective via
> $$
> ((x_1,\ldots,x_n),x_{n+1})\longmapsto(x_1,\ldots,x_n,x_{n+1}).
> $$
> Thus the cardinality equality is valid even if the Cartesian products are not literally equal under a particular ordered-pair encoding. This qualification does not change the lecturer's inductive strategy.

> [!note] The structure of the induction
> The two-factor case is doing all the essential work. The inductive step replaces the first $n$ factors by a single countable set $Y$, and then applies the two-factor result to $Y$ and $X_{n+1}$.
>
> It is not assumed that the product of $n+1$ sets is countable. Only the product of the first $n$ sets is countable by the inductive hypothesis. The theorem concerns **finite** products, even though its proof uses a possibly infinite countable union.

## 5. Countability of the Rational Numbers

*Source: B07; handwritten pp. 4–5.*

> [!important] Corollary (3)
> The set $\mathbb Q$ of rational numbers is countable. In fact,
> $$
> |\mathbb Q|=\aleph_0.
> $$

As before,

$$
\mathbb N\subsetneq\mathbb Z\subsetneq\mathbb Q.
$$

In particular, $\mathbb Q$ is infinite; it is enough to prove the upper bound $|\mathbb Q|\leq\aleph_0$.

The preceding theorem gives a source set from which a suitable map can be constructed:

$$
\mathbb Z\times\mathbb Z.
$$

Since $\mathbb Z$ is countable, $\mathbb Z\times\mathbb Z$ is countable.

### 5.1 Construction of the quotient map

**Proof.** Let

$$
f:\mathbb Z\times\mathbb Z\longrightarrow\mathbb Q
$$

be defined as follows:

$$
\boxed{
f((a,b))=
\begin{cases}
\dfrac{a}{b},&b\ne0,\\[4pt]
0,&b=0.
\end{cases}
}
$$

For $b\ne0$, the quotient $a/b$ is a rational number. If $b=0$, the assigned value $0$ is also rational. Therefore the map is well-defined on the entire product $\mathbb Z\times\mathbb Z$.

The special case $b=0$ allows us to keep the whole countable product as the domain without dividing by zero.

### 5.2 This map is not injective

For every $a\in\mathbb Z$,

$$
(a,0)\longmapsto0.
$$

Thus different pairs can have the same image. For example,

$$
(0,0)\ne(1,0),
\qquad f((0,0))=0=f((1,0)).
$$

Consequently $f$ is not injective.

This is not an obstacle to the desired cardinal inequality. The lecturer's aim is to construct a **surjection** from a countable set onto $\mathbb Q$, not necessarily a bijection.

### 5.3 Verification of surjectivity

Take an arbitrary $y\in\mathbb Q$. By the definition of the rational numbers, there exist $a,b\in\mathbb Z$, with $b\ne0$, such that

$$
y=\frac ab.
$$

Then $(a,b)\in\mathbb Z\times\mathbb Z$, and the first case of the definition gives

$$
f((a,b))=\frac ab=y.
$$

Hence

$$
(\forall y\in\mathbb Q)
(\exists(a,b)\in\mathbb Z\times\mathbb Z)
(f((a,b))=y).
$$

So $f$ is surjective.

> [!note] Source clarification
> The board and notebook abbreviate the preimage quantifier using $(a,b)\in\mathbb Z$. The required domain is $\mathbb Z\times\mathbb Z$, as explicitly stated in the definition of $f$. The corrected formula above uses that domain.

### 5.4 Comparison of cardinalities and conclusion

By the proposition about surjective maps from the previous lecture,

$$
f:\mathbb Z\times\mathbb Z\twoheadrightarrow\mathbb Q
\Longrightarrow
|\mathbb Q|\leq|\mathbb Z\times\mathbb Z|.
$$

The Cartesian-product theorem gives

$$
|\mathbb Z\times\mathbb Z|\leq\aleph_0.
$$

Consequently,

$$
|\mathbb Q|\leq|\mathbb Z\times\mathbb Z|\leq\aleph_0.
$$

Since $\mathbb N\subseteq\mathbb Q$, the inclusion provides the lower bound $\aleph_0\leq|\mathbb Q|$. Thus

$$
\boxed{|\mathbb Q|=\aleph_0.}
$$

This proves the corollary. $\square$

In the equivalence-class notation used earlier in the lecture,

$$
\mathbb N\sim\mathbb Z\sim\mathbb Q.
$$

The board summarizes this by placing the three sets in the equinumerosity class of $\mathbb N$, whose cardinality is represented by $\aleph_0$. More precisely,

$$
|\mathbb N|=|\mathbb Z|=|\mathbb Q|=\aleph_0.
$$

> [!note] What has been proved
> Rational numbers admit representations by integer pairs. Such representations are generally not unique, but uniqueness is unnecessary for surjectivity. The proof uses the previously established countability of the **domain** of the quotient map to obtain an upper bound on the cardinality of its **codomain**.

## 6. Alternative Proof of the Countability of the Integers

*Source: B08; handwritten p. 5. The lecture returns to $\mathbb Z$ after establishing the countability of $\mathbb Q$.*

The board presents another way to apply the countable-union theorem:

$$
\boxed{\mathbb Z=\bigcup_{n\in\mathbb N}\{n,-n\}.}
$$

Indeed, for each $n\in\mathbb N$, $\{n,-n\}\subseteq\mathbb Z$, so the entire union is contained in $\mathbb Z$. Conversely, for $z\in\mathbb Z$, take $n=|z|\in\mathbb N$; then $z$ is either $n$ or $-n$, and therefore belongs to $\{n,-n\}$.

Every set $\{n,-n\}$ is finite and hence countable (for $n=0$ it is the singleton $\{0\}$). Cantor's theorem for unions indexed by $\mathbb N$ gives

$$
|\mathbb Z|
=\left|\bigcup_{n\in\mathbb N}\{n,-n\}\right|
\leq\aleph_0.
$$

The inclusion $\mathbb N\subseteq\mathbb Z$ then yields equality:

$$
|\mathbb Z|=\aleph_0.
$$

The identity from the first proof, $\mathbb Z=\mathbb N\cup f(\mathbb N)$, is also boxed again on B08.

> [!warning] Corollary numbering in the source
> The board and handwritten notes label this as an alternative proof to Corollary (1). However, the statement proved here is the countability of $\mathbb Z$, which is explicitly called Corollary (2) on B02 and p. 2. The heading above identifies the result by its content rather than repeating the inconsistent number. Corollary (1) referred to the countably indexed union theorem.

## 7. From Countable to Uncountable Sets

*Source: B09–B10 (motivation and future results); handwritten pp. 5–6 (number-set chain, finite/infinite comparison and definition). The motivation is repeated on B12.*

### 7.1 The sequence of number systems

The lecture displays the familiar sequence of inclusions

$$
\boxed{
\mathbb N\subsetneq\mathbb Z\subsetneq\mathbb Q
\subsetneq\mathbb R\subsetneq\mathbb C.
}
$$

So far, we have proved that

$$
|\mathbb N|=|\mathbb Z|=|\mathbb Q|=\aleph_0.
$$

Even though these first three number sets are properly contained in one another, they all have the same cardinality.

The lecturer asks what can be said about $\mathbb R$, and later about $\mathbb C$. This motivates the search for new cardinalities larger than $\aleph_0$ — new numbers in the sense of cardinal numbers, not new elements of the familiar number systems.

### 7.2 Finite versus infinite sets

*Source: handwritten p. 5 (a two-column comparison, supplementing the board).*

Recall the property of finite sets established on 11 December:

$$
A\subseteq B,\quad |A|=|B|,\quad B\text{ finite}
\quad\Longrightarrow\quad A=B.
$$

For infinite sets the same implication is not valid in general.

| Finite sets | Infinite sets |
| --- | --- |
| Inclusion and equality of cardinalities force equality of sets. | Inclusion and equality of cardinalities need not force equality of sets. |
| A proper subset has strictly smaller cardinality than its finite superset. | A proper subset can have the same cardinality as its infinite superset. |

The examples just proved illustrate the second column:

$$
\mathbb N\subsetneq\mathbb Z\subsetneq\mathbb Q,
\qquad
|\mathbb N|=|\mathbb Z|=|\mathbb Q|.
$$

The column in the handwritten notes is understood as showing the failure of the finite-set implication in general, not as asserting that arbitrary infinite sets of equal cardinality cannot be equal.

### 7.3 Definition of uncountability

*Source: handwritten p. 6; the definition itself is not visible on the supplied board photographs.*

> [!definition] Uncountable set
> A set $X$ is uncountable if it is not countable.
>
> In the cardinal comparison framework of the lecture,
> $$
> \boxed{X\text{ is uncountable}\iff |X|>\aleph_0.}
> $$

Recall that $|X|\leq\aleph_0$ characterizes countable sets. By total comparability of cardinalities in the Choice framework, its negation can be expressed by the strict inequality $|X|>\aleph_0$.

This leads to the question in the handwritten notes:

**Does there exist any set $X$ satisfying $|X|>\aleph_0$?**

### 7.4 Constructing increasingly large cardinals

The result anticipated by the lecturer is

$$
\boxed{|\mathcal P(X)|>|X|.}
$$

If this inequality is proved for every set $X$, we can apply it to a countably infinite set, for example $X=\mathbb N$. Then

$$
|\mathcal P(\mathbb N)|>|\mathbb N|=\aleph_0.
$$

Therefore $\mathcal P(\mathbb N)$ would be an example of an uncountable set.

The operation may be repeated. Let $Y=\mathcal P(\mathbb N)$. Applying the same theorem to $Y$ would give

$$
|\mathcal P(Y)|>|Y|.
$$

The notation on B09 and p. 6 for the iterated power set is

$$
\mathcal P^2(\mathbb N)
:=\mathcal P(\mathcal P(\mathbb N)).
$$

Hence the anticipated chain is

$$
\boxed{
|\mathcal P^2(\mathbb N)|
>|\mathcal P(\mathbb N)|
>|\mathbb N|=\aleph_0.
}
$$

The power-set operation therefore provides a way to obtain strictly larger cardinalities, ordered in a chain. The proof of the underlying inequality is given in Section 8.

> [!warning] Source correction — Last relation in the chain
> B09 and handwritten p. 6 display $|\mathbb N|>\aleph_0$ at the end of the chain. By definition, $|\mathbb N|=\aleph_0$. The final relation has therefore been corrected to equality.
>
> The label $\mathcal P(Y)$ under the first term refers to the set $\mathcal P^2(\mathbb N)$, where $Y=\mathcal P(\mathbb N)$, not to an identification of a set with its cardinality.

> [!note] Scope of this motivation
> The lecture is constructing larger cardinals, not yet identifying the cardinality of $\mathbb R$ or $\mathbb C$. Nor does the displayed strict chain assert that there are no other cardinalities between its terms. The question about the real and complex numbers remains open within the recorded material.

## 8. Cantor's Theorem on Power Sets

*Source: B10–B13; handwritten pp. 6–8.*

Recall the power-set notation:

$$
\mathcal P(X)=\{Y:Y\subseteq X\}.
$$

Thus a subset of $X$ is an element of $\mathcal P(X)$.

> [!important] Theorem — Cantor's theorem on power sets
> Consider any set $X$. Then
> $$
> \boxed{|\mathcal P(X)|>|X|.}
> $$

The board remarks that this matches the finite case.

The proof strategy of the lecture has two parts:

1. First establish $|X|\leq|\mathcal P(X)|$ by constructing an injection from $X$ into its power set.
2. Then show that no surjection $X\to\mathcal P(X)$ exists. In particular, no bijection is possible.

Together these two parts establish the strict cardinal inequality. The second part is the essential diagonal argument.

### 8.1 Constructing the singleton injection

*Source: B10–B11; handwritten p. 7.*

**Proof — first part.** Consider the following map from $X$ to $\mathcal P(X)$:

$$
\begin{array}{rcl}
i:X&\longrightarrow&\mathcal P(X)\\
x&\longmapsto&\{x\}.
\end{array}
$$

For every $x\in X$, the singleton $\{x\}$ is a subset of $X$, so it is an element of $\mathcal P(X)$. Thus the map is well-defined.

The corresponding diagram on the board can be represented as

$$
\begin{array}{ccc}
X&&\mathcal P(X)\\
x_1&\longmapsto&\{x_1\}\\
x_2&\longmapsto&\{x_2\}\\
\vdots&&\vdots
\end{array}
$$

The image contains the singleton subsets of $X$; the right-hand set is the entire power set.

To verify injectivity, take $x,y\in X$. Then

$$
\begin{aligned}
i(x)=i(y)
&\iff\{x\}=\{y\}\\
&\iff x=y.
\end{aligned}
$$

The final equivalence follows because equality of singleton sets implies equality of their unique elements.

Hence $i$ is injective. By the definition of cardinal comparison,

$$
\boxed{|X|\leq|\mathcal P(X)|.}
$$

This proves the non-strict inequality. To obtain strict inequality, we must still rule out equinumerosity.

### 8.2 An arbitrary function into the power set

*Source: B12; handwritten p. 7.*

**Proof — second part.** The lecturer now says that we will actually prove more than the nonexistence of a bijection: surjectivity itself is impossible from $X$ to $\mathcal P(X)$.

Let

$$
f:X\longrightarrow\mathcal P(X)
$$

be an arbitrary function.

This is not assumed to be the singleton map $i$ used above. For each $x\in X$, the image $f(x)$ is some subset of $X$:

$$
f(x)\in\mathcal P(X)\iff f(x)\subseteq X.
$$

Consequently, for each $x\in X$ we can ask whether $x$ belongs to its own image set:

$$
x\in f(x)\qquad\text{or}\qquad x\notin f(x).
$$

The board illustrates this with a diagram of elements of $X$ mapped to subsets of $X$.

Consider the set defined in the lecture:

$$
\boxed{Y:=\{x\in X:x\notin f(x)\}.}
$$

By its definition, $Y\subseteq X$. Hence

$$
Y\in\mathcal P(X).
$$

The lecturer asks:

> Is $Y$ in the range of $f$?

If $f$ were surjective, the answer would have to be yes, because $Y$ is an element of the codomain. We show that this cannot happen.

### 8.3 The diagonal contradiction

*Source: B13; handwritten p. 8.*

Assume that this is the case, i.e.

$$
Y\in\operatorname{Ran}f.
$$

By the definition of the range, there exists $x_0\in X$ with

$$
\boxed{f(x_0)=Y.}
$$

The lecture observes that there are two possibilities for $x_0$: either $x_0\in Y$, or $x_0\notin Y$.

By the definition of $Y$ and the fact that $x_0\in X$,

$$
x_0\in Y\iff x_0\notin f(x_0).
$$

But by the choice of $x_0$, we have $f(x_0)=Y$. Substituting gives

$$
\boxed{x_0\in Y\iff x_0\notin Y.}
$$

This is a contradiction.

The two possibilities mentioned by the lecturer can be made explicit:

- If $x_0\in Y$, then the definition of $Y$ implies $x_0\notin f(x_0)=Y$.
- If $x_0\notin Y$, then $x_0\notin f(x_0)$; since $x_0\in X$, the definition of $Y$ implies $x_0\in Y$.

In either case we obtain a contradiction. Equivalently, if $P$ denotes the statement $x_0\in Y$, we have derived $P\Leftrightarrow\neg P$, which is false under every truth-value assignment.

Therefore the assumption $Y\in\operatorname{Ran}f$ is impossible:

$$
Y\notin\operatorname{Ran}f.
$$

But $Y\in\mathcal P(X)$. Consequently

$$
\operatorname{Ran}f\ne\mathcal P(X),
$$

so $f:X\to\mathcal P(X)$ cannot be surjective.

Since $f$ was arbitrary, no surjection from $X$ onto $\mathcal P(X)$ exists.

> [!note] Source terminology — Russell's paradox
> The board calls the self-negating membership condition the so-called Russell paradox and describes it as a contradiction within the theory. The argument here is Cantor's diagonal proof. It resembles Russell's paradox because membership becomes equivalent to nonmembership, but the contradiction arises from the assumed preimage of $Y$, not from an inconsistency in ordinary axiomatic set theory.
>
> The set $Y$ is a legitimate subset of a given set $X$, formed from the membership condition involving $f$. The contradiction shows that it cannot be one of the values of $f$. The two-case expansion and the connection with propositional logic above make the board's abbreviated equivalence explicit.

### 8.4 The strict cardinal inequality

The first part of the proof established

$$
|X|\leq|\mathcal P(X)|.
$$

The second part rules out every surjection, and therefore every bijection, from $X$ to $\mathcal P(X)$. Thus

$$
|X|\ne|\mathcal P(X)|.
$$

By the definition of strict comparison of cardinalities from the previous lecture,

$$
|X|<|\mathcal P(X)|
\iff
\left(|X|\leq|\mathcal P(X)|\land |X|\ne|\mathcal P(X)|\right).
$$

Both conditions have been verified. Hence

$$
\boxed{|X|<|\mathcal P(X)|.}
$$

This proves Cantor's theorem. $\square$

The result anticipated in Section 7 follows immediately for $X=\mathbb N$: the power set of the natural numbers is uncountable. Repeating the operation constructs the increasing chain of cardinalities discussed before the proof.

> [!note] Foundational clarification (supplementary)
> Unlike the earlier use of total comparability, Cantor's power-set theorem does not require the Axiom of Choice. Its injection is explicit, and the argument constructing the missing subset is valid for any function $f:X\to\mathcal P(X)$.
>
> The theorem applies even to finite sets and the empty set. When $X=\varnothing$, the injection is the empty map, while $\mathcal P(\varnothing)=\{\varnothing\}$ is nonempty, so no function from the empty set can be onto it.

**End of recorded lecture.** The supplied material ends with the contradiction showing that no surjection $X\to\mathcal P(X)$ exists. The handwritten conclusion states the strict inequality. No proof of the cardinality of the real or complex numbers is recorded.

## 9. Supplementary Structural Connections

*The following observations connect results and methods already present in the lecture and the preceding notes. They are additional revision material, not separate statements attributed to the lecturer on this date.*

### 9.1 The dependence of today's results on the preceding lecture

The order of the results is significant:

$$
\begin{array}{c}
\text{Countable union indexed by }\mathbb N\\
\downarrow\\
\text{Union indexed by a countable set}\\
\swarrow\qquad\searrow\\
\mathbb Z\text{ countable}\qquad
\text{Finite products countable}\\
\searrow\qquad\swarrow\\
\mathbb Z\times\mathbb Z\text{ countable}\\
\downarrow\quad\text{surjection onto }\mathbb Q\\
\mathbb Q\text{ countable}
\end{array}
$$

The arbitrary-index union result is obtained by reindexing, not by repeating the entire diagonal enumeration. The two-factor product theorem then uses this new freedom: its index set is $X_2$, not necessarily $\mathbb N$.

Countability of $\mathbb Z\times\mathbb Z$ follows from the product theorem and countability of $\mathbb Z$. The quotient map transfers the resulting upper bound to $\mathbb Q$.

The alternative proof for $\mathbb Z$ in Section 6 goes directly back to the original natural-number-indexed union theorem.

### 9.2 The three kinds of maps used today

| Construction | Map | Property used | Result |
| --- | --- | --- | --- |
| Reindexing a family | $\mathbb N\to A$ | Surjective | Every index in $A$ is reached. |
| Nonpositive integers | $n\mapsto-n$ | Injective | Bijection after corestricting to the image. |
| A fixed Cartesian slice | $(u,x)\mapsto u$ | Bijective | $X_1\times\{x\}\sim X_1$. |
| Rational numbers | $(a,b)\mapsto a/b$ for $b\ne0$, otherwise $0$ | Surjective | $\lvert\mathbb Q\rvert\leq\lvert\mathbb Z\times\mathbb Z\rvert$. |
| Singleton map | $x\mapsto\{x\}$ | Injective | $\lvert X\rvert\leq\lvert\mathcal P(X)\rvert$. |
| Arbitrary power-set map | $f:X\to\mathcal P(X)$ | Never surjective | No bijection exists. |

A map need not be bijective to be useful in cardinality arguments. Determine whether the proof needs a lower bound, an upper bound, equality, or a contradiction to equinumerosity, and then choose the property of the map accordingly.

### 9.3 Two diagonal arguments — different proof objectives

The preceding lecture and today's lecture both use a diagonal idea, but their conclusions differ.

| First diagonal argument (17 December) | Power-set diagonal argument (18 December) |
| --- | --- |
| Begin with a family of countable sets and their enumerations. | Begin with an arbitrary proposed map $f:X\to\mathcal P(X)$. |
| Traverse the finite diagonals of the array to reach every indexed element. | Construct a subset that disagrees with each image $f(x)$ at the element $x$. |
| Construct a surjection onto the union. | Prove that the proposed map cannot be surjective. |
| Establish an upper bound by $\aleph_0$. | Establish a strict increase of cardinality. |

In today's argument the diagonal nature is visible from the membership condition. For all $x\in X$,

$$
x\in Y\iff x\notin f(x).
$$

Thus $Y$ and $f(x)$ disagree about the membership of $x$. In particular,

$$
(\forall x\in X)(Y\ne f(x)).
$$

This last statement is an equivalent direct description of the same proof: instead of supposing a preimage exists, one can observe that each possible image misses the constructed set. The lecture itself uses the contradiction with a hypothetical $x_0$.

### 9.4 Logical structure of the non-surjectivity proof

Surjectivity of a function $f:X\to\mathcal P(X)$ would mean

$$
(\forall Y\in\mathcal P(X))(\exists x\in X)(f(x)=Y).
$$

Negating this statement, using the quantifier laws from 26 November, gives

$$
(\exists Y\in\mathcal P(X))(\forall x\in X)(f(x)\ne Y).
$$

The subset

$$
Y=\{x\in X:x\notin f(x)\}
$$

is precisely the witness to this existential statement.

To rule out **all** surjections, the argument starts with an arbitrary function $f$ before constructing $Y$. The constructed subset may depend on $f$. The logical structure is

$$
(\forall f:X\to\mathcal P(X))
(\exists Y\in\mathcal P(X))
(\forall x\in X)(f(x)\ne Y).
$$

This is stronger than merely showing that one particular function (such as the singleton injection) fails to be surjective.

### 9.5 Proof obligations and revision priorities

*These are inferred study priorities, not announced examination questions.*

- In a countable-indexed union, identify separately the countability of the index set and the countability of each member; justify why reindexing by a surjection leaves the union unchanged.
- For the countability of $\mathbb Z$, distinguish the injective map into $\mathbb Z$ from the bijection onto its range, and justify the union and the lower bound before claiming equality.
- For the Cartesian-product theorem, state the induction variable and hypothesis, prove the two-factor case by a union of slices, verify the slice bijection, and explain precisely where the two-factor case is reused.
- In the rational-number proof, define the map on its entire domain, verify surjectivity, and use the cardinal inequality in the correct direction.
- Distinguish proper inclusion of sets from strict comparison of their cardinalities.
- For Cantor's theorem, prove both the singleton injection and the impossibility of a surjection. State why the diagonal set belongs to the power set, why a hypothetical preimage gives a contradiction, and why the conclusion applies to every function into the power set.

## 10. Editorial Notes and Source Checks

The following source register identifies every photograph in the supplied archive. All filenames begin with `179759139`. The whiteboard identifiers follow the photographed time order, not the reverse filename order in the ZIP.

| Board ID | Filename suffix | Time | Recorded content |
| --- | --- | --- | --- |
| B01 | 4498.jpg | 10:18 | Reindexing the union by a surjection from $\mathbb N$; application of Cantor's theorem |
| B02 | 4487.jpg | 10:26 | Corollary (2); injectivity and failed surjectivity of $n\mapsto -n$ |
| B03 | 4474.jpg | 10:31 | Bijection onto the range; union giving $\mathbb Z$; union/product notation |
| B04 | 4456.jpg | 10:39 | Finite-product theorem; induction starting at two factors |
| B05 | 4433.jpg | 10:44 | Product as a union of slices; bijection with $X_1$ |
| B06 | 4418.jpg | 10:51 | Grouping the inductive product into $Y\times X_{n+1}$ and concluding |
| B07 | 4402.jpg | 10:58 | Corollary (3); quotient map and countability of $\mathbb Q$ |
| B08 | 4389.jpg | 11:03 | Alternative proof for $\mathbb Z$ using $\{n,-n\}$ |
| B09 | 4374.jpg | 11:12 | Larger cardinals from iterated power sets; motivation for uncountability |
| B10 | 4356.jpg | 11:20 | Number-set chain, question about $\mathbb R$ and $\mathbb C$, statement of Cantor's theorem |
| B11 | 4330.jpg | 11:23 | Singleton injection and non-strict cardinal inequality |
| B12 | 4308.jpg | 11:29 | Arbitrary map to the power set; construction of the diagonal subset; question about its preimage |
| B13 | 4295.jpg | 11:34 | Assuming a preimage; membership contradiction; end-of-proof mark |

| Handwritten page | Filename suffix | Main contribution |
| --- | --- | --- |
| 1 | 4275.jpg | Recall of countable-union theorem, statement and proof of indexed-union corollary |
| 2 | 4254.jpg | Countability of $\mathbb Z$ via the map $n\mapsto-n$ and a union |
| 3 | 4232.jpg | Finite-product theorem, choice of base case, product slices and their bijection |
| 4 | 4213.jpg | Full induction structure; beginning of the proof for $\mathbb Q$ |
| 5 | 4199.jpg | Conclusion for $\mathbb Q$; alternative proof for $\mathbb Z$; number-set chain and finite/infinite comparison |
| 6 | 4187.jpg | Definition of uncountability; motivation, iterated power sets and Cantor's theorem statement |
| 7 | 4173.jpg | Singleton injection; arbitrary power-set map; construction of $Y$ |
| 8 | 4163.jpg | Hypothetical preimage and diagonal contradiction; strict cardinal inequality |

Principal editorial decisions:

- **Date and order:** The ZIP label differs from the photographed date. The note uses 18 December and follows the photographed board times. Handwritten pp. 2 and 3 were rotated for reading; p. 7's circled numeral is less clear, but the mathematical continuation and adjacent pages establish its position.
- **Recall and Corollary (1):** The theorem and the corollary's statement are supplied by p. 1 because B01 begins at the proof. The nonempty-index requirement for the surjection criterion is made explicit, and the empty-index case is handled separately. The two-inclusion verification of the union equality is an editorial expansion of the board's calculation.
- **Integers:** Both sources have the reversed sign in the preimage test for $f(n)=-n$. It has been corrected to $z\leq0$. The notebook abbreviates the final equality of cardinalities; B03 explicitly first gives the upper bound. The proof separates injectivity, surjectivity onto the range, the upper bound from the union theorem, and the lower bound from inclusion.
- **Products:** The board starts at $n=2$ after observing $n=1$. The empty-product convention is a marked supplementary qualification, not an additional recorded proof. The definition of $Y$ and inductive hypothesis are taken from p. 4, while B06 confirms the application of the two-factor case. The indexed product uses $X_i$ rather than the apparent $X_n$ under the handwritten product sign. The membership calculation proving the slice union, the explicit preimage for the slice projection and the distinction between tuple identification and literal associativity are editorial completions.
- **Rationals:** The right edge of B07 and the lower-right corner of p. 4 are partly clipped. The map, the nonzero denominator requirement and the surjectivity argument agree between the sources. The notation $(a,b)\in\mathbb Z$ has been corrected to $(a,b)\in\mathbb Z\times\mathbb Z$. The piecewise treatment of zero denominators has been retained. The final cardinal equality is justified by both inequalities rather than treating an upper bound alone as equality.
- **Alternative proof:** The inconsistent reference to Corollary (1) on B08 and p. 5 is identified; the result actually proved is Corollary (2). The alternative proof is kept in its recorded later position, rather than moved into the first proof for $\mathbb Z$.
- **Finite/infinite comparison and uncountability:** The two-column comparison and explicit definition of uncountability are supplied by pp. 5–6, where the board coverage is incomplete. The chain of power-set cardinalities is corrected to end with $|\mathbb N|=\aleph_0$. The strict inequality for uncountability is stated in the previously established Choice framework. The lecture raises the question of $\mathbb R$ and $\mathbb C$ but does not calculate their cardinalities.
- **Cantor's theorem:** The singleton injection and the arbitrary map in the non-surjectivity proof are given different symbols to avoid confusing the two roles. The board's singleton diagram and membership-set construction are preserved. The final contradiction is rewritten as the precise biconditional $x_0\in Y\iff x_0\notin Y$; the term Russell's paradox is explained without attributing extra foundational discussion to the lecturer. The strict comparison is deduced from injectivity and the absence of a bijection.
- All 21 photographs have been accounted for. The note reproduces their mathematical content in the lecture's order, with grammatical normalization and explicitly indicated proof completions. It cannot recover omitted oral explanations or text erased before the photographed boards. No new explicit examination announcement is visible in the supplied material. Section 9 is supplementary revision material, and the note does not introduce new exercises.
