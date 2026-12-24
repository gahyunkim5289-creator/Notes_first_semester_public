# Analysis I — Lecture Notes (23 December 2026)

**University of Primorska — FAMNIT | Fall 2026**

**Chapter IV. Continuity — Fixed Points, Continuous Inverses and the Bisection Method**

The [22 December lecture](Analysis_I_2026-12-22_Intermediate_Value_Theorem_and_Zeros_of_Polynomials_verified.md) proved that a continuous function takes every value between its endpoint values. Today the same result supplies a fixed point, describes images of intervals and rules out changes of direction for a continuous injection. In IV-9 we return to a function with opposite signs at the endpoints and approximate a zero with a guaranteed error bound.

- **[BOARD]** — statement, example or calculation visible on the board.
- **[BOARD PROOF]** — photographed proof strategy and argument in standard notation.
- **[STATED]** — a result or analogous case without a separate photographed proof.
- **[REVIEW]** — previously established material recalled in this lecture.
- **[SUPPLEMENT]** — additional justification, example or study material.
- **[EDITORIAL NOTE]** — a clarification of the notation, computation or photographic record.

## Lecture map — reconstructed board order

| Part | Material |
|---|---|
| IV-8, §§1–3 | Intermediate values, Bolzano's Theorem, fixed points and the image of a closed interval |
| IV-8, §§4–5 | Images of arbitrary intervals, an open-interval example and strict monotonicity |
| IV-8, §§6–7 | Continuity of the inverse on its image and continuity of the nonnegative $m$th root |
| IV-9, §§8–10 | Bisection, the three cases, nested intervals, convergence and error bound |
| IV-9, §§11–12 | Prescribed precision and the four-step example for $x^3-x-1$ |

The nine images have no visible clock times. The repeated panels and the steps continuing from one panel to the next determine the order used below.

---

# IV-8. Extreme and Intermediate Value Theorems (continued)

## 1. Intermediate values and zeros [BOARD / REVIEW]

Let $a<b$ and $f:[a,b]\to\mathbb R$ be continuous.

**Intermediate Value Theorem.** Every $y$ between $f(a)$ and $f(b)$ is of the form $f(x)$ for some $x\in[a,b]$. For a strict intermediate value we can take $x\in(a,b)$. This works in either order of the endpoint values.

**Bolzano's Theorem.** If $f(a)f(b)<0$, then there exists $x\in(a,b)$ with $f(x)=0$.

> [!note] How the two forms are used
> A non-strict inequality at an endpoint may already give the required value. Check equality at the endpoints first. If neither endpoint gives the value, the remaining inequalities are strict and the interior conclusion applies.

## 2. Corollary — Fixed Point Theorem [BOARD]

Let $a,b\in\mathbb R$, $a<b$. Every continuous function $f:[a,b]\to[a,b]$ has a **fixed point**,

$$\boxed{\exists x\in[a,b]\quad f(x)=x.}$$

The range condition is $f([a,b])\subseteq[a,b]$. Equivalently, $a\le f(t)\le b$ for every $t\in[a,b]$.

### Proof [BOARD PROOF]

Define $g:[a,b]\to\mathbb R$ by

$$g(x):=f(x)-x.$$

As a difference of two continuous functions, $g$ is continuous. A zero of $g$ is precisely a fixed point of $f$.

If $g(a)=0$, then $f(a)=a$ and we may choose $x=a$. Likewise $g(b)=0$ gives $x=b$.

Assume $g(a)\ne0$ and $g(b)\ne0$. Using the range condition at the two endpoints gives

$$g(a)=f(a)-a\ge a-a=0,\qquad
g(b)=f(b)-b\le b-b=0.$$

Both inequalities are now strict. Thus $g(a)g(b)<0$. By Bolzano's Theorem there is some $x\in(a,b)$ such that $g(x)=0$. Consequently $f(x)=x$. $\square$

The board sketch shows the graph of $f$ meeting the line of equation $y=x$. Subtracting $x$ turns that intersection into an intersection with the horizontal axis.

