# Analysis I — Lecture Notes (8 December 2026)

**University of Primorska — FAMNIT | Fall 2026**  
**Chapter IV. Continuity — Standard Functions and Limits of Functions**

Reconstructed from the seven supplied blackboard photographs, taken between 13:20 and 14:31. The mathematical statements, proofs, observations and editorial comments are all in English. This is a mathematically checked reconstruction of the visible material, not a verbatim transcript of the lecture.

- **[BOARD]** — a definition, statement, example or identity visible on the board.
- **[BOARD PROOF]** — a proof reconstructed from the photographed argument, with notation and English prose standardized.
- **[STATED]** — a result stated on the board without a complete photographed proof.
- **[SUPPLEMENT]** — an additional proof or explanation supplied for study, not attributed to the lecturer.
- **[EDITORIAL NOTE]** — a clarification, correction or transcription limitation.

## Lecture map — photographic order

| Time | Material |
|---|---|
| 13:20 | Reciprocal function; square function; restrictions and inverse functions; graphs |
| 13:27 | Monotonicity of the square and square-root functions; monotonicity of inverse functions and its proof |
| 13:27 | Definition of accumulation point of a set; open interval example |
| 13:52 | Further accumulation-point examples; sequential characterization of accumulation points and its proof |
| 13:52 | Definition of a function limit; identity-function example |
| 14:07 | Rational-function example; sequential characterization of function limits (statement and first direction) |
| 14:28 | Completion of the sequential characterization; uniqueness of limits; introduction to operations on limits |
| 14:31 | Sum, scalar multiple, product and quotient rules for function limits |

> [!note] Editorial convention — section numbering
> The headings in the supplied photographs appear to label both *Some Standard Functions* and *Limits of Functions* as IV-2. The two titles are retained rather than silently renumbering the chapter. The two photographs taken at 14:28 show the same material from different viewpoints and are integrated into one account. The definition of continuity is not yet present in these photographs.

---

# IV-2. Some Standard Functions

## 1. The reciprocal function [BOARD]

Consider the function

$$f:\mathbb R\setminus\{0\}\to\mathbb R,\qquad f(x)=\frac1x.$$

### Domain, codomain and image

The maximal real domain is $\mathbb R\setminus\{0\}$, and the declared codomain is $\mathbb R$.

The image is

$$\boxed{f(\mathbb R\setminus\{0\})=\mathbb R\setminus\{0\}.}$$

In particular, $f$ is not surjective onto $\mathbb R$.

> [!note] Observation — establishing the image equality [SUPPLEMENT]
> For every $x\ne0$, we have $1/x\ne0$, so the image is contained in $\mathbb R\setminus\{0\}$. Conversely, given $y\ne0$, take $x=1/y$. Then $x\ne0$ and $f(x)=y$. This proves both inclusions.

### Injectivity [BOARD PROOF]

Let $x_1,x_2\in\mathbb R\setminus\{0\}$ and suppose that $f(x_1)=f(x_2)$. Then

$$\frac1{x_1}=\frac1{x_2}\implies x_1=x_2.$$

Therefore $f$ is injective. $\square$

### Monotonicity [BOARD]

The function is strictly decreasing on each of the intervals

$$(-\infty,0),\qquad (0,+\infty).$$

However, it is **not strictly decreasing on its entire domain** $\mathbb R\setminus\{0\}$.

> [!note] Observation — monotonicity depends on the domain [SUPPLEMENT]
> For $x_1<x_2$ with both numbers of the same sign, $x_1x_2>0$ and
> $$f(x_1)-f(x_2)=\frac{x_2-x_1}{x_1x_2}>0.$$
> Hence $f(x_1)>f(x_2)$. This establishes the assertion on each interval separately. But $-1<1$ and $f(-1)=-1<1=f(1)$, which contradicts strict decrease on the entire domain. The function is also not nonincreasing on the entire domain. One must compare every ordered pair of points in the chosen domain, not merely pairs belonging to a single connected interval.

### Boundedness [BOARD]

The function is neither bounded above nor bounded below.

> [!note] Verification [SUPPLEMENT]
> For each $n\in\mathbb N$, $f(1/n)=n$ and $f(-1/n)=-n$. Since the natural numbers are unbounded above, no real upper or lower bound for $f$ exists on its entire domain.

### Parity [BOARD]

The function is odd, because its domain is symmetric about zero and

$$f(-x)=\frac1{-x}=-\frac1x=-f(x)\qquad(x\ne0).$$

### Inverse function [BOARD]

