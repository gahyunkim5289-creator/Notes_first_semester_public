# Analysis I — Lecture Notes (9 December 2026)

**University of Primorska — FAMNIT | Fall 2026**  
**Chapter IV. Continuity — Operations on Limits, One-sided Limits and Infinite Limits**

Reconstructed from the ten supplied blackboard photographs taken between 17:46 and 19:30 on 9 December 2026. This lecture continues the theory of function limits developed on 8 December. All definitions, statements, proofs, observations and editorial comments are in English. The notes preserve the mathematical content and order of the photographed lecture; they are not a verbatim transcript.

- **[BOARD]** — a definition, statement, example or identity visible in the photographs.
- **[BOARD PROOF]** — a reconstruction of the photographed proof, with notation and English prose standardized.
- **[STATED]** — a statement without a complete photographed proof.
- **[SUPPLEMENT]** — an additional verification, explanation or proof supplied for study and not attributed to the lecturer.
- **[EDITORIAL NOTE]** — a correction, clarification or transcription limitation.

## Lecture map — photographic order

| Time | Material |
|---|---|
| 17:46 | Operations on Limits: completion of the theorem and its proof; subtraction, identity and constant functions, powers |
| 18:05–18:14 | Polynomial functions, degree, polynomial limits, rational expression example; Order Preservation and its proof |
| 18:30 | Sandwich Theorem and proof; IV-3 One-sided Limits: restrictions and definitions |
| 18:52 | Example $x/|x|$; characterization of function limits by their one-sided limits and proof |
| 19:13 | Piecewise linear example; notation; one-sided limits of increasing functions at an interior point; left-hand proof |
| 19:20 | Right-hand proof; decreasing functions; endpoint limits of increasing functions |
| 19:30 | Endpoint limits of decreasing functions; rules for one-sided limits; IV-4 Infinite Limits: definitions |

> [!note] Source and conventions
> The photographs at 18:05 and 18:14, the two at 18:52, and the two at 19:30 show the same respective board states. They are integrated into seven distinct photographed stages. Here $\mathbb N=\{1,2,\ldots\}$. Increasing and decreasing mean nondecreasing and nonincreasing, respectively, unless the word *strictly* is present. Unless explicitly stated otherwise, function limits and one-sided limits in these notes are finite real limits. The final section introduces infinite limits at a finite accumulation point; limits as $x\to\pm\infty$ are not yet included in the photographed lecture.

---

# IV-2. Limits of Functions (continued)

## 1. Theorem — Operations on Limits [BOARD]

Let $D\subseteq\mathbb R$, let $f,g:D\to\mathbb R$, and let $a$ be an accumulation point of $D$. Suppose that

$$\lim_{x\to a}f(x)=A,\qquad \lim_{x\to a}g(x)=B,$$

where $A,B\in\mathbb R$.

Then the following rules hold.

**(1) Sum.**

$$\boxed{\lim_{x\to a}(f+g)(x)=A+B.}$$

**(2) Scalar multiplication.** For every $\lambda\in\mathbb R$,

$$\boxed{\lim_{x\to a}(\lambda f)(x)=\lambda A.}$$

**(3) Product.**

$$\boxed{\lim_{x\to a}(fg)(x)=AB.}$$

**(4) Division.** If $B\ne0$ and $g(x)\ne0$ for every $x\in D$, then

$$\boxed{\lim_{x\to a}\left(\frac fg\right)(x)=\frac AB.}$$

The operations are pointwise operations on functions, as defined in the preceding lecture: $(f+g)(x)=f(x)+g(x)$, $(\lambda f)(x)=\lambda f(x)$, $(fg)(x)=f(x)g(x)$, and $(f/g)(x)=f(x)/g(x)$ under the nonzero-denominator condition.

### Proof [BOARD PROOF]

Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ such that

$$\lim_{n\to\infty}x_n=a.$$

By the Sequential Characterization of Function Limits,

$$\lim_{n\to\infty}f(x_n)=A,\qquad \lim_{n\to\infty}g(x_n)=B.$$

By the arithmetic rules for limits of sequences, we obtain

$$\begin{aligned}
\lim_{n\to\infty}(f+g)(x_n)
&=\lim_{n\to\infty}\bigl(f(x_n)+g(x_n)\bigr)=A+B,\\
\lim_{n\to\infty}(\lambda f)(x_n)
&=\lim_{n\to\infty}\lambda f(x_n)=\lambda A,\\
\lim_{n\to\infty}(fg)(x_n)
&=\lim_{n\to\infty}f(x_n)g(x_n)=AB.
\end{aligned}$$

Under the additional hypotheses of part (4),

$$\lim_{n\to\infty}\left(\frac fg\right)(x_n)
=\lim_{n\to\infty}\frac{f(x_n)}{g(x_n)}=\frac AB.$$

Since $(x_n)$ was an arbitrary sequence in $D\setminus\{a\}$ converging to $a$, applying the Sequential Characterization of Function Limits again gives all four asserted function limits. $\square$

> [!note] Observation — transferring a theorem from sequences to functions
> The first application of the sequential characterization converts hypotheses about function limits into hypotheses about sequence limits. The rules for sequences then give limits of the corresponding output sequences. The second application converts these conclusions back into function limits. No separate epsilon–delta proof of each arithmetic operation is needed.
>
> The word *arbitrary* is essential in the first sentence: the converse direction of the sequential characterization requires the result for every admissible sequence, not merely for one convenient sequence.

