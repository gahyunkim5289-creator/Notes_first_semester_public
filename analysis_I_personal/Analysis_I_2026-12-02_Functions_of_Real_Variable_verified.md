# Analysis I — Lecture Notes (2 December 2026)

**University of Primorska — FAMNIT | Fall 2026**  
**Chapter IV. Continuity — IV-1. Functions of Real Variable**

Reconstructed from the seven supplied blackboard photographs, in chronological order. Definitions, statements and proofs are written in English; selected conceptual explanations are in Korean. This is a mathematically checked reconstruction, not a verbatim transcript of the lecturer's speech.

- **[BOARD]** — definition, statement or example visible on the board.
- **[BOARD PROOF]** — proof reconstructed in the order of the photographed argument.
- **[STATED]** — property stated without a full proof on the board.
- **[SUPPLEMENT]** — additional mathematical material, not attributed to the board.
- **[EDITORIAL NOTE]** — clarification, correction or uncertain transcription.

## Lecture map — photographic order

| Time | Material |
|---|---|
| 17:52 | Domain, codomain, image, graph; injectivity, surjectivity, bijectivity and examples |
| 18:09 | Inverse function; boundedness; monotonicity |
| 18:26 | Strict monotonicity implies injectivity; symmetric domains; even and odd functions; restriction |
| 18:36 | Pointwise operations on functions; composition |
| 18:47 | Composition examples; noncommutativity and associativity |
| 18:58 | Even–odd decomposition and its proof; periodic functions |
| 19:01 | Periodic functions: constant and fractional-part examples; repeated decomposition board |

Although the chapter is entitled *Continuity*, the supplied photographs do not yet introduce the definition of continuity or the limit of a function.

---

# IV-1. Functions of Real Variable

## 1. Domain, codomain, image and graph [BOARD]

If $f:A\to B$ is a function, we call $A$ the **domain** of $f$ and $B$ the **codomain** of $f$.

We will mostly consider functions of the form

$$f:D\to\mathbb R,\qquad D\subseteq\mathbb R.$$

The set $D$ may be any subset of $\mathbb R$. In practice, typical choices are $\mathbb R$, $[a,b]$, $(a,b)$ and $(a,+\infty)$.

**Definition.** For $f:D\to\mathbb R$, the set $D$ is its domain and $\mathbb R$ is its codomain. Its **image** is

$$\boxed{f(D)=\{y\in\mathbb R:\exists x\in D,\ f(x)=y\}.}$$

Its **graph** is the set

$$\boxed{\operatorname{Graph}(f)=\{(x,f(x)):x\in D\}\subseteq D\times\mathbb R.}$$

The Cartesian product of two sets $A_1$ and $A_2$ is

$$A_1\times A_2=\{(a,b):a\in A_1,\ b\in A_2\}.$$

> [!note] 해설 — Image와 codomain의 차이
> Codomain은 함수가 값을 취할 수 있도록 지정된 집합이고, image는 실제로 얻어지는 값들의 집합이다. 따라서 항상 $f(D)\subseteq\mathbb R$이지만, 반드시 등호가 성립하지는 않는다. Graph는 값들의 집합이 아니라 입력과 출력의 순서쌍들의 집합이다.

## 2. Injectivity, surjectivity and bijectivity [BOARD]

Let $f:D\to\mathbb R$ be a function.

The function is said to be **injective** if, for every $x_1,x_2\in D$ such that $x_1\ne x_2$, we have $f(x_1)\ne f(x_2)$.

$$\boxed{\forall x_1,x_2\in D,\quad x_1\ne x_2\implies f(x_1)\ne f(x_2).}$$

Equivalently (by contraposition),

$$f(x_1)=f(x_2)\implies x_1=x_2.$$

The function is said to be **surjective** if

$$\boxed{\forall y\in\mathbb R,\quad\exists x\in D:\ f(x)=y.}$$

Alternatively, $f(D)=\mathbb R$.

If a function is both injective and surjective, it is called **bijective**.

> [!note] 해설 — 두 조건이 통제하는 대상
> Injectivity는 서로 다른 입력이 같은 출력으로 합쳐지는 일을 금지한다. Surjectivity는 공역에서 도달하지 못하는 원소가 존재하는 일을 금지한다. 두 조건을 결합하면 공역의 각 원소에 정확히 하나의 원상이 대응한다. 판서의 화살표 그림은 injective도 surjective도 아닌 함수의 사례를 나타낸다.

