# Analysis I — Lecture Notes, 11 November 2026

**Topics:** Completion of upper/lower limits; Bolzano–Weierstrass theorem; properties of limsup and liminf; Cauchy sequences.

**Source:** Six photographs of the lecture blackboard, dated 11 November 2026 (17:48–18:59). These notes are a structured transcription and mathematical reconstruction, **not a verbatim transcript of the lecturer's speech**. The photographs contain overlapping boards and are organized below by topic; the image order is recorded in the source map.

## Editorial conventions

- **[BOARD]** A definition, statement, or calculation legible on the blackboard.
- **[BOARD PROOF]** The substance and main steps of a proof written on the board, expressed in clean notation.
- **[RECONSTRUCTED DETAIL]** An explicit intermediate step added to make a board argument mathematically complete; it is **not** claimed to have been written by the lecturer.
- **[STATED]** A claim appearing on the board without a complete proof in the supplied photographs.
- **[SUPPLEMENT]** Additional explanation, context, or an alternative derivation supplied for study.
- **[CAUTION]** A condition, notation issue, or limitation that must be kept in mind.

**Convention:** Unless otherwise indicated, sequences are indexed by $\mathbb N=\{1,2,\ldots\}$. Accumulation points are *finite real* subsequential limits. In the limsup/liminf sections, the sequences are bounded unless stronger conditions are specified.

---

# Part I. Completion of upper and lower limits

## 1. Accumulation points and the meaning of limsup

**[BOARD — recall]** For a bounded real sequence $(a_n)$, let

$$
E_a=\{x\in\mathbb R:x\text{ is an accumulation point of }(a_n)\}.
$$

The **upper limit** and **lower limit** are

$$
\limsup_{n\to\infty} a_n=\sup E_a,
\qquad
\liminf_{n\to\infty} a_n=\inf E_a.
$$

An accumulation point $\alpha$ can be expressed by the quantified condition

$$
\forall\varepsilon>0\;\forall N\in\mathbb N\;\exists n\ge N:
\quad |a_n-\alpha|<\varepsilon.
\tag{AP}
$$

**[BOARD — recalled fact]** Every bounded real sequence has at least one accumulation point. The lecture's proof of Bolzano–Weierstrass below starts from this previously established fact.

**[SUPPLEMENT]** A real number is an accumulation point exactly when it is the limit of **some subsequence**. The forward direction is constructively proved in §2. In a later problem, identifying two convergent subsequences alone does not rule out a third accumulation point; an exhaustion argument is required.

## 2. Bolzano–Weierstrass theorem

**[BOARD — theorem]**

> **Bolzano–Weierstrass theorem.** Every bounded sequence of real numbers has a convergent subsequence.

### Proof: constructing the subsequence

**[BOARD PROOF]** Let $(a_n)$ be a bounded real sequence. As established earlier, it has an accumulation point. Call it $\alpha$. In particular, by (AP),

$$
\forall\varepsilon>0\;\forall N\in\mathbb N\;\exists n\ge N:
|a_n-\alpha|<\varepsilon.
\tag{1}
$$

We construct a strictly increasing sequence of indices

$$
n_1<n_2<n_3<\cdots
$$

as follows.

1. Use (1) with $\varepsilon=1$ and $N=1$, and choose $n_1\in\mathbb N$ such that $|a_{n_1}-\alpha|<1$.
2. Having selected $n_k$, apply (1) with
   $$
   \varepsilon=\frac1{k+1},\qquad N=n_k+1.
   $$
   This supplies $n_{k+1}\ge n_k+1$ such that
   $$
   |a_{n_{k+1}}-\alpha|<\frac1{k+1}.
   $$

Hence the indices are strictly increasing and

$$
|a_{n_k}-\alpha|<\frac1k\qquad(k\ge1).
\tag{2}
$$

Now let $\varepsilon>0$. Choose $K\in\mathbb N$ satisfying

$$
\frac1K<\varepsilon.
$$

