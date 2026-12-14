---
title: "Analysis I — Absolute Value, Complex Numbers, and Sequences"
date: 2026-10-27
course: Analysis I
lecture: "I-5-9 (continued), I-6, II-1"
tags:
  - mathematics/analysis
  - analysis-I
  - absolute-value
  - complex-numbers
  - ordered-fields
  - sequences
  - boundedness
  - lecture-notes
status: "Reconstructed from 20 blackboard photographs; duplicates reconciled; board proofs distinguished from supplements"
---

# Analysis I — Lecture Notes (27 October 2026)

> [!abstract] Scope and source convention
> 이 노트는 **2026년 10월 27일 강의 판서 사진 20장**(사진에 기록된 시각 **13:07–14:32**)을 바탕으로, 이전 Analysis I 노트처럼 **Definition → Theorem/Proposition → Proof → 해설** 순서로 재구성했다. 사진의 파일번호·촬영 순서는 보조 자료로 사용하고, **판서 내용의 논리적 흐름**을 우선하여 정리했다. 동일한 판서의 재촬영은 하나로 합쳤다.
>
> - **[BOARD]**: 사진에 실제 확인되는 정의, 문장, 계산, 증명 또는 예시.
> - **[SUPPLEMENT]**: 판서에 없거나 생략된 논리를 엄밀히 이해하기 위해 별도로 추가한 설명/증명. **교수님이 수업에서 실제로 증명했다고 뜻하지 않는다.**
> - **[EXERCISE]**: 판서에 명시적으로 *Exercise*라고 적힌 사항.
> - **[STATED]**: 판서에서 성질만 열거되며 해당 사진들에는 완전한 증명이 보이지 않는 사항.
>
> 영어로 된 수학 명제와 증명 문장은 **영문으로 보존·정리**하고, 정의의 동기나 생략된 연결은 한국어로 부연한다. 구두 설명은 사진만으로 검증할 수 없다. 판서의 약한 표기나 흐린 부분은 필요한 경우 *transcription note*로 표시한다.

> [!warning] Notation and conventions
> - Real absolute value: $a,b,x,h\in\mathbb R$; $\varepsilon>0$.
> - Complex numbers: $z,w,u\in\mathbb C$, usually $z=a+bi$ with $a,b\in\mathbb R$.
> - $\bar z$ is the complex conjugate; $\operatorname{Re}(z)$ and $\operatorname{Im}(z)$ are **real numbers**.
> - The complex modulus $|z|=\sqrt{a^2+b^2}$ is nonnegative and real. It extends the real absolute value, but **there is no ordered-field order on $\mathbb C$**.
> - Sequence indices in the photographed examples begin at $n=1$: $\mathbb N=\{1,2,3,\ldots\}$ for this note.
> - Upper-case $M$ denotes an **upper bound**; lower-case $m$ may denote a **lower bound**. The exact letter is not important; the order of quantifiers is.

## Lecture map — reconstructed order

1. **I-5-9 (continued): Absolute Value of Real Numbers** — definition, triangle and reverse triangle inequalities; multiplicativity; quotient and real $\varepsilon$-neighbourhood as exercises.
2. **I-6-1: Cartesian Product of Sets** — ordered pairs, equality of pairs, $A\times B$.
3. **I-6-2: Complex Numbers** — $\mathbb C=\mathbb R^2$, addition, multiplication, field properties, imaginary unit $i$, real/imaginary parts, conjugation.
4. **Geometry of $\mathbb C$** — complex plane, modulus, conjugate symmetry, rotations by $i$ and $-1$, complex $\varepsilon$-neighbourhood.
5. **Conjugation identities and Complex Triangle Inequality** — six identities and the squared-modulus proof.
6. **No ordered-field order on $\mathbb C$** — contradiction using $i^2=-1$.
7. **II-1: Sequences of Real Numbers** — functions and uniqueness, sequence as $\mathbb N\to\mathbb R$, examples, index-sensitive equality, recursive definition.
8. **Bounded Sequences** — bounded above/below, bounded, and examples via Archimedean Property.

---

# I-5-9. Absolute Value of Real Numbers (continued)

**Source photographs:** `1000075816.jpg` (13:07), `1000075817.jpg` (13:11).

## 1. Definition — Absolute Value [BOARD]

**Definition.** For $x\in\mathbb R$, the absolute value of $x$ is

$$
\boxed{|x|:=\begin{cases}
 x,&x\ge0,\\
 -x,&x<0.
\end{cases}}
$$

An equivalent expression on the board is

$$\boxed{|x|=\max\{x,-x\}.}$$

Consequently $|x|\ge0$, and the basic inequalities used on the board are

$$
\boxed{-|a|\le a\le|a|,\qquad -|b|\le b\le|b|.}
$$

> [!note] 해설 — why absolute value?
> $|x|$는 부호와 관계없이 $0$으로부터의 **distance**를 나타낸다. 따라서 $|x|$는 실수이며 음수가 아니다. 오늘 복소수의 modulus도 이 거리의 생각에서 도입된다.

