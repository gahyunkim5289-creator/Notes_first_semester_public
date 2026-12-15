# Analysis I — Lecture Notes (15 December 2026)

**University of Primorska — FAMNIT | Fall 2026**  
**Chapter IV. Continuity — Infinite Limits, Limits at Infinity and Continuous Functions**

Reconstructed from the eight supplied blackboard photographs taken between 13:14 and 14:30 on 15 December 2026. This lecture continues Section IV-4 from 9 December and introduces limits at infinity and continuity. The mathematical statements, proofs, observations and editorial comments are in English. The notes preserve the mathematical content and order of the photographed material; they are not a verbatim transcript of the lecture.

- **[BOARD]** — a definition, statement, example or identity visible in the photographs.
- **[BOARD PROOF]** — a reconstruction of the photographed argument, with notation and English prose standardized.
- **[STATED]** — a result stated on the board without a complete photographed proof.
- **[SUPPLEMENT]** — an additional verification, explanation or proof supplied for study and not attributed to the lecturer.
- **[EDITORIAL NOTE]** — a correction, clarification or transcription limitation.

## Lecture map — photographic order

| Time | Material |
|---|---|
| 13:14 | Infinite limits at a finite accumulation point (review); one-sided infinite limits; examples involving $1/x^2$ and $1/x$ |
| 13:34 | Sequential Characterization of positive infinite limits; Comparison Proposition and proof of its first part |
| 13:51 | One-sided versions of preceding assertions; arithmetic of infinite limits and indeterminate forms; finite limits at infinity |
| 14:01 | Limit of the reciprocal function at positive infinity; infinite limits at infinity; Sequential Characterization at infinity |
| 14:16 | Operations on limits at infinity; Comparison; Sandwich Theorem and the rationalization example |
| 14:27 | Continuity at a point and on a domain; equivalence with a function limit at a domain accumulation point; domain with an isolated point |
| 14:30 | Proof of the continuity equivalence; remaining upper-board material from the preceding example |

> [!note] Source and conventions
> Here $\mathbb N=\{1,2,\ldots\}$. As in the preceding lecture, an ordinary function limit at a finite point is defined only at an accumulation point of the relevant domain. A one-sided limit is a limit of a restriction. The symbols $+\infty$ and $-\infty$ denote modes of divergence, not real function values. Where a board statement uses “similarly” or gives only a rule, an expanded argument is marked as supplementary. The board headings IV-4, IV-5 and IV-6 are retained; some older headings remain visible on reused panels.

---

# IV-4. Infinite Limits (continued)

## 1. Definition — Infinite limits at a finite point [BOARD / REVIEW]

Let $D\subseteq\mathbb R$, let $f:D\to\mathbb R$ be a function, and let $a$ be an accumulation point of $D$.

We write

$$\boxed{\lim_{x\to a}f(x)=+\infty}$$

if

$$\boxed{\forall M\in\mathbb R\;\exists\delta>0\;\forall x\in D\setminus\{a\}:\quad |x-a|<\delta\implies f(x)>M.}$$

Similarly, we write

$$\boxed{\lim_{x\to a}f(x)=-\infty}$$

if

$$\boxed{\forall m\in\mathbb R\;\exists\delta>0\;\forall x\in D\setminus\{a\}:\quad |x-a|<\delta\implies f(x)<m.}$$

These definitions repeat the final material of the 9 December lecture.

> [!note] Observation — control of a whole punctured neighborhood
> The threshold is chosen arbitrarily before the radius. The same positive radius must work for every admissible domain point in that neighborhood. The existence of individual points with arbitrarily large function values is not sufficient for an infinite limit.
>
> It is equivalent to use only positive thresholds for divergence to $+\infty$: given any real $M$, one may apply the positive-threshold condition with $\max\{1,M\}$. Similarly, it is sufficient to use negative thresholds for divergence to $-\infty$.

## 2. Definition — One-sided infinite limits [BOARD]

Let $f:D\to\mathbb R$ be a function, where $D\subseteq\mathbb R$, and let $a\in\mathbb R$. Define

$$\boxed{D_+:=D\cap(a,+\infty),\qquad D_-:=D\cap(-\infty,a).}$$

Assume that $a$ is an accumulation point of $D_+$. We write

$$\boxed{\lim_{x\to a^+}f(x)=+\infty}$$

if

$$\lim_{x\to a}(f|_{D_+})(x)=+\infty.$$

Equivalently,

$$\boxed{\forall M\in\mathbb R\;\exists\delta>0\;\forall x\in D:\quad a<x<a+\delta\implies f(x)>M.}$$

The board indicates that the other three one-sided infinite limits are defined similarly.

### Expanded forms of the remaining definitions [SUPPLEMENT]

The restriction notation gives

$$\begin{aligned}
\lim_{x\to a^-}f(x)=+\infty
&\iff \lim_{x\to a}(f|_{D_-})(x)=+\infty,\\
\lim_{x\to a^+}f(x)=-\infty
&\iff \lim_{x\to a}(f|_{D_+})(x)=-\infty,\\
\lim_{x\to a^-}f(x)=-\infty
&\iff \lim_{x\to a}(f|_{D_-})(x)=-\infty.
\end{aligned}$$

In each case $a$ must be an accumulation point of the corresponding restricted domain. The quantified forms are

$$\begin{aligned}
\lim_{x\to a^-}f(x)=+\infty
&\iff \forall M\in\mathbb R\;\exists\delta>0\;\forall x\in D:
\ a-\delta<x<a\implies f(x)>M,\\
\lim_{x\to a^+}f(x)=-\infty
&\iff \forall m\in\mathbb R\;\exists\delta>0\;\forall x\in D:
\ a<x<a+\delta\implies f(x)<m,\\
\lim_{x\to a^-}f(x)=-\infty
&\iff \forall m\in\mathbb R\;\exists\delta>0\;\forall x\in D:
\ a-\delta<x<a\implies f(x)<m.
\end{aligned}$$

> [!note] Observation — restriction rather than a new limit mechanism
> These are the definitions from Section 1 applied to $f|_{D_+}$ or $f|_{D_-}$. As in the finite one-sided limits of 9 December, the inequalities on the input already exclude $a$. The extra condition $x\ne a$ in the board's right-hand formula is therefore redundant but harmless.