Since $f$ is injective, its inverse is defined on its image:

$$f^{-1}:\mathbb R\setminus\{0\}\to\mathbb R\setminus\{0\}.$$

To determine its formula, write

$$y=\frac1x\iff x=\frac1y.$$

Thus

$$\boxed{f^{-1}(y)=\frac1y.}$$

> [!note] Editorial clarification — inverse and codomain
> The original function is declared to have codomain $\mathbb R$, but it is not surjective onto that codomain. Its inverse is defined on the image $\mathbb R\setminus\{0\}$. Equivalently, one may corestrict $f$ to that image and obtain a bijection. The reciprocal function is its own inverse as a map from $\mathbb R\setminus\{0\}$ onto itself.

### Graph [BOARD]

The graph has two branches, one in the first quadrant and one in the third quadrant. The coordinate axes are not part of the graph. The branches decrease separately; their shape illustrates why decreasing on each component is not the same as decreasing on the full domain.

---

## 2. The square function and its inverse after restriction [BOARD]

Consider

$$f:\mathbb R\to\mathbb R,\qquad f(x)=x^2.$$

Its maximal real domain and declared codomain are both $\mathbb R$.

### Image and surjectivity

$$\boxed{f(\mathbb R)=[0,+\infty).}$$

Therefore the function is not surjective onto $\mathbb R$.

### Injectivity

The function is not injective, since

$$f(-1)=1=f(1),\qquad -1\ne1.$$

### Parity and boundedness

The function is even because

$$f(-x)=(-x)^2=x^2=f(x).$$

It is bounded below by $0$, but not bounded above.

### Monotonicity [BOARD; continuation at 13:27]

The square function is strictly decreasing on $(-\infty,0)$ and strictly increasing on $[0,+\infty)$. It is not strictly monotone on the entire real line.

> [!note] Verification [SUPPLEMENT]
> For $x<y$,
> $$y^2-x^2=(y-x)(y+x).$$
> The first factor is positive. If $0\le x<y$, then the second factor is positive, so $x^2<y^2$. If $x<y\le0$, then the second factor is negative, so $x^2>y^2$. The decreasing interval can therefore also include its endpoint $0$; the board states the negative interval without that endpoint.

### Restriction and inverse [BOARD]

Let

$$h:=f|_{[0,+\infty)}.$$

The function $h$ is injective and has image $[0,+\infty)$. With its codomain restricted to that image, we may write

$$h:[0,+\infty)\to[0,+\infty),\qquad h(x)=x^2.$$

It is now a bijection, so its inverse exists:

$$h^{-1}:[0,+\infty)\to[0,+\infty).$$

Solving $y=x^2$ subject to $x\ge0$ yields

$$\boxed{h^{-1}(y)=\sqrt y.}$$

The board also denotes the inverse by $g$:

$$g:[0,+\infty)\to[0,+\infty),\qquad g(y)=\sqrt y.$$

The functions $h$ and $g$ are both strictly increasing on $[0,+\infty)$.

### Graphs [BOARD]

The board sketches the full parabola $f$, its nonnegative-domain branch $h$, and the square-root function $g$. Restricting to the nonnegative branch makes the inverse single-valued.

> [!note] Observation — why restriction is needed
> The equation $x^2=y$ has two distinct solutions whenever $y>0$. An inverse function must assign exactly one input to each output. The restriction $x\ge0$ selects the nonnegative solution, so the inverse is the principal square root, not $\pm\sqrt y$. The graph sketches convey the intended functions; faint coordinate annotations are not transcribed.

---

## 3. Proposition — Monotonicity of the inverse function [BOARD PROOF]

Let $D\subseteq\mathbb R$, and let $h:D\to\mathbb R$ be strictly increasing. Then the inverse

$$h^{-1}:h(D)\to D$$

is strictly increasing.

### Proof

Since $h$ is strictly increasing, it is injective. Thus its inverse on its image exists.

Let $u,v\in h(D)$ with $u<v$. Put

$$x:=h^{-1}(u),\qquad y:=h^{-1}(v).$$

Then

$$h(x)=u,\qquad h(y)=v.$$

Note that $x\ne y$. Indeed, if $x=y$, then $h(x)=h(y)$ and hence $u=v$, a contradiction.

Suppose that $x>y$. Since $h$ is strictly increasing, we have

$$u=h(x)>h(y)=v,$$

contradicting $u<v$.

Therefore $x<y$, that is,

$$h^{-1}(u)<h^{-1}(v).$$

Hence $h^{-1}$ is strictly increasing. $\square$

