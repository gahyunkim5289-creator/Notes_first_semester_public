---
title: "Analysis I — Monotone Sequences, Subsequences, Boundedness, and Accumulation Points"
date: 2026-10-28
course: Analysis I
lecture: "II-1 (continued), II-2 (begun)"
tags:
  - mathematics/analysis
  - analysis-I
  - sequences
  - monotone-sequences
  - subsequences
  - boundedness
  - accumulation-points
  - nested-interval-property
  - supremum
  - archimedean-property
  - lecture-notes
status: "Reconstructed from 14 blackboard photographs; repeated shots merged; incomplete last proof identified"
---

# Analysis I — Lecture Notes (28 October 2026)

> [!abstract] Scope and source convention
> 이 노트는 **2026년 10월 28일 Analysis I 판서 사진 14장**(사진상 **17:39–19:00**)을 바탕으로, 이전 10월 14일·20일·27일 Markdown 노트의 형식을 따라 작성했다. 시간순 촬영을 참고하되, 동일 판서의 반복 촬영 및 상·하단 칠판의 중복을 통합하여 **논리적 강의 순서**로 정리했다.
>
> - **[BOARD]** — 사진에 확인되는 정의·정리·논증·계산·예시. 영어 수학 문장은 읽기 좋은 완전한 문장으로 재구성했다.
> - **[BOARD PROOF]** — 증명 방향과 주요 논증이 사진에서 실제로 확인되는 경우.
> - **[STATED]** — 판서에 명제가 있지만 제공된 사진에서는 그 명제의 독립적인 완전한 증명을 확인할 수 없는 경우.
> - **[SUPPLEMENT]** — 엄밀성을 보완하거나 생략된 방향을 설명하기 위해 **별도로 추가한 증명·해설**. 교수님이 수업 시간에 이 부분을 증명했다고 주장하지 않는다.
> - **[EXERCISE]** — 사진에 `EXERCISE` 또는 `EXERC.`라고 명시된 항목만 사용한다. **이번 14장에서는 명시적인 Exercise 표기를 확인하지 못했다.**
>
> 판서는 연속 녹화가 아니므로 구두 설명과 사진 사이에 지워진 식까지 복원할 수는 없다. 특히 **Nested Interval Property의 증명은 $\alpha=\sup\{u_n\}$를 정의하는 곳까지만 사진에 확인**된다. 그 이후의 완성은 별도 **[SUPPLEMENT]**로 분리한다.

> [!warning] Notation
> - $\mathbb N=\{1,2,3,\ldots\}$; all sequences in this lecture are indexed starting at $1$.
> - $(a_n)_{n\in\mathbb N}$ or $(a_n)$ denotes **the sequence**; $a_n\in\mathbb R$ is **one term**.
> - A subsequence is $(b_k)$ with $b_k=a_{n_k}$ and $1\le n_1<n_2<\cdots$.
> - $M$ is an upper bound, $m$ a lower bound; $N$ is often a threshold for indices, **not** an upper bound.
> - $\operatorname{Acc}(a_n)$ is convenient **editorial notation** for the set of accumulation points of $(a_n)$; no claim is made that this symbol was written on the board.
> - In the last lemma $I_n=[u_n,v_n]$; these are **closed intervals**, distinct from the earlier $\varepsilon$-neighbourhoods $(x-\varepsilon,x+\varepsilon)$.

## Lecture map — reconstructed order

1. **II-1. Monotone sequences** — increasing, strictly increasing, decreasing, strictly decreasing, monotone; five photographed examples.
2. **II-1. Subsequences** — definition using strictly increasing indices, even/odd selections of $(-1)^n$, and the remark $n_k\ge k$.
3. **II-1. Properties of bounded sequences** — six numbered propositions: absolute-value criterion; sums; negation; subsequences; tails; monotonicity of subsequences.
4. **II-2. Accumulation points** — neighbourhood definition, equivalent quantifier formulation, examples $c$, $n$, $(-1)^n$, $1/n$.
5. **II-2. Accumulation points and subsequences** — every accumulation point of a subsequence is an accumulation point of its original sequence.
6. **II-2. Tails and accumulation points** — deleting finitely many initial terms does not change the set of accumulation points.
7. **Lemma 4: Nested Interval Property** — statement, nested endpoint inequalities, $S=\{u_n:n\in\mathbb N\}$, $\alpha=\sup S$; **the photographed proof stops there**.

---

# II-1. Monotone Sequences

**Photographs:** `1000075875.jpg` (17:39), `1000075876.jpg` (17:40; closer view of the same board).

## 1. Definition — Monotonicity [BOARD]

**Definition.** Let $(a_n)_{n\in\mathbb N}$ be a sequence of real numbers. We say that it is:

1. **Increasing** (nondecreasing) if, for every $n\in\mathbb N$,

   $$\boxed{a_n\le a_{n+1}.}$$

2. **Strictly increasing** if, for every $n\in\mathbb N$,

   $$\boxed{a_n<a_{n+1}.}$$

3. **Decreasing** (nonincreasing) if, for every $n\in\mathbb N$,

   $$\boxed{a_n\ge a_{n+1}.}$$

4. **Strictly decreasing** if, for every $n\in\mathbb N$,

   $$\boxed{a_n>a_{n+1}.}$$

5. **Monotone** if it is increasing or decreasing.

> [!note] 해설 — *increasing*은 항상 *strictly increasing*을 뜻하지 않는다
> 교수님의 정의에서 increasing은 $\le$이므로 **같은 값이 반복되어도 허용**된다. Strictly increasing은 $<$로, 매번 **반드시 증가**해야 한다. Decreasing에도 같은 구별이 있다. 따라서 *strictly increasing $\Rightarrow$ increasing*이지만 역은 거짓이다.

## 2. Examples [BOARD]

### Example 1 — $a_n=1/n$ is strictly decreasing