## 3. Example — The infinite limit of the reciprocal square [BOARD PROOF]

Consider $f:\mathbb R\setminus\{0\}\to\mathbb R$, $f(x)=1/x^2$. Then

$$\boxed{\lim_{x\to0}\frac1{x^2}=+\infty.}$$

### Proof

Let $M\in\mathbb R$ be arbitrary.

**Case 1.** Suppose $M\le0$. Take $\delta=1$. For every $x\in\mathbb R\setminus\{0\}$, in particular for those satisfying $|x|<\delta$,

$$\frac1{x^2}>0\ge M.$$

**Case 2.** Suppose $M>0$. Take

$$\boxed{\delta:=\frac1{\sqrt M}>0.}$$

For every $x\in\mathbb R\setminus\{0\}$ satisfying $|x|<\delta$,

$$0<x^2<\delta^2=\frac1M.$$

Taking reciprocals of positive quantities yields

$$\frac1{x^2}>M.$$

In either case, the required implication holds. Therefore,

$$\lim_{x\to0}\frac1{x^2}=+\infty.\qquad\square$$

> [!note] Observation — discovering the radius
> For a positive threshold $M$, the desired output condition can be rewritten as
> $$\frac1{x^2}>M\iff x^2<\frac1M\iff |x|<\frac1{\sqrt M}\qquad(x\ne0).$$
> This calculation determines the radius. For $M\le0$, no estimate of the distance from zero is needed, since the function is always positive. The separate cases avoid taking a square root or reciprocal of an inadmissible threshold.

## 4. Example — One-sided infinite limits of the reciprocal function [BOARD]

For $f(x)=1/x$ on $\mathbb R\setminus\{0\}$, the board records

$$\boxed{\lim_{x\to0^+}\frac1x=+\infty,\qquad
\lim_{x\to0^-}\frac1x=-\infty.}$$

### Proof of the right-hand limit [BOARD PROOF]

Let $M\in\mathbb R$ be arbitrary.

If $M\le0$, take $\delta=1$. Every $x$ with $0<x<\delta$ satisfies

$$\frac1x>0\ge M.$$

If $M>0$, take $\delta=1/M$. For every $x\in(0,+\infty)$ satisfying $0<x<\delta$,

$$0<x<\frac1M\implies\frac1x>M.$$

Thus

$$\lim_{x\to0^+}\frac1x=+\infty.\qquad\square$$

### Proof of the left-hand limit [SUPPLEMENT]

Let $m\in\mathbb R$ be arbitrary.

If $m\ge0$, choose $\delta=1$. For every $-\delta<x<0$, we have $1/x<0\le m$.

If $m<0$, choose $\delta=-1/m>0$. For every $-\delta<x<0$,

$$0<-x<-\frac1m=\frac1{-m}.$$

Consequently $1/(-x)>-m$, so $1/x<m$.

Therefore,

$$\lim_{x\to0^-}\frac1x=-\infty.\qquad\square$$

> [!note] Graph observation
> The reciprocal graph has a positive branch on $(0,+\infty)$ and a negative branch on $(-\infty,0)$. The two branches exhibit different modes of divergence as the input approaches zero. In contrast, the reciprocal square is positive on both sides.
>
> The photographed argument explicitly establishes the right-hand limit. A separate complete proof of the left-hand assertion is not visible; the argument above is supplementary.

## 5. Proposition — Sequential Characterization of infinite limits [BOARD PROOF]

Let $D\subseteq\mathbb R$, let $a$ be an accumulation point of $D$, and let $f:D\to\mathbb R$.

Then

$$\boxed{\lim_{x\to a}f(x)=+\infty}$$

if and only if for every sequence $(x_n)$ in $D\setminus\{a\}$ such that $x_n\to a$, one has

$$\boxed{\lim_{n\to\infty}f(x_n)=+\infty.}$$

### Proof of the forward direction $(\Rightarrow)$

Suppose that $\lim_{x\to a}f(x)=+\infty$.

Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ such that $x_n\to a$.

Let $M>0$ be arbitrary, as on the board. By the definition of the positive infinite function limit, there exists $\delta>0$ such that, for every $x\in D\setminus\{a\}$,

$$|x-a|<\delta\implies f(x)>M.$$

Since $x_n\to a$, there exists $N\in\mathbb N$ such that

$$|x_n-a|<\delta\qquad\text{for every }n\ge N.$$

Consequently,

$$f(x_n)>M\qquad\text{for every }n\ge N.$$

Since the positive threshold was arbitrary, we conclude that

$$\lim_{n\to\infty}f(x_n)=+\infty.\qquad\square$$

> [!note] Observation — linking thresholds and sequence indices
> The function-limit hypothesis converts the requested output threshold $M$ into a radius $\delta$. Convergence of the input sequence converts that radius into an index threshold $N$. The order of dependence is
> $$M\mapsto\delta\mapsto N.$$
> Once $N$ is fixed, all later output terms exceed $M$. The use of $M>0$ instead of arbitrary real $M$ is sufficient, by the observation in Section 1.

### Proof of the converse $(\Leftarrow)$

Assume that every sequence $(x_n)$ in $D\setminus\{a\}$ converging to $a$ satisfies $f(x_n)\to+\infty$.

Suppose, for a contradiction, that

$$\lim_{x\to a}f(x)=+\infty$$

does not hold. Negating the definition yields

$$\boxed{\exists M\in\mathbb R\;\forall\delta>0\;\exists x\in D\setminus\{a\}:\quad |x-a|<\delta\ \land\ f(x)\le M.}$$

For each $n\in\mathbb N$, take $\delta=1/n$ and choose such a point $x_n\in D\setminus\{a\}$. Then

$$|x_n-a|<\frac1n,\qquad f(x_n)\le M.$$

The first inequality implies $x_n\to a$. The assumption therefore gives $f(x_n)\to+\infty$.

However, the second inequality holds for every $n\in\mathbb N$. In particular, no index can ensure that all subsequent output terms exceed the fixed threshold $M$. This contradicts $f(x_n)\to+\infty$.