> [!note] Observation — what must be transferred?
> The original monotonicity relates the order of inputs to the order of outputs. For the inverse, one starts with the order of outputs and must recover the order of the corresponding inputs. The trichotomy of the real order leaves only three possibilities for the inputs. Equality and the reversed order are incompatible with $u<v$, leaving the desired order. No continuity assumption is needed, and the domain need not be an interval.

> [!note] Application
> The function $h(x)=x^2$ on $[0,+\infty)$ is strictly increasing. The proposition therefore establishes that its inverse $g(x)=\sqrt x$ is strictly increasing without requiring a separate square-root calculation.

---

# IV-2. Limits of Functions

## 4. Definition — Accumulation point of a set [BOARD]

Let $D\subseteq\mathbb R$. A point $a\in\mathbb R$ is called an **accumulation point** of $D$ if

$$\boxed{\forall\delta>0\;\exists x\in D\setminus\{a\}:\quad |x-a|<\delta.}$$

Equivalently,

$$\forall\delta>0,\qquad (a-\delta,a+\delta)\cap(D\setminus\{a\})\ne\varnothing.$$

> [!note] Observation — punctured neighborhoods
> The condition means that no matter how small a positive radius is chosen, there is a point of $D$ within that radius which is different from $a$. The point $a$ itself need not belong to $D$. Conversely, membership of $a$ in $D$ does not make it an accumulation point. Removing $a$ from the neighborhood is essential: otherwise an isolated point belonging to $D$ would satisfy the definition trivially.

> [!note] Logical negation [SUPPLEMENT]
> A point $a$ is not an accumulation point of $D$ if and only if
> $$\exists\delta>0\;\forall x\in D\setminus\{a\}:\quad |x-a|\ge\delta.$$
> Thus one empty punctured neighborhood is sufficient to disprove the accumulation-point condition.

## 5. Examples — Accumulation points of intervals and sets [BOARD]

### Example 1. An open interval

Let $c<d$ and $D=(c,d)$. The set of accumulation points of $D$ is

$$\boxed{[c,d].}$$

The board discusses the left endpoint $c$, the interior points and the right endpoint $d$ separately. The following explicit choices expand that argument.

**Verification [BOARD argument / SUPPLEMENT for explicit choices and exclusion].**

- Let $\delta>0$. Set $x=c+\min\{\delta/2,(d-c)/2\}$. Then $x\in(c,d)$ and $0<|x-c|<\delta$. Thus $c$ is an accumulation point.
- Let $a\in(c,d)$ and $\delta>0$. Set $x=a+\min\{\delta/2,(d-a)/2\}$. Then $x\in(c,d)\setminus\{a\}$ and $|x-a|<\delta$. Thus every interior point is an accumulation point.
- Let $\delta>0$. Set $x=d-\min\{\delta/2,(d-c)/2\}$. Then $x\in(c,d)$ and $0<|x-d|<\delta$. Thus $d$ is an accumulation point.

Conversely, if $a<c$, take $\delta=c-a>0$. Every $x\in D$ satisfies $|x-a|>\delta$. Similarly, if $a>d$, take $\delta=a-d>0$. In either case, $a$ is not an accumulation point of $D$.

Therefore the set of accumulation points is exactly $[c,d]$. $\square$

### Example 2. Other types of intervals

If $c<d$, each of the intervals

$$(c,d],\qquad [c,d),\qquad [c,d]$$

also has the set of accumulation points $[c,d]$.

> [!note] Observation
> Adding or removing an endpoint does not change the accumulation-point set in these examples: there are still other points of the interval arbitrarily close to that endpoint. The assumption $c<d$ is essential; a singleton has no accumulation point under this definition.

### Example 3. An interval together with an isolated point

Let

$$D=(0,1)\cup\{3\}.$$

The set of accumulation points is

$$\boxed{[0,1].}$$

The board illustrates this with a number-line sketch.

> [!note] Verification [SUPPLEMENT]
> Every point of $[0,1]$ is an accumulation point because it already is one for $(0,1)\subseteq D$. The point $3$ is not an accumulation point: for instance, take $\delta=1$. Then $(3-1,3+1)\cap(D\setminus\{3\})=\varnothing$. Any other point outside $[0,1]\cup\{3\}$ has a positive distance from $[0,1]$ and from $3$, so a sufficiently small neighborhood also excludes $D$. This verifies the stated equality.

---

## 6. Proposition — Sequential Characterization of Accumulation Points [BOARD PROOF]