> [!important] Endpoint and uniqueness checks [SUPPLEMENT]
> The constant function $f(x)=a$ on $[a,b]$ has exactly one fixed point, the endpoint $a$. The identity fixes every point. Thus the closed interval in the conclusion matters, and the theorem asserts existence without imposing uniqueness.

## 3. Corollary — The image of a closed bounded interval [BOARD]

Let $a<b$ and let $f:[a,b]\to\mathbb R$ be continuous. Write

$$m:=\min_{x\in[a,b]}f(x),\qquad M:=\max_{x\in[a,b]}f(x).$$

Then the image is the closed interval

$$\boxed{f([a,b])=[m,M].}$$

### Proof [BOARD PROOF]

By the boundedness and Extreme Value Theorems, $m$ and $M$ are finite and attained. Hence

$$m\le f(x)\le M\qquad(x\in[a,b]),$$

which gives $f([a,b])\subseteq[m,M]$.

**Case 1.** If $m=M$, every value equals $m$, so $f([a,b])=\{m\}=[m,m]$.

**Case 2.** Suppose $m<M$. Choose $x_m,x_M\in[a,b]$ with $f(x_m)=m$ and $f(x_M)=M$. These inputs are distinct.

If $x_m<x_M$, apply the Intermediate Value Theorem to the restriction of $f$ to $[x_m,x_M]$. The values $m,M$ are already attained, and every $y\in(m,M)$ is attained at a point between $x_m$ and $x_M$. Therefore

$$[m,M]\subseteq f([x_m,x_M])\subseteq f([a,b]).$$

If $x_M<x_m$, use $[x_M,x_m]$ and the other ordering of the endpoint values. Again $[m,M]\subseteq f([a,b])$. Combining the inclusions proves equality. $\square$

> [!warning] Function values at the endpoints [SUPPLEMENT]
> For $f(x)=x^2$ on $[-1,1]$ both endpoints have image $1$, but $f(0)=0$ is the minimum and the image is $[0,1]$. To obtain the whole image one applies the Intermediate Value Theorem between **points attaining the extrema**.

## 4. Remark — The image of an arbitrary interval [BOARD / STATED]

If $I\subseteq\mathbb R$ is an interval and $f:I\to\mathbb R$ is continuous, then $f(I)$ is an interval. This includes open and half-open intervals.

### Proof [SUPPLEMENT]

Take $u,v\in f(I)$ with $u<v$. Choose $s,t\in I$ with $f(s)=u$ and $f(t)=v$. Since $I$ is an interval, it contains the whole closed segment

$$J=[\min\{s,t\},\max\{s,t\}].$$

The restriction $f|_J$ is continuous. For each $y\in(u,v)$ the Intermediate Value Theorem yields $x\in J$ with $f(x)=y$. Hence $[u,v]\subseteq f(I)$. This is the interval property. A singleton satisfies it as well. $\square$

### Example — An open interval can have a non-open image [BOARD]

Consider $f:(-1,1)\to\mathbb R$, $f(x)=x^2$. The board gives

$$\boxed{f((-1,1))=[0,1).}$$

Indeed $0\le x^2<1$ for every $-1<x<1$. Conversely, if $0\le y<1$, take $x=\sqrt y\in[0,1)$. Then $f(x)=y$. The minimum $0$ occurs at the interior input $0$. The endpoint value $1$ would require $x=1$ or $x=-1$, both excluded.

---

## 5. Proposition — A continuous injection on an interval is strictly monotone [BOARD]

Let $I\subseteq\mathbb R$ be an interval. If $f:I\to\mathbb R$ is continuous and injective, then $f$ is either strictly increasing on $I$ or strictly decreasing on $I$.

### Step 1. The middle value lies strictly between the outer values [BOARD PROOF]

Fix $x,y,z\in I$ with $x<y<z$. We claim that

$$\boxed{f(x)<f(y)<f(z)\qquad\text{or}\qquad f(x)>f(y)>f(z).}$$

