# Analysis I — Lecture Notes, 10 November 2026

**Topics:** Infinite limits; operations with infinite limits; order properties; squeeze theorem; comparison principle; upper and lower limits (limsup and liminf).

**Source:** Eight photographs of the lecture blackboards, provided by the student (10 November 2026). This is a reconstructed set of lecture notes, **not** an official transcript or an independently verified course handout.

## Editorial conventions

- **[BOARD]**: Definition, proposition, formula, computation, or observation visible on the blackboard.
- **[BOARD PROOF]**: The mathematical argument visibly developed on the blackboard. English prose and layout have been typeset and clarified; these are not verbatim quotations.
- **[STATED]**: Stated as a proposition/fact, with no complete proof visible in the supplied photographs.
- **[EXAMPLE]**: An example explicitly worked on the board.
- **[EXERCISE]**: A result or argument explicitly assigned as an exercise.
- **[SUPPLEMENT]**: Explanation, justification, or correction supplied in these reconstructed notes, **not attributed to the lecturer**.
- **[PHOTO LIMITATION]**: Something that cannot be determined from the photograph alone.

Notation: Throughout, indices tend to infinity through positive integers, and sequence terms are real unless otherwise specified. `Eventually` means *for all* sufficiently large indices.

---

# Part I. Infinite limits and operations

## 1. Reciprocals of divergent sequences

**[BOARD — Reciprocals]** If

$$
\lim_{n\to\infty}b_n=+\infty
\quad\text{or}\quad
\lim_{n\to\infty}b_n=-\infty,
$$

and $b_n\ne0$ for every $n$, then

$$
\boxed{\lim_{n\to\infty}\frac1{b_n}=0.}
$$

**[SUPPLEMENT — Why the result follows]** The definition of $|b_n|\to\infty$ gives, for any $\varepsilon>0$, eventually $|b_n|>1/\varepsilon$. Hence

$$
\left|\frac1{b_n}\right|<\varepsilon.
$$

The assumption $b_n\ne0$ makes every reciprocal well-defined. For a limit statement, eventual nonzeroness would also suffice.

## 2. Quotients involving a finite limit and an infinite limit

**[BOARD — Quotients]** Let $a_n\to a\in\mathbb R$ and $b_n\to+\infty$ or $-\infty$. With the denominator nonzero, we have

$$
\boxed{\lim_{n\to\infty}\frac{a_n}{b_n}=0.}
$$

If, furthermore, $a\ne0$ and the quotient $b_n/a_n$ is defined (in particular, $a_n\ne0$ eventually), then its sign depends on $a$ and the direction of divergence of $b_n$:

| $a$ | $b_n$ | $b_n/a_n$ |
|---|---|---|
| $a>0$ | $+\infty$ | $+\infty$ |
| $a>0$ | $-\infty$ | $-\infty$ |
| $a<0$ | $+\infty$ | $-\infty$ |
| $a<0$ | $-\infty$ | $+\infty$ |

**[SUPPLEMENT]** For $a\ne0$, $a_n$ has the same sign as $a$ eventually and is eventually bounded away from zero. Equivalently, $1/a_n\to1/a$; multiplying a sequence tending to $\pm\infty$ by a sequence tending to a nonzero finite number gives the indicated sign.

### Indeterminate forms

**[BOARD — Remark]** The forms

$$
(+\infty)+(-\infty),\qquad 0(\pm\infty),\qquad
\frac{\pm\infty}{\pm\infty}
$$

**do not permit a general conclusion**. They are called **indeterminate forms**.

**[EXAMPLE]** On the board,

$$
a_n=n,\qquad b_n=-n,\qquad c_n=n^2.
$$

Then

$$
\lim(a_n+b_n)=\lim 0=0,
$$

whereas

$$
\lim(c_n+b_n)=\lim(n^2-n)=+\infty.
$$

Thus even the single symbolic form $(+\infty)+(-\infty)$ can lead to different results.

