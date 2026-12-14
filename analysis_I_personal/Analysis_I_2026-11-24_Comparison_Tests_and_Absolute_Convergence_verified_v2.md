---
title: "Analysis I — Comparison Tests, Geometric Series, and Absolute Convergence"
date: 2026-11-24
course: Analysis I
lecture: "III-2 Convergence Tests (continued); III-3 Absolute Convergence"
tags:
  - mathematics/analysis
  - analysis-I
  - infinite-series
  - comparison-test
  - finite-tails
  - geometric-series
  - bernoulli-inequality
  - absolute-convergence
  - conditional-convergence
  - alternating-harmonic-series
  - alternating-series-test
  - lecture-notes
status: "Rechecked against all 10 supplied photographs; v2 restores the exact odd-subsequence indexing and signed-limit proof, and labels editorial corrections"
---

# Analysis I — Lecture Notes (24 November 2026)

> [!abstract] Scope and source convention
> These notes reconstruct the photographed **24 November 2026** lecture, from 13:17 to 14:28, using all ten supplied blackboard photographs (`1000076458.jpg`, `1000076460.jpg`, `1000076462.jpg`, `1000076464.jpg`, `1000076466.jpg`, `1000076467.jpg`, `1000076468.jpg`, `1000076469.jpg`, `1000076470.jpg`, and `1000076471.jpg`). The document follows the 17 November Analysis I note format: English mathematical statements and proofs, with Korean explanations of definitions, proof strategies, and logical dependencies.
>
> - **[BOARD]** — A definition, statement, example, or mathematical assertion visible on the photographs.
> - **[BOARD PROOF]** — An argument whose essential proof steps are present on the board; English grammar and notation may be normalized.
> - **[STATED]** — A photographed theorem or lemma without a complete photographed proof.
> - **[REVIEW]** — A known result from earlier lessons used on the board.
> - **[SUPPLEMENT]** — Additional justification, completion, alternative proof, or conceptual explanation not established as something the lecturer wrote or said.
> - **[EDITORIAL NOTE]** — A clarification of indices, notation, boundary cases, or photographic ambiguities.
>
> Duplicate views of the same board are merged. The final Alternating Series Test is **stated but not proved** in the supplied photograph; a proof of the general theorem is therefore not attributed to the lecturer. The photographs cannot establish the contents of unrecorded oral explanations.

> [!warning] Conventions
> - $\mathbb N=\{1,2,3,\ldots\}$; unless specified otherwise, $a_n,b_n,q$ are real.
> - A *series* $\sum_{n=1}^{\infty}a_n$ converges exactly when its **sequence of partial sums** converges to a finite real number.
> - $\sum a_n=+\infty$ means its partial sums tend to $+\infty$; this is not finite convergence.
> - The letter $q$ is used on the board both as a **geometric ratio** and elsewhere as an **upper summation index**. To prevent confusion, the proof of the geometric series uses $q$ only for the ratio, and the Cauchy criterion uses indices $p,r$.
> - “Eventually” means “for all $n\ge N_0$ for some $N_0\in\mathbb N$.” A finite number of exceptions does not affect convergence.

## Lecture map — photographed order

1. **Comparison Test**: convergence under domination of absolute values; divergence to $+\infty$ for larger nonnegative terms; proofs using the Cauchy criterion and contradiction.
2. Applications: $\sum (2^n+n-4)^{-1}$ converges; $\sum n/(n^2-2)$ diverges to $+\infty$.
3. **Finite tails lemma**: deleting finitely many terms preserves convergence and divergence to $+\infty$.
4. **Geometric series**: $\sum_{n=1}^{\infty}q^n$ converges iff $|q|<1$; sum $q/(1-q)$; Bernoulli-based proof that $|q|^{n+1}\to0$ when $0<|q|<1$.
5. **Absolute convergence**: definition; absolutely convergent series converge; comparison-test proof.
6. **Triangle inequality for series**: $\big|\sum a_n\big|\le\sum|a_n|$ under absolute convergence.
7. **Conditional convergence**: definition; alternating harmonic series as a conditionally convergent example, with a proof of ordinary convergence.
8. **Alternating Series Test**: theorem statement (general proof not present in the photographed material).

---

# III-2. Convergence Tests — Continued

## 1. Prerequisites [REVIEW]

### Cauchy criterion for a real series

