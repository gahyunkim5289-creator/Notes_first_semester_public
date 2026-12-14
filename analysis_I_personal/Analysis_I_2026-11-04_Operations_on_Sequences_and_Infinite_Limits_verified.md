---
title: "Analysis I — Operations on Sequences, Limits, and Divergence to Infinity"
date: 2026-11-04
course: Analysis I
lecture: "II-3-2 Operations on Sequences and Limits; II-3-3 Divergence to Infinity"
tags:
  - mathematics/analysis
  - analysis-I
  - sequences
  - convergence
  - accumulation-points
  - limit-laws
  - sums
  - products
  - quotients
  - epsilon-N
  - divergence-to-infinity
  - lecture-notes
status: "Verified against 14 photographs (17:42–19:00); reciprocal-lemma inequality corrected; board content distinguished from supplements"
---

# Analysis I — Lecture Notes (4 November 2026)

> [!abstract] Source, scope, and notation
> This document reconstructs the **14 photographed blackboards from the Analysis I lecture of 4 November 2026**, taken between **17:42 and 19:00** (`1000076220.jpg`–`1000076233.jpg`). The notes preserve the lecturer's order and essential mathematical choices while turning abbreviated handwriting into complete English mathematical sentences. Korean explanations are added to explain the intention of the proofs. Repeated upper/lower-board material is merged.
>
> **Evidence labels:**
> - **[BOARD]** — Explicitly photographed definition, statement, example, or calculation.
> - **[BOARD PROOF]** — The proof strategy and essential inequalities are visible on the board; editorial English sentences connect them.
> - **[STATED]** — The theorem is photographed, but a complete proof is **not** visible in these photographs.
> - **[EXERCISE]** — Explicitly assigned as an exercise on the board; solutions, if given, are labelled separately.
> - **[SUPPLEMENT]** — Mathematical justification, clarification, or a complete proof added for study. It is **not** attributed to the lecturer.
> - **[REVIEW]** — Previously established theorem or definition, recalled because it is used in this lecture.
> - **[BOARD NOTATION / EDITORIAL]** — A photographed shorthand or small ambiguity is expanded or standardized, without changing the result.
>
> These photographs cannot recover unrecorded oral explanations. In particular, **the laws for infinite limits at the end of the lecture are photographed as statements, not full proofs**. Their proofs below, where present, are explicitly supplements.

> [!warning] Conventions
> - $\mathbb N=\{1,2,3,\ldots\}$; sequence indices begin at $1$.
> - $a_n$ is a term, whereas $(a_n)$ is a sequence.
> - $a_n\to a$ denotes convergence to a **finite real number** $a$; $a_n\to\pm\infty$ is a separate notion defined later.
> - In the theorem on finite limits, $a,b,c\in\mathbb R$. The quotient requires $b\ne0$; the board additionally assumes $b_n\ne0$ for all $n$ so that every quotient term is defined.
> - In formulas such as $\lim(a_n+b_n)=a+b$, the operation is applied **term by term**. The symbols $+\infty,-\infty$ are not real numbers.

## Lecture map — photographed order

1. Two contrasting examples: an unbounded alternating-interleaved sequence; the convergent sequence $a_n=(-1)^n/n$.
2. A bounded sequence with exactly one accumulation point converges — application of yesterday's characterization theorem; one **explicit exercise**.
3. **II-3-2:** Definition of sum, difference, scalar multiple, product, and quotient of real sequences.
4. Proposition: five finite-limit operation laws.
5. Proofs: sum ($\varepsilon/2$); product (boundedness and two tailored tolerances); scalar multiple and difference (reduce to proved rules); reciprocal lemma and quotient law.
6. **II-3-3:** Divergence to $+\infty$ and $-\infty$: definitions and examples $-n$ and $n^2$.
7. Remark and counterexample: unbounded above does **not** imply divergence to $+\infty$.
8. Operations with infinite limits: sums and products, with cases based on the signs of limits.

---

# I. From Accumulation Points to Convergence

**Photographs:** `1000076220.jpg` (17:42) and `1000076221.jpg` (17:46).

## 1. Example — An unbounded sequence is divergent [BOARD]

The board displays the sequence

$$
\boxed{1,\ \frac12,\ 2,\ \frac13,\ 3,\ \frac14,\ 4,\ \frac15,\ldots.}
$$

It alternates between an increasing integer subsequence and a decreasing positive reciprocal subsequence. One useful precise formula, consistent with the board, is

$$
\boxed{a_{2k+1}=k+1\quad(k\ge0),\qquad
 a_{2k}=\frac1{k+1}\quad(k\ge1).}
$$

For odd indices $2k+1$, we have $a_{2k+1}=k+1$, which becomes arbitrarily large. Hence $(a_n)$ is **not bounded above** and therefore is not bounded.

**Conclusion on the board:** The sequence does not converge because it is not bounded.

**[REVIEW]** Every convergent real sequence is bounded (established in the preceding lecture). Its contrapositive gives

$$
\boxed{(a_n)\text{ unbounded}\ \Longrightarrow\ (a_n)\text{ divergent}.}
$$

> [!note] 해설 — 왜 두 부분수열을 나누어 생각하는가?
> 짝수 번째 항들은 $0$ 쪽으로 움직이지만, 홀수 번째 항들은 계속 커진다. 수렴은 **모든 충분히 뒤쪽의 항**이 하나의 실수 근처에 있어야 하는 조건이다. 따라서 일부 항이 작아진다는 사실만으로는 충분하지 않다. 이 예시는 수열 전체의 유계성이 수렴의 필요조건임을 보여준다.