## 2. Theorem (a) — Triangle Inequality [BOARD]

**Theorem.** For every $a,b\in\mathbb R$,

$$\boxed{|a+b|\le|a|+|b|.}$$

### Proof — as presented by cases

By the definition of absolute value,

$$a\le|a|\quad\text{and}\quad b\le|b|.$$

**Case 1.** If $a+b\ge0$, then

$$
|a+b|=a+b\le|a|+|b|.
$$

**Case 2.** If $a+b<0$, then

$$
\begin{aligned}
|a+b|&=-(a+b)\\
&=(-a)+(-b)\\
&\le|a|+|b|.
\end{aligned}
$$

Thus, in either case, $|a+b|\le|a|+|b|$. $\square$

**English proof sentence:** *In either case, the defining inequalities for absolute value yield $|a+b|\le|a|+|b|$.*

## 3. Theorem (b) — Reverse Triangle Inequality in the form on the board [BOARD]

The professor wrote

$$\boxed{|a+b|\ge\big||a|-|b|\big|.}$$

### Proof

Using the triangle inequality established in part (a),

$$
\begin{aligned}
|a|&=|(a+b)+(-b)|\\
&\le|a+b|+|-b|\\
&=|a+b|+|b|.
\end{aligned}
$$

Therefore,

$$|a|-|b|\le|a+b|.$$

Similarly, exchanging the roles of $a$ and $b$,

$$|b|-|a|\le|a+b|.$$

Combining these two inequalities gives

$$
\boxed{\big||a|-|b|\big|\le|a+b|.}\qquad\square
$$

> [!note] 해설 — how part (b) follows from part (a)
> 새 정리를 처음부터 따로 증명하지 않는다. 먼저 $a=(a+b)+(-b)$라는 **분해**를 선택해서 방금 얻은 Triangle Inequality를 적용한다. 이후 $a,b$를 바꾸어 얻은 양쪽 부등식으로 절댓값을 묶는다.
>
> 일반적으로 자주 쓰는 $\big||a|-|b|\big|\le|a-b|$는 위 식에서 $b$를 $-b$로 교체하면 얻을 수 있다. **이 마지막 형태는 관련된 보충 설명**이며 사진의 원래 판서 형식은 $|a+b|$이다.

## 4. Property (c) — Multiplicativity of Real Absolute Value [BOARD]

**Claim.** For $a,b\in\mathbb R$,

$$\boxed{|ab|=|a|\,|b|.}$$

The board proves the claim by **sign cases**. The photographs show cases including:

- $a\ge0$, $b\ge0$: $|ab|=ab=|a|\,|b|$.
- $a<0$, $b<0$: $|ab|=ab=(-a)(-b)=|a|\,|b|$.
- $a\ge0$, $b<0$: $|ab|=-ab=a(-b)=|a|\,|b|$.

> [!note] [SUPPLEMENT] Remaining mixed-sign case
> If $a<0$ and $b\ge0$, then $ab\le0$ and
>
> $$|ab|=-ab=(-a)b=|a|\,|b|.$$
>
> The cases involving $a=0$ or $b=0$ also satisfy the equality immediately. The sign-case structure is on the board; this presentation makes all cases explicit.

## 5. Property (d) — Absolute Value of a Quotient [EXERCISE]

The board states the following as an **exercise**, not a photographed proof:

$$
\boxed{\left|\frac ab\right|=\frac{|a|}{|b|}\qquad(b\ne0).}
$$

> [!note] [SUPPLEMENT] A short solution
> Since $\left|\frac ab\right|\,|b|=\left|\frac ab\,b\right|=|a|$ by part (c), and $|b|>0$, division by $|b|$ gives the result.

## 6. Property (e) — Real $\varepsilon$-Neighbourhood [EXERCISE]

The board leaves the equivalence

$$
\boxed{|x-h|<\varepsilon\quad\Longleftrightarrow\quad x\in(h-\varepsilon,h+\varepsilon),\qquad\varepsilon>0}
$$

as an **exercise**.

> [!note] [SUPPLEMENT] Why the equivalence holds
> By the absolute value definition,
>
> $$|x-h|<\varepsilon\iff-\varepsilon<x-h<\varepsilon\iff h-\varepsilon<x<h+\varepsilon.$$
>
> The interval is **open**, so the endpoints are not included.

---

# I-6. Complex Numbers

## I-6-1. Cartesian Product of Sets

**Source photograph:** `1000075818.jpg` (13:17).

### 1. Ordered pairs [BOARD]

**Definition.** An ordered pair $(a,b)$ consists of a first entry $a$ and a second entry $b$. Its defining equality condition is

$$
\boxed{(a,b)=(c,d)\iff a=c\text{ and }b=d.}
$$

**Important contrast shown on the board:**

$$
\boxed{(1,2)\ne(2,1),\qquad\{1,2\}=\{2,1\}.}
$$