### Example 1 — The square function on a closed interval [BOARD]

Consider

$$f:[-2,2]\to\mathbb R,\qquad f(x)=x^2.$$

Its domain is $[-2,2]$, and its image is

$$f([-2,2])=[0,4].$$

Indeed, for $x\in[-2,2]$, we have $0\le x^2\le4$. Conversely, for any $y\in[0,4]$, choose $x=\sqrt y\in[0,2]\subseteq[-2,2]$. Then $f(x)=y$.

The function is not injective, since

$$f(-1)=1=f(1),\qquad -1\ne1.$$

It is not surjective, since, for example,

$$-1\notin f([-2,2]).$$

Its graph is the portion of the parabola $y=x^2$ with $-2\le x\le2$, including both endpoints.

> [!note] Editorial note
> The board identifies the image and bounds the squares of the inputs in the negative and nonnegative portions of the domain. The explicit witness $x=\sqrt y$ is supplied here to justify the reverse inclusion $[0,4]\subseteq f([-2,2])$. Both inclusions are required for equality of sets.

### Example 2 — A bijective affine function [BOARD]

Consider

$$f:\mathbb R\to\mathbb R,\qquad f(x)=x-1.$$

Its domain is $\mathbb R$ and its image is $\mathbb R$.

**Surjectivity.** Given $y\in\mathbb R$, set $x=y+1$. Then

$$f(x)=(y+1)-1=y.$$

**Injectivity.** Let $x_1,x_2\in\mathbb R$ and assume $f(x_1)=f(x_2)$. Then

$$x_1-1=x_2-1,$$

which gives $x_1=x_2$.

Hence $f$ is bijective. Its graph is the line $y=x-1$ (the board sketches this line).

## 3. Inverse functions [BOARD]

**Remark.** If $f:D\to\mathbb R$ is injective, we consider its **inverse function**

$$\boxed{f^{-1}:f(D)\to D}$$

by setting $f^{-1}(y)=x$, where $x\in D$ is the unique element such that $f(x)=y$.

Existence follows from $y\in f(D)$; uniqueness follows from injectivity. Surjectivity onto the entire original codomain is not required because the domain of the inverse is $f(D)$.

Consequently,

$$f^{-1}(f(x))=x\quad(x\in D),\qquad f(f^{-1}(y))=y\quad(y\in f(D)).$$

> [!note] Editorial note
> The two inverse identities are immediate explanatory consequences of the board's definition, not separate statements photographed on the board.

### Example [BOARD — endpoint notation normalized]

Let

$$f:[-1,0]\to\mathbb R,\qquad x\mapsto x+1.$$

Then

$$f([-1,0])=[0,1]$$

and the inverse is

$$f^{-1}:[0,1]\to[-1,0],\qquad y\mapsto y-1.$$

Indeed, $y=x+1$ if and only if $x=y-1$.

> [!note] Editorial note — 18:09
> The initial domain is visibly written $[-1,0]$, but the image line appears to use $f([-1,0))=[0,1)$, and the inverse line has mismatched endpoint notation. The closed-interval version above follows the initially declared domain. If the intended domain was $[-1,0)$, the consistent alternative is $f^{-1}:[0,1)\to[-1,0)$. The formula is the same in both cases; only the endpoints differ.

## 4. Bounded functions [BOARD]

Let $D\subseteq\mathbb R$ and let $f:D\to\mathbb R$ be a function.

We say that $f$ is **bounded above** if

$$\boxed{\exists M\in\mathbb R,\quad\forall x\in D:\ f(x)\le M.}$$

We say that $f$ is **bounded below** if

$$\boxed{\exists m\in\mathbb R,\quad\forall x\in D:\ f(x)\ge m.}$$

We say that $f$ is **bounded** if it is bounded above and bounded below simultaneously.

Alternatively, $f$ is bounded if and only if

$$\boxed{\exists C>0,\quad\forall x\in D:\ |f(x)|\le C.}$$

> [!note] 해설 — 양화사의 순서
> 하나의 상수 $C$가 모든 입력 $x\in D$를 동시에 제어해야 한다. 입력마다 서로 다른 $C$를 허용하는 조건 $\forall x\in D\ \exists C>0$은 모든 실수값 함수에 성립하므로 유계성을 표현하지 못한다. 유계성은 함수의 식뿐만 아니라 그 정의역에도 의존한다.