Therefore,

$$\lim_{x\to a}f(x)=+\infty.\qquad\square$$

> [!note] Observation — constructing a counterexample sequence
> The negated definition provides a single fixed threshold and a violating domain point in every punctured neighborhood. Choosing the radii $1/n$ produces a sequence approaching $a$ whose images never exceed that threshold.
>
> This is the same construction used in the converse of the Sequential Characterization of finite function limits on 8 December. The only change is the output requirement: $f(x_n)\le M$ replaces $|f(x_n)-L|\ge\varepsilon_0$.

> [!note] Negative infinite limits [SUPPLEMENT]
> The corresponding characterization of $\lim_{x\to a}f(x)=-\infty$ follows by the same reasoning, with the inequalities reversed, or by applying the positive characterization to $-f$. The photographed proposition explicitly develops the positive case; a separate negative-case proof is not recorded.

## 6. Proposition — Comparison [BOARD PROOF]

Let $D\subseteq\mathbb R$, let $f,g:D\to\mathbb R$, and let $a$ be an accumulation point of $D$.

Suppose that there exists $r>0$ such that

$$f(x)\le g(x)\qquad\text{for every }x\in D\setminus\{a\}\text{ with }|x-a|<r.$$

Then:

**(1)** If $\lim_{x\to a}f(x)=+\infty$, then $\lim_{x\to a}g(x)=+\infty$.

**(2)** If $\lim_{x\to a}g(x)=-\infty$, then $\lim_{x\to a}f(x)=-\infty$.

### Proof of (1) [BOARD PROOF]

Let $M\in\mathbb R$ be arbitrary.

Since $\lim_{x\to a}f(x)=+\infty$, there exists $\delta_0>0$ such that, for every $x\in D\setminus\{a\}$,

$$|x-a|<\delta_0\implies f(x)>M.$$

Set

$$\boxed{\delta:=\min\{\delta_0,r\}>0.}$$

Let $x\in D\setminus\{a\}$ satisfy $|x-a|<\delta$. Since $\delta\le\delta_0$ and $\delta\le r$, both the limit condition and the local comparison apply. Hence

$$g(x)\ge f(x)>M.$$

Therefore,

$$\lim_{x\to a}g(x)=+\infty.\qquad\square$$

### Proof of (2) [SUPPLEMENT]

The board states that the second proof is similar.

Let $m\in\mathbb R$ be arbitrary. Since $\lim_{x\to a}g(x)=-\infty$, there exists $\delta_0>0$ such that, for every $x\in D\setminus\{a\}$,

$$|x-a|<\delta_0\implies g(x)<m.$$

Set $\delta=\min\{\delta_0,r\}$. For every admissible $x$ with $|x-a|<\delta$,

$$f(x)\le g(x)<m.$$

Thus $\lim_{x\to a}f(x)=-\infty$. $\square$

> [!note] Observation — why take the minimum?
> The bound $\delta_0$ ensures the required output inequality; the radius $r$ ensures that the comparison between the two functions is available. The smaller radius guarantees both conditions simultaneously. Unlike finite order preservation, the comparison proposition establishes divergence of the second function without assuming that its limit already exists.
>
> The direction of comparison is essential. A smaller function need not diverge to $+\infty$ merely because a larger one does; a larger function need not diverge to $-\infty$ merely because a smaller one does.

## 7. Remark — One-sided versions [BOARD]

The preceding assertions also hold for one-sided limits.

> [!note] Justification [SUPPLEMENT]
> Apply the corresponding result to the restrictions on $D_+$ or $D_-$, provided that $a$ is an accumulation point of that restricted domain. For a sequential characterization, the input sequences must lie on the appropriate side. For comparison, the inequality need only hold on that side near $a$.

## 8. Theorem — Operations on infinite limits [STATED]

The rules for limits of sums, products, quotients and scalar multiplication are valid for infinite limits whenever the corresponding operation is defined.

The board illustrates this with the conventions

$$\begin{aligned}
(+\infty)+(+\infty)&=+\infty,\\
(+\infty)\cdot c&=+\infty\qquad(c>0),\\
(+\infty)\cdot c&=-\infty\qquad(c<0).
\end{aligned}$$

For instance, if

$$\lim_{x\to a}f(x)=+\infty,\qquad
\lim_{x\to a}g(x)=+\infty,$$

then

$$\boxed{\lim_{x\to a}(f+g)(x)=+\infty.}$$

> [!note] Editorial clarification
> These conventions describe limits of functions, not ordinary arithmetic of real numbers. The photographed statement is general and gives examples rather than a complete table of all cases. Quotients must be defined on the domain used for the limit. In particular, the theorem does not assign a result to an indeterminate form. No complete proof of the arithmetic theorem is visible in the supplied photographs.

### Sample direct proof for the sum [SUPPLEMENT]

Let $M\in\mathbb R$ be arbitrary. By the two positive infinite limits, there exist $\delta_1,\delta_2>0$ such that for admissible inputs sufficiently close to $a$,

$$f(x)>\frac M2\quad\text{and}\quad g(x)>\frac M2,$$

respectively. Set $\delta=\min\{\delta_1,\delta_2\}$. For every $x\in D\setminus\{a\}$ satisfying $|x-a|<\delta$,

$$f(x)+g(x)>M.$$

Hence $(f+g)(x)\to+\infty$ as $x\to a$. $\square$

## 9. Remark — Indeterminate forms [BOARD]

The arithmetic rules do not give a conclusion solely from the following forms:

$$\boxed{(+\infty)\cdot0,\qquad
(+\infty)-(+\infty),\qquad
\frac{+\infty}{+\infty},\qquad \frac00,\quad\text{etc.}}$$

> [!note] Observation [SUPPLEMENT]
> “Indeterminate” means that the component limits alone do not determine the limit of the combined expression. It does not mean that the limit necessarily fails to exist.
>
> For example, as $x\to0^+$, each of $1/x$, $2/x$ and $1/x+1$ diverges to $+\infty$, but
> $$\frac1x-\frac1x=0,\qquad
> \frac2x-\frac1x=\frac1x,\qquad
> \left(\frac1x+1\right)-\frac1x=1.$$
> Thus the same formal type $+\infty-(+\infty)$ can yield distinct finite limits or an infinite limit. These examples are supplied for study and are not recorded as board examples.

