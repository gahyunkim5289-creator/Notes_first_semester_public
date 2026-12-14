---
title: "Analysis I — Cauchy's Condensation Test, Operations on Series, Limit Comparison, and the Number e"
date: 2026-11-25
course: Analysis I
lecture: "III-4 Cauchy's Condensation Test; III-5 Operations; III-6 The Number e (opening)"
tags:
  - mathematics/analysis
  - analysis-I
  - infinite-series
  - cauchy-condensation-test
  - p-series
  - geometric-series
  - operations-on-series
  - triangle-inequality
  - limit-comparison-test
  - factorial
  - number-e
  - lecture-notes
status: "v2: rechecked against all eight supplied 25 November blackboard photographs; notation and editorial index expansions explicitly identified"
---
 
# Analysis I — Lecture Notes (25 November 2026)

> [!abstract] Scope and source convention
> These notes reconstruct the photographed **25 November 2026** Analysis I lecture, 13:19–14:27, using all eight supplied blackboard photographs: `1000076483.jpg`–`1000076490.jpg`. They continue the 17 and 24 November notes. English is used for definitions, theorem statements, and mathematical proofs. Korean commentary explains the logical structure and significance of each result.
>
> - **[BOARD]** — A theorem, definition, identity, example, or assertion visible in the photographs.
> - **[BOARD PROOF]** — The proof's essential mathematical argument is developed on the board. English wording may be expanded and notation standardized.
> - **[STATED]** — The photograph shows a result but no proof of it.
> - **[REVIEW]** — A preceding lecture's result recalled or written again on the board.
> - **[SUPPLEMENT]** — An optional proof, expanded justification, or explanation supplied for learning and **not claimed to have been written by the lecturer**.
> - **[EDITORIAL NOTE]** — A clarification of indices, completeness, notation, or photographic boundaries.
>
> The first two photographs reproduce the same 13:19 blackboard, and the 14:20 photographs are close and wide views of the same material. These duplicates are integrated rather than counted as separate lecture topics. The last photograph starts **III-6 The Number $e$**, states the convergence of $\sum 1/n!$, and introduces factorials. **No proof of the factorial-series theorem and no complete definition of $e$ are shown** in the supplied photographs; these are not attributed to the lecturer.

> [!warning] Conventions
> - $\mathbb N=\{1,2,3,\ldots\}$, unless $n=0$ is explicitly specified for factorial notation.
> - $\sum a_n$ stands for $\sum_{n=1}^{\infty}a_n$ where no ambiguity arises.
> - A series *converges* if its partial sums converge to a **finite** real number.
> - For a series of nonnegative terms, convergence is equivalent to its partial sums being bounded above (Monotone Convergence Theorem).
> - In the condensation test, the sum $\sum_{k=1}^{\infty}2^ka_{2^k}$ starts at $k=1$, exactly as on the photographed board. The omitted isolated term $a_1$ cannot affect convergence.
> - The comparison bounds in the limit comparison proof require $a_n,b_n>0$ and $L\in(0,\infty)$.
> - **[EDITORIAL NOTE] Section numbering:** The headings at 13:19 and 14:27 visually appear as `II-4` and `II-6`, respectively; the Operations heading at 13:47 does not clearly show a sub-section number. The notes retain `III-4`, `III-5`, and `III-6` as editorial numbering consistent with Chapter III (Series) and the preceding lecture. These numbers are not asserted to be exact transcriptions of the photographed headings.

## Lecture map — photographic order

1. **[REVIEW] Alternating Series Test** and the example $a_n=1/n$.
2. **III-4. Cauchy's Condensation Test [BOARD PROOF]** — nonnegative decreasing $(a_n)$: $\sum a_n$ converges iff $\sum 2^ka_{2^k}$ converges.
3. **Example [BOARD]** — $\sum_{n=1}^{\infty}1/n^p$ converges for integers $p\ge2$, first proving $p=2$ by condensation.
4. **III-5. Operations on Series [BOARD PROOF]** — sums and scalar multiples of convergent series.
5. **Triangle inequality for sums of series [BOARD PROOF]** — an application of the preceding operation law.
6. **Limit Comparison Test [BOARD PROOF]** — positive series with a strictly positive finite limiting ratio converge or diverge together; useful bounded-ratio remark.
7. **Example [BOARD]** — $\sum (3n+2)/(n^3+1)$ by comparison with $\sum 1/n^2$.
8. **III-6. The Number $e$ (opening) [STATED]** — $\sum_{n=1}^{\infty}1/n!$ converges; factorial notation $n!$ and $0!=1$.

