---
title: "Analysis 1 — Natural Numbers to Integers"
course: "Analysis 1"
date: "2026-10-07"
tags:
  - analysis
  - natural-numbers
  - integers
  - induction
  - order
  - algebra
---

# Analysis 1 — Natural Numbers to Integers

> [!info]
> These notes follow the **actual lecture order** as closely as possible from the board and the reconstructed class notes.
>
> The lecture repeatedly follows the pattern:
>
> \[
> \text{define objects/operations}
> \longrightarrow
> \text{prove their properties}.
> \]

---

# 1. Operations on the Natural Numbers

We begin with

\[
\mathbb N=\{1,2,3,\ldots\}.
\]

The natural numbers already have two basic operations:

\[
+\qquad\text{and}\qquad \cdot .
\]

The lecture first reviewed their basic properties.

---

## 1.1 Commutativity of Addition

For all \(n,m\in\mathbb N\),

\[
\boxed{n+m=m+n}.
\]

This is the **commutativity of addition**.

---

## 1.2 Commutativity of Multiplication

For all \(n,m\in\mathbb N\),

\[
\boxed{nm=mn}.
\]

This is the **commutativity of multiplication**.

---

## 1.3 Associativity of Addition

For all \(n,m,\ell\in\mathbb N\),

\[
\boxed{(n+m)+\ell=n+(m+\ell)}.
\]

This is the **associativity of addition**.

---

## 1.4 Associativity of Multiplication

For all \(n,m,\ell\in\mathbb N\),

\[
\boxed{(nm)\ell=n(m\ell)}.
\]

This is the **associativity of multiplication**.

---

## 1.5 Neutral Element for Multiplication

For every \(n\in\mathbb N\),

\[
\boxed{n\cdot1=n}.
\]

Thus \(1\) is the **neutral element** (identity element) for multiplication.

---

## 1.6 Distributiv
For all \(n,m,\ell\in\mathbb N\),

\[
\boxed{n(m+\ell)=nm+n\ell}.
\]

This is the **distributive law** of multiplication over addition.

---

# 2. Order and Operations on \(\mathbb N\)

The lecture then considered how the order relation behaves with addition and multiplication.

If

\[
a<b,
\]

then for every \(c\in\mathbb N\),

\[
\boxed{a+c<b+c}.
\]

Also, because \(c\in\mathbb N=\{1,2,3,\ldots\}\) implies \(c>0\),

\[
\boxed{a<b\Longrightarrow ac<bc}.
\]

The first statement was proved by mathematical induction.

---

# 3. Proof by Induction:
# \(a<b\Longrightarrow a+c<b+c\)

Fix \(a,b\in\mathbb N\) and assume

\[
a<b.
\]

By the definition of \(<\) on the natural numbers, there exists some \(k\in\mathbb N\) such that

\[
\boxed{b=a+k}.
\]

We want to prove

\[
a+c<b+c
\]

for every \(c\in\mathbb N\).

Define

\[
P(c):\quad a+c<b+c.
\]

We prove \(P(c)\) for every \(c\in\mathbb N\) by induction.

---

## 3.1 Base Case: \(c=1\)

We must show

\[
a+1<b+1.
\]

Since

\[
b=a+k,
\]

we have

\[
b+1=(a+k)+1.
\]

By associativity,

\[
(a+k)+1=a+(k+1).
\]

By commutativity,

\[
k+1=1+k.
\]

Hence

\[
a+(k+1)=a+(1+k).
\]

By associativity again,

\[
a+(1+k)=(a+1)+k.
\]

Therefore

\[
\boxed{b+1=(a+1)+k}.
\]

Since \(k\in\mathbb N\), by the definition of \(<\),

\[
\boxed{a+1<b+1}.
\]

Thus the base case is proved.

---

## 3.2 Induction Hypothesis

Assume that for some \(c\in\mathbb N\),

\[
\boxed{a+c<b+c}.
\]

This is the **induction hypothesis**.

---

## 3.3 Induction Step

We must prove

\[
a+(c+1)<b+(c+1).
\]

By associativity,

\[
a+(c+1)=(a+c)+1
\]

and

\[
b+(c+1)=(b+c)+1.
\]

From the induction hypothesis,

\[
a+c<b+c.
\]

The case of adding \(1\) has already been established, so

\[
(a+c)+1<(b+c)+1.
\]

Therefore

\[
\boxed{a+(c+1)<b+(c+1)}.
\]

Hence, by mathematical induction,

\[
\boxed{
a+c<b+c
\qquad
\forall c\in\mathbb N.
}
\]

> [!note]
> A line such as
>
> \[
> a+c+1<a+1+c
> \]
>
> cannot be correct, because associativity and commutativity give
>
> \[
> a+c+1=a+1+c.
> \]
>
> The intended inequality in the induction step is
>
> \[
> (a+c)+1<(b+c)+1.
> \]