For every $n\ge1$, $n+1>n>0$, hence

$$\boxed{\frac1{n+1}<\frac1n.}$$

Therefore $(1/n)$ is **strictly decreasing**, and in particular decreasing.

**English proof sentence:** *Because $n+1>n>0$, taking reciprocals reverses the strict inequality, so $a_{n+1}<a_n$ for every $n$.*

### Example 2 — $a_n=n$ is strictly increasing

For every $n\in\mathbb N$,

$$n<n+1,$$

so $(n)$ is **strictly increasing**.

### Example 3 — $a_n=2$ is both increasing and decreasing

Since $a_n=a_{n+1}=2$ for every $n$,

$$a_n\le a_{n+1}\quad\text{and}\quad a_n\ge a_{n+1}.$$

Thus this constant sequence is **increasing, decreasing, and monotone**, but **neither strictly increasing nor strictly decreasing**.

### Example 4 — $a_n=(-1)^n$ is not monotone

$$-1,\ 1,\ -1,\ 1,\ldots$$

The transition $a_1<a_2$ rules out decreasing, whereas $a_2>a_3$ rules out increasing. Thus the sequence is **not monotone**.

### Example 5 — $a_n=(-3)^n$ is neither monotone nor bounded [BOARD]

$$-3,\ 9,\ -27,\ 81,\ -243,\ldots$$

The lecturer recorded that this sequence is **not monotone, not bounded above, and not bounded below**.

> [!note] [SUPPLEMENT] Why is $(-3)^n$ unbounded in both directions?
> Positive even-indexed terms $a_{2k}=3^{2k}$ become arbitrarily large, while negative odd-indexed terms $a_{2k+1}=-3^{2k+1}$ become arbitrarily negative. For example, $3^j\ge j$ for $j\ge1$, so the Archimedean Property supplies indices whose magnitudes exceed any prescribed bound. This explanation is supplementary; a separate full proof is not visible in the photographs.

---

# II-1. Subsequences

**Photographs:** `1000075875.jpg`–`1000075877.jpg` (17:39–17:45).

## 3. Definition — Subsequence [BOARD]

**Definition.** Let $(a_n)_{n\in\mathbb N}$ be a sequence. A sequence $(b_k)_{k\in\mathbb N}$ is a **subsequence** of $(a_n)$ if there exists a strictly increasing sequence of natural numbers $(n_k)_{k\in\mathbb N}$ such that

$$\boxed{b_k=a_{n_k}\qquad(k\in\mathbb N).}$$

Thus

$$1\le n_1<n_2<n_3<\cdots.$$

> [!note] 해설 — why require strictly increasing indices?
> 부분수열은 **원래 수열에서 일부 위치를 선택하되 순서를 유지**한 것이다. 값을 정렬하거나 같은 원래 항을 여러 번 다시 사용하는 것은 허용되지 않는다. $b_k$는 값의 이름이고, $n_k$는 원래 수열에서 선택한 위치를 지정하는 **index sequence**다.

## 4. Example — Two subsequences of $a_n=(-1)^n$ [BOARD]

The original sequence is

$$a_1=-1,\quad a_2=1,\quad a_3=-1,\quad a_4=1,\quad\ldots$$

**Even indices.** Choose $n_k=2k$, so the selected indices are $2,4,6,8,\ldots$. Then

$$b_k=a_{2k}=(-1)^{2k}=1.$$

Hence

$$\boxed{(b_k)=(1,1,1,\ldots).}$$

**Odd indices.** The board also selects $n_k=2k+1$, giving the indices $3,5,7,9,\ldots$. Then

$$c_k=a_{2k+1}=(-1)^{2k+1}=-1,$$

and therefore

$$\boxed{(c_k)=(-1,-1,-1,\ldots).}$$

> [!note] 해설 — subsequences are still infinite
> 유한 개의 항만 고르는 것은 여기서 정의한 subsequence가 아니다. $k$가 모든 자연수를 움직이므로 선택한 인덱스도 끝없이 이어진다. 두 부분수열이 서로 다른 constant sequences가 될 수 있다는 사실은 나중에 accumulation point의 예시와 연결된다.

## 5. Remark — The selected indices satisfy $n_k\ge k$ [BOARD]

**Remark.** If $(n_k)$ is a strictly increasing sequence of natural numbers, then

$$\boxed{n_k\ge k\qquad\text{for every }k\in\mathbb N.}$$

**[SUPPLEMENT] Short justification.** Since $n_1\ge1$ and $n_{k+1}\ge n_k+1$, induction gives $n_k\ge k$ for every $k$.

> [!important] Why this remark is useful
> If $k\ge N$, then automatically $n_k\ge k\ge N$. 따라서 부분수열에서 충분히 큰 $k$번째 항을 선택하면 원래 수열에서도 **$N$번째 이후**의 항을 선택한 셈이다. 이 성질은 뒤의 Accumulation Point Proposition 증명에서 실제로 사용된다.

---

# II-1. Properties of Bounded Sequences

**Photographs:** `1000075878.jpg` (17:54), `1000075879.jpg` (18:02), `1000075880.jpg` (18:11), `1000075881.jpg` (18:18).

> [!note] Review from 27 October — boundedness
> A real sequence $(a_n)$ is **bounded above** if $\exists M\in\mathbb R\ \forall n:\ a_n\le M$; it is **bounded below** if $\exists m\in\mathbb R\ \forall n:\ m\le a_n$. It is **bounded** if both conditions hold. This definition is from the previous lecture and is recalled here because the numbered propositions depend on it.

## 6. Proposition (1) — Absolute-value criterion for boundedness [BOARD PROOF]

**Proposition (1).** A real sequence $(a_n)$ is bounded if and only if there exists a positive real number $C$ such that

$$\boxed{\exists C>0\ \forall n\in\mathbb N:\ |a_n|\le C.}$$

### Proof — forward direction ($\Rightarrow$)