The real series $\sum_{n=1}^{\infty}a_n$ converges if and only if

$$\boxed{\forall\varepsilon>0\;\exists N\in\mathbb N\;\forall r\ge p\ge N:\quad\left|\sum_{n=p}^{r}a_n\right|<\varepsilon.}$$

This is the Cauchy criterion for the sequence of partial sums, expressed through finite tails.

### Nonnegative series and partial sums

If $a_n\ge0$ for every $n$, then the partial sums $s_m=\sum_{n=1}^{m}a_n$ are increasing. By the Monotone Convergence Theorem,

$$\boxed{\sum_{n=1}^{\infty}a_n\text{ converges}\iff(s_m)\text{ is bounded above}.}$$

If the partial sums are unbounded above, the series diverges to $+\infty$.

These results were proved or used during the preceding, 17 November lecture.

> [!note] 해설 — 비교판정법이 성립하는 이유
> 비교판정법은 유한한 꼬리 합의 크기를 직접 제어한다. 수렴하는 급수의 꼬리 합은 원하는 만큼 작아지므로, 그 급수에 의해 절댓값이 지배되는 다른 급수의 꼬리 합도 작아진다. 이것이 아래 정리의 핵심 논리다.

## 2. Theorem — Comparison Test [BOARD]

Let $(a_n)$ and $(b_n)$ be real sequences.

### Part (1) — Convergence under domination

Assume that there exists $N_0\in\mathbb N$ such that

$$\boxed{|a_n|\le b_n\qquad\text{for every }n\ge N_0.}$$

If $\sum_{n=1}^{\infty}b_n$ converges, then $\sum_{n=1}^{\infty}a_n$ converges.

The comparison condition automatically makes $b_n\ge0$ for all sufficiently large $n$.

### Proof [BOARD PROOF]

Suppose that $\sum_{n=1}^{\infty}b_n$ converges. Let $\varepsilon>0$.

By the Cauchy criterion for series, there exists $N_1\in\mathbb N$ such that

$$\left|\sum_{n=p}^{r}b_n\right|<\varepsilon\qquad\text{for all }r\ge p\ge N_1.$$

Set

$$N=\max\{N_0,N_1\}.$$

For every $r\ge p\ge N$, we have $0\le |a_n|\le b_n$ for all $n=p,\ldots,r$. Hence, by the triangle inequality,

$$\begin{aligned}
\left|\sum_{n=p}^{r}a_n\right|
&\le\sum_{n=p}^{r}|a_n|\\
&\le\sum_{n=p}^{r}b_n\\
&=\left|\sum_{n=p}^{r}b_n\right|\\
&<\varepsilon.
\end{aligned}$$

Therefore $\sum_{n=1}^{\infty}a_n$ converges by the Cauchy criterion for series. $\square$

> [!note] 해설 — $N=\max\{N_0,N_1\}$를 선택하는 이유
> $N_0$는 항별 비교가 시작되는 시점이고, $N_1$는 $\sum b_n$의 꼬리 합이 작아지는 시점이다. 둘을 동시에 만족하는 $N$을 택해야 두 부등식을 한 번에 사용할 수 있다. 이미 증명한 Cauchy criterion을 적용하므로 원래 급수의 부분합을 처음부터 다시 계산할 필요는 없다.

### Part (2) — Divergence of a larger nonnegative series [BOARD]

Assume that there exists $N_0\in\mathbb N$ such that

$$\boxed{0\le a_n\le b_n\qquad\text{for every }n\ge N_0.}$$

If

$$\sum_{n=1}^{\infty}a_n=+\infty,$$

then

$$\boxed{\sum_{n=1}^{\infty}b_n=+\infty.}$$

### Proof by contradiction [BOARD PROOF]

Assume, to the contrary, that $\sum_{n=1}^{\infty}b_n$ converges. As $0\le a_n=|a_n|\le b_n$ for every $n\ge N_0$, Part (1) implies that $\sum_{n=1}^{\infty}a_n$ converges. This contradicts the hypothesis that $\sum_{n=1}^{\infty}a_n=+\infty$.

Hence $\sum_{n=1}^{\infty}b_n$ is divergent. Since $b_n\ge0$ eventually, its partial sums are eventually nondecreasing; because they do not converge to a finite number, they tend to $+\infty$. Thus

