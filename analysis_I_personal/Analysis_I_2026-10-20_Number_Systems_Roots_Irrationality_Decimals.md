---
title: "Analysis I — Roots, Irrational Numbers, Decimal Expansions, Absolute Value"
date: 2026-10-20
course: Analysis I
lecture: "I-5-6 to I-5-9"
tags:
  - mathematics/analysis
  - analysis-I
  - real-numbers
  - supremum
  - archimedean-property
  - lecture-notes
status: "Reconstructed from 12 blackboard photographs; necessary proof completions identified"
---

# Analysis I — Lecture Notes (20 October 2026)

> [!abstract] Scope and source convention
> 이 노트는 **10월 20일 교수님 판서 사진 12장(13:16–14:30 무렵)**을 바탕으로 정리했다. **10월 14일 노트와 같은 서술 방식**으로, 강의 순서를 따라 **Definition / Theorem / Proof**를 서술하고 필요한 곳에 한국어 **해설**을 덧붙였다. 판서에 실제로 보이는 논증의 방향을 유지하되, 판서만으로 정당화가 부족한 곳은 **Supplement / Clarification**으로 구분했다. 따라서 이것은 교수님의 구두 설명까지 그대로 옮긴 녹취록이 아니라, **판서에 충실하도록 복원하고 수학적으로 검토한 학습 노트**다.
>
> **이전 강의와의 연결:** 10월 14일에는 *Existence of Roots* 정리에서 $E$의 nonemptiness, boundedness, $y=\sup E$까지 증명했다. **10월 20일에는 그 뒤의 두 가지 모순 논증을 완성**하고, irrational numbers, decimal expansions, absolute value로 진행했다.
>
> [!warning] Notation
> 이 강의에서는 $\mathbb R$을 이미 구성된 ordered field로 사용한다. 10월 13–14일에 배운 Dedekind cut 구성과 양립하지만, 이번 증명에서는 매번 실수의 집합 표현으로 되돌아가지 않는다.
>
> - *Roots:* $x>0$와 지수 $n\in\mathbb N$은 **고정**한다. $E$의 원소는 $t$, $y=\sup E$는 **고정된 후보 근**, $m\in\mathbb N$은 Archimedean Property로 **충분히 크게 선택하는 보조 정수**다. **$n$과 $m$은 서로 다른 역할이다.**
> - *Irrationality:* $m_0/n_0$는 가정한 유리수 표현, $m_1$은 집합의 least element, $n_1$은 대응하는 정수다. 흐릿한 판서의 첨자를 혼동하지 않도록 통일했다.
> - *Decimals:* $a_k$는 **digit**, $E_k$는 **finite decimal truncation**, $k$는 자릿수의 index다.

## Lecture map

1. **I-5-6: Existence of Roots of Positive Numbers (continued)** — $y=\sup E$에서 $y^n<x$와 $y^n>x$를 각각 배제하여 $y^n=x$ 증명 완료.
2. **I-5-7: Irrational Numbers** — divisibility, even/odd, even-square lemma, $\sqrt2$의 무리성을 Well-ordering Principle로 증명.
3. **I-5-8: Decimal Expansions** — digit를 귀납적으로 구성하고 truncations의 supremum이 원래 실수임을 증명.
4. **I-5-9: Absolute Value** — 정의, 네 가지 성질, $\varepsilon$-neighbourhood 도입.

---

# I-5-6. Existence of Roots of Positive Numbers (continued)

## Theorem

**Theorem (Existence of positive $n$-th roots).** Let $x\in\mathbb R$ satisfy $x>0$, and let $n\in\mathbb N$. Then there exists $y\in\mathbb R$ such that

$$\boxed{y>0\quad\text{and}\quad y^n=x.}$$

**Meaning.** For every positive real number $x$ and every positive integer $n$, there exists a positive real number whose $n$-th power equals $x$.

## Proof — continuation of the 14 October lecture

Recall the set defined in the previous lecture:

$$\boxed{E:=\{t\in\mathbb R:t>0\text{ and }t^n<x\}.}$$

The 14 October proof showed that $E$ is **nonempty** and **bounded above**. By the Supremum Property, we can define

$$\boxed{y:=\sup E>0.}$$