### Equivalence of the two definitions [SUPPLEMENT]

If $m\le f(x)\le M$ for every $x\in D$, set $C=\max\{1,|m|,|M|\}$. Then $|f(x)|\le C$ for every $x\in D$.

Conversely, if $|f(x)|\le C$ for every $x\in D$, then $-C\le f(x)\le C$. Thus $f$ is bounded above and below. $\square$

### Examples [BOARD]

1. $f:[-2,2]\to\mathbb R$, $f(x)=x^2$, is bounded: $0\le f(x)\le4$.
2. $f:\mathbb R\to\mathbb R$, $f(x)=x^2$, is not bounded. It is bounded below by $0$ but is not bounded above.
3. $f:(0,1)\to\mathbb R$, $f(x)=1/x$, is not bounded above but is bounded below (by $1$).

For the second example, given any proposed upper bound $M\in\mathbb R$, choose $x>\max\{1,|M|\}$. Then $x^2>M$. For the third, choose $0<x<\min\{1,1/(|M|+1)\}$, so $1/x>M$.

> [!note] Editorial note
> The classifications are on the board; the explicit witnesses for failure of an upper bound are additional justifications. An upper or lower bound need not itself be attained, as the third example shows.

## 5. Monotone functions [BOARD]

A function $f:D\to\mathbb R$ is said to be:

- **Increasing** if $\forall x,y\in D,\ x<y\implies f(x)\le f(y)$.
- **Strictly increasing** if $\forall x,y\in D,\ x<y\implies f(x)<f(y)$.
- **Decreasing** if $\forall x,y\in D,\ x<y\implies f(x)\ge f(y)$.
- **Strictly decreasing** if $\forall x,y\in D,\ x<y\implies f(x)>f(y)$.

The function is **monotone** if it is increasing or decreasing.

It is **strictly monotone** if it is strictly increasing or strictly decreasing.

> [!note] 해설
> 이 강의에서 increasing과 decreasing은 각각 nondecreasing과 nonincreasing을 뜻한다. 서로 다른 입력에서 같은 함수값을 가지는 것은 비엄격 단조성과 양립할 수 있지만 엄격 단조성과는 양립하지 않는다. 모든 비교는 $D$에 속하는 입력들에 대해서만 이루어진다.

## 6. Proposition — Strict monotonicity implies injectivity [BOARD]

**Every strictly monotone function is injective.**

### Proof [BOARD PROOF]

Let $f:D\to\mathbb R$ be strictly monotone. Assume first that it is strictly increasing.

Let $x,y\in D$ with $x<y$. Then

$$f(x)<f(y).$$

In particular, $f(x)\ne f(y)$. Since any two distinct real numbers can be ordered, this proves that $f$ is injective.

Similarly, if $f$ is strictly decreasing, $x<y$ implies $f(x)>f(y)$, hence $f(x)\ne f(y)$.

Therefore every strictly monotone function is injective. $\square$

> [!note] Editorial note
> The lecturer explicitly treats the strictly increasing case and says that the decreasing case is similar. The ordering of arbitrary distinct inputs and the decreasing-case inequality have been made explicit.

> [!note] 해설 — 가정의 강도
> Strict monotonicity는 injectivity를 위한 충분조건이다. 그 역은 일반적으로 성립하지 않는다. 또한 단순히 monotone이라는 조건만으로 injectivity를 얻을 수 없다. 예를 들어 상수함수는 단조이지만 두 원소 이상을 가진 정의역에서는 injective가 아니다. 이 주의사항은 보충 설명이다.

## 7. Domains symmetric about zero [BOARD]

**Definition.** A domain $D\subseteq\mathbb R$ is said to be **symmetric about $0$** if

$$\boxed{\forall x\in D:\ -x\in D.}$$

### Examples [BOARD]

- $D=\mathbb R$ is symmetric about $0$.
- $D=(-1,1)$ is symmetric about $0$.
- A half-open interval with endpoints $-1$ and $1$, for example $(-1,1]$, is not symmetric about $0$, because $1$ belongs to the interval while $-1$ does not.

