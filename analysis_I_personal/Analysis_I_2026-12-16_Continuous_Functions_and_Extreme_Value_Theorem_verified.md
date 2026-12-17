# Analysis I — Lecture Notes (16 December 2026)

**University of Primorska — FAMNIT | Fall 2026**  
**Chapter IV. Continuity — Continuous Functions and the Extreme Value Theorem**

Reconstructed from ten supplied blackboard photographs taken between 17:58 and 19:32 on 16 December 2026. This lecture continues Section IV-6 from 15 December and reaches the Extreme Value Theorem under the heading IV-8. Mathematical statements, proofs, observations and editorial comments are written in English. These notes reconstruct the visible mathematical argument, not the lecturer's speech verbatim.

- **[BOARD]** — a definition, statement, example or identity visible in the photographs.
- **[BOARD PROOF]** — the photographed proof strategy and essential steps, expressed in standardized notation and English prose.
- **[STATED]** — a result stated without a complete separate proof in the supplied photographs.
- **[SUPPLEMENT]** — an additional proof, explanation or example supplied for study and not attributed to the lecturer.
- **[EDITORIAL NOTE]** — a correction, clarification or limitation of the photographic record.
- **[REVIEW]** — material already established in an earlier lecture.

## Lecture map — photographic order

| Time | Material |
|---|---|
| 17:58 | Continuity, isolated points, identity and constant functions, discontinuity example |
| 18:01 | Continuity on a closed interval and sequential characterization of continuity |
| 18:24 | Operations on continuous functions; polynomial continuity; composition theorem |
| 18:29 | Completion of composition proof, corollary and polynomial-composition example |
| 18:48 | Rational functions and continuity of absolute value |
| 19:01 | Continuity of the square root; preservation of strict inequalities |
| 19:15–19:17 | Restriction of continuous functions; boundedness on closed intervals and proof; counterexample |
| 19:30–19:32 | Extreme Value Theorem; proof of attainment of the maximum; open-interval counterexample |

---

# IV-6. Continuous Functions (continued)

## 1. Definition — Continuity at a point and on a domain [BOARD / REVIEW]

Let $D\subseteq\mathbb R$, let $f:D\to\mathbb R$ and let $a\in D$.

We say that $f$ is **continuous at $a$** if

$$\boxed{\forall\varepsilon>0\;\exists\delta>0\;\forall x\in D:\quad |x-a|<\delta\implies |f(x)-f(a)|<\varepsilon.}$$

A function $f$ is continuous on $D$ if it is continuous at every point of $D$.

> [!note] Observation — continuity is relative to the domain
> The quantified variable $x$ belongs to $D$. Unlike the definition of a function limit at a finite accumulation point, the definition of continuity does not exclude $x=a$, and it requires $a\in D$ because $f(a)$ occurs in the conclusion. No accumulation-point assumption is needed.

## 2. Proposition — Continuity, function limits and isolated points [BOARD]

Let $f:D\to\mathbb R$ and $a\in D$.

**(1)** If $a$ is an accumulation point of $D$, then

$$\boxed{f\text{ is continuous at }a\iff\lim_{x\to a}f(x)=f(a).}$$

**(2)** If $a$ is not an accumulation point of $D$, then $f$ is continuous at $a$.

### Proof of (1) [REVIEW]

This was proved on 15 December. The only difference between the two quantified conditions is the possible input $x=a$. At that input,

$$|f(a)-f(a)|=0<\varepsilon$$

for every $\varepsilon>0$. Thus the same $\delta$ works in either definition.

### Proof of (2) [BOARD PROOF]

Since $a\in D$ and $a$ is not an accumulation point of $D$, there exists $\delta_0>0$ such that

$$\boxed{D\cap(a-\delta_0,a+\delta_0)=\{a\}.}$$

Let $\varepsilon>0$ be arbitrary and choose $\delta:=\delta_0$.

For every $x\in D$ with $|x-a|<\delta$, we have

$$x\in D\cap(a-\delta_0,a+\delta_0)=\{a\}.$$

Consequently $x=a$, and therefore

$$|f(x)-f(a)|=|f(a)-f(a)|=0<\varepsilon.$$

By the definition of continuity, $f$ is continuous at $a$. $\square$

> [!note] Observation — isolated points
> At an isolated domain point, every function on that domain is continuous. The same positive radius $\delta_0$ works for every output tolerance. Under the course's convention, the ordinary function-limit expression at such a point is not defined, because the point is not an accumulation point. This does not prevent continuity.

## 3. Examples — Identity, constants and a discontinuous function [BOARD]

### Example 1 — The identity function

Let $f:\mathbb R\to\mathbb R$ be defined by $f(x)=x$.

Every real number is an accumulation point of $\mathbb R$. Given $a\in\mathbb R$, the identity limit established previously gives

