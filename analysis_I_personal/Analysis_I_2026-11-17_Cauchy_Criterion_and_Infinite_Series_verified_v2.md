---
title: "Analysis I — Cauchy Criterion and Infinite Series"
date: 2026-11-17
course: Analysis I
lecture: "Cauchy Sequences (continued); III-1 Definition; III-2 Convergence Tests"
tags:
  - mathematics/analysis
  - analysis-I
  - cauchy-sequences
  - cauchy-criterion
  - bolzano-weierstrass
  - series
  - partial-sums
  - harmonic-series
  - nonnegative-series
  - lecture-notes
status: "Reconstructed from all 9 supplied board photographs; repeated material merged; supplements explicitly separated"
---

# Analysis I — Lecture Notes (17 November 2026)

> [!abstract] Scope and source convention
> These notes reconstruct the photographed lecture of **17 November 2026** (13:16–14:29), using `1000076353.jpg`–`1000076361.jpg`. They follow the previous lecture-note format: English mathematical statements and proofs, followed by Korean explanations of definitions, quantifiers, and logical dependencies.
>
> - **[BOARD]** — A definition, theorem, remark, or calculation visible in the photographs.
> - **[BOARD PROOF]** — A proof whose essential argument is visible on the board; abbreviated English and notation are standardized.
> - **[EXERCISE]** — A task explicitly marked as an exercise on the board.
> - **[REVIEW]** — A previously established result used in this lecture.
> - **[SUPPLEMENT]** — An additional explanation, justification, or alternative proof, not attributed to the lecturer.
> - **[EDITORIAL NOTE]** — A clarification of a photographed shorthand, index, or ordering issue.
>
> The photographs do not establish the contents of unrecorded oral explanations. Repeated material is merged. The proposition for nonnegative series appears before the completed harmonic-series proof in one photograph, and is fully proved in the final photographs; the exposition below follows that logical dependency.

> [!warning] Notation
> - $\mathbb N=\{1,2,3,\ldots\}$; all sequences are real unless stated otherwise.
> - $(a_n)$ denotes a sequence of terms; $(s_n)$ denotes its sequence of partial sums.
> - A convergent sequence or series has a **finite real** limit. Divergence to $+\infty$ or $-\infty$ is not convergence in $\mathbb R$.
> - The board uses $s_i$, $s_j$, $b_k$, and occasionally $n,m$ as indices. These notes retain this notation where useful and normalize dummy indices in sums.
> - “Increasing” means nondecreasing unless “strictly increasing” is specified.

## Lecture map

1. Every Cauchy sequence of real numbers converges: proof using boundedness, Bolzano–Weierstrass, and the triangle inequality.
2. Cauchy Criterion for real sequences: equivalence of convergence and the Cauchy property.
3. Chapter III, §III-1: finite sums, sequences of partial sums, infinite series, convergence and sum.
4. Examples: $\sum(-1)^n$ and $\sum 2^{-n}$.
5. §III-2: convergence of a series implies that its terms tend to zero; the converse fails.
6. Cauchy Criterion for Series: both directions of the proof.
7. Divergence of a series to $+\infty$ or $-\infty$.
8. Nonnegative series: convergence iff the partial sums are bounded above.
9. Divergence of the harmonic series to $+\infty$.

---

# I. Cauchy Sequences — Completion

**Photograph:** `1000076353.jpg` (13:16).

## 1. Prerequisites [REVIEW]

### Definition — Cauchy sequence

A real sequence $(a_n)$ is called a **Cauchy sequence** if

$$\boxed{\forall\varepsilon>0\;\exists N\in\mathbb N\;\forall m,n\ge N:\quad |a_n-a_m|<\varepsilon.}$$

In words, for every positive tolerance, all sufficiently late terms are pairwise close.

The following results were already established or are invoked on today's board:

- Every convergent real sequence is Cauchy.
- Every Cauchy sequence is bounded.
- **Bolzano–Weierstrass Theorem:** Every bounded real sequence has a convergent subsequence.
- **Triangle inequality:** $|x+y|\le |x|+|y|$.