> [!note] Editorial note — 18:26
> The third interval on the board is labelled “not” symmetric. Its left endpoint bracket is not sufficiently clear to transcribe confidently. A half-open interval is supplied as the mathematically consistent illustrative example; the precise bracket on the photograph is not asserted. The closed interval $[-1,1]$ would be symmetric.

## 8. Even and odd functions [BOARD]

Let $D\subseteq\mathbb R$ be symmetric about $0$. A function $f:D\to\mathbb R$ is said to be

- **Even** if $\boxed{f(x)=f(-x)\quad\forall x\in D.}$
- **Odd** if $\boxed{f(x)=-f(-x)\quad\forall x\in D.}$

### Examples [BOARD]

On the symmetric domain $[-1,1]$:

- $x\mapsto x^2$ is even, since $(-x)^2=x^2$.
- $x\mapsto |x|$ is even, since $|-x|=\max\{-x,x\}=\max\{x,-x\}=|x|$.
- $x\mapsto x$ is odd, since $-x=-(x)$.

> [!note] 해설 — 정의역 대칭성이 필요한 이유
> $f(-x)$라는 표현을 모든 $x\in D$에 대해 사용하려면 $-x$ 역시 정의역에 포함되어야 한다. Even은 그래프의 $y$축 대칭, odd는 원점 대칭을 의미한다. 보충적으로, $0\in D$인 odd function은 $f(0)=-f(0)$이므로 반드시 $f(0)=0$이다. 그러나 $f(0)=0$만으로 odd라는 결론은 나오지 않는다.

## 9. Restriction of a function [BOARD]

Let $D\subseteq\mathbb R$ and let $f:D\to\mathbb R$ be a function. Assume that $A\subseteq D$ and $A\ne\varnothing$.

The function $x\mapsto f(x)$ for $x\in A$ is called the **restriction of $f$ to $A$**, and is denoted by $f|_A$.

$$\boxed{f|_A:A\to\mathbb R,\qquad (f|_A)(x)=f(x).}$$

### Example [BOARD]

The function

$$[-1,1]\to\mathbb R,\qquad x\mapsto x^2$$

is the restriction to $[-1,1]$ of the function $f:\mathbb R\to\mathbb R$, $x\mapsto x^2$.

> [!note] 해설
> Restriction은 함수값을 바꾸지 않고 허용되는 입력만 줄인다. 따라서 image는 줄어들 수 있다. 예를 들어 제곱함수를 $[0,+\infty)$에 제한하면 injective가 된다. 이 마지막 예는 보충 설명이며, 판서의 다음 합성함수 예제에서 restriction의 필요성이 드러난다.

## 10. Operations on functions [BOARD]

Let $D\subseteq\mathbb R$ and let $f,g:D\to\mathbb R$ be functions. We define the following functions on the common domain $D$:

| Operation | Function | Definition for every $x\in D$ |
|---|---|---|
| Sum | $f+g:D\to\mathbb R$ | $(f+g)(x)=f(x)+g(x)$ |
| Product | $fg:D\to\mathbb R$ | $(fg)(x)=f(x)g(x)$ |
| Scalar multiplication, $\lambda\in\mathbb R$ | $\lambda f:D\to\mathbb R$ | $(\lambda f)(x)=\lambda f(x)$ |
| Quotient | $f/g:D\to\mathbb R$ | $(f/g)(x)=f(x)/g(x)$ |

For the quotient, we assume that

$$\boxed{g(x)\ne0\quad\text{for every }x\in D.}$$

> [!note] 해설
> 이 연산들은 두 함수의 같은 입력 $x$에서 얻은 실수들에 실수 연산을 적용하는 pointwise operations이다. 몫을 정의역 전체에서 함수로 정의하려면 분모가 모든 입력에서 0이 아니어야 한다. 그렇지 않다면 $\{x\in D:g(x)\ne0\}$에 정의역을 제한할 수 있다. 후자의 구성은 보충 설명이다.

## 11. Composition of functions [BOARD]

Let $D,E\subseteq\mathbb R$. Let $f:D\to\mathbb R$ and $g:E\to\mathbb R$ be two functions. Assume that

$$\boxed{f(D)\subseteq E.}$$

We define the **composition** $g\circ f:D\to\mathbb R$ by

$$\boxed{(g\circ f)(x)=g(f(x))\quad\forall x\in D.}$$