The order of an **ordered pair** matters; the order of the elements of a **set** does not.

### 2. Cartesian product [BOARD]

**Definition.** The Cartesian product of two sets $A$ and $B$ is

$$
\boxed{A\times B:=\{(a,b):a\in A,\ b\in B\}.}
$$

**Meaning.** The first coordinate must come from $A$ and the second coordinate from $B$.

> [!note] 해설 — why introduce $A\times B$ here?
> 바로 다음에 복소수를 $\mathbb R\times\mathbb R$ 위에 정의하기 위해서다. 여기서 $(a,b)$는 **숫자 두 개의 위치가 지정된 객체**이며, $\{a,b\}$와 다르다.

## I-6-2. Construction of the Complex Numbers

**Source photographs:** `1000075819.jpg` (13:22), `1000075820.jpg` (13:27), `1000075821.jpg` (13:33). The upper board in `1000075822.jpg` also overlaps the operation definitions.

### 3. Definition — $\mathbb C=\mathbb R\times\mathbb R$ [BOARD]

The professor defines the complex numbers as the set

$$\boxed{\mathbb C:=\mathbb R^2=\mathbb R\times\mathbb R}$$

**equipped with two operations:**

**Addition:**

$$
\boxed{(a,b)+(c,d):=(a+c,b+d).}
$$

**Multiplication:**

$$
\boxed{(a,b)(c,d):=(ac-bd,ad+bc).}
$$

These are **definitions of operations on pairs**. The multiplication formula is not ordinary coordinatewise multiplication.

> [!note] [SUPPLEMENT] Motivation for the multiplication law
> Once $(a,b)$ is written as $a+bi$, asking that the usual distributive law holds and that $i^2=-1$ gives
>
> $$(a+bi)(c+di)=ac+(ad+bc)i+bd\,i^2=(ac-bd)+(ad+bc)i.$$
>
> Thus the displayed pair-multiplication formula realizes the familiar formal rule $i^2=-1$. **This derivation of the motivation is explanatory; the board introduces pair multiplication by definition.**

### 4. Algebraic properties of complex addition and multiplication [STATED]

The board lists the following **field properties** (not all accompanying proofs are visible in the photographs):

1. **Commutativity** and **associativity** of addition and multiplication.
2. **Distributivity** of multiplication over addition.
3. **Multiplicative identity:** $1$.
4. **Additive identity:** $0$.
5. **Existence of additive inverses:** the inverse of $a+bi$ is $-a-bi$.
6. **Existence of multiplicative inverses** for nonzero complex numbers.

In ordered-pair notation the identities are

$$0=(0,0),\qquad1=(1,0),\qquad-(a,b)=(-a,-b).$$

> [!note] [SUPPLEMENT] Explicit multiplicative inverse
> For $(a,b)\ne(0,0)$, one may verify directly from the definition that
>
> $$\boxed{(a,b)^{-1}=\left(\frac{a}{a^2+b^2},\frac{-b}{a^2+b^2}\right).}$$
>
> The board states the **existence** of multiplicative inverses, but this exact formula/proof is added here for study.

### 5. Why complex numbers? $x^2=-1$ [BOARD]

The professor writes that

$$x^2=-1$$

has **no solution in $\mathbb R$**, because squares of real numbers cannot be negative. In $\mathbb C$, however, solutions exist.

Define the imaginary unit

$$\boxed{i:=(0,1).}$$

Then, by the previously **defined multiplication**, 

$$
\begin{aligned}
i^2&=(0,1)(0,1)\\
&=(0\cdot0-1\cdot1,\ 0\cdot1+1\cdot0)\\
&=(-1,0)\\
&=-1.
\end{aligned}
$$

The board notes that $i$ is a solution and that $-i$ is **another solution**.

**Identification of reals.** A real number $a\in\mathbb R$ is identified with the complex pair $(a,0)$. Every pair $(a,b)$ can therefore be written

$$\boxed{(a,b)=a+bi.}$$

> [!note] 해설 — logical direction
> 오늘의 정확한 순서는 **순서쌍의 집합과 연산을 정의 → 그 정의에 따라 $i^2=-1$임을 계산 → $a+bi$라는 표기를 도입**하는 것이다. $i^2=-1$을 증명되지 않은 계산 규칙으로 몰래 사용한 것이 아니다.

### 6. Real and imaginary parts [BOARD]

For $z=a+bi\in\mathbb C$ with $a,b\in\mathbb R$, define

$$\boxed{\operatorname{Re}(z):=a,\qquad \operatorname{Im}(z):=b.}$$

Both $\operatorname{Re}(z)$ and $\operatorname{Im}(z)$ are **real-valued**.

### 7. Complex conjugation [BOARD]

**Definition.** For $z=a+bi$, the **complex conjugate** is

$$\boxed{\bar z:=a-bi.}$$

Conjugation preserves the real part and changes the sign of the imaginary part.

---

# Geometry of the Complex Plane