> [!note] 해설 — Cauchy와 convergence의 차이
> 수렴의 정의는 이미 후보 극한 $a$가 주어져 있을 때 $|a_n-a|$를 제어한다. 반면 Cauchy 조건은 극한을 알지 못하더라도 $|a_n-a_m|$만 제어한다. 두 정의가 실수에서 동치라는 사실은 단순한 정의의 재표현이 아니라 실수의 완비성(completeness)에 의존하는 정리이다.

## 2. Theorem — Every Cauchy sequence is convergent [BOARD PROOF]

### Statement

Every Cauchy sequence of real numbers is convergent.

### Proof

Let $(a_n)_{n\in\mathbb N}$ be a Cauchy sequence. We have already shown that $(a_n)$ is bounded.

By the Bolzano–Weierstrass Theorem, there exists a subsequence

$$b_k=a_{n_k},$$

where $(n_k)$ is a strictly increasing sequence of natural numbers, such that

$$\lim_{k\to\infty}b_k=a\in\mathbb R.$$

We will show that

$$\lim_{n\to\infty}a_n=a.$$

Let $\varepsilon>0$. By the Cauchy condition, there exists $N\in\mathbb N$ such that

$$|a_n-a_m|<\frac{\varepsilon}{2}\qquad\text{for all }m,n\ge N.$$

Since $(b_k)$ converges to $a$, there exists $K\in\mathbb N$ such that

$$|b_k-a|<\frac{\varepsilon}{2}\qquad\text{for every }k\ge K.$$

Fix

$$k=\max\{K,N\}.$$

Since $(n_k)$ is strictly increasing in $\mathbb N$, we have $n_k\ge k\ge N$. Also $k\ge K$. Hence, for every $n\ge N$, the triangle inequality gives

$$\begin{aligned}
|a_n-a|&=|(a_n-a_{n_k})+(a_{n_k}-a)|\\
&\le |a_n-a_{n_k}|+|a_{n_k}-a|\\
&<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon.
\end{aligned}$$

Thus $(a_n)$ converges, and $\lim_{n\to\infty}a_n=a$. $\square$

> [!note] 해설 — 왜 부분수열을 사용하는가?
> Cauchy 조건만으로는 극한 후보의 값이 주어지지 않는다. 먼저 유계성과 Bolzano–Weierstrass를 사용하여 실제로 수렴하는 부분수열을 얻고, 그 극한을 원래 수열의 극한 후보로 삼는다. 이후 Cauchy 조건은 원래 수열의 충분히 뒤쪽 항을 선택한 부분수열 항에 가깝게 만들고, 부분수열의 수렴은 그 항을 극한에 가깝게 만든다. 삼각부등식이 두 거리의 합을 제어한다.

> [!important] Index bookkeeping
> - $n$은 원래 수열의 임의의 인덱스이며 $n\ge N$이다.
> - $k$는 부분수열의 인덱스이며 한 번 고정한다.
> - $k\ge K$이므로 $|a_{n_k}-a|<\varepsilon/2$이다.
> - $n_k\ge k\ge N$이므로 Cauchy 조건을 $a_n$과 $a_{n_k}$에 적용할 수 있다.
> - $N$은 $\varepsilon$에 따라 정해지지만, 그 뒤 모든 $n\ge N$에 대해 같은 논증이 성립한다.
>
> 단순히 $k\ge N$이라고만 적는 것보다 $n_k\ge k\ge N$을 명시하면 서로 다른 인덱스 체계가 정확히 연결된다.

## 3. Theorem — Cauchy Criterion [BOARD]

A sequence $(a_n)$ of real numbers converges if and only if it is a Cauchy sequence.

$$\boxed{(a_n)\text{ converges}\iff(a_n)\text{ is Cauchy}.}$$

### Proof [BOARD PROOF]

We have previously shown that every convergent sequence is a Cauchy sequence. We have just shown the converse. Therefore the equivalence holds. $\square$