> [!note] Editorial clarification — quotient domains [SUPPLEMENT]
> The board assumes $g(x)\ne0$ for every $x\in D$ so that $f/g$ is a function on all of $D$. The hypothesis $B\ne0$ also implies that $g$ is nonzero sufficiently close to $a$, away from $a$: take the output tolerance $|B|/2$. Then $|g(x)-B|<|B|/2$ implies $|g(x)|>|B|/2>0$. Thus the quotient rule can be used on the appropriate restricted domain even if $g$ vanishes elsewhere. This is a supplementary local formulation, not a replacement of the photographed hypotheses.

### Remark — Subtraction [BOARD]

$$\boxed{\lim_{x\to a}(f-g)(x)=A-B.}$$

Indeed, $f-g=f+(-1)g$, so the result follows from the sum and scalar-multiplication rules. This explanation is immediate from the preceding theorem.

## 2. Examples — Identity, constants and powers [BOARD]

### Identity function

$$\boxed{\lim_{x\to a}x=a.}$$

This is the identity-function example recalled on the board.

**Verification [SUPPLEMENT].** Given $\varepsilon>0$, take $\delta=\varepsilon$. If $x\in\mathbb R\setminus\{a\}$ and $|x-a|<\delta$, then $|x-a|<\varepsilon$, as required. $\square$

### Constant function [BOARD PROOF]

For $C\in\mathbb R$, let $f:\mathbb R\to\mathbb R$ be the constant function $f(x)=C$. Then

$$\boxed{\lim_{x\to a}C=C.}$$

**Proof.** Let $\varepsilon>0$ be arbitrary. Choose $\delta=1/3>0$, as on the board. For every $x\in\mathbb R\setminus\{a\}$ such that $|x-a|<\delta$, we have

$$|f(x)-C|=|C-C|=0<\varepsilon.$$

Hence $\lim_{x\to a}C=C$. $\square$

> [!note] Observation
> Any positive $\delta$ works for a constant function. The particular choice $1/3$ illustrates that $\delta$ need not always depend on $\varepsilon$; it only needs to satisfy the required implication.

### Powers and scalar multiples [BOARD]

By the product rule,

$$\lim_{x\to a}x^2=a^2.$$

By the scalar-multiplication rule,

$$\lim_{x\to a}Cx^2=C\lim_{x\to a}x^2=Ca^2.$$

More generally, for $n\in\mathbb N$,

$$\boxed{\lim_{x\to a}Cx^n=Ca^n.}$$

> [!note] Verification [SUPPLEMENT]
> The power rule for arbitrary positive integer $n$ follows by induction: the identity function gives the base case, and the product rule takes $x^n$ to $x^{n+1}=x^n x$. The constant term is handled by the constant-function limit.

## 3. Definition — Polynomial functions [BOARD]

A polynomial is a function $p:\mathbb R\to\mathbb R$ of the form

$$\boxed{p(x)=a_mx^m+a_{m-1}x^{m-1}+\cdots+a_1x+a_0,}$$

where $m\in\mathbb N\cup\{0\}$ and $a_0,a_1,\ldots,a_m\in\mathbb R$.

If $a_m\ne0$, then $m$ is called the **degree** of $p$.

The zero polynomial, $x\mapsto0$, has no degree under the convention used in this lecture.

**Example [BOARD].** The quadratic polynomial written on the board is $3x^2-2x+7$ (the final constant appears to be $7$); its degree is $2$.

> [!note] Editorial clarification
> The constant in the photographed example is slightly indistinct, but it does not affect the degree. The leading coefficient is clearly $3$. A nonzero constant polynomial has degree zero. The statement about the zero polynomial follows the lecturer's convention, rather than the alternative convention $\deg 0=-\infty$ used in some contexts.

### Corollary — Limits of polynomials [BOARD]

Let $p:\mathbb R\to\mathbb R$ be a polynomial and let $a\in\mathbb R$. Then

$$\boxed{\lim_{x\to a}p(x)=a_0+a_1a+\cdots+a_ma^m=p(a).}$$

**Justification [SUPPLEMENT].** Apply the limits of constants and powers, scalar multiplication and the sum rule repeatedly to the finitely many terms of $p$. $\square$

## 4. Example — A rational expression [BOARD]

Determine

$$\lim_{x\to1}\frac{x^2+x-2}{x^2-3x+2}.$$

Factor the numerator and denominator:

$$\begin{aligned}
x^2+x-2&=(x-1)(x+2),\\
x^2-3x+2&=(x-1)(x-2).
\end{aligned}$$

For every $x\in\mathbb R\setminus\{1,2\}$,

$$\frac{x^2+x-2}{x^2-3x+2}=\frac{x+2}{x-2}.$$

By the quotient rule applied on the appropriate domain,

$$\begin{aligned}
\lim_{x\to1}\frac{x^2+x-2}{x^2-3x+2}
&=\lim_{x\to1}\frac{x+2}{x-2}\\
&=\frac{1+2}{1-2}\\
&=\boxed{-3}.
\end{aligned}$$

> [!note] Observation — the domain after cancellation
> The original expression has maximal domain $\mathbb R\setminus\{1,2\}$. The simplified expression has maximal domain $\mathbb R\setminus\{2\}$, which is the restricted domain indicated on the board for applying the quotient rule. The two expressions agree wherever the original is defined. In particular, they agree on all sufficiently close points to $1$, excluding $1$ itself. This is sufficient for equality of the limits. It does not assert equality of functions with different declared domains or assign a value to the original expression at $1$.

## 5. Proposition — Order Preservation [BOARD]

Let $f,g:D\to\mathbb R$, where $D\subseteq\mathbb R$, and let $a$ be an accumulation point of $D$. Assume that