---

# IV-5. Limits at Infinity

## 10. Definition — Finite limits at infinity [BOARD]

Let $D\subseteq\mathbb R$ be unbounded above, that is,

$$\forall M\in\mathbb R\;\exists x\in D:\quad x>M.$$

Let $f:D\to\mathbb R$ and let $L\in\mathbb R$.

We write

$$\boxed{\lim_{x\to+\infty}f(x)=L}$$

if

$$\boxed{\forall\varepsilon>0\;\exists A\in\mathbb R\;\forall x\in D:\quad x>A\implies |f(x)-L|<\varepsilon.}$$

If $D$ is unbounded below, that is,

$$\forall m\in\mathbb R\;\exists x\in D:\quad x<m,$$

we write

$$\boxed{\lim_{x\to-\infty}f(x)=L}$$

if

$$\boxed{\forall\varepsilon>0\;\exists A\in\mathbb R\;\forall x\in D:\quad x<A\implies |f(x)-L|<\varepsilon.}$$

The board sketches a function whose graph eventually remains inside a horizontal strip about the value $L$.

> [!note] Observation — input thresholds replace neighborhood radii
> At a finite point $a$, inputs are controlled by $0<|x-a|<\delta$. At positive infinity, inputs are controlled by $x>A$; at negative infinity, by $x<A$. The output tolerance is still $\varepsilon>0$.
>
> The domain need not contain an entire ray. It need only be unbounded in the indicated direction, and the implication is required for every sufficiently large (or sufficiently negative) input that actually belongs to $D$.

> [!note] Why is unboundedness required? [SUPPLEMENT]
> If $D$ were bounded above, an upper bound could be chosen as $A$. Then there would be no $x\in D$ with $x>A$, making the implication vacuously true for every candidate $L$. Unboundedness prevents this degeneracy, just as the accumulation-point condition prevents it for a function limit at a finite point.

## 11. Example — Reciprocal function at positive infinity [BOARD PROOF]

Consider

$$f:\mathbb R\setminus\{0\}\to\mathbb R\setminus\{0\},\qquad f(x)=\frac1x.$$

Then

$$\boxed{\lim_{x\to+\infty}\frac1x=0.}$$

### Proof

Let $\varepsilon>0$ be arbitrary. Choose

$$\boxed{A:=\frac1\varepsilon.}$$

For every $x\in\mathbb R\setminus\{0\}$ satisfying $x>A$, we have $x>A>0$, and hence

$$\left|\frac1x-0\right|=\frac1x<\frac1A=\varepsilon.$$

Therefore,

$$\lim_{x\to+\infty}\frac1x=0.\qquad\square$$

> [!note] Observation — the candidate limit need not belong to the image
> The reciprocal function never takes the value zero, but its values approach zero at infinity. This is compatible with the limit definition, which controls distances from the candidate limit and does not require that it be attained.
>
> The choice $A=1/\varepsilon$ comes from solving the desired inequality $1/x<\varepsilon$ for positive $x$. Unlike a finite-point proof, the input neighborhood becomes a tail of the domain.

## 12. Definition — Infinite limits at infinity [BOARD]

Let $D\subseteq\mathbb R$ be unbounded above, and let $f:D\to\mathbb R$ be a function.

We write

$$\boxed{\lim_{x\to+\infty}f(x)=+\infty}$$

if

$$\boxed{\forall M\in\mathbb R\;\exists A\in\mathbb R\;\forall x\in D:\quad x>A\implies f(x)>M.}$$

If $D$ is unbounded below, we write

$$\boxed{\lim_{x\to-\infty}f(x)=+\infty}$$

if

$$\boxed{\forall M\in\mathbb R\;\exists A\in\mathbb R\;\forall x\in D:\quad x<A\implies f(x)>M.}$$

The board indicates that the definitions for negative infinite output limits are analogous.

### Expanded negative-output definitions [SUPPLEMENT]

For $D$ unbounded above,

$$\lim_{x\to+\infty}f(x)=-\infty$$

if

$$\forall m\in\mathbb R\;\exists A\in\mathbb R\;\forall x\in D:\quad x>A\implies f(x)<m.$$

For $D$ unbounded below,

$$\lim_{x\to-\infty}f(x)=-\infty$$

if

$$\forall m\in\mathbb R\;\exists A\in\mathbb R\;\forall x\in D:\quad x<A\implies f(x)<m.$$

> [!note] Observation — separate the input and the output
> The sign in $x\to\pm\infty$ determines the direction of the input tail. The sign of the output limit determines whether the function values must eventually exceed every threshold or fall below every threshold. Neither sign determines the other.

## 13. Proposition — Sequential Characterization of limits at infinity [STATED]

Let $D\subseteq\mathbb R$ be unbounded above, let $f:D\to\mathbb R$, and let $L\in\mathbb R$ or $L=+\infty$ or $L=-\infty$.

Then

$$\boxed{\lim_{x\to+\infty}f(x)=L}$$

if and only if for every sequence $(x_n)$ in $D$ satisfying

$$\lim_{n\to\infty}x_n=+\infty,$$

one has

$$\boxed{\lim_{n\to\infty}f(x_n)=L.}$$

The analogous statements are valid for limits at minus infinity, when $D$ is unbounded below.

> [!important] Source boundary
> The photograph at 14:01 contains the statement for finite and infinite output limits and the remark concerning negative infinity. It does not show a complete proof. The following proofs are supplied to explain the connection to the earlier Sequential Characterizations.

### Proof for a finite output limit at positive infinity [SUPPLEMENT]

**Forward implication.** Assume $\lim_{x\to+\infty}f(x)=L$, where $L\in\mathbb R$. Let $(x_n)$ be an arbitrary sequence in $D$ with $x_n\to+\infty$.

Let $\varepsilon>0$. By the definition of the function limit, there exists $A\in\mathbb R$ such that

$$x\in D,\quad x>A\implies |f(x)-L|<\varepsilon.$$