For every $k\ge K$, using (2),

$$
|a_{n_k}-\alpha|<\frac1k\le\frac1K<\varepsilon.
$$

Therefore

$$
\boxed{\lim_{k\to\infty}a_{n_k}=\alpha.}
$$

Thus $(a_{n_k})_{k\in\mathbb N}$ is a convergent subsequence. $\square$

**[RECONSTRUCTED DETAIL]** The index $N=n_k+1$ is what ensures $n_{k+1}>n_k$. Merely finding infinitely many terms near $\alpha$ without controlling the index order would not, by itself, constitute an explicit subsequence construction.

**[BOARD — remark]** The proof shows more than the existence of *one* convergent subsequence: **each accumulation point of a sequence is realized as the limit of some subsequence**.

### Example and non-conclusion

**[BOARD — example]** Consider

$$
a_n=(-1)^n+\frac1n.
$$

The sequence is bounded, since

$$
|a_n|\le |(-1)^n|+\frac1n=1+\frac1n\le2.
$$

Its even-indexed subsequence is

$$
a_{2k}=1+\frac1{2k}\longrightarrow1.
$$

Thus the theorem's conclusion is explicitly realized.

**[BOARD — remark]** Bolzano–Weierstrass does **not** assert convergence of the original sequence. In this example,

$$
a_{2k-1}=-1+\frac1{2k-1}\longrightarrow-1,
$$

so the original sequence has two distinct subsequential limits and therefore cannot converge.

**Korean note.** BW 정리는 “유계 $\Rightarrow$ 적어도 하나의 수렴 부분수열이 존재”라는 명제다. 원래 수열 전체의 수렴을 보장하지 않는다. 교수님은 accumulation point의 정의에서 증가하는 인덱스 $n_k$를 **실제로 구성**하여 이 정리를 증명했다.

---

## 3. Upper limit of a sum

**[BOARD — proposition, proof continued from the preceding lecture]** Let $(a_n)$ and $(b_n)$ be bounded real sequences. Then

$$
\boxed{
\limsup_{n\to\infty}(a_n+b_n)
\le
\limsup_{n\to\infty}a_n+
\limsup_{n\to\infty}b_n.
}
\tag{3}
$$

### Proof using subsequences

**[BOARD PROOF]** Put

$$
A=\limsup a_n,\qquad
B=\limsup b_n,\qquad
C=\limsup(a_n+b_n).
$$

Since $C$ is an accumulation point of the bounded sequence $(a_n+b_n)$, the Bolzano–Weierstrass/accumulation-point result above gives a subsequence

$$
c_j=a_{n_j}+b_{n_j}\longrightarrow C.
\tag{4}
$$

The sequence $(a_{n_j})$ is bounded. By Bolzano–Weierstrass it admits a convergent subsequence. Denote this further choice of indices by $(n_{j_\ell})$, and write

$$
a_{n_{j_\ell}}\longrightarrow d.
\tag{5}
$$

Since $d$ is an accumulation point of the original sequence $(a_n)$,

$$
d\le A.
\tag{6}
$$

On the same subsequence, subtract (5) from (4):

$$
\begin{aligned}
b_{n_{j_\ell}}
&=(a_{n_{j_\ell}}+b_{n_{j_\ell}})-a_{n_{j_\ell}}\\
&\longrightarrow C-d.
\end{aligned}
$$

Therefore $C-d$ is an accumulation point of $(b_n)$, so

$$
C-d\le B.
\tag{7}
$$

Combining (6) and (7),

$$
C\le d+B\le A+B.
$$

This proves (3). $\square$

**[RECONSTRUCTED DETAIL]** Why does the sum still tend to $C$ after the second subsequence is taken? Every subsequence of a convergent sequence has the same limit; (4) is convergent and $(a_{n_{j_\ell}}+b_{n_{j_\ell}})$ is its subsequence.

