---
title: "Analysis I — Nested Intervals, Bolzano–Weierstrass, Limits, and Convergence"
date: 2026-11-03
course: Analysis I
lecture: "II-2 (continued), II-3 Limits"
tags:
  - mathematics/analysis
  - analysis-I
  - nested-interval-property
  - bolzano-weierstrass
  - accumulation-points
  - limits
  - convergence
  - epsilon-N
  - monotone-convergence
  - subsequences
  - supremum
  - lecture-notes
status: "Verified against all 14 blackboard photographs; one board threshold discrepancy explicitly annotated; source-grounded proofs separated from supplements"
---

# Analysis I — Lecture Notes (3 November 2026)

> [!abstract] Scope and source convention
> These notes reconstruct the **entire photographed Analysis I lecture of 3 November 2026**, from **13:07 to 14:30**, using the **14 blackboard photographs** `1000076170.jpg`–`1000076183.jpg`. They follow the structure of the 27–28 October Obsidian Markdown notes: English mathematical exposition and proof sentences, with Korean explanations of motivation, quantifiers, and proof strategy.
>
> - **[BOARD]** — A definition, theorem, example, assertion, or argument actually visible in the photographs. English prose may be expanded for readability, but the mathematical content is source-grounded.
> - **[BOARD PROOF]** — The key argument and its proof direction are visibly developed on the board. Minor grammatical repairs and standard notation are editorial.
> - **[STATED]** — The board gives the result, but not a complete independent proof in the available photographs.
> - **[EXERCISE]** — Explicitly labelled as an exercise by the lecturer. Here the **decreasing case of the Monotone Convergence Theorem** is marked `2) EXERCISE`.
> - **[SUPPLEMENT]** — A separate mathematical explanation, missing justification, alternative proof, or completion supplied for study. **It is not presented as something the lecturer necessarily wrote or said.**
> - **[REVIEW]** — A prerequisite from earlier lectures, included to make today's notes self-contained.
>
> Repeated upper-board material in later photographs has been merged rather than counted twice. The source register at the end maps every image to its content. **The last photographed theorem is completed on the board**; there is no need to invent subsequent material.

> [!warning] Notation and source fidelity
> - Throughout, $\mathbb N=\{1,2,3,\ldots\}$, and sequences are indexed from $1$.
> - $(a_n)$ denotes a sequence, whereas $a_n$ denotes one term.
> - In the Nested Interval Property, $I_n=[u_n,v_n]$ with $u_n\le v_n$. Closed intervals are essential.
> - In the Bolzano–Weierstrass proof, the board sometimes uses the letter $a$ for the common point of all intervals; these notes use **$\alpha$** to distinguish it from the sequence $(a_n)$.
> - The board uses $m$ both for a lower bound and occasionally for a sequence index. We distinguish indices as $n,j,k$ where necessary, without changing the proof.
> - An **accumulation point** is understood in the sequence sense defined in the previous lecture: arbitrarily late terms occur arbitrarily close to it. This is not the same as the accumulation-point definition for an arbitrary set without multiplicities.

## Lecture map — order of the 14 photographs

1. **II-2. Lemma 4 — Nested Interval Property:** Completion of the proof begun on 28 October.
2. **Theorem — Every bounded sequence has an accumulation point:** Bolzano–Weierstrass via interval bisection.
3. **II-3. Limits — Definition:** The $\varepsilon$–$N$ definition of convergence.
4. **Example:** $a_n=1/n\to0$, with three numerical $\varepsilon$ choices and an Archimedean proof.
5. **Fact and theorem:** A limit is an accumulation point; a convergent sequence has exactly one accumulation point.
6. **Corollary and definition:** Uniqueness of the limit; divergent sequences; $(-1)^n$.
7. **Monotone Convergence Theorem:** Increasing case proved both ways; decreasing case assigned as an exercise; example $a_n=n$.
8. **Fact — Subsequences of convergent sequences:** They converge to the same limit.
9. **Theorem — Characterization of convergence:** A real sequence converges iff it is bounded and has exactly one accumulation point; both directions proved.

---

# II-2. Accumulation Points — Completion

**Photographs:** `1000076170.jpg`–`1000076172.jpg` (13:07–13:24).

## 1. Lemma 4 — Nested Interval Property [BOARD PROOF]

### Statement

Let $(I_n)_{n\in\mathbb N}$ be a sequence of **nonempty closed intervals**

$$I_n=[u_n,v_n],\qquad u_n,v_n\in\mathbb R,\quad u_n\le v_n,$$

such that

$$\boxed{I_{n+1}\subseteq I_n\qquad\text{for every }n\in\mathbb N.}$$

Then

$$\boxed{\bigcap_{n=1}^{\infty}I_n\ne\varnothing.}$$

In words: **Every nested sequence of nonempty closed intervals has a common point.**

### [REVIEW] The part established in the previous lecture

The nesting condition implies

$$u_n\le u_{n+1}\le v_{n+1}\le v_n.$$

Define the set of left endpoints

$$S:=\{u_n:n\in\mathbb N\}.$$

The set $S$ is nonempty, since $u_1\in S$. It is bounded above by $v_1$, since $I_n\subseteq I_1$ gives $u_n\le v_1$ for every $n$.

By the Supremum Property, there exists

$$\boxed{\alpha:=\sup S\in\mathbb R.}$$

The **28 October photographed proof stopped at this point**. Today's first photograph shows the continuation and completion.

### Proof — completion visible on 3 November [BOARD PROOF]

Fix an arbitrary $m\in\mathbb N$. We want to show that

$$\alpha\in I_m=[u_m,v_m].$$

This is equivalent to showing both

$$u_m\le\alpha\qquad\text{and}\qquad\alpha\le v_m.$$

**First inequality.** Since $u_m\in S$ and $\alpha=\sup S$ is an upper bound of $S$,

$$\boxed{u_m\le\alpha.}$$

**Second inequality.** We claim that $v_m$ is an upper bound of the **entire** set $S$. Let $k\in\mathbb N$ be arbitrary.

