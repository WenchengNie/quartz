---
course: MAT137
topic: other branches of inverse cosine
date: 2026-12-01
tags:
  - MAT137
  - inverse-trig
  - derivatives
aliases:
  - 2SA4 Q1
  - branches of arccos
prereq:
  - "[[W09 - Inverse Trig - arcsin, arccos, arcsec|Inverse Trig - arcsin, arccos, arcsec]]"
  - "[[W08 - Inverse Functions|Inverse Functions]]"
week: W11
---

# 2SA4 Q1: Other Inverses of Cosine

Related: [[W09 - Inverse Trig - arcsin, arccos, arcsec|Inverse Trig - arcsin, arccos, arcsec]] · [[W08 - Inverse Functions|Inverse Functions]] · [[W09 - Inverse Trig - arctan|Inverse Trig - arctan]]

> [!info] Source
> 2SA4 Stage 1, Q1 (`Downloads\mat137\other\mat137-f26-2sa4-s1.pdf`, due 29 Nov). Solutions below are worked out here, not official. Check them against the Stage 2 discussion.

## Setup

$\arccos$ is the inverse of $\cos$ restricted to $D=[0,\pi]$. 2SA4 asks: what if we restrict to a **different** interval?

For $\alpha\in\mathbb R$, $D_\alpha$ is the **longest single interval** containing $\alpha$ on which $\cos$ is injective. $f_\alpha=\cos$ restricted to $D_\alpha$, and $g_\alpha=f_\alpha^{-1}$. Example: $D_1=D_2=[0,\pi]$, so $g_1=\arccos$.

## Key facts