Since $f$ is injective, the three values are distinct. If the claim fails, there are just two possibilities,

$$f(y)>\max\{f(x),f(z)\}\qquad\text{or}\qquad
f(y)<\min\{f(x),f(z)\}.$$

In the first case choose a real number $\alpha$ with

$$\max\{f(x),f(z)\}<\alpha<f(y).$$

The intervals $[x,y]$ and $[y,z]$ both lie in $I$. Apply the Intermediate Value Theorem to each restriction. We obtain

$$c_1\in(x,y),\qquad c_2\in(y,z),\qquad
f(c_1)=\alpha=f(c_2).$$

Since $c_1<y<c_2$, this contradicts injectivity. In the second case choose $f(y)<\alpha<\min\{f(x),f(z)\}$ and use the same two intervals. The resulting points again contradict injectivity.

> [!note] Reading the sketch
> A horizontal line through the height $\alpha$ cuts the graph on both sides of $y$. Choosing the level strictly below a peak or strictly above a trough keeps both intersection points away from $y$.

### Step 2. Fix the direction on all of $I$ [BOARD PROOF]

Choose $a,b\in I$ with $a<b$. Suppose first that $f(a)<f(b)$. Applying Step 1 to the three indicated triples gives

| Position of $t\in I$ | Ordered inputs | Result |
|---|---|---|
| $t<a$ | $t,a,b$ | $f(t)<f(a)<f(b)$ |
| $a<t<b$ | $a,t,b$ | $f(a)<f(t)<f(b)$ |
| $b<t$ | $a,b,t$ | $f(a)<f(b)<f(t)$ |

Thus $t<a$ implies $f(t)<f(a)$ and $t>a$ implies $f(t)>f(a)$.

**Completing the pairwise comparison [SUPPLEMENT].** To prove strict increase take arbitrary $u<v$ in $I$.

- For $u<v<a$, use Step 1 on $u,v,a$. Since $f(v)<f(a)$ the only possibility is $f(u)<f(v)<f(a)$.
- For $a<u<v$, use Step 1 on $a,u,v$. Since $f(a)<f(u)$ this gives $f(a)<f(u)<f(v)$.
- For $u<a<v$, the inequalities $f(u)<f(a)<f(v)$ are already known. If $u=a$ or $v=a$, the comparison with $a$ alone suffices.

This proves $f(u)<f(v)$ for all $u<v$. If $f(a)>f(b)$, the increasing case applied to $-f$ proves that $f$ is strictly decreasing. On a singleton there are no pairs $u<v$ to check. $\square$

> [!important] Where the interval is needed [SUPPLEMENT]
> The proof uses the whole segments on both sides of $y$. On $D=[0,1]\cup[2,3]$ define $f(x)=x$ on $[0,1]$ and $f(x)=x-4$ on $[2,3]$. Both pieces increase and have disjoint images, so $f$ is continuous on $D$ and injective. Yet $f(0)<f(1)$ and $f(1)>f(2)$. The missing middle of the domain prevents the two applications of the theorem.

## 6. Theorem — Continuity of the inverse function [BOARD]

Let $I\subseteq\mathbb R$ be an interval and let $f:I\to\mathbb R$ be continuous and injective. Then

$$\boxed{g:=f^{-1}:f(I)\longrightarrow I\text{ is continuous and strictly monotone.}}$$

By §5 the hypotheses give strict monotonicity of $f$. Conversely a strictly monotone function is injective. Its inverse has the same direction of monotonicity as $f$, as in the earlier result on inverses. The remaining assertion is continuity of $g$.

### Step 1. Restrict to a closed interval around the preimage [BOARD PROOF]

Assume $f$ is strictly increasing. Fix $y\in f(I)$ and set $x=g(y)$, so $f(x)=y$.

Suppose first that there are $a,b\in I$ with $a<x<b$. By monotonicity the extreme values on $[a,b]$ occur at $a,b$. Section 3 gives

$$f([a,b])=[f(a),f(b)],\qquad f(a)<y<f(b).$$