---

# 4. Extending \(\mathbb N\) by Adding \(0\)

The lecture then introduced

\[
\boxed{
\mathbb N_0:=\mathbb N\cup\{0\}.
}
\]

Thus

\[
\mathbb N_0=\{0,1,2,3,\ldots\}.
\]

The successor operation is extended by defining

\[
\boxed{0^+=1}.
\]

---

# 5. Predecessor

For \(n\in\mathbb N\), the **predecessor** \(n^-\) is defined so that

\[
\boxed{(n^-)^+=n}.
\]

Examples:

\[
1^-=0,
\]

\[
2^-=1,
\]

\[
3^-=2.
\]

Thus predecessor reverses one application of successor.

> [!important]
> The predecessor is not itself the definition of the integers.
>
> It describes moving one step backward. The integers are introduced next through **additive inverses**.

---

# 6. Introducing the Integers

For each \(n\in\mathbb N\), define \(-n\) to be the **additive inverse** of \(n\):

\[
\boxed{n+(-n)=0}.
\]

Define

\[
\boxed{
-\mathbb N
=
\{-n\mid n\in\mathbb N\}.
}
\]

Thus

\[
-\mathbb N=\{-1,-2,-3,\ldots\}.
\]

Now define the set of integers:

\[
\boxed{
\mathbb Z
=
\mathbb N\cup\{0\}\cup(-\mathbb N).
}
\]

Therefore

\[
\mathbb Z
=
\{\ldots,-3,-2,-1,0,1,2,3,\ldots\}.
\]

---

# 7. Defining Addition in \(\mathbb Z\)

After introducing the set \(\mathbb Z\), the lecture defined addition for all possible signs.

---

## 7.1 Addition with \(0\)

For \(a\in\mathbb Z\),

\[
\boxed{a+0=0+a=a}.
\]

Thus \(0\) is the neutral element for addition.

---

## 7.2 Addition of Two Negative Integers

For \(m,n\in\mathbb N\),

\[
\boxed{
(-n)+(-m)=-(n+m).
}
\]

Example:

\[
(-3)+(-5)=-(3+5)=-8.
\]

---

## 7.3 Addition of a Positive and a Negative Integer

For \(m,n\in\mathbb N\),

\[
m+(-n)=(-n)+m.
\]

The definition is split into three cases.

### Case 1: \(m>n\)

If

\[
m=n+k
\]

for some \(k\in\mathbb N\), define

\[
\boxed{
m+(-n)=k.
}
\]

Example:

\[
7+(-3)=4
\]

because

\[
7=3+4.
\]

---

### Case 2: \(m=n\)

Define

\[
\boxed{
m+(-n)=0.
}
\]

Example:

\[
5+(-5)=0.
\]

---

### Case 3: \(m<n\)

If

\[
n=m+k
\]

for some \(k\in\mathbb N\), define

\[
\boxed{
m+(-n)=-k.
}
\]

Example:

\[
3+(-7)=-4
\]

because

\[
7=3+4.
\]

---

## 7.4 Piecewise Form

For \(m,n\in\mathbb N\),

\[
\boxed{
m+(-n)
=
\begin{cases}
k, & \text{if }m=n+k,\\[4pt]
0, & \text{if }m=n,\\[4pt]
-k, & \text{if }n=m+k,
\end{cases}
\qquad k\in\mathbb N.
}
\]

The three cases correspond to

\[
m>n,\qquad m=n,\qquad m<n.
\]

---

# 8. Defining Multiplication in \(\mathbb Z\)

The lecture then extended multiplication from \(\mathbb N\) to \(\mathbb Z\).

Let \(m,n\in\mathbb N\).

---

## 8.1 Positive Times Negative

\[
\boxed{
m(-n)=-(mn).
}
\]

Equivalently,

\[
m(-n)=-mn=-(mn).
\]

The notation

\[
-(mn)
\]

makes the meaning especially clear: multiply \(m\) and \(n\) first, then take the additive inverse.

---

## 8.2 Negative Times Positive

\[
\boxed{
(-m)n=-(mn).
}
\]

---

## 8.3 Negative Times Negative

\[
\boxed{
(-m)(-n)=mn.
}
\]

---

## 8.4 Multiplication by Zero

For \(m\in\mathbb Z\),

\[
\boxed{
m\cdot0=0\cdot m=0.
}
\]

> [!warning]
> The result is \(0\), not \(m\):
>
> \[
> m\cdot0=0.
> \]

---

# 9. Properties of the Integer Operations

Only after the addition and multiplication on \(\mathbb Z\) were defined did the lecture list their properties.

These are **properties of the operations**, not definitions.

For all \(a,b,c\in\mathbb Z\):

