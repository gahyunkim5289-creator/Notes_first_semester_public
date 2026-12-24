# Analysis I — Lecture Notes (22 December 2026)

**University of Primorska — FAMNIT | Fall 2026**

**Chapter IV. Continuity — Intermediate Values and Zeros of Polynomials**

The [16 December lecture](Analysis_I_2026-12-16_Continuous_Functions_and_Extreme_Value_Theorem_verified.md) ended with the existence of a maximum and a minimum. Which values must a continuous function take *between* two known values? Today's proof locates an input by taking a supremum. The final application uses limits at infinity to find a finite interval on which a polynomial changes sign.

- **[BOARD]** — statement, example or calculation visible in the photographs.
- **[BOARD PROOF]** — photographed argument in standard notation.
- **[REVIEW]** — a result from a previous lecture recalled on the board.
- **[STATED]** — the board states the result or leaves a case to a similar argument.
- **[SUPPLEMENT]** — additional justification, example or study material.
- **[EDITORIAL NOTE]** — a reading of the photographs or a correction to a compressed step.

## Lecture map — photographic order

| Time | Material |
|---|---|
| 13:16 | Relative continuity, operations, the midpoint proof of preservation of strict inequalities, composition and examples |
| 13:28–13:30 | Boundedness and extreme values on a closed interval, both orders of the endpoint values in the Intermediate Value Theorem |
| 13:49–13:51 | The set of inputs below a level, its supremum and the two contradictions |
| 13:57 | Bolzano's Theorem |
| 14:10–14:21 | Odd-degree polynomials, leading term at both infinities, even functions and odd powers |
| 14:27 | Choice of a finite interval and the real zero |

---

# IV-8. Extreme and Intermediate Value Theorems (continued)

## 1. Continuity relative to a domain [BOARD / REVIEW]

For $D\subseteq\mathbb R$, $f:D\to\mathbb R$ and $a\in D$, continuity at $a$ means

$$\forall\varepsilon>0\;\exists\delta>0\;\forall x\in D\cap(a-\delta,a+\delta):
\quad |f(x)-f(a)|<\varepsilon.$$

If $a$ is an accumulation point of $D$, this is equivalent to $\lim_{x\to a} f(x)=f(a)$. At an isolated point we can choose $\delta$ so that the intersection consists of $a$ alone. The absolute difference then equals zero.

The sketch shows a segment from $0$ to $1$ and isolated points $2,3,4$. For example, at $2$ the radius $1/2$ works for every $\varepsilon>0$. At an included endpoint of the segment one must allow nearby inputs on the side belonging to the segment.

### Operations and examples [BOARD / REVIEW]

If $f,g:D\to\mathbb R$ are continuous at $a$, so are $f+g$ and $fg$, with $(f+g)(x)=f(x)+g(x)$ and $(fg)(x)=f(x)g(x)$. The composition of continuous functions is continuous whenever the output of the inner function belongs to the domain of the outer function.

- Polynomials are continuous on $\mathbb R$.
- A rational function is continuous on its domain. In particular $x\mapsto x/(x-1)$ is continuous on $\mathbb R\setminus\{1\}$.
- The absolute-value function $x\mapsto |x|=\max\{x,-x\}$ is continuous on $\mathbb R$.
- The square-root function $x\mapsto\sqrt{x}$ is continuous on $[0,+\infty)$.

**Board question.** If $p$ is a polynomial, is $x\mapsto |p(x)|$ continuous?

Yes. The two maps in

$$\mathbb R\xrightarrow{\ p\ }\mathbb R\xrightarrow{\ t\mapsto |t|\ }\mathbb R$$

are continuous. Their composition is the required function. This argument includes the points at which $p(x)=0$.

## 2. Preservation of strict inequalities [BOARD / REVIEW]

Let $f,g:D\to\mathbb R$ be continuous at $a\in D$. If $f(a)<g(a)$, then

$$\boxed{\exists\delta>0\;\forall x\in D\cap(a-\delta,a+\delta):\quad f(x)<g(x).}$$

### Proof by separating the values at their midpoint [BOARD PROOF]

Put

$$\varepsilon=\frac{g(a)-f(a)}2>0,\qquad h=\frac{f(a)+g(a)}2.$$

Continuity of $f$ at $a$ gives $\delta_0>0$ such that, for $x\in D$ with $|x-a|<\delta_0$,