$$\lim_{x\to a}f(x)=\lim_{x\to a}x=a=f(a).$$

By Proposition 2(1), $f$ is continuous at $a$. Since $a$ was arbitrary, $f$ is continuous on $\mathbb R$.

### Example 2 — Constant functions

Let $c\in\mathbb R$ and define $g:\mathbb R\to\mathbb R$ by $g(x)=c$.

For every $a\in\mathbb R$,

$$\lim_{x\to a}g(x)=c=g(a).$$

Hence $g$ is continuous on $\mathbb R$.

### Example 3 — Existence of a limit does not imply continuity

The board gives the function

$$f:\mathbb R\to\mathbb R,\qquad f(x)=\begin{cases}1,&x\ne0,\\0,&x=0.\end{cases}$$

We have

$$\lim_{x\to0}f(x)=1\ne0=f(0).$$

Thus $f$ is not continuous at $0$.

> [!note] Observation
> A finite function limit may exist even when continuity fails. Continuity at an accumulation point requires that the limit be equal to the actual function value. In this example, redefining $f(0)$ to be $1$ would remove the discontinuity [SUPPLEMENT].

## 4. Remark — Continuity on a closed interval [BOARD]

Let $a,b\in\mathbb R$ with $a<b$, and let $f:[a,b]\to\mathbb R$. Fix $c\in[a,b]$.

**Case 1: $c\in(a,b)$.** Continuity at $c$ is equivalent to

$$\boxed{\lim_{x\to c^-}f(x)=f(c-)=f(c)=f(c+)=\lim_{x\to c^+}f(x).}$$

**Case 2: $c=a$.** Continuity at the left endpoint is equivalent to

$$\boxed{\lim_{x\to a^+}f(x)=f(a+)=f(a).}$$

**Case 3: $c=b$.** Continuity at the right endpoint is equivalent to

$$\boxed{\lim_{x\to b^-}f(x)=f(b-)=f(b).}$$

### Justification [SUPPLEMENT]

An interior point has domain points approaching from both sides. The previous characterization of a two-sided limit by its one-sided limits therefore applies. At the left endpoint, all domain points other than $a$ lie to its right; at the right endpoint, all domain points other than $b$ lie to its left. Consequently the respective one-sided condition is the entire punctured-domain limit condition.

> [!important] Endpoint convention
> Continuity on $[a,b]$ does not require the function to be defined outside $[a,b]$. At the endpoints, continuity is always interpreted relative to the given domain.

---

## 5. Proposition — Sequential Characterization of Continuity [BOARD]

Let $f:D\to\mathbb R$ and let $a\in D$. Then

$$\boxed{f\text{ is continuous at }a\iff\text{for every sequence }(x_n)\text{ in }D\text{ with }x_n\to a,\ f(x_n)\to f(a).}$$

### Proof of the forward direction ($\Rightarrow$) [BOARD PROOF]

Suppose that $f$ is continuous at $a$. Let $(x_n)$ be an arbitrary sequence in $D$ such that $x_n\to a$.

Let $\varepsilon>0$. By continuity, there exists $\delta>0$ such that

$$x\in D,\quad |x-a|<\delta\implies |f(x)-f(a)|<\varepsilon.$$

Since $x_n\to a$, there exists $N\in\mathbb N$ such that

$$|x_n-a|<\delta\qquad(n\ge N).$$

As $x_n\in D$ for every $n$, we obtain

$$|f(x_n)-f(a)|<\varepsilon\qquad(n\ge N).$$

Therefore $\lim_{n\to\infty}f(x_n)=f(a)$. $\square$

### Proof of the converse ($\Leftarrow$) [BOARD PROOF]

Suppose that for every sequence $(x_n)$ in $D$ satisfying $x_n\to a$, we have $f(x_n)\to f(a)$.

Assume, for contradiction, that $f$ is not continuous at $a$. Negating the definition of continuity gives

$$\boxed{\exists\varepsilon_0>0\;\forall\delta>0\;\exists x\in D:\quad |x-a|<\delta\ \land\ |f(x)-f(a)|\ge\varepsilon_0.}$$

For each $n\in\mathbb N$, take $\delta=1/n$ and choose $x_n\in D$ such that

$$|x_n-a|<\frac1n,\qquad |f(x_n)-f(a)|\ge\varepsilon_0.$$

The first inequality implies that $x_n\to a$. The assumption therefore yields

$$f(x_n)\to f(a).$$

But the second inequality holds for every $n$, contradicting this convergence. Hence $f$ is continuous at $a$. $\square$

> [!note] Editorial note — negating continuity
> The lower board at 18:01 uses shorthand resembling $\lim_{x\to a}f(x)\ne f(a)$ in the converse. The quantified negation of continuity is the appropriate general formulation: the ordinary function limit might not exist at all, and continuity is defined even at isolated points. The proof above preserves the photographed counterexample-sequence construction.