**Korean explanation.** 무한대는 일반적인 실수가 아니다. $+\infty-\infty$처럼 기호만으로 계산하면 원래 수열들 사이의 *상대적 성장 속도*를 잃는다. 항상 실제 식으로 돌아가야 한다.

## 3. Addition of an infinite limit and a finite limit

**[BOARD — Sum]** Suppose

$$
\lim_{n\to\infty}a_n=+\infty,
\qquad \lim_{n\to\infty}b_n=b\in\mathbb R.
$$

Then

$$
\boxed{\lim_{n\to\infty}(a_n+b_n)=+\infty.}
$$

### Proof [BOARD PROOF]

Let $M>0$ be arbitrary. Since $a_n\to+\infty$, there exists $N_1\in\mathbb N$ such that for all $n\ge N_1$,

$$
a_n>M-b+1.
$$

Since $b_n\to b$, apply the definition of convergence with $\varepsilon=1$. There exists $N_2\in\mathbb N$ such that for all $n\ge N_2$,

$$
|b_n-b|<1,
\quad\text{in particular } b_n>b-1.
$$

Take $N=\max\{N_1,N_2\}$. For every $n\ge N$,

$$
a_n+b_n>(M-b+1)+(b-1)=M.
$$

As $M>0$ was arbitrary, $a_n+b_n\to+\infty$. $\square$

**[SUPPLEMENT — Proof strategy]** We need $a_n+b_n>M$. Since $b_n$ is eventually greater than $b-1$, it is enough to force $a_n>M-(b-1)=M-b+1$. The choice of thresholds is determined by the target inequality.

## 4. Multiplication of two sequences tending to $+\infty$

**[BOARD — Multiplication]** If

$$
a_n\to+\infty,\qquad b_n\to+\infty,
$$

then

$$
\boxed{a_nb_n\to+\infty.}
$$

### Proof [BOARD PROOF]

Fix $M>0$. Since $a_n\to+\infty$, there exists $N_1$ such that

$$
a_n>M \qquad(n\ge N_1).
$$

Since $b_n\to+\infty$, there exists $N_2$ such that

$$
b_n>1 \qquad(n\ge N_2).
$$

For $N=\max\{N_1,N_2\}$ and $n\ge N$,

$$
a_nb_n>a_n>M.
$$

Therefore $a_nb_n\to+\infty$. $\square$

**[SUPPLEMENT]** The board formulates the first threshold as $a_n>\max\{M,0\}$, which also accommodates arbitrary real thresholds $M$. Taking $M>0$ is sufficient to prove divergence to $+\infty$.

## 5. A rational expression and the danger of $+\infty/+\infty$

**[EXAMPLE]** Find

$$
\lim_{n\to\infty}\frac{n^2+2n+3}{n+1}.
$$

**Bad approach [BOARD]:** Noticing that both numerator and denominator tend to $+\infty$ yields the indeterminate form $+\infty/+\infty$, **not** the value of the quotient.

**Correct approach [BOARD]:**

$$
n^2+2n+3=(n+1)^2+2,
$$

so

$$
\frac{n^2+2n+3}{n+1}
=n+1+\frac2{n+1}.
$$

Now $n+1\to+\infty$ and $2/(n+1)\to0$. By the sum rule above,

$$
\boxed{\lim_{n\to\infty}\frac{n^2+2n+3}{n+1}=+\infty.}
$$

---

# Part II. Order and comparison properties

## 6. Inequalities pass to the limit (non-strictly)

**[BOARD — Proposition]** Let $(a_n)$ and $(b_n)$ be convergent, with

$$
a=\lim_{n\to\infty}a_n,\qquad b=\lim_{n\to\infty}b_n.
$$

Suppose there exists $N_0\in\mathbb N$ such that

$$
\forall n\ge N_0,\quad b_n\ge a_n.
$$

Then

$$
\boxed{b\ge a.}
$$

### Proof [BOARD PROOF]

Assume for a contradiction that $a>b$, and set