**Source photographs:** `1000075822.jpg` (13:43) and `1000075826.jpg` (13:51, later photograph of substantially the same board with an added neighbourhood sketch). The geometric explanation appears before and alongside the algebraic proposition.

## 8. Geometric representation of $\mathbb C$ [BOARD]

The pair $z=a+bi$ is represented by the point $(a,b)$ on a plane whose horizontal axis is the **real axis** and vertical axis is the **imaginary axis**.

The board marks points related to $z=2+i$. In the geometric representation, conjugation corresponds to reflection across the real axis:

$$
\begin{aligned}
z&=2+i,\\
\bar z&=2-i,\\
-z&=-2-i,\\
-\bar z&=-2+i.
\end{aligned}
$$

**Modulus** is defined by

$$\boxed{|z|:=\sqrt{a^2+b^2}.}$$

The board describes $|z|$ as the **distance from $z$ to $0$** in the complex plane.

### Modulus properties written on the board [BOARD / EXERCISE]

$$\boxed{|z|=|\bar z|.}$$

$$\boxed{|z|\,|w|=|zw|\qquad\text{[EXERCISE]}.}$$

$$\boxed{\operatorname{Re}(z)\le|z|,\qquad\operatorname{Im}(z)\le|z|.}$$

> [!note] [SUPPLEMENT] A stronger statement
> The board writes inequalities without absolute values on $\operatorname{Re}(z)$ and $\operatorname{Im}(z)$. A stronger fact, following from $a^2\le a^2+b^2$ and $b^2\le a^2+b^2$, is
>
> $$|\operatorname{Re}(z)|\le|z|,\qquad|\operatorname{Im}(z)|\le|z|.$$
>
> The stronger form is not substituted for the original photographed statement.

## 9. Multiplication as geometry [BOARD]

The board includes explicit computations with $z=2+i$:

$$
\begin{aligned}
(2+i)i&=2i+i^2=-1+2i,\\
(2+i)(-1)&=-2-i.
\end{aligned}
$$

Interpretations written on the board:

- **Multiplying by $i$ rotates a complex number counterclockwise by $90^\circ$.**
- **Multiplying by $-1$ gives a point symmetric about the origin** (a half-turn).

> [!note] 해설 — why the geometry matches the algebra
> Multiplication by $i$ maps $a+bi$ to $-b+ai$, i.e. $(a,b)\mapsto(-b,a)$, precisely the usual $90^\circ$ counterclockwise rotation. Multiplication by $-1$ maps $(a,b)$ to $(-a,-b)$.

## 10. $\varepsilon$-Neighbourhood of a complex point [BOARD]

For $z\in\mathbb C$ and $\varepsilon>0$, the board introduces

$$
\boxed{N_\varepsilon(z):=\{x\in\mathbb C:|z-x|<\varepsilon\}.}
$$

A later photograph shows a dashed neighbourhood drawn around the point $z=2+i$, with $\varepsilon=\frac13$ marked nearby.

> [!note] 해설 — real interval versus complex disk
> In $\mathbb R$, $|x-h|<\varepsilon$ describes the open interval $(h-\varepsilon,h+\varepsilon)$. In $\mathbb C$, $|z-x|<\varepsilon$ describes an **open disk** centered at $z$. The metric idea is unchanged, but the geometry is now two-dimensional.

---

# Proposition — Properties of Complex Conjugation

**Source photograph:** `1000075824.jpg` (13:51), with some results used again in `1000075827.jpg` (13:57).

## 11. Six identities listed on the board [STATED]

**Proposition.** For every $z,w\in\mathbb C$,

$$
\begin{aligned}
\text{(1)}\quad &\overline{\bar z}=z,\\[3pt]
\text{(2)}\quad &\overline{z+w}=\bar z+\bar w,\\[3pt]
\text{(3)}\quad &\overline{zw}=\bar z\,\bar w,\\[3pt]
\text{(4)}\quad &z+\bar z=2\operatorname{Re}(z),\\[3pt]
\text{(5)}\quad &z-\bar z=2i\operatorname{Im}(z),\\[3pt]
\text{(6)}\quad &z\bar z=|z|^2.
\end{aligned}
$$

**Board status:** The six are presented together as a proposition. The photograph shows an explicit calculation for **(6)**; complete individual proofs of **(1)–(5)** are not visible. Do not treat those proofs as photographed lecture content.

### Proof calculation for (6) [BOARD]

Write $z=a+bi$, so $\bar z=a-bi$. Then

$$
\begin{aligned}
z\bar z
&=(a+bi)(a-bi)\\
&=a^2-ab i+ab i-b^2i^2\\
&=a^2+b^2\\
&=(\sqrt{a^2+b^2})^2\\
&=|z|^2.
\end{aligned}
$$

The key point is that the mixed terms cancel and $i^2=-1$.