$$\sum_{n=1}^{\infty}b_n=+\infty.\qquad\square$$

> [!note] Editorial note — What the photograph shows
> The board explicitly uses **contradiction**: assume $\sum b_n$ converges, invoke Part (1), contradict the divergence of $\sum a_n$, and conclude $\sum b_n=+\infty$ because the $b_n$ are eventually nonnegative. The final justification by eventually nondecreasing partial sums is written out above to make the last step explicit.

> [!note] 해설 — 두 방향을 섞지 말기
> - **Convergence:** $|a_n|\le b_n$ and $\sum b_n$ converges $\Longrightarrow\sum a_n$ converges.
> - **Divergence to $+\infty$:** $0\le a_n\le b_n$ and $\sum a_n=+\infty$ $\Longrightarrow\sum b_n=+\infty$.
>
> “큰 급수가 수렴하면 작은 급수도 수렴한다”, “작은 비음수 급수가 $+\infty$로 발산하면 큰 비음수 급수도 그렇다”라는 방향을 기억한다.

### [SUPPLEMENT] Direct route for Part (2)

Let

$$A_m=\sum_{n=1}^{m}a_n,\qquad B_m=\sum_{n=1}^{m}b_n.$$

For every $m\ge N_0$,

$$B_m-B_{N_0-1}=\sum_{n=N_0}^{m}b_n\ge\sum_{n=N_0}^{m}a_n=A_m-A_{N_0-1},$$

where an empty initial sum is interpreted as $0$ when $N_0=1$. As $A_m\to+\infty$, it follows directly that $B_m\to+\infty$. This is an alternative direct proof; it is **not** the contradiction proof photographed on the board.

## 3. Example — A convergent series [BOARD]

Consider

$$\boxed{\sum_{n=1}^{\infty}\frac1{2^n+n-4}.}$$

For every $n\ge4$,

$$2^n+n-4\ge2^n>0,$$

so

$$0<\frac1{2^n+n-4}\le\frac1{2^n}.$$

The geometric series

$$\sum_{n=1}^{\infty}\frac1{2^n}$$

converges. By Part (1) of the Comparison Test,

$$\boxed{\sum_{n=1}^{\infty}\frac1{2^n+n-4}\text{ converges}.}$$

> [!note] 해설 — 처음 세 항은 왜 문제되지 않는가?
> 비교는 $n\ge4$에서만 성립한다. 급수의 수렴 여부는 유한한 개수의 초기 항에 영향을 받지 않는다. 수렴성을 판정할 때 **eventual comparison**이면 충분하다. 이 점은 아래 finite-tails lemma로 명시된다.

## 4. Example — A series diverging to $+\infty$ [BOARD]

Consider

$$\boxed{\sum_{n=1}^{\infty}\frac{n}{n^2-2}.}$$

At $n=1$ the first term equals $-1$. For $n\ge2$ we have

$$0<n^2-2<n^2,$$

hence

$$\boxed{0<\frac1n=\frac{n}{n^2}<\frac{n}{n^2-2}.}$$

The harmonic series $\sum_{n=1}^{\infty}1/n$ diverges to $+\infty$. By Part (2) of the Comparison Test, applied to the tails beginning at $n=2$,

$$\boxed{\sum_{n=1}^{\infty}\frac{n}{n^2-2}=+\infty.}$$

> [!important] 해설 — 첫 항이 음수여도 왜 $+\infty$인가?
> 급수의 처음 한 항 $-1$을 더하거나 빼는 것은 부분합에 고정된 상수를 더하는 일이다. 이후 꼬리 부분합이 무한히 커지면 전체 부분합도 $+\infty$로 향한다. $a_1\ge0$일 필요는 없으며, **충분히 큰 $n$부터** 비음수 비교가 성립하면 된다.

## 5. Lemma — Finite tails of a series [STATED]

Let $(b_n)$ be a sequence and let $N\in\mathbb N$ be fixed.

1. The series $\sum_{n=1}^{\infty}b_n$ converges if and only if its tail $\sum_{n=N}^{\infty}b_n$ converges.
2. The series $\sum_{n=1}^{\infty}b_n$ diverges to $+\infty$ if and only if its tail $\sum_{n=N}^{\infty}b_n$ diverges to $+\infty$.

$$\boxed{\sum_{n=1}^{\infty}b_n\text{ converges}\iff\sum_{n=N}^{\infty}b_n\text{ converges}.}$$