> [!note] 해설 — 왜 codomain이 아니라 image를 확인하는가?
> $g$의 입력으로 실제 전달되는 값은 $\mathbb R$ 전체가 아니라 $f(D)$에 속하는 값들이다. 따라서 $f(D)\subseteq E$이면 모든 $x\in D$에서 $g(f(x))$를 계산할 수 있다. 식을 형식적으로 쓸 수 있다는 것과 선언한 정의역 전체에서 합성함수가 존재한다는 것은 서로 다른 문제이다.

### Example — Restriction makes composition possible [BOARD]

Consider

$$f:\mathbb R\to\mathbb R,\qquad x\mapsto x^2,$$

and

$$g:\mathbb R\setminus\{0\}\to\mathbb R\setminus\{0\},\qquad x\mapsto\frac1x.$$

The composition $g\circ f$ is not defined on all of $\mathbb R$, because

$$f(\mathbb R)=[0,+\infty)\not\subseteq\mathbb R\setminus\{0\}.$$

Indeed, $f(0)=0$ and $0\notin\mathbb R\setminus\{0\}$.

Consider the restriction $f|_{(0,+\infty)}$. Then its image is $(0,+\infty)$, which is contained in the domain of $g$. Thus

$$g\circ\bigl(f|_{(0,+\infty)}\bigr):(0,+\infty)\to\mathbb R$$

is the function

$$x\mapsto\frac1{x^2}.$$

> [!note] Editorial note — 18:47
> The parenthetical expression on the board appears to read $0\in\mathbb R\setminus\{0\}$. The intended argument, made clear by the preceding non-inclusion, requires $0\notin\mathbb R\setminus\{0\}$. The stated codomain of $g$ is the punctured real line, whereas the board gives the resulting restricted composition the codomain $\mathbb R$; this is a valid real-valued description, with an image contained in the punctured line. The restriction $(0,+\infty)$ is the one chosen by the lecturer; the larger domain $\mathbb R\setminus\{0\}$ would also work.

## 12. Noncommutativity and associativity of composition

### Remark — Composition is not commutative [BOARD]

In general, the composition operation $\circ$ is not commutative:

$$f\circ g\ne g\circ f\quad\text{in general}.$$

Consider

$$f:\mathbb R\to\mathbb R,\quad f(x)=x^2,$$

$$g:\mathbb R\to\mathbb R,\quad g(x)=x+1.$$

Then

$$\begin{aligned}(f\circ g)(x)&=f(g(x))=f(x+1)=(x+1)^2,\\(g\circ f)(x)&=g(f(x))=g(x^2)=x^2+1.\end{aligned}$$

These are different functions (for instance, at $x=1$ the values are $4$ and $2$). Hence $f\circ g\ne g\circ f$.

### Remark — Composition is associative [STATED]

Whenever the compositions are defined on the indicated domain,

$$\boxed{(h\circ g)\circ f=h\circ(g\circ f).}$$

### Short justification [SUPPLEMENT]

Let $f:D\to\mathbb R$, $g:E\to\mathbb R$, $h:F\to\mathbb R$, with $f(D)\subseteq E$ and $g(E)\subseteq F$. For each $x\in D$,

$$\begin{aligned}((h\circ g)\circ f)(x)&=(h\circ g)(f(x))=h(g(f(x)))\\&=h((g\circ f)(x))=(h\circ(g\circ f))(x).\end{aligned}$$

The two functions therefore agree on $D$. $\square$

The board states associativity but does not display a proof; the displayed justification is editorially supplied. The chosen domain conditions are sufficient to make all intermediate compositions meaningful.

## 13. Proposition — Decomposition into even and odd functions [BOARD]

Let $D\subseteq\mathbb R$ be symmetric about $0$ and let $f:D\to\mathbb R$ be a function. We can write $f$ as a sum of an even function and an odd function.

### Proof [BOARD PROOF]

Let $f_{\mathrm{even}}:D\to\mathbb R$ be defined by

$$\boxed{f_{\mathrm{even}}(x):=\frac{f(x)+f(-x)}2.}$$

Let $f_{\mathrm{odd}}:D\to\mathbb R$ be defined by

$$\boxed{f_{\mathrm{odd}}(x):=\frac{f(x)-f(-x)}2.}$$