**Case 1: $k\le m$.** Since the left endpoints are increasing,

$$u_k\le u_m\le v_m.$$

**Case 2: $k>m$.** By nesting, $I_k\subseteq I_m$. Because $u_k\in I_k$, we obtain

$$u_k\in I_m,\qquad\text{hence}\qquad u_k\le v_m.$$

Thus $u_k\le v_m$ for every $k\in\mathbb N$. Therefore $v_m$ is an upper bound of $S$.

Since $\alpha=\sup S$ is the **least upper bound** of $S$,

$$\boxed{\alpha\le v_m.}$$

Combining the two inequalities gives

$$u_m\le\alpha\le v_m,$$

so $\alpha\in I_m$. As $m$ was arbitrary,

$$\boxed{\alpha\in\bigcap_{m=1}^{\infty}I_m.}$$

Hence the intersection is nonempty. $\square$

> [!note] 해설 — 왜 $\alpha=\sup\{u_n\}$을 선택하는가?
> 우리가 원하는 것은 **모든 구간에 동시에 들어가는 하나의 점**이다. 모든 왼쪽 끝점보다 오른쪽에 있도록 $\alpha$를 supremum으로 선택하면 $u_m\le\alpha$는 즉시 나온다. 어려운 부분은 $\alpha\le v_m$이다. 이를 위해 **고정된 오른쪽 끝점 $v_m$이 모든 왼쪽 끝점의 upper bound**임을 증명한다. 그 순간 *least upper bound*의 정의로 $\alpha\le v_m$가 따라온다.

> [!important] English proof sentences worth learning
> *Fix $m\in\mathbb N$. Since $u_m\in S$, we have $u_m\le\alpha$.*
>
> *We claim that $v_m$ is an upper bound of $S$. Let $k\in\mathbb N$ be arbitrary and distinguish the cases $k\le m$ and $k>m$.*
>
> *Since $\alpha$ is the least upper bound of $S$, it follows that $\alpha\le v_m$.*

---

## 2. Theorem — Every Bounded Sequence Has an Accumulation Point [BOARD PROOF]

**Common name:** **Bolzano–Weierstrass Theorem**, in its accumulation-point formulation.

### Statement

**Theorem.** Every bounded sequence of real numbers has at least one accumulation point.

Equivalently, if $(a_n)_{n\in\mathbb N}$ is bounded, then there exists $\alpha\in\mathbb R$ such that

$$\boxed{\forall\varepsilon>0\ \forall N\in\mathbb N\ \exists n\ge N:\ |a_n-\alpha|<\varepsilon.}$$

> [!note] 해설 — what must be constructed?
> 단순히 수열의 항이 어느 구간 안에 있다는 사실만으로는 특정한 accumulation point를 알 수 없다. 교수님의 전략은 **수열의 항이 무한히 많이 남아 있는 닫힌구간을 반복적으로 반으로 나누고**, 그 구간들의 공통 원소를 찾는 것이다. 구간 길이가 $0$으로 줄어들기 때문에 그 공통 원소 근처에 수열의 항이 반드시 존재한다.

### Proof, Part A — Start with a bounded interval [BOARD PROOF]

Let $(a_n)$ be a bounded sequence. Then there exist $m,M\in\mathbb R$ such that

$$m\le a_n\le M\qquad\text{for every }n\in\mathbb N.$$

Set

$$\boxed{I_1:=[m,M].}$$

Every term belongs to $I_1$. In particular,

$$\forall N\in\mathbb N\ \exists n\ge N:\ a_n\in I_1.\tag{*}$$

The board marks this property as $(*)$: **there are sequence terms in $I_1$ beyond every index threshold**.

### Proof, Part B — Bisect and retain the infinite tail property [BOARD PROOF]

Let

$$c_1:=\frac{m+M}{2}.$$

Bisect $I_1$ into the two closed halves

$$I_1'=[m,c_1],\qquad I_1''=[c_1,M].$$

At least one of these halves satisfies property $(*)$:

$$\forall N\in\mathbb N\ \exists n\ge N:\ a_n\in I_1'$$

or

$$\forall N\in\mathbb N\ \exists n\ge N:\ a_n\in I_1''.$$

Choose one half satisfying $(*)$ and call it $I_2$.

Repeat the same procedure: bisect $I_2$, retain a closed half satisfying $(*)$, and call it $I_3$. Continue inductively.

We obtain closed, nonempty intervals

$$\boxed{I_1\supseteq I_2\supseteq I_3\supseteq\cdots}$$

such that **each $I_k$ satisfies $(*)$** and

$$\boxed{\operatorname{length}(I_k)=\frac{M-m}{2^{k-1}}.}$$

> [!note] [SUPPLEMENT] Why must at least one half satisfy $(*)$?
> Suppose neither half contained terms at arbitrarily large indices. Then there would be thresholds $N_1,N_2$ after which no terms belong to the first or second half. Beyond $\max\{N_1,N_2\}$, no terms could belong to their union $I_1$, contradicting $(*)$. This is the justification for the board's statement *“At least one half satisfies (*)”*; the separate contradiction argument is supplied here for clarity.

### Proof, Part C — Apply the Nested Interval Property [BOARD PROOF]

By the Nested Interval Property, there exists $\alpha\in\mathbb R$ such that

$$\boxed{\alpha\in I_k\qquad\text{for every }k\in\mathbb N.}$$

We show that $\alpha$ is an accumulation point of $(a_n)$.

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary.

Choose $k\in\mathbb N$ sufficiently large that

$$\boxed{\frac{M-m}{2^{k-1}}<\varepsilon.}$$

Because $I_k$ satisfies $(*)$, there exists $n\ge N$ such that $a_n\in I_k$.

Since both $a_n$ and $\alpha$ belong to the same interval $I_k$,

$$\begin{aligned}
|a_n-\alpha|
&\le\operatorname{length}(I_k)\\
&=\frac{M-m}{2^{k-1}}\\
&<\varepsilon.
\end{aligned}$$