$$\lim_{x\to a}f(x)=A,\qquad \lim_{x\to a}g(x)=B,$$

where $A,B\in\mathbb R$.

Suppose that there exists $r>0$ such that

$$f(x)\le g(x)\qquad\text{for every }x\in D\setminus\{a\}\text{ with }|x-a|<r.$$

Then

$$\boxed{A\le B.}$$

### Proof [BOARD PROOF]

Define

$$\boxed{D_r:=\{x\in D\setminus\{a\}:|x-a|<r\}.}$$

First, we show that $a$ is an accumulation point of $D_r$.

Let $\delta>0$. Since $a$ is an accumulation point of $D$ and $\min\{\delta,r\}>0$, there exists $x\in D\setminus\{a\}$ such that

$$|x-a|<\min\{\delta,r\}.$$

In particular, $x\in D_r$ and $|x-a|<\delta$. Thus $a$ is an accumulation point of $D_r$.

By the Sequential Characterization of Accumulation Points, choose a sequence $(x_n)$ in $D_r$ such that $x_n\to a$.

Since $D_r\subseteq D\setminus\{a\}$, the Sequential Characterization of Function Limits gives

$$\lim_{n\to\infty}f(x_n)=A,\qquad \lim_{n\to\infty}g(x_n)=B.$$

By the definition of $D_r$ and the hypothesis,

$$f(x_n)\le g(x_n)\qquad\text{for every }n\in\mathbb N.$$

Applying the order-preservation theorem for limits of sequences, we obtain

$$\boxed{A\le B.}$$

This completes the proof. $\square$

> [!note] Observation — why construct $D_r$?
> The inequality is only a local hypothesis. It may fail at points outside the neighborhood of $a$. Restricting the domain to $D_r$ guarantees that every chosen sequence term satisfies the inequality. The accumulation-point verification ensures that a sequence converging to $a$ can actually be chosen inside that smaller set.
>
> Unlike a proof of existence of a function limit by sequential characterization, this proof needs only one admissible sequence: both function limits already exist by hypothesis, and the conclusion compares their fixed real values.

> [!note] Alternative argument [SUPPLEMENT]
> One could instead choose a sequence in $D\setminus\{a\}$ converging to $a$. Then its terms belong to $D_r$ eventually, which is also enough for the order-preservation theorem for sequences. The photographed proof explicitly constructs $D_r$ first.

> [!warning] Strict inequalities need not remain strict [SUPPLEMENT]
> For example, $0<x^2$ for every $x\ne0$, but $\lim_{x\to0}0=\lim_{x\to0}x^2=0$. Order preservation gives a non-strict inequality between the limits.

## 6. Theorem — Sandwich Theorem [BOARD]

Let $D\subseteq\mathbb R$, let $f,g,h:D\to\mathbb R$, and let $a$ be an accumulation point of $D$.

Suppose that there exists $r>0$ such that

$$f(x)\le g(x)\le h(x)\qquad\text{for every }x\in D_r,$$

where $D_r=\{x\in D\setminus\{a\}:|x-a|<r\}$.

If

$$\lim_{x\to a}f(x)=L=\lim_{x\to a}h(x),$$

where $L\in\mathbb R$, then

$$\boxed{\lim_{x\to a}g(x)=L.}$$

### Proof [BOARD PROOF]

Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ such that $x_n\to a$.

Since $r>0$, by the definition of convergence there exists $N\in\mathbb N$ such that

$$|x_n-a|<r\qquad\text{for every }n\ge N.$$

Thus $x_n\in D_r$ for every $n\ge N$, and consequently

$$f(x_n)\le g(x_n)\le h(x_n)\qquad(n\ge N).$$

By the Sequential Characterization of Function Limits,

$$\lim_{n\to\infty}f(x_n)=L=\lim_{n\to\infty}h(x_n).$$

By the Sandwich Theorem for sequences,

$$\lim_{n\to\infty}g(x_n)=L.$$

Since the sequence $(x_n)$ was arbitrary, the Sequential Characterization of Function Limits gives

$$\boxed{\lim_{x\to a}g(x)=L.}$$

This completes the proof. $\square$

> [!note] Observation — order preservation versus sandwiching
> Order preservation assumes that both limits already exist and compares them. The Sandwich Theorem establishes the existence of the middle limit as well as its value, using the common limit of the two outer functions. The fact that the inequalities hold only eventually along the sequence is sufficient; finitely many earlier terms do not affect a sequence limit.

---

# IV-3. One-sided Limits

## 7. Definition — Right-hand and left-hand limits [BOARD]

Let $D\subseteq\mathbb R$, let $f:D\to\mathbb R$, and let $a\in\mathbb R$. Define the restricted domains

$$\boxed{D_+:=D\cap(a,+\infty),\qquad D_-:=D\cap(-\infty,a).}$$

The restriction $f|_{D_+}$ is the function on $D_+$ with the same values as $f$ there. The analogous convention applies to $f|_{D_-}$.

### Right-hand limit

Assume that $a$ is an accumulation point of $D_+$. We say that $f$ has right-hand limit $L\in\mathbb R$ at $a$, and write

$$\boxed{\lim_{x\to a^+}f(x)=L,}$$

if

$$\lim_{x\to a}(f|_{D_+})(x)=L.$$

Equivalently,

$$\boxed{\forall\varepsilon>0\ \exists\delta>0\ \forall x\in D:\quad a<x<a+\delta\implies |f(x)-L|<\varepsilon.}$$

### Left-hand limit

Assume that $a$ is an accumulation point of $D_-$. We say that $f$ has left-hand limit $L\in\mathbb R$ at $a$, and write