## 2. Example — $a_n=(-1)^n/n$ [BOARD]

Consider

$$
\boxed{a_n=\frac{(-1)^n}{n}.}
$$

The board states that this sequence is **convergent** and starts by showing it is bounded:

$$
|a_n|=\frac1n\le1\qquad(n\in\mathbb N).
$$

The lecturer then uses the previous day's characterization theorem:

**[REVIEW] Characterization of convergence.** A real sequence is convergent **if and only if** it is bounded and has precisely one accumulation point.

The proof on the board focuses on excluding any nonzero accumulation point.

### Proof — No nonzero number can be an accumulation point [BOARD PROOF]

**Claim.** There is no accumulation point $a\ne0$ of the sequence $(a_n)$.

**Proof.** Suppose for contradiction that $a\ne0$ is an accumulation point. Since $|a|>0$, choose $N\in\mathbb N$ so large that

$$
N>\frac2{|a|}.
$$

For every $n\ge N$, we then have

$$
|a_n|=\frac1n\le\frac1N<\frac{|a|}{2}.
$$

By the reverse triangle inequality,

$$
\begin{aligned}
|a_n-a|
&\ge\bigl||a|-|a_n|\bigr|\\
&=|a|-|a_n|\\
&>\frac{|a|}{2}
\qquad(n\ge N).
\end{aligned}
$$

Set $\varepsilon_0=|a|/2>0$. We have shown that **no** $n\ge N$ satisfies $|a_n-a|<\varepsilon_0$. This contradicts the definition that $a$ is an accumulation point.

Consequently, the sequence has **at most one** accumulation point (the only possible one is $0$). $\square$

### Completion using a previous theorem [BOARD]

Because the sequence is bounded, the Bolzano–Weierstrass Theorem guarantees **at least one** accumulation point. The claim above eliminates every $a\ne0$. Therefore the sequence has **exactly one** accumulation point, and that point is $0$.

By the characterization theorem from the previous lecture, the sequence is convergent. Its limit must equal its unique accumulation point, so

$$
\boxed{\lim_{n\to\infty}\frac{(-1)^n}{n}=0.}
$$

> [!note] 해설 — 교수님은 왜 이런 증명을 했을까?
> 이 예시는 단순히 $|(-1)^n/n|=1/n$이라고 계산하고 끝내지 않는다. **어제의 정리(유계 + accumulation point 유일성 $\Leftrightarrow$ 수렴)**를 실제로 적용하는 사례다. 먼저 boundedness, 다음으로 **비영(非零) accumulation point 배제**, 이어서 Bolzano–Weierstrass로 존재 보장, 마지막으로 수렴 판정을 연결한다.
>
> $N$을 $2/|a|$보다 크게 선택하는 이유는 모든 뒤쪽 항이 $0$에서 $|a|/2$보다 가까워지게 만들기 위해서다. 그러면 $a\ne0$의 $|a|/2$-neighbourhood에는 뒤쪽 항이 전혀 들어갈 수 없다.

## 3. Exercise — Prove the limit directly from the definition [EXERCISE]

**Photographed instruction:**

> Show by definition that $\displaystyle\lim_{n\to\infty}a_n=0$.

Here $a_n=(-1)^n/n$ as above.

**Target, before solving:** Given an arbitrary $\varepsilon>0$, find $N\in\mathbb N$ such that, for every $n\ge N$,

$$
\left|\frac{(-1)^n}{n}-0\right|<\varepsilon.
$$

### [SUPPLEMENT] Solution — Direct $\varepsilon$–$N$ proof

**Proof.** Let $\varepsilon>0$ be arbitrary. By the Archimedean Property, choose $N\in\mathbb N$ satisfying $N>1/\varepsilon$. Then, for every $n\ge N$,

$$
\left|\frac{(-1)^n}{n}-0\right|
=\frac1n
\le\frac1N
<\varepsilon.
$$

Therefore $a_n\to0$. $\square$

> [!important] Two routes to the same claim
> - **[BOARD]** Apply yesterday's characterization theorem: boundedness $+$ exactly one accumulation point.
> - **[EXERCISE / SUPPLEMENT SOLUTION]** Apply the convergence definition directly.
>
> The first route illustrates the **newly established abstract theorem**. The second is much shorter for this particular sequence, and it practices choosing $N$ from $\varepsilon$.

---

# II-3-2. Operations on Sequences and Limits

**Photographs:** `1000076222.jpg`–`1000076227.jpg` (17:53–18:28).

## 4. Definition — Operations on real sequences [BOARD]

Let $(a_n)$ and $(b_n)$ be real sequences, and let $c\in\mathbb R$. Each operation is defined **termwise**:

| Operation           | Definition               | Meaning                                       |
| ------------------- | ------------------------ | --------------------------------------------- |
| **Sum**             | $(a_n)+(b_n):=(a_n+b_n)$ | Add corresponding terms                       |
| **Difference**      | $(a_n)-(b_n):=(a_n-b_n)$ | Subtract corresponding terms                  |
| **Scalar multiple** | $c(a_n):=(ca_n)$         | Multiply each term by $c$                     |
| **Product**         | $(a_n)(b_n):=(a_nb_n)$   | Multiply corresponding terms                  |
| **Quotient**        | $(a_n)/(b_n):=(a_n/b_n)$ | Divide corresponding terms; require $b_n\ne0$ |

The board gives a basic example:

$$
(n)_{n\in\mathbb N}+(1)_{n\in\mathbb N}
=(n+1)_{n\in\mathbb N}.
$$