> [!note] Review — what was already established on 14 October
> The proof of nonemptiness used $t_0=x/(1+x)$. Then $0<t_0<1$ and $t_0^n\le t_0<x$, so $t_0\in E$. To show boundedness, one can take $M=1+x$: any $t>M$ satisfies $t^n\ge t>x$ and therefore cannot belong to $E$.
>
> 이것은 **지난 강의의 내용 복습**이지, 오늘 새로 증명했다고 주장하는 부분이 아니다.

We must now prove that $y^n=x$. By trichotomy, exactly one of $y^n<x$, $y^n=x$, or $y^n>x$ holds. We shall rule out both strict inequalities.

### Algebraic identity used in both cases

For every positive integer $n$,

$$\boxed{a^n-b^n=(a-b)\left(a^{n-1}+a^{n-2}b+\cdots+ab^{n-2}+b^{n-1}\right).}$$

The sum contains exactly **$n$ terms**. This identity converts a difference between two $n$-th powers into a first-order difference multiplied by a controlled sum. The proof below uses algebraic inequalities, not an assumed theorem about continuity.

### (1) Suppose $y^n<x$

Suppose, for contradiction, that

$$y^n<x.$$

Then $x-y^n>0$. The aim is to find **an element of $E$ larger than its upper bound $y$**. We therefore try $y+1/m$ with a sufficiently large $m\in\mathbb N$.

For $m\ge2$, $0<1/m<1$. By the difference-of-powers identity,

$$
\begin{aligned}
\left(y+\frac1m\right)^n-y^n
&=\frac1m\sum_{j=0}^{n-1}\left(y+\frac1m\right)^{n-1-j}y^j\\
&\le \frac{n(1+y)^{n-1}}m.
\end{aligned}
$$

The inequality holds because $0<y<y+1/m<1+y$, and each of the $n$ terms in the sum is at most $(1+y)^{n-1}$.

By the **Archimedean Property**, choose $m\in\mathbb N$ large enough that

$$\boxed{m\ge2\quad\text{and}\quad m>\frac{n(1+y)^{n-1}}{x-y^n}.}$$

It follows that

$$
\begin{aligned}
\left(y+\frac1m\right)^n-y^n
&\le \frac{n(1+y)^{n-1}}m\\
&<x-y^n.
\end{aligned}
$$

Hence

$$\boxed{\left(y+\frac1m\right)^n<x.}$$

Thus $y+1/m\in E$, but $y+1/m>y=\sup E$. This contradicts the fact that $y$ is an **upper bound** for $E$.

Therefore **$y^n<x$ is impossible**.

> [!note] 해설 — 왜 $y+1/m$인가?
> $y^n<x$라면 아직 $x-y^n>0$만큼의 여유가 있다. $m$을 충분히 크게 잡으면 $1/m$이 작아져, $y$를 조금 늘려도 $(y+1/m)^n<x$를 유지할 수 있다. 그러나 그 경우 **supremum보다 큰 원소가 $E$에 존재**하게 된다. 교수님은 이 모순을 만들기 위해 $y+1/m$을 택한 것이다.

### (2) Suppose $y^n>x$

Suppose, for contradiction, that

$$y^n>x.$$

This time the aim is to construct **an upper bound of $E$ smaller than $y$**, contradicting the fact that $y$ is the **least** upper bound.

Choose $m\in\mathbb N$ so large that $1/m<y$. Then $0<y-1/m<y$. By the difference-of-powers identity,

$$
\begin{aligned}
y^n-\left(y-\frac1m\right)^n
&=\frac1m\sum_{j=0}^{n-1}y^{n-1-j}\left(y-\frac1m\right)^j\\
&\le\frac{ny^{n-1}}m.
\end{aligned}
$$

Again, by the Archimedean Property, choose $m$ to satisfy **both**

$$\boxed{m>\frac1y\quad\text{and}\quad m>\frac{ny^{n-1}}{y^n-x}.}$$

Then

$$
\begin{aligned}
y^n-\left(y-\frac1m\right)^n
&\le\frac{ny^{n-1}}m\\
&<y^n-x.
\end{aligned}
$$

Consequently,

$$\boxed{\left(y-\frac1m\right)^n>x.}$$

Now let $t\in E$. By definition, $0<t$ and $t^n<x$. Thus

$$t^n<x<\left(y-\frac1m\right)^n.$$

Both $t$ and $y-1/m$ are positive. Since taking the $n$-th power preserves strict order for positive real numbers,