$$\boxed{\lim_{x\to a^-}f(x)=L,}$$

if

$$\lim_{x\to a}(f|_{D_-})(x)=L.$$

Equivalently,

$$\boxed{\forall\varepsilon>0\ \exists\delta>0\ \forall x\in D:\quad a-\delta<x<a\implies |f(x)-L|<\varepsilon.}$$

> [!note] Observation — one-sided limits are ordinary limits of restrictions
> The right-hand limit considers only points in $D$ that lie strictly to the right of $a$; the left-hand limit considers only points strictly to the left. The inequalities already exclude $a$, so it is redundant, but harmless, to write $x\in D\setminus\{a\}$ in these quantified statements, as on the board. The notation $a^+$ or $a^-$ specifies the direction of approach, not a different real number.
>
> A one-sided limit in this lecture is defined only when the corresponding restricted domain has $a$ as an accumulation point. Merely belonging to $D$, or being an accumulation point of $D$ from the other side, does not establish that condition.

## 8. Example — The sign function [BOARD]

Let

$$f:\mathbb R\setminus\{0\}\to\mathbb R,\qquad f(x)=\frac{x}{|x|}.$$

Then

$$f(x)=\begin{cases}
1,&x>0,\\
-1,&x<0.
\end{cases}$$

At $a=0$, the restricted domains are

$$D_+=(0,+\infty),\qquad D_-=(-\infty,0).$$

Both have $0$ as an accumulation point. The restrictions are constant functions. Therefore,

$$\begin{aligned}
\lim_{x\to0^+}f(x)
&=\lim_{x\to0}(f|_{(0,+\infty)})(x)
=\lim_{x\to0^+}1=1,\\
\lim_{x\to0^-}f(x)
&=\lim_{x\to0}(f|_{(-\infty,0)})(x)
=\lim_{x\to0^-}(-1)=-1.
\end{aligned}$$

> [!note] Graph observation
> The graph consists of two horizontal rays, at heights $-1$ and $1$, with the point at $x=0$ omitted. The board sketch at 18:30 anticipates this example, which is calculated explicitly at 18:52. The existence of both one-sided limits does not mean that the unrestricted function has a limit at $0$. The next proposition makes this precise.

## 9. Proposition — Characterization by one-sided limits [BOARD]

Let $f:D\to\mathbb R$ and let $a$ be an accumulation point of both

$$D_+=D\cap(a,+\infty),\qquad D_-=D\cap(-\infty,a).$$

Then $a$ is an accumulation point of $D$, and, for $L\in\mathbb R$,

$$\boxed{\lim_{x\to a}f(x)=L\iff\left(\lim_{x\to a^+}f(x)=L\ \text{and}\ \lim_{x\to a^-}f(x)=L\right).}$$

### Proof [BOARD PROOF]

Since $D_+\subseteq D$ and $a$ is an accumulation point of $D_+$, it follows that $a$ is an accumulation point of $D$.

**Forward implication.** Suppose that $\lim_{x\to a}f(x)=L$.

Then, by the definition of the function limit, both one-sided limits exist and equal $L$. Indeed, an admissible neighborhood for the unrestricted limit also works for the points of either restricted domain.

**Reverse implication.** Suppose that both one-sided limits exist and equal $L$. Let $\varepsilon>0$ be arbitrary.

By the definition of the right-hand limit, there exists $\delta_+>0$ such that, for every $x\in D$,

$$a<x<a+\delta_+\implies |f(x)-L|<\varepsilon.$$

Similarly, there exists $\delta_->0$ such that, for every $x\in D$,

$$a-\delta_-<x<a\implies |f(x)-L|<\varepsilon.$$

Set

$$\boxed{\delta:=\min\{\delta_+,\delta_-\}>0.}$$

Let $x\in D\setminus\{a\}$ satisfy $|x-a|<\delta$.

If $x>a$, then $a<x<a+\delta\le a+\delta_+$, so $|f(x)-L|<\varepsilon$.

If $x<a$, then $a-\delta_-\le a-\delta<x<a$, so again $|f(x)-L|<\varepsilon$.

In either case, $|f(x)-L|<\varepsilon$. Therefore, by the definition of a function limit,

$$\boxed{\lim_{x\to a}f(x)=L.}$$

This completes the proof. $\square$

> [!note] Observation — why take the minimum?
> Both $\delta_+$ and $\delta_-$ have already been chosen for the same arbitrary $\varepsilon$. A smaller radius preserves both implications, so the minimum works on both sides. The choice is made before the arbitrary point $x$. This is analogous to choosing $N=\max\{N_1,N_2\}$ in sequence proofs: increasing a tail index makes a tail smaller, whereas decreasing a radius makes a neighborhood smaller.

> [!warning] The two-sided accumulation hypothesis matters [SUPPLEMENT]
> If the domain approaches $a$ from only one side, the unrestricted limit relative to that domain may still exist. For example, on $D=(0,1)$, the unrestricted limit of $f(x)=x$ at $a=0$ is zero, but $0$ is not an accumulation point of $D_-$. The proposition above specifically assumes the existence of points approaching from both sides.

### Application to Section 8 [SUPPLEMENT]

For $f(x)=x/|x|$, the right-hand limit is $1$ and the left-hand limit is $-1$. By the proposition, $\lim_{x\to0}f(x)$ does not exist as a real limit.

## 10. Example — A piecewise linear function [BOARD]

Let $f:\mathbb R\to\mathbb R$ be given by

$$\boxed{f(x)=\begin{cases}
x+1,&x<0,\\
2-x,&x\ge0.
\end{cases}}$$

