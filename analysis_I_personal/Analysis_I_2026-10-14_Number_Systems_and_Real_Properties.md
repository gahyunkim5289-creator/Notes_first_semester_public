---
title: "Analysis I — Real Numbers: Operations, Archimedean Property, Density, Roots"
date: 2026-10-14
course: Analysis I
lecture: "I-5-3 to I-5-6"
tags:
  - mathematics/analysis
  - analysis-I
  - real-numbers
  - dedekind-cuts
  - lecture-notes
status: "Reconstructed from board photographs and in-class notes; final theorem unfinished"
---

# Analysis I — Lecture Notes (14 October 2026)

> [!abstract] Scope and source convention
> 이 노트는 **10월 14일 교수님 판서 사진과 수업 중 필기한 8쪽(첫 장 재촬영 포함)**을 바탕으로 정리했다. 강의의 순서를 유지한다. **Definition / Theorem / Proof**는 판서에서 확인된 내용을 중심으로 기록했으며, 판서에서 성질만 열거한 것은 *stated, proof not shown*으로 구분했다. 명료한 이해를 위해 추가한 해설은 **해설**로 표시한다. *Existence of roots* 증명은 사진에서 **$E$의 nonemptiness와 boundedness까지** 확인되며, 전체 증명을 임의로 완성하지 않는다.
>
> [!warning] Notation
> 각각의 $\alpha,\beta,\gamma\in\mathbb R$은 **하나의 Dedekind cut**, 곧 $\mathbb Q$의 부분집합이다. 반면 $a\in\alpha$, $b\in\beta$인 $a,b$는 **rational numbers**이다. $0,1$ 등 유리수를 실수로 쓸 때는 임베딩 $\widehat q=\{r\in\mathbb Q:r<q\}$을 통해 동일시한 것이다.
>
> $$\alpha\in\mathbb R\implies\alpha\subseteq\mathbb Q,\qquad a\in\alpha\implies a\in\mathbb Q.$$

## Lecture map

1. **I-5-3: Basic operations** — Addition of Dedekind cuts; additive properties and inverse; multiplication and properties; multiplicative inverse and division.
2. **I-5-4: Archimedean Property** — proof using the Supremum Property.
3. **I-5-5: Density of $\mathbb Q$ in $\mathbb R$** — proof using the Archimedean Property and well-ordering.
4. **I-5-6: Existence of Roots of Positive Numbers** — statement and first part of proof; **not yet completed in the photographed lecture**.

---

# I-5-3. Basic Operations on Real Numbers

## 1. Addition of Dedekind cuts

**Definition (Addition).** Let $\alpha,\beta\in\mathbb R$. Define

$$
\boxed{\alpha+\beta:=\{a+b\mid a\in\alpha,\ b\in\beta\}.}
$$

The right-hand-side addition $a+b$ is the **already defined addition in $\mathbb Q$**. The left-hand side introduces a new operation on $\mathbb R$.

**Claim.** The set $\alpha+\beta$ is a Dedekind cut, hence $\alpha+\beta\in\mathbb R$.

### (1) Nonemptiness

Since $\alpha$ and $\beta$ are nonempty Dedekind cuts, choose $a\in\alpha$ and $b\in\beta$. Then $a+b\in\alpha+\beta$. Therefore

$$\boxed{\alpha+\beta\neq\varnothing.}$$

### (2) Proper subset of $\mathbb Q$

Choose $M_\alpha\in\mathbb Q\setminus\alpha$ and $M_\beta\in\mathbb Q\setminus\beta$, possible because the two cuts are proper subsets of $\mathbb Q$.

Downward closure implies

$$
\forall a\in\alpha,\ a<M_\alpha,\qquad
\forall b\in\beta,\ b<M_\beta.
$$

Consequently,

$$
a+b<M_\alpha+M_\beta
\quad\text{for every }a\in\alpha,\ b\in\beta.
$$

Hence $M_\alpha+M_\beta\in\mathbb Q$ but $M_\alpha+M_\beta\notin\alpha+\beta$, so

$$\boxed{\alpha+\beta\subsetneq\mathbb Q.}$$

> [!note] Why can we say $a<M_\alpha$?
> If $a\in\alpha$ and $a\ge M_\alpha$, then either $a=M_\alpha\in\alpha$, or $M_\alpha<a$ and downward closure gives $M_\alpha\in\alpha$. Both contradict $M_\alpha\notin\alpha$.

### (3) Downward closure

Suppose $x\in\alpha+\beta$ and $y\in\mathbb Q$ with $y<x$. We must show $y\in\alpha+\beta$.

By definition, there exist $a\in\alpha$ and $b\in\beta$ such that

$$x=a+b.$$