> [!important] 해설 — 실제로 무엇을 사용할 수 있는가?
> 극한값을 모르더라도 Cauchy 조건을 직접 증명하면 실수 수열의 수렴을 결론 내릴 수 있다. 반대로 Cauchy 조건을 만족하지 않음을 보이면 수열이 수렴하지 않는다는 사실을 얻는다. 다만 이 정리는 실수 수열에 관한 것이다.

---

# Chapter III — Series

# III-1. Definition

**Photographs:** `1000076354.jpg` (13:28), `1000076355.jpg` (13:49, upper board).

## 4. Definition — Finite sums [BOARD]

Given a sequence $(a_n)$ and $p,q\in\mathbb N$ with $p\le q$, we denote

$$\boxed{\sum_{n=p}^{q}a_n=a_p+a_{p+1}+\cdots+a_q.}$$

## 5. Definition — Sequence of partial sums [BOARD]

Let $(a_n)$ be a sequence. Define

$$s_1=\sum_{n=1}^{1}a_n=a_1,$$

$$s_2=\sum_{n=1}^{2}a_n=a_1+a_2,$$

and, in general,

$$\boxed{s_i=\sum_{n=1}^{i}a_n.}$$

The sequence $(s_i)_{i\in\mathbb N}$ is called the **sequence of partial sums**.

## 6. Definition — Infinite series, convergence, and sum [BOARD]

The formal expression $a_1+a_2+\cdots$ is denoted by

$$\sum_{n=1}^{\infty}a_n$$

and is called an **(infinite) series**.

The series $\sum_{n=1}^{\infty}a_n$ converges if the sequence of partial sums $(s_i)$ converges. If $(s_i)$ diverges, the series diverges.

$$\boxed{\sum_{n=1}^{\infty}a_n\text{ converges}\iff(s_i)\text{ converges}.}$$

If $(s_i)$ converges and

$$s=\lim_{i\to\infty}s_i\in\mathbb R,$$

we call $s$ the **sum of the series** and write

$$\boxed{\sum_{n=1}^{\infty}a_n=s=\lim_{i\to\infty}\sum_{n=1}^{i}a_n.}$$

### Remark [BOARD]

The notation $\sum_{n=1}^{\infty}a_n$ denotes the series, whether it converges or not, and its sum (a real number) when it converges.

> [!note] 해설 — 세 대상을 구분하기
> 1. $a_n$: 원래 수열의 $n$번째 항.
> 2. $s_n=a_1+\cdots+a_n$: 유한합으로 정의된 부분합의 $n$번째 항.
> 3. $\sum_{n=1}^{\infty}a_n$: 무한급수라는 형식적 표현이며, 수렴하면 부분합 수열의 극한을 나타낸다.
>
> 급수의 수렴 여부는 $(a_n)$ 자체가 아니라 $(s_n)$의 수렴 여부로 결정된다. 이 구분이 이번 장 전체의 출발점이다.

## 7. Example 1 — A divergent series [BOARD]

Consider

$$\sum_{n=1}^{\infty}(-1)^n.$$

Its partial sums are

$$s_1=-1,\quad s_2=0,\quad s_3=-1,\quad s_4=0,\ldots$$

The sequence of partial sums diverges. Hence the series diverges.

> [!note] 해설
> 짝수 부분합은 $0$이고 홀수 부분합은 $-1$이다. 서로 다른 두 부분수열 극한이 있으므로 $(s_n)$은 수렴하지 않는다. 따라서 급수도 발산한다. 이 급수는 $+\infty$나 $-\infty$로 발산하는 것이 아니라 진동한다.

## 8. Example 2 — A convergent geometric series [BOARD]

Consider

$$\sum_{n=1}^{\infty}\frac{1}{2^n}.$$

The first partial sums are

$$s_1=\frac12,\quad s_2=\frac34,\quad s_3=\frac78,\quad s_4=\frac{15}{16},\ldots$$

In general,

$$\boxed{s_i=\frac{2^i-1}{2^i}=1-\frac1{2^i}.}$$

The board labels the verification of this formula as an **exercise by induction [EXERCISE]**.