The two one-sided limits at zero are

$$\begin{aligned}
\lim_{x\to0^+}f(x)&=\lim_{x\to0^+}(2-x)=2,\\
\lim_{x\to0^-}f(x)&=\lim_{x\to0^-}(x+1)=1.
\end{aligned}$$

Since the two limits differ, by the preceding proposition,

$$\boxed{\lim_{x\to0}f(x)\text{ does not exist}.}$$

> [!warning] Editorial correction — point of approach
> The final conclusion on the 19:13 board appears to use $x\to1$. The computations immediately preceding it both concern $x\to0$, and the correct nonexistence conclusion is at zero. In fact, the function agrees with $2-x$ in a neighborhood of $1$, so $\lim_{x\to1}f(x)=1$.

> [!note] Observation
> Unlike the sign-function example, this function is defined at the point of approach: $f(0)=2$. Nevertheless its unrestricted limit does not exist there. The value at the point cannot repair the discrepancy between the two one-sided limits.

### Notation [BOARD]

Provided the respective limits exist, write

$$\boxed{f(a-):=\lim_{x\to a^-}f(x),\qquad f(a+):=\lim_{x\to a^+}f(x).}$$

These symbols denote limits, not values of $f$ at additional points of its domain. In the next sections they are also written as $f(c-)$ and $f(c+)$, or equivalently $f(c^-)$ and $f(c^+)$.

## 11. Theorem — One-sided limits of increasing functions [BOARD]

Let $a,b\in\mathbb R$ with $a<b$. Let $f:(a,b)\to\mathbb R$ be an increasing function, and let $c\in(a,b)$.

Then both one-sided limits at $c$ exist as finite real numbers. Moreover,

$$\boxed{f(c-)=\sup\{f(x):a<x<c\}\le f(c)\le\inf\{f(x):c<x<b\}=f(c+).}$$

### Observation — where the candidate limits come from

For $a<x<c<y<b$, monotonicity gives $f(x)\le f(c)\le f(y)$. Thus the values on the left have an upper bound and the values on the right have a lower bound. The completeness of $\mathbb R$ provides a supremum and an infimum. The remaining task is to prove that these bounds are precisely the one-sided limits, rather than merely bounds on the image.

### Proof, Part I — Left-hand limit [BOARD PROOF]

Consider the set

$$S_-:=\{f(x):a<x<c\}.$$

It is nonempty because $(a+c)/2\in(a,c)$. Moreover, since $f$ is increasing,

$$f(x)\le f(c)\qquad(a<x<c).$$

Therefore $S_-$ is bounded above by $f(c)$. By completeness, its supremum exists in $\mathbb R$. Put

$$L:=\sup S_-.$$

In particular, $L\le f(c)$.

Let $\varepsilon>0$ be arbitrary. By the characterization of the supremum, there exists $u\in(a,c)$ such that

$$L-\varepsilon<f(u)\le L.$$

Set

$$\boxed{\delta:=c-u>0.}$$

Let $x\in(a,b)$ satisfy $c-\delta<x<c$. Then $u<x<c$. Since $f$ is increasing and $L$ is an upper bound for $S_-$,

$$L-\varepsilon<f(u)\le f(x)\le L.$$

Hence $0\le L-f(x)<\varepsilon$, and therefore

$$|f(x)-L|<\varepsilon.$$

By the definition of the left-hand limit,

$$\boxed{f(c-)=L=\sup\{f(x):a<x<c\}.}$$

### Proof, Part II — Right-hand limit [BOARD PROOF]

Consider the set

$$S_+:=\{f(x):c<x<b\}.$$

It is nonempty because $(c+b)/2\in(c,b)$. Since $f$ is increasing, $f(c)\le f(x)$ for every $x\in(c,b)$. Thus $S_+$ is bounded below by $f(c)$.

By completeness, put

$$R:=\inf S_+\in\mathbb R.$$

Then $f(c)\le R$.

Let $\varepsilon>0$ be arbitrary. By the characterization of the infimum, there exists $v\in(c,b)$ such that

$$R\le f(v)<R+\varepsilon.$$

Set

$$\boxed{\delta:=v-c>0.}$$

Let $x\in(a,b)$ satisfy $c<x<c+\delta$. Then $c<x<v$. Since $f$ is increasing and $R$ is a lower bound for $S_+$,

$$R\le f(x)\le f(v)<R+\varepsilon.$$

Hence $0\le f(x)-R<\varepsilon$, so $|f(x)-R|<\varepsilon$.

By the definition of the right-hand limit,

$$\boxed{f(c+)=R=\inf\{f(x):c<x<b\}.}$$

Combining the two parts with $L\le f(c)\le R$, we obtain

$$\boxed{f(c-)\le f(c)\le f(c+).}$$

This completes the proof. $\square$

> [!note] Observation — discovering the choice of $\delta$
> The supremum property gives a point $u$ whose output lies within $\varepsilon$ of $L$. This controls only one value, $f(u)$. Monotonicity then controls all the values between $u$ and $c$. The radius $\delta=c-u$ is exactly the distance that converts the condition $c-\delta<x<c$ into $u<x<c$. Thus the choice of $\delta$ is dictated by the input location of the point supplied by the supremum property.
>
> On the right, the infimum gives a point $v$ with output within $\varepsilon$ of $R$, and $\delta=v-c$ works for the same reason. Neither proof requires that $L$ or $R$ be attained, or that $f$ be strictly increasing.