---

## 9.1 Commutativity

Addition:

\[
\boxed{a+b=b+a}.
\]

Multiplication:

\[
\boxed{ab=ba}.
\]

---

## 9.2 Associativity

Addition:

\[
\boxed{(a+b)+c=a+(b+c)}.
\]

Multiplication:

\[
\boxed{(ab)c=a(bc)}.
\]

---

## 9.3 Neutral Elements

For addition,

\[
\boxed{a+0=a}.
\]

Thus \(0\) is the neutral element for addition.

For multiplication,

\[
\boxed{a\cdot1=a}.
\]

Thus \(1\) is the neutral element for multiplication.

---

## 9.4 Distributivity

\[
\boxed{
a(b+c)=ab+ac.
}
\]

---

# 10. Defining the Order on \(\mathbb Z\)

After defining the integer operations and stating their properties, the lecture defined the order relation on \(\mathbb Z\).

Let

\[
a,b\in\mathbb Z.
\]

---

## 10.1 Definition of \(<\)

We define

\[
\boxed{
a<b
}
\]

if there exists some \(k\in\mathbb N\) such that

\[
b=a+k.
\]

In symbols,

\[
\boxed{
a<b
\iff
\exists k\in\mathbb N
\text{ such that }
b=a+k.
}
\]

---

## 10.2 Definition of \(>\)

We define

\[
\boxed{
a>b
\iff
b<a.
}
\]

---

## 10.3 Definition of \(\le\)

We define

\[
\boxed{
a\le b
\iff
a<b\text{ or }a=b.
}
\]

Equivalently,

\[
a\le b
\iff
(a<b)\lor(a=b).
\]

---

## 10.4 Definition of \(\ge\)

Similarly,

\[
\boxed{
a\ge b
\iff
b\le a.
}
\]

---

# 11. Properties of the Strict Order \(<\)

After defining \(<\), the lecture listed its properties.

---

## 11.1 Irreflexivity

For every \(a\in\mathbb Z\),

\[
\boxed{
a\nless a.
}
\]

No integer is strictly smaller than itself.

The relation \(<\) is therefore **irreflexive**.

---

## 11.2 Transitivity

If

\[
a<b
\]

and

\[
b<c,
\]

then

\[
\boxed{
a<c.
}
\]

This is the **transitivity** of \(<\).

---

## 11.3 Trichotomy

For every \(a,b\in\mathbb Z\), exactly one of the following three statements is true:

\[
\boxed{
a<b,\qquad a=b,\qquad a>b.
}
\]

This is the **trichotomy property**.

---

## 11.4 Compatibility with Multiplication

If

\[
a<b
\]

and

\[
c>0,
\]

then

\[
\boxed{
ac<bc.
}
\]

If

\[
a<b
\]

and

\[
c<0,
\]

then the direction reverses:

\[
\boxed{
ac>bc.
}
\]

---

# 12. Properties of the Non-Strict Order \(\le\)

The lecture then considered the corresponding properties of \(\le\).

---

## 12.1 Reflexivity

For every \(a\in\mathbb Z\),

\[
\boxed{
a\le a.
}
\]

Thus \(\le\) is **reflexive**.

This contrasts with \(<\), which is irreflexive.

---

## 12.2 Transitivity

If

\[
a\le b
\]

and

\[
b\le c,
\]

then

\[
\boxed{
a\le c.
}
\]

---

## 12.3 Compatibility with Addition

If

\[
a\le b,
\]

then for every \(c\in\mathbb Z\),

\[
\boxed{
a+c\le b+c.
}
\]

---

## 12.4 Compatibility with Multiplication

If

\[
a\le b
\]

and

\[
c\ge0,
\]

then

\[
\boxed{
ac\le bc.
}
\]

If

\[
a\le b
\]

and

\[
c\le0,
\]

then

\[
\boxed{
ac\ge bc.
}
\]

---

# 13. Additive Inverse and Multiplicative Inverse

The lecture then distinguished two different kinds of inverses.

---

## 13.1 Additive Inverse

For every \(a\in\mathbb Z\), the additive inverse is \(-a\), satisfying

\[
\boxed{
a+(-a)=0.
}
\]

Every integer has an additive inverse in \(\mathbb Z\).

---

## 13.2 Multiplicative Inverse

A multiplicative inverse of a nonzero integer \(a\) would be an element \(a^{-1}\) satisfying

\[
\boxed{
aa^{-1}=1.
}
\]

However, not every nonzero integer has a multiplicative inverse in \(\mathbb Z\).

---

# 14. Example: \(2\) Has No Multiplicative Inverse in \(\mathbb Z\)

Suppose that \(2\) has a multiplicative inverse in \(\mathbb Z\).

Then there would exist \(m\in\mathbb Z\) such that