> [!note] 해설 — 왜 이 Lemma가 유용한가?
> 급수는 뒤쪽 항들이 어떤 거동을 하는지가 수렴성을 결정한다. 비교식의 분모가 양수가 되는 지점이나 비교부등식이 성립하기 시작하는 지점까지만 초기 항을 버리고, 이후의 꼬리 급수를 조사해도 된다.

### Proof [SUPPLEMENT — no proof visible on the photograph]

For $m\ge N$, the full partial sum and the tail partial sum satisfy

$$\sum_{n=1}^{m}b_n=\underbrace{\sum_{n=1}^{N-1}b_n}_{\text{fixed real constant}}+\sum_{n=N}^{m}b_n.$$

Adding a fixed constant does not change finite convergence or divergence to $+\infty$. This proves both assertions. $\square$

---

## 6. Proposition — Geometric Series [BOARD]

Let $q\in\mathbb R$. Then

$$\boxed{\sum_{n=1}^{\infty}q^n\text{ converges}\iff |q|<1.}$$

When $|q|<1$, its sum is

$$\boxed{\sum_{n=1}^{\infty}q^n=\frac{q}{1-q}.}$$

Notice that the series starts at $n=1$, not $n=0$; hence the numerator is $q$ rather than $1$.

### Proof, Part I — Formula for the partial sums [BOARD PROOF]

Assume first that $|q|<1$, so $q\ne1$. Define

$$s_m=\sum_{n=1}^{m}q^n=q+q^2+\cdots+q^m.$$

Multiplying by $q$ and subtracting gives

$$\begin{aligned}
s_m-q s_m
&=(q+q^2+\cdots+q^m)-(q^2+q^3+\cdots+q^{m+1})\\
&=q-q^{m+1}.
\end{aligned}$$

Therefore

$$\boxed{s_m=\frac{q-q^{m+1}}{1-q}.}$$

If we show that $q^{m+1}\to0$, the arithmetic of limits yields

$$\lim_{m\to\infty}s_m=\frac{q}{1-q}.$$

### Proof, Part II — Why $q^{m+1}\to0$ when $|q|<1$ [BOARD PROOF]

For $q=0$, this is immediate: $q^{m+1}=0$ for every $m$. Now suppose $0<|q|<1$.

Set

$$\boxed{x=\frac1{|q|}-1>0.}$$

Then $|q|=1/(1+x)$. By Bernoulli's inequality,

$$\boxed{(1+x)^{m+1}\ge1+(m+1)x.}$$

It follows that

$$0\le|q^{m+1}|=|q|^{m+1}=\frac1{(1+x)^{m+1}}
\le\frac1{1+(m+1)x}.$$

Since $x>0$ is fixed,

$$\lim_{m\to\infty}\frac1{1+(m+1)x}=0.$$

By the Sandwich Theorem,

$$\boxed{q^{m+1}\to0.}$$

Consequently,

$$\boxed{\sum_{n=1}^{\infty}q^n=\frac{q}{1-q}\qquad(|q|<1).}$$

> [!note] Editorial note — The zero-ratio boundary case
> The photograph uses $x=1/|q|-1$, which requires $q\ne0$. The one-line treatment of $q=0$ above is supplied editorially; the overall proposition includes $q=0$.

> [!note] 해설 — Bernoulli inequality가 만들어내는 제어
> $|q|^{m+1}$ 자체의 상계를 찾기 어렵다면 역수 $1/|q|=1+x>1$을 택한다. Bernoulli inequality는 거듭제곱의 **하계** $(1+x)^{m+1}\ge1+(m+1)x$를 보장하고, 역수를 취하면 원하는 $|q|^{m+1}$의 **상계**를 얻는다. $x>0$가 고정되어 있으므로 분모는 무한히 커진다. 이 방식은 지수함수의 연속성이나 로그함수 없이 증명한다.

### Proof, Part III — Divergence when $|q|\ge1$ [BOARD PROOF]

Assume $|q|\ge1$. Take $\varepsilon=\frac12$.

For every $N\in\mathbb N$, choose $p=r=N$. Then

$$\left|\sum_{n=p}^{r}q^n\right|=|q^N|=|q|^N\ge1>\frac12.$$

