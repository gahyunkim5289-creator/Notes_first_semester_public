---
title: "Discrete Mathematics 1 — Finite Cardinality and Ordering Between Sets"
date: 2026-12-11
course: "Discrete Mathematics 1"
exam: "Second Midterm"
tags:
  - discrete-mathematics
  - cardinality
  - equinumerosity
  - induction
  - bijections
  - set-theory
  - second-midterm
aliases:
  - "DM 12-11"
source: "Student's handwritten lecture notes (5 photographs) and a classmate's supplementary notes (4 photographs)"
---

# Discrete Mathematics 1 — 11 December 2026

> [!abstract] Lecture outline
> Completion of the induction proof for canonical finite sets; uniqueness and definition of finite cardinality; injections between finite sets of equal cardinality; the role of finiteness; introduction to comparison of sets by injections; preview of the induced ordering on cardinalities.

Previous lecture: [[DM 2026-12-10 - Strong Induction and Cardinality]].

Related lectures: [[DM 2026-11-27 - Mathematical Proof Strategies]] and [[DM 2026-12-03 - Existential Proofs and Mathematical Induction]].

Notation: $\mathbb N=\{0,1,2,\ldots\}$. This note integrates both sets of handwritten notes. The classmate's notes recover the beginning of the proof missed by the student and also repeat material from 10 December. Repeated material is presented as recall. Mathematical clarifications and additions are explicitly identified; the date of the repeated material in the classmate's notebook is not independently established.

## 1. Recall: Equinumerosity and Finite Sets

*Source: classmate's photographs 4 and 3; previous lecture, pp. 8–12.*

### 1.1 Equinumerosity

> [!note] Definition — Equinumerosity
> Two sets $X$ and $Y$ are equinumerous, or have the same cardinality, if there exists a bijection between them. We write
> $$
> X\sim Y\quad\Longleftrightarrow\quad |X|=|Y|.
> $$

Equinumerosity is reflexive, symmetric and transitive: the relevant witnesses are the identity function, the inverse of a bijection, and the composition of two bijections, respectively.

In the language of the lecture, the collection of sets is divided into equinumerosity classes, which represent cardinalities. (The foundational qualification concerning proper classes is given in Section 7.)

### 1.2 Canonical finite sets

For each $n\in\mathbb N$, write

$$
\ulcorner n\urcorner:=\{i\in\mathbb N:i<n\}.
$$

Thus $\ulcorner0\urcorner=\varnothing$, and for $n>0$,

$$
\ulcorner n\urcorner=\{0,1,\ldots,n-1\}.
$$

> [!note] Definition — Finite and infinite sets
> A set $X$ is finite if there exists $n\in\mathbb N$ and a bijection $f:\ulcorner n\urcorner\to X$.
>
> A set is infinite if no such natural number and bijection exist.

In symbols, finiteness means

$$
(\exists n\in\mathbb N)(X\sim\ulcorner n\urcorner).
$$

> [!important] Existence versus uniqueness
> The definition of finiteness guarantees the existence of a natural number $n$ such that $X\sim\ulcorner n\urcorner$. It does not by itself guarantee uniqueness of $n$.
>
> Before assigning a numerical value $|X|=n$, we must establish that any two canonical finite sets equinumerous with $X$ have the same index.

## 2. Equinumerosity of Canonical Finite Sets

*Source: classmate's photographs 3 and 2; student's first photograph. The proof was started on 10 December. The classmate's notes recover the motivation, induction hypothesis and definition of the auxiliary function.*

> [!important] Proposition
> For every $m,n\in\mathbb N$,
> $$
> |\ulcorner m\urcorner|=|\ulcorner n\urcorner|
> \quad\Longleftrightarrow\quad m=n.
> $$

This is a universal biconditional statement. Consequently, the proof is divided into the two implications.

### 2.1 Reverse implication

**Proof ($\Leftarrow$).** Suppose $m=n$. Then $\ulcorner m\urcorner=\ulcorner n\urcorner$. The identity function on this set is a bijection. Hence

$$
|\ulcorner m\urcorner|=|\ulcorner n\urcorner|.
$$

### 2.2 Forward implication: induction on $m$

We want to prove