Thus, for arbitrary $\varepsilon>0$ and $N\in\mathbb N$, we have found $n\ge N$ with $|a_n-\alpha|<\varepsilon$.

Therefore $\alpha$ is an accumulation point of $(a_n)$. $\square$

> [!note] [SUPPLEMENT] Why can we choose such a $k$?
> The length is halved at each step. More formally, $2^{k-1}\ge k$ for $k\ge1$, so the Archimedean Property allows us to take $k$ large enough that $2^{k-1}>(M-m)/\varepsilon$. When $M=m$, the interval length is already zero. The board uses the existence of sufficiently large $k$ without spelling out this auxiliary inequality.

> [!important] Two different quantifiers in this proof
> **Accumulation:** $\forall\varepsilon>0\ \forall N\ \exists n\ge N$. We only need **one suitable term after each prescribed $N$**, not all terms after $N$. This is why retaining a half containing arbitrarily late terms is sufficient.

---

# II-3. Limits

**Photographs:** `1000076173.jpg`–`1000076183.jpg` (13:29–14:30).

## 3. Definition — Convergence of a Real Sequence [BOARD]

**Definition.** A sequence $(a_n)_{n\in\mathbb N}$ **converges** to $\ell\in\mathbb R$ if

$$\boxed{
\forall\varepsilon>0\ \exists N\in\mathbb N\ \forall n\ge N:\
a_n\in(\ell-\varepsilon,\ell+\varepsilon).
}$$

Equivalently,

$$\boxed{
\forall\varepsilon>0\ \exists N\in\mathbb N\ \forall n\ge N:\
|a_n-\ell|<\varepsilon.
}$$

We write

$$\boxed{\ell=\lim_{n\to\infty}a_n}$$

and say that **$\ell$ is the limit of $(a_n)$**.

### Meaning of the definition

For every prescribed neighbourhood radius $\varepsilon>0$, we can find an index $N$ such that **all terms from $N$ onward** lie inside the interval $(\ell-\varepsilon,\ell+\varepsilon)$.

> [!note] 해설 — accumulation point와 수렴은 어떻게 다른가?
> - **Accumulation point:** $\forall\varepsilon>0\ \forall N\ \exists n\ge N:\ |a_n-\ell|<\varepsilon$.
> - **Convergence:** $\forall\varepsilon>0\ \exists N\ \forall n\ge N:\ |a_n-\ell|<\varepsilon$.
>
> Accumulation point에서는 $N$이 주어진 뒤 **그 이후에 가까운 항 하나**를 찾으면 된다. 수렴에서는 어떤 $N$을 정한 뒤 **그 이후의 모든 항**이 가까워야 한다. $\forall N\exists n$과 $\exists N\forall n$은 서로 다른 명제다.

> [!important] Proof template in English
> *Let $\varepsilon>0$ be arbitrary. We shall find $N\in\mathbb N$ such that $|a_n-\ell|<\varepsilon$ for every $n\ge N$.*

---

## 4. Example — The Sequence $a_n=1/n$ [BOARD]

The board lists the terms

$$1,\quad\frac12,\quad\frac13,\quad\frac14,\quad\frac15,\quad\ldots,\quad\frac1{10},\ldots$$

and their decimal approximations, illustrating that the terms approach $0$.

### Numerical $\varepsilon$-neighbourhood discussion [BOARD]

- If $\varepsilon=1$, the neighbourhood of $0$ is $(-1,1)$. The board chooses **$N=2$**: for $n\ge2$, $0<1/n<1$.
- If $\varepsilon=0.1$, the neighbourhood is $(-0.1,0.1)$. The board states **$N=11$**, but its explanatory phrase says **“for $n\ge12$”**. These thresholds are inconsistent as written on the board. **[EDITORIAL CORRECTION]** $N=11$ is valid: for every $n\ge11$, $0<1/n\le1/11<0.1$.
- If $\varepsilon=0.01$, the neighbourhood is $(-0.01,0.01)$. The board chooses **$N=101$**: for $n\ge101$, $0<1/n\le1/101<0.01$.

These choices are illustrative. The proof must work for **every** $\varepsilon>0$, not only these three values.

### Proof that $1/n\to0$ [BOARD PROOF]

**Claim.**

$$\boxed{\lim_{n\to\infty}\frac1n=0.}$$

**Proof.** Let $\varepsilon>0$ be arbitrary.

By the Archimedean Property, there exists $N\in\mathbb N$ such that

$$\frac1N<\varepsilon.$$

For every $n\ge N$, we have

$$\begin{aligned}
\left|\frac1n-0\right|
&=\frac1n\\
&\le\frac1N\\
&<\varepsilon.
\end{aligned}$$

Therefore, by the definition of convergence,

$$\boxed{\lim_{n\to\infty}\frac1n=0.}\qquad\square$$

> [!note] 해설 — $N$은 어떻게 선택하는가?
> $1/n<\varepsilon$를 만들려면 $n>1/\varepsilon$이면 충분하다. Archimedean Property가 바로 그런 자연수 $N$의 존재를 보장한다. 그다음 $n\ge N$이면 $1/n\le1/N$이므로 **한 번 선택한 $N$으로 모든 이후의 항**을 처리한다.

---

## 5. Fact — A Limit Is an Accumulation Point [BOARD]

**Fact.** If $\lim_{n\to\infty}a_n=\ell$, then $\ell$ is an accumulation point of $(a_n)$.

### [SUPPLEMENT] Immediate justification from the definitions

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. Since $a_n\to\ell$, there exists $N_0\in\mathbb N$ such that

$$|a_n-\ell|<\varepsilon\qquad\text{for all }n\ge N_0.$$

Choose $n\ge\max\{N,N_0\}$. Then $n\ge N$ and $|a_n-\ell|<\varepsilon$. Hence $\ell$ satisfies the accumulation-point definition.

> [!note] 해설
> 수렴하면 충분히 뒤쪽의 **모든** 항이 가까우므로, 당연히 뒤쪽에서 **하나**를 고를 수도 있다. 역방향은 일반적으로 성립하지 않는다. 예를 들어 $(-1)^n$은 $1$을 accumulation point로 갖지만 $1$로 수렴하지 않는다.