Thus the Cauchy Criterion for Series fails, and $\sum_{n=1}^{\infty}q^n$ does not converge. This proves the converse. $\square$

> [!note] 해설 — $q=-1$에도 성립한다
> $|q|\ge1$에서 $q$의 부호를 따질 필요가 없다. 급수가 수렴하려면 개별 항 $q^n$이 $0$으로 가야 하지만, 여기서는 $|q^n|\ge1$이다. 교수님은 이를 급수의 Cauchy criterion에서 $p=r=N$을 선택하는 방식으로 직접 표현했다.

---

# III-3. Absolute Convergence

## 7. Definition — Absolute convergence [BOARD]

The real series $\sum_{n=1}^{\infty}a_n$ is called **absolutely convergent** if

$$\boxed{\sum_{n=1}^{\infty}|a_n|\text{ converges}.}$$

### Example — Absolute convergence of the geometric series [BOARD]

If $|q|<1$, then

$$\sum_{n=1}^{\infty}|q^n|=\sum_{n=1}^{\infty}|q|^n$$

converges, since its ratio is $|q|<1$. Therefore $\sum_{n=1}^{\infty}q^n$ is absolutely convergent.

> [!note] 해설
> 절대수렴은 원래 급수 자체의 수렴보다 강한 조건이다. 부호를 제거한 급수까지 수렴해야 하기 때문이다. 다만 절대수렴하면 원래 급수가 반드시 수렴한다는 것은 다음 명제로 증명한다.

## 8. Proposition — Absolute convergence implies convergence [BOARD PROOF]

If the real series $\sum_{n=1}^{\infty}a_n$ converges absolutely, then it converges.

$$\boxed{\sum_{n=1}^{\infty}|a_n|\text{ converges}\implies\sum_{n=1}^{\infty}a_n\text{ converges}.}$$

### Proof

Apply the Comparison Test with

$$b_n=|a_n|.$$

For every $n$,

$$|a_n|\le b_n=|a_n|.$$

Since $\sum b_n=\sum|a_n|$ converges by hypothesis, Part (1) of the Comparison Test gives convergence of $\sum a_n$. $\square$

> [!note] Editorial correction — photographed shorthand
> The board writes $a_n\le b_n=|a_n|$. The Comparison Test actually requires $|a_n|\le b_n$; this holds with equality by the definition of $b_n$. The proof above makes that hypothesis explicit.

> [!note] 해설 — 왜 이것만으로 충분한가?
> Comparison Test의 조건 $|a_n|\le b_n$에 $b_n=|a_n|$를 대입하면 등호로 조건을 만족한다. 이미 증명된 정리의 가정을 확인한 뒤 적용했기 때문에 Cauchy 조건을 다시 전개할 필요가 없다.

## 9. Proposition — Triangle inequality for an absolutely convergent series [BOARD PROOF]

If $\sum_{n=1}^{\infty}a_n$ converges absolutely, then

$$\boxed{\left|\sum_{n=1}^{\infty}a_n\right|\le\sum_{n=1}^{\infty}|a_n|.}$$

### Proof

For every $m\in\mathbb N$, the triangle inequality gives

$$\boxed{\left|\sum_{n=1}^{m}a_n\right|\le\sum_{n=1}^{m}|a_n|.}$$

Define the two sequences of partial sums

$$s_m=\sum_{n=1}^{m}a_n,\qquad t_m=\sum_{n=1}^{m}|a_n|.$$

By absolute convergence and the previous proposition, both $(s_m)$ and $(t_m)$ converge. Since $t_m\ge0$, the finite triangle inequality gives

$$-t_m\le s_m\le t_m.$$

By preservation of order under limits,

$$-\lim_{m\to\infty}t_m\le\lim_{m\to\infty}s_m\le\lim_{m\to\infty}t_m.$$

Here the board explicitly notes that the same argument applies to $-s_m$. Since $\lim_{m\to\infty}t_m=\sum_{n=1}^{\infty}|a_n|\ge0$, we conclude

$$\boxed{\left|\sum_{n=1}^{\infty}a_n\right|\le\sum_{n=1}^{\infty}|a_n|.}$$

This proves the inequality. $\square$