Then $y<a+b$ gives $y-b<a$. Define

$$a':=y-b\in\mathbb Q.$$

Because $a'<a$ and $a\in\alpha$, downward closure of $\alpha$ yields $a'\in\alpha$. Since $b\in\beta$,

$$y=a'+b\in\alpha+\beta.$$

Thus $\alpha+\beta$ is downward closed.

### (4) No greatest element

Let $x\in\alpha+\beta$, so $x=a+b$ for some $a\in\alpha$ and $b\in\beta$.

As $\alpha$ has no greatest element, there exists $a'\in\alpha$ with $a'>a$. Set

$$y:=a'+b.$$

Then $y\in\alpha+\beta$ and

$$y=a'+b>a+b=x.$$

Thus $\alpha+\beta$ has no greatest element.

**Conclusion.** All four conditions hold:

$$\boxed{\alpha,\beta\in\mathbb R\implies\alpha+\beta\in\mathbb R.}$$

## 2. Properties of addition

The following were **listed on the board**; the photographs do not show full individual proofs of each property.

1. **Commutativity:** $\alpha+\beta=\beta+\alpha$.
2. **Associativity:** $(\alpha+\beta)+\gamma=\alpha+(\beta+\gamma)$.
3. **Additive identity:** $\alpha+0=0+\alpha=\alpha$, where $0$ represents the zero cut $\widehat0=\{q\in\mathbb Q:q<0\}$.

## 3. Additive inverse

**Definition (Additive inverse).** For $\alpha\in\mathbb R$, define

$$
\boxed{-\alpha:=\{q\in\mathbb Q\mid \exists r\in\mathbb Q\setminus\alpha\text{ with }q<-r\}.}
$$

The board stated the intended property

$$\boxed{(-\alpha)+\alpha=\alpha+(-\alpha)=0.}$$

> [!note] 해설 — Why this definition?
> 단순히 $\{-a:a\in\alpha\}$로 만들면 일반적으로 **upward** 방향의 집합이 되어 Dedekind cut이 아니다. 정의에서는 $r\notin\alpha$인 rational $r$의 음수보다 **작은** 유리수들을 모은다. 예를 들어 $\alpha=\widehat2$라면 $-\alpha=\widehat{-2}$. 이 예시는 정의의 의미를 설명하기 위한 것이며, 역원의 모든 성질에 대한 판서상 별도 증명은 확인되지 않는다.

## 4. Multiplication of Dedekind cuts

**Definition (Positive case).** First suppose $\alpha>0$ and $\beta>0$ as real numbers. The board defines

$$
\boxed{
\alpha\cdot\beta
:=\{q\in\mathbb Q:q\le0\}
\;\cup\;
\{ab:a\in\alpha,\ b\in\beta,\ a>0,\ b>0\}.
}
$$

Here $ab$ on the right is multiplication in $\mathbb Q$.

> [!note] Why include all $q\le0$?
> A positive real cut contains all nonpositive rational numbers. Merely taking products of positive elements would omit negative rational numbers and $0$, so it would not have the required lower-set shape. The first set repairs this.

**Extension to other signs** (as written in the board/notes):

- If $\alpha=0$ or $\beta=0$, define $\alpha\beta=0$.
- If $\alpha<0$ and $\beta<0$, define $\alpha\beta:=(-\alpha)(-\beta)$.
- If $\alpha>0$ and $\beta<0$, define $\alpha\beta:=-\bigl(\alpha(-\beta)\bigr)$.
- The $\alpha<0$, $\beta>0$ case follows by the corresponding sign rule / commutativity.

These are **definitions or displayed sign conventions**; a complete construction proof for multiplication was not displayed in the available photographs.

### Powers

For a real number $x$ and $n\in\mathbb N$,

$$x^2=x\cdot x,\qquad x^3=x\cdot x\cdot x,\qquad
x^n=\underbrace{x\cdot\ldots\cdot x}_{n\text{ factors}}.$$

### Properties of multiplication (board list)

1. **Commutativity:** $\alpha\beta=\beta\alpha$.
2. **Associativity:** $(\alpha\beta)\gamma=\alpha(\beta\gamma)$.
3. **Distributivity:** $\alpha(\beta+\gamma)=\alpha\beta+\alpha\gamma$.
4. **Compatibility of addition with order:** If $\alpha<\beta$ and $\gamma\in\mathbb R$, then $\alpha+\gamma<\beta+\gamma$.
5. **Compatibility of multiplication with order:** If $\alpha<\beta$ and $\gamma>0$, then $\alpha\gamma<\beta\gamma$; if $\gamma<0$, the inequality reverses.

> [!note] Board status
> These properties were **stated** in a list; full proofs are not visible in the supplied board photographs. The first three are algebraic field laws, while the last two concern the interaction with order.