---

# III-4. Cauchy's Condensation Test

## 1. Alternating Series Test — brief carry-over [REVIEW / BOARD]

At the top of the 13:19 board, the previous lecture's theorem appears again.

Let $(a_n)$ be a sequence of nonnegative real numbers such that

$$a_{n+1}\le a_n\quad\text{for every }n\in\mathbb N,\qquad \lim_{n\to\infty}a_n=0.$$

Then the alternating series

$$\boxed{\sum_{n=1}^{\infty}(-1)^{n-1}a_n\text{ converges}.}$$

The board records $a_n=1/n$ as a standard example. The photograph does **not** add a complete general proof of the Alternating Series Test; see the preceding 24 November note for the photographed proof of the alternating harmonic example.

> [!note] 해설 — 새 진도와 구분
> 화면 위쪽의 Alternating Series Test는 11월 24일 강의의 연속/상기 부분이다. 11월 25일에 본격적으로 새로 도입된 판정법은 바로 아래의 **Cauchy's Condensation Test**이다. 두 정리는 모두 단조비증가하는 비음수 수열을 다루지만, 하나는 **교대급수**, 다른 하나는 **비음수항 급수**의 수렴성을 판정한다.

## 2. Theorem — Cauchy's Condensation Test [BOARD]

Let $(a_n)_{n\in\mathbb N}$ be a **decreasing (nonincreasing) sequence of nonnegative real numbers**:

$$\boxed{a_n\ge0,\qquad a_{n+1}\le a_n\quad\text{for all }n\in\mathbb N.}$$

Then

$$\boxed{\sum_{n=1}^{\infty}a_n\text{ converges}\quad\Longleftrightarrow\quad\sum_{k=1}^{\infty}2^k a_{2^k}\text{ converges}.}$$

The series on the right is called the **condensed series**. Its first terms are

$$2a_2+4a_4+8a_8+16a_{16}+\cdots.$$

> [!note] 해설 — 왜 하필 $2^k a_{2^k}$인가?
> 원래 급수를 $1,2,4,8,\ldots$ 부근의 **길이가 두 배씩 증가하는 블록**으로 분해한다. 비증가수열이므로 한 블록의 모든 항은 그 블록의 첫 항 이하이고 마지막 항 이상이다. 따라서 **블록 길이 $\times$ 대표 항**으로 블록 전체의 합을 양쪽에서 제어할 수 있다. 기하급수처럼 보이는 $2^k$는 갑자기 등장한 계수가 아니라, 블록에 들어 있는 항의 수이다.

### Proof — setup using partial sums [BOARD PROOF]

Define

$$\boxed{s_m:=\sum_{j=1}^{m}a_j,\qquad t_m:=\sum_{k=1}^{m}2^k a_{2^k}.}$$

Since all summands are nonnegative, both $(s_m)$ and $(t_m)$ are increasing. By the Monotone Convergence Theorem, each series converges if and only if its sequence of partial sums is bounded above.

Thus it suffices to show

$$\boxed{(s_m)\text{ bounded above}\quad\Longleftrightarrow\quad(t_m)\text{ bounded above}.}$$

### Direction I — Bounded condensed sums imply bounded original sums [BOARD PROOF]

Assume that $(t_m)$ is bounded above. Choose $B>0$ such that

$$t_m\le B\qquad\text{for every }m\in\mathbb N.$$

For each $k\ge1$, consider the dyadic block

$$a_{2^k}+a_{2^k+1}+\cdots+a_{2^{k+1}-1}.$$

It contains exactly $(2^{k+1}-1)-2^k+1=2^k$ terms. Since $(a_n)$ is decreasing, every term in this block is at most $a_{2^k}$. Hence