$$
\varepsilon=\frac{a-b}{2}>0.
$$

By convergence, there exist $N_1,N_2\in\mathbb N$ such that

$$
|a_n-a|<\varepsilon\quad(n\ge N_1),
\qquad
|b_n-b|<\varepsilon\quad(n\ge N_2).
$$

Take $N=\max\{N_0,N_1,N_2\}$. For all $n\ge N$,

$$
a_n>a-\varepsilon=\frac{a+b}{2},
$$

while

$$
b_n<b+\varepsilon=\frac{a+b}{2}.
$$

Thus $a_n>b_n$, contradicting $b_n\ge a_n$. Therefore $b\ge a$. $\square$

**[SUPPLEMENT — Important distinction]** Even if $a_n<b_n$ for every $n$, one generally obtains only $a\le b$, **not** $a<b$. Example: $0<1/n$ while both limits are zero.

## 7. Absolute values and limits

**[BOARD — Proposition; proof not visible]** If $a_n\to a\in\mathbb R$, then

$$
\boxed{|a_n|\to|a|.}
$$

**[SUPPLEMENT — One-line justification]** The reverse triangle inequality gives

$$
\big||a_n|-|a|\big|\le |a_n-a|\to0.
$$

## 8. Squeeze theorem (Sandwich theorem)

**[BOARD — Theorem]** Let $(a_n),(b_n),(c_n)$ be real sequences. Suppose there is $N_0$ such that

$$
a_n\le b_n\le c_n\qquad(n\ge N_0),
$$

and both bounding sequences converge to the same $L\in\mathbb R$:

$$
a_n\to L,\qquad c_n\to L.
$$

Then

$$
\boxed{b_n\to L.}
$$

### Proof [BOARD PROOF]

Let $\varepsilon>0$. Since $a_n\to L$, there exists $N_1$ such that for all $n\ge N_1$,

$$
L-\varepsilon<a_n<L+\varepsilon.
$$

Similarly, since $c_n\to L$, there exists $N_2$ such that for all $n\ge N_2$,

$$
L-\varepsilon<c_n<L+\varepsilon.
$$

Set $N=\max\{N_0,N_1,N_2\}$. For every $n\ge N$,

$$
L-\varepsilon<a_n\le b_n\le c_n<L+\varepsilon.
$$

Thus $|b_n-L|<\varepsilon$, proving $b_n\to L$. $\square$

### Example [BOARD]

Consider

$$
a_n=-\frac1n,\qquad b_n=\frac{(-1)^n}{n},\qquad c_n=\frac1n.
$$

Since $-1\le(-1)^n\le1$,

$$
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n.
$$

Both outer sequences tend to zero, hence

$$
\boxed{\frac{(-1)^n}{n}\to0.}
$$

## 9. Comparison principle for infinite limits

**[BOARD — Proposition]** Suppose that for sufficiently large $n$,

$$
a_n\le b_n.
$$

Then:

1. If $a_n\to+\infty$, then $b_n\to+\infty$.
2. If $b_n\to-\infty$, then $a_n\to-\infty$.

**[STATED]** The corresponding proof is not shown in the supplied photographs.

**[SUPPLEMENT — Quantifier explanation]** For the first claim, given $M\in\mathbb R$, eventually $a_n>M$, and hence eventually $b_n\ge a_n>M$. The second is analogous with a negative threshold.

---

# Part III. Upper and lower limits

## 10. The set of accumulation points

**[BOARD]** Let $(a_n)$ be a **bounded** real sequence. Define

$$
\boxed{E=\{x\in\mathbb R:x\text{ is an accumulation point of }(a_n)\}.}
$$

Recall the accumulation-point criterion:

$$
x\in E
\iff
\forall\varepsilon>0\ \forall N\in\mathbb N\ \exists n\ge N:
|a_n-x|<\varepsilon.
$$

**[BOARD — Facts]**

