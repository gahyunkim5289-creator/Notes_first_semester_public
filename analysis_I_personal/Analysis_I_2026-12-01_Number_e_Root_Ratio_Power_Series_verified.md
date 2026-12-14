# Analysis I — 2026-12-01

**UP FAMNIT · Fall 2026**  
**Topics:** The Number $e$; Root and Ratio Tests; Power Series; Cauchy–Hadamard Theorem

> [!note] Source and editorial policy
> Reconstructed from seven lecture-board photographs dated 1 December 2026 (13:19–14:26). The order follows the photographs. **[BOARD]** denotes material visible on the board; **[BOARD PROOF]** denotes a reconstruction of a photographed proof in English mathematical prose; **[SUPPLEMENT]** denotes editorial explanation or an additional argument. This is not a verbatim transcript. Apparent mathematical slips are identified rather than silently reproduced.

## Lecture map — photographic order

| Time | Photograph | Content |
|---|---|---|
| 13:19 | `1000076563.jpg` | Factorial series; definition of $e$; binomial expansion of $(1+1/n)^n$ |
| 13:34 | `1000076565.jpg` | Completion of the limit proof; Root Test (statement and convergence proof) |
| 13:54 | `1000076566.jpg` | Root Test (divergence, boundary case, example); Ratio Test (statement and convergence proof) |
| 14:05 | `1000076567.jpg` | Ratio Test (divergence, two examples); definition of power series |
| 14:21 | `1000076568.jpg` | Radius of convergence; Cauchy–Hadamard Theorem and proof |
| 14:23 | `1000076569.jpg` | Same theorem, with explicit name “radius of convergence” |
| 14:26 | `1000076570.jpg` | Power series example $\sum x^n/2^n$ |

---

# II-6. The Number $e$

## 1. Theorem — Convergence of the factorial series [BOARD PROOF]

The series

$$\boxed{\sum_{n=0}^{\infty}\frac{1}{n!}}$$

converges. Recall that $n!=1\cdot2\cdots n$ for $n\ge1$, and $0!=1$.

### Proof

For every $n\ge1$, we have

$$n!=1\cdot2\cdots n\ge1\cdot\underbrace{2\cdots2}_{n-1\text{ factors}}=2^{n-1}.$$

Consequently,

$$0<\frac1{n!}\le\frac1{2^{n-1}}.$$

The series

$$\sum_{n=1}^{\infty}\frac1{2^{n-1}}=2\sum_{n=1}^{\infty}\left(\frac12\right)^n$$

converges, since it is a scalar multiple of a geometric series with common ratio $1/2$. By the Comparison Test, $\sum_{n=1}^{\infty}1/n!$ converges. Adding the finite term $1/0!=1$, we obtain convergence of $\sum_{n=0}^{\infty}1/n!$. $\square$

> [!warning] Editorial correction — geometric factor
> The photograph appears to write $\frac12\sum_{n=1}^{\infty}(1/2)^n$ when rewriting $\sum_{n=1}^{\infty}1/2^{n-1}$. The correct factor is $2$. This does not affect the convergence argument.

> [!note] 해설
> Factorial이라는 새로운 대상을 직접 계산할 필요 없이, 각 인수를 $2$로 낮추어 이미 수렴성을 알고 있는 geometric series를 얻는다. 이 증명은 오늘 뒤에서 배우는 Ratio Test 없이도 완결된다.

## 2. Definition — The number $e$ [BOARD]

The number

$$\boxed{e:=1+\sum_{n=1}^{\infty}\frac1{n!}=\sum_{n=0}^{\infty}\frac1{n!}}$$

is denoted by $e$.

**Remark.** Its approximate value is $e=2.71828\ldots$.

> [!note] 해설
> 이 강의에서는 $e$를 먼저 factorial series의 합으로 정의한다. 다음 정리는 흔히 알려진 $(1+1/n)^n$의 극한이 이 정의와 일치함을 보이는 정리이지, 두 표현이 정의상 같다는 주장이 아니다.

## 3. Theorem — A sequence converging to $e$ [BOARD PROOF]

The sequence $((1+1/n)^n)_{n\ge1}$ converges and

$$\boxed{\lim_{n\to\infty}\left(1+\frac1n\right)^n=e.}$$

### Binomial Theorem [BOARD]

For $n\in\mathbb N$,

$$(a+b)^n=\sum_{k=0}^n\binom nk a^{n-k}b^k,$$

where