The map $f|_{[a,b]}:[a,b]\to[f(a),f(b)]$ is a bijection. Its inverse is $g$ restricted to $[f(a),f(b)]$.

Let $(y_n)$ be an arbitrary sequence in $f(I)$ converging to $y$. For

$$r=\min\{y-f(a),f(b)-y\}>0,$$

we have $|y_n-y|<r$ for all sufficiently large $n$. Thus the tail lies in $[f(a),f(b)]$. We can discard the initial terms and work with the restricted inverse.

> [!note] [EDITORIAL NOTE] The local restriction
> The board starts the sequence argument inside $[f(a),f(b)]$. The radius $r$ explains why that proves continuity relative to the full domain $f(I)$ even if $I$ is unbounded.

### Step 2. Identify every possible subsequential limit [BOARD PROOF]

Set $x_n=g(y_n)$. On the chosen tail we have

$$a\le x_n\le b,\qquad f(x_n)=f(g(y_n))=y_n,\qquad f(x)=y.$$

By Bolzano–Weierstrass the bounded sequence has a convergent subsequence. Let $x_{n_k}\to c$ be **any** convergent subsequence. Passing to the limit in $a\le x_{n_k}\le b$ gives $c\in[a,b]$.

Continuity of $f$ at $c$ implies

$$f(c)=\lim_{k\to\infty}f(x_{n_k})
=\lim_{k\to\infty}y_{n_k}=y=f(x).$$

As $f$ is injective on $[a,b]$, $c=x$. Thus the sequence is bounded and has precisely one accumulation point, $x$. By the convergence criterion for bounded sequences,

$$x_n\to x,\qquad\text{that is,}\qquad g(y_n)\to g(y).$$

The sequential characterization proves continuity at $y$.

> [!warning] Why does the whole sequence converge? [SUPPLEMENT]
> If $x_n$ failed to converge to $x$, some $\varepsilon_0>0$ would give a subsequence satisfying $|x_{n_k}-x|\ge\varepsilon_0$ for every $k$. That subsequence is bounded, so it has a convergent subsequence of its own. Its limit must equal $x$ by the calculation above, contradicting the lower bound. This is the role of boundedness in the unique-accumulation-point criterion.

### Step 3. Included endpoints and the decreasing case [BOARD / SUPPLEMENT]

If $x$ is the left endpoint of $I$ and $x<b\in I$, work on $[x,b]$. All $y_n\in f(I)$ satisfy $y_n\ge y=f(x)$, and eventually $y_n<f(b)$. Thus their preimages eventually lie in $[x,b]$.

If $x$ is the right endpoint and $a<x$ with $a\in I$, work on $[a,x]$. Now $y_n\le y=f(x)$ and eventually $y_n>f(a)$. The same subsequence proof works on this interval. If $I$ is a singleton, the inverse is continuous at its only point.

For decreasing $f$, the board indicates the analogous case. Put $h=-f$, which is continuous and strictly increasing. For $y\in f(I)$ we have $g(y)=h^{-1}(-y)$. The right side is a composition of continuous functions, so $g$ is continuous. $\square$

## 7. Application — Continuity of the $m$th root [BOARD]

Let $m\in\mathbb N$, $m\ge1$, and $0\le a<b$. Consider the polynomial

$$f:[a,b]\longrightarrow\mathbb R,\qquad f(x)=x^m.$$

It is continuous and strictly increasing on $[a,b]$. Indeed, if $0\le u<v$, then

$$v^m-u^m=(v-u)\sum_{j=0}^{m-1}v^{m-1-j}u^j>0,$$

since every term in the sum is nonnegative and its first term is positive [SUPPLEMENT].

Therefore $f([a,b])=[a^m,b^m]$ and the inverse

$$f^{-1}:[a^m,b^m]\to[a,b],\qquad y\mapsto\sqrt[m]{y}$$

is continuous by §6. Taking $a=0$ and allowing $b$ to be arbitrarily large gives