$$|f(x)-f(a)|<\varepsilon
\quad\Longrightarrow\quad
f(x)<f(a)+\varepsilon=h.$$

Continuity of $g$ at $a$ gives $\delta_1>0$ such that, for $x\in D$ with $|x-a|<\delta_1$,

$$|g(x)-g(a)|<\varepsilon
\quad\Longrightarrow\quad
g(x)>g(a)-\varepsilon=h.$$

Take $\delta=\min\{\delta_0,\delta_1\}$. Both estimates hold for the same $x$, so $f(x)<h<g(x)$. $\square$

> [!note] How this proof will be used
> On 16 December we studied the sign of the difference $g-f$. Here the midpoint separates the two graphs locally. Taking one function to be the constant $y$ shows that either strict inequality $f(a)<y$ or $f(a)>y$ persists near $a$. The radius can be different at each point.

## 3. Boundedness and extreme values [BOARD / REVIEW]

Suppose $a<b$ and $f:[a,b]\to\mathbb R$ is continuous. Its image is bounded. Moreover there are $x_m,x_M\in[a,b]$ such that

$$f(x_m)\le f(x)\le f(x_M)\qquad(x\in[a,b]).$$

The board sketch places the maximum to the left of the minimum. The order of the subscripts records the **values**. It imposes no order on the inputs $x_m,x_M$.

If the endpoint $0$ is removed from $[0,1]$, the continuous function $x\mapsto1/x$ on $(0,1]$ is unbounded, since $f(1/n)=n$.

> [!note] Two questions about the image
> The Extreme Value Theorem supplies the highest and lowest levels attained. The Intermediate Value Theorem tells us what happens at any level strictly between two attained values. We can apply the second theorem without knowing the extrema.

---

## 4. Intermediate Value Theorem [BOARD]

Let $a,b\in\mathbb R$ with $a<b$ and let $f:[a,b]\to\mathbb R$ be continuous.

1. If $f(a)<f(b)$, then for every $y$ with $f(a)<y<f(b)$ there exists $c\in(a,b)$ such that $f(c)=y$.
2. If $f(a)>f(b)$, then for every $y$ with $f(b)<y<f(a)$ there exists $c\in(a,b)$ such that $f(c)=y$.

Equivalently,

$$\boxed{\min\{f(a),f(b)\}<y<\max\{f(a),f(b)\}
\ \Longrightarrow\ \exists c\in(a,b):\ f(c)=y.}$$

The horizontal line at height $y$ in the sketch meets the graph above an interior point $c$. The graph can rise and fall along the way.

### Proof of (1) — the supremum construction [BOARD PROOF]

Fix $y$ satisfying $f(a)<y<f(b)$. Consider

$$S:=\{x\in[a,b]:f(x)<y\}.$$

We have $a\in S$, so $S\ne\varnothing$. Every member of $S$ is at most $b$. By the Supremum Property the number

$$\boxed{c:=\sup S}$$

exists and $a\le c\le b$.

> [!important] What is being ordered?
> $S$ consists of inputs. The supremum $c$ is a point on the horizontal axis. The threshold $y$ is a value on the vertical axis. The condition $f(x)<y$ allows $S$ to consist of several separate parts.

#### Step 1. Show that $a<c<b$

The margin of the board refers to preservation of strict inequalities. Here are the two endpoint applications in full.

Since $f(a)<y$, there exists $\delta_a>0$ such that

$$x\in[a,b],\quad |x-a|<\delta_a \implies f(x)<y.$$

Put $u=a+\frac12\min\{\delta_a,b-a\}$. Then $a<u<b$ and $u\in S$. Thus $a<u\le c$.

Since $f(b)>y$, there exists $\delta_b>0$ such that

$$x\in[a,b],\quad |x-b|<\delta_b \implies f(x)>y.$$

Put $\eta=\frac12\min\{\delta_b,b-a\}$. There is no element of $S$ in $[b-\eta,b]$. Thus $b-\eta$ is an upper bound of $S$, and $c\le b-\eta<b$.

> [!warning] Why exclude a whole neighborhood of $b$?
> The fact $b\notin S$ alone would allow $\sup S=b$. For example, $\sup[a,b)=b$. Continuity gives a smaller upper bound.

#### Step 2. Rule out $f(c)<y$