> [!note] Quantifier structure
> On the left, the choices occur in the order $\varepsilon\mapsto u\mapsto\delta$, followed by an arbitrary $x$ satisfying the neighborhood condition. On the right, $v$ plays the role of $u$. In both cases the one point near the extremal value is transformed into control over every sufficiently close input by monotonicity.

> [!note] Relation to the Monotone Convergence Theorem [SUPPLEMENT]
> For a nondecreasing sequence bounded above, the limit equals the supremum of its terms. The present theorem has the same completeness mechanism. A monotone function need not be globally bounded on $(a,b)$: at an interior point, $f(c)$ itself supplies the upper bound on the left and the lower bound on the right. Consequently finite one-sided limits exist even if the two values differ.

## 12. Remark — Decreasing functions at an interior point [BOARD]

Let $f:(a,b)\to\mathbb R$ be decreasing and $c\in(a,b)$. Then

$$\boxed{f(c-)=\inf\{f(x):a<x<c\}\ge f(c)\ge\sup\{f(x):c<x<b\}=f(c+).}$$

The lecturer indicates that the theorem for increasing functions should be applied to $-f$, that is, to the function $x\mapsto-f(x)$.

**Expanded justification [SUPPLEMENT].** Let $g=-f$. Then $g$ is increasing, so

$$g(c-)=\sup\{-f(x):a<x<c\},\qquad g(c+)=\inf\{-f(x):c<x<b\}.$$

Using $\sup(-S)=-\inf S$ and $\inf(-S)=-\sup S$ for the relevant nonempty bounded-sided sets, and the scalar rule for limits of the restrictions, we obtain the stated formulas for $f$. Negating $g(c-)\le g(c)\le g(c+)$ reverses the inequalities. $\square$

## 13. Proposition — Endpoint limits of increasing functions [BOARD]

Let $a,b\in\mathbb R$ with $a<b$, and let $f:(a,b)\to\mathbb R$ be increasing.

**(a)** If $f$ is bounded above, then

$$\boxed{f(b-)=\sup\{f(x):a<x<b\}.}$$

**(b)** If $f$ is bounded below, then

$$\boxed{f(a+)=\inf\{f(x):a<x<b\}.}$$

### Proof of (a) [BOARD PROOF]

Since $(a,b)$ is nonempty and $f$ is bounded above, the set $\{f(x):a<x<b\}$ is nonempty and bounded above. Put

$$L:=\sup\{f(x):a<x<b\}\in\mathbb R.$$

Let $\varepsilon>0$ be arbitrary. By the definition of the supremum, there exists $u\in(a,b)$ such that

$$L-\varepsilon<f(u)\le L.$$

Set $\delta:=b-u>0$. For every $x\in(a,b)$ satisfying $b-\delta<x<b$, we have $u<x<b$.

By monotonicity and the definition of $L$,

$$L-\varepsilon<f(u)\le f(x)\le L.$$

Hence $|f(x)-L|<\varepsilon$. Therefore,

$$\boxed{\lim_{x\to b^-}f(x)=f(b-)=L.}$$

This proves part (a). $\square$

> [!warning] Editorial correction — supremum need not be strictly above a chosen value
> The endpoint proof on the 19:20 board writes $L-\varepsilon<f(u)<L$. For a nondecreasing function the supremum may be attained, and for a constant function every value equals $L$. The correct inequality is $L-\varepsilon<f(u)\le L$. All subsequent steps remain valid with this correction.

### Proof of (b) [SUPPLEMENT]

The board ends the proposition by stating that the other claim is proved similarly; the following is the explicit analogous argument.

Put

$$R:=\inf\{f(x):a<x<b\}\in\mathbb R,$$

which exists by nonemptiness and the assumed lower boundedness.

Let $\varepsilon>0$ be arbitrary. There exists $v\in(a,b)$ such that

$$R\le f(v)<R+\varepsilon.$$

Set $\delta:=v-a>0$. If $x\in(a,b)$ satisfies $a<x<a+\delta$, then $a<x<v$. Since $f$ is increasing,

$$R\le f(x)\le f(v)<R+\varepsilon.$$

It follows that $|f(x)-R|<\varepsilon$. Consequently,

$$\boxed{\lim_{x\to a^+}f(x)=f(a+)=R.}$$

This proves part (b). $\square$

> [!note] Observation — interior points versus endpoints
> At an interior point $c$, the finite number $f(c)$ is available as a bound for values on either side. At $a$ and $b$, the function is not even defined at the endpoints. Hence the endpoint proposition explicitly assumes the appropriate boundedness of the entire image. Only the relevant bound is required: an upper bound for the right endpoint of an increasing function, or a lower bound for the left endpoint.

## 14. Remark — Endpoint limits of decreasing functions [BOARD]

Let $f:(a,b)\to\mathbb R$ be decreasing.

If $f$ is bounded below, then

$$\boxed{f(b-)=\inf\{f(x):a<x<b\}.}$$

If $f$ is bounded above, then

$$\boxed{f(a+)=\sup\{f(x):a<x<b\}.}$$

> [!note] Justification [SUPPLEMENT]
> Apply Section 13 to the increasing function $-f$. A lower bound of $f$ becomes an upper bound of $-f$, and an upper bound of $f$ becomes a lower bound of $-f$. Negation changes the supremum into the negative of the infimum, and vice versa.

### Summary of the four endpoint cases [SUPPLEMENT]

| Monotonicity | Approach | Required bound | Limit |
|---|---|---|---|
| Increasing | $x\to a^+$ | Below | $\inf f((a,b))$ |
| Increasing | $x\to b^-$ | Above | $\sup f((a,b))$ |
| Decreasing | $x\to a^+$ | Above | $\sup f((a,b))$ |
| Decreasing | $x\to b^-$ | Below | $\inf f((a,b))$ |