> [!note] 해설 — 왜 operation을 먼저 정의하는가?
> 하나의 수열은 함수 $a:\mathbb N\to\mathbb R$처럼 생각할 수 있다. 두 수열을 더한다는 것은 **인덱스 $n$이 같은 두 항끼리 더해서 새로운 수열**을 만드는 것이다. 뒤의 정리는 이렇게 정의된 새 수열이 어떤 극한을 가지는지 말한다.

## 5. Proposition — Operations preserve finite limits [BOARD]

**Assumptions.** Suppose

$$
\lim_{n\to\infty}a_n=a\in\mathbb R,
\qquad
\lim_{n\to\infty}b_n=b\in\mathbb R.
$$

The board lists the following five claims.

### 5.1 Sum

$$
\boxed{\lim_{n\to\infty}(a_n+b_n)=a+b.}
$$

### 5.2 Difference

$$
\boxed{\lim_{n\to\infty}(a_n-b_n)=a-b.}
$$

### 5.3 Scalar multiplication

For every $c\in\mathbb R$,

$$
\boxed{\lim_{n\to\infty}(ca_n)=ca.}
$$

### 5.4 Product

$$
\boxed{\lim_{n\to\infty}(a_nb_n)=ab.}
$$

### 5.5 Quotient

Assume additionally that $b\ne0$ and that $b_n\ne0$ for every $n\in\mathbb N$. Then

$$
\boxed{\lim_{n\to\infty}\frac{a_n}{b_n}=\frac ab.}
$$

> [!warning] Why the condition $b\ne0$ matters
> The quotient of the *limits* $a/b$ is a real number only when $b\ne0$. The condition $b_n\ne0$ ensures every **term** $a_n/b_n$ is defined. The lecturer explicitly writes both requirements. The rule **cannot** simply be applied when $b=0$.

## 6. Proof of the sum rule [BOARD PROOF]

**Proposition.** If $a_n\to a$ and $b_n\to b$, then $a_n+b_n\to a+b$.

**Proof.** Let $\varepsilon>0$ be arbitrary.

Since $a_n\to a$, there exists $N_1\in\mathbb N$ such that

$$
|a_n-a|<\frac{\varepsilon}{2}
\quad\text{for every }n\ge N_1.
$$

Similarly, since $b_n\to b$, there exists $N_2\in\mathbb N$ such that

$$
|b_n-b|<\frac{\varepsilon}{2}
\quad\text{for every }n\ge N_2.
$$

Set

$$
\boxed{N=\max\{N_1,N_2\}.}
$$

For any $n\ge N$, both estimates hold simultaneously. Therefore, by the triangle inequality,

$$
\begin{aligned}
|(a_n+b_n)-(a+b)|
&=|(a_n-a)+(b_n-b)|\\
&\le|a_n-a|+|b_n-b|\\
&<\frac\varepsilon2+\frac\varepsilon2\\
&=\varepsilon.
\end{aligned}
$$

By the definition of convergence, $a_n+b_n\to a+b$. $\square$

> [!note] 해설 — 왜 $\varepsilon/2$를 택하는가?
> 우리는 최종적으로 **두 오차의 합**을 $\varepsilon$보다 작게 만들고자 한다. 삼각부등식 때문에 오차가 $|a_n-a|$와 $|b_n-b|$로 나뉘므로, 각각에게 $\varepsilon/2$의 허용량을 주면 된다. 여기서 $\varepsilon/2$는 별도의 공리가 아니라 **목표 부등식에서 거꾸로 설계한 값**이다.
>
> 서로 다른 두 수렴 조건에서 얻은 $N_1,N_2$가 같을 필요는 없다. $N=\max\{N_1,N_2\}$는 두 조건을 **같은 인덱스 $n$에 적용**할 수 있게 해 준다.

**English proof sentences to reuse:**

> Let $\varepsilon>0$ be arbitrary. By convergence, choose $N_1$ and $N_2$ such that the two estimates hold. Put $N=\max\{N_1,N_2\}$. Then, for every $n\ge N$, the triangle inequality yields the desired bound.

## 7. Proof of the product rule [BOARD PROOF]

**Proposition.** If $a_n\to a$ and $b_n\to b$, then $a_nb_n\to ab$.

### 7.1 Why the proof is more complicated

For a sum, subtraction gives exactly two independent errors. For a product, direct expansion can introduce a cross term. The lecturer instead uses the algebraic identity

$$
\boxed{a_nb_n-ab=a_n(b_n-b)+b(a_n-a).}
$$

This identity is correct because

$$a_n(b_n-b)+b(a_n-a)=a_nb_n-a_nb+ba_n-ab=a_nb_n-ab.$$

The triangle inequality gives

$$
\begin{aligned}
|a_nb_n-ab|
&\le|a_n(b_n-b)|+|b(a_n-a)|\\
&=|a_n|\,|b_n-b|+|b|\,|a_n-a|.
\end{aligned}
$$

Since $(a_n)$ converges, it is bounded. Choose **$M>0$** such that

$$|a_n|\le M\qquad\forall n\in\mathbb N.$$

Hence

$$
\boxed{|a_nb_n-ab|\le M|b_n-b|+|b|\,|a_n-a|.}
$$

### 7.2 Choosing the tolerances

**Proof.** Let $\varepsilon>0$ be arbitrary.

Since $a_n\to a$, there exists $N_1\in\mathbb N$ such that

$$
|a_n-a|<\frac{\varepsilon}{2(|b|+1)}
\quad(n\ge N_1).
$$

Since $b_n\to b$, there exists $N_2\in\mathbb N$ such that