> [!note] 해설 — 유한합에서 무한합으로
> 삼각부등식은 처음에는 **유한한 합**에 대해 성립한다. 무한합에 대한 부등식을 얻으려면 양쪽 부분합 수열이 실제로 수렴해야 한다. 그 수렴을 보장하는 조건이 바로 절대수렴이다. 단순히 부등식을 무한 개의 항으로 형식적으로 확장한 것이 아니다.

## 10. Definition — Conditional convergence [BOARD]

A real series $\sum_{n=1}^{\infty}a_n$ is **conditionally convergent** if it converges but is not absolutely convergent:

$$\boxed{\sum a_n\text{ converges}\quad\text{and}\quad\sum|a_n|\text{ diverges}.}$$

### Example — The alternating harmonic series [BOARD]

Consider

$$\boxed{\sum_{n=1}^{\infty}\frac{(-1)^{n-1}}n=1-\frac12+\frac13-\frac14+\cdots.}$$

This series is **not** absolutely convergent because

$$\sum_{n=1}^{\infty}\left|\frac{(-1)^{n-1}}n\right|=\sum_{n=1}^{\infty}\frac1n$$

is the divergent harmonic series. To establish conditional convergence, it remains to prove that the original series converges.

## 11. Convergence of the alternating harmonic series [BOARD PROOF]

Let

$$s_m=\sum_{n=1}^{m}\frac{(-1)^{n-1}}n$$

be the sequence of partial sums.

For the **even partial sums**,

$$\begin{aligned}
s_{2k+2}-s_{2k}
&=\frac1{2k+1}-\frac1{2k+2}\\
&>0.
\end{aligned}$$

Thus the subsequence $(s_{2k})_{k\ge1}$ is strictly increasing. The even partial sums can be written as

$$s_{2k}=\left(1-\frac12\right)+\left(\frac13-\frac14\right)+\cdots+\left(\frac1{2k-1}-\frac1{2k}\right),$$

so $s_{2k}\ge0$. Moreover, grouping as

$$s_{2k}=1-\left(\frac12-\frac13\right)-\left(\frac14-\frac15\right)-\cdots-\left(\frac1{2k-2}-\frac1{2k-1}\right)-\frac1{2k}$$

shows that $s_{2k}\le1$.

Therefore $(s_{2k})$ is increasing and bounded above. By the Monotone Convergence Theorem, there exists $s\in\mathbb R$ such that

$$\boxed{s_{2k}\to s.}$$

Next, for the **odd partial sums**,

$$\boxed{s_{2k-1}=s_{2k}+\frac1{2k}.}$$

Since $1/(2k)\to0$, the arithmetic of limits gives

$$\boxed{s_{2k-1}\to s.}$$

Since the even and odd subsequences of $(s_m)$ converge to the same limit and together cover all terms, the full sequence $(s_m)$ converges to $s$. Hence

$$\boxed{\sum_{n=1}^{\infty}\frac{(-1)^{n-1}}n\text{ converges}.}$$

As its absolute-value series diverges, the alternating harmonic series is **conditionally convergent**. $\square$

> [!note] Editorial note — Clarification of the photographed proof
> The board explicitly computes $s_{2k+2}-s_{2k}>0$, bounds the even partial sums by $1$, applies the Monotone Convergence Theorem, and uses $s_{2k-1}=s_{2k}+1/(2k)$ to connect the odd subsequence. The grouped display of nonnegative even sums above is a clear expansion of the photographed schematic sums; it is not an additional theorem.

> [!note] 해설 — 왜 짝수 부분합과 홀수 부분합을 분리하는가?
> 원래 부분합 수열은 증가나 감소로 단조적이지 않지만, **짝수 번째 부분합**은 증가한다. 그 부분수열의 수렴을 확보한 뒤 홀수 부분합과의 차이가 $1/(2k)\to0$이라는 사실을 이용하면 두 부분수열의 극한이 같아진다. 이 둘이 모든 부분합을 덮으므로 전체 급수가 수렴한다.
>
> 시험 서술에서는 "both even and odd subsequences converge to the same limit and exhaust all sufficiently late terms"라는 한 문장이 마지막 연결 근거가 된다.

## 12. Theorem — Alternating Series Test [STATED]

Let $(a_n)$ be a sequence of nonnegative real numbers such that

$$\boxed{a_{n+1}\le a_n\qquad\text{for all }n\in\mathbb N}$$

and

$$\boxed{\lim_{n\to\infty}a_n=0.}$$

Then the alternating series