> [!note] [SUPPLEMENT] Very short verification of (1)–(5)
> With $z=a+bi$, $w=c+di$:
>
> - (1) $\overline{a-bi}=a+bi$.
> - (2) $\overline{(a+c)+(b+d)i}=(a+c)-(b+d)i$.
> - (3) $\overline{(ac-bd)+(ad+bc)i}=(ac-bd)-(ad+bc)i=(a-bi)(c-di)$.
> - (4) $(a+bi)+(a-bi)=2a=2\operatorname{Re}(z)$.
> - (5) $(a+bi)-(a-bi)=2bi=2i\operatorname{Im}(z)$.
>
> These are included to make the list usable for revision and are **not transcribed as board proofs**.

> [!note] [SUPPLEMENT] Solving the exercise $|zw|=|z|\,|w|$
> Using the conjugation identities and part (6),
>
> $$|zw|^2=(zw)\overline{zw}=(z\bar z)(w\bar w)=|z|^2|w|^2.$$
>
> Both moduli are nonnegative, hence $|zw|=|z|\,|w|$. This fills in the *Exercise* from the geometric board, not a photographed classroom proof.

---

# Theorem — Complex Triangle Inequality

**Source photograph:** `1000075827.jpg` (13:57).

## 12. Theorem and photographed proof [BOARD]

**Theorem.** For $z,w\in\mathbb C$,

$$\boxed{|z+w|\le|z|+|w|.}$$

**Proof.** Using conjugation and the modulus identity,

$$
\begin{aligned}
|z+w|^2
&=(z+w)\overline{(z+w)}\\
&=(z+w)(\bar z+\bar w)\\
&=z\bar z+w\bar z+z\bar w+w\bar w\\
&=|z|^2+2\operatorname{Re}(z\bar w)+|w|^2\\
&\le|z|^2+2|z\bar w|+|w|^2\\
&=|z|^2+2|z|\,|w|+|w|^2\\
&=(|z|+|w|)^2.
\end{aligned}
$$

Since both $|z+w|$ and $|z|+|w|$ are nonnegative, taking square roots yields

$$\boxed{|z+w|\le|z|+|w|.}\qquad\square$$

### Where each ingredient entered

- $\overline{z+w}=\bar z+\bar w$: conjugation proposition (2).
- $z\bar z=|z|^2$: proposition (6).
- $w\bar z=\overline{z\bar w}$: conjugation proposition (3) plus commutativity.
- $z\bar w+\overline{z\bar w}=2\operatorname{Re}(z\bar w)$: proposition (4).
- $\operatorname{Re}(v)\le|v|$: modulus property.
- $|z\bar w|=|z|\,|\bar w|=|z|\,|w|$: multiplicative property of modulus and conjugation symmetry.

> [!note] 해설 — what is the proof trying to do?
> $|z+w|$ 자체를 전개하기보다는 **제곱한 길이**를 곱셈 $v\bar v$로 바꾼다. 그러면 $|z|^2$, $|w|^2$와 혼합항이 생긴다. 혼합항을 $2\operatorname{Re}(z\bar w)$로 묶고 $\operatorname{Re}(v)\le|v|$를 적용하면 원하는 $(|z|+|w|)^2$를 얻는다.

---

# The Complex Field Cannot Be Ordered Like $\mathbb R$

**Source photograph:** `1000075828.jpg` (14:03).

## 13. Warning / Theorem [BOARD]

The board warns:

**There is no order relation on $\mathbb C$ satisfying the standard ordered-field axioms.**

It lists the relevant axioms/properties:

1. **Trichotomy** (for distinct numbers, one is smaller than the other).
2. **Transitivity**.
3. **Compatibility with addition:** if $z<w$, then $z+u<w+u$ for every $u\in\mathbb C$.
4. **Compatibility with multiplication:** if $z>0$ and $w>0$, then $zw>0$.

### Proof — contradiction using $i^2=-1$ [BOARD]

Suppose, for contradiction, that $\mathbb C$ admits such an order. Since $i\ne0$, trichotomy gives either $i>0$ or $i<0$.

**Case 1.** If $i>0$, then multiplication of positive elements implies

$$i^2>0.$$

But $i^2=-1$, so $-1>0$, contradicting the ordered-field fact $1>0$.

**Case 2.** If $i<0$, then $-i>0$. Thus

$$(-i)^2>0.$$

Yet $(-i)^2=i^2=-1$, giving the same contradiction.

Therefore such an ordered-field order on $\mathbb C$ **does not exist**. $\square$

> [!warning] Precise interpretation
> 이 정리는 **복소수 집합에 순서를 어떤 방식으로도 정할 수 없다**는 뜻이 아니다. $\mathbb R$처럼 **덧셈·곱셈과 양립하는 ordered-field order**를 줄 수 없다는 뜻이다. 실수 $\mathbb R$에 대해서도 $1>0$는 ordered-field 공리에서 따라온다.

---

# II. Sequences

## II-1. Sequences of Real Numbers

**Source photographs:** `1000075829.jpg` (14:09), `1000075830.jpg` and `1000075831.jpg` (both 14:14, overlapping sequence-definition shots), `1000075832.jpg` and `1000075833.jpg` (14:19), `1000075836.jpg` (14:25).