$$\binom nk=\frac{n!}{k!(n-k)!}=\frac{n(n-1)\cdots(n-k+1)}{k!}$$

for $1\le k\le n$, and $\binom n0=1$.

### Proof — upper bound

Let

$$u_n:=\left(1+\frac1n\right)^n=1+\sum_{k=1}^n\binom nk\frac1{n^k}.$$

For every $1\le k\le n$,

$$\begin{aligned}
\binom nk\frac1{n^k}
&=\frac1{k!}\prod_{j=1}^k\left(1-\frac{j-1}{n}\right)\\
&\le\frac1{k!}.
\end{aligned}$$

Consequently,

$$u_n\le1+\sum_{k=1}^n\frac1{k!}\le e.$$

The sequence $(u_n)$ is increasing and bounded above by $e$. Hence, by the Monotone Convergence Theorem, it converges. Write $L=\lim_{n\to\infty}u_n$. We conclude that $L\le e$.

> [!note] [SUPPLEMENT] Why is $(u_n)$ increasing?
> The board states monotonicity. For completeness, if $1\le k\le n$, every factor in the product for $u_{n+1}$ satisfies
> $$1-\frac{j-1}{n+1}\ge1-\frac{j-1}{n}\ge0.$$
> Hence each corresponding summand is nondecreasing. In addition, the expansion of $u_{n+1}$ has a strictly positive term with $k=n+1$. Thus $u_{n+1}>u_n$. This explicit argument supplements the board's assertion.

### Proof — lower bound

We need to show that $L\ge e$. Let $m\in\mathbb N$ be fixed. For every $n\ge m$, we have

$$u_n\ge1+\sum_{k=1}^{m}\frac1{k!}\prod_{j=1}^{k}\left(1-\frac{j-1}{n}\right).$$

Taking the limit as $n\to\infty$, with $m$ fixed, yields

$$L\ge1+\sum_{k=1}^{m}\frac1{k!}.$$

Since this inequality holds for every $m\in\mathbb N$, taking $m\to\infty$ gives

$$L\ge1+\sum_{k=1}^{\infty}\frac1{k!}=e.$$

Together with $L\le e$, this yields $L=e$. $\square$

> [!important] 해설 — 두 첨자 $m,n$의 역할
> $m$은 먼저 고정한다. 그러면 오른쪽은 유한합이고 $n\to\infty$를 항별로 취하는 것이 정당하다. 그 결과가 모든 $m$에 대해 성립하므로 마지막에 $m\to\infty$를 취한다. 이 순서를 통해 무한합과 극한을 정당화 없이 교환하지 않고도 하계를 확보한다.

---

# II-7. Root and Ratio Tests

## 4. Theorem — Root Test [BOARD]

Let $\sum_{n=1}^{\infty}a_n$ be a series and let

$$\boxed{\alpha:=\limsup_{n\to\infty}\sqrt[n]{|a_n|}.}$$

If $(\sqrt[n]{|a_n|})$ is not bounded above, the limsup is taken to be $+\infty$.

Then:

**(a)** If $\alpha<1$, the series converges absolutely.

**(b)** If $\alpha>1$, the series diverges (including $\alpha=+\infty$).

### Proof of (a) [BOARD PROOF]

Let $q$ be chosen such that $\alpha<q<1$. By the definition of limsup, there exists $N\in\mathbb N$ such that, for every $n\ge N$,

$$\sqrt[n]{|a_n|}<q.$$

It follows that

$$|a_n|<q^n.$$

The geometric series $\sum_{n=1}^{\infty}q^n$ converges because $0<q<1$. Hence, by the Comparison Test, $\sum_{n=1}^{\infty}|a_n|$ converges. Thus $\sum_{n=1}^{\infty}a_n$ converges absolutely. $\square$

### Proof of (b) [BOARD PROOF]

Assume $\alpha>1$. For every $N\in\mathbb N$, there exists $n\ge N$ such that

$$\sqrt[n]{|a_n|}>1.$$

Indeed, otherwise there would exist $N$ such that $\sqrt[n]{|a_n|}\le1$ for every $n\ge N$, which would imply $\alpha\le1$, a contradiction.

For such indices $n$, we have $|a_n|>1$. Thus $(a_n)$ does not converge to zero. Hence the series diverges by the necessary condition for convergence. $\square$