- $E\ne\varnothing$, because every bounded real sequence has at least one accumulation point (Bolzano–Weierstrass).
- $E$ is bounded.

**[BOARD — Argument for boundedness of $E$]** Suppose $|a_n|\le M$ for all $n$. For any $x\in E$, there exists a subsequence $a_{n_k}\to x$. Since

$$
-M\le a_{n_k}\le M\quad\text{for all }k,
$$

order preservation under limits gives

$$
-M\le x\le M.
$$

Therefore $E\subseteq[-M,M]$.

**Korean explanation.** 수열이 유계이므로 accumulation point들이 존재한다. 또한 모든 항이 $[-M,M]$ 안에 있으므로, 그 부분수열의 극한도 이 구간을 벗어날 수 없다. 따라서 $E$는 공집합이 아니고 위아래로 유계이며 $\inf E$, $\sup E$가 존재한다.

## 11. Definitions of limsup and liminf

**[BOARD — Definition]** For a bounded real sequence, using the set $E$ above,

$$
\boxed{\limsup_{n\to\infty}a_n=\sup E}
\qquad\text{and}\qquad
\boxed{\liminf_{n\to\infty}a_n=\inf E.}
$$

They are called the **upper limit** and the **lower limit**, respectively.

**[BOARD — Fact]**

$$
\boxed{\liminf_{n\to\infty}a_n\le\limsup_{n\to\infty}a_n.}
$$

**[BOARD — Fact]** A bounded real sequence converges if and only if its upper and lower limits are equal. In that case,

$$
\boxed{\lim_{n\to\infty}a_n
=\liminf_{n\to\infty}a_n
=\limsup_{n\to\infty}a_n.}
$$

**[STATED]** These two facts appear on the board without a complete proof in the photographs.

**[SUPPLEMENT — Scope of this definition]** This lecture defines limsup/liminf through $E$ **for bounded real sequences**. Extending the notions to arbitrary sequences, possibly with $\pm\infty$, requires an extended-real definition and should not be silently assumed here.

## 12. Example: $a_n=(-1)^n+1/n$

**[BOARD — Example]** Let

$$
a_n=(-1)^n+\frac1n.
$$

The first values are

$$
0,\quad \frac32,\quad -\frac23,\quad \frac54,\quad -\frac45,\quad \frac76,\ldots
$$

For even indices,

$$
a_{2k}=1+\frac1{2k}\longrightarrow1.
$$

For odd indices,

$$
a_{2k-1}=-1+\frac1{2k-1}\longrightarrow-1.
$$

Thus $-1$ and $1$ are accumulation points.

### Proving there are no others [BOARD PROOF — expanded transcription]

Suppose $x\in\mathbb R\setminus\{-1,1\}$. Set

$$
\varepsilon=\frac13\min\{|x-1|,|x+1|\}>0.
$$

Choose $N\in\mathbb N$ sufficiently large that

$$
\frac1N<\varepsilon.
$$

For any $n\ge N$, by the reverse triangle inequality,

$$
\begin{aligned}
|a_n-x|
&=\left|(-1)^n+\frac1n-x\right|\\
&\ge|(-1)^n-x|-\frac1n\\
&\ge\min\{|1-x|,|-1-x|\}-\frac1n\\
&>3\varepsilon-\varepsilon=2\varepsilon>\varepsilon.
\end{aligned}
$$

Consequently, after index $N$, **no** term lies within $\varepsilon$ of $x$. Hence $x$ cannot be an accumulation point.

Therefore

$$
\boxed{E=\{-1,1\},\qquad \liminf a_n=-1,\qquad\limsup a_n=1.}
$$

**[SUPPLEMENT — Quantifier contrast]** Showing the two subsequences converge proves $\{-1,1\}\subseteq E$. To prove $E=\{-1,1\}$, the board separately excludes each $x\notin\{-1,1\}$. This distinction matters for tutorial problems asking to **find all** accumulation points.

## 13. The upper and lower limits are accumulation points