Suppose that $(a_n)$ is bounded. By definition, there exist real numbers $m,M$ such that

$$m\le a_n\le M\qquad\text{for every }n\in\mathbb N.$$

The board chooses the absolute-value bound $C:=\max\{|m|,|M|\}$. For every $n$ we have

$$-C\le m\le a_n\le M\le C.$$

Therefore $|a_n|\le C$ for every $n$.

> [!warning] [SUPPLEMENT] Tiny technical issue: $C>0$
> The photographed choice $C=\max\{|m|,|M|\}$ only guarantees $C\ge0$. If $m=M=0$, it yields $C=0$, while the proposition states **$C>0$**. To satisfy the statement in every case, take $\boxed{C:=\max\{1,|m|,|M|\}>0}$. This does not change the proof's idea; it only handles the zero case rigorously.

### Proof — reverse direction ($\Leftarrow$)

Conversely, suppose that $|a_n|\le C$ for every $n$, where $C>0$. Since

$$-C\le a_n\le C,$$

we may choose the lower and upper bounds

$$\boxed{m=-C,\qquad M=C.}$$

Thus $(a_n)$ is bounded. $\square$

> [!note] 해설 — proof idea
> **Bounded above and below**라는 두 조건을 하나의 **absolute-value inequality**로 묶는 정리다. $|a_n|\le C$는 모든 항이 $[-C,C]$ 안에 들어간다는 뜻이다. 반대 방향에서는 $m=-C, M=C$로 바로 복원하면 된다.

## 7. Proposition (2) — Sums of sequences bounded above or below [BOARD PROOF for (a)]

Let $(a_n)$ and $(b_n)$ be real sequences and define a new sequence termwise by

$$\boxed{c_n:=a_n+b_n.}$$

The board illustrates the termwise nature with an example such as $a_n=1,2,3,4,5,\ldots$ and $b_n=1,1,1,1,1,\ldots$, which yields $c_n=2,3,4,5,6,\ldots$.

**Proposition (2a).** If both $(a_n)$ and $(b_n)$ are bounded above, then $(a_n+b_n)$ is bounded above.

### Proof — (2a) [BOARD PROOF]

Since $(a_n)$ is bounded above, there exists $M_1\in\mathbb R$ such that

$$a_n\le M_1\qquad\text{for every }n.$$

Similarly, there exists $M_2\in\mathbb R$ such that

$$b_n\le M_2\qquad\text{for every }n.$$

Adding these inequalities gives

$$a_n+b_n\le M_1+M_2\qquad\text{for every }n.$$

Thus $M:=M_1+M_2$ is an upper bound for $(a_n+b_n)$. $\square$

**Proposition (2b).** If both sequences are bounded below, then their termwise sum is bounded below. **[STATED]**

> [!note] [SUPPLEMENT] Proof of (2b)
> Choose lower bounds $m_1,m_2$ such that $m_1\le a_n$ and $m_2\le b_n$ for all $n$. Then $m_1+m_2\le a_n+b_n$ for every $n$. Thus $m_1+m_2$ is a lower bound. The statement is on the board; the full separate lower-bound proof is included here as a short supplement.

> [!note] 해설 — why termwise?
> 여기서 두 수열의 합은 두 *집합*의 합이 아니라 같은 인덱스끼리 더한 **새로운 수열**이다. 정의는 $c_n=a_n+b_n$. 서로 다른 $n$의 항을 임의로 합치는 연산이 아니다.

## 8. Proposition (3) — Negation reverses boundedness [BOARD PROOF]

**Proposition (3).** If $(a_n)$ is bounded above, then $(-a_n)$ is bounded below.

### Proof

Suppose that $(a_n)$ is bounded above. Then there exists $M\in\mathbb R$ such that

$$a_n\le M\qquad\text{for every }n.$$

Multiplying by $-1$ reverses the inequality:

$$\boxed{-M\le-a_n\qquad\text{for every }n.}$$

Therefore $-M$ is a lower bound for the sequence $(-a_n)$. $\square$

> [!note] [SUPPLEMENT] Symmetric consequence
> If $(a_n)$ is bounded below by $m$, then $(-a_n)$ is bounded above by $-m$. Therefore $(a_n)$ is bounded if and only if $(-a_n)$ is bounded. The photographed proposition explicitly states the upper-to-lower implication; this symmetric consequence is additional.

## 9. Proposition (4) — A subsequence inherits an upper bound [BOARD PROOF]

**Proposition (4).** If $(a_n)$ is bounded above and $(b_k)$ is a subsequence of $(a_n)$, then $(b_k)$ is bounded above.

### Proof

Since $(a_n)$ is bounded above, there exists $M\in\mathbb R$ such that

$$a_n\le M\qquad\text{for every }n\in\mathbb N.$$

Write $b_k=a_{n_k}$, where $(n_k)$ is a strictly increasing sequence of natural numbers. For every $k$, the index $n_k$ is a natural number; hence

$$b_k=a_{n_k}\le M.$$

Thus $(b_k)$ is bounded above. $\square$

> [!note] [SUPPLEMENT] Lower-bounded and bounded versions
> Applying the same argument to a lower bound shows that a subsequence of a bounded-below sequence is bounded below. Consequently, **every subsequence of a bounded sequence is bounded**.

## 10. Definition — Tail of a sequence [BOARD]

**Definition.** Let $(a_n)$ be a sequence and fix $m\in\mathbb N$. The sequence $(b_n)$ defined by

$$\boxed{b_n=a_{n+m-1}\qquad(n\in\mathbb N)}$$

is called a **tail** of $(a_n)$. In other words, it is the sequence obtained by discarding the first $m-1$ terms.

For instance, if $a_n=n$ and $m=5$, then

$$b_n=a_{n+4},\qquad(b_n)=(5,6,7,8,\ldots).$$