Since $2^{-i}\to0$,

$$\lim_{i\to\infty}s_i=\lim_{i\to\infty}\left(1-\frac1{2^i}\right)=1.$$

Thus the sequence of partial sums converges, and

$$\boxed{\sum_{n=1}^{\infty}\frac1{2^n}=1.}$$

> [!note] 해설
> 급수의 합을 계산할 때 먼저 유한합의 공식을 구하고, 그 뒤에 극한을 취했다. 무한히 많은 항을 실제로 더하는 연산을 별도로 가정하지 않는다.

> [!tip] [SUPPLEMENT] Justification of $2^{-i}\to0$
> Bernoulli's inequality gives $2^i=(1+1)^i\ge 1+i$, so $0<2^{-i}\le 1/(1+i)\to0$. The Sandwich Theorem therefore gives the limit used above. This justification is supplementary; the photographed example states the limit calculation.

---

# III-2. Convergence Tests

## 9. Proposition — A necessary condition for convergence [BOARD PROOF]

**Photograph:** `1000076355.jpg` (13:49, lower board).

### Statement

If the series $\sum_{n=1}^{\infty}a_n$ converges, then the sequence $(a_n)$ converges and

$$\boxed{\lim_{n\to\infty}a_n=0.}$$

### Proof

Let

$$s_i=\sum_{n=1}^{i}a_n$$

be the sequence of partial sums. Assume that the series converges, so that $(s_i)$ converges.

We have

$$a_{n+1}=s_{n+1}-s_n.$$

Since $(s_i)$ converges, it is a Cauchy sequence. Given $\varepsilon>0$, there exists $N\in\mathbb N$ such that

$$|s_m-s_k|<\varepsilon\qquad\text{for all }m,k\ge N.$$

For every $n\ge N+1$, both $n\ge N$ and $n-1\ge N$. Therefore

$$|a_n|=|s_n-s_{n-1}|<\varepsilon.$$

This is precisely the definition of $a_n\to0$. $\square$

> [!note] 해설 — 왜 $N+1$인가?
> $a_n$을 부분합의 차이 $s_n-s_{n-1}$로 나타냈으므로 Cauchy 조건을 적용하려면 두 인덱스 $n,n-1$이 모두 $N$ 이상이어야 한다. $n\ge N+1$을 선택하면 이 조건이 자동으로 만족된다.

### Alternative argument [SUPPLEMENT]

If $s_n\to s$, then $s_{n-1}\to s$ as $n\to\infty$ (ignoring the first term if necessary). By the difference rule,

$$a_n=s_n-s_{n-1}\to s-s=0.$$

This is a shorter proof using arithmetic of limits. The photographed proof instead uses the Cauchy condition.

## 10. Remark — The converse is false [BOARD]

**Photograph:** `1000076356.jpg` (14:02, upper board).

If $(a_n)$ converges and $\lim_{n\to\infty}a_n=0$, it is **not necessarily true** that the series $\sum_{n=1}^{\infty}a_n$ converges.

The lecturer announces the harmonic series as a counterexample:

$$\lim_{n\to\infty}\frac1n=0,\qquad \sum_{n=1}^{\infty}\frac1n\text{ diverges}.$$

Its divergence is proved later in this lecture.

> [!important] Necessary versus sufficient
> $$\sum a_n\text{ converges}\Longrightarrow a_n\to0.$$
> The converse is false.
>
> **[SUPPLEMENT]** The contrapositive gives a useful divergence test: if $(a_n)$ does not converge to zero, then $\sum a_n$ diverges. If $a_n\to0$, this test alone gives no conclusion.
>
> 항이 $0$에 가까워지는 속도와 누적되는 합의 크기는 서로 다른 정보이다.

## 11. Theorem — Cauchy Criterion for Series [BOARD PROOF]

**Photographs:** `1000076356.jpg` (14:02, lower board), `1000076357.jpg` (14:14, upper board), `1000076359.jpg` (14:22, upper board).

### Statement