---

## 6. Theorem — A Convergent Sequence Has Precisely One Accumulation Point [BOARD PROOF]

### Statement

**Theorem.** If a sequence converges, then it has **precisely one** accumulation point, namely its limit.

### Proof

Let $(a_n)$ be a convergent sequence, and suppose

$$\lim_{n\to\infty}a_n=\ell.$$

By the preceding fact, $\ell$ is an accumulation point of $(a_n)$.

Suppose, for contradiction, that there exists another accumulation point $b\in\mathbb R$ with $b\ne\ell$.

Choose

$$\boxed{0<\varepsilon<\frac{|\ell-b|}{3}.}$$

Since $a_n\to\ell$, there exists $N_0\in\mathbb N$ such that

$$|a_n-\ell|<\varepsilon\qquad\text{for all }n\ge N_0.$$

Because $b$ is an accumulation point, there exists $m\ge N_0$ such that

$$|a_m-b|<\varepsilon.$$

For this **same index $m$**, we also have $|a_m-\ell|<\varepsilon$.

By the Triangle Inequality,

$$\begin{aligned}
|\ell-b|
&=|\ell-a_m+a_m-b|\\
&\le|\ell-a_m|+|a_m-b|\\
&<2\varepsilon\\
&<|\ell-b|.
\end{aligned}$$

This is a contradiction. Therefore no accumulation point other than $\ell$ exists.

Hence $\ell$ is the **unique** accumulation point of $(a_n)$. $\square$

> [!note] 해설 — 왜 $\varepsilon<|\ell-b|/3$인가?
> 서로 다른 두 점 $\ell,b$의 거리는 $|\ell-b|>0$이다. $\varepsilon$를 그 거리보다 충분히 작게 선택하면, 하나의 항 $a_m$이 **두 점 모두에 $\varepsilon$보다 가까울 수 없다**. 교수님은 $1/3$을 사용했지만, 핵심은 $2\varepsilon<|\ell-b|$가 되도록 고르는 것이다. 특히 $b$가 accumulation point라는 정의는 **이미 수렴 때문에 정해진 $N_0$ 이후**에서도 $b$ 근처의 항을 하나 선택할 수 있음을 보장한다.

> [!important] English proof sentences worth learning
> *Suppose, for contradiction, that there exists another accumulation point $b\ne\ell$.*
>
> *Choose $\varepsilon>0$ such that $3\varepsilon<|\ell-b|$.*
>
> *Since $b$ is an accumulation point, there exists $m\ge N_0$ such that $|a_m-b|<\varepsilon$.*
>
> *Applying the Triangle Inequality to the same term $a_m$ yields a contradiction.*

---

## 7. Corollary — A Convergent Sequence Has Exactly One Limit [BOARD PROOF]

**Corollary.** A convergent sequence has exactly one limit.

**Proof.** Every limit of a sequence is an accumulation point of that sequence. By the preceding theorem, a convergent sequence has exactly one accumulation point. Therefore it cannot have two different limits, and its limit is unique. $\square$

> [!note] 해설
> 앞 정리는 **accumulation point의 유일성**이라는 더 강한 명제다. 극한은 accumulation point이므로 극한의 유일성이 즉시 따라온다.

---

## 8. Definition — Divergent Sequence [BOARD]

**Definition.** A sequence $(a_n)$ is **divergent** if it does not converge to any real number.

### Example — $a_n=(-1)^n$ [BOARD]

The sequence

$$-1,\ 1,\ -1,\ 1,\ldots$$

has two distinct accumulation points, $-1$ and $1$ (established in the previous lecture).

If it converged, the theorem above would force it to have exactly one accumulation point. Therefore it is divergent.

> [!warning] Terminology
> In this section, *convergent* means **convergent to a real number**. A sequence that grows without bound, such as $a_n=n$, is divergent in this sense; writing informally that it “tends to infinity” does not make it convergent in $\mathbb R$.

---

## 9. Theorem — Monotone Convergence Theorem [BOARD]

### Statement, Part (1) — Increasing sequences

An **increasing** (nondecreasing) sequence $(a_n)$ is convergent **if and only if** it is bounded above.

If it is bounded above, then

$$\boxed{\lim_{n\to\infty}a_n=\sup\{a_n:n\in\mathbb N\}.}$$

### Statement, Part (2) — Decreasing sequences

A **decreasing** (nonincreasing) sequence $(a_n)$ is convergent **if and only if** it is bounded below.

If it is bounded below, then

$$\boxed{\lim_{n\to\infty}a_n=\inf\{a_n:n\in\mathbb N\}.}$$

The lecturer develops the increasing case and labels the decreasing case **`2) EXERCISE`** on the board.

### Part (1), forward direction: convergent $\Rightarrow$ bounded above [BOARD PROOF]

Suppose $(a_n)$ is increasing and converges to $\ell$.

Choose $\varepsilon=1$. By convergence, there exists $N\in\mathbb N$ such that

$$a_n\in(\ell-1,\ell+1)\qquad\text{for all }n\ge N.$$

In particular,

$$a_n<\ell+1\qquad\text{for all }n\ge N.$$

For $n<N$, monotonicity gives

$$a_n\le a_N<\ell+1.$$

Therefore, for **every** $n\in\mathbb N$,

$$\boxed{a_n<\ell+1.}$$

Thus $\ell+1$ is an upper bound for $(a_n)$.

> [!note] 해설 — 교수님의 증명에서 증가 조건을 쓰는 위치
> 수렴의 정의만으로는 **$N$ 이후**의 항만 $\ell+1$보다 작다는 사실을 얻는다. **$N$ 이전**의 항도 제어하려면 증가수열이라는 조건을 사용한다: $n<N\Rightarrow a_n\le a_N$. 따라서 이 경우에는 일반 유계성 증명처럼 처음 $N-1$개를 따로 최대값으로 묶을 필요가 없다.