## 14. Definition — A function [BOARD]

Let $A$ and $B$ be sets.

**Definition.** A function $f:A\to B$ is a rule that assigns to each element $x\in A$ **exactly one** element $f(x)\in B$.

- $A$ is the **domain** of $f$.
- $B$ is the **codomain** of $f$.

### Example written on the board

Let

$$A=\{1,2,3\},\qquad B=\{4,5,6\}.$$

**Valid function:**

$$\boxed{f(1)=4,\quad f(2)=4,\quad f(3)=5.}$$

Two different domain elements are allowed to have the **same** image; injectivity is **not** required for a function.

**Not a function:** the board illustrates an assignment including

$$f(1)=4\quad\text{and}\quad f(1)=5.$$

This violates **exactly one output for each input**. Other visible entries in the invalid example include $f(2)=4$ and $f(3)=6$; the clash at input $1$ already suffices.

> [!note] 해설 — why functions before sequences?
> 교수님은 수열을 단순히 숫자가 적힌 목록으로 받아들이지 않고 **입력(위치)을 출력(실수)에 대응시키는 함수**로 정의하려고 한다. 따라서 함수의 *exactly one* 조건이 먼저 등장한다.

## 15. Definition — Real sequence [BOARD]

**Definition.** A sequence of real numbers is a function

$$\boxed{a:\mathbb N\longrightarrow\mathbb R.}$$

Instead of writing $a(n)$, we usually write

$$\boxed{a_n:=a(n).}$$

The entire sequence is denoted by

$$\boxed{(a_n),\qquad(a_n)_{n\in\mathbb N},\qquad(a_n)_{n\ge1}.}$$

The board calls $a_n$ the **$n$-th term** of the sequence.

> [!note] Quantifiers and notation
> A sequence is the **whole function** $a$, whereas $a_n$ is **one real number**, the value of that function at input $n$. The two objects must not be confused. The board also includes an index-to-value diagram $\mathbb N\to\mathbb R$.

## 16. Examples of sequences [BOARD]

The professor gives four examples and lists their initial values:

| Example | Definition | First terms ($n=1,2,3,\ldots$) |
|---|---|---|
| (1) | $a_n=n$ | $1,2,3,4,\ldots$ |
| (2) | $a_n=1/n$ | $1,\frac12,\frac13,\frac14,\ldots$ |
| (3) | $a_n=(-1)^n$ | $-1,1,-1,1,\ldots$ |
| (4) | $a_n=c$, fixed $c\in\mathbb R$ | $c,c,c,c,\ldots$ |

The fourth example is explicitly called a **constant sequence**.

## 17. The position matters [BOARD]

The board places an exclamation mark by the remark **“The position matters.”**

Consider

$$a_n=(-1)^n,\qquad b_n=(-1)^{n+1}.$$

Then

$$
\begin{aligned}
(a_n)&=(-1,1,-1,1,-1,\ldots),\\
(b_n)&=(1,-1,1,-1,1,\ldots).
\end{aligned}
$$

Although both sequences take values only in $\{-1,1\}$, they are **not the same sequence**:

$$\boxed{(a_n)\ne(b_n).}$$

> [!note] [SUPPLEMENT] Exact condition for equality of sequences
> Two sequences are equal as functions if and only if $\forall n\in\mathbb N,\ a_n=b_n$. It is not enough that their **sets of values** are equal. For the photographed example, $a_1=-1\ne1=b_1$ already proves inequality.

## 18. Recursive definition of a sequence [BOARD]

The board introduces the remark **“Sequences can be defined recursively.”**

The given example is

$$
\boxed{a_1=1,\qquad a_{n+1}=2a_n+1\quad(n\in\mathbb N).}
$$

The table on the board lists

| $n$ | 1 | 2 | 3 | 4 | 5 |
|---:|---:|---:|---:|---:|---:|
| $a_n$ | 1 | 3 | 7 | 15 | 31 |

This is a **recurrence relation** plus an initial value; it determines the terms successively.

> [!note] [SUPPLEMENT] Optional closed form
> The first terms suggest $a_n=2^n-1$. This can be verified by induction: if $a_n=2^n-1$, then $a_{n+1}=2(2^n-1)+1=2^{n+1}-1$. The **closed form was not visibly written on the board**.

---

# Bounded Sequences

**Source photographs:** `1000075837.jpg` (14:26), `1000075838.jpg` (14:30), `1000075840.jpg` (14:32). Some definitions also appear at the bottom of `1000075836.jpg` (14:25).

## 19. Definitions — Upper and lower bounds [BOARD]

Let $(a_n)_{n\in\mathbb N}$ be a real sequence.

**(1) Bounded above.** The sequence is bounded above if

$$
\boxed{\exists M\in\mathbb R\ \text{such that}\ \forall n\in\mathbb N,\quad a_n\le M.}
$$

**(2) Bounded below.** The sequence is bounded below if