$$\boxed{\sum_{j=2^k}^{2^{k+1}-1}a_j\le2^k a_{2^k}.}$$

Adding the inequalities for $k=1,\ldots,m$ gives

$$\begin{aligned}
s_{2^{m+1}-1}
&=a_1+\sum_{k=1}^{m}\left(\sum_{j=2^k}^{2^{k+1}-1}a_j\right)\\
&\le a_1+\sum_{k=1}^{m}2^k a_{2^k}\\
&=a_1+t_m\\
&\le a_1+B.
\end{aligned}$$

Because $(s_n)$ is increasing, every $s_n$ is no greater than some $s_{2^{m+1}-1}$ with $2^{m+1}-1\ge n$. Therefore

$$s_n\le a_1+B\qquad\text{for all }n\in\mathbb N.$$

Thus $(s_n)$ is bounded above and $\sum_{n=1}^{\infty}a_n$ converges. $\square$

> [!note] 해설 — '일부 부분합만 유계'에서 '전체 부분합 유계'로
> 판서가 먼저 제어하는 것은 $s_{2^{m+1}-1}$ 형태의 특정 부분합이다. 그러나 $a_n\ge0$이므로 $s_n$은 증가한다. 따라서 임의의 $n$을 그보다 큰 지수 $2^{m+1}-1$에 포함시킬 수 있다. **이 마지막 연결**이 없으면 '전체 부분합이 유계'라는 결론이 생략된다.

### Direction II — Bounded original sums imply bounded condensed sums [BOARD PROOF]

Conversely, assume that $(s_m)$ is bounded above. Let $A>0$ be an upper bound:

$$s_m\le A\qquad\text{for every }m\in\mathbb N.$$

For each $k\ge1$, consider the block

$$a_{2^{k-1}+1}+a_{2^{k-1}+2}+\cdots+a_{2^k}.$$

It contains $2^k-(2^{k-1}+1)+1=2^{k-1}$ terms, each of which is **at least** $a_{2^k}$ because $(a_n)$ is decreasing. Thus

$$\boxed{\sum_{j=2^{k-1}+1}^{2^k}a_j\ge2^{k-1}a_{2^k}.}$$

Equivalently,

$$2^ka_{2^k}\le2\sum_{j=2^{k-1}+1}^{2^k}a_j.$$

Summing for $k=1,\ldots,m$, we obtain

$$\begin{aligned}
t_m
&=\sum_{k=1}^{m}2^ka_{2^k}\\
&\le2\sum_{k=1}^{m}\left(\sum_{j=2^{k-1}+1}^{2^k}a_j\right)\\
&=2\sum_{j=2}^{2^m}a_j\\
&\le2s_{2^m}\\
&\le2A.
\end{aligned}$$

Hence $(t_m)$ is bounded above. Since it is increasing, it converges by the Monotone Convergence Theorem. Therefore $\sum_{k=1}^{\infty}2^ka_{2^k}$ converges. $\square$

> [!note] [EDITORIAL NOTE] Exact block union
> The final red-board estimate is written directly as $t_m\le 2\sum_{j=1}^{2^m}a_j=2s_{2^m}\le2A$. The displayed blocks actually cover indices $2,\ldots,2^m$, not index $1$. The intermediate equality with the sum starting at $2$ and the subsequent inequality above make the valid use of $a_1\ge0$ explicit. This is an expanded justification of the board estimate, not a different proof.

> [!note] 해설 — 역방향 블록에서 첨자를 조심
> 첫 방향은 블록의 **처음 원소** $a_{2^k}$를 상계로 사용했다. 역방향에서는 블록의 **마지막 원소** $a_{2^k}$를 하계로 사용하려고 블록 구간을 $2^{k-1}+1$부터 $2^k$까지 잡는다. 이 블록에는 $2^{k-1}$개 항이 있으므로 $2^k a_{2^k}$을 얻으려면 계수 $2$가 추가된다.

### Compact two-sided control [SUPPLEMENT]

The two photographed block estimates can be summarized as follows:

$$\boxed{t_m\le2s_{2^m}\qquad\text{and}\qquad s_{2^{m+1}-1}\le a_1+t_m.}$$

These inequalities are not a separate method: they are the respective conclusions of the two photographed arguments. Together with monotonicity of partial sums, they explain the equivalence of convergence.

> [!important] When may the theorem be used?
> Do **not** apply Cauchy's Condensation Test to an arbitrary signed sequence. Check **both** $a_n\ge0$ and $a_{n+1}\le a_n$. The photographed statement requires them for all $n$.

> [!note] [SUPPLEMENT] Eventual hypotheses
> If both conditions hold for all $n\ge N$, replace the finitely many terms before $N$ by $a_N$. The modified sequence is nonnegative and nonincreasing everywhere, and both its original and condensed series differ from the corresponding unmodified series in only finitely many terms (since $2^k\ge N$ eventually). The finite-tails lemma therefore extends the conclusion without changing the dyadic indices.

---

## 3. Example — Convergence of $\sum 1/n^p$ for integer $p\ge2$ [BOARD]

**Claim (as written on the board).** Let $p\ge2$ be an **integer**. Then

$$\boxed{\sum_{n=1}^{\infty}\frac1{n^p}\text{ converges}.}$$

### Proof — reducing to $p=2$ [BOARD PROOF]

For every $n\in\mathbb N$ and $p\ge2$,

$$0<\frac1{n^p}\le\frac1{n^2}.$$

Therefore, by the Comparison Test, it is enough to show that $\sum_{n=1}^{\infty}1/n^2$ converges.

For $p=2$, set $a_n=1/n^2$. This sequence is positive and decreasing, so Cauchy's Condensation Test applies:

$$\begin{aligned}
\sum_{k=1}^{\infty}2^k a_{2^k}
&=\sum_{k=1}^{\infty}2^k\frac1{(2^k)^2}\\
&=\sum_{k=1}^{\infty}\frac1{2^k}.
\end{aligned}$$

The last series is geometric with ratio $1/2$, and hence converges. By Cauchy's Condensation Test, $\sum_{n=1}^{\infty}1/n^2$ converges. By the Comparison Test, so does $\sum_{n=1}^{\infty}1/n^p$ for every integer $p\ge2$. $\square$

> [!note] 해설 — 이 강의에서는 어느 정도까지 증명했는가?
> 판서의 명제는 **integer $p\ge2$**에 관한 것이다. 지금 사진에 없는 일반 실수 $p>1$의 $p$-series 판정까지 교수님이 이 시간에 증명했다고 기록하면 안 된다. 다만 일반 $p$-series 판정 자체는 뒤에 확장할 수 있는 주제다.

---

# III-5. Operations on Series

## 4. Proposition — Linearity of convergent series [BOARD]

Suppose the real series

$$\sum_{n=1}^{\infty}a_n\quad\text{and}\quad\sum_{n=1}^{\infty}b_n$$

converge, and write

$$A=\sum_{n=1}^{\infty}a_n,\qquad B=\sum_{n=1}^{\infty}b_n.$$

Then:

**Part (1) — Addition.**

$$\boxed{\sum_{n=1}^{\infty}(a_n+b_n)\text{ converges and }\sum_{n=1}^{\infty}(a_n+b_n)=A+B.}$$

**Part (2) — Scalar multiplication.** For every $\alpha\in\mathbb R$,

$$\boxed{\sum_{n=1}^{\infty}\alpha a_n\text{ converges and }\sum_{n=1}^{\infty}\alpha a_n=\alpha A.}$$

### Proof of Part (1) [BOARD PROOF]

Let

$$s_m=\sum_{n=1}^{m}a_n,\qquad t_m=\sum_{n=1}^{m}b_n.$$

The $m$th partial sum of $\sum(a_n+b_n)$ is

$$\boxed{\sum_{n=1}^{m}(a_n+b_n)=\sum_{n=1}^{m}a_n+\sum_{n=1}^{m}b_n=s_m+t_m.}$$

By assumption, $s_m\to A$ and $t_m\to B$. By the sum rule for limits of sequences,

$$s_m+t_m\to A+B.$$