$$\boxed{y\longmapsto\sqrt[m]{y}\text{ is continuous on }[0,+\infty).}$$

**Local justification [SUPPLEMENT].** Given $y_0\ge0$, choose $b>0$ with $b^m>y_0$. Every nonnegative $y$ sufficiently close to $y_0$ lies in $[0,b^m]$. Continuity at $y_0$ follows from the finite-interval result, also for $y_0=0$.

> [!note] Choice of branch
> The domain $[0,+\infty)$ picks out the nonnegative root. For even $m$, the power function takes equal values at opposite inputs on $\mathbb R$. Its restriction to nonnegative inputs makes the inverse single-valued.

---

# IV-9. Bisection Method

## 8. From existence to approximation [BOARD / REVIEW]

Assume $a<b$, $f:[a,b]\to\mathbb R$ is continuous and $f(a)f(b)<0$. Bolzano's Theorem supplies a zero in $(a,b)$. To approximate a zero, repeatedly divide the interval into halves, keeping opposite signs at the two ends of the retained interval.

## 9. Construction and the three cases [BOARD]

Start with

$$a_1=a,\qquad b_1=b.$$

Given $a_n,b_n$ with $f(a_n)f(b_n)<0$, form the midpoint

$$\boxed{c_n=\frac{a_n+b_n}{2}.}$$

1. **Exact zero.** If $f(c_n)=0$, stop. The midpoint itself is a zero.
2. **Left half.** If $f(a_n)f(c_n)<0$, set $a_{n+1}=a_n$ and $b_{n+1}=c_n$.
3. **Right half.** If $f(a_n)f(c_n)>0$, then $f(c_n)$ has the same sign as $f(a_n)$. Since $f(a_n)f(b_n)<0$, we have $f(c_n)f(b_n)<0$. Set $a_{n+1}=c_n$ and $b_{n+1}=b_n$.

If the procedure never stops, we obtain a sequence of nested closed intervals

$$[a_1,b_1]\supseteq[a_2,b_2]\supseteq[a_3,b_3]\supseteq\cdots$$

with

$$\boxed{f(a_n)f(b_n)<0,\qquad b_n-a_n=\frac{b-a}{2^{n-1}}.}$$

**Check [SUPPLEMENT].** At $n=1$ the width is $b-a$. At every nonterminal step the sign test preserves a negative endpoint product and the width is halved. This proves both formulas by induction. The endpoint signs may start in either order.

## 10. Proposition — Convergence and the error estimate [BOARD]

If bisection does not stop at an exact zero, then the sequence of midpoints converges to a zero $c$ of $f$, and

$$\boxed{|c_n-c|\le\frac{b-a}{2^n}\qquad(n\ge1).}$$

### Proof [BOARD PROOF]

**Step 1. Find a common point.** By the Nested Intervals Lemma there exists

$$c\in\bigcap_{n=1}^{\infty}[a_n,b_n].$$

Because $c_n$ is the midpoint and $c$ lies in the same interval,

$$|c_n-c|\le\frac{b_n-a_n}{2}=\frac{b-a}{2^n}.$$

The right side tends to zero, so $c_n\to c$.

**Step 2. Show that both endpoints converge to $c$.** From $a_n\le c\le b_n$ we have

$$\begin{aligned}
0&\le c-a_n\le b_n-a_n=\frac{b-a}{2^{n-1}},\\
0&\le b_n-c\le b_n-a_n=\frac{b-a}{2^{n-1}}.
\end{aligned}$$

By the Sandwich Theorem $a_n\to c$ and $b_n\to c$.

**Step 3. Show that the common point is a zero.** Continuity at $c$ yields $f(a_n)\to f(c)$ and $f(b_n)\to f(c)$. Thus

$$\lim_{n\to\infty}f(a_n)f(b_n)=f(c)^2.$$

Every product is negative. Passing to the limit gives $f(c)^2\le0$. A real square is nonnegative, so $f(c)^2=0$ and hence $f(c)=0$. The initial endpoint values are nonzero, so $c\in(a,b)$. $\square$