Let $(a_n)$ be a sequence of real numbers. The series $\sum_{n=1}^{\infty}a_n$ converges if and only if

$$\boxed{\forall\varepsilon>0\;\exists N\in\mathbb N\;\forall q\ge p\ge N:\quad \left|\sum_{n=p}^{q}a_n\right|<\varepsilon.}$$

Here $p,q$ are natural numbers. In particular, the condition includes the case $p=q$.

### Proof

Put

$$s_i=\sum_{n=1}^{i}a_n.$$

By the definition of convergence of a series and the Cauchy Criterion for real sequences,

$$\sum_{n=1}^{\infty}a_n\text{ converges}\iff(s_i)\text{ converges}\iff(s_i)\text{ is Cauchy}.$$

It remains to show that the condition in the theorem is equivalent to $(s_i)$ being Cauchy.

### Forward implication $(\Rightarrow)$

Assume the series converges, so $(s_i)$ is Cauchy. Let $\varepsilon>0$. There exists $K\in\mathbb N$ such that

$$|s_i-s_j|<\varepsilon\qquad\text{for all }i,j\ge K.$$

Set $N=K+1$. For $q\ge p\ge N$, we have $q\ge K$ and $p-1\ge K$. Consequently,

$$\boxed{\left|\sum_{n=p}^{q}a_n\right|=|s_q-s_{p-1}|<\varepsilon.}$$

This proves the forward implication.

### Reverse implication $(\Leftarrow)$

Assume the condition in the theorem holds. Let $\varepsilon>0$, and choose $N$ as in that condition. Let $i,j\ge N$.

If $i=j$, then $|s_i-s_j|=0<\varepsilon$.

If $i>j$, then $i\ge j+1\ge N$, so

$$|s_i-s_j|=\left|\sum_{n=j+1}^{i}a_n\right|<\varepsilon.$$

If $i<j$, interchange $i$ and $j$ and use $|s_i-s_j|=|s_j-s_i|$.

Thus $(s_i)$ is Cauchy. By the Cauchy Criterion for real sequences, $(s_i)$ converges. Hence the series converges. $\square$

> [!note] [EDITORIAL NOTE] Symmetry and indices
> The board explicitly considers equality and the case $i>j$. The case $i<j$ is covered by symmetry of absolute value and is written out here for clarity. The forward direction uses $N=K+1$ precisely to ensure that the index $p-1$ is within the Cauchy range.

> [!important] 해설 — 부분합의 차이와 꼬리 합
> $$s_q-s_{p-1}=a_p+a_{p+1}+\cdots+a_q.$$
> Cauchy Criterion for Series는 완전히 새로운 정리가 아니라, 부분합 수열의 Cauchy 조건을 원래 급수의 유한한 꼬리 합(tail sum)으로 표현한 결과이다.
>
> 중요한 것은 하나의 $N$이 모든 $q\ge p\ge N$에 대해 작동해야 한다는 점이다. $p$만 충분히 크면 꼬리 합의 길이 $q-p+1$이 아무리 길어져도 절댓값이 $\varepsilon$보다 작아야 한다.

### [SUPPLEMENT] Negating the criterion

To show that a series does not converge, it suffices to exhibit

$$\boxed{\exists\varepsilon_0>0\;\forall N\in\mathbb N\;\exists q\ge p\ge N:\quad \left|\sum_{n=p}^{q}a_n\right|\ge\varepsilon_0.}$$

This is the logical negation of the Cauchy criterion for series.

> [!note] 해설
> 발산을 보일 때는 모든 꼬리 합이 크다고 증명할 필요가 없다. 임의의 $N$ 뒤에서 일정한 양 $\varepsilon_0$ 이상인 꼬리 합을 하나씩 찾아내면 된다. 다음 harmonic series 증명에서 이 조건이 직접 사용된다.

## 12. Definition — Divergence of a series to infinity [BOARD]

**Photographs:** `1000076357.jpg` (14:14), `1000076359.jpg` (14:22).

Let $(a_n)$ be a sequence, and put $s_i=\sum_{n=1}^{i}a_n$.