## 5. Multiplicative inverse and division

The board states the **existence of a multiplicative inverse** for $\alpha\neq0$:

$$\boxed{\alpha\cdot\alpha^{-1}=\alpha^{-1}\cdot\alpha=1.}$$

It also states that $1$ is the **multiplicative identity**:

$$\boxed{\alpha\cdot1=1\cdot\alpha=\alpha.}$$

**Definition (Division).** For $\alpha,\beta\in\mathbb R$ with $\beta\neq0$,

$$\boxed{\frac{\alpha}{\beta}:=\alpha\cdot\beta^{-1}.}$$

> [!warning] Proof status
> The photographs show these inverse/identity statements and the definition of division, **not a complete set-theoretic construction or proof of multiplicative inverses**. Do not treat the missing proof as having been carried out in this lecture.

---

# I-5-4. Archimedean Property

## Theorem

**Theorem (Archimedean Property).** If $x,y\in\mathbb R$ and $x>0$, then there exists $n\in\mathbb N$ such that

$$\boxed{nx>y.}$$

**Meaning.** However large $y$ is, repeated addition of a fixed positive real number $x$ eventually exceeds $y$.

## Proof (using the Supremum Property)

**Suppose, for contradiction**, that no $n\in\mathbb N$ satisfies $nx>y$.

Define

$$A:=\{nx:n\in\mathbb N\}\subseteq\mathbb R.$$

The set $A$ is nonempty. Under our assumption, $y$ is an upper bound of $A$. By the **Supremum Property**, there exists

$$\lambda:=\sup A.$$

Since $x>0$,

$$\lambda-x<\lambda.$$

Because $\lambda$ is the **least** upper bound, $\lambda-x$ cannot also be an upper bound of $A$. Hence some $m\in\mathbb N$ satisfies

$$mx>\lambda-x.$$

Adding $x$ gives

$$\boxed{(m+1)x>\lambda.}$$

But $(m+1)x\in A$, contradicting the fact that $\lambda$ is an upper bound of $A$.

Therefore the assumption is false, so there exists $n\in\mathbb N$ with $nx>y$. $\square$

> [!note] 핵심 전략
> $A=\{nx\}$이 bounded above라고 **가정**한 뒤 supremum $\lambda$를 잡는다. $x>0$만큼 감소시킨 $\lambda-x$는 더 이상 upper bound가 아니므로 $A$의 원소가 이를 넘어선다. 거기에 다시 $x$를 더하면 $\lambda$ 자체를 넘는다: **supremum과 모순**.

---

# I-5-5. Density of $\mathbb Q$ in $\mathbb R$

## Theorem

**Theorem (Density of Rational Numbers).** Let $x,y\in\mathbb R$ with $x<y$. Then there exists $q\in\mathbb Q$ such that

$$\boxed{x<q<y.}$$

> [!note] Identification
> 여기서 $q\in\mathbb Q$와 실수 $x,y$를 비교하는 것은 정확히는 $x<\widehat q<y$의 약식 표현이다. $\widehat q=\{r\in\mathbb Q:r<q\}\in\mathbb R$.

## Board proof — main construction

Because $y-x>0$, the Archimedean Property supplies $n\in\mathbb N$ such that

$$n(y-x)>1,$$

or equivalently,

$$\boxed{ny>nx+1.}\tag{1}$$

The board next chooses a natural number $m$ with $m>nx$ and introduces

$$S:=\{\ell\in\mathbb N:\ell>nx\}.$$

By well-ordering, the nonempty set $S$ has a least element $k$. The intended conclusion is

$$\boxed{k-1\le nx<k.}\tag{2}$$

Combining (1) and (2) gives

$$nx<k\le nx+1<ny.$$

Since $n>0$, divide by $n$:

$$\boxed{x<\frac{k}{n}<y.}$$

The number $q=k/n$ is rational. This is the central idea of the displayed proof.

> [!warning] Precision note — negative $x$
> **As written with $S\subseteq\mathbb N$, the deduction $k-1\le nx$ is not justified when $nx<0$.** For example, if $nx=-3$, the least *positive* integer $k>nx$ is $1$, but $k-1=0\nleq-3$. Thus the unqualified board argument needs a slight modification for arbitrary real $x$. This does **not** make the theorem false; the precise repair below is supplied as clarification, not claimed to have been written by the professor.

### Clarification (not on the board): using an integer $k$

Use the Archimedean Property to find an integer $M> -nx$, so $nx+M>0$. The set

$$T:=\{k\in\mathbb Z:k>nx\}$$

is nonempty and bounded below in $\mathbb Z$. To justify its least element via the well-ordering of $\mathbb N$, shift to