$$t<y-\frac1m.$$

As $t\in E$ was arbitrary, **$y-1/m$ is an upper bound of $E$**. But

$$y-\frac1m<y=\sup E,$$

contradicting the minimality of $y$ among upper bounds.

Therefore **$y^n>x$ is impossible**.

> [!note] 해설 — 두 모순의 차이
> - **Case (1):** $y$ **위쪽**에 $E$의 원소 $y+1/m$을 만든다. 이는 $y$가 upper bound라는 사실과 모순이다.
> - **Case (2):** $y$ **아래쪽**에 새로운 upper bound $y-1/m$을 만든다. 이는 $y$가 *least* upper bound라는 사실과 모순이다.
>
> $m$은 두 경우에서 각각 새로 선택해도 된다. $n$은 처음부터 끝까지 고정된 지수다.

### (3) Conclusion

Since neither $y^n<x$ nor $y^n>x$ can hold, we conclude that

$$\boxed{y^n=x.}\qquad\square$$

The positive solution is denoted

$$\boxed{y=\sqrt[n]{x}=x^{1/n}.}$$

The board remarks that $y^n=x$ may have more than one real solution, but the $n$-th root of a **positive** number denotes the positive solution.

> [!note] Supplement — uniqueness of the positive root
> If $0<u<v$, then $u^n<v^n$. Therefore two distinct positive numbers cannot both satisfy $t^n=x$. This justifies the word **the** positive $n$-th root. This short argument is a supporting clarification, not a separately photographed proof.

---

# I-5-7. Irrational Numbers

## Definition

**Definition (Irrational number).** The irrational numbers are the real numbers that are not rational:

$$\boxed{\mathbb R\setminus\mathbb Q.}$$

A rational number has the form $p/q$ with $p,q\in\mathbb Z$ and $q\ne0$. An irrational number admits no such representation.

## 1. Divisibility and parity

**Definition (Divisibility).** Let $a,b\in\mathbb Z$. We say that **$a$ divides $b$**, written $a\mid b$, if

$$\boxed{\exists k\in\mathbb Z:\ b=ka.}$$

**Definition (Even and odd).** An integer $b$ is **even** if $2\mid b$, and **odd** otherwise. Equivalently, for some integer $k$,

$$\text{even: }b=2k,\qquad\text{odd: }b=2k+1.$$

## 2. A lemma on squares

**Lemma.** If $m\in\mathbb Z$ and $m^2$ is even, then $m$ is even:

$$\boxed{2\mid m^2\Longrightarrow 2\mid m.}$$

### Proof (by contrapositive)

Suppose that $m$ is odd. Then $m=2a+1$ for some $a\in\mathbb Z$, so

$$
\begin{aligned}
m^2&=(2a+1)^2\\
&=4a^2+4a+1\\
&=2(2a^2+2a)+1.
\end{aligned}
$$

Thus $m^2$ is odd. By contraposition, if $m^2$ is even, then $m$ is even. $\square$

> [!note] Proof language
> **We prove the contrapositive.** If $m$ were odd, its square would also be odd. Therefore, whenever $m^2$ is even, $m$ must be even.

## 3. The irrationality of $\sqrt2$

**Theorem.** $\sqrt2$ is irrational:

$$\boxed{\sqrt2\notin\mathbb Q.}$$

### Proof (using the Well-ordering Principle)

Suppose, for contradiction, that $r:=\sqrt2\in\mathbb Q$. Since $r>0$, we may write

$$r=\frac{m_0}{n_0},\qquad m_0,n_0\in\mathbb N.$$

Squaring gives

$$\boxed{m_0^2=2n_0^2.}$$

Define

$$\boxed{S:=\{m\in\mathbb N:\exists n\in\mathbb N\text{ such that }m^2=2n^2\}.}$$

Because $m_0\in S$, the set $S$ is nonempty. By the **Well-ordering Principle**, $S$ has a least element, say $m_1$. There exists $n_1\in\mathbb N$ such that

$$\boxed{m_1^2=2n_1^2.}$$

Since $m_1^2$ is even, the preceding lemma shows that $m_1$ is even. Thus

$$m_1=2k\qquad\text{for some }k\in\mathbb N.$$

Substitution yields

$$4k^2=2n_1^2\quad\Longrightarrow\quad\boxed{n_1^2=2k^2.}$$