Suppose $f(c)<y$. By continuity at $c$ and preservation of strict inequalities there exists $\delta>0$ such that

$$x\in[a,b]\cap(c-\delta,c+\delta)\implies f(x)<y.$$

Since $c<b$, choose

$$c<x<\min\{c+\delta,b\}.$$

Then $x\in S$ and $x>c$. This contradicts the fact that $c$ is an upper bound of $S$.

#### Step 3. Rule out $f(c)>y$

Suppose $f(c)>y$. This time there exists $\delta>0$ such that

$$x\in[a,b]\cap(c-\delta,c+\delta)\implies f(x)>y.$$

Since $c=\sup S$, the number $c-\delta$ cannot be an upper bound of $S$. Consequently there is $x\in S$ with

$$c-\delta<x\le c.$$

It follows that $|x-c|<\delta$, so $f(x)>y$. But $x\in S$ implies $f(x)<y$, a contradiction.

The two strict alternatives are impossible. Hence $f(c)=y$ with $c\in(a,b)$. $\square$

### Proof of (2) [STATED / SUPPLEMENT]

The board leaves the reverse ordering to a similar argument. Define $h=-f$. Then $h$ is continuous and

$$h(a)=-f(a)<-y<-f(b)=h(b).$$

By (1), $h(c)=-y$ for some $c\in(a,b)$. Thus $f(c)=y$. $\square$

### Consequences of the precise formulation [SUPPLEMENT]

**Endpoint levels.** If $y=f(a)$ or $y=f(b)$, the corresponding endpoint already works. Thus every value in the closed interval between the endpoint values has a preimage in $[a,b]$. When $f(a)=f(b)$ this particular interval is a singleton. The function can still take other values.

**Several preimages.** Take $f(x)=x^3-x$ on $[-2,2]$ and $y=0$. Here $f(-2)=-6$ and $f(2)=6$, while

$$f(x)=x(x-1)(x+1)=0\iff x\in\{-1,0,1\}.$$

In the proof, $S=[-2,-1)\cup(0,1)$, so $\sup S=1$. The construction chooses one of the three preimages.

**Where continuity enters.** On $[-1,1]$ define $s(x)=-1$ for $x<0$ and $s(x)=1$ for $x\ge0$. At level $0$ we obtain $S=[-1,0)$ and $c=0$. Although $s(c)>0$, every neighborhood of $c$ contains points of $S$. Step 3 fails precisely there.

## 5. Corollary — Bolzano's Theorem [BOARD]

Let $a<b$ and $f:[a,b]\to\mathbb R$ be continuous. Then

$$\boxed{f(a)f(b)<0\quad\Longrightarrow\quad\exists c\in(a,b)\text{ such that }f(c)=0.}$$

### Proof [BOARD PROOF]

The product is negative, so either $f(a)<0<f(b)$ or $f(b)<0<f(a)$. In each case $y=0$ lies strictly between the two endpoint values. Apply the corresponding part of the Intermediate Value Theorem. $\square$

> [!note] Existence of a zero
> A **zero** is an input $c$ with $f(c)=0$. In the graph it gives an intersection $(c,0)$ with the horizontal axis. A sign change is a sufficient condition. For example, $x^2$ has a zero in $(-1,1)$ although its endpoint values are both positive [SUPPLEMENT].

---

# Application to real polynomials

## 6. Theorem — Every real polynomial of odd degree has a real zero [BOARD]

Let $p:\mathbb R\to\mathbb R$ be a polynomial of odd degree. Then

$$\boxed{\exists c\in\mathbb R:\quad p(c)=0.}$$

**Even degree [BOARD].** The conclusion can fail. The polynomial $p(x)=x^2+1$ satisfies $p(x)\ge1>0$ for every real $x$.

**Cubic example [BOARD / SUPPLEMENT].** The board gives $p(x)=x^3+2x+1$. Direct substitution supplies a short interval,

$$p(-1)=-2<0<1=p(0).$$

By Bolzano's Theorem there is a zero in $(-1,0)$. For a general odd-degree polynomial we must explain how to find two suitable endpoints without guessing them.

## 7. Preparation — limits at both ends of the real line

### Leading term [BOARD PROOF]

Write

$$p(x)=a_mx^m+a_{m-1}x^{m-1}+\cdots+a_1x+a_0,\qquad a_m\ne0.$$