$$
(\forall m\in\mathbb N)(\forall n\in\mathbb N)
\bigl(|\ulcorner m\urcorner|=|\ulcorner n\urcorner|\Rightarrow m=n\bigr).
$$

Define the induction predicate

$$
P(m):=(\forall n\in\mathbb N)
\bigl(|\ulcorner m\urcorner|=|\ulcorner n\urcorner|\Rightarrow m=n\bigr).
$$

The induction variable is $m$; the variable $n$ is universally quantified inside $P(m)$.

**(i) Base case.** Let $n\in\mathbb N$ and suppose

$$
|\ulcorner0\urcorner|=|\ulcorner n\urcorner|.
$$

Since $\ulcorner0\urcorner=\varnothing$, the set $\ulcorner n\urcorner$ must also be empty. Indeed, no bijection exists between a nonempty set and the empty set. If $n>0$, then $0\in\ulcorner n\urcorner$, which is impossible. Hence $n=0$, proving $P(0)$.

**(ii) Inductive hypothesis.** Fix an arbitrary $m\in\mathbb N$ and suppose that $P(m)$ holds; that is,

$$
(\forall n\in\mathbb N)
\bigl(|\ulcorner m\urcorner|=|\ulcorner n\urcorner|\Rightarrow m=n\bigr).
$$

We want to prove $P(m+1)$.

Let $n\in\mathbb N$ be arbitrary and suppose that

$$
|\ulcorner m+1\urcorner|=|\ulcorner n\urcorner|.
$$

By equinumerosity, there exists a bijection

$$
f:\ulcorner m+1\urcorner\longrightarrow\ulcorner n\urcorner.
$$

Since $m\in\ulcorner m+1\urcorner$, its domain is nonempty. Bijectivity implies that $\ulcorner n\urcorner$ is nonempty, so $n\geq1$.

### 2.3 The ideal situation: motivation for the construction

*The following motivation is explicitly present in the classmate's notes.*

We want to use the inductive hypothesis concerning $\ulcorner m\urcorner$, but our given bijection has domain $\ulcorner m+1\urcorner$.

Observe that

$$
\begin{aligned}
\ulcorner m+1\urcorner&=\ulcorner m\urcorner\cup\{m\},\\
\ulcorner n\urcorner&=\ulcorner n-1\urcorner\cup\{n-1\}.
\end{aligned}
$$

Both unions are disjoint. The ideal situation would be a bijection satisfying

$$
f(m)=n-1.
$$

In that case, deleting the last element of the domain and its image from the codomain would give a bijection between $\ulcorner m\urcorner$ and $\ulcorner n-1\urcorner$. By the inductive hypothesis, $m=n-1$ and hence $m+1=n$.

However, an arbitrary bijection $f$ does not necessarily map $m$ to $n-1$.

The strategy is therefore to compose $f$ with an auxiliary function so that the resulting bijection has the desired property.

### 2.4 Construction of the auxiliary function

Since $f$ is bijective and $n-1\in\ulcorner n\urcorner$, the element

$$
a:=f^{-1}(n-1)\in\ulcorner m+1\urcorner
$$

is uniquely defined.

Define

$$
g:\ulcorner m+1\urcorner\longrightarrow\ulcorner m+1\urcorner
$$

by

$$
g(x):=\begin{cases}
a,&x=m,\\
m,&x=a,\\
x,&\text{otherwise}.
\end{cases}
$$

In the original notation, $a=f^{-1}(n-1)$. The function $g$ exchanges $m$ and $a$ and leaves every other element fixed.

If $a=m$, both displayed cases give the same value and $g$ is simply the identity function.

> [!note] Why is $g$ a bijection? (Explicit justification)
> Applying $g$ twice returns every element to its original position:
> $$
> g\circ g=\operatorname{id}_{\ulcorner m+1\urcorner}.
> $$
> Thus $g^{-1}=g$, and $g$ is bijective.

### 2.5 Composition: obtaining the desired bijection

Define $h:=f\circ g$.

$$
\ulcorner m+1\urcorner\xrightarrow{\ g\ }
\ulcorner m+1\urcorner\xrightarrow{\ f\ }\ulcorner n\urcorner.
$$