Since $x_n\to+\infty$, there exists $N\in\mathbb N$ such that $x_n>A$ for all $n\ge N$. Hence

$$|f(x_n)-L|<\varepsilon\qquad(n\ge N).$$

Therefore $f(x_n)\to L$.

**Reverse implication.** Assume the sequential condition. Suppose that the function limit is not $L$. Then

$$\exists\varepsilon_0>0\;\forall A\in\mathbb R\;\exists x\in D:\quad x>A\ \land\ |f(x)-L|\ge\varepsilon_0.$$

For each $n\in\mathbb N$, apply this statement with $A=n$ and choose a corresponding $x_n\in D$. Then

$$x_n>n,\qquad |f(x_n)-L|\ge\varepsilon_0.$$

The first condition gives $x_n\to+\infty$, by the comparison principle for sequences. But the second condition contradicts $f(x_n)\to L$. Therefore $\lim_{x\to+\infty}f(x)=L$. $\square$

### Proof for a positive infinite output limit at positive infinity [SUPPLEMENT]

**Forward implication.** Suppose $\lim_{x\to+\infty}f(x)=+\infty$. Let $(x_n)$ be an arbitrary sequence in $D$ satisfying $x_n\to+\infty$.

Given $M\in\mathbb R$, choose $A\in\mathbb R$ such that $f(x)>M$ for every $x\in D$ with $x>A$. Since $x_n\to+\infty$, there exists $N$ such that $x_n>A$ for every $n\ge N$. Then $f(x_n)>M$ for every $n\ge N$. Thus $f(x_n)\to+\infty$.

**Reverse implication.** If the asserted function limit fails, its negation gives

$$\exists M\in\mathbb R\;\forall A\in\mathbb R\;\exists x\in D:\quad x>A\ \land\ f(x)\le M.$$

Choose $x_n\in D$ with $x_n>n$ and $f(x_n)\le M$. Then $x_n\to+\infty$, whereas $f(x_n)$ cannot tend to $+\infty$. This contradicts the sequential hypothesis. $\square$

> [!note] Remaining cases [SUPPLEMENT]
> For negative infinite output, use $f(x)<m$ and negate it as $f(x)\ge m$, or apply the positive-output argument to $-f$. For negative infinite input, use the inequalities $x<A$ and choose $A=-n$ in the converse construction. This gives $x_n<-n$ and hence $x_n\to-\infty$.
>
> Notice the parallel with the finite-point converse: $|x_n-a|<1/n$ is replaced by $x_n>n$ (or $x_n<-n$). In both settings the sequence is constructed to satisfy the desired input behavior and to violate a single fixed output requirement.

## 14. Theorem — Operations on limits at infinity [STATED]

The rules for limits of sums, scalar multiples, products and quotients also hold for limits at infinity, with the usual conventions.

For finite $L,T\in\mathbb R$, the board illustrates the product rule with a sketch of functions satisfying

$$f(x)\to L,\qquad g(x)\to T,\qquad f(x)g(x)\to LT.$$

The general arithmetic statement includes the usual defined infinite-limit operations and excludes indeterminate forms.

### Transfer argument for finite output limits [SUPPLEMENT]

Suppose $D$ is unbounded above and $f,g:D\to\mathbb R$ satisfy $\lim_{x\to+\infty}f(x)=L$ and $\lim_{x\to+\infty}g(x)=T$, with both limits finite.

Let $(x_n)$ be an arbitrary sequence in $D$ with $x_n\to+\infty$. By Section 13,

$$f(x_n)\to L,\qquad g(x_n)\to T.$$

Applying the arithmetic of sequence limits gives

$$\begin{aligned}
(f+g)(x_n)&\to L+T,\\
(cf)(x_n)&\to cL\qquad(c\in\mathbb R),\\
(fg)(x_n)&\to LT.
\end{aligned}$$

If $T\ne0$ and the quotient is defined on $D$, then

$$\frac{f(x_n)}{g(x_n)}\to\frac LT.$$

The arbitrariness of $(x_n)$ and the reverse direction of Section 13 yield the corresponding function-limit formulas. $\square$

> [!note] Source and domain qualifications
> The board states the operation rules without giving a full proof or a complete list of infinite cases. The preceding argument illustrates the finite cases only. The analogous transfer is available for infinite cases for which the corresponding sequence-limit rule is established. Division requires a nonzero denominator on the domain under consideration. A finite nonzero denominator limit guarantees eventual nonvanishing, as discussed on 8 and 9 December.

## 15. Proposition — Comparison at infinity [STATED]

Let $D\subseteq\mathbb R$ be unbounded above, and let $f,g:D\to\mathbb R$.

Assume that there exists $A\in\mathbb R$ such that

$$\forall x\in D:\quad x>A\implies f(x)\le g(x).$$

Then:

**(1)** If $\lim_{x\to+\infty}f(x)=+\infty$, then $\lim_{x\to+\infty}g(x)=+\infty$.

**(2)** If $\lim_{x\to+\infty}g(x)=-\infty$, then $\lim_{x\to+\infty}f(x)=-\infty$.

The analogous claims are valid for limits at minus infinity.

### Direct proof [SUPPLEMENT]

For (1), let $M\in\mathbb R$ be arbitrary. Since $f(x)\to+\infty$ as $x\to+\infty$, there exists $B\in\mathbb R$ such that

$$x\in D,\quad x>B\implies f(x)>M.$$

Set $C=\max\{A,B\}$. For every $x\in D$ satisfying $x>C$,

$$g(x)\ge f(x)>M.$$

Hence $g(x)\to+\infty$.

For (2), given $m\in\mathbb R$, choose $B$ such that $g(x)<m$ whenever $x\in D$ and $x>B$. With the same choice $C=\max\{A,B\}$, every $x\in D$ with $x>C$ satisfies

$$f(x)\le g(x)<m.$$

Thus $f(x)\to-\infty$. $\square$

> [!note] Observation — the threshold direction
> At positive infinity, taking the maximum of two thresholds ensures both tail conditions. At negative infinity, where the conditions are $x<A$ and $x<B$, one takes the minimum instead. At a finite point, one takes the minimum of two radii. All three choices accomplish the same task: selecting a subset on which both hypotheses apply.