- $\cos$ is injective exactly on intervals inside some $[k\pi,(k+1)\pi]$, $k\in\mathbb Z$ (between consecutive extrema, where it's strictly monotone). Any longer interval contains a max or min of $\cos$ in its interior, so it hits some values twice.
- So if $k\pi<\alpha<(k+1)\pi$, then $\boxed{D_\alpha=[k\pi,(k+1)\pi]}$ with $k=\lfloor\alpha/\pi\rfloor$.
  (If $\alpha$ is a multiple of $\pi$ there are two longest intervals, so $D_\alpha$ isn't well defined. That case doesn't come up here.)
- On every such interval $\cos$ takes all of $[-1,1]$, so every $g_\alpha$ has **domain $[-1,1]$** and **range $D_\alpha$**.
- **$k$ even:** $\cos$ is decreasing on $[k\pi,(k+1)\pi]$ (like on $[0,\pi]$), and
  $$g_\alpha(x)=k\pi+\arccos x.$$
- **$k$ odd:** $\cos$ is increasing there (like on $[-\pi,0]$), and
  $$g_\alpha(x)=(k+1)\pi-\arccos x.$$

Check for $k$ odd: if $\theta=\arccos x\in[0,\pi]$ then $(k+1)\pi-\theta\in[k\pi,(k+1)\pi]$, and since $k+1$ is even, $\cos\big((k+1)\pi-\theta\big)=\cos\theta=x$. ✓

## (a) $D_\alpha$, domain, range, graph for $\alpha\in\{-2,7,137\}$

| $\alpha$ | $k$ | $D_\alpha$ | $g_\alpha(x)$ | domain | range | shape |
|---|---|---|---|---|---|---|
| $-2$ | $-1$ | $[-\pi,0]$ | $-\arccos x$ | $[-1,1]$ | $[-\pi,0]$ | increasing, from $(-1,-\pi)$ to $(1,0)$ |
| $7$ | $2$ | $[2\pi,3\pi]$ | $2\pi+\arccos x$ | $[-1,1]$ | $[2\pi,3\pi]$ | decreasing, from $(-1,3\pi)$ to $(1,2\pi)$ |
| $137$ | $43$ | $[43\pi,44\pi]$ | $44\pi-\arccos x$ | $[-1,1]$ | $[43\pi,44\pi]$ | increasing, from $(-1,43\pi)$ to $(1,44\pi)$ |

($43\pi\approx135.09<137<138.23\approx44\pi$.)

**Explanation for $\alpha=-2$.** $-\pi<-2<0$. On $[-\pi,0]$, $\cos$ is strictly increasing (its derivative $-\sin x\ge0$ there, zero only at the endpoints), so it is injective. Any longer interval containing $-2$ includes points just past $-\pi$ or just past $0$. Since $\cos$ has a min at $-\pi$ and a max at $0$, values near those points repeat (e.g. $\cos(-\pi-t)=\cos(-\pi+t)$), so injectivity fails. Hence $D_{-2}=[-\pi,0]$.

**Graphs.** Each $g_\alpha$ is the graph of $\arccos$ reflected and/or shifted vertically:
- $g_{-2}$: $\arccos$ flipped upside down ($y\mapsto-y$).
- $g_7$: $\arccos$ shifted up by $2\pi$.
- $g_{137}$: $\arccos$ flipped, then shifted up by $44\pi$.

All have vertical tangents at $x=\pm1$.

## (b) $g_\alpha(f(137))$ and $f(g_\alpha(137))$

**$g_\alpha(\cos137)$** is the unique angle **in $D_\alpha$** with the same cosine as $137$. First reduce:
$$44\pi-137\approx1.2301\in[0,\pi],\qquad \cos(44\pi-137)=\cos(137)\ \Rightarrow\ \arccos(\cos137)=44\pi-137.$$

| $\alpha$ | $g_\alpha(f(137))$ | check |
|---|---|---|
| $-2$ | $-(44\pi-137)=137-44\pi\approx-1.230$ | in $[-\pi,0]$ ✓ |
| $7$ | $2\pi+(44\pi-137)=46\pi-137\approx7.513$ | in $[2\pi,3\pi]$ ✓ |
| $137$ | $137$ | $137\in D_{137}$, so $g_{137}(f_{137}(137))=137$ ✓ |

**$f(g_\alpha(137))$ is undefined for all three:** $137\notin[-1,1]$, the domain of $g_\alpha$.

> [!important] Same lesson as arcsin/arccos
> $f(g_\alpha(x))=x$ for every $x$ in the domain of $g_\alpha$; $g_\alpha(f(x))=x$ **only** for $x\in D_\alpha$. Otherwise you get the angle in $D_\alpha$ with the same cosine.

## (c) $g_\alpha'(x)$

Two ways, same answer, valid for $x\in(-1,1)$ (no derivative at $\pm1$).

**Using the formulas** and $(\arccos x)'=-\frac1{\sqrt{1-x^2}}$:
$$g_{-2}'(x)=\frac1{\sqrt{1-x^2}},\qquad g_7'(x)=-\frac1{\sqrt{1-x^2}},\qquad g_{137}'(x)=\frac1{\sqrt{1-x^2}}.$$

**Directly (implicit differentiation, the way the course derives arccos').** $\cos(g_\alpha(x))=x$, so
$$-\sin(g_\alpha(x))\,g_\alpha'(x)=1\implies g_\alpha'(x)=-\frac1{\sin(g_\alpha(x))}.$$
Now $\sin^2=1-\cos^2=1-x^2$, and the **sign of $\sin$ on $D_\alpha$** decides the root:
- $D_{-2}=[-\pi,0]$: $\sin<0$ inside, so $\sin(g_{-2}(x))=-\sqrt{1-x^2}$ and $g_{-2}'=+\frac1{\sqrt{1-x^2}}$.
- $D_7=[2\pi,3\pi]$: $\sin>0$ inside, so $g_7'=-\frac1{\sqrt{1-x^2}}$.
- $D_{137}=[43\pi,44\pi]$: $43$ odd, $\sin<0$ inside, so $g_{137}'=+\frac1{\sqrt{1-x^2}}$.

> [!tip] Sanity check
> Increasing $g_\alpha$ ⇔ positive derivative. That matches the shapes in (a).

## Follow-up (not submitted): a two-piece domain

$D=\left[0,\frac\pi2\right)\cup\left[\pi,\frac{3\pi}2\right]$. $\cos$ maps $\left[0,\frac\pi2\right)$ onto $(0,1]$ and $\left[\pi,\frac{3\pi}2\right]$ onto $[-1,0]$. These don't overlap, so the restriction is injective.

**(i)** $g$ has domain $[-1,1]$ and range $D$:
$$g(x)=\begin{cases}\arccos x & 0<x\le1\\ 2\pi-\arccos x & -1\le x\le0\end{cases}$$
(For $x\le0$, $\arccos x\in\left[\frac\pi2,\pi\right]$, so $2\pi-\arccos x\in\left[\pi,\frac{3\pi}2\right]$ and has the same cosine.) The graph has two pieces: a jump at $x=0$, from $g(0)=\frac{3\pi}2$ to values near $\frac\pi2$ just to the right.

**(ii)**
- $g\big(f(\frac\pi4)\big)=\frac\pi4$ (since $\frac\pi4\in D$).
- $g\big(f(\frac{3\pi}4)\big)=g\big(-\frac{\sqrt2}2\big)=2\pi-\frac{3\pi}4=\frac{5\pi}4$.
- $g(f(137))$: $\cos137=\cos(44\pi-137)$ with $44\pi-137\approx1.23\in\left(0,\frac\pi2\right)$, so $\cos137>0$ and $g(f(137))=44\pi-137$.

**(iii)** $g'(x)=-\frac1{\sqrt{1-x^2}}$ on $(0,1)$ and $g'(x)=+\frac1{\sqrt{1-x^2}}$ on $(-1,0)$. $g$ is not continuous at $0$, so it is not differentiable there.