> [!note] 해설 — why the index $n+m-1$?
> $n=1$일 때 $b_1=a_m$이어야 하기 때문이다. 따라서 $b_n=a_{n+m-1}$가 된다. 이 수열은 $n_k=k+m-1$을 선택한 **특별한 subsequence**이기도 하다.

## 11. Proposition (5) — A sequence is bounded iff its tail is bounded [BOARD PROOF]

**Proposition (5).** Let $m\in\mathbb N$ and $b_n=a_{n+m-1}$. Then

$$\boxed{(a_n)\text{ is bounded}\iff(b_n)\text{ is bounded}.}$$

### Proof — forward direction ($\Rightarrow$)

Every tail is a subsequence. Therefore, if $(a_n)$ is bounded, Proposition (4) and its lower-bound counterpart show that $(b_n)$ is bounded.

The lecturer explicitly refers to the earlier subsequence result in this direction.

### Proof — reverse direction ($\Leftarrow$), upper bounds [BOARD PROOF]

Suppose the tail $(b_n)$ is bounded above by $M$. Thus

$$b_n\le M\qquad\text{for all }n\in\mathbb N.$$

The first $m-1$ terms of $(a_n)$ were removed to create $(b_n)$. These finitely many terms are

$$a_1,a_2,\ldots,a_{m-1}.$$

For $m>1$, define

$$\boxed{C:=\max\{a_1,\ldots,a_{m-1},M\}.}$$

If $j<m$, then $a_j\le C$ by the definition of $C$. If $j\ge m$, write $j=n+m-1$ with $n=j-m+1\ge1$. Then

$$a_j=b_n\le M\le C.$$

Hence $a_j\le C$ for **every** $j\in\mathbb N$, so $(a_n)$ is bounded above.

For $m=1$, the tail is the original sequence, and we simply take $C=M$.

> [!note] [SUPPLEMENT] Reverse direction for lower bounds
> To establish full **boundedness**, not merely boundedness above, repeat the argument with the lower bound $m_0$ of the tail and the finite minimum of the discarded terms. One may take
> $$c:=\min\{a_1,\ldots,a_{m-1},m_0\}$$
> when $m>1$. Then $c\le a_j$ for every $j$. Equivalently, apply the upper-bound proof to $(-a_n)$. The photographed backward proof visibly constructs the upper bound; the lower-bound detail here is supplied for completeness.

**Conclusion.** The original sequence is bounded if and only if any one of its tails is bounded. $\square$

> [!important] Main idea — finite exceptions do not destroy boundedness
> 뒤쪽에 공통 상계가 있더라도, 앞에서 제거한 항들이 그보다 클 수 있다. 그래서 **앞의 유한 개 항과 tail의 상계를 합쳐서 max를 선택**한다. 반대로 유한 개 항만 제거한다고 원래 유계였던 수열이 무계가 될 수는 없다.

## 12. Proposition (6) — Monotonicity passes to subsequences [STATED]

**Proposition (6).** If $(a_n)$ is increasing, strictly increasing, decreasing, or strictly decreasing, then every subsequence has the corresponding same property.

The board lists these four cases and concludes that a subsequence of a monotone sequence is monotone. A complete independent written proof is not visible in the 14 photographs.

> [!note] [SUPPLEMENT] Proof by transitivity of inequalities
> Let $(b_k)$ be a subsequence, $b_k=a_{n_k}$, with $n_k<n_{k+1}$. If $(a_n)$ is increasing, then
> $$a_{n_k}\le a_{n_k+1}\le\cdots\le a_{n_{k+1}},$$
> so $b_k\le b_{k+1}$. If $(a_n)$ is **strictly** increasing, the chain has strict inequalities and yields $b_k<b_{k+1}$. The decreasing cases follow with the directions reversed.

---

# II-2. Accumulation Points

**Photographs:** `1000075882.jpg` (18:22; start of accumulation points), `1000075883.jpg` (18:34), `1000075884.jpg` (18:40).

## 13. Definition — Accumulation point of a sequence [BOARD]

**Definition.** A real number $x$ is an **accumulation point** of a real sequence $(a_n)$ if, for every $\varepsilon>0$, the $\varepsilon$-neighbourhood of $x$ contains infinitely many terms of the sequence **counted by their indices**.

The neighbourhood is

$$\boxed{N_\varepsilon(x)=(x-\varepsilon,x+\varepsilon).}$$

The equivalent formulation on the board is:

$$
\boxed{
\forall\varepsilon>0\ \forall N\in\mathbb N\ \exists n\in\mathbb N:\quad
n\ge N\quad\text{and}\quad |a_n-x|<\varepsilon.
}
$$

Equivalently,

$$\boxed{\forall\varepsilon>0\ \forall N\in\mathbb N\ \exists n\ge N:\ a_n\in(x-\varepsilon,x+\varepsilon).}$$

> [!important] 해설 — the quantifier order is the definition
> - **$\forall\varepsilon>0$**: $x$ 주변을 아무리 작게 잡아도 된다.
> - **$\forall N\in\mathbb N$**: 수열의 앞부분을 얼마든지 많이 버려도 된다.
> - **$\exists n\ge N$**: 남은 뒷부분에서 그 neighbourhood 안에 들어가는 항이 적어도 하나 있다.
>
> 따라서 accumulation point란 특정한 neighbourhood에 **아주 많은 항이 있다**는 느슨한 뜻이 아니라, **임의의 neighbourhood에 arbitrarily late terms가 존재한다**는 정확한 조건이다.

### Why 'infinitely many terms' does not mean 'infinitely many distinct real values'

The constant sequence $a_n=c$ has only one **distinct value**, namely $c$, but it has an infinite collection of indexed **terms** $a_1,a_2,\ldots$, each equal to $c$. This is why the constant sequence can have an accumulation point at $c$.