\[
\boxed{
2m=1.
}
\]

We show that no such integer exists.

---

## 14.1 \(m\neq0\)

If

\[
m=0,
\]

then

\[
2m=0,
\]

which is not \(1\).

Thus

\[
\boxed{
m\neq0.
}
\]

By trichotomy,

\[
m>0
\]

or

\[
m<0.
\]

---

## 14.2 Case 1: \(m>0\)

If \(m>0\), then because \(m\) is an integer,

\[
m\ge1.
\]

Now

\[
2m=m+m.
\]

Since

\[
m\ge1,
\]

we obtain

\[
m+m\ge m+1.
\]

Also,

\[
m+1\ge2.
\]

Therefore

\[
\boxed{
2m=m+m\ge m+1\ge2>1.
}
\]

But this contradicts

\[
2m=1.
\]

---

## 14.3 Case 2: \(m<0\)

If

\[
m<0,
\]

then, since \(m\) is an integer,

\[
m\le-1.
\]

Again,

\[
2m=m+m.
\]

Since

\[
m\le-1,
\]

we have

\[
m+m\le-1+m.
\]

And since again

\[
m\le-1,
\]

we have

\[
-1+m\le-1-1=-2.
\]

Therefore

\[
\boxed{
2m=m+m
\le-1+m
\le-1-1
=-2
<1.
}
\]

Again this contradicts

\[
2m=1.
\]

---

## 14.4 Conclusion

Both cases lead to contradictions.

Therefore,

\[
\boxed{
\nexists m\in\mathbb Z
\text{ such that }
2m=1.
}
\]

Hence \(2\) does not have a multiplicative inverse in \(\mathbb Z\).

Thus not every nonzero integer has a multiplicative inverse.

---

# 15. What the Final Example Shows

The passage

\[
\mathbb N\longrightarrow\mathbb Z
\]

solves the problem of additive inverses.

For example, the equation

\[
3+x=1
\]

has no solution in \(\mathbb N\), but in \(\mathbb Z\),

\[
x=-2.
\]

However, \(\mathbb Z\) still does not provide multiplicative inverses for every nonzero element.

For example,

\[
2x=1
\]

has no solution in \(\mathbb Z\).

This motivates extending the number system again:

\[
\boxed{
\mathbb Z\longrightarrow\mathbb Q.
}
\]

In \(\mathbb Q\),

\[
2^{-1}=\frac12.
\]

---

# 16. Definition vs. Property

This distinction is useful throughout the lecture.

## Definitions

Definitions assign meanings to new objects or operations.

Examples from the lecture:

\[
\mathbb N_0:=\mathbb N\cup\{0\},
\]

\[
n+(-n)=0,
\]

\[
\mathbb Z
=
\mathbb N\cup\{0\}\cup(-\mathbb N),
\]

\[
(-m)(-n):=mn,
\]

\[
a<b
\iff
\exists k\in\mathbb N:\ b=a+k,
\]

\[
a\le b
\iff
a<b\text{ or }a=b.
\]

---

## Properties

Properties are statements satisfied by the already-defined objects and operations.

Examples:

\[
a+b=b+a,
\]

\[
(ab)c=a(bc),
\]

\[
a(b+c)=ab+ac,
\]

\[
a<b,\ b<c
\Longrightarrow
a<c,
\]

\[
a<b,\ c>0
\Longrightarrow
ac<bc.
\]

A useful rule is:

> **Definition:** What does the symbol or operation mean?
>
> **Property:** What can be proved about the already-defined symbol or operation?

---

# 17. Terminology

| Term | Meaning |
|---|---|
| commutativity | the order of the two inputs can be exchanged |
| associativity | the grouping can be changed |
| distributivity | multiplication distributes over addition |
| neutral element | an element that leaves the other input unchanged |
| additive inverse | \(a+(-a)=0\) |
| multiplicative inverse | \(aa^{-1}=1\) |
| successor | the next natural number |
| predecessor | the previous number |
| irreflexive | \(a\nless a\) |
| reflexive | \(a\le a\) |
| transitive | \(a<b,\ b<c\Rightarrow a<c\) |
| trichotomy | exactly one of \(a<b,\ a=b,\ a>b\) holds |
| strict order | \(<\) |
| non-strict order | \(\le\) |
| induction hypothesis | the temporary assumption \(P(c)\) used to prove \(P(c+1)\) |

---

# 18. Exact Lecture Flow