Therefore the series $\sum(a_n+b_n)$ converges with sum $A+B$. $\square$

### Proof of Part (2) [BOARD PROOF]

Let $s_m=\sum_{n=1}^{m}a_n$ be the partial sums of $\sum a_n$. For every $m$,

$$\boxed{\sum_{n=1}^{m}\alpha a_n=\alpha\sum_{n=1}^{m}a_n=\alpha s_m.}$$

Since $s_m\to A$, the scalar-multiple rule for limits gives $\alpha s_m\to\alpha A$. Thus the series $\sum\alpha a_n$ converges and its sum is $\alpha A$. $\square$

> [!note] 해설 — 수열의 사칙연산 법칙을 그대로 가져오는 방법
> 급수의 연산법칙은 무한 개의 항을 무작정 재배열하는 주장이 아니다. 먼저 **유한 부분합**에서 분배법칙을 사용하고, 그 결과로 만들어진 **부분합 수열의 극한**에 이미 증명된 수열의 극한법칙을 적용한다. 이렇게 하면 무한급수의 선형성이 엄밀하게 정당화된다.

## 5. Proposition — Triangle Inequality for Sums of Series [BOARD PROOF]

Assume that $\sum a_n$ and $\sum b_n$ both converge. Then

$$\boxed{\left|\sum_{n=1}^{\infty}(a_n+b_n)\right|
\le\left|\sum_{n=1}^{\infty}a_n\right|+
\left|\sum_{n=1}^{\infty}b_n\right|.}$$

**Proof.** By the preceding proposition,

$$\sum_{n=1}^{\infty}(a_n+b_n)
=\sum_{n=1}^{\infty}a_n+\sum_{n=1}^{\infty}b_n=A+B.$$

The triangle inequality for real numbers gives

$$|A+B|\le|A|+|B|.$$

Substituting the series sums proves the claim. $\square$

> [!note] 해설 — 11월 24일의 삼각부등식과 차이
> 11월 24일에는 **절대수렴하는 한 급수**에 대해 $\left|\sum a_n\right|\le\sum|a_n|$을 다뤘다. 오늘은 **각각 수렴하는 두 급수**에 대해 $\left|\sum(a_n+b_n)\right|\le\left|\sum a_n\right|+\left|\sum b_n\right|$을 다룬다. 두 식의 모양과 필요한 가정이 다르므로 혼동하지 않는다.

---

# III-5. Limit Comparison Test

## 6. Proposition — Limit Comparison Test [BOARD]

Let $(a_n)$ and $(b_n)$ be sequences of **positive** real numbers. Suppose that the limit

$$\boxed{L=\lim_{n\to\infty}\frac{a_n}{b_n}}$$

exists and satisfies

$$\boxed{0<L<\infty.}$$

Then

$$\boxed{\sum_{n=1}^{\infty}a_n\text{ converges}
\quad\Longleftrightarrow\quad
\sum_{n=1}^{\infty}b_n\text{ converges}.}$$

### Proof — eventual bounds for the ratio [BOARD PROOF]

Choose

$$\varepsilon=\frac L2>0.$$

By the definition of convergence of the sequence $a_n/b_n$ to $L$, there exists $N\in\mathbb N$ such that for every $n\ge N$,

$$\left|\frac{a_n}{b_n}-L\right|<\frac L2.$$

Hence

$$-\frac L2<\frac{a_n}{b_n}-L<\frac L2,$$

and therefore

$$\boxed{\frac L2<\frac{a_n}{b_n}<\frac{3L}{2}\qquad(n\ge N).}$$

Because $b_n>0$, multiplying by $b_n$ preserves the inequalities:

$$\boxed{\frac L2\,b_n<a_n<\frac{3L}{2}\,b_n\qquad(n\ge N).}$$

### Proof — convergence in both directions [BOARD PROOF]

Suppose first that $\sum b_n$ converges. Since

$$0<a_n<\frac{3L}{2}\,b_n\qquad(n\ge N),$$

the Comparison Test implies that $\sum a_n$ converges; the comparison series is just the positive scalar multiple $(3L/2)\sum b_n$.