**Korean note.** 이 증명의 핵심은 부분수열을 **두 번** 뽑는 것이다. 처음에는 합의 limsup $C$로 수렴하는 부분수열을 선택하고, 그 안에서 $a$ 성분이 수렴하도록 다시 부분수열을 선택한다. 그러면 같은 인덱스에서 $b$ 성분의 극한을 $C-d$로 계산할 수 있다.

## 4. When one summand converges: equality

**[BOARD — proposition]** If $(a_n)$ is bounded and $b_n\to b\in\mathbb R$, then

$$
\boxed{\limsup(a_n+b_n)=\limsup a_n+b.}
\tag{8}
$$

**[BOARD PROOF]** By (3), since a convergent sequence has $\limsup b_n=b$,

$$
\limsup(a_n+b_n)\le\limsup a_n+b.
\tag{9}
$$

Conversely, write

$$
a_n=(a_n+b_n)+(-b_n).
$$

Apply (3) again. Because $-b_n\to-b$,

$$
\limsup a_n
\le\limsup(a_n+b_n)+\limsup(-b_n)
=\limsup(a_n+b_n)-b.
$$

Thus

$$
\limsup a_n+b\le\limsup(a_n+b_n).
\tag{10}
$$

The inequalities (9)–(10) give (8). $\square$

**[SUPPLEMENT]** The parallel formula for the lower limit also holds:

$$
\liminf(a_n+b_n)=\liminf a_n+b.
$$

This parallel formula is not fully proved in the supplied photographs; it follows by replacing $a_n$ with $-a_n$ and using $\liminf x_n=-\limsup(-x_n)$, or by an analogous subsequence argument.

---

## 5. Further algebraic properties of limsup and liminf

### Nonnegative products

**[BOARD — proposition, stated]** Assume $(a_n)$ and $(b_n)$ are **bounded sequences of nonnegative real numbers**. The board records the inequalities

$$
\boxed{
(\liminf a_n)(\liminf b_n)
\le\liminf(a_nb_n)
\le\limsup(a_nb_n)
\le(\limsup a_n)(\limsup b_n).
}
\tag{11}
$$

**[CAUTION]** The assumption $a_n,b_n\ge0$ is essential to the product comparisons as written; they cannot be applied blindly to signed sequences. The photographs do **not** show a complete proof of (11), so it is tagged as stated rather than as a board proof.

**[BOARD — additional statement]** A further equality is indicated when one factor converges. Its safe formulation under the above **nonnegative** hypotheses is: if $b_n\to b\ge0$, then

$$
\liminf(a_nb_n)=b\liminf a_n,
\qquad
\limsup(a_nb_n)=b\limsup a_n.
\tag{12}
$$

**[SUPPLEMENT]** If the constant limit is negative, multiplication reverses the order of accumulation points, and limsup/liminf exchange roles. Hence an equality like (12) must not be copied without its sign condition.

### Reciprocals of a positive, uniformly bounded sequence

**[BOARD — proposition]** Assume there exist constants $0<m\le M$ such that

$$
0<m\le a_n\le M\qquad\text{for all }n.
\tag{13}
$$

Then

$$
\boxed{
\limsup\frac1{a_n}=\frac1{\liminf a_n},
\qquad
\liminf\frac1{a_n}=\frac1{\limsup a_n}.
}
\tag{14}
$$

The lower bound $m>0$ ensures the reciprocal sequence is defined and bounded, and that every accumulation point of $(a_n)$ is positive.

### Proof of the first reciprocal identity

**[BOARD PROOF]** Put

$$
\alpha=\liminf a_n.
$$

We want to show that $1/\alpha$ is the **largest accumulation point** of $(1/a_n)$.

**Step 1: $1/\alpha$ is an accumulation point.** Since $\alpha$ is an accumulation point of $(a_n)$, there is a subsequence $(a_{n_k})$ such that

$$
a_{n_k}\longrightarrow\alpha.
$$