### Part (1), reverse direction: bounded above $\Rightarrow$ convergent [BOARD PROOF]

Suppose $(a_n)$ is increasing and bounded above.

Set

$$\boxed{\ell:=\sup\{a_n:n\in\mathbb N\}.}$$

Let $\varepsilon>0$ be arbitrary.

Since $\ell$ is the **least** upper bound, $\ell-\varepsilon$ is not an upper bound of the set $\{a_n:n\in\mathbb N\}$.

Therefore, there exists $N\in\mathbb N$ such that

$$\boxed{\ell-\varepsilon<a_N\le\ell.}$$

For every $n\ge N$, because $(a_n)$ is increasing,

$$\ell-\varepsilon<a_N\le a_n\le\ell.$$

Consequently,

$$\ell-\varepsilon<a_n<\ell+\varepsilon,$$

or equivalently,

$$|a_n-\ell|<\varepsilon.$$

Thus $a_n\to\ell$, and

$$\boxed{\lim_{n\to\infty}a_n=\sup\{a_n:n\in\mathbb N\}.}\qquad\square$$

> [!note] 해설 — 왜 $\ell-\varepsilon$이 upper bound가 아닌가?
> $\ell$이 **least** upper bound라는 말은 $\ell$보다 작은 실수는 upper bound가 될 수 없다는 뜻이다. 따라서 $\ell-\varepsilon$보다 큰 항 $a_N$이 적어도 하나 존재한다. 그다음부터는 증가성 때문에 **모든 $n\ge N$**에 대해 $a_n\ge a_N$이 된다. 즉, supremum이 극한이라는 주장의 핵심은 **least upper bound + monotonicity**의 결합이다.

### Part (2) — Decreasing case [EXERCISE]

**Exercise as marked on the board.** Prove that a decreasing sequence converges if and only if it is bounded below, and in that case its limit equals the infimum of its terms.

> [!note] [SUPPLEMENT] One standard route; not a photographed board proof
> Apply the increasing case to $b_n:=-a_n$. If $(a_n)$ is decreasing, then $(b_n)$ is increasing. Moreover, $(a_n)$ is bounded below exactly when $(b_n)$ is bounded above. Thus $b_n\to\sup\{-a_n:n\in\mathbb N\}$, and hence
>
> $$a_n\longrightarrow-\sup\{-a_n:n\in\mathbb N\}=\inf\{a_n:n\in\mathbb N\}.$$
>
> This is an optional completion for revision. The actual board labels the case as **EXERCISE**.

---

## 10. Example — $a_n=n$ Is Increasing but Divergent [BOARD]

The lecturer gives

$$a_n=n.$$

This sequence is strictly increasing, but it is **not bounded above**.

By the Monotone Convergence Theorem, it cannot converge to a real number. Therefore it is divergent.

> [!note] [SUPPLEMENT] Justification of unboundedness
> Let $M\in\mathbb R$ be arbitrary. By the Archimedean Property, there exists $n\in\mathbb N$ such that $n>M$. Hence $a_n=n>M$, so $M$ is not an upper bound. Since $M$ was arbitrary, the sequence is not bounded above.

---

## 11. Fact — Every Subsequence of a Convergent Sequence Has the Same Limit [STATED]

**Fact.** Every subsequence of a convergent sequence converges and has the same limit.

Suppose

$$a_n\longrightarrow\ell$$

and let $(b_k)$ be a subsequence, with

$$b_k=a_{n_k},\qquad n_1<n_2<\cdots.$$

Then

$$\boxed{b_k\longrightarrow\ell.}$$

### [SUPPLEMENT] Proof from the $\varepsilon$–$N$ definition

Let $\varepsilon>0$ be arbitrary. Since $a_n\to\ell$, there exists $N\in\mathbb N$ such that

$$|a_n-\ell|<\varepsilon\qquad\text{whenever }n\ge N.$$

The indices of a subsequence satisfy $n_k\ge k$. Therefore, whenever $k\ge N$,

$$n_k\ge k\ge N.$$

Hence

$$|b_k-\ell|=|a_{n_k}-\ell|<\varepsilon\qquad(k\ge N).$$

Thus $b_k\to\ell$.

> [!warning] About the small “if and only if” annotation on the photograph
> A small `IF AND ONLY IF` annotation is visible near the transition to the next theorem. The unambiguous **Fact** on the board is the forward statement above. The next theorem explicitly has an **if and only if**. Do **not** misread the Fact as “if one subsequence converges, then the original sequence converges”; that converse is false. If one instead states “$(a_n)\to\ell$ iff **every** subsequence converges to $\ell$”, that is true, but is an editorial clarification rather than a separately photographed proof.

---

## 12. Theorem — A Sequence Converges iff It Is Bounded and Has Exactly One Accumulation Point [BOARD PROOF]

### Statement

**Theorem.** Let $(a_n)_{n\in\mathbb N}$ be a real sequence. Then $(a_n)$ is convergent **if and only if** it is bounded and has precisely one accumulation point.

$$\boxed{
(a_n)\text{ converges}
\iff
\left[\begin{array}{l}
(a_n)\text{ is bounded, and}\\
(a_n)\text{ has exactly one accumulation point.}
\end{array}\right]
}$$

### Proof, forward direction ($\Rightarrow$) [BOARD PROOF]

Suppose $(a_n)$ converges, and write

$$\lim_{n\to\infty}a_n=\ell.$$

**Step 1 — Exactly one accumulation point.** By the theorem proved earlier today, $(a_n)$ has precisely one accumulation point, namely $\ell$.

**Step 2 — Boundedness.** Choose $\varepsilon=1$. By convergence, there exists $N\in\mathbb N$ such that

$$a_n\in(\ell-1,\ell+1)\qquad\text{for all }n\ge N.$$

The board constructs an upper bound using the finitely many initial terms:

$$\boxed{C:=\max\{a_1,a_2,\ldots,a_{N-1},\ell+1\}.}$$