We have $f=f_{\mathrm{even}}+f_{\mathrm{odd}}$. Indeed, for $x\in D$,

$$\begin{aligned}f_{\mathrm{even}}(x)+f_{\mathrm{odd}}(x)&=\frac{f(x)+f(-x)}2+\frac{f(x)-f(-x)}2\\&=f(x).\end{aligned}$$

The function $f_{\mathrm{even}}$ is even. Indeed, for $x\in D$, we have

$$\begin{aligned}f_{\mathrm{even}}(x)&=\frac{f(x)+f(-x)}2\\&=\frac{f(-x)+f(x)}2\\&=f_{\mathrm{even}}(-x).\end{aligned}$$

The function $f_{\mathrm{odd}}$ is odd. Indeed, for $x\in D$,

$$\begin{aligned}f_{\mathrm{odd}}(x)&=\frac{f(x)-f(-x)}2\\&=-\frac{f(-x)-f(x)}2\\&=-f_{\mathrm{odd}}(-x).\end{aligned}$$

Hence $f$ is the sum of an even function and an odd function. $\square$

> [!note] 해설 — 분해식을 어떻게 발견할 수 있는가? [SUPPLEMENT]
> 먼저 $f=u+v$이고 $u$는 even, $v$는 odd라고 가정하여 필요한 관계를 관찰한다. 그러면 $f(x)=u(x)+v(x)$와 $f(-x)=u(x)-v(x)$를 얻는다. 두 식을 더하면 $v(x)$가 소거되고, 빼면 $u(x)$가 소거된다. 따라서 $u(x)=(f(x)+f(-x))/2$, $v(x)=(f(x)-f(-x))/2$이어야 한다. 이 과정은 분해의 후보를 찾아낸 것이며, 위 판서 증명은 실제로 그 후보들이 필요한 성질을 만족함을 검증한다.

### Example and uniqueness [SUPPLEMENT]

Let $f:\mathbb R\to\mathbb R$ be given by $f(x)=x^3+x^2+2x+1$. Then

$$f(-x)=-x^3+x^2-2x+1,$$

and consequently

$$f_{\mathrm{even}}(x)=x^2+1,\qquad f_{\mathrm{odd}}(x)=x^3+2x.$$

In fact, the decomposition is unique. If $f=u+v$ with $u$ even and $v$ odd, the two equations $f(x)=u(x)+v(x)$ and $f(-x)=u(x)-v(x)$ force the displayed formulas for $u$ and $v$ at every $x\in D$. Hence $u=f_{\mathrm{even}}$ and $v=f_{\mathrm{odd}}$. $\square$

Uniqueness and the polynomial example are not part of the photographed proposition; they are included to explain the structure of the decomposition.

## 14. Periodic functions [BOARD]

**Definition.** A function $f:\mathbb R\to\mathbb R$ is called **periodic** if there exists $T>0$ such that

$$\boxed{\forall x\in\mathbb R:\ f(x+T)=f(x).}$$

The number $T$ is called a **period** of $f$.

### Example 1 — Constant function [BOARD]

The function $f:\mathbb R\to\mathbb R$, $f(x)=1$, is periodic with period $2$ (the period shown on the board).

Indeed, $f(x+2)=1=f(x)$ for every $x\in\mathbb R$.

In fact, every $T>0$ is a period of this function. This last observation is a supplement.

### Example 2 — Fractional part function [BOARD]

The function

$$\boxed{\{x\}=x-\lfloor x\rfloor}$$

is periodic with period $1$. Here $\lfloor x\rfloor$ denotes the greatest integer less than or equal to $x$.

### Verification of periodicity [SUPPLEMENT]

For every $x\in\mathbb R$, the definition of the floor gives

$$\lfloor x\rfloor\le x<\lfloor x\rfloor+1.$$

Adding $1$ yields $\lfloor x\rfloor+1\le x+1<\lfloor x\rfloor+2$, hence $\lfloor x+1\rfloor=\lfloor x\rfloor+1$. Therefore

$$\begin{aligned}\{x+1\}&=x+1-\lfloor x+1\rfloor\\&=x+1-(\lfloor x\rfloor+1)\\&=x-\lfloor x\rfloor=\{x\}.\end{aligned}$$

Thus $1$ is a period. $\square$