> [!important] Difference from the sequential characterization of a function limit
> For an ordinary function limit at an accumulation point $a$, the test sequences lie in $D\setminus\{a\}$. For continuity at $a\in D$, they lie in $D$, and may equal $a$ at any number of indices. In particular, the constant sequence $x_n=a$ is admissible. This distinction will be important when proving continuity of a composition.

---

## 6. Theorem — Operations on Continuous Functions [BOARD]

Let $f,g:D\to\mathbb R$ be continuous at $a\in D$, and let $\lambda\in\mathbb R$. Then:

**(1) Sum.** $f+g$ is continuous at $a$.

**(2) Scalar multiplication.** $\lambda f$ is continuous at $a$.

**(3) Product.** $fg$ is continuous at $a$.

**(4) Quotient.** If $g(x)\ne0$ for every $x\in D$, then $f/g$ is continuous at $a$.

### Proof of (1) — Sum [BOARD PROOF]

Let $(x_n)$ be an arbitrary sequence in $D$ with $x_n\to a$.

By the sequential characterization of continuity,

$$\lim_{n\to\infty}f(x_n)=f(a),\qquad \lim_{n\to\infty}g(x_n)=g(a).$$

Using the sum rule for limits of sequences,

$$\begin{aligned}
\lim_{n\to\infty}(f+g)(x_n)
&=\lim_{n\to\infty}\bigl(f(x_n)+g(x_n)\bigr)\\
&=f(a)+g(a)\\
&=(f+g)(a).
\end{aligned}$$

Since $(x_n)$ was arbitrary, the sequential characterization shows that $f+g$ is continuous at $a$. $\square$

> [!note] Editorial note — arbitrary sequences and isolated points
> The board separates the case in which $a$ is an accumulation point of $D$ from the isolated-point case. It also appears to use existential shorthand when introducing $(x_n)$. To apply the sequential characterization in the final step, the sequence must be arbitrary. The argument above works at every $a\in D$, including isolated points; alternatively, the isolated case follows immediately from Proposition 2(2).

### Proofs of (2)–(4) [SUPPLEMENT]

The photographs state these rules but develop the sum proof explicitly. The remaining arguments follow the same strategy.

For an arbitrary sequence $(x_n)$ in $D$ with $x_n\to a$, continuity of $f$ and $g$ and the arithmetic of sequence limits imply

$$\begin{aligned}
\lim_{n\to\infty}(\lambda f)(x_n)&=\lambda f(a)=(\lambda f)(a),\\
\lim_{n\to\infty}(fg)(x_n)&=f(a)g(a)=(fg)(a).
\end{aligned}$$

If $g(x)\ne0$ for every $x\in D$, then $g(x_n)\ne0$ for every $n$ and $g(a)\ne0$. Therefore

$$\lim_{n\to\infty}\frac{f(x_n)}{g(x_n)}=\frac{f(a)}{g(a)}=\left(\frac fg\right)(a).$$

Applying the sequential characterization to each identity proves the remaining assertions. $\square$

> [!note] Supplement — the natural domain of a quotient
> The board assumes $g(x)\ne0$ on all of $D$ so that $f/g$ is a function on $D$. More generally, set $D_0=\{x\in D:g(x)\ne0\}$. If $a\in D_0$ and $f,g$ are continuous at $a$ relative to $D$, the quotient is continuous at $a$ relative to $D_0$. The restriction remark later in this lecture justifies this formulation.

## 7. Corollary — Polynomials are continuous [BOARD]

Every real polynomial function is continuous on $\mathbb R$.

### Proof [BOARD PROOF]

Let

$$p(x)=a_0+a_1x+\cdots+a_mx^m,\qquad a_0,\ldots,a_m\in\mathbb R.$$

Constant functions and the identity function are continuous on $\mathbb R$. By repeated application of the product rule, the functions $x\mapsto x^k$ are continuous for every positive integer $k$; the constant monomial $1$ is also continuous.

By the scalar multiplication rule, each monomial $x\mapsto a_kx^k$ is continuous (with the constant term interpreted as $a_0$). By repeated application of the sum rule, their finite sum $p$ is continuous on $\mathbb R$. $\square$

---

## 8. Theorem — Continuity of the Composite Function [BOARD]

Let $D,E\subseteq\mathbb R$, let $f:D\to\mathbb R$ and $g:E\to\mathbb R$, and assume that

$$f(D)\subseteq E.$$

Let $a\in D$. If $f$ is continuous at $a$ and $g$ is continuous at $f(a)$, then

$$\boxed{g\circ f:D\to\mathbb R\text{ is continuous at }a.}$$