Let $D\subseteq\mathbb R$ and let $a\in\mathbb R$. Then $a$ is an accumulation point of $D$ if and only if there exists a sequence $(x_n)$ in $D\setminus\{a\}$ such that

$$\boxed{\lim_{n\to\infty}x_n=a.}$$

### Proof of the forward direction $(\Rightarrow)$

Assume that $a$ is an accumulation point of $D$.

For every $n\in\mathbb N$, apply the definition of an accumulation point with $\delta=1/n$. Choose $x_n\in D\setminus\{a\}$ such that

$$|x_n-a|<\frac1n.$$

This defines a sequence $(x_n)$ in $D\setminus\{a\}$. We show that it converges to $a$.

Let $\varepsilon>0$ be arbitrary. By the Archimedean Property, choose $N\in\mathbb N$ such that

$$\frac1N<\varepsilon.$$

Then, for every $n\ge N$,

$$|x_n-a|<\frac1n\le\frac1N<\varepsilon.$$

Hence $x_n\to a$. $\square$

### Proof of the converse $(\Leftarrow)$

Conversely, suppose that $(x_n)$ is a sequence in $D\setminus\{a\}$ such that $x_n\to a$.

Let $\delta>0$ be arbitrary. By the definition of convergence, there exists $N\in\mathbb N$ such that

$$|x_n-a|<\delta\qquad\text{for every }n\ge N.$$

Taking $x:=x_N$, we have

$$x\in D\setminus\{a\},\qquad |x-a|<\delta.$$

Therefore $a$ is an accumulation point of $D$. $\square$

> [!note] Observation — constructing a sequence from a neighborhood condition
> The original hypothesis does not provide a sequence. It provides at least one admissible point for each positive radius. Choosing the radii $1,1/2,1/3,\ldots$ turns these separate existence statements into a sequence with a controlled error. No explicit formula for $x_n$ is required. The choice at index $n$ only has to satisfy the stated membership and distance conditions. The chosen points need not be pairwise distinct; convergence together with $x_n\ne a$ is enough.

> [!note] Quantifier structure
> In the forward direction, the definition is used once for each $n$ to choose $x_n$. Only after constructing the sequence is an arbitrary $\varepsilon>0$ introduced to prove its convergence. In the converse direction, $\delta$ is arbitrary and one admissible term of the convergent sequence is enough. The quantifiers therefore match the respective conclusions.

---

## 7. Definition — Limit of a function [BOARD]

Let $D\subseteq\mathbb R$, let $f:D\to\mathbb R$, and let $L\in\mathbb R$. Let $a$ be an accumulation point of $D$.

We say that $f$ has limit $L$ at $a$, and write

$$\boxed{\lim_{x\to a}f(x)=L,}$$

if

$$\boxed{\forall\varepsilon>0\;\exists\delta>0\;\forall x\in D\setminus\{a\}:\quad |x-a|<\delta\implies |f(x)-L|<\varepsilon.}$$

Equivalently, for every $\varepsilon>0$ there exists $\delta>0$ such that

$$x\in D,\qquad 0<|x-a|<\delta\quad\implies\quad |f(x)-L|<\varepsilon.$$

In words: for every prescribed positive output tolerance $\varepsilon$, there exists a positive input tolerance $\delta$ such that every domain point different from $a$ and within distance $\delta$ of $a$ has a function value within distance $\varepsilon$ of $L$.

### Observation — the order of choices

The definition has the following order:

1. An arbitrary positive $\varepsilon$ is given.
2. A positive $\delta$ is selected, possibly depending on $\varepsilon$.
3. An arbitrary admissible $x$ is considered.
4. The required inequality $|f(x)-L|<\varepsilon$ is established.

The same $\delta$ must work for every admissible $x$. Choosing a separate $\delta$ after observing each $x$ would not establish the definition.

### Comparison with sequence limits [SUPPLEMENT]

| Sequence limit $a_n\to L$ | Function limit $f(x)\to L$ as $x\to a$ |
|---|---|
| $\forall\varepsilon>0$ | $\forall\varepsilon>0$ |
| $\exists N\in\mathbb N$ | $\exists\delta>0$ |
| $\forall n\ge N$ | $\forall x\in D$ with $0<|x-a|<\delta$ |
| $|a_n-L|<\varepsilon$ | $|f(x)-L|<\varepsilon$ |

A sequence approaches its limit as its index increases; a function is examined as its input approaches an accumulation point through its domain. In both cases an entire tail or punctured neighborhood must be controlled, rather than a single selected value.