$$
\boxed{\exists m\in\mathbb R\ \text{such that}\ \forall n\in\mathbb N,\quad m\le a_n.}
$$

**(3) Bounded.** The sequence is bounded if it is **both bounded above and bounded below**.

> [!important] What the quantifiers mean
> **하나의 동일한 $M$**이 모든 $n$에 대해 성립해야 한다. $\forall n\ \exists M_n:\ a_n\le M_n$는 각 항마다 다른 상계를 선택할 수 있으므로 *bounded above*의 정의가 아니다.

## 20. Example 1 — $a_n=n$ [BOARD]

The professor states that $a_n=n$ **is not bounded above**.

### Proof using Archimedean Property

Let $M\in\mathbb R$ be arbitrary. By the **Archimedean Property**, there exists $n\in\mathbb N$ such that

$$n>M.$$

Then $a_n=n>M$. Therefore $M$ is not an upper bound of the whole sequence. Since $M$ was arbitrary, no upper bound exists:

$$\boxed{(a_n)=(n)\text{ is not bounded above.}}$$

The board also observes that $(n)$ **is bounded below**, for instance by $0$ (or by $1$ when $\mathbb N=\{1,2,\ldots\}$).

**English proof sentence:** *For every $M\in\mathbb R$, the Archimedean Property gives $n\in\mathbb N$ with $a_n=n>M$. Hence the sequence is not bounded above.*

## 21. Example 2 — $a_n=1/n$ [BOARD]

For every $n\ge1$,

$$\boxed{0<\frac1n\le1.}$$

Therefore $(1/n)$ is both bounded above (e.g. by $1$) and bounded below (e.g. by $0$). Hence it is **bounded**.

## 22. Example 3 — $a_n=(-1)^n$ [BOARD]

The terms alternate between $-1$ and $1$, so

$$\boxed{-1\le(-1)^n\le1\qquad(n\in\mathbb N).}$$

Therefore the sequence is **bounded**.

## 23. Example 4 — Constant sequence [BOARD + simple consequence]

Earlier the professor defined $a_n=c$ for a fixed $c\in\mathbb R$ and named it a **constant sequence**. By the boundedness definition, it satisfies

$$\boxed{c\le a_n\le c\qquad\text{for every }n.}$$

Thus a constant sequence is bounded. The **constant-sequence definition** is directly on the board; this concluding one-line verification is included as an elementary consequence.

> [!note] [SUPPLEMENT] Equivalent absolute-value criterion
> A real sequence is bounded if and only if there exists $K\ge0$ such that $|a_n|\le K$ for all $n$. This follows by combining common upper and lower bounds. The criterion is useful for future convergence proofs, but **it was not introduced in the photographed boundedness definition**.

---

# Exercises and statements to revisit

This checklist separates photographed **exercises** from items that were only stated.

| Topic | Exact task or statement | Status in photos |
|---|---|---|
| Real absolute value | $\left|a/b\right|=|a|/|b|$ for $b\ne0$ | **[EXERCISE]** |
| Real neighbourhood | $|x-h|<\varepsilon\iff x\in(h-\varepsilon,h+\varepsilon)$ | **[EXERCISE]** |
| Complex modulus | $|zw|=|z||w|$ | **[EXERCISE]** |
| Complex field | Commutativity, associativity, distributivity, identity and inverse properties | **[STATED]**, individual proofs not fully photographed |
| Complex conjugation | Identities (1)–(6) | **[STATED]**; visible calculation for (6) |
| Complex triangle inequality | $|z+w|\le|z|+|w|$ | **[BOARD PROOF]** |
| Complex order | No compatible ordered-field order on $\mathbb C$ | **[BOARD PROOF]** |
| Sequence $a_n=n$ | Not bounded above | **[BOARD ARGUMENT]**, uses Archimedean Property |

---

# Dependencies between the ideas

The lecture develops two related chains:

$$
\begin{gathered}
\text{Real absolute value}
\longrightarrow\text{Triangle inequality}
\longrightarrow\text{Distance and real neighbourhoods},\\[6pt]
\text{Ordered pairs}
\longrightarrow\mathbb C=\mathbb R^2
\longrightarrow\text{Complex operations}
\longrightarrow\bar z,\ |z|
\longrightarrow\text{Complex triangle inequality}.
\end{gathered}
$$

It then turns to

$$
\boxed{\text{Functions }A\to B\longrightarrow\text{Sequences }\mathbb N\to\mathbb R\longrightarrow\text{Boundedness}.}
$$

**Link to earlier lectures.** The **Archimedean Property**, proved earlier using completeness, is immediately reused to show that $a_n=n$ has no upper bound. The newly introduced sequences will also provide a setting in which previous concepts such as **supremum** can be used again.