As the composition of two bijections, $h$ is bijective. Moreover,

$$
\begin{aligned}
h(m)&=(f\circ g)(m)\\
&=f(g(m))\\
&=f(f^{-1}(n-1))\\
&=n-1.
\end{aligned}
$$

We have now constructed a bijection satisfying precisely the property required in the ideal situation.

### 2.6 Restriction and application of the inductive hypothesis

Define

$$
\widetilde h:\ulcorner m\urcorner\longrightarrow\ulcorner n-1\urcorner,
\qquad \widetilde h(x):=h(x).
$$

This is the restriction of $h$ to the smaller domain, with its codomain correspondingly restricted.

**Well-definedness.** If $x\in\ulcorner m\urcorner$, then $x\neq m$. By injectivity of $h$,

$$
h(x)\neq h(m)=n-1.
$$

Hence $h(x)\in\ulcorner n-1\urcorner$.

**Injectivity.** The restriction of an injective function is injective.

**Surjectivity.** Let $y\in\ulcorner n-1\urcorner$. Since $h$ is surjective, some $x\in\ulcorner m+1\urcorner$ satisfies $h(x)=y$. Since $y\neq n-1=h(m)$, we have $x\neq m$. Therefore $x\in\ulcorner m\urcorner$ and $\widetilde h(x)=y$.

Thus $\widetilde h$ is a bijection, so

$$
|\ulcorner m\urcorner|=|\ulcorner n-1\urcorner|.
$$

Applying the inductive hypothesis with $n-1$ in place of its universally quantified variable gives

$$
m=n-1\quad\Longrightarrow\quad m+1=n.
$$

This proves $P(m+1)$. By mathematical induction, $P(m)$ holds for every $m\in\mathbb N$.

Together with the reverse implication, this establishes the proposition. $\square$

> [!summary] Proof strategy
> Identify the smaller canonical sets needed by the inductive hypothesis; determine the image condition needed to restrict a bijection; construct an auxiliary permutation; compose; restrict; then apply the inductive hypothesis.

## 3. Uniqueness of Finite Cardinality

*Source: student's p. 3; classmate's photograph 2.*

> [!important] Corollary
> Let $X$ be a finite set. There exists exactly one $n\in\mathbb N$ such that $\ulcorner n\urcorner$ and $X$ are equinumerous.
> $$
> (\exists!n\in\mathbb N)(X\sim\ulcorner n\urcorner).
> $$

**Proof.** Since $X$ is finite, the existence of such an $n$ follows from the definition of finiteness.

To prove uniqueness, suppose $n,m\in\mathbb N$ and that there exist bijections

$$
f:X\longrightarrow\ulcorner n\urcorner,
\qquad g:X\longrightarrow\ulcorner m\urcorner.
$$

The function $f^{-1}$ is bijective, and so is its composition with $g$:

$$
\ulcorner n\urcorner\xrightarrow{\ f^{-1}\ }X
\xrightarrow{\ g\ }\ulcorner m\urcorner.
$$

Consequently,

$$
g\circ f^{-1}:\ulcorner n\urcorner\longrightarrow\ulcorner m\urcorner
$$

is a bijection, and

$$
|\ulcorner n\urcorner|=|\ulcorner m\urcorner|.
$$

By the preceding proposition, $n=m$. This proves uniqueness. $\square$

### 3.1 Definition of cardinality for finite sets

This corollary allows us to assign a unique numerical cardinality to each finite set.

> [!note] Definition — Finite cardinality
> Let $X$ be a finite set. If $n\in\mathbb N$ is the unique natural number such that $X$ is equinumerous with $\ulcorner n\urcorner$, we define
> $$
> |X|:=n.
> $$

In particular, $|\varnothing|=0$ and $|\ulcorner n\urcorner|=n$.

The notation $|X|=|Y|$ was previously used to express equinumerosity. For finite sets, the corollary now justifies identifying cardinality with an actual natural number.

## 4. Injections Between Finite Sets of Equal Cardinality

*Source: student's pp. 4–5; classmate's photographs 2 and 1.*

> [!example] Exercise
> Let $X$ and $Y$ be finite sets with $|X|=|Y|$. Let $f:X\to Y$ be injective. Show that $f$ is bijective.