> [!note] Why is $a$ excluded?
> The limit concerns nearby values, not the value at $a$ itself. The point $a$ may lie outside the domain, and even when $a\in D$, the definition does not require $f(a)=L$. The accumulation-point hypothesis ensures that there are admissible points in every punctured neighborhood. Without it, the implication could hold vacuously for every $L$ by taking a neighborhood containing no admissible points.

### Negation of the limit definition [SUPPLEMENT; used in the board proof below]

The statement $\lim_{x\to a}f(x)=L$ fails precisely when

$$\boxed{\exists\varepsilon_0>0\;\forall\delta>0\;\exists x\in D\setminus\{a\}:\quad |x-a|<\delta\ \land\ |f(x)-L|\ge\varepsilon_0.}$$

This is the negation for a specified candidate $L$. It does not by itself assert that no other real number could be a limit. Notice that the output error $\varepsilon_0$ is fixed, while the point $x$ may depend on $\delta$.

---

## 8. Example — Limit of the identity function [BOARD PROOF]

Let $D=\mathbb R$ and $f(x)=x$. Show that

$$\boxed{\lim_{x\to0}x=0.}$$

**Proof.** Let $\varepsilon>0$ be arbitrary and choose $\delta:=\varepsilon$.

Then, for every $x\in\mathbb R\setminus\{0\}$ such that $|x-0|<\delta$, we have

$$|f(x)-0|=|x-0|=|x|<\delta=\varepsilon.$$

Therefore $\lim_{x\to0}f(x)=0$. $\square$

> [!note] Observation — discovering the choice of $\delta$
> Start with the desired output condition $|f(x)-L|<\varepsilon$. In this example, the output error and the input distance are identical. Therefore $\delta=\varepsilon$ is sufficient. The exploratory calculation explains the choice; the proof itself begins with arbitrary $\varepsilon$ and then verifies that choice for every admissible $x$.

## 9. Example — A rational expression with an excluded point [BOARD PROOF]

Let

$$f:\mathbb R\setminus\{1\}\to\mathbb R,\qquad f(x)=\frac{x^2-1}{x-1}.$$

Show that

$$\boxed{\lim_{x\to1}\frac{x^2-1}{x-1}=2.}$$

### Observation

For $x\ne1$,

$$\frac{x^2-1}{x-1}=\frac{(x-1)(x+1)}{x-1}=x+1.$$

Hence

$$|f(x)-2|=|x+1-2|=|x-1|.$$

The desired output error is again exactly the distance from the input to the limiting point.

### Proof

Let $\varepsilon>0$ be arbitrary. Choose $\delta:=\varepsilon$.

For every $x\in\mathbb R\setminus\{1\}$ with $|x-1|<\delta$, we have

$$\left|\frac{x^2-1}{x-1}-2\right|=|x+1-2|=|x-1|<\delta=\varepsilon.$$

Therefore,

$$\lim_{x\to1}\frac{x^2-1}{x-1}=2.\qquad\square$$

> [!note] Observation — the domain cannot be silently changed
> The cancellation is valid only for $x\ne1$. The original function remains undefined at $1$, even though the simplified expression $x+1$ can be evaluated there. The function-limit definition only uses points in the punctured domain, so the cancellation is legitimate throughout the proof. The graph is the line $y=x+1$ with the point $(1,2)$ omitted; the omitted point does not prevent the limit from existing.

---

## 10. Theorem — Sequential Characterization of Function Limits [BOARD PROOF]

Let $D\subseteq\mathbb R$, let $f:D\to\mathbb R$, let $a$ be an accumulation point of $D$, and let $L\in\mathbb R$.

Then

$$\boxed{\lim_{x\to a}f(x)=L}$$

if and only if for every sequence $(x_n)$ in $D\setminus\{a\}$ such that $x_n\to a$, we have

$$\boxed{\lim_{n\to\infty}f(x_n)=L.}$$

### Proof of the forward direction $(\Rightarrow)$

Assume that

$$\lim_{x\to a}f(x)=L.$$

Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ converging to $a$. We show that $f(x_n)\to L$.

Let $\varepsilon>0$ be arbitrary. By the definition of the function limit, there exists $\delta>0$ such that, for every $x\in D\setminus\{a\}$,

$$|x-a|<\delta\implies |f(x)-L|<\varepsilon.$$

Since $x_n\to a$, there exists $N\in\mathbb N$ such that

$$|x_n-a|<\delta\qquad\text{for every }n\ge N.$$

For every $n\ge N$, we have $x_n\in D\setminus\{a\}$ and $|x_n-a|<\delta$. Hence