```text
1. Natural-number operations
   ├── commutativity of +
   ├── commutativity of ×
   ├── associativity of +
   ├── associativity of ×
   ├── multiplicative neutral element 1
   └── distributivity

2. Order compatibility on N
   ├── a < b => a + c < b + c
   └── a < b => ac < bc

3. Induction proof of
   a < b => a + c < b + c

4. Extend N to N_0
   ├── N_0 = N ∪ {0}
   └── 0^+ = 1

5. Predecessor
   └── (n^-)^+ = n

6. Introduce integers
   ├── n + (-n) = 0
   ├── -N = {-n : n in N}
   └── Z = N ∪ {0} ∪ (-N)

7. Define addition in Z
   ├── addition with 0
   ├── negative + negative
   └── positive + negative, split into three cases

8. Define multiplication in Z
   ├── positive × negative
   ├── negative × positive
   ├── negative × negative
   └── multiplication by 0

9. State properties of integer operations
   ├── commutativity
   ├── associativity
   ├── neutral elements
   └── distributivity

10. Define order on Z
    ├── a < b iff b = a + k for some k in N
    ├── a > b iff b < a
    └── a ≤ b iff a < b or a = b

11. Properties of <
    ├── irreflexivity
    ├── transitivity
    ├── trichotomy
    └── multiplication and sign of c

12. Properties of ≤
    ├── reflexivity
    ├── transitivity
    ├── compatibility with addition
    └── compatibility with multiplication

13. Multiplicative inverses
    ├── definition: aa^(-1) = 1
    └── not every nonzero integer has one

14. Example
    └── no m in Z satisfies 2m = 1

15. Motivation for the next extension
    └── Z -> Q
```

---

# 19. Core Formulas from the Lecture

\[
n+m=m+n
\]

\[
nm=mn
\]

\[
(n+m)+\ell=n+(m+\ell)
\]

\[
(nm)\ell=n(m\ell)
\]

\[
n\cdot1=n
\]

\[
n(m+\ell)=nm+n\ell
\]

\[
a<b\Longrightarrow a+c<b+c
\]

\[
a<b\Longrightarrow ac<bc
\qquad(c\in\mathbb N)
\]

\[
\mathbb N_0=\mathbb N\cup\{0\}
\]

\[
0^+=1
\]

\[
(n^-)^+=n
\]

\[
n+(-n)=0
\]

\[
-\mathbb N=\{-n\mid n\in\mathbb N\}
\]

\[
\mathbb Z
=
\mathbb N\cup\{0\}\cup(-\mathbb N)
\]

\[
(-n)+(-m)=-(n+m)
\]

\[
m(-n)=-(mn)
\]

\[
(-m)(-n)=mn
\]

\[
m\cdot0=0
\]

\[
a<b
\iff
\exists k\in\mathbb N:\ b=a+k
\]

\[
a>b
\iff
b<a
\]

\[
a\le b
\iff
a<b\text{ or }a=b
\]

\[
a\nless a
\]

\[
a<b,\ b<c
\Longrightarrow
a<c
\]

\[
a<b,\quad a=b,\quad a>b
\]

exactly one of these holds.

\[
a<b,\ c>0
\Longrightarrow
ac<bc
\]

\[
a<b,\ c<0
\Longrightarrow
ac>bc
\]

\[
a\le a
\]

\[
a\le b,\ b\le c
\Longrightarrow
a\le c
\]

\[
a\le b
\Longrightarrow
a+c\le b+c
\]

\[
a+(-a)=0
\]

\[
aa^{-1}=1
\]

but

\[
\boxed{
\nexists m\in\mathbb Z:\ 2m=1.
}
\]

---

# 20. Extending the Number System from \(\mathbb Z\) to \(\mathbb Q\)

The previous section showed that not every nonzero integer has a multiplicative inverse in \(\mathbb Z\).

For example, there is no \(m\in\mathbb Z\) such that

\[
2m=1.
\]

This motivates extending the number system once more:

\[
\boxed{
\mathbb Z\longrightarrow\mathbb Q.
}
\]

The goal is to construct a system in which every nonzero element has a multiplicative inverse.

---

# 21. Definition of the Rational Numbers

We construct the rational numbers as fractions of integers.

\[
\boxed{
\mathbb Q
=
\left\{
\frac{m}{n}
\;\middle|\;
m\in\mathbb Z,\;
n\in\mathbb Z\setminus\{0\}
\right\}.
}
\]

Thus every rational number is represented by a fraction

\[
\frac{m}{n}
\]

with

\[
m\in\mathbb Z,\qquad n\in\mathbb Z,\qquad n\neq0.
\]

The integer \(m\) is the **numerator** and \(n\) is the **denominator**.

---

# 22. Equality of Rational Numbers

Different fractions can represent the same rational number.

For example,

\[
\frac12=\frac24=\frac36.
\]

Therefore, equality of fractions cannot mean that the numerators and denominators are separately equal.

We define

\[
\boxed{
\frac{m}{n}=\frac{a}{b}
\iff
mb=an.
}
\]

Here

\[
m,a\in\mathbb Z,\qquad n,b\in\mathbb Z\setminus\{0\}.
\]