> [!note] 해설 — A period vs. the least positive period [SUPPLEMENT]
> 판서의 정의는 하나의 양의 주기 $T$가 존재한다는 조건일 뿐, 그것이 가장 작은 양의 주기라는 조건은 없다. 예를 들어 상수함수는 모든 양수가 주기이므로 최소 양의 주기가 존재하지 않는다. Fractional part function에서는 $1$이 실제로 최소 양의 주기이다. 왜냐하면 양의 주기 $T$는 $\{T\}=\{0\}=0$을 만족하므로 양의 정수여야 하기 때문이다.

---

# Connections and checks

## 15. Logical dependencies and common mistakes [SUPPLEMENT]

The structure of the lecture can be summarized as follows:

- Domain and image determine the conditions for surjectivity, the inverse function and composition.
- The order on $\mathbb R$ gives rise to boundedness and monotonicity; strict monotonicity supplies a sufficient condition for injectivity.
- Symmetry of the domain makes $f(-x)$ well-defined everywhere; pointwise addition and scalar multiplication then enable the even–odd decomposition.
- Restriction allows a function to be used on a smaller domain without changing its values there.
- Periodicity concerns invariance under a fixed positive translation, rather than reflection about zero.

Common errors:

1. Confusing the image with the codomain, or proving only one inclusion when asserting an image equality.
2. Requiring a function to be surjective onto $\mathbb R$ before defining its inverse on its image; conversely, claiming an inverse on the whole codomain from injectivity alone.
3. Exchanging the quantifiers in the definition of boundedness.
4. Confusing increasing with strictly increasing, or assuming that injectivity implies strict monotonicity without further hypotheses.
5. Evaluating $f(-x)$ without checking that $-x\in D$.
6. Forming a quotient or composition without checking its domain conditions.
7. Treating composition as commutative, or confusing the order of application in $g\circ f$.
8. Treating any period as the smallest positive period.

## 16. Theorem statements for independent proof practice

The following two propositions are the main results proved on the photographed board. No hints are included here.

**(1)** Every strictly monotone function is injective.

**(2)** Let $D\subseteq\mathbb R$ be symmetric about $0$ and let $f:D\to\mathbb R$ be a function. Then $f$ can be written as the sum of an even function and an odd function.

The following are optional additional statements, distinguished from the two main board proofs:

**(3) [SUPPLEMENT]** A real-valued function is bounded if and only if there exists $C>0$ such that $|f(x)|\le C$ for every $x$ in its domain.

**(4) [STATED / SUPPLEMENT]** Composition of functions is associative whenever the indicated compositions are well-defined on their respective domains.

**(5) [SUPPLEMENT]** The decomposition of a function on a domain symmetric about $0$ into an even function and an odd function is unique.

**(6) [BOARD EXAMPLE / SUPPLEMENT]** The fractional part function $x\mapsto x-\lfloor x\rfloor$ is periodic with period $1$.

---

# Source register — 2 December 2026 blackboard photographs

| Photo | Time | Sections reconstructed | Notes |
|---|---|---|---|
| `1000076596.jpg` | 17:52 | 1–2 | Domain, image, graph, mapping sketch, two examples; image equality justified in both directions. |
| `1000076599.jpg` | 18:09 | 3–5 | Inverse example endpoint notation inconsistent; normalized to match initial declared domain. Red writing on angled board is less clear but the definitions are legible. |
| `1000076602.jpg` | 18:26 | 6–9 | Strict monotonicity proof, symmetry, even/odd, restriction. Exact bracket in nonsymmetric interval example uncertain. |
| `1000076603.jpg` | 18:36 | 10–11 | Operations and composition; domain conditions preserved. |
| `1000076605.jpg` | 18:47 | 11–12 | Restriction example, noncommutativity, associativity; apparent membership-sign error corrected explicitly. |
| `1000076607.jpg` | 18:58 | 13–14 | Full even–odd decomposition argument, definition of periodicity. |
| `1000076608.jpg` | 19:01 | 13–14 | Repeated upper board, periodic examples on lower board. Constant function and fractional-part formula are legible; faint erased marks are not reconstructed. |

No external sources were used. The notes preserve the mathematical content visible in the supplied photographs; unrecorded oral explanations cannot be recovered. The added arguments and interpretations are identified as editorial or supplementary material, rather than attributed to the lecturer.