$$|f(x_n)-L|<\varepsilon.$$

Therefore $\lim_{n\to\infty}f(x_n)=L$. $\square$

> [!note] Observation — linking the two definitions
> The function-limit hypothesis converts the requested output tolerance $\varepsilon$ into an input tolerance $\delta$. The sequence-limit hypothesis then converts that input tolerance into an index threshold $N$. The order of dependence is $\varepsilon\mapsto\delta\mapsto N$. Once $N$ is fixed, every $n\ge N$ is controlled. There is no need to estimate the values of $f$ explicitly.

### Proof of the converse $(\Leftarrow)$

Assume that every sequence $(x_n)$ in $D\setminus\{a\}$ converging to $a$ satisfies

$$\lim_{n\to\infty}f(x_n)=L.$$

Suppose, for a contradiction, that $f$ does not have limit $L$ at $a$. By negating the definition of the function limit, there exists $\varepsilon_0>0$ such that for every $\delta>0$ there exists $x\in D\setminus\{a\}$ satisfying

$$|x-a|<\delta\qquad\text{and}\qquad |f(x)-L|\ge\varepsilon_0.$$

For each $n\in\mathbb N$, take $\delta=1/n$ and choose a corresponding point $x_n\in D\setminus\{a\}$. Then

$$|x_n-a|<\frac1n\qquad\text{and}\qquad |f(x_n)-L|\ge\varepsilon_0.$$

The first inequality implies that $x_n\to a$. By our assumption, it follows that

$$f(x_n)\to L.$$

However, the second inequality holds for every $n\in\mathbb N$. In particular, no index $N$ can ensure that $|f(x_n)-L|<\varepsilon_0$ for every $n\ge N$. This contradicts $f(x_n)\to L$.

Therefore,

$$\lim_{x\to a}f(x)=L.\qquad\square$$

> [!note] Observation — building a counterexample sequence
> To disprove the function limit, one fixed output tolerance must fail at arbitrarily small input distances. The failure statement supplies a point for each radius $1/n$. The resulting sequence approaches $a$, but its images remain at least $\varepsilon_0$ away from $L$. This is precisely a sequence that contradicts the assumed sequential property.

> [!note] Quantifier distinction — existence versus universality
> The characterization of accumulation points requires the existence of at least one sequence approaching $a$ through $D\setminus\{a\}$. The characterization of function limits requires the same output limit for **every** such sequence. Checking one convenient sequence cannot generally prove a function limit. Finding one admissible sequence whose images fail to converge to the proposed $L$ is enough to disprove that proposed limit.

### Consequence — a method for disproving existence [SUPPLEMENT]

Suppose that two sequences $(x_n)$ and $(y_n)$ in $D\setminus\{a\}$ converge to $a$, while

$$f(x_n)\to A,\qquad f(y_n)\to B,\qquad A\ne B.$$

Then $f$ has no finite limit at $a$: if such a limit $L$ existed, the theorem would force $A=L=B$, a contradiction.

For example, define $f(x)=1$ for $x>0$ and $f(x)=-1$ for $x<0$, on $\mathbb R\setminus\{0\}$. Taking $x_n=1/n$ and $y_n=-1/n$ gives limits $1$ and $-1$, respectively. Thus $f$ has no limit at $0$. This example is supplementary and is not shown in the supplied photographs.

---

## 11. Corollary — Uniqueness of Limit [BOARD PROOF]

Let $f:D\to\mathbb R$ and let $a$ be an accumulation point of $D$. If $f$ has a limit at $a$, then the limit is unique.

### Proof

Suppose that

$$\lim_{x\to a}f(x)=L\qquad\text{and}\qquad\lim_{x\to a}f(x)=M.$$

Since $a$ is an accumulation point of $D$, by the sequential characterization of accumulation points, there exists a sequence $(x_n)$ in $D\setminus\{a\}$ such that $x_n\to a$.

By the sequential characterization of function limits,

$$\lim_{n\to\infty}f(x_n)=L\qquad\text{and}\qquad\lim_{n\to\infty}f(x_n)=M.$$

By uniqueness of the limit of a convergent sequence, $L=M$. $\square$

> [!note] Observation — reusing an existing theorem
> It is not necessary to repeat the epsilon argument that establishes uniqueness of sequence limits. The two sequential characterizations transfer the problem to a convergent sequence, whose limit is already known to be unique. The accumulation-point assumption is used to guarantee the existence of a sequence on which this argument can operate.

---

## 12. Theorem — Operations on Limits [STATED]