By (13), $\alpha\ge m>0$. The reciprocal limit law therefore yields

$$
\frac1{a_{n_k}}\longrightarrow\frac1\alpha.
$$

So $1/\alpha$ is an accumulation point of $(1/a_n)$.

**Step 2: No accumulation point of $(1/a_n)$ is larger.** Let $y$ be an arbitrary accumulation point of $(1/a_n)$. There exists a subsequence $(1/a_{r_k})$ satisfying

$$
\frac1{a_{r_k}}\longrightarrow y.
$$

Because $1/M\le1/a_{r_k}\le1/m$, we have $y>0$. Taking reciprocals again gives

$$
a_{r_k}\longrightarrow\frac1y.
$$

Thus $1/y$ is an accumulation point of $(a_n)$. Since $\alpha$ is the *least* accumulation point of $(a_n)$,

$$
\alpha\le\frac1y.
$$

Since $\alpha,y>0$, taking reciprocals reverses the inequality:

$$
y\le\frac1\alpha.
$$

Hence $1/\alpha$ is the greatest accumulation point of $(1/a_n)$, so

$$
\limsup\frac1{a_n}=\frac1\alpha
=\frac1{\liminf a_n}.
\quad\square
$$

**[BOARD — parallel claim]** The second equality in (14) is the corresponding statement with maximum and minimum exchanged.

**[RECONSTRUCTED DETAIL]** The above proof uses the previously established fact that an accumulation point is the limit of a subsequence. The final lower-limit reciprocal formula follows by running the same two steps starting from $\beta=\limsup a_n$. The photographs contain the first proof and the stated pair of identities, not an independently written second proof.

**Korean note.** $x\mapsto1/x$는 양수 구간에서 **엄격히 감소**한다. 따라서 원래 수열의 가장 작은 accumulation point는 역수 수열의 가장 큰 accumulation point로 대응한다. 단, $a_n$이 0에 접근할 수 있으면 reciprocal sequence가 유계라는 보장이 사라지므로 $m>0$ 조건을 유지해야 한다.

---

# Part II. Cauchy sequences

## 6. Definition

**[BOARD — definition]** A real sequence $(a_n)$ is a **Cauchy sequence** if

$$
\boxed{
\forall\varepsilon>0\;\exists N\in\mathbb N\;
\forall m,n\ge N:\ |a_m-a_n|<\varepsilon.
}
\tag{15}
$$

**English reading:** For every positive tolerance $\varepsilon$, there is a common threshold $N$ such that any two terms with indices at least $N$ differ by less than $\varepsilon$.

**Korean note.** 수렴의 정의는 $|a_n-a|<\varepsilon$처럼 **극한값 $a$**를 이용한다. 반면 Cauchy 조건은 극한값을 미리 몰라도 수열의 **두 항 $a_m,a_n$**만 비교한다. $N$은 $m,n$에 공통으로 적용된다.

## 7. Example: $a_n=1/n$ is Cauchy

**[BOARD — example and proof]** Let

$$
a_n=\frac1n.
$$

Fix $\varepsilon>0$. By the Archimedean property choose $N\in\mathbb N$ with

$$
N>\frac1\varepsilon.
$$

Take arbitrary $m,n\ge N$. Since both $1/m$ and $1/n$ lie in $(0,1/N]$,

$$
\left|\frac1m-\frac1n\right|
\le\frac1N<\varepsilon.
$$

Thus $(1/n)$ is Cauchy. $\square$

**[RECONSTRUCTED DETAIL]** The board compares the indices by assuming without loss of generality that $m\le n$. In this case,

$$
\left|\frac1m-\frac1n\right|=\frac1m-\frac1n\le\frac1m\le\frac1N<\varepsilon.
$$

This is equivalent to the compact inequality used above.

## 8. Non-example: $a_n=(-1)^n$ is not Cauchy

**[BOARD — non-example]** The sequence

$$
a_n=(-1)^n
$$

is not Cauchy.