$$\boxed{\sum_{n=1}^{\infty}(-1)^{n-1}a_n}$$

converges.

> [!important] Source limit — general proof not photographed
> The last supplied photograph shows the statement of the Alternating Series Test and a sketch of its alternating terms; it does **not** contain a complete proof of the general theorem. The previous alternating harmonic example is proved in the photographs, but its proof must not be represented as a photographed proof of the general theorem.

> [!note] 해설 — 핵심 가정
> 교대급수의 일반 판정법은 항의 부호가 번갈아 바뀐다는 외형만으로 성립하는 것이 아니다. $a_n\ge0$, $a_{n+1}\le a_n$, $a_n\to0$의 세 조건은 이 판정법을 적용하기 위한 충분조건이다. 세 조건을 확인하면 정리에 의해 급수의 수렴을 결론 낼 수 있다. 단조성이 실제 수렴 자체의 필요조건이라는 뜻은 아니다.

---

# IV. Conceptual Review and Exam Use [SUPPLEMENT]

## 13. Comparison-test directions

| Information established | Legitimate conclusion |
|---|---|
| $\lvert a_n\rvert\le b_n$ eventually, and $\sum b_n$ converges | $\sum a_n$ converges |
| $0\le a_n\le b_n$ eventually, and $\sum a_n=+\infty$ | $\sum b_n=+\infty$ |
| $\sum\lvert a_n\rvert$ converges | $\sum a_n$ converges |
| $\sum a_n$ converges | **Not necessarily** $\sum\lvert a_n\rvert$ converges |
| $a_n\to0$ | **Not sufficient** for $\sum a_n$ to converge |

> [!warning] Common logical pitfalls
> - The comparison-test inequality must be pointed in the **correct direction** relative to the known convergent/divergent series.
> - A comparison valid only from $n=N_0$ onward is sufficient; do not demand it for the first few terms.
> - For $\sum n/(n^2-2)$, the first term is negative, but the positive tail controls divergence to $+\infty$.
> - The general geometric-series proof using $1/|q|$ must treat $q=0$ separately.
> - $\sum a_n$ convergent does **not** imply absolute convergence; alternating harmonic series is the counterexample.
> - $\sum|a_n|$ divergent does **not** alone imply $\sum a_n$ divergent.
> - For an alternating series, decreasing positive magnitudes without tending to zero are not enough to apply the Alternating Series Test.

## 14. Logical dependencies

**Comparison and absolute convergence:**

$$\begin{gathered}
\sum b_n\text{ converges},\quad |a_n|\le b_n\text{ eventually}\\
\Downarrow\quad\text{(Comparison Test)}\\
\sum a_n\text{ converges}.
\end{gathered}$$

$$\begin{gathered}
\sum|a_n|\text{ converges}\\
\Downarrow\quad\text{(Comparison Test with }b_n=|a_n|\text{)}\\
\sum a_n\text{ converges}.
\end{gathered}$$

**Conditional convergence:**

$$\begin{gathered}
\sum a_n\text{ converges}\quad\text{but}\quad\sum|a_n|\text{ does not}\\
\Downarrow\\
\sum a_n\text{ converges conditionally}.
\end{gathered}$$

**Alternating harmonic series:**

$$\begin{gathered}
\text{Even partial sums: monotone and bounded}\\
\Downarrow\\
s_{2k}\to s,\qquad s_{2k-1}-s_{2k}\to0\\
\Downarrow\\
s_{2k-1}\to s,\quad\text{hence }s_m\to s.
\end{gathered}$$

## 15. Short English justifications for exercises

These templates are useful when a question asks to *find*, *determine*, or *show* a result using known theorems. Calculations and hypotheses must still be checked.

**Comparison with a convergent series:**

> For every $n\ge N_0$, we have $|a_n|\le b_n$. Since $\sum b_n$ converges, the Comparison Test implies that $\sum a_n$ converges.

**Comparison with a series diverging to $+\infty$:**

> For every $n\ge N_0$, we have $0\le a_n\le b_n$. Since $\sum a_n$ diverges to $+\infty$, the Comparison Test gives $\sum b_n=+\infty$.

**Ignoring finitely many exceptional terms:**

> The comparison holds for all sufficiently large $n$. Since deleting finitely many terms does not affect convergence, it is enough to study the corresponding tail series.

**Absolute convergence:**