> [!note] 해설 — relation to limits (not yet introduced on the board)
> Accumulation requires **at least one sufficiently late term** inside each neighbourhood for every cutoff $N$. A statement of convergence will later require **all terms after some cutoff** to lie inside a neighbourhood. These are different quantifier patterns. This comparison is context only; no convergence definition is attributed to today's photographs.

## 14. Example — Constant sequence $a_n=c$ [BOARD]

**Claim.** The constant sequence $a_n=c$ has exactly one accumulation point: $c$.

### Proof that $c$ is an accumulation point [BOARD PROOF]

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. Choose $n=N$. Then

$$|a_n-c|=|c-c|=0<\varepsilon.$$

Thus $a_n\in(c-\varepsilon,c+\varepsilon)$ with $n\ge N$, so $c$ is an accumulation point.

> [!note] [SUPPLEMENT] Uniqueness of the accumulation point
> To show no other accumulation point exists, let $x\ne c$ and take $\varepsilon=|x-c|/2>0$. Then **no** term $a_n=c$ belongs to $(x-\varepsilon,x+\varepsilon)$, because $|a_n-x|=|c-x|>\varepsilon$. Therefore $x$ is not an accumulation point. The board states "exactly one" and visibly demonstrates existence; this uniqueness argument is included to make the claim complete.

$$\boxed{\operatorname{Acc}(c,c,c,\ldots)=\{c\}.}$$

## 15. Example — $a_n=n$ has no accumulation points [BOARD PROOF]

**Claim.** The sequence $a_n=n$ has **no** accumulation point in $\mathbb R$.

### Proof

Suppose, for contradiction, that $x\in\mathbb R$ is an accumulation point. Choose the neighbourhood radius $\varepsilon=1$.

By the **Archimedean Property**, choose $N\in\mathbb N$ with

$$\boxed{N>x+1.}$$

Then every $n\ge N$ satisfies

$$a_n=n\ge N>x+1,$$

so

$$a_n\notin(x-1,x+1).$$

Hence there is **no** index $n\ge N$ whose term lies in the selected neighbourhood, contradicting the definition of accumulation point.

Therefore

$$\boxed{\operatorname{Acc}(n)=\varnothing.}\qquad\square$$

> [!note] 해설 — why choose $\varepsilon=1$?
> 누적점이 아님을 보이려면 **모든** $\varepsilon$을 다룰 필요가 없다. 정의를 부정하면 **단 하나의 $\varepsilon>0$과 하나의 cutoff $N$을 찾아**, 그 뒤의 어떤 항도 neighbourhood에 들어오지 않음을 보이면 된다. $\varepsilon=1$은 계산이 간단한 선택이다.

## 16. Example — $a_n=(-1)^n$ has accumulation points $-1$ and $1$ [BOARD]

**Claim.** The sequence

$$-1,1,-1,1,\ldots$$

has accumulation points $-1$ and $1$.

### Proof for $-1$ [BOARD PROOF]

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. Choose an odd index

$$n=2N+1\ge N.$$

Then

$$a_n=(-1)^{2N+1}=-1,$$

and hence

$$|a_n-(-1)|=0<\varepsilon.$$

Therefore $-1$ is an accumulation point.

### Proof for $1$ [SUPPLEMENT — analogous]

Choose the even index $n=2N\ge N$. Then $a_n=1$ and

$$|a_n-1|=0<\varepsilon.$$

Thus $1$ is an accumulation point.

> [!note] [SUPPLEMENT] Why these are the only accumulation points
> If $x\notin\{-1,1\}$, set $\varepsilon=\frac12\min\{|x-1|,|x+1|\}>0$. Then no term, which is always either $-1$ or $1$, lies in $(x-\varepsilon,x+\varepsilon)$. Hence $x$ is not an accumulation point.

$$\boxed{\operatorname{Acc}((-1)^n)=\{-1,1\}.}$$

## 17. Example — $a_n=1/n$ has accumulation point $0$ [BOARD PROOF]

**Claim.** The sequence $a_n=1/n$ has the accumulation point $0$.

### Proof

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. We seek $n\ge N$ satisfying

$$a_n\in(-\varepsilon,\varepsilon).$$

Since $1/n>0$, it is enough to ensure

$$\frac1n<\varepsilon\iff n>\frac1\varepsilon.$$

By the **Archimedean Property**, choose a natural number $n$ so large that

$$\boxed{n>\max\left\{N,\frac1\varepsilon\right\}.}$$

Then $n\ge N$ and

$$0<\frac1n<\varepsilon,$$

so $a_n\in(-\varepsilon,\varepsilon)$. Thus $0$ is an accumulation point. $\square$

> [!note] 해설 — the exact role of the Archimedean Property
> 필요한 것은 $\frac1n<\varepsilon$이지만, 양수의 역수 관계를 이용해 $n>1/\varepsilon$로 고친다. 동시에 $n\ge N$도 필요하므로 **$n>\max\{N,1/\varepsilon\}$**를 요구한다. 오른쪽은 고정된 실수이므로 Archimedean Property를 적용할 수 있다.

> [!note] [SUPPLEMENT] Uniqueness of $0$
> The board's worked argument proves that $0$ is an accumulation point. To see it is the **only** one, suppose $x\ne0$. Put $\varepsilon=|x|/3$. If $x<0$, all terms $1/n>0$ are already outside $(x-\varepsilon,x+\varepsilon)$. If $x>0$, by the Archimedean Property choose $N>3/x$; for $n\ge N$, $1/n<x/3$, while the neighbourhood of $x$ begins at $x-\varepsilon=2x/3$. Thus no sufficiently late term lies in that neighbourhood. Hence $\operatorname{Acc}(1/n)=\{0\}$.

### Examples at a glance

| Sequence | Accumulation points | Key reason |
|---|---|---|
| $a_n=c$ | $\{c\}$ | Every indexed term equals $c$ |
| $a_n=n$ | $\varnothing$ | Eventually lies beyond any fixed real neighbourhood |
| $a_n=(-1)^n$ | $\{-1,1\}$ | Infinitely late odd and even indices |
| $a_n=1/n$ | $\{0\}$ | Choose $n>\max\{N,1/\varepsilon\}$ |