Example:

\[
\frac12=\frac24
\]

because

\[
1\cdot4=2\cdot2.
\]

That is,

\[
4=4.
\]

> [!important]
> Equality of rational numbers is determined by cross multiplication:
>
> \[
> \frac{m}{n}=\frac{a}{b}
> \iff
> mb=an.
> \]

---

# 23. Defining Addition in \(\mathbb Q\)

Let

\[
\frac ab,\frac cd\in\mathbb Q.
\]

We define addition by

\[
\boxed{
\frac ab+\frac cd
=
\frac{ad+bc}{bd}.
}
\]

Example:

\[
\frac12+\frac13
=
\frac{1\cdot3+2\cdot1}{2\cdot3}
=
\frac56.
\]

This is the usual common-denominator rule, but here it is being used as the **definition of addition in \(\mathbb Q\)**.

---

# 24. Additive Inverse in \(\mathbb Q\)

For

\[
\frac ab\in\mathbb Q,
\]

the additive inverse is defined by

\[
\boxed{
-\frac ab=\frac{-a}{b}.
}
\]

Indeed,

\[
\frac ab+\left(-\frac ab\right)=0.
\]

Equivalently,

\[
\frac ab+\frac{-a}{b}
=
\frac{ab-ab}{b^2}
=
0.
\]

Thus

\[
-\frac ab
\]

is the unique rational number that adds to \(\frac ab\) to give \(0\).

---

# 25. Subtraction in \(\mathbb Q\)

Subtraction is addition of the additive inverse.

\[
\frac ab-\frac cd
:=
\frac ab+\left(-\frac cd\right).
\]

Hence

\[
\boxed{
\frac ab-\frac cd
=
\frac{ad-bc}{bd}.
}
\]

---

# 26. Defining Multiplication in \(\mathbb Q\)

For

\[
\frac ab,\frac cd\in\mathbb Q,
\]

define

\[
\boxed{
\frac ab\cdot\frac cd
=
\frac{ac}{bd}.
}
\]

Example:

\[
\frac23\cdot\frac57
=
\frac{10}{21}.
\]

---

# 27. Defining Division in \(\mathbb Q\)

Suppose

\[
\frac cd\neq0.
\]

Then \(c\neq0\), and we define

\[
\frac{\frac ab}{\frac cd}
=
\frac ab\cdot\frac dc.
\]

Therefore,

\[
\boxed{
\frac{\frac ab}{\frac cd}
=
\frac{ad}{bc}.
}
\]

The condition

\[
\frac cd\neq0
\]

is necessary because division by zero is not defined.

---

# 28. Identifying \(\mathbb Z\) as a Subset of \(\mathbb Q\)

Every integer can be represented as a rational number with denominator \(1\).

For \(n\in\mathbb Z\),

\[
\boxed{
n=\frac n1.
}
\]

Thus we identify

\[
\mathbb Z
\]

with the subset

\[
\left\{
\frac n1:n\in\mathbb Z
\right\}
\subseteq\mathbb Q.
\]

Hence

\[
\boxed{
\mathbb Z\subseteq\mathbb Q.
}
\]

Examples:

\[
3=\frac31,
\]

\[
-7=\frac{-7}{1},
\]

\[
0=\frac01.
\]

---

# 29. Properties of the Rational Numbers

After defining the operations on \(\mathbb Q\), the lecture listed their algebraic properties.

For all \(p,q,r\in\mathbb Q\):

---

## 29.1 Commutativity

Addition:

\[
\boxed{
p+q=q+p.
}
\]

Multiplication:

\[
\boxed{
pq=qp.
}
\]

---

## 29.2 Associativity

Addition:

\[
\boxed{
(p+q)+r=p+(q+r).
}
\]

Multiplication:

\[
\boxed{
(pq)r=p(qr).
}
\]

---

## 29.3 Distributivity

\[
\boxed{
p(q+r)=pq+pr.
}
\]

---

## 29.4 Neutral Elements

For addition,

\[
\boxed{
p+0=p.
}
\]

Thus \(0\) is the neutral element for addition.

For multiplication,

\[
\boxed{
p\cdot1=p.
}
\]

Thus \(1\) is the neutral element for multiplication.

---

# 30. Unique Additive Inverses in \(\mathbb Q\)

Every element of \(\mathbb Q\) has a unique additive inverse.

For each

\[
q\in\mathbb Q,
\]

there exists a unique element \(-q\in\mathbb Q\) such that

\[
\boxed{
q+(-q)=0.
}
\]

In symbols,

\[
\forall q\in\mathbb Q,\qquad
\exists!(-q)\in\mathbb Q
\]

such that

\[
q+(-q)=0.
\]

Here

\[
\exists!
\]

means **there exists a unique**.

---