If $\lim_{i\to\infty}s_i=+\infty$, we say that the series diverges to plus infinity and write

$$\boxed{\sum_{n=1}^{\infty}a_n=+\infty.}$$

If $\lim_{i\to\infty}s_i=-\infty$, we say that the series diverges to minus infinity and write

$$\boxed{\sum_{n=1}^{\infty}a_n=-\infty.}$$

> [!note] 해설
> 급수의 발산은 반드시 무한대로 발산하는 것을 뜻하지 않는다. 예를 들어 $\sum(-1)^n$의 부분합은 진동한다. 다만 다음 명제에서 항이 모두 음이 아닌 경우에는 진동이 불가능하다.

## 13. Proposition — Series with nonnegative terms [BOARD PROOF]

**Photographs:** `1000076358.jpg` (14:16, statement), `1000076360.jpg` (14:27), `1000076361.jpg` (14:29, completed proof).

### Statement

Assume that $(a_n)$ is a real sequence with

$$a_n\ge0\qquad\text{for every }n\in\mathbb N.$$

Then the series $\sum_{n=1}^{\infty}a_n$ either converges to a real number or diverges to $+\infty$.

Furthermore, it converges if and only if its sequence of partial sums is bounded above:

$$\boxed{\sum_{n=1}^{\infty}a_n\text{ converges}\iff(s_i)\text{ is bounded above}.}$$

### Proof

Let

$$s_i=\sum_{n=1}^{i}a_n.$$

We have

$$s_{i+1}-s_i=a_{i+1}\ge0.$$

Hence $(s_i)$ is increasing (nondecreasing).

If $(s_i)$ is bounded above, then by the Monotone Convergence Theorem it converges. Thus the series converges.

If $(s_i)$ is not bounded above, then, since it is increasing,

$$\lim_{i\to\infty}s_i=+\infty.$$

Hence the series diverges to plus infinity. These two cases establish the statement and the equivalence. $\square$

> [!note] [EDITORIAL NOTE]
> The earlier photograph at 14:16 says that the partial sums are “bounded.” The completed board at 14:29 specifies “bounded above.” They are equivalent in this setting, since $s_i\ge0$ for all $i$. The more precise formulation is used above.

> [!note] 해설 — 기존 정리의 재사용
> 음이 아닌 항을 더하면 부분합은 감소하지 않는다. 그러므로 급수의 수렴을 판단하는 문제는 부분합에 공통 상계가 존재하는지의 문제로 환원된다.
>
> $a_n\ge0$이라는 가정은 필수이다. 부호가 바뀌는 일반 급수에서는 부분합 수열이 단조일 필요가 없으므로, 부분합의 유계성만으로 수렴을 보장할 수 없다. 앞의 $\sum(-1)^n$이 바로 반례이다.

### [SUPPLEMENT] Why increasing and unbounded above implies divergence to $+\infty$

Let $M\in\mathbb R$ be arbitrary. Since $(s_i)$ is unbounded above, there exists $N\in\mathbb N$ such that $s_N>M$. By monotonicity,

$$s_i\ge s_N>M\qquad\text{for every }i\ge N.$$

This is the definition of $s_i\to+\infty$.

## 14. Proposition — Divergence of the harmonic series [BOARD PROOF]

**Photographs:** `1000076357.jpg` (14:14, start of proof), `1000076359.jpg` (14:22, completed proof).

### Statement

$$\boxed{\sum_{n=1}^{\infty}\frac1n=+\infty.}$$

The series $1+\frac12+\frac13+\cdots$ is called the **harmonic series**.

### Proof

For every $N\in\mathbb N$, we have

$$\begin{aligned}
\sum_{n=N+1}^{2N}\frac1n
&\ge\sum_{n=N+1}^{2N}\frac1{2N}\\
&=N\cdot\frac1{2N}\\
&=\frac12.
\end{aligned}$$

Taking $\varepsilon=\frac12$, the Cauchy Criterion for Series fails: for every $N\in\mathbb N$, the indices $p=N+1$ and $q=2N$ satisfy $q\ge p\ge N$, and