---

# II-2. Accumulation Points and Subsequences

**Photographs:** `1000075885.jpg` (18:45; subsequence proposition), `1000075887.jpg` (18:50; tail proposition).

## 18. Proposition — Every accumulation point of a subsequence is one of the original sequence [BOARD PROOF]

**Proposition.** Let $(b_k)$ be a subsequence of $(a_n)$. If $x$ is an accumulation point of $(b_k)$, then $x$ is also an accumulation point of $(a_n)$.

Equivalently, in the editorial notation,

$$\boxed{\operatorname{Acc}(b_k)\subseteq\operatorname{Acc}(a_n).}$$

### Proof

Let $(b_k)$ be defined by

$$b_k=a_{n_k},$$

where $(n_k)$ is a strictly increasing sequence of natural numbers. Suppose that $x$ is an accumulation point of $(b_k)$.

Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. By the definition of accumulation point, there exists $k\ge N$ such that

$$b_k\in(x-\varepsilon,x+\varepsilon).$$

Because $b_k=a_{n_k}$ and the index sequence satisfies $n_k\ge k$, we have

$$n_k\ge k\ge N$$

and

$$a_{n_k}=b_k\in(x-\varepsilon,x+\varepsilon).$$

Thus the original sequence has a term with index at least $N$ in the prescribed neighbourhood. Since $\varepsilon$ and $N$ were arbitrary, $x$ is an accumulation point of $(a_n)$. $\square$

> [!note] 해설 — exactly where $n_k\ge k$ is used
> 부분수열에서 $k$가 충분히 크다는 사실만으로 원래 수열의 항 번호가 큰지 확인해야 한다. $n_k\ge k$가 그 역할을 한다. 따라서 이 증명은 앞에서 배운 *subsequence index remark*를 실제로 재사용한다.

> [!warning] [SUPPLEMENT] The converse is false for an arbitrary subsequence
> For $a_n=(-1)^n$, $1$ is an accumulation point of the original sequence. But the odd-index subsequence $a_{2k+1}=-1$ has only accumulation point $-1$. 따라서 **원래 수열의 모든 accumulation point가 모든 부분수열에도 남는 것은 아니다**.

## 19. Proposition — A sequence and its tail have the same accumulation points [BOARD PROOF]

**Proposition.** Fix $m\in\mathbb N$, and let

$$b_n=a_{n+m-1}.$$

Then the original sequence and its tail have exactly the same accumulation points:

$$\boxed{\operatorname{Acc}(a_n)=\operatorname{Acc}(b_n).}$$

### Proof — $\operatorname{Acc}(b_n)\subseteq\operatorname{Acc}(a_n)$

Since a tail is a subsequence, the preceding proposition immediately gives

$$\operatorname{Acc}(b_n)\subseteq\operatorname{Acc}(a_n).$$

This is the first direction referred to on the board.

### Proof — $\operatorname{Acc}(a_n)\subseteq\operatorname{Acc}(b_n)$ [BOARD PROOF]

Let $x$ be an accumulation point of $(a_n)$. Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary.

By the definition of accumulation point, there exists an index $j\in\mathbb N$ such that

$$\boxed{j\ge m+N-1\qquad\text{and}\qquad a_j\in(x-\varepsilon,x+\varepsilon).}$$

Set $k:=j-m+1$. Then $k\ge N$, and

$$b_k=a_{k+m-1}=a_j\in(x-\varepsilon,x+\varepsilon).$$

Therefore $x$ is an accumulation point of the tail $(b_n)$.

Since both inclusions hold,

$$\boxed{\operatorname{Acc}(a_n)=\operatorname{Acc}(b_n).}\qquad\square$$

> [!note] 해설 — why may the first finitely many terms be discarded?
> Accumulation point의 정의는 **모든 cutoff $N$ 뒤에서도** 그 점 근처로 돌아오는 항이 존재한다는 조건이다. 따라서 앞의 몇 개 항은 이 조건에 영향을 줄 수 없다. 단순히 "유한 개라서 무시한다"가 아니라, **새 index $k=j-m+1\ge N$**를 구성하는 것이 엄밀한 증명이다.

---

# II-2. Lemma 4 — Nested Interval Property (begun)

**Photographs:** `1000075889.jpg` (18:58), `1000075891.jpg` (19:00).

> [!warning] Important boundary of the source
> 사진에 보이는 교수님의 증명은 **nested intervals의 endpoint inequalities**를 쓰고, $S=\{u_n\}$이 nonempty이고 bounded above임을 확인하여 **$\alpha:=\sup S$**를 정의하는 곳까지이다. **그 다음 $\alpha\in I_n$임을 증명하는 과정은 제공된 사진에 없다.** 아래에서 두 부분을 명시적으로 분리한다.

## 20. Lemma 4 — Statement [BOARD]

**Lemma (Nested Interval Property).** Let

$$I_n=[u_n,v_n]\subseteq\mathbb R$$

be a sequence of nonempty closed intervals such that

$$\boxed{I_{n+1}\subseteq I_n\qquad\text{for every }n\in\mathbb N.}$$

Then there exists a real number $\alpha$ belonging to every interval $I_n$; equivalently,

$$\boxed{\bigcap_{n=1}^{\infty}I_n\ne\varnothing.}$$

**Meaning.** A nested sequence of nonempty **closed and bounded** intervals always has at least one common point.

> [!note] 해설 — why closed and nested?
> $I_{n+1}\subseteq I_n$은 다음 구간이 이전 구간 안에 완전히 들어간다는 뜻이다. 양 끝점이 움직여도 구간들의 공통 부분이 사라지지 않는다는 결론은 실수의 완비성(*Supremum Property*)과 연결된다. Closed interval이라는 조건이 중요하며, open intervals로 무작정 바꾸면 같은 명제가 성립하지 않는다.