**[BOARD — Proposition]** If $(a_n)$ is a bounded real sequence and

$$
L=\limsup_{n\to\infty}a_n=\sup E,
$$

then $L$ is an accumulation point of $(a_n)$. The analogous statement holds for $\liminf a_n$.

### Proof for limsup [BOARD PROOF]

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. We seek $n\ge N$ such that

$$
|a_n-L|<\varepsilon.
$$

Since $L=\sup E$, the number $L-\varepsilon/2$ is **not** an upper bound for $E$. Thus there exists $x\in E$ with

$$
L-\frac\varepsilon2<x\le L,
$$

so

$$
|x-L|<\frac\varepsilon2.
$$

Because $x$ is an accumulation point of $(a_n)$, there exists $n\ge N$ such that

$$
|a_n-x|<\frac\varepsilon2.
$$

Therefore the triangle inequality gives

$$
|a_n-L|\le|a_n-x|+|x-L|
<\frac\varepsilon2+\frac\varepsilon2=\varepsilon.
$$

As $\varepsilon>0$ and $N$ were arbitrary, $L\in E$. $\square$

**[BOARD — Lower-limit case]** “Same for liminf.” The complete parallel proof is not visible on the board.

**[SUPPLEMENT — Consequence]** Because $\sup E\in E$ and $\inf E\in E$, these are actually the *largest and smallest accumulation points*, not merely the supremum and infimum of an abstract set.

---

# Part IV. Further properties of limsup and liminf

## 14. The sum inequalities

**[BOARD — Proposition]** Let $(a_n)$ and $(b_n)$ be bounded real sequences. Then

$$
\boxed{\limsup_{n\to\infty}(a_n+b_n)
\le\limsup_{n\to\infty}a_n
+\limsup_{n\to\infty}b_n}
$$

and

$$
\boxed{\liminf_{n\to\infty}(a_n+b_n)
\ge\liminf_{n\to\infty}a_n
+\liminf_{n\to\infty}b_n.}
$$

**[STATED]** The inequalities are written on the board. Their full proofs are not shown in these photographs.

**[BOARD — Special case]** If $(b_n)$ is convergent, then

$$
\boxed{\limsup(a_n+b_n)=\limsup a_n+\lim b_n.}
$$

**[SUPPLEMENT]** The parallel formula

$$
\liminf(a_n+b_n)=\liminf a_n+\lim b_n
$$

is also valid, but is not clearly written as a separate statement in the supplied image. It is included here as supplementary information, not as a lecturer-stated formula.

## 15. Negating a sequence

**[BOARD — Proposition]** For any bounded real sequence $(a_n)$,

$$
\boxed{\limsup(-a_n)=-\liminf a_n,}
$$

$$
\boxed{\liminf(-a_n)=-\limsup a_n.}
$$

**[STATED]** Both identities are written on the board without a complete visible proof.

**[SUPPLEMENT — Explanation]** The accumulation points of $(-a_n)$ form the set $-E=\{-x:x\in E\}$. Reflection changes largest into smallest: $\sup(-E)=-\inf E$, and $\inf(-E)=-\sup E$.

## 16. Why equality in the sum inequality can fail

**[BOARD — Remark and example]** In general, it is **false** that

$$
\limsup a_n+\limsup b_n=\limsup(a_n+b_n).
$$

Let

$$
a_n=(-1)^n,\qquad b_n=(-1)^{n+1}.
$$

Then $a_n+b_n=0$ for all $n$. However,

$$
\limsup a_n=1,
\qquad \limsup b_n=1,
\qquad \limsup(a_n+b_n)=0.
$$

Thus

$$
\boxed{1+1\ne0.}
$$

**[BOARD — EXERCISE]** The limsup computations for the two alternating sequences are noted as an exercise on the board.

**Korean explanation.** 각 수열에서 가장 큰 accumulation point가 나타나는 인덱스들이 서로 일치할 필요는 없다. 위 예제에서는 두 수열이 매 항마다 서로 상쇄되므로, 각각의 limsup을 더한 값과 합의 limsup이 달라진다.