**[BOARD PROOF — normalized]** Choose $\varepsilon=1$. For every $N\in\mathbb N$, take $m=N$ and $n=N+1$. Then $m,n\ge N$, but

$$
|a_m-a_n|
=|(-1)^N-(-1)^{N+1}|
=2\ge1.
$$

Therefore there cannot be an $N$ satisfying (15) for $\varepsilon=1$. The sequence is not Cauchy. $\square$

**[SUPPLEMENT — logical negation]** The exact negation of the Cauchy definition is

$$
\exists\varepsilon_0>0\;\forall N\in\mathbb N\;
\exists m,n\ge N:\ |a_m-a_n|\ge\varepsilon_0.
$$

The example constructs such $m,n$ explicitly for each $N$.

## 9. Every convergent sequence is Cauchy

**[BOARD — proposition]**

> Every convergent sequence of real numbers is a Cauchy sequence.

**[BOARD PROOF]** Let $a_n\to\alpha\in\mathbb R$, and fix $\varepsilon>0$.

By convergence, there exists $N\in\mathbb N$ such that for all $k\ge N$,

$$
|a_k-\alpha|<\frac\varepsilon2.
$$

In particular, for every $m,n\ge N$, the triangle inequality gives

$$
\begin{aligned}
|a_m-a_n|
&=|(a_m-\alpha)+(\alpha-a_n)|\\
&\le|a_m-\alpha|+|a_n-\alpha|\\
&<\frac\varepsilon2+\frac\varepsilon2
=\varepsilon.
\end{aligned}
$$

Hence $(a_n)$ is a Cauchy sequence. $\square$

**Korean note.** 교수님의 $\varepsilon/2$ 선택은 두 개의 오차를 합쳐 $\varepsilon$ 미만으로 만들기 위함이다. 한 극한 $\alpha$를 통해 두 항을 비교할 때 삼각부등식이 연결고리다.

## 10. Every Cauchy sequence is bounded

**[BOARD — proposition]**

> Every Cauchy sequence of real numbers is bounded.

### Proof: controlling the tail and the finite initial segment

**[BOARD PROOF]** Let $(a_n)$ be a Cauchy sequence. Use its definition with $\varepsilon=1$. There exists $N\in\mathbb N$ such that

$$
\forall m,n\ge N:\quad |a_m-a_n|<1.
\tag{16}
$$

Fix $m=N$. Then for all $n\ge N$,

$$
|a_n-a_N|<1.
$$

By the triangle inequality,

$$
|a_n|
\le|a_n-a_N|+|a_N|
<1+|a_N|.
\tag{17}
$$

Thus the **tail** $(a_n)_{n\ge N}$ is bounded by $1+|a_N|$.

The remaining terms $a_1,\ldots,a_{N-1}$ form a finite collection. Define

$$
M=\max\bigl\{|a_1|,\ldots,|a_N|,\;1+|a_N|\bigr\}.
\tag{18}
$$

If $n\le N$, then $|a_n|\le M$ by the definition of $M$. If $n>N$, then $|a_n|<1+|a_N|\le M$ by (17). Therefore

$$
\forall n\in\mathbb N:\quad |a_n|\le M.
$$

Hence $(a_n)$ is bounded. $\square$

**[RECONSTRUCTED DETAIL]** The bound $1+|a_N|$ only controls indices $n\ge N$. It would be an error to conclude boundedness of the *whole* sequence without accounting for the finitely many earlier terms. The maximum in (18) handles both groups with **one constant independent of $n$**.

**Korean note.** 증명의 구조는 ‘무한히 많은 tail 항들을 한 번에 제어 → 앞부분의 유한한 항을 maximum으로 처리’다. 수열 전체의 boundedness가 $\exists M\,\forall n\ |a_n|\le M$임을 직접 검증한다.

---

# Part III. What was *not* established in these photographs