Conversely, suppose that $\sum a_n$ converges. The lower ratio bound gives

$$0<b_n<\frac2L\,a_n\qquad(n\ge N).$$

The Comparison Test applied to the convergent scalar multiple $(2/L)\sum a_n$ implies that $\sum b_n$ converges.

Therefore both series converge or diverge together. $\square$

> [!note] 해설 — 왜 극한비가 반드시 양수이고 유한해야 하는가?
> $L>0$이므로 $\varepsilon=L/2$을 취하면 비율이 **0과 떨어져 있는 하계**를 확보한다. 동시에 $L<\infty$이므로 **유한한 상계**도 확보한다. 그래서 $a_n$과 $b_n$을 결국 양방향으로 비교할 수 있다. $L=0$ 또는 극한이 $+\infty$라면 오늘 판서의 **양방향 필요충분조건**을 그대로 적용할 수 없다.

### Remark — bounded ratios suffice [BOARD]

The lecturer adds that it is sufficient to have positive constants $m,M$ satisfying

$$\boxed{0<m<\frac{a_n}{b_n}<M\qquad\text{for all }n\in\mathbb N,}$$

because such bounds allow two comparisons without explicitly computing a limiting ratio.

> [!note] 해설 — 충분조건과 극한값의 존재
> 이 Remark는 $a_n/b_n$이 꼭 어떤 $L$로 수렴할 필요는 없다는 뜻이다. 양수인 두 상수 $m,M$ 사이에 비율이 갇혀 있으면 두 급수는 동시에 수렴하거나 동시에 발산한다. 판서는 $\forall n\in\mathbb N$ 형태로 적었지만, 앞서 배운 finite-tails lemma에 따라 **충분히 큰 모든 $n$**에서만 성립해도 된다. 후자의 확대 해석은 편집상 설명이다.

## 7. Example — A rational-term series [BOARD]

Determine the convergence of

$$\boxed{\sum_{n=1}^{\infty}\frac{3n+2}{n^3+1}.}$$

Choose

$$a_n=\frac{3n+2}{n^3+1},\qquad b_n=\frac1{n^2}.$$

Both sequences are strictly positive for $n\ge1$. Compute

$$\begin{aligned}
\frac{a_n}{b_n}
&=\frac{\frac{3n+2}{n^3+1}}{1/n^2}\\
&=\frac{(3n+2)n^2}{n^3+1}\\
&=\frac{3+2/n}{1+1/n^3}
\xrightarrow[n\to\infty]{}3.
\end{aligned}$$

As $L=3\in(0,\infty)$ and $\sum_{n=1}^{\infty}1/n^2$ converges, the Limit Comparison Test yields

$$\boxed{\sum_{n=1}^{\infty}\frac{3n+2}{n^3+1}\text{ converges}.}$$

> [!note] 해설 — 비교대상을 선택하는 감각
> 분자는 1차, 분모는 3차이므로 전체 항은 대략 $3/n^2$에 해당한다. 극한비교판정법은 이 '대략'을 $a_n/b_n\to3$이라는 **정확한 수학적 명제**로 바꾼다. 이미 $\sum1/n^2$가 수렴한다는 사실을 Cauchy condensation으로 확보해 두었기에 이 예제를 바로 마무리할 수 있다.

---

# III-6. The Number $e$ — Opening

## 8. Notation — Factorials [BOARD]

The last photographed board introduces the factorial notation for positive integers:

$$\boxed{n!:=1\cdot2\cdot3\cdots n\qquad(n\in\mathbb N).}$$

The board also sets

$$\boxed{0!:=1.}$$

The displayed examples are

$$\begin{aligned}
1!&=1,\\
2!&=2,\\
3!&=6,\\
4!&=24,\\
5!&=120,\\
6!&=720.
\end{aligned}$$

The standard recurrence $n!=n(n-1)!$ for $n\ge1$ is an immediate consequence of the notation, but is **not written as a separate proposition** in this photo.

## 9. Theorem — Convergence of the factorial series [STATED]

The board states:

$$\boxed{\sum_{n=1}^{\infty}\frac1{n!}\text{ converges}.}$$