$$
|b_n-b|<\frac{\varepsilon}{2M}
\quad(n\ge N_2).
$$

Put $N=\max\{N_1,N_2\}$. For every $n\ge N$,

$$
\begin{aligned}
|a_nb_n-ab|
&\le M|b_n-b|+|b|\,|a_n-a|\\
&<M\frac{\varepsilon}{2M}
  +|b|\frac{\varepsilon}{2(|b|+1)}\\
&=\frac\varepsilon2+
  \frac{|b|}{|b|+1}\frac\varepsilon2\\
&<\frac\varepsilon2+\frac\varepsilon2\\
&=\varepsilon.
\end{aligned}
$$

Therefore $a_nb_n\to ab$. $\square$

> [!note] 해설 — 교수님이 왜 두 개의 분모를 다르게 선택했는가?
> **먼저 얻고 싶은 식**은 $M|b_n-b|+|b||a_n-a|<\varepsilon$이다. 첫 번째 항에는 $M$이 곱해지므로 $|b_n-b|<\varepsilon/(2M)$로 만들고, 두 번째 항에는 $|b|$가 곱해지므로 $|a_n-a|<\varepsilon/[2(|b|+1)]$로 만든다. $+1$은 $b=0$일 때도 분모가 양수이도록 하고, 동시에 $|b|/(|b|+1)<1$을 보장한다. 이것은 교수님의 선택을 **목표 부등식에서 역으로 해석**한 해설이지, 사진에 적힌 별도 설명은 아니다.

> [!warning] Editorial detail
> The theorem that convergent sequences are bounded allows a bound $|a_n|\le M$ with **$M>0$**, for example by increasing any nonnegative bound if necessary. Positivity matters because the proof divides by $2M$.

## 8. Scalar multiplication and difference [BOARD PROOF / SHORT REDUCTIONS]

The board returns to claims (3) and (2) after proving the product rule.

### 8.1 Scalar multiplication

Let $c\in\mathbb R$. The constant sequence $(c,c,c,\ldots)$ converges to $c$. Since

$$
(ca_n)=(c)\,(a_n)
$$

term by term, the product rule gives

$$
\boxed{\lim_{n\to\infty}ca_n=ca.}
$$

This is the board's reduction of the scalar rule to the product rule.

### 8.2 Difference

The board observes

$$
(a_n)-(b_n)=(a_n)+(-1)(b_n).
$$

By scalar multiplication, $(-b_n)\to-b$. By the sum rule,

$$
\boxed{a_n-b_n\to a-b.}
$$

> [!note] 해설 — 왜 다시 직접 $\varepsilon$ 증명을 하지 않는가?
> 이미 증명한 정리들을 결합하면 같은 결론을 얻는다. `Difference = Sum + Scalar multiplication`, `Scalar multiplication = Product with a constant sequence`라는 구조를 사용하는 것이다. 이렇게 하면 새로운 오차 계산을 반복할 필요가 없다.

## 9. Lemma — The reciprocal of a sequence converges [BOARD PROOF]

The board proves the reciprocal step before completing the quotient rule.

**Lemma.** Suppose $b_n\to b\in\mathbb R$, with $b\ne0$ and $b_n\ne0$ for every $n$. Then

$$
\boxed{\frac1{b_n}\longrightarrow\frac1b.}
$$

### 9.1 First show the denominators stay away from zero

Because $b\ne0$, the number $|b|/2$ is positive. By convergence, choose $N_0\in\mathbb N$ such that

$$
|b_n-b|<\frac{|b|}{2}
\qquad(n\ge N_0).
$$

By the reverse triangle inequality,

$$
|b_n|\ge|b|-|b_n-b|>
|b|-\frac{|b|}{2}=\frac{|b|}{2}.
$$

Thus

$$
\boxed{|b_n|>\frac{|b|}{2}>0\qquad(n\ge N_0).}
$$

This is the crucial technical step: division by $b_n$ becomes **uniformly controlled** for sufficiently large indices.

### 9.2 Estimate the reciprocal error

For $n\ge N_0$,

$$
\begin{aligned}
\left|\frac1{b_n}-\frac1b\right|
&=\left|\frac{b-b_n}{bb_n}\right|\\
&=\frac{|b_n-b|}{|b|\,|b_n|}\\
&\le\frac{2}{|b|^2}|b_n-b|.
\end{aligned}
$$

Now let $\varepsilon>0$ be arbitrary. Since $b_n\to b$, choose $N_1\in\mathbb N$ such that

$$
|b_n-b|<\frac{\varepsilon|b|^2}{2}
\qquad(n\ge N_1).
$$

Set

$$
N=\max\{N_0,N_1\}.
$$

For every $n\ge N$,

$$
\left|\frac1{b_n}-\frac1b\right|
\le\frac2{|b|^2}|b_n-b|
<\frac2{|b|^2}\frac{\varepsilon|b|^2}{2}
=\varepsilon.
$$

Therefore $1/b_n\to1/b$. $\square$

> [!note] 해설 — 왜 $|b|/2$를 먼저 선택하는가?
> 단순히 $b_n\to b$라고만 적으면 $1/|b_n|$이 얼마나 커질 수 있는지 아직 모른다. 먼저 $b_n$이 $0$으로부터 적어도 $|b|/2$만큼 떨어져 있음을 보장한다. 그다음에야 $1/(|b|\,|b_n|)\le 2/|b|^2$처럼 **일정한 계수**로 오차를 제한할 수 있다.
>
> 여기서 첫 번째 허용오차 $|b|/2$와 두 번째 허용오차 $\varepsilon|b|^2/2$는 서로 다른 목적을 갖는다. 처음 것은 **분모 확보**, 두 번째 것은 **최종 $\varepsilon$ 달성**이다.