If $n<N$, then $a_n\le C$ by construction. If $n\ge N$, then $a_n<\ell+1\le C$. Thus $(a_n)$ is bounded above.

> [!note] [SUPPLEMENT] Complete the lower-bound argument
> The photograph explicitly shows the upper-bound construction. For **boundedness**, a lower bound is also needed. Define
>
> $$c:=\min\{a_1,a_2,\ldots,a_{N-1},\ell-1\}.$$
>
> Then $c\le a_n$ for all $n$, by the same two-case argument. If $N=1$, the finite prefix is empty and one simply takes $C=\ell+1$ and $c=\ell-1$. Thus $c\le a_n\le C$ for every $n$. The lower-bound construction is a standard completion, not separately visible on the board.

Therefore, $(a_n)$ is bounded and has precisely one accumulation point.

### Proof, reverse direction ($\Leftarrow$) [BOARD PROOF]

Suppose $(a_n)$ is bounded and has precisely one accumulation point. Call this point $\ell$.

We want to prove

$$\boxed{\lim_{n\to\infty}a_n=\ell.}$$

**Step 1 — Assume convergence to $\ell$ fails.**

Suppose, for contradiction, that $(a_n)$ does **not** converge to $\ell$.

Negating the $\varepsilon$–$N$ definition gives

$$\boxed{
\exists\varepsilon_0>0\ \forall N\in\mathbb N\ \exists n\ge N:
|a_n-\ell|\ge\varepsilon_0.
}\tag{*}$$

Equivalently, for this fixed $\varepsilon_0$,

$$a_n\notin(\ell-\varepsilon_0,\ell+\varepsilon_0)$$

for at least one index $n\ge N$, **no matter how large $N$ is**.

**Step 2 — Construct a subsequence that always stays outside the neighbourhood.**

Use $(*)$ with $N=1$ to choose $n_1$ such that

$$|a_{n_1}-\ell|\ge\varepsilon_0.$$

Next use $(*)$ with $N=n_1+1$ to choose $n_2>n_1$ satisfying

$$|a_{n_2}-\ell|\ge\varepsilon_0.$$

Continue inductively. After choosing $n_k$, apply $(*)$ with $N=n_k+1$ to obtain $n_{k+1}>n_k$ and

$$|a_{n_{k+1}}-\ell|\ge\varepsilon_0.$$

Thus

$$n_1<n_2<n_3<\cdots$$

and the sequence

$$\boxed{b_k:=a_{n_k}}$$

is a subsequence of $(a_n)$ satisfying

$$\boxed{|b_k-\ell|\ge\varepsilon_0\qquad\text{for every }k.}$$

**Step 3 — Apply Bolzano–Weierstrass.**

Because $(a_n)$ is bounded, every subsequence, including $(b_k)$, is bounded.

By the Bolzano–Weierstrass Theorem, $(b_k)$ has an accumulation point; call it $b$.

Every accumulation point of a subsequence is an accumulation point of the original sequence (proved on 28 October). Since $(a_n)$ has **exactly one** accumulation point, namely $\ell$, it follows that

$$\boxed{b=\ell.}$$

**Step 4 — Contradiction.**

However, by construction,

$$|b_k-\ell|\ge\varepsilon_0\qquad\text{for all }k.$$

Therefore no term of $(b_k)$ belongs to

$$(\ell-\varepsilon_0,\ell+\varepsilon_0).$$

In particular, taking the neighbourhood radius $\varepsilon_0/2>0$, there is **no** index $k$ for which

$$|b_k-\ell|<\varepsilon_0/2.$$

Hence $\ell$ is **not** an accumulation point of $(b_k)$, contradicting $b=\ell$.

Therefore the assumption that $(a_n)$ does not converge to $\ell$ is false.

We conclude that

$$\boxed{\lim_{n\to\infty}a_n=\ell.}\qquad\square$$

> [!note] 해설 — 왜 수렴하지 않는다는 가정에서 부분수열을 만드는가?
> 수렴하지 않는다는 것은 **어떤 고정된 거리 $\varepsilon_0$에 대해, 아무리 뒤로 가도 그 거리 밖의 항을 다시 찾을 수 있다**는 뜻이다. 그 항들만 차례로 선택하면 $\ell$에서 **항상 일정 거리 이상 떨어져 있는 부분수열**이 만들어진다. 그러나 그 부분수열은 bounded이므로 Bolzano–Weierstrass에 의해 accumulation point를 반드시 갖는다. 그 점은 원래 수열의 유일한 accumulation point인 $\ell$이어야 하는데, 부분수열은 $\ell$ 근처에 한 항도 없도록 만들었다. 이것이 모순이다.

> [!important] Quantifier negation — a key exam skill
> Convergence to $\ell$:
>
> $$\forall\varepsilon>0\ \exists N\ \forall n\ge N:\ |a_n-\ell|<\varepsilon.$$
>
> **Not** convergence to $\ell$:
>
> $$\exists\varepsilon_0>0\ \forall N\ \exists n\ge N:\ |a_n-\ell|\ge\varepsilon_0.$$
>
> 특히 마지막 식은 **$\forall n\ge N$이 아니다.** $N$ 이후에 **조건을 위반하는 항이 적어도 하나 존재한다**는 의미다. 이 순서가 부분수열을 계속 선택할 수 있는 정확한 이유다.

> [!important] English proof sentences worth learning
> *Suppose, for contradiction, that $(a_n)$ does not converge to $\ell$.*
>
> *Then there exists $\varepsilon_0>0$ such that, for every $N\in\mathbb N$, one can find $n\ge N$ with $|a_n-\ell|\ge\varepsilon_0$.*
>
> *Choose the indices inductively so that $n_{k+1}>n_k$ and $|a_{n_k}-\ell|\ge\varepsilon_0$ for every $k$.*
>
> *By Bolzano–Weierstrass, the bounded subsequence has an accumulation point.*
>
> *This accumulation point must be $\ell$, contradicting the construction of the subsequence.*

---

# Connections and Proof Architecture

## 13. How the lecture's theorems depend on one another