Since injectivity is given, it suffices to establish surjectivity.

### 4.1 Negation of surjectivity

Surjectivity of $f:X\to Y$ means

$$
(\forall y\in Y)(\exists x\in X)(f(x)=y).
$$

Its negation is

$$
\begin{aligned}
&\neg[(\forall y\in Y)(\exists x\in X)(f(x)=y)]\\
&\qquad\equiv(\exists y\in Y)\neg[(\exists x\in X)(f(x)=y)]\\
&\qquad\equiv(\exists y\in Y)(\forall x\in X)(f(x)\neq y).
\end{aligned}
$$

The classmate's notes record the assumption in the middle form. In other words, some element of the codomain has no preimage.

### 4.2 Set-wise proof

The lecture examines the exercise using the range of $f$.

**Proof.** Since $f:X\to Y$ is injective, the same mapping with codomain restricted to its range,

$$
\widetilde f:X\longrightarrow\operatorname{Ran}(f),
\qquad \widetilde f(x)=f(x),
$$

is bijective. Hence

$$
|X|=|\operatorname{Ran}(f)|.
$$

By hypothesis, $|X|=|Y|$. Therefore,

$$
|\operatorname{Ran}(f)|=|Y|.
$$

Moreover, $\operatorname{Ran}(f)\subseteq Y$. For finite sets, a subset with the same cardinality as its containing set must be the whole set. Consequently,

$$
\operatorname{Ran}(f)=Y.
$$

Thus $f$ is surjective and, since it is also injective, $f$ is bijective. $\square$

> [!note] Dependency of the proof
> The finite-subset property is used explicitly in the lecture. Its proof is not recorded on these pages. An independent proof using Section 2 is provided in Section 7.2, so the argument need not rely on the exercise itself.

### 4.3 The role of finiteness

The crucial implication in the previous proof is

$$
\bigl(A\subseteq B\land |A|=|B|\bigr)\Rightarrow A=B,
\qquad \text{when }B\text{ is finite}.
$$

The lecturer emphasizes that this implication is not valid for arbitrary infinite sets. This is the precise point at which the preceding argument depends on finiteness.

**Example mentioned in the lecture.**

$$
\mathbb N\subsetneq\mathbb Z,
\qquad |\mathbb N|=|\mathbb Z|.
$$

The sets are distinct, yet they are equinumerous. A proof of this equinumerosity is not visible in the supplied lecture pages; see the optional example in Section 7.3.

## 5. Infinite Sets and Ordering Between Sets

*Source: student's p. 5; classmate's photograph 1.*

When dealing with infinite sets, ordinary counting is no longer sufficient. We need a way to distinguish and compare different types of infinity. Functions, particularly injections and bijections, provide the means to make these comparisons precise.

The notes emphasize the need for care when defining and comparing cardinalities of infinite sets.

> [!note] Definition — Ordering between sets
> For sets $X$ and $Y$, we write
> $$
> X\preceq Y\quad\Longleftrightarrow\quad
> (\exists f:X\to Y)(f\text{ is injective}).
> $$

For finite sets, this corresponds to the familiar numerical comparison of cardinalities:

$$
X\preceq Y\quad\Longleftrightarrow\quad |X|\leq|Y|.
$$

For infinite sets, the injection-based definition provides the appropriate starting point for comparing their sizes as well. The ordering of cardinalities is to be studied through the relation induced by this comparison.

## 6. Preview: Transferring the Relation to Cardinalities

*Source: student's p. 6; classmate's photograph 1.*

The next question posed by the lecturer is whether the relation $\preceq$ between sets can be transferred to the equivalence classes induced by equinumerosity.

In particular, the question concerns comparison of cardinalities rather than the identity of the sets representing them.

> [!warning] Source wording and mathematical correction
> Both sets of notes record a statement resembling: “First, we will prove that $(\mathcal C,\preceq)$ is a poset, where $\mathcal C$ is the collection of all sets”, with totality also mentioned.
>
> Taken literally, this is not correct for the injection relation on sets: it is reflexive and transitive but not antisymmetric. For example, $\{0\}\preceq\{1\}$ and $\{1\}\preceq\{0\}$ although the two sets are distinct.
>
> The intended partial ordering is on cardinalities, not on arbitrary sets. Total comparability for arbitrary sets requires the Axiom of Choice in ZF. These are mathematical clarifications, not a reconstruction of what the lecturer actually said. The supplied notes do not contain the next lecture's proofs.