## 10. Quotient rule — Reduction to the product rule [BOARD PROOF]

Since $(a_n)$ is convergent to $a$ and $(1/b_n)$ is convergent to $1/b$, the product rule yields

$$
\boxed{
\lim_{n\to\infty}\frac{a_n}{b_n}
=
\lim_{n\to\infty}\left(a_n\frac1{b_n}\right)
=a\cdot\frac1b
=\frac ab.
}
$$

The lecturer's order is significant: **first** prove a reciprocal lemma; **then** obtain the quotient law with the already proved product law.

---

# II-3-3. Divergence to Infinity

**Photographs:** `1000076228.jpg`–`1000076233.jpg` (18:43–19:00).

## 11. Definition — Divergence to positive infinity [BOARD]

Let $(a_n)$ be a real sequence. We say that $(a_n)$ **diverges to plus infinity**, written

$$
\lim_{n\to\infty}a_n=+\infty,
$$

if

$$
\boxed{
\forall M\in\mathbb R\ \exists N\in\mathbb N\
\forall n\ge N:\quad a_n>M.
}
$$

**English:** For every real threshold $M$, there exists an index $N$ after which **every** term is greater than $M$.

## 12. Definition — Divergence to negative infinity [BOARD]

We say that $(a_n)$ **diverges to minus infinity**, written

$$
\lim_{n\to\infty}a_n=-\infty,
$$

if

$$
\boxed{
\forall M\in\mathbb R\ \exists N\in\mathbb N\
\forall n\ge N:\quad a_n<M.
}
$$

**English:** For every real threshold $M$, there exists an index $N$ after which **every** term is smaller than $M$.

> [!note] 해설 — divergence와 divergence to $+\infty$는 다른 말이다
> 수열이 어떤 유한한 실수로 수렴하지 않는다면 *divergent*다. 그러나 $+\infty$로 발산하려면 **모든 충분히 뒤쪽 항**이 임의의 상한선보다 커져야 한다. 항들이 무한히 큰 값을 가끔 갖는 것만으로는 부족하다. $+\infty$는 실수값 극한이 아니라 위의 양화사 조건을 나타내는 기호다.

## 13. Examples — $a_n=-n$ and $b_n=n^2$ [BOARD PROOF]

### 13.1 $a_n=-n\to-\infty$

**Claim.** $\lim_{n\to\infty}(-n)=-\infty$.

**Proof.** Let $M\in\mathbb R$ be arbitrary. By the Archimedean Property choose $N\in\mathbb N$ with

$$N>|M|.$$

For every $n\ge N$,

$$
-n\le-N<-|M|\le M.
$$

Therefore $a_n<M$ for every $n\ge N$, so $a_n\to-\infty$. $\square$

### 13.2 $b_n=n^2\to+\infty$

**Claim.** $\lim_{n\to\infty}n^2=+\infty$.

**Proof.** Let $M\in\mathbb R$ be arbitrary. Choose $N\in\mathbb N$ such that

$$N>\sqrt{|M|}.$$

For every $n\ge N$,

$$
n^2\ge N^2>|M|\ge M.
$$

Therefore $n^2\to+\infty$. $\square$

**[BOARD NOTATION / EDITORIAL]** The lower-board demonstration uses an arbitrary real threshold and the magnitude $|M|$; the proof above normalizes the indices and inequalities into complete sentences without changing the method.

## 14. Remark — Divergence to $+\infty$ implies unboundedness above [BOARD]

**Remark.** If $a_n\to+\infty$, then $(a_n)$ is unbounded above.

**[SUPPLEMENT] One-line justification.** Given any proposed upper bound $M\in\mathbb R$, the definition of $a_n\to+\infty$ provides a sufficiently large $n$ with $a_n>M$. Therefore $M$ is not an upper bound. No real upper bound exists.

**The converse is false.** A sequence may be unbounded above and yet fail to diverge to $+\infty$.

## 15. Counterexample — Unbounded above, but not $+\infty$ [BOARD PROOF]

The board uses

$$
\boxed{a_n=n(1+(-1)^n).}
$$

The beginning is

$$
0,\ 4,\ 0,\ 8,\ 0,\ 12,\ 0,\ 16,\ldots
$$

and explicitly

$$
\boxed{
 a_n=\begin{cases}
 0,&n\text{ odd},\\
 2n,&n\text{ even}.
 \end{cases}
}
$$

**Why is it unbounded above?** For even indices, $a_{2k}=4k$, and $4k$ exceeds any fixed real bound for sufficiently large $k$.

**Why does it not diverge to $+\infty$?** The lecturer chooses the particular threshold $M=1$. To have $a_n\to+\infty$, there would need to exist $N$ such that

$$
\forall n\ge N:\ a_n>1.
$$

But for **every** $N$, one can choose an odd $n\ge N$, and then $a_n=0\le1$. Hence no such $N$ exists.

Therefore

$$
\boxed{(a_n)\text{ is unbounded above, but }a_n\not\to+\infty.}
$$

> [!note] 해설 — 부정하는 양화사 구조
> $+\infty$의 정의는 $\forall M\ \exists N\ \forall n\ge N$이다. 반례를 보일 때는 **하나의 $M$**만 골라도 충분하다. 이 사진에서는 $M=1$을 선택하고, 어떤 $N$ 뒤에서도 다시 $0$인 홀수 번째 항을 찾는다. 이는 수열이 큰 값을 *가끔* 갖는 것과, *결국 모든 값*이 커지는 것이 다르다는 뜻이다.