> [!note] 해설 — Root Test의 핵심
> $n$제곱근은 $|a_n|$의 지수적 크기를 추출한다. 수렴 방향에서는 모든 충분히 큰 항을 공비 $q<1$인 기하급수로 지배한다. 발산 방향에서는 임의로 큰 첨자에서 $|a_n|>1$인 항을 찾는다. 두 방향에서 양화사 구조가 서로 다르다.

## 5. Remark — The boundary case $\alpha=1$ [BOARD]

If $\alpha=1$, no conclusion can be drawn without further study.

For example, the harmonic series

$$\sum_{n=1}^{\infty}\frac1n$$

diverges, whereas

$$\sum_{n=1}^{\infty}\frac1{n^2}$$

converges. Both have $\alpha=1$.

The board marks verification of this value as an exercise.

**Exercise.** Show that

$$\lim_{n\to\infty}\sqrt[n]{\frac1n}=\lim_{n\to\infty}\sqrt[n]{\frac1{n^2}}=1.$$

> [!note] 해설
> Root Test는 지수적 감소율을 판별한다. $1/n$과 $1/n^2$는 서로 다른 수렴성을 갖지만, 두 경우 모두 $n$제곱근의 극한은 1이다. 즉 다항식 수준의 차이는 이 판정법으로 검출하지 못한다.

## 6. Example — Root Test [BOARD]

Consider

$$\sum_{n=1}^{\infty}\left(\frac{2n+1}{3n+1}\right)^n.$$

Let $a_n=((2n+1)/(3n+1))^n$. We have

$$\sqrt[n]{|a_n|}=\frac{2n+1}{3n+1}.$$

The sequence on the right converges to $2/3$, so

$$\limsup_{n\to\infty}\sqrt[n]{|a_n|}=\frac23<1.$$

Thus the series converges absolutely by the Root Test.

---

## 7. Theorem — Ratio Test [BOARD]

Consider the series $\sum_{n=1}^{\infty}a_n$. Assume that there exists $N_0\in\mathbb N$ such that $a_n\ne0$ for every $n\ge N_0$.

**(a)** If

$$\boxed{\limsup_{n\to\infty}\left|\frac{a_{n+1}}{a_n}\right|<1,}$$

then the series converges absolutely.

**(b)** If there exists $N\ge N_0$ such that for every $n\ge N$,

$$\boxed{\left|\frac{a_{n+1}}{a_n}\right|\ge1,}$$

then the series diverges.

> [!important] Exact board formulation
> The divergence condition is an **eventual inequality** $\ge1$, not merely a limsup greater than 1. The familiar statement involving an ordinary ratio limit $L>1$ follows from this condition, but must not be confused with a limsup-only condition.

### Proof of (a) [BOARD PROOF]

Let

$$L:=\limsup_{n\to\infty}\left|\frac{a_{n+1}}{a_n}\right|<1.$$

Choose $q$ such that $L<q<1$. There exists $N\ge N_0$ such that, for every $n\ge N$,

$$\left|\frac{a_{n+1}}{a_n}\right|<q.$$

Therefore $|a_{n+1}|\le q|a_n|$. Iterating the inequality, for every $k\ge1$,

$$|a_{N+k}|\le q^k|a_N|.$$

The geometric series $\sum_{k=1}^{\infty}q^k$ converges. For each $M>N$,

$$\begin{aligned}
\sum_{n=1}^{M}|a_n|
&=\sum_{n=1}^{N}|a_n|+\sum_{k=1}^{M-N}|a_{N+k}|\\
&\le\sum_{n=1}^{N}|a_n|+|a_N|\sum_{k=1}^{M-N}q^k\\
&\le\sum_{n=1}^{N}|a_n|+|a_N|\sum_{k=1}^{\infty}q^k.
\end{aligned}$$

The partial sums of $\sum |a_n|$ are nondecreasing and bounded above. Hence they converge by the Monotone Convergence Theorem (equivalently, one can apply the Comparison Test to the tail). Therefore the original series converges absolutely. $\square$

> [!note] Editorial clarification
> The board writes the corresponding estimate with infinite sums. The finite-partial-sum formulation above makes explicit why the estimate establishes convergence rather than presupposing it.

### Proof of (b) [BOARD PROOF]

By the hypothesis, for every $n\ge N$,

$$|a_{n+1}|\ge|a_n|.$$

Since $|a_N|\ne0$, we have

$$|a_n|\ge|a_N|>0\qquad(n\ge N).$$

Hence $(a_n)$ does not converge to zero. Therefore the series diverges. $\square$