Here $m\ge1$ is odd. For $x\ne0$ the rational function

$$q(x):=\frac{p(x)}{x^m}=a_m+\sum_{j=0}^{m-1}\frac{a_j}{x^{m-j}}$$

is defined. Its domain $\mathbb R\setminus\{0\}$ is unbounded both above and below. For every $j<m$ the exponent $m-j$ is positive, so each fraction tends to zero as $x\to+\infty$ and as $x\to-\infty$. The limit rule for a finite sum gives

$$\boxed{\lim_{x\to+\infty}\frac{p(x)}{x^m}
=\lim_{x\to-\infty}\frac{p(x)}{x^m}=a_m.}$$

The division by $x^m$ is used only to study the two limits. The polynomial itself remains defined and continuous at $0$.

### Remark — even functions [BOARD / STATED]

Suppose $h:\mathbb R\to\mathbb R$ is even and $\lim_{x\to+\infty}h(x)=L$, where $L$ is real or $+\infty$ as in the board remark. Then

$$\lim_{x\to-\infty}h(x)=L.$$

**Justification [SUPPLEMENT].** As $x\to-\infty$, the variable $t=-x$ tends to $+\infty$ and $h(x)=h(-x)=h(t)$. Equivalently, any bound valid for $t>R$ holds for $x<-R$. This also proves the version with $L=-\infty$.

### Odd powers [BOARD PROOF]

For $x>1$ and $m\ge1$, $x^m\ge x$. Comparison with $x$ gives

$$\lim_{x\to+\infty}x^m=+\infty.$$

Write $m=2k+1$ with $k\in\mathbb N_0$. If $k\ge1$, the function $x\mapsto x^{2k}$ is even and tends to $+\infty$ at $+\infty$. It therefore tends to $+\infty$ at $-\infty$ as well. Hence

$$x^m=x\cdot x^{2k}\longrightarrow-\infty\qquad(x\to-\infty).$$

If $k=0$, then $m=1$ and $x^m=x$, so the same conclusion holds directly.

> [!warning] [EDITORIAL NOTE] The linear case
> The strict comparison $x^m>x$ for $x>1$ requires $m>1$. Also $x^{2k}=1$ for $k=0$ and $x\ne0$. Using the weak comparison and treating $m=1$ separately includes every odd degree.

## 8. Proof of the polynomial theorem [BOARD PROOF]

### Case 1. The leading coefficient is positive

Suppose $a_m>0$. We have $q(x)\to a_m>0$ at both ends. Since $p(x)=x^m q(x)$ for $x\ne0$, the preceding limits give

$$\boxed{\lim_{x\to-\infty}p(x)=-\infty,\qquad
\lim_{x\to+\infty}p(x)=+\infty.}$$

To see the sign and size explicitly, choose $R>0$ so that for $|x|>R$,

$$|q(x)-a_m|<\frac{a_m}2,\qquad\text{hence}\qquad q(x)>\frac{a_m}2>0.$$

For $x>R$ we have $p(x)>\frac{a_m}2 x^m$. For $x<-R$ the odd power $x^m$ is negative, so $p(x)<\frac{a_m}2 x^m$. These comparisons justify the two infinite limits [SUPPLEMENT].

Choose $b$ with $p(b)>0$. The limit at $-\infty$ allows us to choose $a<b$ with $p(a)<0$.

The restriction

$$p|_{[a,b]}:[a,b]\longrightarrow\mathbb R$$

is continuous, since every polynomial is continuous on $\mathbb R$. Its endpoint values satisfy

$$p|_{[a,b]}(a)\,p|_{[a,b]}(b)=p(a)p(b)<0.$$

By Bolzano's Theorem there exists $c\in(a,b)$ with $p|_{[a,b]}(c)=0$. At this input $p|_{[a,b]}(c)=p(c)$, so $c$ is a real zero of $p$. $\square$

### Case 2. The leading coefficient is negative [STATED / SUPPLEMENT]

Apply Case 1 to $-p$. Its degree is still $m$ and its leading coefficient is $-a_m>0$. The resulting $c$ satisfies $-p(c)=0$, hence $p(c)=0$. $\square$