## 21. Proof — photographed portion only [BOARD PROOF, INCOMPLETE]

**Step 1. Endpoint inequalities.** Since $I_{n+1}\subseteq I_n$ and both are nonempty closed intervals,

$$\boxed{u_n\le u_{n+1}\le v_{n+1}\le v_n\qquad\text{for all }n.}$$

In particular, the left endpoints $(u_n)$ form an increasing sequence, while the right endpoints $(v_n)$ form a decreasing sequence.

**Step 2. Define the set of left endpoints.** Let

$$\boxed{S:=\{u_n:n\in\mathbb N\}.}$$

This set is nonempty because $u_1\in S$.

**Step 3. Show that $S$ is bounded above.** Because the intervals are nested, every $I_n$ is contained in $I_1=[u_1,v_1]$. In particular,

$$u_n\le v_1\qquad\text{for every }n.$$

Thus $v_1$ is an upper bound for $S$.

**Step 4. Apply the Supremum Property.** Since $S$ is nonempty and bounded above, the Supremum Property yields

$$\boxed{\alpha:=\sup S\in\mathbb R.}$$

**This is the last verified step in the supplied photographs.**

## 22. [SUPPLEMENT] Completion of the Nested Interval Property proof

> [!warning] Not part of the verified 19:00 board
> 다음은 학생이 증명을 마저 이해할 수 있도록 덧붙인 **수학적으로 표준적인 완성**이다. 실제 교수님의 수업에서 여기까지 다루었다는 뜻이 아니다.

We must prove that $\alpha\in I_n$ for every $n$. Because $\alpha=\sup S$ and $u_n\in S$,

$$\boxed{u_n\le\alpha\qquad\text{for every }n.}$$

It remains to show $\alpha\le v_n$. Fix any $n\in\mathbb N$. We claim that **$v_n$ is an upper bound for all of $S$**. Indeed, for any $k\in\mathbb N$:

- If $k\le n$, then $u_k\le u_n\le v_n$.
- If $k\ge n$, then $u_k\le v_k\le v_n$.

Thus $u_k\le v_n$ for every $k$, so $v_n$ is an upper bound of $S$. As $\alpha=\sup S$ is its **least upper bound**,

$$\boxed{\alpha\le v_n.}$$

Combining the two bounds gives

$$u_n\le\alpha\le v_n.$$

Therefore $\alpha\in[u_n,v_n]=I_n$ for every $n$, and hence

$$\boxed{\alpha\in\bigcap_{n=1}^{\infty}I_n.}$$

In particular the intersection is nonempty. $\square$

> [!note] 해설 — the non-obvious move
> $\alpha=\sup\{u_n\}$를 생각한 이유는 **모든 left endpoint보다 오른쪽에 있는 점**을 만들기 위해서다. 하지만 그것만으로는 각 $v_n$보다 왼쪽에 있다는 것을 보장하지 않는다. 따라서 **각 $v_n$이 전체 $S$의 upper bound**임을 보여 $\alpha\le v_n$을 얻는다. 이 부분이 증명을 완성하는 핵심이며, 사진에는 아직 보이지 않는다.

---

# Conceptual connections and proof dependencies

This lecture proceeds through a sequence of increasingly structural ideas:

$$
\begin{gathered}
\text{Sequence }(a_n)
\longrightarrow\text{monotonicity and boundedness}
\longrightarrow\text{subsequences and tails}\\[5pt]
\longrightarrow\text{accumulation points}
\longrightarrow\text{nested closed intervals / completeness}.
\end{gathered}
$$

## Reused results from earlier lectures

| Earlier concept | Where it is used today | Exact role |
|---|---|---|
| Definition of boundedness | Propositions (1)–(5) | Common upper/lower bounds, quantified over all indices |
| Absolute value | Proposition (1) | Repackages two bounds into $|a_n|\le C$ |
| Archimedean Property | $a_n=n$ and $a_n=1/n$ examples | Chooses an index beyond any prescribed real threshold |
| $\varepsilon$-neighbourhood | Accumulation point definition | Makes “arbitrarily near” precise |
| Strict increase of $n_k$ | Accumulation points of subsequences | Supplies $n_k\ge k$ |
| Supremum Property | Nested Interval Property | Creates $\alpha=\sup\{u_n\}$ |

## Proof strategy notes (English sentences for exams)

1. **Definition-driven proof:** *Let $\varepsilon>0$ and $N\in\mathbb N$ be arbitrary. We shall find $n\ge N$ such that $|a_n-x|<\varepsilon$.*
2. **Disproof of accumulation:** *Choose $\varepsilon>0$ and $N\in\mathbb N$ so that every $n\ge N$ satisfies $|a_n-x|\ge\varepsilon$.*
3. **Upper-bound argument:** *Since $a_n\le M$ for every $n$, $M$ is an upper bound of the sequence.*
4. **Subsequence index transfer:** *As $n_k\ge k\ge N$, the selected term belongs to the original sequence beyond the prescribed index threshold.*
5. **Completeness argument:** *The set $S$ is nonempty and bounded above. Therefore, by the Supremum Property, $\alpha=\sup S$ exists.*

> [!important] 해설 — the difference between two quantifier patterns
> **Accumulation point**의 정의는
> $$\boxed{\forall\varepsilon>0\;\forall N\;\exists n\ge N:\ |a_n-x|<\varepsilon.}$$
> 반면 “어떤 $N$ 이후의 **모든** 항이 neighbourhood 안에 들어온다”는 훨씬 강한 조건이다. 교수님이 오늘 accumulation의 정의에서 $\forall N\exists n$을 선택한 이유를 이해하는 데 이 구별이 중요하다. 두 명제를 혼동하지 말자.

---