# 31. Unique Multiplicative Inverses in \(\mathbb Q\)

Every nonzero rational number has a unique multiplicative inverse.

If

\[
q\in\mathbb Q,\qquad q\neq0,
\]

then there exists a unique

\[
q^{-1}\in\mathbb Q
\]

such that

\[
\boxed{
qq^{-1}=1.
}
\]

If

\[
q=\frac ab,
\qquad a\neq0,
\]

then

\[
\boxed{
q^{-1}
=
\left(\frac ab\right)^{-1}
=
\frac ba.
}
\]

Indeed,

\[
\frac ab\cdot\frac ba
=
\frac{ab}{ba}
=
1.
\]

This is the crucial difference between \(\mathbb Z\) and \(\mathbb Q\):

\[
2^{-1}\notin\mathbb Z,
\]

but

\[
\boxed{
2^{-1}=\frac12\in\mathbb Q.
}
\]

---

# 32. Preparing the Order on \(\mathbb Q\)

Before defining \(<\) on the rational numbers, the lecture proved a useful lemma.

## Lemma

Every rational number can be represented with a positive denominator.

More precisely, for every

\[
q\in\mathbb Q,
\]

there exist

\[
a\in\mathbb Z,\qquad b\in\mathbb N
\]

such that

\[
\boxed{
q=\frac ab.
}
\]

Since

\[
b\in\mathbb N,
\]

we have

\[
b>0.
\]

---

## Proof

Let

\[
q=\frac cd
\]

with

\[
c\in\mathbb Z,\qquad
d\in\mathbb Z\setminus\{0\}.
\]

Since \(d\neq0\), by trichotomy either

\[
d>0
\]

or

\[
d<0.
\]

### Case 1: \(d>0\)

Set

\[
a:=c,
\qquad
b:=d.
\]

Then \(b>0\), and clearly

\[
q=\frac ab.
\]

### Case 2: \(d<0\)

Set

\[
a:=-c,
\qquad
b:=-d.
\]

Since \(d<0\),

\[
-d>0,
\]

so

\[
b\in\mathbb N.
\]

Also,

\[
\frac cd
=
\frac{-c}{-d}
=
\frac ab.
\]

Thus every rational number has a representation with positive denominator.

\[
\boxed{
q=\frac ab,\qquad a\in\mathbb Z,\ b\in\mathbb N.
}
\]

---

# 33. Defining the Order on \(\mathbb Q\)

Let

\[
q_1,q_2\in\mathbb Q.
\]

Using the previous lemma, write

\[
q_1=\frac ab,
\qquad
q_2=\frac cd
\]

with

\[
a,c\in\mathbb Z,
\qquad
b,d\in\mathbb N.
\]

Hence

\[
b>0,\qquad d>0.
\]

We define

\[
\boxed{
q_1<q_2
\iff
ad<bc.
}
\]

Equivalently,

\[
\boxed{
\frac ab<\frac cd
\iff
ad<bc,
\qquad b,d>0.
}
\]

Example:

\[
\frac23<\frac34
\]

because

\[
2\cdot4<3\cdot3,
\]

that is,

\[
8<9.
\]

> [!important]
> The assumption that the denominators are positive is essential for this simple cross-multiplication definition of order.

---

# 34. Order Properties in \(\mathbb Q\)

The order on \(\mathbb Q\) satisfies the same familiar structural properties.

---

## 34.1 Irreflexivity

For every \(q\in\mathbb Q\),

\[
\boxed{
q\nless q.
}
\]

---

## 34.2 Transitivity

If

\[
p<q
\]

and

\[
q<r,
\]

then

\[
\boxed{
p<r.
}
\]

---

## 34.3 Trichotomy

For every \(p,q\in\mathbb Q\), exactly one of

\[
\boxed{
p<q,\qquad p=q,\qquad p>q
}
\]

is true.

---

## 34.4 Compatibility with Addition

If

\[
p<q,
\]

then for every \(r\in\mathbb Q\),

\[
\boxed{
p+r<q+r.
}
\]

---

## 34.5 Compatibility with Multiplication

If

\[
p<q
\]

and

\[
r>0,
\]

then

\[
\boxed{
pr<qr.
}
\]

If

\[
p<q
\]

and

\[
r<0,
\]

then the direction reverses:

\[
\boxed{
pr>qr.
}
\]

---

# 35. Lemma: The Square of a Nonzero Rational Number Is Positive

## Lemma

If

\[
q\in\mathbb Q\setminus\{0\},
\]

then

\[
\boxed{
q^2>0.
}
\]

---

## Proof

Since

\[
q\neq0,
\]

trichotomy gives exactly two possibilities:

\[
q>0
\]

or

\[
q<0.
\]

### Case 1: \(q>0\)

Since

\[
q>0
\]