**Source limit:** The supplied final photograph **states this theorem but does not show its proof**. The heading reads *III-6 The Number $e$*, but a precise definition of $e$ or an identity involving $e$ has **not yet been photographed** in this set.

> [!note] 해설 — 어디까지 강의 사실로 기록할 수 있는가?
> $n!$의 정의와 $\sum1/n!$ 수렴은 사진으로 확인된다. 그러나 $e$를 어떤 수열의 극한으로 정의했는지, 또는 $e=\sum_{n=0}^{\infty}1/n!$을 실제로 판서했는지는 이 자료만으로 확인할 수 없다. 따라서 다음 단계의 내용을 교수님의 판서로 미리 기록하지 않는다.

### Optional short proof of convergence [SUPPLEMENT — NOT ON BOARD]

For $n\ge1$, the product $n!=1\cdot2\cdots n$ contains $n-1$ factors from $2$ through $n$, all at least $2$. Therefore

$$n!\ge2^{n-1}.$$

Consequently,

$$0<\frac1{n!}\le\frac1{2^{n-1}}.$$

Since $\sum_{n=1}^{\infty}2^{-(n-1)}$ is a convergent geometric series, the Comparison Test gives the convergence of $\sum_{n=1}^{\infty}1/n!$. $\square$

> [!warning] Attribution
> This optional proof is **a supplement supplied for independent study**. It is not a transcription of a photographed lecture proof. If the next lecture provides a different proof, its argument should be preserved in the next lecture note instead.

---

# Connections and checks

## 10. Logical map — how the day's results depend on previous lectures

**Condensation:**

$$\begin{gathered}
a_n\ge0,\quad a_{n+1}\le a_n\\
\Downarrow\quad\text{(dyadic block comparisons)}\\
(s_m)\text{ bounded}\iff(t_m)\text{ bounded}\\
\Downarrow\quad\text{(Monotone Convergence Theorem)}\\
\sum a_n\text{ converges}\iff\sum2^ka_{2^k}\text{ converges}.
\end{gathered}$$

**$p$-series example:**

$$\begin{gathered}
\sum_k2^k(2^k)^{-2}=\sum_k2^{-k}\text{ converges}\\
\Downarrow\quad\text{(Condensation)}\\
\sum_n n^{-2}\text{ converges}\\
\Downarrow\quad\text{(Comparison Test)}\\
\sum_n n^{-p}\text{ converges for integers }p\ge2.
\end{gathered}$$

**Limit comparison:**

$$\begin{gathered}
\dfrac{a_n}{b_n}\to L\in(0,\infty)\\
\Downarrow\quad\text{(Definition of sequence convergence)}\\
\dfrac L2 b_n<a_n<\dfrac{3L}{2}b_n\quad\text{eventually}\\
\Downarrow\quad\text{(Comparison Test and linearity)}\\
\sum a_n\text{ converges}\iff\sum b_n\text{ converges}.
\end{gathered}$$

## 11. Common mistakes and mathematical qualifications

1. **Condensation requires monotonicity and nonnegativity.** Without these hypotheses, the photographed theorem cannot be invoked.
2. **The powers of two are block sizes, not arbitrary weights.** The proof uses two differently aligned block decompositions.
3. **For the photographed $p$-series example, the assumption is integer $p\ge2$.** The general criterion for real $p$ is not proved in these photographs.
4. **Linearity of series uses convergence of both input series.** Do not interpret it as permission for arbitrary rearrangements or as an assertion that separate divergent sums can be added freely.
5. **There are two different 'triangle inequalities' for series in adjacent lectures.** State the correct one and verify its assumptions.
6. **The Limit Comparison Test here requires a finite positive ratio limit.** A zero or infinite limit does not imply the same bidirectional conclusion.
7. **The $e$-related result is only stated in the final photograph.** An optional proof is not a lecturer's proof.

## 12. Exam-style English justifications

These templates apply already established theorems without reproducing lengthy lecture proofs. Their hypotheses must be checked in each individual problem.

**Condensation test:**