---

# Appendix A. Proof dependencies and what may be cited

| Claim in these notes | Main prerequisite or tool | Role in the photographed lecture |
|---|---|---|
| $1/b_n\to0$ when $b_n\to\pm\infty$ | Definition of infinite limit / reciprocal estimate | Board statement |
| $a_n+b_n\to+\infty$ with $a_n\to+\infty$, $b_n\to b$ | Infinite-limit definition; epsilon definition | Board proof |
| $a_nb_n\to+\infty$ | Infinite-limit definition; eventual positivity | Board proof |
| Order of limits $a_n\le b_n\Rightarrow a\le b$ | Contradiction; epsilon definition | Board proof |
| $|a_n|\to|a|$ | Reverse triangle inequality | Statement; supplemental justification |
| Squeeze theorem | Convergence definition, $N=\max(N_0,N_1,N_2)$ | Board proof |
| Nonempty accumulation-point set $E$ | Bolzano–Weierstrass theorem | Fact stated with reason |
| Boundedness of $E$ | Subsequence characterization; order of limits | Board argument |
| limsup/liminf definitions | Completeness of $\mathbb R$; supremum/infimum | Board definition |
| No other accumulation points for $(-1)^n+1/n$ | Separation from $\{-1,1\}$; reverse triangle inequality | Board proof |
| $\limsup a_n\in E$ | Supremum approximation + definition of accumulation point | Board proof |
| limsup sum inequality | Nontrivial property of limsup | Board statement only |

## Quantifier templates

**Finite convergence:**

$$
a_n\to L\iff
\forall\varepsilon>0\ \exists N\ \forall n\ge N:\ |a_n-L|<\varepsilon.
$$

**Divergence to $+\infty$:**

$$
a_n\to+\infty\iff
\forall M\in\mathbb R\ \exists N\ \forall n\ge N:\ a_n>M.
$$

**Accumulation point:**

$$
x\in E\iff
\forall\varepsilon>0\ \forall N\ \exists n\ge N:\ |a_n-x|<\varepsilon.
$$

**Not an accumulation point:**

$$
x\notin E\iff
\exists\varepsilon>0\ \exists N\ \forall n\ge N:\ |a_n-x|\ge\varepsilon.
$$

**[SUPPLEMENT]** These templates make clear why showing *some* convergent subsequences is not always the same as showing there are *no others*.

# Appendix B. Photo-to-section index

- **Photo 1 (13:16):** Sections 1–3: reciprocals, quotients, indeterminate forms, the sum proof.
- **Photo 2 (13:25):** Sections 4–5: multiplication proof and rational-expression example.
- **Photo 3 (13:41):** Sections 6–8: order preservation, absolute values, squeeze-theorem statement.
- **Photo 4 (13:49):** Sections 5 and 8: continuation of the rational example, squeeze-theorem proof and example.
- **Photo 5 (14:03):** Sections 9–10: comparison principle and accumulation-point set $E$.
- **Photo 6 (14:16):** Sections 11–12: limsup/liminf definitions, convergence criterion, alternating example.
- **Photos 7–8 (14:30):** Sections 13–16: limsup as an accumulation point, limsup/liminf operations, counterexample.

## Final editorial cautions

1. The photos contain snapshots of the board, not continuous video. A proof not visible here might have been given orally or before/after the photograph; the labels describe **only what the images support**.
2. Where source propositions were merely stated, additional reasoning is marked `[SUPPLEMENT]` rather than silently represented as classroom proof.
3. Some notation was normalized (e.g. replacing informal `lim sup` with `\limsup`); mathematical meaning and the lecturer's local ordering have been preserved.
4. The definition of limsup/liminf in these photographs explicitly starts with a **bounded** sequence, so applying this version directly to an unbounded example such as $a_n=n^2$ would require an extended-real convention not documented in these photographs.