> [!warning] The strict inequality becomes weak
> Strict inequalities between terms can become equalities at the limit. The conclusion $f(c)^2\le0$ is exactly what is needed.

> [!note] Which zero? [SUPPLEMENT]
> If $d$ also belongs to every retained interval, then $|c-d|\le(b-a)/2^{n-1}$ for every $n$. Therefore $d=c$. This proves uniqueness in the intersection. The original interval may contain other zeros that were discarded during bisection.

## 11. Remark — How many steps suffice? [BOARD]

For a prescribed error $\varepsilon>0$, choose $n$ in advance so that

$$\frac{b-a}{2^n}<\varepsilon.$$

If an exact zero is found earlier, the procedure can stop. Otherwise the estimate ensures that $|c_n-c|<\varepsilon$.

**Board example.** For $a=0$, $b=1$ and $\varepsilon=0.001$,

$$\frac{1}{2^{10}}=\frac1{1024}<\frac1{1000}.$$

Thus ten midpoint evaluations suffice. The ninth bound is $1/512>1/1000$.

> [!note] Counting the steps [SUPPLEMENT]
> The first interval has width $b-a$, but the first midpoint is at distance at most $(b-a)/2$ from any point in that interval. Thus the interval width has exponent $n-1$, while the error bound has exponent $n$. For a strict tolerance it is enough to take the first positive integer with $2^n>(b-a)/\varepsilon$. Equality of the bound with $\varepsilon$ certifies only a weak inequality by this estimate.

## 12. Worked example — A zero of $x^3-x-1$ [BOARD]

Approximate a zero of

$$f(x)=x^3-x-1$$

with error less than $0.1$. The polynomial is continuous, and $f(1)=-1<0<5=f(2)$. Start with $[a_1,b_1]=[1,2]$.

| $n$ | $a_n$ | $b_n$ | $c_n$ | $f(c_n)$ | Next interval | Error bound |
|---:|---:|---:|---:|---:|---|---:|
| 1 | $1$ | $2$ | $1.5$ | $0.875$ | $[1,1.5]$ | $1/2$ |
| 2 | $1$ | $1.5$ | $1.25$ | $-0.296875$ | $[1.25,1.5]$ | $1/4$ |
| 3 | $1.25$ | $1.5$ | $1.375$ | $0.224609375$ | $[1.25,1.375]$ | $1/8$ |
| 4 | $1.25$ | $1.375$ | $1.3125$ | $-0.051513671875$ | $[1.3125,1.375]$ | $1/16$ |

Since $f(1)<0<f(1.5)$, the first step keeps $[1,1.5]$. Next $f(1.25)<0$, so the second step keeps $[1.25,1.5]$. Repeating the same sign test gives the last two rows.

The fourth midpoint is

$$c_4=\frac{1.25+1.375}{2}=\frac{21}{16}=1.3125.$$

Since

$$\boxed{|c_4-c|\le\frac{2-1}{2^4}=\frac1{16}=0.0625<0.1,}$$

the requested approximation is $c\approx1.3125$.

> [!important] Function value versus distance to the root [EDITORIAL NOTE]
> The table uses recomputed values, with the final decimals written in full. Direct substitution gives $f(21/16)=-211/4096$. The sign selects the next half. The distance guarantee comes from the interval width. Multiplying $f$ by $100$ would multiply all the table's function values by $100$ while leaving the midpoints and distance estimates unchanged.

---

# Study supplement — logical structure and proof writing

## 13. Logical dependencies

| Result | Main ingredients |
|---|---|
| Fixed point | Subtract the identity, check the endpoints and apply Bolzano's Theorem |
| Image of a closed bounded interval | Attainment of both extrema, then all intermediate levels |
| Image of any interval | Restrict to the segment joining two chosen preimages |
| Strict monotonicity | Apply the Intermediate Value Theorem twice to a proposed peak or trough, then fix one direction |
| Continuity of the inverse | Restrict locally, extract convergent subsequences, identify every limit by injectivity |
| Continuity of roots | Restrict powers to nonnegative inputs and invert |
| Convergence of bisection | Nested Intervals Lemma, shrinking widths, sequential continuity and passage to a weak inequality |
| Guaranteed precision | Half the width of the current interval |