> [!warning] Clarification — completing the descent
> 사진의 마지막 계산은 $m_1=2k$와 $k<m_1$을 향하지만, **최소성의 모순**을 얻으려면 단순히 작은 자연수 $k$가 아니라 **$k\in S$**를 증명해야 한다. 그 연결이 판서에서 충분히 명료하지 않아 아래와 같이 엄밀하게 채웠다. 교수님의 핵심 전략인 *well-ordering / minimal element*는 바꾸지 않았다.

From $n_1^2=2k^2$, the lemma implies that $n_1$ is even. Write

$$n_1=2\ell\qquad(\ell\in\mathbb N).$$

Then

$$4\ell^2=2k^2\quad\Longrightarrow\quad\boxed{k^2=2\ell^2.}$$

Hence $k\in S$ by the definition of $S$. But $m_1=2k$ and $k>0$, so

$$\boxed{k\in S\quad\text{and}\quad k<m_1.}$$

This contradicts the assumption that $m_1$ is the least element of $S$. Therefore $\sqrt2$ is irrational. $\square$

> [!note] 해설 — 왜 well-ordering을 사용하는가?
> 유리수라고 가정해서 생기는 후보들의 **양의 정수 numerator 집합** $S$를 만들고, 가장 작은 후보 $m_1$을 선택한다. 그 후보로부터 더 작은 후보 $k\in S$가 나오면 모순이다. 이는 기약분수를 먼저 택하는 표준 증명과 논리적으로 관련 있지만, **판서에서는 최소 원소 접근을 선택**했다.

---

# I-5-8. Decimal Expansions

## Theorem

**Theorem (Decimal expansion of positive real numbers).** For every $x\in\mathbb R$ with $x>0$, there exist

$$a_0\in\mathbb N_0,\qquad a_k\in\{0,1,\ldots,9\}\quad(k\ge1)$$

such that

$$\boxed{x=\sup\left\{a_0+\frac{a_1}{10}+\cdots+\frac{a_k}{10^k}:k\in\mathbb N_0\right\}.}$$

The theorem gives a rigorous definition of a decimal expansion using the supremum of its finite approximations. For example, the familiar representation $\sqrt2=1.4142\ldots$ corresponds to the sequence $1,1.4,1.41,1.414,1.4142,\ldots$.

## Proof (using well-ordering, induction, and the Supremum Property)

### (1) Construct the integer part $a_0$

Define

$$S:=\{m\in\mathbb N:m>x\}.$$

The Archimedean Property shows that $S$ is nonempty. By the Well-ordering Principle, $S$ has a least element $m_0$. Set

$$\boxed{a_0:=m_0-1.}$$

By minimality of $m_0$,

$$\boxed{a_0\le x<a_0+1.}$$

> [!note] Clarification — the left inequality
> If $m_0>1$ and $m_0-1>x$, then $m_0-1\in S$, contrary to minimality. If $m_0=1$, then $a_0=0\le x$ because $x>0$. This justifies the claim without overlooking the $m_0=1$ case.

Define $E_0:=a_0$. We have

$$E_0\le x<E_0+1.$$

### (2) Construct the decimal digits inductively

Suppose digits $a_0,a_1,\ldots,a_{k-1}$ have been chosen and let

$$\boxed{E_{k-1}:=\sum_{i=0}^{k-1}\frac{a_i}{10^i}.}$$

Assume the **induction hypothesis**

$$\boxed{E_{k-1}\le x<E_{k-1}+\frac1{10^{k-1}}.}$$

We want to choose a digit $a_k\in\{0,\ldots,9\}$ and define

$$\boxed{E_k:=E_{k-1}+\frac{a_k}{10^k}}$$

so that

$$\boxed{E_k\le x<E_k+\frac1{10^k}.}$$

> [!warning] Clarification — what the digit choice must mean
> 판서에는 $E_{k-1}+a_k/10^k\le x$를 만족하도록 digit를 선택한 뒤 곧바로 $E_k\le x<E_k+10^{-k}$로 진행한 것으로 보인다. 그러나 앞의 **하한 조건만** 만족하는 아무 digit나 선택해서는 상한을 보장할 수 없다. 아래의 **largest admissible digit**는 판서의 결론을 성립시키는 데 필요한 엄밀한 보충이다. 교수님이 이를 구두로 설명했는지는 사진만으로 확인할 수 없다.