### Proof [BOARD PROOF]

Let $(x_n)$ be an arbitrary sequence in $D$ such that $x_n\to a$.

Define

$$y_n:=f(x_n).$$

Because $f(D)\subseteq E$, the sequence $(y_n)$ lies in $E$. Since $f$ is continuous at $a$, the sequential characterization of continuity gives

$$y_n=f(x_n)\longrightarrow f(a).$$

Define

$$z_n:=g(y_n)=g(f(x_n))=(g\circ f)(x_n).$$

Since $g$ is continuous at $f(a)$, the sequential characterization applied to $(y_n)$ yields

$$\lim_{n\to\infty}z_n=g(f(a))=(g\circ f)(a).$$

Thus, for every sequence $(x_n)$ in $D$ converging to $a$,

$$\lim_{n\to\infty}(g\circ f)(x_n)=(g\circ f)(a).$$

By the sequential characterization, $g\circ f$ is continuous at $a$. $\square$

> [!important] Observation — why continuity is the appropriate hypothesis
> The intermediate sequence $y_n=f(x_n)$ may equal $f(a)$ even when $x_n\ne a$. The sequential characterization of continuity allows this. A theorem about punctured-domain limits alone would require additional care with such intermediate values.
>
> The condition $f(D)\subseteq E$ is a well-definedness condition: every output of $f$ must be a permitted input of $g$. In particular, $f(a)\in E$.

## 9. Corollary — Continuity of a composition on a domain [BOARD]

Under the hypotheses on domains in Theorem 8, if $f$ is continuous on $D$ and $g$ is continuous on $E$, then $g\circ f$ is continuous on $D$.

Indeed, for each $a\in D$, $f$ is continuous at $a$ and $g$ is continuous at $f(a)\in E$. Apply Theorem 8 pointwise.

### Example — Polynomial of a continuous function [BOARD]

Let $f:\mathbb R\to\mathbb R$ be continuous. The board considers

$$h(x)=1+3f(x)+4(f(x))^2+11(f(x))^3.$$

Define the polynomial

$$p(t)=1+3t+4t^2+11t^3.$$

The function $p$ is continuous on $\mathbb R$ by Corollary 7. As $h=p\circ f$, Corollary 9 implies that $h$ is continuous on $\mathbb R$.

---

## 10. Rational functions [BOARD]

A rational function is a quotient of two polynomial functions,

$$r(x)=\frac{p(x)}{q(x)},$$

where the denominator polynomial $q$ is not identically zero. Define

$$\operatorname{Zeros}(q):=\{x\in\mathbb R:q(x)=0\}.$$

The natural domain of this expression is

$$\boxed{D=\mathbb R\setminus\operatorname{Zeros}(q).}$$

Every rational function is continuous on its domain of definition. This follows from polynomial continuity and the quotient rule, applied on $D$.

### Example [BOARD]

Consider

$$r(x)=\frac{x^2+1}{3x^2-4}.$$

The denominator vanishes precisely when

$$3x^2-4=0\iff x^2=\frac43\iff x=\pm\frac2{\sqrt3}.$$

Hence $r$ is continuous on

$$\boxed{\mathbb R\setminus\left\{-\frac2{\sqrt3},\frac2{\sqrt3}\right\}.}$$

> [!note] Editorial note — the domain
> The natural domain of the displayed quotient is exactly the complement of the denominator's zero set, not a set containing additional denominator zeros. A function may also be defined by restricting the quotient to a smaller domain. A separate extension across a removable singularity would require a new function definition.

## 11. Absolute value is continuous [BOARD PROOF]

The absolute-value function $f:\mathbb R\to\mathbb R$, $f(x)=|x|$, is continuous on $\mathbb R$. Recall also that

$$|x|=\max\{x,-x\}.$$

### Proof

Let $a\in\mathbb R$ and $\varepsilon>0$. Choose $\delta:=\varepsilon$.

For every $x\in\mathbb R$ with $|x-a|<\delta$, the reverse triangle inequality gives

$$\bigl||x|-|a|\bigr|\le |x-a|<\delta=\varepsilon.$$

Therefore $x\mapsto|x|$ is continuous at $a$. Since $a$ was arbitrary, the function is continuous on $\mathbb R$. $\square$

> [!note] Observation
> The inequality is already in the form required by the definition of continuity. No limit theorem is necessary. The choice $\delta=\varepsilon$ works at every point.

## 12. The square-root function is continuous [BOARD PROOF]

The function

$$f:[0,+\infty)\to[0,+\infty),\qquad f(x)=\sqrt{x},$$

is continuous on its domain.

### Proof

Let $a\in[0,+\infty)$ and $\varepsilon>0$.

**Case 1: $a>0$.** For every $x\ge0$,