$$T+M=\{k+M:k\in T\}\subseteq\mathbb N,$$

where positivity follows from $k>nx$ and $nx+M>0$. Thus $T$ has a least element $k$, necessarily satisfying $k-1\le nx<k$. The rest of the argument is identical:

$$nx<k\le nx+1<ny\quad\Longrightarrow\quad x<\frac{k}{n}<y.$$

This avoids the sign restriction and proves density for **all** $x<y$.

> [!note] What the proof teaches
> The Archimedean Property provides a **large denominator $n$**, making the interval $(nx,ny)$ longer than $1$. The integer-ordering argument then places an integer $k$ between $nx$ and $ny$. Finally, $k/n$ lies between $x$ and $y$.

---

# I-5-6. Existence of Roots of Positive Numbers

## Theorem

**Theorem (Existence of positive $n$-th roots).** Let $x\in\mathbb R$ satisfy $x>0$, and let $n\in\mathbb N$. Then there exists $y\in\mathbb R$ such that

$$\boxed{y>0\quad\text{and}\quad y^n=x.}$$

**Example on the board.** If $x=2$ and $n=2$, the theorem gives $y>0$ with $y^2=2$. There is no solution to $y^2=2$ in $\mathbb Q$, illustrating why the completeness of $\mathbb R$ matters.

## Proof — portion visible in this lecture

Define

$$\boxed{E:=\{t\in\mathbb R:t>0\text{ and }t^n<x\}.}$$

The strategy is to establish that $E$ is nonempty and bounded above, then invoke the Supremum Property.

### (1) $E$ is nonempty

Set

$$a:=\frac{x}{1+x}.$$

Because $x>0$, we have

$$0<a<1\qquad\text{and}\qquad a<x.$$

Since $n\in\mathbb N$ and $0<a<1$,

$$a^n\le a<x.$$

Therefore $a\in E$, and hence

$$\boxed{E\neq\varnothing.}$$

### (2) $E$ is bounded above

Take

$$M:=1+x.$$

If $t>M$, then $t>1$ and

$$t^n\ge t>1+x>x.$$

Such a $t$ cannot belong to $E$. Therefore every $t\in E$ satisfies $t\le M$. Thus

$$\boxed{E\text{ is bounded above by }1+x.}$$

### (3) Apply the Supremum Property

Since $E\neq\varnothing$ and $E$ is bounded above,

$$\boxed{y:=\sup E\in\mathbb R}$$

exists, with $y>0$.

> [!danger] Lecture stops here (in the supplied images)
> The photographed board and the student's notes establish **nonemptiness**, **boundedness**, and the existence of a **supremum** for $E$. They **do not finish the proof that $y^n=x$**. The missing step requires ruling out both $y^n<x$ and $y^n>x$. Do not label this theorem's proof as completed from the available material.

---

# Summary: conceptual dependency

$$
\text{Dedekind cuts}
\longrightarrow
\text{operations on }\mathbb R
\longrightarrow
\text{ordered field properties}
\longrightarrow
\text{Supremum Property}
\longrightarrow
\text{Archimedean Property}
\longrightarrow
\text{Density of }\mathbb Q\text{ in }\mathbb R.
$$

The Supremum Property is also the main tool behind the construction of $n$-th roots, whose proof began at the end of the class.

## Lecture completion checklist

- [x] Addition of Dedekind cuts: definition and four cut conditions
- [x] Addition: commutativity, associativity, identity — stated
- [x] Additive inverse: definition and property — stated
- [x] Multiplication: positive case and sign conventions — defined
- [x] Multiplicative properties, inverses, division — stated/defined
- [x] Archimedean Property — proof reconstructed
- [x] Density of $\mathbb Q$ in $\mathbb R$ — proof reconstructed, with an explicit note about a sign-related gap in the photographed version
- [x] Roots: existence theorem, $E\ne\varnothing$, $E$ bounded above, $\sup E$ exists
- [ ] Roots: show $(\sup E)^n=x$ — **not visible / pending next lecture**

## Review questions (optional; not lecture content)

1. Why does $a\in\alpha$ imply $a\in\mathbb Q$, although $\alpha$ itself is a real number?
2. In the sum of cuts, why does $y<a+b$ imply $y\in\alpha+\beta$?
3. In the Archimedean proof, where exactly is the Supremum Property used?
4. In the density proof, why is the condition $n(y-x)>1$ useful?
5. Why is $a=x/(1+x)$ guaranteed to belong to $E$ for every $x>0$ and $n\in\mathbb N$?

---

*Source: photographs of the 14 October 2026 Analysis I board and the student's in-class notes (including clearer rephotographs of pages 1 and 7). Cross-product and vector-projection board photographs are from Algebra and intentionally excluded.*