> [!important] The role of each hypothesis
> The leading term determines the end behavior. Odd degree gives opposite signs at the two ends. The limits supply finite $a,b$ with opposite signs, and continuity on the entire interval between them gives an actual zero. Neither infinity is an input of the polynomial.

---

# Study supplement — logical structure and proof writing

## 9. Logical dependencies

| Goal | Concrete step |
|---|---|
| Keep two continuous functions ordered near a point | Separate their values by their common midpoint and take the smaller radius |
| Construct a candidate input at level $y$ | Use $f(a)<y$ for nonemptiness and $b$ as an upper bound |
| Keep the supremum away from the endpoints | Preserve strict inequalities at $a$ and $b$ |
| Exclude $f(c)<y$ | Produce a member of $S$ larger than its upper bound |
| Exclude $f(c)>y$ | Find a member of $S$ above $c-\delta$ using leastness |
| Find a zero on a finite interval | Apply the Intermediate Value Theorem at level zero |
| Obtain a suitable finite interval for $p$ | Compute the two limits of $p(x)/x^m$ and use the parity of $m$ |

## 10. Comparison with the extreme-value proof

On 16 December, for a maximum, we set $M=\sup f([a,b])$ and approximated $M$ by **outputs**. A convergent subsequence of their preimages then supplied an input $x_M$ with $f(x_M)=M$.

Today $y$ is already specified. We take $c=\sup\{x\in[a,b]:f(x)<y\}$, a supremum of **inputs**. The crucial task is to evaluate $f(c)$. Once we know $f(c)=y$, we also know $c\notin S$ because the defining inequality is strict.

A useful check when writing either proof is to ask which axis contains the set whose supremum is taken.

## 11. Independent proof practice

1. State continuity relative to a domain and explain the isolated-point case.
2. Prove preservation of a strict inequality using the midpoint of the two function values.
3. Prove continuity of $x\mapsto |p(x)|$ for a polynomial $p$.
4. State the two forms of the Intermediate Value Theorem. Prove each one.
5. In the supremum proof, explain separately why $a<c$, why $c<b$, and why $c\notin S$.
6. Give a continuous example in which the horizontal line at the specified intermediate level meets the graph more than once.
7. State and prove Bolzano's Theorem. Give an example showing that a zero need not force opposite endpoint signs.
8. Prove the relation between the two limits at infinity of an even function.
9. Prove that a real polynomial of odd degree has a real zero, including degree one and both signs of the leading coefficient.
10. Give two quadratic polynomials, one with a real zero and one without a real zero.

---

# Source register — 22 December 2026 blackboard photographs

| Photograph | Time | Sections | Visible material and editorial decisions |
|---|---|---|---|
| `1798142821918.jpg` | 13:16 | 1–2 | Continuity, domain sketch, operations, examples and the two radii in the midpoint argument. |
| `1798142821908.jpg` | 13:28 | 3–4 | Boundedness, reciprocal example, extrema, two endpoint orders and horizontal level sketch. |
| `1798142821893.jpg` | 13:30 | 3–4 | Second view of the same two panels. The two preimage variables are written uniformly as $c$. |
| `1798142821878.jpg` | 13:49 | 4 | Definition of $S$, the strict interior claim and two contradictions. |
| `1798142821862.jpg` | 13:51 | 4 | Second view of the proof. The two assumptions concern $f(c)$. The endpoint argument expands the margin reference to strict inequalities. |
| `1798142821844.jpg` | 13:57 | 5 | Bolzano's Theorem, the two sign orders and the graph crossing the axis. |
| `1798142821833.jpg` | 14:10 | 6–7 | Odd-degree theorem, positive quadratic, cubic and leading-term calculation at $+\infty$. |
| `1798142821821.jpg` | 14:21 | 7–8 | Close view of both quotient limits, power comparison, parity and even-function remark. |
| `1798142821809.jpg` | 14:21 | 6–8 | Wider view including the statement and positive leading coefficient case. |
| `1798142821793.jpg` | 14:27 | 8 | Choice of endpoints, restriction, Bolzano's Theorem and analogous negative leading coefficient case. |

All ten photographs are accounted for in camera-time order. Repeated panels are combined. The reverse-order reduction, additional examples and explicit bounds in the polynomial proof are study additions. The numerical method for locating a zero is treated in the [23 December lecture](Analysis_I_2026-12-23_Continuous_Inverses_and_Bisection_Method_verified.md).