$$\begin{aligned}
|\sqrt{x}-\sqrt a|
&=\frac{|x-a|}{\sqrt x+\sqrt a}\\
&\le\frac{|x-a|}{\sqrt a},
\end{aligned}$$

because $\sqrt x+\sqrt a\ge\sqrt a>0$.

Choose

$$\boxed{\delta:=\varepsilon\sqrt a.}$$

If $x\ge0$ and $|x-a|<\delta$, then

$$|\sqrt x-\sqrt a|\le\frac{|x-a|}{\sqrt a}<\frac{\varepsilon\sqrt a}{\sqrt a}=\varepsilon.$$

Thus $f$ is continuous at $a>0$.

**Case 2: $a=0$.** Choose

$$\boxed{\delta:=\varepsilon^2.}$$

For every $x\ge0$ with $|x-0|<\delta$, we have $0\le x<\delta$. Therefore

$$|\sqrt x-\sqrt0|=\sqrt x<\sqrt\delta=\varepsilon.$$

Hence $f$ is continuous at $0$ as well. This completes the proof. $\square$

> [!note] Observation — why separate the cases?
> The first bound contains $1/\sqrt a$, which is defined only for $a>0$. The endpoint $a=0$ requires a different estimate. The two cases exhaust the domain. The proof at zero is relative to $[0,+\infty)$, so negative inputs do not need to be considered.

---

## 13. Proposition — Preservation of Strict Inequalities [BOARD]

Let $f,g:D\to\mathbb R$ be continuous at $a\in D$. Suppose that

$$f(a)<g(a).$$

Then there exists $\delta>0$ such that

$$\boxed{\forall x\in D:\quad |x-a|<\delta\implies f(x)<g(x).}$$

### Proof [BOARD PROOF — sign reduction clarified]

We first establish the local preservation of positivity. Let $h:D\to\mathbb R$ be continuous at $a$ and assume $h(a)>0$.

Choose

$$\varepsilon:=\frac{h(a)}2>0.$$

By continuity there exists $\delta>0$ such that

$$|h(x)-h(a)|<\frac{h(a)}2$$

for every $x\in D$ satisfying $|x-a|<\delta$. In particular,

$$h(x)-h(a)>-\frac{h(a)}2,$$

and hence

$$\boxed{h(x)>\frac{h(a)}2>0.}$$

Now set $h:=g-f$. The function $h$ is continuous at $a$ by the arithmetic rules, and

$$h(a)=g(a)-f(a)>0.$$

By the positivity argument, there exists $\delta>0$ such that $h(x)>0$ whenever $x\in D$ and $|x-a|<\delta$. Equivalently, $g(x)-f(x)>0$, or $f(x)<g(x)$. $\square$

> [!note] Editorial note — sign convention in the board proof
> The board introduces $f_0=f-g$ and $g_0=g-g=0$, then proves the positive case and mentions replacing a negative function by its negative. The displayed proof uses $h=g-f$ directly to avoid switching signs midway. The assumption implies $f_0(a)<0$, not $f_0(x)<0$ for all $x\in D$ before the proof. Only local preservation is asserted.

### Consequences [SUPPLEMENT]

If a continuous function $h$ satisfies $h(a)<0$, apply the positive case to $-h$. Thus a nonzero value of a continuous function has a constant sign on a sufficiently small relative neighborhood of $a$.

The strictness of the hypothesis matters. For example, take $f(x)=x$ and $g(x)=0$ on $\mathbb R$. Although $f(0)\le g(0)$, every neighborhood of $0$ contains positive $x$ with $f(x)>g(x)$. Equality at the point gives no positive margin to preserve.

## 14. Remark — Restriction of a continuous function [BOARD]

If $f:D\to\mathbb R$ is continuous on $D$ and $D_0\subseteq D$, then its restriction

$$\boxed{f|_{D_0}:D_0\to\mathbb R\text{ is continuous on }D_0.}$$

### Proof [SUPPLEMENT]

Fix $a\in D_0$. Given $\varepsilon>0$, continuity of $f$ at $a$ supplies a radius $\delta>0$ controlling all $x\in D$ with $|x-a|<\delta$. Since $D_0\subseteq D$, the same radius controls all such $x\in D_0$. Also $f|_{D_0}(a)=f(a)$. Hence the restriction is continuous at $a$, and therefore on $D_0$. $\square$

---

# Boundedness on Closed Intervals

> [!note] Section numbering
> The photographs show this theorem immediately before the heading IV-8. A separate IV-7 heading is not legible in the supplied photographs, so no additional numbered section title is assigned here.

## 15. Theorem — Boundedness on Closed Intervals [BOARD]

Let $a,b\in\mathbb R$ with $a<b$. If $f:[a,b]\to\mathbb R$ is continuous, then $f$ is bounded.