## 16. Theorem — Sandwich Theorem at infinity [STATED]

Let $D\subseteq\mathbb R$ be unbounded above, and let $f,g,h:D\to\mathbb R$.

Assume that there exists $A\in\mathbb R$ such that

$$\forall x\in D:\quad x>A\implies f(x)\le g(x)\le h(x).$$

Let $L\in\mathbb R$. If

$$\lim_{x\to+\infty}f(x)=L=\lim_{x\to+\infty}h(x),$$

then

$$\boxed{\lim_{x\to+\infty}g(x)=L.}$$

The board illustrates three curves with the middle curve lying between the other two on the relevant tail.

### Proof [SUPPLEMENT]

Let $\varepsilon>0$ be arbitrary.

By the two given limits, there exist $B_f,B_h\in\mathbb R$ such that

$$\begin{aligned}
x\in D,\quad x>B_f&\implies L-\varepsilon<f(x)<L+\varepsilon,\\
x\in D,\quad x>B_h&\implies L-\varepsilon<h(x)<L+\varepsilon.
\end{aligned}$$

Set $C=\max\{A,B_f,B_h\}$. For every $x\in D$ with $x>C$,

$$L-\varepsilon<f(x)\le g(x)\le h(x)<L+\varepsilon.$$

Therefore $|g(x)-L|<\varepsilon$, proving

$$\lim_{x\to+\infty}g(x)=L.\qquad\square$$

> [!note] Observation
> The two outer limits are assumed; the middle limit is a conclusion. The local order condition now means order on an entire sufficiently far tail of $D$. This is the counterpart of the Sandwich Theorem for finite function limits from 9 December.
>
> The analogous finite-output result for negative infinity follows by using lower tails and the minimum of the input thresholds. A separate proof at either infinity is not recorded in the supplied photographs.

## 17. Example — Rationalization and the Sandwich Theorem [BOARD PROOF]

Determine

$$\lim_{x\to+\infty}\left(\sqrt{x^2+1}-x\right).$$

### Observation — rationalization

The formal difference of two quantities tending to $+\infty$ cannot be evaluated by the subtraction rule. The board uses the conjugate expression:

$$\begin{aligned}
(\sqrt{x^2+1}-x)(\sqrt{x^2+1}+x)
&=x^2+1-x^2\\
&=1.
\end{aligned}$$

Consequently,

$$\sqrt{x^2+1}-x=\frac1{\sqrt{x^2+1}+x}.$$

The denominator is positive for every real $x$, since $\sqrt{x^2+1}>|x|$.

### Application of the Sandwich Theorem

For $x>0$, $\sqrt{x^2+1}>x$, so

$$\sqrt{x^2+1}+x>2x>0.$$

Hence

$$\boxed{0<\frac1{\sqrt{x^2+1}+x}<\frac1{2x}.}$$

Take the lower function to be the constant function $f(x)=0$, the middle function to be $g(x)=1/(\sqrt{x^2+1}+x)$ and the upper function to be $h(x)=1/(2x)$, all restricted to the common domain $(0,+\infty)$.

By the limit of the reciprocal function and the scalar rule,

$$\lim_{x\to+\infty}0=0=\lim_{x\to+\infty}\frac1{2x}.$$

The Sandwich Theorem therefore gives

$$\lim_{x\to+\infty}\frac1{\sqrt{x^2+1}+x}=0.$$

It follows that

$$\boxed{\lim_{x\to+\infty}(\sqrt{x^2+1}-x)=0.}\qquad\square$$

> [!note] Observation — why rationalize?
> The two large terms nearly cancel, so treating their limits separately loses the information needed to evaluate their difference. Multiplication by the conjugate exposes the exact numerator $1$ and turns the problem into a comparison of positive reciprocals.
>
> The bound $1/(2x)$ is useful because its limit follows immediately from Section 11. The proof does not require a separate theorem about the limit of a square-root expression.

> [!note] Editorial clarification
> The board gives the factorization, the bound for $x>0$ and the use of the constant and reciprocal functions. The common domain $(0,+\infty)$ and the positivity of the denominator are made explicit here to justify the application of the theorem. The argument can be read across the 14:16 photograph and the remaining upper-board material visible at 14:30.

---

# IV-6. Continuous Functions

## 18. Definition — Continuity at a point and on a domain [BOARD]

Let $D\subseteq\mathbb R$, let $a\in D$, and let $f:D\to\mathbb R$ be a function.

We say that $f$ is **continuous at $a$** if

$$\boxed{\forall\varepsilon>0\;\exists\delta>0\;\forall x\in D:\quad |x-a|<\delta\implies |f(x)-f(a)|<\varepsilon.}$$

We say that $f$ is **continuous on $D$** if it is continuous at every point of $D$.

> [!note] Observation — the point itself now belongs to the domain
> The definition of continuity requires $a\in D$, since $f(a)$ appears in the condition. It does not require that $a$ be an accumulation point of $D$. Moreover, the quantified inputs range over all of $D$, including $a$.
>
> By contrast, the ordinary function-limit definition requires an accumulation point and compares nearby function values with a candidate $L$, independently of whether $f(a)$ is defined.

### Comparison with the definition of a function limit [SUPPLEMENT]

| Function limit at a finite point | Continuity at a point |
|---|---|
| $a$ is an accumulation point of $D$ | $a\in D$ |
| $L\in\mathbb R$ is a proposed output limit | The output value is fixed as $f(a)$ |
| $x\in D\setminus\{a\}$ | $x\in D$ |
| $|x-a|<\delta\implies |f(x)-L|<\varepsilon$ | $|x-a|<\delta\implies |f(x)-f(a)|<\varepsilon$ |

Both definitions have the order $\forall\varepsilon>0\;\exists\delta>0\;\forall x$. Continuity on a domain means that this condition holds at each of its points; the radius may depend on the point $a$ as well as on $\varepsilon$.

## 19. Proposition — Continuity and function limits [BOARD PROOF]

Let $f:D\to\mathbb R$ and assume that $a\in D$ is an accumulation point of $D$.

Then

$$\boxed{f\text{ is continuous at }a\iff\lim_{x\to a}f(x)=f(a).}$$