$$\left|\sum_{n=p}^{q}\frac1n\right|=\sum_{n=N+1}^{2N}\frac1n\ge\frac12.$$

Thus the series does not converge. Since all its terms are nonnegative, the preceding proposition implies that the series diverges to $+\infty$. $\square$

> [!important] 해설 — 왜 $N+1$부터 $2N$까지인가?
> 이 구간에는 정확히 $N$개의 항이 있다. 각 항의 값은 $1/(2N)$ 이상이다. 각 항은 작아지지만 항의 개수가 동시에 늘어나므로 이 꼬리 합의 크기는 적어도 $1/2$로 유지된다.
>
> $$\underbrace{N}_{\text{number of terms}}\cdot\underbrace{\frac1{2N}}_{\text{lower bound of each term}}=\frac12.$$
>
> Cauchy criterion이 요구하는 것은 단지 개별 항이 작은 것이 아니라, 충분히 뒤쪽에 있는 임의의 유한 꼬리 합 전체가 작아지는 것이다. 이 예에서는 그 요구가 실패한다.

> [!note] 두 결론을 구별하기
> Cauchy criterion의 실패는 먼저 **유한한 실수로 수렴하지 않는다**는 결론을 준다. 여기에 모든 항이 음이 아니라는 사실을 결합해야 **$+\infty$로 발산한다**는 더 강한 결론을 얻을 수 있다. 이 마지막 연결은 판서에도 명시되어 있다.

---
# IV. Conceptual Summary and Exam Use [SUPPLEMENT]

## 15. Three closely related conditions

| Concept                          | Condition                                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Convergence of a sequence to $a$ | $\forall\varepsilon>0\;\exists N\in\mathbb N\;\forall n\ge N:\ \lvert a_n-a\rvert<\varepsilon$                            |
| Cauchy sequence                  | $\forall\varepsilon>0\;\exists N\in\mathbb N\;\forall m,n\ge N:\ \lvert a_n-a_m\rvert<\varepsilon$                        |
| Cauchy criterion for a series    | $\forall\varepsilon>0\;\exists N\in\mathbb N\;\forall q\ge p\ge N:\ \left\lvert\sum_{n=p}^{q}a_n\right\rvert<\varepsilon$ |

The first condition uses a specified limit, the second compares pairs of terms, and the third compares partial sums through the tail of a series.

## 16. Logical dependencies

**Sequences:**

$$\begin{gathered}
\text{Cauchy sequence}\\
\Downarrow\\
\text{Bounded sequence}\\
\Downarrow\quad\text{(Bolzano–Weierstrass)}\\
\text{A convergent subsequence exists}.
\end{gathered}$$

The existence of a convergent subsequence alone does not guarantee convergence of the original sequence. Combining that subsequence with the original **Cauchy condition** does guarantee it, as shown in Section 2.

**Series:**

$$\begin{aligned}
\sum_{n=1}^{\infty}a_n\text{ converges}
&\iff(s_n)\text{ converges}\\
&\iff(s_n)\text{ is Cauchy}\\
&\iff\text{the Cauchy criterion for series holds}.
\end{aligned}$$

Each of these conditions implies $a_n\to0$. The latter condition alone does not imply any of them.

**Nonnegative series:** If $a_n\ge0$ for every $n$, then

$$\sum_{n=1}^{\infty}a_n\text{ converges}\iff(s_n)\text{ is bounded above}.$$

In the remaining case, $s_n\to+\infty$.

## 17. Short English justifications for exercises

These are templates for applying established results, not substitutes for the actual calculations or hypotheses required by a problem.

**To establish convergence from the Cauchy property:**

> Since $(a_n)$ is a Cauchy sequence of real numbers, it converges by the Cauchy Criterion.

**To show that a series converges using its partial sums:**

> Since the sequence of partial sums converges to $s$, the series converges and its sum is $s$.

**To show that a nonnegative series converges:**