In other words, there exist real numbers $m,M$ such that

$$\boxed{m\le f(x)\le M\qquad\text{for every }x\in[a,b].}$$

### Proof — boundedness above [BOARD PROOF]

Suppose, for contradiction, that $f$ is not bounded above. Then for each $n\in\mathbb N$, there exists $x_n\in[a,b]$ such that

$$\boxed{f(x_n)>n.}$$

Since $a\le x_n\le b$ for every $n$, the sequence $(x_n)$ is bounded.

By the Bolzano–Weierstrass Theorem, there exists a convergent subsequence $(x_{n_k})$ of $(x_n)$. Put

$$c:=\lim_{k\to\infty}x_{n_k}.$$

For every $k$,

$$a\le x_{n_k}\le b.$$

Passing to the limit by order preservation yields

$$a\le c\le b.$$

Therefore $c\in[a,b]$, so continuity of $f$ at $c$ can be applied. By the sequential characterization of continuity,

$$\boxed{f(x_{n_k})\longrightarrow f(c)\in\mathbb R.}$$

On the other hand, by the construction of $(x_n)$ and the fact that $n_k\ge k$,

$$f(x_{n_k})>n_k\ge k\qquad(k\in\mathbb N).$$

Hence $f(x_{n_k})\to+\infty$, contradicting its convergence to the finite number $f(c)$.

Thus $f$ is bounded above. $\square$

### Boundedness below [SUPPLEMENT — analogous case]

The board states that the lower-bound proof is similar. Since $-f$ is continuous on $[a,b]$, the upper-bound conclusion gives a real number $B$ such that

$$-f(x)\le B\qquad(x\in[a,b]).$$

Consequently $f(x)\ge-B$ for every $x\in[a,b]$. Combining the upper and lower bounds proves boundedness. $\square$

> [!important] Observation — where the assumptions enter
> - **Boundedness of the interval:** ensures $(x_n)$ is bounded, so Bolzano–Weierstrass provides a convergent subsequence.
> - **Closedness of the interval:** ensures the subsequence limit $c$ belongs to the domain.
> - **Continuity:** ensures $f(x_{n_k})\to f(c)$.
> - **Unboundedness assumption:** produces $f(x_n)>n$, forcing the image subsequence to diverge.
>
> The contradiction is obtained by constructing a sequence in the domain whose image is unbounded, then extracting a subsequence whose image must converge to a finite real number.

## 16. Remark — The closed-interval assumption cannot be omitted [BOARD]

The board gives the example

$$f:(0,1]\to\mathbb R,\qquad f(x)=\frac1x.$$

The function is continuous on its domain, but is not bounded above. Indeed, $x_n=1/n\in(0,1]$ satisfies

$$f(x_n)=n\longrightarrow+\infty.$$

The domain is bounded but not closed. Its sequence $(x_n)$ converges to $0$, which lies outside the domain. Consequently the continuity argument in Theorem 15 cannot be applied at the limit point.

> [!note] Supplement — boundedness of the domain also matters
> Closedness alone is insufficient: the identity function $x\mapsto x$ is continuous on the closed set $\mathbb R$, but is unbounded. The theorem does not assert that each continuous function on a nonclosed or unbounded domain must be unbounded; rather, without the hypotheses the general guarantee fails.

---

# IV-8. Extreme and Intermediate Value Theorems

## 17. Theorem — Extreme Value Theorem [BOARD]

Let $a,b\in\mathbb R$ with $a<b$ and let $f:[a,b]\to\mathbb R$ be continuous. Then $f$ attains its maximum and minimum on $[a,b]$.

More precisely, there exist $x_{\min},x_{\max}\in[a,b]$ such that

$$\boxed{\forall x\in[a,b]:\quad f(x_{\min})\le f(x)\le f(x_{\max}).}$$

### Proof — attainment of the maximum [BOARD PROOF]

By Theorem 15, $f$ is bounded on $[a,b]$. The set

$$S:=\{f(x):x\in[a,b]\}$$

is nonempty and bounded above. By the Supremum Property, define

$$M:=\sup S\in\mathbb R.$$

For each $n\in\mathbb N$, the characterization of the supremum gives $x_n\in[a,b]$ such that

$$\boxed{M-\frac1n<f(x_n)\le M.}$$

By the Sandwich Theorem for sequences,

$$\lim_{n\to\infty}f(x_n)=M.$$

The sequence $(x_n)$ is bounded, since all its terms belong to $[a,b]$. By the Bolzano–Weierstrass Theorem, it has a convergent subsequence $(x_{n_k})$. Put

$$c:=\lim_{k\to\infty}x_{n_k}.$$

As in the boundedness theorem, $a\le c\le b$, so $c\in[a,b]$.

Since $f(x_n)\to M$, its subsequence satisfies