> [!note] 해설 — Ratio Test의 핵심
> Root Test는 일반항 전체의 지수적 크기를 추출하고, Ratio Test는 인접한 두 항 사이의 축소율을 제어한다. 후자의 경우 $|a_{n+1}|\le q|a_n|$를 반복하여 geometric upper bound를 만들어 낸다.

> [!note] [SUPPLEMENT] Ordinary limit version
> If $L=\lim |a_{n+1}/a_n|$ exists, then $L<1$ implies absolute convergence and $L>1$ implies divergence. When $L=1$, no general conclusion follows from the value alone. In particular, the board's separate eventual-$\ge1$ condition may still settle a particular series. A sufficient divergence condition in liminf language is $\liminf |a_{n+1}/a_n|>1$.

## 8. Examples — Ratio Test [BOARD]

### (a) Convergence of $\sum n/2^n$

Consider $a_n=n/2^n$. Then

$$\left|\frac{a_{n+1}}{a_n}\right|=\frac{n+1}{2n}\longrightarrow\frac12.$$

Hence the series converges absolutely by the Ratio Test.

> [!note] 해설
> Tutorial 8, 1(e)와 동일한 급수다. 오늘 판서는 수렴성 판정에 초점을 맞추며, 정확한 합 $2$는 Tutorial 8에서 유한 부분합을 이용해 얻었던 별도의 결과다.

### (b) Divergence of $\sum n!/3^n$

Let $a_n=n!/3^n$. Then

$$\left|\frac{a_{n+1}}{a_n}\right|=\frac{n+1}{3}.$$

For every $n\ge2$, this ratio is at least 1. Hence the series diverges by part (b) of the Ratio Test.

---

## 9. Definition — Power series [BOARD]

Let $(a_n)_{n\ge1}$ be a sequence. The series

$$\boxed{\sum_{n=1}^{\infty}a_n x^n}$$

is called a **power series**.

> [!note] 해설
> 이전 급수와 달리 $x$가 변수이므로, 같은 coefficient sequence $(a_n)$이라도 $x$의 값에 따라 수렴성이 달라진다. 여기서는 판서와 같이 $n=1$부터 시작하며 중심은 $0$이다. 일반적인 $n=0$ 시작 정의에서는 상수항이 추가되지만 수렴 여부는 바뀌지 않는다.

## 10. Definition and Theorem — Cauchy–Hadamard Theorem [BOARD]

Let

$$\alpha=\limsup_{n\to\infty}\sqrt[n]{|a_n|}.$$

Define

$$\boxed{
R:=\begin{cases}
+\infty,&\alpha=0,\\
1/\alpha,&0<\alpha<+\infty,\\
0,&\alpha=+\infty.
\end{cases}}$$

The power series $\sum_{n=1}^{\infty}a_nx^n$ converges absolutely for $|x|<R$ and diverges for $|x|>R$.

The number $R$ is called the **radius of convergence** of the power series.

### Proof [BOARD PROOF]

For $x=0$, every summand is zero, so the power series converges absolutely. Assume henceforth that $x\ne0$ and let $b_n=\sqrt[n]{|a_n|}$.

**Case 1.** Suppose $(b_n)$ is not bounded above. Then $\alpha=+\infty$ and $R=0$.

For every $N\in\mathbb N$, there exists $n\ge N$ such that

$$b_n>\frac1{|x|}.$$

For such an index,

$$|a_nx^n|=|x|^n|a_n|=|x|^nb_n^n>1.$$

Therefore the sequence $(a_nx^n)$ does not converge to zero, and the power series diverges.

**Case 2.** Suppose $(b_n)$ is bounded above and $\alpha=0$. Then $R=+\infty$. We have

$$\limsup_{n\to\infty}\sqrt[n]{|a_nx^n|}=|x|\limsup_{n\to\infty}b_n=0<1.$$

By the Root Test, the series converges absolutely for every $x$.

**Case 3.** Suppose $0<\alpha<+\infty$. Then $R=1/\alpha$. Since

$$\limsup_{n\to\infty}\sqrt[n]{|a_nx^n|}=|x|\alpha,$$

if $|x|<R$, then $|x|\alpha<1$, and the series converges absolutely by the Root Test. If $|x|>R$, then $|x|\alpha>1$, and the series diverges by the Root Test. $\square$

> [!warning] Editorial correction — sign in the unbounded case
> The threshold on the 14:21/14:23 board appears as $1/x$. For arbitrary nonzero real $x$, the proof needs $1/|x|$, as used above. The $x=0$ case is explicitly separated here to complete the theorem, including $R=0$.