## 16. Theorem — Operations with infinite limits: sums [STATED]

**Photograph:** `1000076231.jpg` (18:55).

The board next states rules for the sums of real sequences in which at least one limit is infinite.

Let $a_n,b_n$ be real sequences. The photographed cases are:

1. If $a_n\to+\infty$ and $b_n\to+\infty$, then
   $$\boxed{a_n+b_n\to+\infty.}$$
2. If $a_n\to+\infty$ and $b_n\to b\in\mathbb R$, then
   $$\boxed{a_n+b_n\to+\infty.}$$
3. If $a_n\to-\infty$ and $b_n\to-\infty$, then
   $$\boxed{a_n+b_n\to-\infty.}$$
4. If $a_n\to-\infty$ and $b_n\to b\in\mathbb R$, then
   $$\boxed{a_n+b_n\to-\infty.}$$

These cases are **stated** in the final photographs. No full separate $M$–$N$ proof of each case is visible.

> [!note] [SUPPLEMENT] Why the first two positive cases are plausible
> In case (1), to force $a_n+b_n>M$, take $a_n>M/2$ and $b_n>M/2$ for all sufficiently large $n$. In case (2), because $b_n\to b$, it is eventually greater than $b-1$, so it suffices to force $a_n>M-(b-1)$. These are examples of *how one could prove* the statements; they are not photographed proofs.

> [!warning] [SUPPLEMENT] Not every expression with $\infty$ is covered
> The board's list does **not** claim a general result for $a_n\to+\infty$ and $b_n\to-\infty$. The formal expression $+\infty+(-\infty)$ does not determine a limit: for example, $n+(-n)=0$, whereas $2n+(-n)=n\to+\infty$. These are supplemental counterexamples, not board examples.

## 17. Theorem — Operations with infinite limits: products [STATED]

**Photographs:** `1000076232.jpg` (18:59) and `1000076233.jpg` (19:00). Some lines are represented on the board by horizontal strokes that refer back to the same first hypothesis; the cases are expanded here in complete form.

### 17.1 Both factors diverge to infinity

The board includes the following sign cases:

| $a_n$ | $b_n$ | Product $a_nb_n$ |
|---|---|---|
| $\to+\infty$ | $\to+\infty$ | $\to+\infty$ |
| $\to+\infty$ | $\to-\infty$ | $\to-\infty$ |
| $\to-\infty$ | $\to-\infty$ | $\to+\infty$ |

**[SUPPLEMENT]** The corresponding case $a_n\to-\infty$, $b_n\to+\infty$ also gives $a_nb_n\to-\infty$ by the commutativity of products, but it is not separately legible as a distinct line in the provided photographs.

### 17.2 One infinite limit and one nonzero finite limit

The board explicitly distinguishes the **sign** of $b$:

| $a_n$ | $b_n\to b$ | Product $a_nb_n$ |
|---|---|---|
| $\to+\infty$ | $b>0$ | $\to+\infty$ |
| $\to+\infty$ | $b<0$ | $\to-\infty$ |
| $\to-\infty$ | $b>0$ | $\to-\infty$ |
| $\to-\infty$ | $b<0$ | $\to+\infty$ |

The outcomes follow the usual sign rules, together with the fact that $b_n$ eventually keeps the sign of its nonzero real limit $b$.

> [!note] [SUPPLEMENT] Why the sign eventually stabilizes
> If $b>0$, convergence gives $|b_n-b|<b/2$ for all sufficiently large $n$, hence $b_n>b/2>0$. If $b<0$, use $|b_n-b|<|b|/2$ to obtain $b_n<b/2<0$. **One cannot use this argument for $b=0$.** This explanation is added to show why the photographed statements require $b>0$ or $b<0$.

### [SUPPLEMENT] A sample proof for an infinite-product law

**Claim.** If $a_n\to+\infty$ and $b_n\to b>0$, then $a_nb_n\to+\infty$.

**Proof.** Let $M\in\mathbb R$ be arbitrary. Since $b_n\to b>0$, there exists $N_1$ such that $b_n>b/2$ for $n\ge N_1$. Since $a_n\to+\infty$, choose $N_2$ such that

$$
a_n>\max\left\{0,\frac{2M}{b}\right\}
\qquad(n\ge N_2).
$$

For all $n\ge\max\{N_1,N_2\}$, both $a_n>0$ and $b_n>b/2>0$, so

$$
a_nb_n>a_n\frac b2>M.
$$

As $M$ was arbitrary, $a_nb_n\to+\infty$. $\square$

> [!warning] The case $b=0$ is **not** included
> If $a_n\to+\infty$ but $b_n\to0$, the product may have different behaviours. For example, with $a_n=n$, choosing $b_n=1/n$ gives $a_nb_n=1$, whereas $b_n=1/n^2$ gives $a_nb_n\to0$. This is additional context, **not** a claim written on the board.

---

# Proof Techniques — What This Lecture Adds

## 18. Technique A — Match two different thresholds [BOARD PROOFS]

In the sum, product, and reciprocal proofs, two conditions must hold at once:

$$
\begin{cases}
\text{Condition 1 holds for all }n\ge N_1,\\
\text{Condition 2 holds for all }n\ge N_2.
\end{cases}
$$

Choose

$$\boxed{N=\max\{N_1,N_2\}.}$$

Then both conditions hold for **the same** $n\ge N$.

**English:** *Put $N=\max\{N_1,N_2\}$. Then both estimates hold for every $n\ge N$.*