and \(q>0\), multiplying the inequality by the positive number \(q\) preserves its direction:

\[
q\cdot q>0\cdot q.
\]

Therefore,

\[
q^2>0.
\]

### Case 2: \(q<0\)

Now \(q\) is negative.

Multiplying

\[
q<0
\]

by the negative number \(q\) reverses the inequality:

\[
q\cdot q>0\cdot q.
\]

Therefore again,

\[
q^2>0.
\]

Hence in all cases,

\[
\boxed{
q\neq0
\Longrightarrow
q^2>0.
}
\]

---

# 36. Structural Meaning of the Rational Numbers

The progression of the lecture is now

\[
\boxed{
\mathbb N
\longrightarrow
\mathbb Z
\longrightarrow
\mathbb Q.
}
\]

The role of each extension is:

### Natural numbers

\[
\mathbb N
\]

support addition and multiplication, but subtraction is not always possible.

### Integers

\[
\mathbb Z
\]

add additive inverses:

\[
a+(-a)=0.
\]

Thus subtraction becomes possible.

However, multiplicative inverses are still missing in general.

### Rational numbers

\[
\mathbb Q
\]

add multiplicative inverses for every nonzero element:

\[
q\neq0
\Longrightarrow
q^{-1}\in\mathbb Q.
\]

Thus equations such as

\[
2x=1
\]

now have solutions:

\[
x=\frac12.
\]

---

# 37. Algebraic Structure Reached So Far

The properties established for \(\mathbb Q\) are precisely the properties that make \(\mathbb Q\) a **field**:

- addition is commutative and associative;
- multiplication is commutative and associative;
- \(0\) is the additive identity;
- \(1\) is the multiplicative identity;
- every element has an additive inverse;
- every nonzero element has a multiplicative inverse;
- multiplication distributes over addition.

In addition, \(\mathbb Q\) has an order \(<\) compatible with addition and multiplication.

Thus \(\mathbb Q\) is an **ordered field**.

> [!note]
> Even if the lecturer has not yet emphasized the term *ordered field*, this is exactly the structure being built.

---

# 38. Lecture Flow — Continuation from \(\mathbb Z\) to \(\mathbb Q\)

```text
Previous result:
not every nonzero integer has a multiplicative inverse
        │
        ▼
Construct Q
        │
        ├── fractions m/n
        │   m ∈ Z, n ∈ Z \ {0}
        │
        ├── define equality
        │   m/n = a/b iff mb = an
        │
        ├── define addition
        │
        ├── define additive inverse / subtraction
        │
        ├── define multiplication
        │
        ├── define division
        │
        └── identify Z ⊂ Q via n = n/1
        │
        ▼
Properties of Q
        │
        ├── commutativity
        ├── associativity
        ├── distributivity
        ├── neutral elements 0 and 1
        ├── unique additive inverses
        └── unique multiplicative inverses for q ≠ 0
        │
        ▼
Ordering of Q
        │
        ├── lemma: every q can be written a/b with b > 0
        ├── define a/b < c/d iff ad < bc
        ├── addition preserves order
        ├── positive multiplication preserves order
        └── negative multiplication reverses order
        │
        ▼
Lemma
q ≠ 0  =>  q² > 0
        │
        ▼
Q is an ordered field
```

---

# 39. Core Formulas for \(\mathbb Q\)

\[
\mathbb Q
=
\left\{
\frac mn
\;\middle|\;
m\in\mathbb Z,\;
n\in\mathbb Z\setminus\{0\}
\right\}
\]

\[
\frac mn=\frac ab
\iff
mb=an
\]

\[
\frac ab+\frac cd
=
\frac{ad+bc}{bd}
\]

\[
-\frac ab
=
\frac{-a}{b}
\]

\[
\frac ab-\frac cd
=
\frac{ad-bc}{bd}
\]

\[
\frac ab\cdot\frac cd
=
\frac{ac}{bd}
\]

\[
\frac{\frac ab}{\frac cd}
=
\frac{ad}{bc}
\qquad
\left(\frac cd\neq0\right)
\]

\[
n=\frac n1
\qquad
(n\in\mathbb Z)
\]

\[
\mathbb Z\subseteq\mathbb Q
\]

\[
\left(\frac ab\right)^{-1}
=
\frac ba
\qquad
(a\neq0)
\]

\[
q=\frac ab,
\qquad
a\in\mathbb Z,\ b\in\mathbb N
\]

\[
\frac ab<\frac cd
\iff
ad<bc
\qquad
(b,d>0)
\]

\[
p<q
\Longrightarrow
p+r<q+r
\]

\[
p<q,\ r>0
\Longrightarrow
pr<qr
\]

\[
p<q,\ r<0
\Longrightarrow
pr>qr
\]

\[
q\neq0
\Longrightarrow
q^2>0.
\]