Let $f,g:D\to\mathbb R$ be two functions and let $a\in\mathbb R$ be an accumulation point of $D$. Suppose that

$$\lim_{x\to a}f(x)=A,\qquad \lim_{x\to a}g(x)=B,$$

where $A,B\in\mathbb R$.

### (1) Sum [BOARD]

The function $f+g:D\to\mathbb R$ is defined by $(f+g)(x)=f(x)+g(x)$. Then

$$\boxed{\lim_{x\to a}(f+g)(x)=A+B.}$$

### (2) Scalar multiplication [BOARD]

Let $\lambda\in\mathbb R$. The function $\lambda f:D\to\mathbb R$ is defined by $(\lambda f)(x)=\lambda f(x)$. Then

$$\boxed{\lim_{x\to a}(\lambda f)(x)=\lambda A.}$$

### (3) Product [BOARD]

The function $fg:D\to\mathbb R$ is defined by $(fg)(x)=f(x)g(x)$. Then

$$\boxed{\lim_{x\to a}(fg)(x)=AB.}$$

### (4) Division [BOARD]

Assume that $B\ne0$ and $g(x)\ne0$ for every $x\in D$. The function $f/g:D\to\mathbb R$ is defined by

$$\left(\frac fg\right)(x)=\frac{f(x)}{g(x)}.$$

Then

$$\boxed{\lim_{x\to a}\left(\frac fg\right)(x)=\frac AB.}$$

> [!important] Source boundary
> All four statements are visible on the final photograph at 14:31. Their proofs are not included in the seven supplied photographs. The following argument is a supplementary reconstruction of how the preceding theorem can be used, not a claim about the lecturer's unrecorded proof.

### Unified proof via sequential characterization [SUPPLEMENT]

Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ such that $x_n\to a$.

By the sequential characterization of function limits,

$$f(x_n)\to A,\qquad g(x_n)\to B.$$

The arithmetic of sequence limits gives

$$\begin{aligned}
(f+g)(x_n)&=f(x_n)+g(x_n)\to A+B,\\
(\lambda f)(x_n)&=\lambda f(x_n)\to\lambda A,\\
(fg)(x_n)&=f(x_n)g(x_n)\to AB.
\end{aligned}$$

Under the additional hypotheses for division, it also gives

$$\left(\frac fg\right)(x_n)=\frac{f(x_n)}{g(x_n)}\to\frac AB.$$

Since the sequence $(x_n)$ was arbitrary, the sequential characterization of function limits implies each of the asserted formulas. $\square$

> [!note] Observation — why the preceding theorem is useful
> The sequential characterization permits the arithmetic of sequence limits to be transferred directly to function limits. Instead of producing four separate epsilon-delta arguments, one applies the already established arithmetic rules to an arbitrary approaching sequence and transfers the conclusion back to functions. It is essential that the sequence be arbitrary.

> [!note] Domain condition for division [SUPPLEMENT]
> The board assumes $g(x)\ne0$ on all of $D$, ensuring that $f/g$ is defined on $D$. For a local limit, the assumption can be weakened: if $g(x)\to B\ne0$ as $x\to a$, take $\varepsilon=|B|/2$. Then for all sufficiently close domain points different from $a$,
> $$|g(x)|\ge |B|-|g(x)-B|>\frac{|B|}{2}>0.$$
> Consequently the quotient is defined in a sufficiently small punctured neighborhood, even if $g$ vanishes at other points. One may then use the natural quotient domain $\{x\in D:g(x)\ne0\}$. This local refinement is not part of the photographed statement.

---

# Conceptual synthesis [SUPPLEMENT]

## 13. Logical dependencies

The main results of the lecture fit into the following sequence.

1. **Accumulation point:** arbitrarily small punctured neighborhoods contain domain points.
2. **Sequential characterization of accumulation points:** these points can be organized into a sequence converging to the accumulation point.
3. **Function limit:** every sufficiently close admissible input gives a sufficiently close output.
4. **Sequential characterization of function limits:** equivalently, every admissible approaching sequence has images converging to the specified limit.
5. **Uniqueness:** apply uniqueness of a sequence limit to one admissible sequence.
6. **Arithmetic:** apply the arithmetic of sequence limits to an arbitrary admissible sequence.

The central transfer principle is

$$\lim_{x\to a}f(x)=L\quad\Longleftrightarrow\quad\forall (x_n)\text{ in }D\setminus\{a\},\quad x_n\to a\implies f(x_n)\to L.$$

The left side uses the geometry of neighborhoods; the right side uses the sequence theory established in previous lectures. The theorem is what justifies transferring theorems between the two descriptions.