> Since all terms are nonnegative, the sequence of partial sums is increasing. Moreover, it is bounded above by $M$. Hence it converges by the Monotone Convergence Theorem, and therefore the series converges.

**To show divergence using the necessary condition:**

> Since $(a_n)$ does not converge to zero, the series diverges by the necessary condition for convergence of a series.

**To show divergence using the Cauchy criterion:**

> For some $\varepsilon_0>0$ and every $N\in\mathbb N$, we can choose $q\ge p\ge N$ such that $\left|\sum_{n=p}^{q}a_n\right|\ge\varepsilon_0$. Thus the Cauchy criterion fails, and the series diverges.

**To strengthen divergence to divergence to plus infinity:**

> Since the series diverges and all its terms are nonnegative, it diverges to $+\infty$ by the proposition for nonnegative series.

> [!warning] Common logical gaps
> - Bounded partial sums do not imply convergence for a general series.
> - $a_n\to0$ is necessary, not sufficient, for convergence of a series.
> - A convergent subsequence does not imply convergence of the original sequence without additional hypotheses.
> - Divergence alone does not imply divergence to infinity.
> - In the Cauchy criterion, checking just $|a_n|$ or just a tail of fixed length does not establish the required bound for every $q\ge p\ge N$.

## 18. Proof statements for independent practice

These are the main photographed results. Their proof statements are collected here without hints for independent reconstruction.

1. Every Cauchy sequence of real numbers is convergent.
2. A sequence of real numbers converges if and only if it is Cauchy.
3. If $\sum_{n=1}^{\infty}a_n$ converges, then $a_n\to0$.
4. A real series $\sum_{n=1}^{\infty}a_n$ converges if and only if for every $\varepsilon>0$ there exists $N\in\mathbb N$ such that $\left|\sum_{n=p}^{q}a_n\right|<\varepsilon$ for all $q\ge p\ge N$.
5. The harmonic series diverges to $+\infty$.
6. A series of nonnegative terms converges if and only if its sequence of partial sums is bounded above; otherwise it diverges to $+\infty$.
7. **Board exercise:** Prove by induction that $\sum_{n=1}^{i}2^{-n}=(2^i-1)/2^i$ for all $i\in\mathbb N$.

---

# Source register — all nine supplied photographs

| Photograph       | Time  | Visible content                                                                                                                       | Sections  |
| ---------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| `1000076353.jpg` | 13:16 | Every Cauchy sequence converges; proof with a convergent subsequence; Cauchy Criterion                                                | 1–3       |
| `1000076354.jpg` | 13:28 | Chapter III; finite sums; partial sums; infinite series; convergence and sum                                                          | 4–6       |
| `1000076355.jpg` | 13:49 | Remark on notation; two examples; necessary condition for convergence and its Cauchy proof                                            | 6–9       |
| `1000076356.jpg` | 14:02 | Converse fails; statement of Cauchy Criterion for Series; forward implication                                                         | 10–11     |
| `1000076357.jpg` | 14:14 | Reverse implication; divergence to infinity; start of harmonic-series proof                                                           | 11–12, 14 |
| `1000076358.jpg` | 14:16 | Statement of proposition for nonnegative series                                                                                       | 13        |
| `1000076359.jpg` | 14:22 | Repeated reverse implication and infinity definitions; completed harmonic-series argument invoking the nonnegative-series proposition | 11–12, 14 |
| `1000076360.jpg` | 14:27 | Proposition for nonnegative series and its proof                                                                                      | 13        |
| `1000076361.jpg` | 14:29 | Clearer final photograph of the proposition and its completed proof                                                                   | 13        |

> [!note] Editorial decisions and limits
> All nine supplied photographs have been represented. The proof of the harmonic series is placed after the proposition about nonnegative series because its final conclusion invokes that proposition. The source register preserves the actual photographed order. Standardized indices, explicit treatment of $i<j$, and supplementary explanations have been identified rather than attributed to the lecturer. The induction exercise is preserved without a solution. No additional comparison, ratio, root, or integral tests are attributed to this lecture, since they are not present in the supplied photographs.