$$f(x_{n_k})\to M.$$

By continuity of $f$ at $c$, we also have

$$f(x_{n_k})\to f(c).$$

By uniqueness of the limit,

$$\boxed{f(c)=M.}$$

Thus the supremum is attained at a point of the domain. Set $x_{\max}:=c$. For every $x\in[a,b]$,

$$f(x)\le M=f(x_{\max}).$$

This proves that $f$ attains its maximum. $\square$

> [!note] Editorial note — proof details
> The 19:30 board constructs the approximating sequence and applies the Sandwich Theorem. The 19:32 photograph completes the proof by extracting a convergent subsequence, using continuity and identifying $c=x_{\max}$. The strict lower estimate follows from the supremum characterization (the weaker non-strict estimate also suffices). The explicit invocation of uniqueness of sequence limits connects the two photographed limit statements.

### Attainment of the minimum [SUPPLEMENT — analogous case]

The board states that the minimum proof is similar. Apply the maximum result to the continuous function $-f$ on $[a,b]$. There exists $x_{\min}\in[a,b]$ such that

$$-f(x)\le-f(x_{\min})\qquad(x\in[a,b]).$$

Multiplication by $-1$ reverses the inequality, giving

$$f(x_{\min})\le f(x)\qquad(x\in[a,b]).$$

Combining the two conclusions proves the theorem. $\square$

## 18. Example — Why a supremum need not be a maximum [BOARD / SUPPLEMENT]

The board shows an increasing identity-function graph as a counterexample for an open interval. The precise interval endpoint markings are not clear; the following is a standard normalized version of the same example.

Let $f:(0,1)\to\mathbb R$ be defined by $f(x)=x$. It is continuous and bounded, with

$$\inf f((0,1))=0,\qquad\sup f((0,1))=1.$$

However, $0,1\notin(0,1)$, and no point of the domain has value $0$ or $1$. Thus neither the infimum nor the supremum is attained.

> [!important] Distinction — boundedness versus attainment
> Boundedness guarantees that the image has a finite supremum and infimum, by completeness. It does not by itself guarantee that those numbers belong to the image. The Extreme Value Theorem establishes precisely that additional membership for a continuous function on a closed bounded interval.

> [!warning] Scope of this lecture
> The heading IV-8 names both the Extreme and Intermediate Value Theorems. The supplied photographs end with the completion of the maximum proof of the Extreme Value Theorem. No statement or proof of the Intermediate Value Theorem is visible, so it is not included as lecture content.

---

# Study supplement — logical structure and proof writing

## 19. Logical dependencies

| Result | Main prerequisite or proof mechanism |
|---|---|
| Automatic continuity at isolated points | Relative-domain definition of continuity |
| Sequential characterization of continuity | $\varepsilon$–$\delta$ and $\varepsilon$–$N$ definitions; negation and counterexample sequence |
| Operations on continuous functions | Sequential characterization; arithmetic of sequence limits |
| Polynomial continuity | Identity and constant functions; repeated products and sums |
| Composition | Sequential characterization applied twice; domain inclusion |
| Rational continuity | Polynomial continuity; quotient rule; restriction |
| Absolute-value continuity | Reverse triangle inequality |
| Square-root continuity | Rationalization for $a>0$; direct estimate for $a=0$ |
| Preservation of strict inequalities | Continuity of the difference; positive margin |
| Boundedness on $[a,b]$ | Bolzano–Weierstrass; order preservation; sequential continuity |
| Extreme Value Theorem | Boundedness theorem; Supremum Property; Sandwich Theorem; Bolzano–Weierstrass; continuity |

The main conceptual progression is

$$\boxed{\begin{gathered}
\text{Continuity at a point}\\
\Downarrow\\
\text{Sequential characterization}\\
\Downarrow\\
\text{Continuity on a closed bounded interval}\\
\Downarrow\quad\text{Bolzano--Weierstrass}\\
\text{Boundedness of the image}\\
\Downarrow\quad\text{Supremum approximation and a subsequence}\\
\text{Attainment of extrema}.
\end{gathered}}$$

The third line is an additional domain-wide hypothesis for the boundedness theorem, not a consequence of the sequential characterization alone. The sequential characterization supplies the local-to-sequential proof mechanism.

## 20. Proof-writing patterns

**Sequential method.** Let $(x_n)$ be an arbitrary sequence in the domain converging to the point under consideration. Show that its image sequence converges to the function value. Apply the sequential characterization.

**Negation and witness construction.** Fix the positive tolerance supplied by the negation of continuity. For each $n$, use radius $1/n$ to choose a witness. This produces a sequence approaching the point while its images fail to approach the required value.

**Positive-margin argument.** If $h(a)>0$, use $\varepsilon=h(a)/2$. The resulting inequality implies $h(x)>h(a)/2>0$ in a relative neighborhood. To compare two continuous functions, apply this to $h=g-f$.