## 14. Proof-writing patterns

**Turn one equation into another.** For $f(x)=x$, define $g(x)=f(x)-x$. For $f(x)=y$, define $g(x)=f(x)-y$. Decide whether an endpoint solves the problem before applying the strict sign-change criterion.

**Use a closed interval inside a larger interval.** For an image theorem, start with two inputs and keep the segment between them. For the inverse theorem, start with one input and use nearby endpoints to bound the sequence of preimages. In each proof the interval hypothesis ensures that the whole segment belongs to the domain.

**Distinguish two uniqueness arguments.** In the inverse theorem, the equation $f(c)=f(x)$ identifies a subsequential limit by injectivity. In bisection, shrinking lengths give a unique common point even when the function fails to be injective.

**Locate the use of continuity in bisection.** Sign tests and halving can be performed even for the jump function from the preceding lecture. On $[-1,1]$ set $s(t)=-1$ for $t<0$ and $s(t)=1$ otherwise. The first midpoint is $0$ and the retained intervals shrink to $0$, yet $s(0)=1$. The endpoint images have different limits, so the step producing $s(0)^2\le0$ is unavailable.

## 15. Independent proof practice

1. Prove the Fixed Point Theorem on $[a,b]$. Give examples with only an endpoint fixed and with infinitely many fixed points.
2. Describe the image of a continuous function on $[a,b]$ and prove both inclusions. Include the constant case.
3. Prove that the continuous image of an interval is an interval. Does the property of being open always pass to the image?
4. Prove that for a continuous injection and $x<y<z$, the middle value lies strictly between the outer values.
5. Deduce strict monotonicity for all pairs of inputs in the interval.
6. State and prove continuity of the inverse. Account for an unbounded interval and for each included endpoint.
7. Prove continuity of the nonnegative $m$th root on its full domain.
8. State all three cases of bisection and derive the interval width and midpoint error at step $n$.
9. Prove that the limiting point of a nonterminating bisection is a zero. Explain why the zero selected is unique in the intersection.
10. Determine how many steps guarantee error less than $0.001$ for initial width $1$. Reproduce the four rows for $x^3-x-1$ independently.

---

# Source register — 23 December 2026 board photographs

| Photograph | Sections | Visible material and editorial decisions |
|---|---|---|
| `1798142919798.jpg` | 1–3 | Review, fixed-point statement and proof, range condition, sketches and the first part of the closed-interval image proof. |
| `1798142919788.jpg` | 3–5 | Completion of the image proof, general interval remark, square on the open interval and the two applications of the Intermediate Value Theorem. |
| `1798142919777.jpg` | 5 | Three positions relative to $a,b$ and the direction of strict monotonicity. |
| `1798142919765.jpg` | 5–6 | Repeated comparison panel, inverse theorem and the restriction to a closed interval containing $x$. |
| `1798142919755.jpg` | 6 | Inverse images of a converging sequence, subsequence limit, injectivity, the accumulation-point criterion and endpoint adaptations. |
| `1798142919745.jpg` | 7 | Positive integer power on a nonnegative interval, image, inverse and extension to the whole nonnegative half-line. |
| `1798142919733.jpg` | 8–9 | IV-9 heading, Bolzano's Theorem, initial interval, midpoint, sketch and exact-zero case. |
| `1798142919722.jpg` | 9–10 | Other two branches, nesting, error bound, convergence of both endpoints and limiting product. |
| `1798142919712.jpg` | 11–12 | Ten-step precision example and cubic table. Full decimals, next intervals and error column supplied for verification. |

All nine images are represented. The general interval proof, the comparison of arbitrary pairs, the sequence-tail justification and the detailed endpoint cases expand abbreviated board arguments. The bisection index starts at $1$ as in the photographs.