## 19. Technique B — Design $\varepsilon$ from the desired final bound [BOARD PROOFS + EXPLANATION]

The lecturer repeatedly chooses tolerances which appear sudden until the final inequality is considered:

| Proof | Final target | Chosen local tolerances |
|---|---|---|
| Sum | $|a_n-a|+|b_n-b|<\varepsilon$ | Each error $<\varepsilon/2$ |
| Product | $M|b_n-b|+|b|\,|a_n-a|<\varepsilon$ | $|b_n-b|<\varepsilon/(2M)$ and $|a_n-a|<\varepsilon/[2(|b|+1)]$ |
| Reciprocal | $\frac2{|b|^2}|b_n-b|<\varepsilon$ | $|b_n-b|<\varepsilon|b|^2/2$ |
| Reciprocal (preliminary) | Ensure $1/|b_n|$ is bounded eventually | $|b_n-b|<|b|/2$ |

> [!note] 해설 — 'choose'는 정의를 바꾸는 것이 아니다
> 수렴의 정의는 **모든 양수 허용오차**에 대해 충분히 큰 인덱스의 존재를 보장한다. 따라서 최종 목표에서 역으로 계산해 얻은 양수 $\delta$가 있다면 그 값을 허용오차로 대입할 수 있다. 이것은 임의적인 삽입이 아니라 $\forall\delta>0$의 적용이다.

## 20. Technique C — Reduce a new law to an old one [BOARD]

The board uses the dependency chain

$$
\begin{array}{c}
\text{Sum rule and Product rule}\\[4pt]
\downarrow\\[4pt]
\text{Scalar multiplication (product with a constant)}\\[4pt]
\downarrow\\[4pt]
\text{Difference (sum plus $-1$ times a sequence)}
\end{array}
$$

and separately

$$
\text{Reciprocal lemma }\bigl(1/b_n\to1/b\bigr)
\quad+\quad\text{Product rule}
\quad\Longrightarrow\quad\text{Quotient rule}.
$$

> [!note] 해설
> 다섯 가지 법칙 각각에 대해 처음부터 $\varepsilon$ 증명을 다시 만드는 대신, 교수님은 일부를 먼저 증명하고 나머지를 **이미 증명한 결과로 환원**했다. 이것이 강의에서의 논리적 순서다.

---

# Explicit Exercise and Review Checklist

## 21. Exercise ledger — What was actually assigned?

| Photograph | Board instruction | Status |
|---|---|---|
| `1000076221.jpg` | **EXERCISE: Show by definition that $\lim a_n=0$**, referring to $a_n=(-1)^n/n$ | **[EXERCISE]**; independent answer provided in §3 as **[SUPPLEMENT]** |

**No other visible text in the 14 photographs is labelled `EXERCISE`.** Questions below are suggested review prompts, **not** lecturer-assigned homework.

## 22. [SUPPLEMENT] Self-check prompts (not board exercises)

1. Explain why the odd-indexed terms of $1,\frac12,2,\frac13,3,\ldots$ prevent convergence.
2. Without using the characterization theorem, prove $(-1)^n/n\to0$ directly.
3. In the sum-rule proof, explain **which quantified statement** allows us to substitute $\varepsilon/2$ for a generic positive tolerance.
4. In the product-rule proof, derive the identity $a_nb_n-ab=a_n(b_n-b)+b(a_n-a)$ and explain the role of $M>0$.
5. In the reciprocal proof, explain exactly why $b\ne0$ is needed and why one first proves $|b_n|>|b|/2$.
6. Negate the definition $a_n\to+\infty$ and use the result with the even/odd counterexample.
7. Explain why the sign of $b$ matters in the finite-nonzero-factor infinite product theorem.

## 23. Compact revision sheet

| Topic                    | Precise conclusion                             | Proof ingredient                                                            |     |     |     |                |
| ------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------- | --- | --- | --- | -------------- |
| Convergent real sequence | Must be bounded                                | **[REVIEW]** previous lecture                                               |     |     |     |                |
| $(-1)^n/n$               | Limit $0$                                      | B–W + unique accumulation point on board; direct $\varepsilon$–$N$ exercise |     |     |     |                |
| Sum                      | $a_n\to a, b_n\to b\Rightarrow a_n+b_n\to a+b$ | Triangle inequality, $\varepsilon/2$                                        |     |     |     |                |
| Difference               | $a_n-b_n\to a-b$                               | Sum + scalar multiple                                                       |     |     |     |                |
| Scalar multiple          | $ca_n\to ca$                                   | Product with constant sequence                                              |     |     |     |                |
| Product                  | $a_nb_n\to ab$                                 | Boundedness + split identity                                                |     |     |     |                |
| Reciprocal               | $1/b_n\to1/b$ for $b\ne0$                      | $                                                                           | b_n | >   | b   | /2$ eventually |
| Quotient                 | $a_n/b_n\to a/b$ for $b\ne0$                   | Reciprocal + product                                                        |     |     |     |                |
| Divergence $+\infty$     | $\forall M\ \exists N\ \forall n\ge N:\ a_n>M$ | Arbitrarily high eventual lower threshold                                   |     |     |     |                |
| Divergence $-\infty$     | $\forall M\ \exists N\ \forall n\ge N:\ a_n<M$ | Arbitrarily low eventual upper threshold                                    |     |     |     |                |
| Counterexample           | $n(1+(-1)^n)$ not $\to+\infty$                 | Every tail contains an odd $n$ with value $0$                               |     |     |     |                |
| Infinite sums            | Same-sign infinities or infinity plus finite   | **[STATED]** on board                                                       |     |     |     |                |
| Infinite products        | Sign-dependent rules                           | **[STATED]** on board                                                       |     |     |     |                |