**Extracting a convergent subsequence.** Construct a sequence $(x_n)$ in the bounded domain with a specified image property. Extract $(x_{n_k})$ by Bolzano–Weierstrass. Use closedness to place its limit back in the domain. Apply continuity to transfer convergence to the image.

**Approximating the supremum.** First establish that the image is nonempty and bounded above. Define $M$ as its supremum. For every $n$, choose a domain point whose image lies between $M-1/n$ and $M$. The image sequence converges to $M$, but its domain sequence need not converge. A convergent subsequence and continuity then produce a point attaining $M$.

> [!note] Comparison of the final two proofs
> The boundedness proof uses the unboundedness assumption to force $f(x_n)>n$. The extreme-value proof instead uses the known finite supremum to force $M-1/n<f(x_n)\le M$. In both proofs, the domain sequence is bounded and a subsequence converges inside the domain. In the first proof, continuity creates a contradiction; in the second, continuity identifies the desired extremal value.

## 21. Independent proof practice

The following statements reproduce the main photographed results or explicitly marked supplementary extensions. They are listed without proof hints.

1. State the definition of continuity at a point relative to a domain. Prove continuity at an isolated domain point.
2. Explain the relation between continuity and ordinary function limits at accumulation points.
3. State the conditions for continuity at interior points and endpoints of a closed interval.
4. State and prove the sequential characterization of continuity in both directions.
5. Prove the sum, scalar multiplication, product and quotient rules for continuous functions. Specify all denominator conditions.
6. Prove that every polynomial is continuous.
7. State and prove the theorem on continuity of a composition, including the domain condition.
8. Prove continuity of the absolute-value function directly from the definition.
9. Prove continuity of the square-root function on $[0,+\infty)$ directly from the definition, treating $a>0$ and $a=0$.
10. Prove preservation of strict inequalities for continuous functions. Give a counterexample if the strict hypothesis is replaced by a non-strict one [SUPPLEMENT].
11. Prove that a restriction of a continuous function is continuous [SUPPLEMENT].
12. Prove that a continuous function on a closed bounded interval is bounded. Identify the role of each hypothesis.
13. State and prove the Extreme Value Theorem. Explain why the existence of a supremum alone does not establish attainment.
14. Give a continuous unbounded function on a bounded nonclosed interval, and a continuous bounded function on an open interval that attains neither extremum.

---

# Source register — 16 December 2026 blackboard photographs

| Photograph | Time | Sections | Visible material and editorial decisions |
|---|---|---|---|
| `1000077657.jpg` | 17:58 | 1–3 | Definition of continuity; proposition for accumulation and isolated points; proof of isolated-point case; identity, constant and discontinuous function examples. |
| `1000077658.jpg` | 18:01 | 4–5 | One-sided endpoint conditions; sequential characterization and both proof directions. Negation of continuity written explicitly in the reconstruction. |
| `1000077659.jpg` | 18:24 | 6–8 | Arithmetic rules and sum proof; isolated-point remark; polynomial corollary; statement and beginning of composition proof. Universal sequence choice clarified. |
| `1000077660.jpg` | 18:29 | 8–9 | Completion of composition proof, domain-wide corollary and polynomial-composition example. |
| `1000077661.jpg` | 18:48 | 9–11 | Repeated composition material; rational functions, denominator zeros and example; absolute-value continuity proof. |
| `1000077662.jpg` | 19:01 | 12–13 | Square-root continuity, both cases; preservation of strict inequalities and positivity argument. Difference sign normalized explicitly. |
| `1000077663.jpg` | 19:15 | 14–15 | Restriction remark; boundedness theorem; contradiction sequence and Bolzano–Weierstrass proof. |
| `1000077664.jpg` | 19:17 | 14–16 | Repeated/clearer boundedness proof; lower-bound case described as similar; reciprocal counterexample on a nonclosed interval. |
| `1000077666.jpg` | 19:30 | 17–18 | IV-8 heading; statement of Extreme Value Theorem, supremum approximation and Sandwich Theorem; open-interval counterexample sketch. |
| `1000077667.jpg` | 19:32 | 17 | Completion of maximum proof via convergent subsequence and continuity; earlier boundedness counterexample remains visible. |

No external sources were used. All ten supplied photographs are represented; overlapping board states are merged. The graph counterexample is normalized to an explicit open interval rather than claiming uncertain endpoint markings. The arithmetic rules other than the sum, the analogous lower-bound and minimum proofs, and the proof of the restriction remark are separated as supplementary arguments. The source record does not establish the precise IV-7 heading or any statement of the Intermediate Value Theorem. No missing photographs or unrecorded oral explanations have been reconstructed as source facts.