Choose $a_k$ to be the **largest** integer $d\in\{0,\ldots,9\}$ satisfying

$$E_{k-1}+\frac{d}{10^k}\le x.$$

The set of admissible digits is nonempty (it contains $0$) and finite, so the largest digit exists. This immediately yields $E_k\le x$.

To show the strict upper bound, there are two cases:

- If $a_k\le8$, maximality implies $E_{k-1}+(a_k+1)/10^k>x$.
- If $a_k=9$, the induction hypothesis implies
  $$x<E_{k-1}+\frac{10}{10^k}=E_k+\frac1{10^k}.$$

Thus in either case,

$$\boxed{E_k\le x<E_k+\frac1{10^k}.}$$

By mathematical induction, such digits can be constructed for every $k\ge1$.

> [!note] 해설 — 왜 이 부등식을 유지하는가?
> $E_k$는 $x$보다 크지 않은 $k$자리까지의 decimal approximation이다. 오차가 $0\le x-E_k<10^{-k}$이기 때문에 자릿수가 늘어날수록 그 오차를 **임의로 작게** 만들 수 있다. 다음 단계의 supremum 증명이 바로 이 부등식에 의존한다.

### (3) Show that the supremum of the approximations equals $x$

Define

$$\boxed{A:=\{E_0,E_1,E_2,\ldots\}.}$$

Since $E_k\le x$ for every $k$, $x$ is an upper bound for $A$. As $A$ is nonempty, the Supremum Property gives

$$\boxed{y:=\sup A\le x.}$$

Suppose, for contradiction, that $y<x$. Then $x-y>0$. By the Archimedean Property, choose $k\in\mathbb N$ large enough that

$$\boxed{\frac1{10^k}<x-y.}$$

> [!note] Clarification — why such $k$ exists
> By the Archimedean Property we can take $k>1/(x-y)$. Since $10^k\ge k$ for every positive integer $k$ (provable by induction),
>
> $$\frac1{10^k}\le\frac1k<x-y.$$
>
> This gives the required $k$ without appealing to limits that have not yet been introduced.

By the digit construction,

$$x<E_k+\frac1{10^k},$$

and therefore

$$E_k>x-\frac1{10^k}>y.$$

But $E_k\in A$ and $y=\sup A$, so this contradicts the fact that $y$ is an upper bound for $A$. Hence $y=x$, and

$$\boxed{x=\sup\{E_0,E_1,E_2,\ldots\}.}\qquad\square$$

## Remarks

We write the decimal expansion in the familiar form

$$x=a_0.a_1a_2a_3\ldots.$$

The board mentions trailing zeros, such as $1.25=1.25000\ldots$, and notes that negative real numbers can be written with a leading minus sign.

> [!note] Supplement — uniqueness is a separate issue
> Decimal expansions need not be unique when infinite tails of nines are allowed, e.g. $1.000\ldots=0.999\ldots$. **The supplied photographs establish existence, not a separate uniqueness theorem.** This remark is additional mathematical context.

---

# I-5-9. Absolute Value

## Definition

**Definition (Absolute value).** For $x\in\mathbb R$, define

$$\boxed{|x|:=\begin{cases}x,&x\ge0,\\-x,&x<0.\end{cases}}$$

**Examples on the board.**

$$|\sqrt2|=\sqrt2,\qquad|-\sqrt2|=\sqrt2,\qquad|0|=0.$$

## Proposition — properties of absolute value

For $a,b\in\mathbb R$, the board lists:

1. **Triangle Inequality:** $|a+b|\le|a|+|b|$.
2. **Reverse Triangle Inequality (one-sided version):** $|a+b|\ge|a|-|b|$.
3. **Product:** $|ab|=|a|\,|b|$.
4. **Quotient** ($b\ne0$): $\left|\frac ab\right|=\frac{|a|}{|b|}$.

These are **statements listed on the board**. The supplied photographs do not show individual complete proofs.

> [!note] Supplement — the usual symmetric reverse inequality
> Interchanging $a,b$ in property (2) yields $|a+b|\ge|b|-|a|$. Together the two bounds give
>
> $$\boxed{|a+b|\ge\bigl||a|-|b|\bigr|.}$$
>
> This stronger, symmetric form is a consequence, not the exact statement written as item (2).

## $\varepsilon$-Neighbourhood of a Point