All entries refer to finite real limits under their respective hypotheses. There is no assumption here that the function is defined at either endpoint.

## 15. Remark — Rules for one-sided limits [BOARD]

The rules for sums, scalar multiplication, products and quotients of one-sided limits remain valid. The same holds for Order Preservation and the Sandwich Theorem.

Indeed, one-sided limits are limits of the restrictions of functions to $D_-$ or $D_+$, where $D$ is the domain of the functions. The already established function-limit rules apply to those restrictions, subject to their corresponding hypotheses.

For example, if $a$ is an accumulation point of $D_+$ and both right-hand limits are finite, then

$$\lim_{x\to a^+}(f+g)(x)=\lim_{x\to a^+}f(x)+\lim_{x\to a^+}g(x).$$

> [!note] Editorial clarification [SUPPLEMENT]
> The displayed sum identity illustrates the photographed remark. For a quotient, the nonzero-limit and denominator-domain conditions must still be checked on the appropriate restricted domain. The local inequalities in Order Preservation and the Sandwich Theorem need only hold on the relevant side of $a$.

---

# IV-4. Infinite Limits

## 16. Definition — Infinite limits at a finite point [BOARD]

Let $D\subseteq\mathbb R$, let $f:D\to\mathbb R$, and let $a$ be an accumulation point of $D$.

We write

$$\boxed{\lim_{x\to a}f(x)=+\infty}$$

if

$$\boxed{\forall M\in\mathbb R\ \exists\delta>0\ \forall x\in D\setminus\{a\}:\quad |x-a|<\delta\implies f(x)>M.}$$

Similarly, we write

$$\boxed{\lim_{x\to a}f(x)=-\infty}$$

if

$$\boxed{\forall m\in\mathbb R\ \exists\delta>0\ \forall x\in D\setminus\{a\}:\quad |x-a|<\delta\implies f(x)<m.}$$

> [!warning] Editorial clarification — logical connective
> The arrow in the positive-infinite-limit definition appears in the photograph to be a double arrow or an overwritten implication. The correct quantified condition uses implication: every admissible point sufficiently close to $a$ must have an output above the chosen threshold. It does not require that every point whose output exceeds the threshold lie in the chosen neighborhood. The displayed definitions therefore use $\implies$ in both cases.

> [!note] Observation — a threshold replaces the output tolerance
> A finite function limit uses an arbitrary positive tolerance $\varepsilon$ around a proposed real output $L$. A positive infinite limit instead uses an arbitrary real threshold $M$, requiring every sufficiently close admissible input to have an output greater than $M$. A negative infinite limit requires outputs below an arbitrary real threshold $m$.
>
> The order of choices is $M\mapsto\delta\mapsto x$ (or $m\mapsto\delta\mapsto x$). The threshold is arbitrary; one radius must work for all admissible points in that neighborhood. Merely finding points arbitrarily close to $a$ at which $f$ is arbitrarily large would not establish a positive infinite limit.

> [!note] Scope of the photographed material
> The last photograph ends with these two definitions. No examples, sequential characterization of infinite limits, arithmetic rules involving infinity, or limits as the input tends to infinity are recorded in the supplied photographs. The symbol $+\infty$ or $-\infty$ describes a mode of divergence, not a finite real value of $f$.

---

# Study supplement — logical structure and proof writing

The following sections organize the photographed results for independent study. They are supplementary and are not represented as additional board material.

## 17. Logical dependencies

### Transferring sequence theorems

- **Operations on Limits:** apply the sequential characterization to an arbitrary input sequence, use the arithmetic rules for sequence limits, then apply the characterization in the reverse direction.
- **Order Preservation:** use the accumulation-point characterization to choose a sequence in the neighborhood where the order holds; apply the order theorem for sequence limits.
- **Sandwich Theorem:** use an arbitrary input sequence, obtain the inequalities eventually, apply the sequence Sandwich Theorem and return to the function-limit statement.

### Restriction and recombination

One-sided limits are ordinary function limits on restricted domains. To recombine the limits from two sides, use the same output tolerance and the smaller of the two available radii. The requirement that both one-sided limits equal the same real number is essential.

### Completeness and monotonicity

The supremum or infimum property provides a single point with an output near the candidate limit. Monotonicity extends this bound to a whole interval. The distance between the chosen point and the point of approach gives the required radius. At interior points, the function value itself supplies the necessary one-sided image bounds; at endpoints, these bounds must be assumed.

## 18. Proof-writing patterns

**Sequential method.** Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ such that $x_n\to a$. Use the assumptions and known theorems for sequences to prove the required output-sequence limit. Since the sequence was arbitrary, apply the sequential characterization to conclude the desired function limit.

**Localizing an accumulation point.** Fix the neighborhood radius $r>0$ and define $D_r$. Given any $\delta>0$, apply the accumulation-point property in $D$ with $\min\{r,\delta\}$. This establishes the property in the smaller set.

**Combining one-sided limits.** Let $\varepsilon>0$ be arbitrary. Obtain $\delta_+$ and $\delta_-$ from the two limit hypotheses. Set $\delta=\min\{\delta_+,\delta_-\}$. Let $x\in D\setminus\{a\}$ satisfy $|x-a|<\delta$, and split into the cases $x>a$ and $x<a$.

**Supremum method.** First establish that the relevant image set is nonempty and bounded above. Define its supremum $L$. Given $\varepsilon>0$, choose $u$ such that $L-\varepsilon<f(u)\le L$. For a left-hand limit of an increasing function, set $\delta=c-u$, then use monotonicity for each $x$ between $u$ and $c$.