### Proof [BOARD PROOF]

The two definitions impose the same condition for $x\ne a$.

For $x=a$, the condition in the definition of continuity is automatically satisfied, because

$$|f(a)-f(a)|=|0|=0<\varepsilon$$

for every $\varepsilon>0$.

Therefore, the two conditions are equivalent. $\square$

> [!note] Observation — the exact role of the assumptions
> The membership assumption $a\in D$ ensures that $f(a)$ exists. The accumulation-point assumption ensures that the function-limit expression is defined in the sense used in this course. The proof then compares the two quantified conditions directly. No additional limit theorem is required.
>
> The case $x=a$ does not introduce any extra restriction on the radius because the output error there is identically zero.

### Expanded two-direction argument [SUPPLEMENT]

If $f$ is continuous at $a$, take any $\varepsilon>0$ and a radius supplied by continuity. The same implication holds on the smaller set $D\setminus\{a\}$. Thus $\lim_{x\to a}f(x)=f(a)$.

Conversely, suppose $\lim_{x\to a}f(x)=f(a)$. Given $\varepsilon>0$, choose a radius supplied by the function-limit condition. Let $x\in D$ satisfy $|x-a|<\delta$. If $x\ne a$, the desired inequality follows from the limit. If $x=a$, it follows from $0<\varepsilon$. Thus the radius works for every admissible input, so $f$ is continuous at $a$. $\square$

## 20. Example — A domain containing an isolated point [BOARD]

Consider

$$\boxed{D=(0,1)\cup\{2\}.}$$

The set of accumulation points of $D$ is

$$[0,1].$$

The preceding proposition applies for precisely the points

$$\boxed{a\in D\cap[0,1]=(0,1).}$$

The photographed number-line sketch separates the interval from the isolated point at $2$.

> [!note] Verification of the accumulation-point set [SUPPLEMENT]
> By the interval examples from 8 December, every point of $[0,1]$ is an accumulation point of $(0,1)$, hence also of $D$. The point $2$ is not an accumulation point: its punctured neighborhood of radius $1/2$ contains no point of $D$. Every other point outside $[0,1]\cup\{2\}$ has positive distance from $[0,1]$ and from $2$, so an appropriately small neighborhood excludes $D$ entirely.

### Continuity at the isolated point [SUPPLEMENT]

Every function $f:D\to\mathbb R$ is continuous at $2$.

**Proof.** Let $\varepsilon>0$ be arbitrary and take $\delta=1/2$. If $x\in D$ and $|x-2|<\delta$, then $x=2$. Hence

$$|f(x)-f(2)|=0<\varepsilon.$$

Therefore $f$ is continuous at $2$. $\square$

> [!note] Observation — why the preceding proposition does not cover every domain point
> Under the course's function-limit convention, $\lim_{x\to2}f(x)$ is not defined as an ordinary function limit, because $2$ is not an accumulation point of $D$. Nevertheless, the definition of continuity applies and is satisfied there. At $0$ and $1$, the opposite distinction holds: ordinary function limits may be considered, but continuity of $f$ at those points is not defined because they do not belong to $D$.
>
> The board explicitly identifies the domain, its accumulation-point set and the points to which the proposition applies. The separate proof of automatic continuity at the isolated point is supplementary.

---

# Study supplement — logical structure and proof writing

## 21. Logical dependencies

### Four kinds of input-output behavior

| Input behavior | Finite output $L$ | Positive infinite output |
|---|---|---|
| $x\to a$ | $0<|x-a|<\delta\implies |f(x)-L|<\varepsilon$ | $0<|x-a|<\delta\implies f(x)>M$ |
| $x\to+\infty$ | $x>A\implies |f(x)-L|<\varepsilon$ | $x>A\implies f(x)>M$ |

The negative input and output cases are obtained by changing the relevant tail direction or output inequality, not by changing the logical order of quantifiers.

- At a finite point, existence of admissible inputs is guaranteed by the accumulation-point hypothesis.
- At infinity, the corresponding condition is unboundedness of the domain.
- Sequential characterizations transfer function-limit statements to sequence-limit statements.
- Comparison and Sandwich Theorems extend pointwise inequalities to conclusions about limits.
- Continuity fixes the candidate finite output to $f(a)$ and includes the point $a$ among admissible inputs.

### The repeated counterexample construction

| Desired input behavior | Construction after negating the output condition |
|---|---|
| $x_n\to a$ | Choose $x_n\in D\setminus\{a\}$ with $|x_n-a|<1/n$ |
| $x_n\to+\infty$ | Choose $x_n\in D$ with $x_n>n$ |
| $x_n\to-\infty$ | Choose $x_n\in D$ with $x_n<-n$ |

In each case, the negation supplies a fixed output violation at every chosen input. That fixed violation contradicts the asserted convergence or divergence of the output sequence.

### Combining conditions on the input

| Input condition | Choice that enforces both conditions |
|---|---|
| $|x-a|<\delta_1$ and $|x-a|<\delta_2$ | $\delta=\min\{\delta_1,\delta_2\}$ |
| $x>A_1$ and $x>A_2$ | $A=\max\{A_1,A_2\}$ |
| $x<A_1$ and $x<A_2$ | $A=\min\{A_1,A_2\}$ |

This is the same restriction principle in three different forms.

## 22. Proof-writing patterns

**Positive infinite limit at a finite point.** Let $M\in\mathbb R$ be arbitrary. Choose $\delta>0$. Let $x\in D\setminus\{a\}$ satisfy $|x-a|<\delta$. Establish $f(x)>M$.

**Finite limit at positive infinity.** Let $\varepsilon>0$ be arbitrary. Choose $A\in\mathbb R$. For every $x\in D$ with $x>A$, establish $|f(x)-L|<\varepsilon$.

**Infinite limit at infinity.** Let the output threshold be arbitrary. Select an input threshold so that all admissible points in the corresponding tail satisfy the required output inequality.

**Sequential method.** Let $(x_n)$ be an arbitrary sequence in the relevant domain satisfying the input limit condition. Prove the required limit of $(f(x_n))$ by the theory of sequences, then invoke the Sequential Characterization.