The final photograph connects an absolute-value inequality to an open interval and introduces an **$\varepsilon$-neighbourhood**.

> [!warning] Board notation check
> 마지막 판서의 왼쪽 수식은 $|x-\varepsilon|<h$처럼 보이지만, 오른쪽은 $(h-\varepsilon,h+\varepsilon)$로 적혀 있다. 이 두 식은 그대로는 동치가 아니다. **중심 $h$, 반지름 $\varepsilon>0$**인 neighbourhood의 수학적으로 올바른 표기는 아래와 같다. 사진의 가독성 문제인지 원래 판서의 실수인지는 단정하지 않는다.

**Definition ($\varepsilon$-neighbourhood).** Let $h\in\mathbb R$ and $\varepsilon>0$. Define

$$\boxed{N_\varepsilon(h):=\{x\in\mathbb R:|x-h|<\varepsilon\}.}$$

The inequality is equivalent to

$$
\begin{aligned}
|x-h|<\varepsilon
&\iff -\varepsilon<x-h<\varepsilon\\
&\iff h-\varepsilon<x<h+\varepsilon.
\end{aligned}
$$

Therefore,

$$\boxed{N_\varepsilon(h)=(h-\varepsilon,h+\varepsilon).}$$

> [!note] 해설 — Why is this useful?
> $|x-h|$는 실수직선 위에서 $x$와 $h$ 사이의 거리다. $|x-h|<\varepsilon$는 **$x$가 중심 $h$에서 거리 $\varepsilon$ 미만에 있다**는 말이다. 이 개념은 이후 limit, continuity, topology에서 반복해서 사용된다. (이 미래 연결은 보충 설명이다.)

---

# Summary: conceptual dependency

$$
\begin{gathered}
\text{Dedekind cuts and ordered real numbers}\\
\Downarrow\\
\text{Supremum Property and Archimedean Property}\\
\Downarrow\\
\text{Existence of positive }n\text{-th roots}\quad\text{and}\quad\text{decimal expansions}.
\end{gathered}
$$

The **Well-ordering Principle** supplies the minimal-element argument for the irrationality of $\sqrt2$ and for the integer part of a decimal expansion. The final absolute-value section introduces notation for describing distances and neighbourhoods on $\mathbb R$.

## Lecture completion checklist

- [x] Continuation of 14 October: $E\ne\varnothing$, $E$ bounded above, $y=\sup E$ (reviewed from earlier lecture)
- [x] Roots: $y^n<x$ contradicted by an element of $E$ above $y$
- [x] Roots: $y^n>x$ contradicted by a smaller upper bound of $E$
- [x] Roots: existence of $y>0$ with $y^n=x$ established
- [x] Divisibility and even/odd — defined
- [x] Lemma: even square implies even integer — proved by contrapositive
- [x] $\sqrt2\notin\mathbb Q$ — well-ordering proof completed; one membership step supplied as clarification
- [x] Decimal expansion: integer part and digits constructed; **maximal-digit condition clarified**
- [x] Decimal expansion: $x=\sup\{E_k\}$ proved
- [x] Absolute-value definition and four properties — **stated, complete proofs not visible**
- [x] $\varepsilon$-neighbourhood — introduced; **photographed notation inconsistency flagged**

## Review questions (optional; not lecture content)

1. Let $E=\{t>0:t^n<x\}$ and $y=\sup E$. Why does $y^n<x$ suggest finding an element of $E$ **greater** than $y$?
2. Why would $y^n>x$ imply a **smaller upper bound** if we chose $m$ sufficiently large?
3. Which integer is fixed and which is chosen: the exponent $n$ or the auxiliary integer $m$?
4. In the proof that $\sqrt2$ is irrational, why must we establish **both** $k<m_1$ and $k\in S$?
5. Why can an arbitrary admissible decimal digit fail to give $E_k\le x<E_k+10^{-k}$?
6. How does $x-E_k<10^{-k}$ imply $x=\sup\{E_k\}$?
7. Prove $|a+b|\le|a|+|b|$ from the absolute-value definition.
8. Explain in English why $|x-h|<\varepsilon$ describes an open interval centred at $h$.

---

*Source: 12 photographs of the Analysis I board dated 20 October 2026; continuity with the 14 October 2026 reconstructed lecture notes. Explanations explicitly labeled **Supplement / Clarification** are mathematical completions, not asserted verbatim lecture content.*