**Infimum method.** Establish nonemptiness and lower boundedness. Define the infimum $R$. Given $\varepsilon>0$, choose $v$ such that $R\le f(v)<R+\varepsilon$. For a right-hand limit of an increasing function, set $\delta=v-c$, then use monotonicity for each $x$ between $c$ and $v$.

**Infinite-limit method.** Let the threshold $M\in\mathbb R$ be arbitrary. Choose a positive radius so that every admissible input sufficiently close to $a$ satisfies $f(x)>M$. For a negative infinite limit, use a threshold $m\in\mathbb R$ and prove $f(x)<m$ instead.

### Common logical errors

- Checking a sequential characterization for a single sequence when existence of a function limit is the desired conclusion.
- Forgetting the nonzero-limit condition or the quotient's domain when applying division.
- Treating cancellation as equality of functions at points where the original expression is undefined.
- Using a local inequality globally without first restricting the domain or passing to a tail of a convergent sequence.
- Claiming strict order is preserved by limits.
- Assuming both one-sided limits exist just because the unrestricted domain has the point as an accumulation point.
- Taking the maximum rather than the minimum of two radii that must work simultaneously.
- Confusing the value $f(c)$ with either one-sided limit at $c$.
- Using the completeness axiom before establishing that the relevant image set is nonempty and has the necessary bound.
- Assuming the supremum must be attained, or alternatively assuming that every value is strictly below it.
- Applying the interior-point theorem directly to an endpoint where $f(c)$ is not defined.
- Choosing a radius after the arbitrary input point in a function-limit proof.
- Replacing the implication in an infinite-limit definition with a biconditional.

## 19. Independent proof practice

The following tasks reproduce the photographed results and examples or explicitly marked supplementary extensions. They are provided without hints for independent practice.

**(1)** Prove the sum, scalar-multiplication, product and quotient rules for function limits under the hypotheses of Section 1.

**(2)** Prove directly from the definition that the constant function $f(x)=C$ has limit $C$ at every real point.

**(3)** Prove that $\lim_{x\to a}p(x)=p(a)$ for every real polynomial $p$.

**(4)** Calculate $\lim_{x\to1}(x^2+x-2)/(x^2-3x+2)$, justifying the cancellation and the quotient rule.

**(5)** Prove Order Preservation for function limits under the local inequality hypothesis.

**(6)** Prove the Sandwich Theorem for function limits.

**(7)** Determine the left-hand and right-hand limits of $x/|x|$ at zero.

**(8)** Prove both directions of the characterization by one-sided limits under the two accumulation-point hypotheses.

**(9)** Determine both one-sided limits of the piecewise linear function in Section 10, and establish whether its unrestricted limit exists at zero.

**(10)** Let $f:(a,b)\to\mathbb R$ be increasing and $c\in(a,b)$. Prove both formulas for $f(c-)$ and $f(c+)$ and the inequalities involving $f(c)$.

**(11)** Derive the interior-point result for decreasing functions from the increasing-function theorem.

**(12)** Prove both endpoint-limit formulas for an increasing function under their respective boundedness hypotheses. The explicit proof of the left-endpoint case is supplementary.

**(13)** Derive the corresponding endpoint formulas for decreasing functions.

**(14)** State the definitions of positive and negative infinite function limits at a finite accumulation point, including all quantifiers and domain restrictions.

---

# Source register — 9 December 2026 blackboard photographs

| Photograph | Time | Sections | Material and transcription notes |
|---|---|---|---|
| `1000076719.jpg` | 17:46 | 1–2 | Operations on Limits, proof using sequences, subtraction remark, identity and constant limits, powers. Constant-function proof uses $\delta=1/3$. |
| `1000076721.jpg` | 18:05 | 3–5 | Polynomial definition, degree example, polynomial-limit corollary, rational example, Order Preservation and its proof. |
| `1000076723.jpg` | 18:14 | 3–5 | Same board state as the preceding photo; used to cross-check the polynomial and order-preservation formulas. |
| `1000076725.jpg` | 18:30 | 6–8 | Sandwich Theorem and proof; one-sided limit definitions using restrictions; sign-function sketch. |
| `1000076727.jpg` | 18:52 | 8–9 | Sign-function calculations, one-sided characterization and its proof. Some lower-board lines are faint. |
| `1000076728.jpg` | 18:52 | 8–9 | Alternate view of the same proof, used to confirm $\delta=\min\{\delta_+,\delta_-\}$ and the two cases. |
| `1000076731.jpg` | 19:13 | 10–11 | Piecewise example and one-sided notation; monotone interior-point theorem and left-hand proof. Conclusion's point of approach corrected to zero. |
| `1000076733.jpg` | 19:20 | 11–13 | Right-hand proof, decreasing-function remark and endpoint proposition for increasing functions. Only the right-endpoint proof is developed explicitly; the strict supremum inequality is corrected. |
| `1000076735.jpg` | 19:30 | 14–16 | Decreasing-function endpoint formulas, one-sided arithmetic and order rules, infinite-limit definitions. |
| `1000076736.jpg` | 19:30 | 14–16 | Closer view of the same board state, used to confirm the quantified infinite-limit definitions. |

No external sources were used. The notes incorporate every distinct photographed topic; duplicated board states are not treated as additional material. Editorial corrections are marked explicitly, and all expanded arguments, examples and proof-writing guidance not directly recorded are identified as supplementary. The graphs are described through their mathematical properties rather than reproduced as exact drawings. Indistinct handwritten details are not treated as certain source facts.