> The terms $a_n$ are nonnegative and decreasing. By Cauchy's Condensation Test, $\sum a_n$ converges if and only if $\sum 2^ka_{2^k}$ converges. The latter is a geometric series with ratio $\dots$, so the required conclusion follows.

**Comparison with $1/n^2$:**

> Since $0\le a_n\le 1/n^2$ for all sufficiently large $n$, and $\sum 1/n^2$ converges, the Comparison Test implies that $\sum a_n$ converges.

**Addition of series:**

> Both $\sum a_n$ and $\sum b_n$ converge. By linearity of convergent series, $\sum(a_n+b_n)$ converges and its sum is the sum of their limits.

**Limit Comparison Test:**

> Both term sequences are positive, and $\lim(a_n/b_n)=L$ with $0<L<\infty$. Hence the two series have the same convergence behavior by the Limit Comparison Test.

**Factorial series:**

> Since $n!\ge 2^{n-1}$, we have $0<1/n!\le2^{-(n-1)}$. The geometric series on the right converges, so $\sum1/n!$ converges by the Comparison Test.

> [!important] Attribution of the last template
> The factorial-series proof template is derived from the separately labelled **[SUPPLEMENT]**, not from a photographed proof.

## 13. Theorem statements for independent proof practice

Only statements are included below, without proof setups or hints.

1. **Cauchy's Condensation Test.** If $(a_n)$ is nonnegative and decreasing, then $\sum a_n$ converges iff $\sum_{k=1}^{\infty}2^ka_{2^k}$ converges.
2. **Integer $p$-series example.** For every integer $p\ge2$, $\sum_{n=1}^{\infty}1/n^p$ converges.
3. **Linearity — sum.** If $\sum a_n=A$ and $\sum b_n=B$ both converge, then $\sum(a_n+b_n)=A+B$.
4. **Linearity — scalar multiple.** If $\sum a_n=A$ converges and $\alpha\in\mathbb R$, then $\sum\alpha a_n=\alpha A$.
5. **Triangle inequality for sums of two series.** If $\sum a_n$ and $\sum b_n$ converge, then $\big|\sum(a_n+b_n)\big|\le\big|\sum a_n\big|+\big|\sum b_n\big|$.
6. **Limit Comparison Test.** For positive $(a_n),(b_n)$ with $\lim a_n/b_n=L\in(0,\infty)$, $\sum a_n$ converges iff $\sum b_n$ converges.
7. **Factorial-series convergence [STATED].** The series $\sum_{n=1}^{\infty}1/n!$ converges.

---

# Source register — 25 November 2026 blackboard photographs

| Photograph | Visible time | Photographed material | Corresponding sections |
|---|---|---|---|
| `1000076483.jpg` | 13:19 | Alternating Series Test recap; Cauchy condensation theorem; beginning of dyadic block/partial-sum proof | 1–2 |
| `1000076484.jpg` | 13:19 | A second view of the same recap, theorem and initial proof (duplicate integrated) | 1–2 |
| `1000076485.jpg` | 13:32 | Condensation proof completed in both directions, including red-block argument | 2 |
| `1000076486.jpg` | 13:47 | Integer $p\ge2$ series example; geometric condensation for $p=2$; start of operations on series | 3–4 |
| `1000076487.jpg` | 13:58 | Proof of linearity for addition and scalar multiplication; triangle inequality for two sums | 4–5 |
| `1000076488.jpg` | 14:20 | Limit Comparison Test statement and proof; positive bounded-ratio remark; rational-series example | 6–7 |
| `1000076489.jpg` | 14:20 | Second, closer view of the same Limit Comparison Test and example (duplicate integrated) | 6–7 |
| `1000076490.jpg` | 14:27 | Start of III-6 The Number $e$; factorial notation and examples; convergence of $\sum1/n!$ stated | 8–9 |

> [!note] Photograph-source fidelity
> The original lecture's main order was retained. Editorial prose fills in elementary index transitions when necessary, without changing the dyadic-block arguments. The short proof of $\sum1/n!$ is deliberately **[SUPPLEMENT]** because no such proof appears in the supplied photographs. The overall subject of the last section is indicated by the photographed heading only; a later definition of $e$ is not reconstructed here.