# Verification checklist — lecture coverage

| Content | Status in supplied photographs | In this note |
|---|---|---|
| Monotone: five definitions | **[BOARD]** | §1 |
| Examples $1/n$, $n$, $2$, $(-1)^n$, $(-3)^n$ | **[BOARD]** | §2 |
| Definition of subsequence | **[BOARD]** | §3 |
| Even/odd subsequence of $(-1)^n$ | **[BOARD]** | §4 |
| Remark $n_k\ge k$ | **[BOARD]** | §5 |
| Proposition (1), $|a_n|\le C$ criterion | **[BOARD PROOF]** | §6 |
| Proposition (2), sum of upper/lower bounded sequences | **[BOARD]**, upper proof visible | §7 |
| Proposition (3), negation switches upper/lower bound | **[BOARD PROOF]** | §8 |
| Proposition (4), subsequences inherit upper bounds | **[BOARD PROOF]** | §9 |
| Tail definition and Proposition (5) | **[BOARD PROOF]**, lower detail supplemented | §§10–11 |
| Proposition (6), monotonicity passes to subsequences | **[STATED]** | §12 |
| Accumulation point definition and quantifiers | **[BOARD]** | §13 |
| Constant sequence accumulation point | **[BOARD]**, uniqueness supplemented | §14 |
| $a_n=n$: no accumulation points | **[BOARD PROOF]** | §15 |
| $a_n=(-1)^n$: accumulation points $\pm1$ | **[BOARD]**, parts supplemented | §16 |
| $a_n=1/n$: accumulation point $0$ | **[BOARD PROOF]** | §17 |
| Accumulation points of subsequences | **[BOARD PROOF]** | §18 |
| Accumulation points of tails | **[BOARD PROOF]** | §19 |
| Lemma 4: Nested Interval Property | **[BOARD]**, proof only through $\alpha=\sup S$ | §§20–22 |
| Items explicitly marked `EXERCISE` / `EXERC.` | None legible in these 14 photos | No invented exercises |

---

# Appendix A. Photographic source register — all 14 photographs

> [!info] Reconciliation of photo order and duplicates
> The material follows **17:39 → 19:00**, but the same upper board is sometimes visible again in a later photograph while a lower board has new information. The **17:40** photograph is a close-up; at **18:02–18:11** an upper board persists while the lower board adds material; these have **not** been counted as additional propositions. The earliest substantive appearance of each topic controls its placement in the lecture narrative.

| # | Filename | Visible time | Unique content / overlap |
|---:|---|---|---|
| 1 | `1000075875.jpg` | 17:39 | Five monotonicity definitions; examples; beginning of subsequence definition |
| 2 | `1000075876.jpg` | 17:40 | Closer view of the same monotonicity examples and subsequence definition; overlaps #1 |
| 3 | `1000075877.jpg` | 17:45 | Even/odd subsequences of $(-1)^n$; remark $n_k\ge k$ |
| 4 | `1000075878.jpg` | 17:54 | Proposition (1): bounded iff $|a_n|\le C$; proof by upper/lower bounds |
| 5 | `1000075879.jpg` | 18:02 | Proposition (2), sums; Proposition (3), negated sequence; start Proposition (4) |
| 6 | `1000075880.jpg` | 18:11 | Proposition (2a) and (3) proofs remain visible; Proposition (4) proof; definition of tail and Proposition (5) begin |
| 7 | `1000075881.jpg` | 18:18 | Reverse direction of Proposition (5) using a finite maximum; Proposition (6) about monotone subsequences |
| 8 | `1000075882.jpg` | 18:22 | **II-2 Accumulation Points** begins: neighbourhood and quantified definition |
| 9 | `1000075883.jpg` | 18:34 | Constant sequence, $a_n=n$, and $(-1)^n$ accumulation-point examples; Archimedean argument |
| 10 | `1000075884.jpg` | 18:40 | Continuation of $(-1)^n$ example on upper board; $a_n=1/n$ and Archimedean choice $n>\max\{N,1/\varepsilon\}$ |
| 11 | `1000075885.jpg` | 18:45 | Accumulation point of a subsequence is one of the original sequence; complete photographed argument |
| 12 | `1000075887.jpg` | 18:50 | Original sequence and tail share accumulation points; the proof begins |
| 13 | `1000075889.jpg` | 18:58 | Tail-accumulation proof finishes above; **Lemma 4 (Nested Interval Property)** begins below with endpoint inequalities |
| 14 | `1000075891.jpg` | 19:00 | Nested Interval Property continued: $S=\{u_n:n\in\mathbb N\}$ is nonempty and bounded above; $\alpha=\sup S$ |

> [!warning] Timestamp correction
> The 14 photographs actually span `1000075875.jpg` (17:39) to `1000075891.jpg` (19:00), and **the files `1000075885`, `1000075887`, `1000075889`, `1000075891` are four distinct photos**. The source register above describes their topic mapping; where a board includes a timestamp visible near a photo edge, that stamped time is more authoritative than its position in a reconstructed teaching sequence.

# Appendix B. Limits of reconstruction

- Every photo is a snapshot; an absent written proof does not prove that no oral proof was given.
- Minor notation has been standardized ($b_k$, $n_k$, $m$, $N$) to avoid indexing collisions in the photographed arguments. The actual **meaning and dependence of each step** are preserved.
- The **subsequence condition $n_k\ge k$**, **tail indexing $a_{n+m-1}$**, **$\forall\varepsilon\,\forall N\,\exists n\ge N$**, and the **Nested Interval Property's stopping point at $\alpha=\sup S$** have been retained explicitly.
- Some examples are stated as having "exactly" certain accumulation points; when the board visibly proves only membership, **uniqueness is marked [SUPPLEMENT]**.
- The optional completion of the nested-interval proof is explicitly separated from the photographed portion. No convergence/limit definition or further lemma is attributed to this lecture.