> Since $\sum|a_n|$ converges, the series $\sum a_n$ converges absolutely and hence converges.

**Conditional convergence:**

> The original series converges, whereas the series of absolute values diverges. Thus the series is conditionally convergent.

**Alternating Series Test:**

> Since $a_n\ge0$, $a_{n+1}\le a_n$ for every $n$, and $a_n\to0$, the alternating series converges by the Alternating Series Test.

**Geometric series:**

> This is a geometric series with ratio $q$. Since $|q|<1$, it converges, and its sum from $n=1$ is $q/(1-q)$.

## 16. Theorem statements for independent proof practice

Only statements are repeated here; full proofs and hints are intentionally omitted.

1. **Comparison Test (convergence):** If $|a_n|\le b_n$ eventually and $\sum b_n$ converges, then $\sum a_n$ converges.
2. **Comparison Test (divergence):** If $0\le a_n\le b_n$ eventually and $\sum a_n=+\infty$, then $\sum b_n=+\infty$.
3. **Finite tails lemma:** For fixed $N$, deleting the first $N-1$ terms preserves convergence and divergence to $+\infty$.
4. **Geometric series:** For $q\in\mathbb R$, $\sum_{n=1}^{\infty}q^n$ converges iff $|q|<1$; in that case its sum equals $q/(1-q)$.
5. **Absolute convergence implies convergence.**
6. **Infinite-series triangle inequality:** If $\sum a_n$ converges absolutely, then $\big|\sum a_n\big|\le\sum|a_n|$.
7. **Alternating harmonic series:** $\sum_{n=1}^{\infty}(-1)^{n-1}/n$ converges but is not absolutely convergent.
8. **Alternating Series Test [STATED]:** If $a_n\ge0$, $a_{n+1}\le a_n$, and $a_n\to0$, then $\sum_{n=1}^{\infty}(-1)^{n-1}a_n$ converges.

---

# Source register — all ten supplied blackboard photographs

| Photograph | Time | Visible content | Section |
|---|---|---|---|
| `1000076458.jpg` | 13:17 | Comparison Test parts (1) and (2); Cauchy-criterion argument for part (1) | 2 |
| `1000076460.jpg` | 13:23 | Contradiction proof for part (2); convergent example $1/(2^n+n-4)$ | 2–3 |
| `1000076462.jpg` | 13:37 | Divergent example $n/(n^2-2)$; finite tails lemma; geometric series proposition and partial-sum identity begin | 4–6 |
| `1000076464.jpg` | 13:44 | Geometric sum formula; $q^{n+1}\to0$ via Bernoulli inequality | 6 |
| `1000076466.jpg` | 13:49 | $\lvert q\rvert\ge1$: Cauchy criterion failure for geometric series | 6 |
| `1000076467.jpg` | 14:01 | Absolute convergence definition, geometric example; absolute convergence implies convergence; triangle inequality statement | 7–9 |
| `1000076468.jpg` | 14:08 | Infinite-series triangle inequality proved via finite partial sums and limits | 9 |
| `1000076469.jpg` | 14:21 | Conditional convergence definition; alternating harmonic series and proof via even/odd partial sums | 10–11 |
| `1000076470.jpg` | 14:26 | Clearer repeated view of alternating harmonic argument, especially the bounded even partial sums | 11 |
| `1000076471.jpg` | 14:28 | Final connection of odd and even partial-sum limits; Alternating Series Test stated without proof | 11–12 |

> [!note] Source fidelity and editorial decisions
> The **11/24** lecture does not show a proof of the general Alternating Series Test. The finite-tails lemma appears as a statement, and its short proof is explicitly marked **[SUPPLEMENT]**. The separate $q=0$ case in the geometric proof is editorial because the photographed Bernoulli substitution involves $1/|q|$. The direct proof of Comparison Test Part (2) is a supplement, not a substitution for the professor's photographed contradiction argument. Repeated photographs of the alternating harmonic example are combined, and the original chronology is preserved here.

> [!note] v2 audit
> The recheck of the 14:08 and 14:26 photographs restores the signed-limit argument for the triangle inequality and the exact identity $s_{2k-1}=s_{2k}+1/(2k)$ used by the lecturer. Earlier versions used equivalent arguments or shifted odd indices. The absolute-convergence comparison shorthand is also explicitly annotated.