---

# Appendix A. Source Register — All 14 Photographs

> [!info] Chronology and repeated blackboards
> Filenames are in photographic order. Some pictures include the preceding board in the upper or lower portion; their repeated content has been consolidated. Times below come from the timestamps visibly imprinted on the supplied images.

| # | Filename | Time | Newly visible material / continuation |
|---:|---|---|---|
| 1 | `1000076220.jpg` | 17:42 | Unbounded interleaved sequence; $(-1)^n/n$ bounded; nonzero accumulation point contradiction begins |
| 2 | `1000076221.jpg` | 17:46 | At most one accumulation point + bounded implies exactly one; convergence to $0$; explicit **EXERCISE** to prove by definition |
| 3 | `1000076222.jpg` | 17:53 | II-3-2: termwise definitions of sum, difference, scalar multiple, product, quotient; $(n)+(1)=(n+1)$; finite-limit proposition starts |
| 4 | `1000076223.jpg` | 17:58 | Finite-limit rules (2)–(5), including quotient hypotheses $b_n\ne0$, $b\ne0$ |
| 5 | `1000076224.jpg` | 18:05 | Full $\varepsilon/2$ sum proof; $N=\max\{N_1,N_2\}$ |
| 6 | `1000076225.jpg` | 18:15 | Product proof, bounded $|a_n|\le M$, algebraic splitting, two special tolerances |
| 7 | `1000076226.jpg` | 18:23 | Scalar rule via constant sequence, difference via $-1$, quotient's reciprocal lemma begins |
| 8 | `1000076227.jpg` | 18:28 | Reciprocal lemma: lower bound for $|b_n|$, reciprocal error, final threshold, quotient proof conclusion |
| 9 | `1000076228.jpg` | 18:43 | II-3-3: quantified definitions of divergence to $\pm\infty$; examples $-n$ and $n^2$ |
| 10 | `1000076229.jpg` | 18:48 | Remark: $+\infty$ implies unbounded above but not conversely; example $n(1+(-1)^n)$ begins |
| 11 | `1000076230.jpg` | 18:50 | Counterexample completed using $M=1$ and arbitrarily late odd indices |
| 12 | `1000076231.jpg` | 18:55 | Theorem: infinite-limit sum laws, same-sign infinities and infinity plus finite limits |
| 13 | `1000076232.jpg` | 18:59 | Theorem: infinite-limit product laws, positive infinite factor and sign cases; infinite-by-infinite cases |
| 14 | `1000076233.jpg` | 19:00 | Completion of negative-infinite-factor product sign cases; some repeated upper-board statements |

# Appendix B. Verification Notes — Fidelity and Ambiguities

1. **Source boundaries.** The 14 photographs cover 17:42–19:00 on 4 November 2026. No unphotographed later material is inferred from the headings.
2. **Opening sequence indices.** The board displays the initial values and writes formulas $a_{2k+1}=k+1$, $a_{2k}=1/(k+1)$. The different valid index ranges ($k\ge0$ and $k\ge1$) are made explicit here.
3. **Opening alternating-sequence proof.** The board proves that no $a\ne0$ can be an accumulation point. It then combines **boundedness** with Bolzano–Weierstrass to obtain **exactly one** accumulation point and uses the previous day's characterization theorem. The direct definition proof is marked `EXERCISE`; its answer here is clearly supplementary.
4. **Sum and product proofs.** The board's exact characteristic choices are retained: $\varepsilon/2$, $N=\max\{N_1,N_2\}$, $|a_n|\le M$, $\varepsilon/[2(|b|+1)]$, and $\varepsilon/(2M)$.
5. **Reciprocal lemma.** The board's key lower bound $|b_n|>|b|/2$ and the estimate $2|b_n-b|/|b|^2$ are retained. The notation $N_0,N_1$ is normalized so the two different tolerances are unambiguous.
6. **Infinite limits.** The final sum/product rules are **statements**, not visibly worked $M$–$N$ proofs. Supplementary motivations are marked as such.
7. **Last photograph's handwriting.** The shorthand horizontal strokes on the products board are read as repeating the relevant $a_n\to\pm\infty$ hypothesis. The sign-case table records the discernible cases, with a logically symmetric missing variant explicitly tagged supplemental rather than attributed to the board.
8. **Quotient hypotheses.** Both $b_n\ne0$ for all $n$ and $b\ne0$ occur on the board. They are not silently weakened or omitted.
9. **Exact wording.** English paragraphs are reconstructions, not verbatim transcripts. Mathematical meaning and distinctive proof choices are preserved; the notes do not imply that the professor spoke the Korean explanatory paragraphs.
10. **[VERIFIED CORRECTION] Reciprocal lemma, §9.2.** In the estimate $|1/b_n-1/b| \le (2/|b|^2)|b_n-b|$, the non-strict sign $\le$ is necessary: if $b_n=b$, both sides are zero. This is also the symbol photographed on the board. The next estimate remains strict, owing to the chosen $\varepsilon$-bound on $|b_n-b|$.
11. **No invented exercises.** There is one photographed `EXERCISE` (direct proof of $(-1)^n/n\to0$). The later self-check questions are editorial and labelled **[SUPPLEMENT]**.

> [!summary] One-sentence lecture overview
> The lecture first applies preceding lecture's accumulation-point criterion for convergence, then proves the five familiar finite-limit laws using **error control and synchronized thresholds**, and finally defines divergence to $\pm\infty$ and states the corresponding sign-sensitive laws for sums and products.