## 14. Proof-writing patterns

### Proving a function limit directly

Let $\varepsilon>0$ be arbitrary. Choose a positive $\delta$ in terms of $\varepsilon$. Let $x\in D\setminus\{a\}$ be such that $|x-a|<\delta$. Establish $|f(x)-L|<\varepsilon$. Therefore $\lim_{x\to a}f(x)=L$.

### Constructing a sequence from a neighborhood hypothesis

For each $n\in\mathbb N$, apply the hypothesis with $\delta=1/n$ and choose an admissible $x_n$. The resulting bound $|x_n-a|<1/n$ implies $x_n\to a$ by the Sandwich Theorem or by the definition of convergence.

### Proving a function limit using sequences

Let $(x_n)$ be an arbitrary sequence in $D\setminus\{a\}$ satisfying $x_n\to a$. Prove $f(x_n)\to L$. By the sequential characterization, the desired function limit follows.

### Common logical errors

- Treating monotonicity on separate intervals as monotonicity on their union.
- Confusing the image of a function with its declared codomain when defining the inverse.
- Assuming that an accumulation point must belong to the set, or that every member is an accumulation point.
- Omitting the condition $x\ne a$ in the definition of an accumulation point or a function limit.
- Choosing $\delta$ after an arbitrary $x$, instead of choosing one $\delta$ that works for all admissible points.
- Verifying the sequential characterization of a function limit for only one sequence.
- Negating $|f(x)-L|<\varepsilon$ as $|f(x)-L|>\varepsilon$ instead of $|f(x)-L|\ge\varepsilon$.
- Allowing the exceptional output tolerance $\varepsilon_0$ to depend on $\delta$ in the negation of the limit condition.
- Assuming the value of the function at the limiting point must exist or equal the limit.
- Applying the quotient rule without checking the nonzero-limit and domain conditions.

## 15. Independent proof practice

The following statements reproduce the main photographed proofs or examples. They are listed without hints for independent practice.

**(1)** If $h:D\to\mathbb R$ is strictly increasing, then $h^{-1}:h(D)\to D$ is strictly increasing.

**(2)** The set of accumulation points of $(c,d)$, where $c<d$, is $[c,d]$.

**(3)** A point $a\in\mathbb R$ is an accumulation point of $D\subseteq\mathbb R$ if and only if there exists a sequence in $D\setminus\{a\}$ converging to $a$.

**(4)** Prove by the definition of a function limit that $\lim_{x\to0}x=0$.

**(5)** Prove by the definition of a function limit that $\lim_{x\to1}(x^2-1)/(x-1)=2$.

**(6)** Prove both directions of the sequential characterization of function limits.

**(7)** Prove uniqueness of a function limit at an accumulation point of the domain.

**(8) [STATED / SUPPLEMENTARY PROOF]** Prove the four arithmetic rules for function limits under the hypotheses of Section 12.

---

# Source register — 8 December 2026 blackboard photographs

| Photo | Time | Sections | Notes |
|---|---|---|---|
| `1000076686.jpg` | 13:20 | 1–2 | Reciprocal and square functions, injectivity, images, parity, boundedness, inverse formulas and graphs. Small coordinate labels are not relied upon. |
| `1000076688.jpg` | 13:27 | 2–5 | Square and square-root monotonicity, inverse-monotonicity proof, accumulation-point definition and open interval example. The last line of the inverse proof continues on the lower board. |
| `1000076689.jpg` | 13:52 | 5–8 | Other interval types, isolated-point example, full sequential characterization of accumulation points, function-limit definition and beginning of the identity example. |
| `1000076693.jpg` | 14:07 | 8–10 | Completion of identity example, rational expression example, sequential characterization of function limits and beginning of the forward proof. |
| `1000076697.jpg` | 14:28 | 10–12 | Completion of both directions of the sequential characterization, uniqueness proof and beginning of the operations theorem. |
| `1000076698.jpg` | 14:28 | 10–12 | Wider view of the same board as the previous photograph; not a separate lecture topic. |
| `1000076699.jpg` | 14:31 | 12 | Four arithmetic rules and pointwise operations. No complete proof appears in the supplied image. |

No external sources were used. Explicit endpoint choices, auxiliary verifications, the supplementary sequential nonexistence example and the unified proof of the operations theorem are distinguished from the photographed material. The section-number duplication and the distinction between an inverse's domain and the original codomain are recorded explicitly. Unrecorded oral explanations and indistinct coordinate annotations are not reconstructed as source facts.