The actual sequence of arguments is:

$$\begin{gathered}
\text{Supremum Property of }\mathbb R\\
\Downarrow\\
\text{Nested Interval Property}\\
\Downarrow\\
\text{Bolzano--Weierstrass Theorem}\\
\Downarrow\\
\text{Bounded subsequences have accumulation points}\\
\Downarrow\\
\text{Convergence characterization (reverse direction).}
\end{gathered}$$

In parallel, the definition of convergence plus the Triangle Inequality proves uniqueness of accumulation points for convergent sequences. The Monotone Convergence Theorem uses the Supremum Property directly.

| Earlier result | Used in today's proof | Exact purpose |
|---|---|---|
| Supremum Property | Nested intervals; monotone convergence | Creates the candidate common point or limit |
| Nested Interval Property | Bolzano–Weierstrass | Supplies a point shared by all selected intervals |
| Archimedean Property | $1/n\to0$; shrinking interval lengths | Allows a sufficiently large natural-number index |
| Triangle Inequality | Unique accumulation point for a convergent sequence | Shows two distinct candidates cannot both be approached |
| Monotonicity | Monotone Convergence Theorem | Transfers one term's inequality to all later terms |
| Subsequences preserve boundedness | Convergence characterization | Makes Bolzano–Weierstrass applicable to the chosen subsequence |
| Accumulation point of subsequence $\Rightarrow$ of original | Convergence characterization | Forces the subsequence's accumulation point to equal $\ell$ |

## 14. Three proof mechanisms to distinguish

### A. Show a point is an accumulation point

Given $\varepsilon>0$ and $N$, find **one** index $n\ge N$ such that $|a_n-\alpha|<\varepsilon$.

$$\forall\varepsilon>0\ \forall N\ \exists n\ge N.$$

**Used in:** Bolzano–Weierstrass.

### B. Show a sequence converges to a point

Given $\varepsilon>0$, choose **one threshold** $N$ such that **every** later term satisfies $|a_n-\ell|<\varepsilon$.

$$\forall\varepsilon>0\ \exists N\ \forall n\ge N.$$

**Used in:** $1/n\to0$ and Monotone Convergence.

### C. Show convergence fails

Find **one fixed** $\varepsilon_0>0$ such that, beyond **every** $N$, there is **at least one** term outside the $\varepsilon_0$-neighbourhood.

$$\exists\varepsilon_0>0\ \forall N\ \exists n\ge N.$$

**Used in:** Reverse direction of the final theorem.

> [!note] 해설 — 무엇을 증명해야 하는지 모를 때
> 증명 첫 줄에 **목표의 양화사 순서**를 먼저 쓰면 된다. `Accumulation`은 $\forall\varepsilon\,\forall N\,\exists n$이고, `Convergence`는 $\forall\varepsilon\,\exists N\,\forall n$이다. `Not convergence`는 $\exists\varepsilon\,\forall N\,\exists n$이다. 어떤 대상을 임의로 잡아야 하고, 어떤 대상을 직접 선택해야 하는지가 이 순서에서 결정된다.

---

# Verification Checklist — Coverage of Today's Lecture

| Topic | Photograph evidence | Status in these notes |
|---|---|---|
| Nested Interval Property: $\alpha=\sup S$ to common intersection | #1, top of #2 | **[BOARD PROOF]** §1 |
| Bounded sequence has an accumulation point | #2–3 | **[BOARD PROOF]** §2 |
| Repeated bisection, property $(*)$, interval length | #2–3 | **[BOARD PROOF]** §2 |
| $\varepsilon$–$N$ definition of convergence | #4 | **[BOARD]** §3 |
| Numerical examples $\varepsilon=1,0.1,0.01$ for $1/n$ | #5 | **[BOARD]** §4 |
| Archimedean proof $1/n\to0$ | #5 | **[BOARD PROOF]** §4 |
| A limit is an accumulation point | #6 | **[BOARD]** §5; proof **[SUPPLEMENT]** |
| Convergent sequence has precisely one accumulation point | #6–7 | **[BOARD PROOF]** §6 |
| Convergent sequence has exactly one limit | #8 | **[BOARD PROOF]** §7 |
| Divergent sequence definition and $(-1)^n$ | #8 | **[BOARD]** §8 |
| Monotone Convergence Theorem: increasing and decreasing | #9 | **[BOARD]** §9 |
| Increasing case, convergent $\Rightarrow$ bounded above | #9–10 | **[BOARD PROOF]** §9 |
| Increasing case, bounded above $\Rightarrow$ convergent to supremum | #10 | **[BOARD PROOF]** §9 |
| Decreasing case | #10 | **[EXERCISE]** §9; optional **[SUPPLEMENT]** |
| Example $a_n=n$ is divergent | #11 | **[BOARD]** §10 |
| Every subsequence of convergent sequence has same limit | #11 | **[STATED]** §11; proof **[SUPPLEMENT]** |
| Convergent iff bounded and exactly one accumulation point | #11–14 | **[BOARD PROOF]** §12 |
| Forward direction: finite initial terms + tail boundedness | #12 | **[BOARD PROOF]** §12; lower bound **[SUPPLEMENT]** |
| Reverse direction: negation, escaping subsequence, contradiction | #12–14 | **[BOARD PROOF]** §12 |

---

# Appendix A. Photographic Source Register — All 14 Images

> [!info] Repeated-board handling
> The same upper board is sometimes still visible after the lower board has been updated. The entries below describe **new information first visible** in each image and note overlaps. The order follows the time printed in the photographs.