> [!note] 해설 — course-level takeaway
> - 오늘 복소수 부분은 **새로운 대상을 정의한 뒤, 연산으로부터 성질을 도출**하는 연습이다.
> - 수열 부분은 **숫자들의 집합과 인덱스가 있는 함수의 차이**를 분명히 한다.
> - boundedness에서는 $\exists M\,\forall n$이라는 **양화사 순서**가 핵심이다.
> - 따라서 오늘의 판서는 단순한 계산 공식 모음이 아니라, 다음 분석학 정리의 도구들을 조직하는 과정이다.

---

# Appendix A. Photographic source register — all 20 images

> [!info] How ordering was reconciled
> 사진의 시각을 기본 기준으로 두되, 일부 사진은 **동일 판서의 확대/반복 촬영**이다. 특히 **13:51(두 장), 14:14(두 장), 14:19(두 장), 14:25–14:26(겹치는 상·하단 판서)**은 각각 하나의 논리적 구간으로 통합했다. 여러 사진에 반복 등장하는 윗칠판 내용은 새 강의 내용으로 다시 세지 않았다.

| # | Photo filename | Visible timestamp | Distinct content / overlap |
|---:|---|---|---|
| 1 | `1000075816.jpg` | 13:07 | Absolute value, real triangle inequality (a), reverse triangle inequality (b), start of (c) |
| 2 | `1000075817.jpg` | 13:11 | Continuation of (c), quotient (d) **Exercise**, real $\varepsilon$-neighbourhood (e) **Exercise**; upper board overlaps #1 |
| 3 | `1000075818.jpg` | 13:17 | **I-6 Complex Numbers**, **I-6-1 Cartesian Product**, ordered pairs, equality, $A\times B$ |
| 4 | `1000075819.jpg` | 13:22 | **I-6-2 $\mathbb C=\mathbb R\times\mathbb R$**, addition and multiplication of pairs, $a+bi$ notation |
| 5 | `1000075820.jpg` | 13:27 | Field properties, identities/inverses, $x^2=-1$ unsolvable over $\mathbb R$ |
| 6 | `1000075821.jpg` | 13:33 | $i^2=-1$ worked calculation, $\operatorname{Re}(z)$, $\operatorname{Im}(z)$, conjugation |
| 7 | `1000075822.jpg` | 13:43 | Geometric plane, $2+i$ examples, modulus, $|z|=|\bar z|$, multiplication geometry; upper board overlaps #4 |
| 8 | `1000075824.jpg` | 13:51 | Complex $\varepsilon$-neighbourhood; six conjugation identities; proof calculation of $z\bar z=|z|^2$ |
| 9 | `1000075826.jpg` | 13:51 | **Repeat/closer retake** of complex plane and modulus from #7, with $\varepsilon=1/3$ neighbourhood marked; bottom edge overlaps #8 |
| 10 | `1000075827.jpg` | 13:57 | Complex triangle inequality and its complete displayed squared-modulus proof |
| 11 | `1000075828.jpg` | 14:03 | No ordered-field order on $\mathbb C$; four relevant axioms and contradiction via $i^2=-1$ |
| 12 | `1000075829.jpg` | 14:09 | **II Sequences**, **II-1 Sequences of Real Numbers**, function definition, valid/invalid mappings |
| 13 | `1000075830.jpg` | 14:14 | Sequence as function $\mathbb N\to\mathbb R$, notation $(a_n)$, example diagram; upper board overlaps #12 |
| 14 | `1000075831.jpg` | 14:14 | **Repeat/closer retake** of the definition and notation in #13, including “$n$-th term” |
| 15 | `1000075832.jpg` | 14:19 | Four examples $n,1/n,(-1)^n,c$ with index/value tables; upper board overlaps #13 |
| 16 | `1000075833.jpg` | 14:19 | **Repeat/extended framing** of #15; constant sequence and transition to index-sensitive equality/recursion |
| 17 | `1000075836.jpg` | 14:25 | Full examples, **“the position matters”**, comparison of alternating sequences; lower board begins recursion |
| 18 | `1000075837.jpg` | 14:26 | Recursive sequence $a_1=1$, $a_{n+1}=2a_n+1$, first five terms; boundedness definitions; overlap #17 |
| 19 | `1000075838.jpg` | 14:30 | Boundedness examples: $a_n=n$ unbounded above by Archimedean Property, $1/n$ bounded, $(-1)^n$ bounded |
| 20 | `1000075840.jpg` | 14:32 | **Closer/repeated photograph** of the recurrence and boundedness definitions, extending #18 |

## Appendix B. Limits of the photographic record

- The images are snapshots, not a continuous recording. A statement is labelled **[STATED]** when the supplied photos do not show a full proof; this does **not** prove it was never explained orally or on an unphotographed board.
- Repeated shots of the same board may display small modifications; the note merges the most complete visible versions rather than treating the timestamp order as a separate theorem sequence.
- Minor shorthand and letter forms have been typeset for legibility. In particular the complex plane's neighbourhood sketch and the function examples have been normalized without adding new lecture propositions.
- The final documented material is **boundedness of sequences**. No definition of sequence limit or convergence is visible in these 20 photographs; those subjects are **not** attributed to this lecture.