> [!note] 해설 — 왜 반지름이 역수인가?
> Root Test의 경계값은 1이다. 일반항의 $n$제곱근을 취하면 $x^n$이 $|x|$로 바뀌므로, 전체 급수의 지수적 규모는 $|x|\alpha$이다. 수렴의 충분조건 $|x|\alpha<1$을 풀면 $|x|<1/\alpha$가 된다. Radius of convergence는 독립적인 새 계산법이라기보다 Root Test를 변수에 적용한 결과다.

> [!important] [SUPPLEMENT] Boundary points
> For $0<R<\infty$, the theorem makes no general assertion when $|x|=R$. In the real case, test $x=R$ and $x=-R$ separately. For $R=0$, $x=0$ still gives an absolutely convergent series.

## 11. Example — Radius of convergence [BOARD]

Consider the power series

$$\sum_{n=1}^{\infty}\frac{x^n}{2^n}.$$

The coefficients are $a_n=1/2^n$, so

$$\alpha=\limsup_{n\to\infty}\sqrt[n]{\frac1{2^n}}=\frac12.$$

Thus

$$\boxed{R=\frac1\alpha=2.}$$

The series converges absolutely for $|x|<2$ and diverges for $|x|>2$.

> [!warning] Editorial correction — final photographed example
> The 14:26 photograph appears to say $R=\alpha$, but the preceding theorem and the stated conditions $|x|<2$ and $|x|>2$ require $R=1/\alpha=2$. The corrected formula is used here.

> [!note] [SUPPLEMENT] Endpoint check
> At $x=2$, the terms are all $1$; at $x=-2$, the terms are $(-1)^n$. Both fail the necessary condition for convergence. Thus for real $x$ the exact interval of convergence is $(-2,2)$. The endpoint calculation is not shown on the final photographed board.

---

# Conceptual synthesis [SUPPLEMENT]

The three main results in today's lecture share a single mechanism: comparison with geometric series.

| Result | Main observation | Consequence |
|---|---|---|
| Factorial series | $n!\ge2^{n-1}$ | Geometric upper bound |
| Root Test | $\sqrt[n]{|a_n|}<q<1$ eventually | $|a_n|<q^n$ |
| Ratio Test | $|a_{n+1}/a_n|<q<1$ eventually | $|a_{N+k}|\le|a_N|q^k$ |
| Cauchy–Hadamard | $\sqrt[n]{|a_nx^n|}=|x|\sqrt[n]{|a_n|}$ | Radius $R=1/\alpha$ with extended cases |

The corresponding divergence arguments establish that the general term cannot tend to zero.

## Quantifier distinction [SUPPLEMENT]

For a nonnegative sequence $(c_n)$ with $\limsup c_n<q$, there exists $N$ such that **every** $n\ge N$ satisfies $c_n<q$.

For $\limsup c_n>1$, **for every** $N$ there exists an $n\ge N$ with $c_n>1$.

This distinction explains why a limsup is sufficient for the divergence part of the Root Test but a limsup of the ratios greater than 1 is not sufficient for the Ratio Test's divergence conclusion.

## Independent proof practice [SUPPLEMENT]

The propositions are listed without proof hints for independent revision.

1. Prove convergence of $\sum_{n=0}^{\infty}1/n!$.
2. Prove that $\lim_{n\to\infty}(1+1/n)^n=e$ using the series definition of $e$.
3. Prove the Root Test, including both convergence and divergence.
4. Verify that $\lim_{n\to\infty}n^{1/n}=1$ and explain why the Root Test gives no conclusion for $\sum1/n$ or $\sum1/n^2$.
5. Prove the Ratio Test in the form stated on the board.
6. State and prove the Cauchy–Hadamard Theorem.

## Scope and verification

- This note covers the supplied 1 December photographs only; the 25 November opening of the number $e$ is not repeated as a separate review section.
- The general Root Test and Ratio Test are now photographed lecture material, not merely Tutorial 8 supplementary tools.
- The proof of monotonicity of $u_n$, finite-partial-sum detail in the Ratio Test, and endpoint analysis are identified as editorial supplements or clarifications.
- Apparent board slips in the geometric prefactor, the threshold for negative $x$, and the final radius formula are explicitly corrected.
- The heading numerals are transcribed as II-6 and II-7 as they appear in these photographs; previous reconstructed notes used editorial III numbering for Series.