| # | Filename | Visible time | Material shown |
|---:|---|---|---|
| 1 | `1000076170.jpg` | 13:07 | Nested Interval Property: full continuation from $\alpha=\sup S$; fix $m$; two cases $k\le m$ and $k>m$; $\alpha\in\bigcap I_m$ |
| 2 | `1000076171.jpg` | 13:16 | Upper board repeats nested-interval conclusion; lower board begins bounded-sequence theorem and bisection of $I_1$ |
| 3 | `1000076172.jpg` | 13:24 | Bolzano–Weierstrass: nested bisection intervals, lengths $(M-m)/2^{k-1}$, $\varepsilon$ argument, accumulation-point conclusion |
| 4 | `1000076173.jpg` | 13:29 | **II-3 Limits**; $\varepsilon$–$N$ definition of convergence; notation $\lim a_n$; $1/n$ example begins |
| 5 | `1000076174.jpg` | 13:37 | $1/n$: $\varepsilon=1,0.1,0.01$ and $N=2,11,101$; on the $0.1$ line the board also says “$n\ge12$” (an inconsistent threshold; annotated in §4); Archimedean proof |
| 6 | `1000076175.jpg` | 13:46 | A limit is an accumulation point; theorem: convergent sequence has precisely one accumulation point; contradiction setup and $\varepsilon<|\ell-b|/3$ |
| 7 | `1000076176.jpg` | 13:51 | Triangle Inequality contradiction establishing unique accumulation point |
| 8 | `1000076177.jpg` | 13:56 | Corollary: unique limit; definition of divergent; example $(-1)^n$ |
| 9 | `1000076178.jpg` | 14:02 | Monotone Convergence Theorem: increasing iff bounded above, limit=sup; decreasing iff bounded below, limit=inf; increasing forward proof begins |
| 10 | `1000076179.jpg` | 14:08 | Increasing forward proof finishes; increasing reverse proof by supremum; decreasing case explicitly labelled `2) EXERCISE` |
| 11 | `1000076180.jpg` | 14:12 | Example $a_n=n$ divergent; subsequence fact; convergence characterization theorem statement |
| 12 | `1000076181.jpg` | 14:18 | Characterization forward proof: unique accumulation point and finite-prefix maximum for upper bound; reverse proof begins |
| 13 | `1000076182.jpg` | 14:27 | Reverse proof: negate convergence, choose indices outside a fixed neighbourhood, construct bounded subsequence, obtain an accumulation point |
| 14 | `1000076183.jpg` | 14:30 | Reverse proof finishes: accumulation point of subsequence must equal unique original accumulation point, contradicting construction |

# Appendix B. Limits of Reconstruction and Editorial Corrections

1. **Photographs, not continuous video.** We cannot verify oral remarks or intermediate erased steps. A source tag describes what is **visible**, not what was necessarily spoken.
2. **Nested Interval Property:** The 28 October photographs ended after $\alpha=\sup S$. The first photograph on 3 November **does complete** the proof; it is therefore tagged **[BOARD PROOF]**, not [SUPPLEMENT].
3. **Bolzano–Weierstrass:** The board states that one half preserves property $(*)$ and that the interval lengths can be made smaller than $\varepsilon$. Detailed reasons for these facts are separated as **[SUPPLEMENT]**.
4. **Monotone Convergence:** The board proves the **increasing** case. The **decreasing** case is explicitly marked `EXERCISE`. Its proof using $-a_n$ is a supplementary solution, not a photographed proof.
5. **Boundedness in the final theorem:** The board explicitly constructs an **upper bound** using $C=\max\{a_1,\ldots,a_{N-1},\ell+1\}$. A matching **lower bound** is needed for the full claim and is supplied separately. The $N=1$ empty-prefix convention is likewise editorial.
6. **Subsequence Fact:** The board states it but does not show a separate full proof. The proof using $n_k\ge k$ is a supplement. A nearby `IF AND ONLY IF` annotation should not be mistaken for the false assertion that convergence of **one** subsequence implies convergence of the original sequence.
7. **Proof wording and symbols:** English sentences are normalized and occasional variable collisions are resolved, but the **order of arguments, mathematical objectives, key inequalities, and proof methods** follow the photographed lecture.
8. **No additional unphotographed lectures or exercises** have been attributed to this class. Only the decreasing monotone case is explicitly labelled as an exercise in these images.
9. **Numerical example, $\varepsilon=0.1$:** The board chooses $N=11$ yet writes “for $n\ge12$”. This is a small internal inconsistency on the photographed board. The corrected proof in §4 uses $n\ge11$, which is sufficient because $1/11<0.1$.

# Appendix C. Compact Revision Sheet

| Result | Exact criterion or conclusion | Proof engine |
|---|---|---|
| Nested Interval Property | $I_{n+1}\subseteq I_n$, closed nonempty $\Rightarrow\bigcap I_n\ne\varnothing$ | $\alpha=\sup\{u_n\}$ |
| Bolzano–Weierstrass | Bounded sequence $\Rightarrow$ at least one accumulation point | Nested bisection; arbitrarily late terms |
| Convergence | $\forall\varepsilon>0\ \exists N\ \forall n\ge N:\ |a_n-\ell|<\varepsilon$ | Choose $N$ from $\varepsilon$ |
| $1/n\to0$ | $n\ge N\Rightarrow1/n\le1/N<\varepsilon$ | Archimedean Property |
| Unique accumulation point if convergent | $a_n\to\ell\Rightarrow\operatorname{Acc}(a_n)=\{\ell\}$ | Triangle Inequality |
| Unique limit | A convergent sequence has exactly one limit | Every limit is an accumulation point |
| Monotone Convergence (increasing) | Increasing + bounded above $\Rightarrow\lim a_n=\sup\{a_n\}$ | Least upper bound + monotonicity |
| Monotone Convergence (decreasing) | Decreasing + bounded below $\Rightarrow\lim a_n=\inf\{a_n\}$ | **[EXERCISE]**; apply increasing case to $-a_n$ |
| Subsequence fact | $a_n\to\ell\Rightarrow a_{n_k}\to\ell$ | $n_k\ge k$ |
| Characterization | Convergent $\iff$ bounded + exactly one accumulation point | B–W + subsequence contradiction |

> [!summary] One-sentence overview
> The lecture uses the completeness of the real numbers to guarantee accumulation points of bounded sequences, then uses the $\varepsilon$–$N$ definition, supremum arguments, and subsequence contradictions to characterize **when a sequence actually converges**.