**End of recorded lecture.**

## 7. Supplementary Structural Connections

*The following material is added for study and mathematical completeness. It is not attributed to the lecturer on 11 December.*

### 7.1 Restriction viewed through function graphs

Let $a=f^{-1}(n-1)$ and suppose $a\neq m$. The composition $h=f\circ g$ changes only two images:

$$
h(m)=f(a)=n-1,\qquad h(a)=f(m).
$$

For all other $x$, $h(x)=f(x)$. Thus the graph of $\widetilde h$ is

$$
\operatorname{graph}(\widetilde h)=
\operatorname{graph}(h)\setminus\{(m,n-1)\}.
$$

The pair $(a,f(m))$ remains. It is the **composition $h$** that is restricted, not $g$ alone or the original $f$ alone. The construction avoids losing an image needed for surjectivity.

### 7.2 Independent proof of the finite-subset property

> [!note]- Supplementary proof
> **Claim.** If $A\subseteq B$, $B$ is finite, and $A\sim B$, then $A=B$.
>
> **Proof.** Suppose instead that $A\subsetneq B$. Choose $b\in B\setminus A$. Let $k=|B|$. Then $k\geq1$.
>
> Choose a bijection $u:B\to\ulcorner k\urcorner$. By composing with a permutation of $\ulcorner k\urcorner$ which exchanges $u(b)$ and $k-1$, we may assume that $u(b)=k-1$. Its restriction gives a bijection
> $$
> B\setminus\{b\}\sim\ulcorner k-1\urcorner.
> $$
> By $A\sim B$, take a bijection $v:B\to A$. Because $A\subseteq B\setminus\{b\}$, the map $v$, considered as a function into $B\setminus\{b\}$, is injective. Composing with the canonical bijections gives an injection
> $$
> j:\ulcorner k\urcorner\to\ulcorner k-1\urcorner.
> $$
> To see why this is impossible without assuming the claim, prove by induction on $r\in\mathbb N$ that there is no injection $\ulcorner r+1\urcorner\to\ulcorner r\urcorner$.
>
> For $r=0$, a function from a singleton to the empty set cannot exist. Assume the assertion for $r$. If an injection $t:\ulcorner r+2\urcorner\to\ulcorner r+1\urcorner$ existed, exchange $t(r+1)$ and $r$ in its codomain by a permutation. The resulting injection maps $r+1$ to $r$. Restricting its domain to $\ulcorner r+1\urcorner$ and codomain to $\ulcorner r\urcorner$ produces an injection forbidden by the inductive hypothesis. This completes the induction.
>
> Applying this result with $r=k-1$ contradicts the existence of $j$. Thus $A=B$. $\square$
>
> This supplementary argument uses only elementary function properties and induction; it does not assume that injections between equal finite cardinalities are surjective.

### 7.3 Why the finite argument fails for infinite sets

> [!example]- Supplementary explicit bijection
> A bijection $b:\mathbb N\to\mathbb Z$ is given by
> $$
> b(n)=\begin{cases}
> n/2,&n\text{ is even},\\
> -(n+1)/2,&n\text{ is odd}.
> \end{cases}
> $$
> Its enumeration is $0,-1,1,-2,2,-3,3,\ldots$. The inverse is $b^{-1}(z)=2z$ for $z\geq0$, and $b^{-1}(z)=-2z-1$ for $z<0$.
>
> Therefore $\mathbb N\sim\mathbb Z$ despite $\mathbb N\subsetneq\mathbb Z$.
>
> A simpler counterexample to the finite-injection theorem without finiteness is $s:\mathbb N\to\mathbb N$, $s(n)=n+1$. It is injective but not surjective because $0$ has no preimage.

### 7.4 Relation on sets versus relation on cardinalities

For sets, $\preceq$ is a preorder (reflexive and transitive): the identity is injective, and compositions of injections are injective. Antisymmetry fails, as shown in Section 6.