1. **Cauchy $\Rightarrow$ convergent.** The supplied board photos prove *convergent $\Rightarrow$ Cauchy* and *Cauchy $\Rightarrow$ bounded*. They do not show a proof that every Cauchy sequence of real numbers converges. This converse is true for $\mathbb R$, but it is **not attributed to this lecture**.
2. **Full product proof.** The product inequalities for liminf/limsup appear as a proposition; a full proof is not visible. They are tagged `[STATED]`.
3. **Both reciprocal proofs.** The visible argument establishes the first reciprocal identity. The second is a parallel claim; the full independent proof is not visible.
4. **Earlier prerequisite proofs.** The existence of an accumulation point for each bounded sequence, and the characterization of accumulation points by subsequences, are connected to previous material. The lecture uses the accumulation-point existence fact in proving Bolzano–Weierstrass.

---

# Part IV. Proof dependencies and quantifier checklist

| Result | Central idea | Prior facts used |
|---|---|---|
| Bolzano–Weierstrass | Select $n_{k+1}>n_k$ with $|a_{n_{k+1}}-\alpha|<1/(k+1)$ | Existence and definition of an accumulation point; $1/k\to0$ |
| $\limsup(a+b)\le\limsup a+\limsup b$ | Take a subsequence realizing the sum's limsup, then a subsubsequence of $a$ | Bolzano–Weierstrass; subsequence limit law; algebra of finite limits |
| $\limsup(a+b)=\limsup a+b$, $b_n\to b$ | Apply the upper bound twice, once to $(a+b)+(-b)$ | Sum inequality; limits of convergent sequences |
| Reciprocal limsup/liminf | Positive reciprocals reverse the order of accumulation points | Existence of convergent subsequences; reciprocal limit rule; $m>0$ |
| $1/n$ is Cauchy | Bound $|1/m-1/n|$ by $1/N$ | Archimedean property |
| $(-1)^n$ not Cauchy | Adjacent late terms remain distance 2 apart | Negation of Cauchy condition |
| Convergent $\Rightarrow$ Cauchy | Two errors of $\varepsilon/2$ | Definition of convergence; triangle inequality |
| Cauchy $\Rightarrow$ bounded | Tail bound plus finite-head maximum | Cauchy condition with $\varepsilon=1$; triangle inequality |

## Quantifiers to distinguish

**Accumulation point:**

$$
\forall\varepsilon>0\;\forall N\;\exists n\ge N:
|a_n-\alpha|<\varepsilon.
$$

**Convergence to $\alpha$:**

$$
\forall\varepsilon>0\;\exists N\;\forall n\ge N:
|a_n-\alpha|<\varepsilon.
$$

**Cauchy:**

$$
\forall\varepsilon>0\;\exists N\;\forall m,n\ge N:
|a_m-a_n|<\varepsilon.
$$

**Boundedness:**

$$
\exists M>0\;\forall n:\ |a_n|\le M.
$$

**Not Cauchy:**

$$
\exists\varepsilon_0>0\;\forall N\;\exists m,n\ge N:
|a_m-a_n|\ge\varepsilon_0.
$$

---

# Source photograph index

- **Photo 1 — `1000076292.jpg`, 17:48:** Recall of limsup and sums; statement, example and construction proof of Bolzano–Weierstrass.
- **Photo 2 — `1000076294.jpg`, 18:02:** Remark on subsequential limits; proof of upper-limit inequality for sums; equality when one summand converges.
- **Photo 3 — `1000076297.jpg`, 18:20:** Reverse-inequality derivation for the convergent summand; product properties; reciprocal proposition and beginning of proof.
- **Photo 4 — `1000076299.jpg`, 18:27:** Completion of reciprocal argument.
- **Photo 5 — `1000076300.jpg`, 18:51:** Cauchy definition; $1/n$ and $(-1)^n$; proof that convergence implies Cauchy.
- **Photo 6 — `1000076301.jpg`, 18:59:** Proof that every Cauchy sequence is bounded.

**End of notes.**