**Comparison at a finite point.** First obtain a radius from the known infinite limit. Intersect the resulting neighborhood with the neighborhood in the local order hypothesis by taking the minimum of the two radii.

**Comparison or sandwiching at positive infinity.** Obtain the necessary thresholds from the known limits and the order hypothesis. Take their maximum, so that every subsequent admissible input satisfies all conditions.

**Continuity.** Fix the point $a\in D$. Let $\varepsilon>0$ be arbitrary. Choose $\delta>0$ and show that every $x\in D$ with $|x-a|<\delta$ satisfies $|f(x)-f(a)|<\varepsilon$.

### Common logical errors

- Reversing the direction of an implication in a quantified limit definition.
- Allowing the fixed threshold in a negated limit definition to depend on the input radius or threshold.
- Proving a sequential characterization for only one convenient sequence when the required assertion is universal.
- Assuming that an unbounded function necessarily has an infinite limit.
- Forgetting that the input must lie in the relevant restricted domain for a one-sided limit.
- Choosing $1/M$ or $1/\sqrt M$ without first ensuring $M>0$.
- Using a maximum of radii, or a minimum of positive-infinity thresholds, when both conditions must hold.
- Inferring a specific answer from an indeterminate form without transforming or estimating the expression.
- Confusing divergence of the input with divergence of the output.
- Omitting the appropriate unboundedness hypothesis when defining a limit at infinity.
- Treating $+\infty$ or $-\infty$ as real function values.
- Assuming continuity is defined only at accumulation points.
- Applying the continuity-limit equivalence at a point outside the domain or at an isolated point without checking its hypotheses.

## 23. Independent proof practice

The following statements reproduce photographed results and examples or explicitly marked supplementary extensions. They are listed without hints for independent practice.

**(1)** State the definitions of positive and negative infinite function limits at a finite accumulation point.

**(2)** State the four one-sided infinite-limit definitions using restrictions to $D_+$ and $D_-$.

**(3)** Prove by the definition that $\lim_{x\to0}1/x^2=+\infty$.

**(4)** Prove that $\lim_{x\to0^+}1/x=+\infty$ and $\lim_{x\to0^-}1/x=-\infty$. The explicit left-hand proof is supplementary.

**(5)** Prove both directions of the Sequential Characterization of positive infinite function limits at a finite point.

**(6)** Prove both parts of the Comparison Proposition for infinite limits at a finite point under its local order hypothesis. The explicit proof of the second part is supplementary.

**(7)** State the usual arithmetic conventions for the infinite-limit examples in Section 8, and identify the indeterminate forms listed in Section 9.

**(8)** State the definitions of finite and infinite limits as $x\to+\infty$ and as $x\to-\infty$, including the corresponding domain hypotheses.

**(9)** Prove directly that $\lim_{x\to+\infty}1/x=0$.

**(10) [STATED / SUPPLEMENTARY PROOF]** Prove the Sequential Characterization of a finite function limit at positive infinity, and the analogous characterization for positive infinite output.

**(11) [STATED / SUPPLEMENTARY PROOF]** Prove the Comparison Proposition at positive infinity.

**(12) [STATED / SUPPLEMENTARY PROOF]** Prove the Sandwich Theorem at positive infinity for a finite common outer limit.

**(13)** Determine $\lim_{x\to+\infty}(\sqrt{x^2+1}-x)$ using rationalization and the Sandwich Theorem.

**(14)** State the definition of continuity at a point and on a domain.

**(15)** Prove that if $a\in D$ is an accumulation point of $D$, then $f$ is continuous at $a$ if and only if $\lim_{x\to a}f(x)=f(a)$.

**(16)** For $D=(0,1)\cup\{2\}$, determine its accumulation points and the points at which the preceding proposition applies.

**(17) [SUPPLEMENT]** Prove that every function $f:D\to\mathbb R$ is continuous at an isolated point of $D$.

---

# Source register — 15 December 2026 blackboard photographs

| Photograph | Time | Sections | Material and transcription notes |
|---|---|---|---|
| 1000077345.jpg | 13:14 | 1–4 | Review of infinite limits; one-sided definition by restriction; analogous signs and directions; reciprocal-square and reciprocal examples. The right-hand reciprocal proof is visible; a separate complete left-hand proof is not recorded. |
| 1000077347.jpg | 13:34 | 5–6 | Sequential Characterization of positive infinite limits, both directions; Comparison Proposition, first proof and “similar” for the second. The forward proof uses $M>0$; this suffices for arbitrary real thresholds. |
| 1000077349.jpg | 13:51 | 7–10 | One-sided remark, arithmetic of infinite limits, indeterminate forms, finite limits at positive and negative infinity; horizontal-strip sketch. |
| 1000077351.jpg | 14:01 | 11–13 | Reciprocal function at positive infinity, infinite-output definitions at infinity, sequential proposition for finite or infinite outputs. The sequential proposition is stated without a recorded proof. |
| 1000077352.jpg | 14:16 | 14–17 | Arithmetic rules at infinity, Comparison, Sandwich Theorem and rationalization example. The example's bound is also visible in the later photograph. General theorems are stated rather than proved in the supplied images. |
| 1000077353.jpg | 14:27 | 18–19 | Definition of continuity at a point and on the domain; proposition linking continuity to the ordinary function limit. |
| 1000077354.jpg | 14:27 | 20 | Close view of $D=(0,1)\cup\{2\}$, its accumulation points $[0,1]$ and the intersection $(0,1)$ where the continuity proposition applies. |
| 1000077355.jpg | 14:30 | 17, 19 | Remaining rationalization example on the upper board; complete short proof of the continuity-limit equivalence on the lower board. Older IV-4 heading remains on the reused panel. |

No external sources were used. All eight supplied photographs are represented in this register. Notation and English prose are standardized; explicit quantifier scope and common-domain conditions are supplied where the handwritten presentation is abbreviated. Supplementary proofs, analogous cases, observations and practice material are distinguished from photographed statements and arguments. Indistinct graph annotations and unrecorded oral explanations are not reconstructed as source facts. The final photographed proof concerns the equivalence of continuity and a finite function limit at a domain accumulation point; later continuity results are not included.