The natural candidate for the induced relation on cardinalities is

$$
|X|\leq|Y|\quad\Longleftrightarrow\quad X\preceq Y.
$$

For this to be well-defined, changing $X$ and $Y$ to equinumerous representatives must not change the truth of $X\preceq Y$.

Suppose $X'\sim X$, $Y\sim Y'$ and $f:X\to Y$ is injective. Choose bijections $a:X'\to X$ and $b:Y\to Y'$. Then

$$
b\circ f\circ a:X'\longrightarrow Y'
$$

is injective. The converse follows by using the inverse bijections. Thus comparison is independent of representatives.

The antisymmetry of the induced relation is the content of the Schröder–Bernstein theorem. Totality for arbitrary sets follows from the Axiom of Choice and is equivalent to it over ZF. Neither result is proved here, since the recorded lecture ends at the preview.

**Foundational qualification.** In ordinary ZF/ZFC set theory, the collection of all sets is a proper class rather than a set. Equinumerosity can be restricted to any set-sized collection, where the equivalence-class quotient is an ordinary set. Talking about cardinalities as classes of all equinumerous sets is an informal description of their classification, not a literal construction of cardinal numbers as sets. No ordinal-based construction is required for the lecture's finite-cardinality arguments.

### 7.5 Exam-oriented conceptual connections

*These are inferred study priorities, not explicit exam announcements.*

- Define finite and infinite sets without assuming numerical cardinality is already well-defined.
- Explain why the auxiliary function $g$ is introduced, show that it is bijective, and justify the restriction of $f\circ g$.
- Prove existence and uniqueness of the finite cardinality separately.
- Show that an injection between finite sets of equal cardinality is a bijection, and identify exactly where finiteness is used.
- Give a counterexample when finiteness is removed.
- Distinguish the injection-based relation on sets from the induced relation on cardinalities.

## 8. Editorial Notes and Source Checks

- **Source order:** The classmate's photographs are read in reverse upload order (4, 3, 2, 1). Photographs 4 and the beginning of 3 overlap with material from 10 December. The remainder recovers the missed induction argument and corroborates the student's later pages. The student's first photograph is blurred and its number is uncertain; the classmate's notes provide the missing proof structure. No claim is made that every word of the oral lecture is recovered.
- **Canonical sets:** Retained $\ulcorner n\urcorner$ from the previous note and made the empty case explicit. The classmate's handwritten notation varies slightly.
- **Induction:** Distinguished the free induction variable $m$ from the universally quantified $n$. Added the nonempty-domain argument for $n\geq1$. The base case, motivation, swap, composition, and restriction are supported by the notes; the detailed verification of bijectivity and the degenerate case $a=m$ are editorial clarifications.
- **Restriction:** Made the codomain restriction explicit and proved well-definedness, injectivity, and surjectivity. The notes state the intended restriction but abbreviate these details.
- **Finite cardinality:** Preserved the lecture's order: equinumerosity, finite sets, uniqueness theorem, numerical cardinality. Composition follows the direction in both sets of notes, $g\circ f^{-1}$.
- **Surjectivity:** Used the correct negation from the classmate's notebook. The student's corresponding formula is inconsistent with negating surjectivity.
- **Finite-subset property:** Explicitly identified the result used in the set-wise proof, and provided a separate optional proof to avoid a circular argument.
- **Infinite sets:** Preserved the example $\mathbb N\subsetneq\mathbb Z$ and their equinumerosity; the explicit bijection and successor example are supplementary.
- **Ordering:** Both notebooks contain wording calling the relation on all sets a total partial order. Preserved the issue and distinguished preorder on sets, partial order on cardinalities, and the role of choice. The precise spoken wording is not independently verified. The classmate also records an informal analogy involving different growth speeds of functions; its exact wording is faint, and growth rate is not a criterion for cardinality, so it is not included as a formal result.
- **Lecture boundary:** No proof of Schröder–Bernstein or cardinal comparability is recorded in these pages. Neither is attributed to this lecture. The representative-independence argument in Section 7.4 is explicitly supplementary.
- No new explicit examination announcement is visible in the supplied notes.
