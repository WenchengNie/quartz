---
course: MAT137
topic: inverse trig
date: 2026-12-01
tags:
  - MAT137
  - inverse-trig
  - derivatives
prereq:
  - "[[W08 - Inverse Functions|Inverse Functions]]"
  - "[[W07 - Trigonometric Derivatives|Trigonometric Derivatives]]"
  - "[[W09 - Inverse Trig - arctan|Inverse Trig - arctan]]"
week: W09
---

# Inverse Trig: arcsin, arccos, arcsec (and friends)

Related: [[W09 - Inverse Trig - arctan|Inverse Trig - arctan]] · [[W08 - Inverse Functions|Inverse Functions]] · [[W07 - Trigonometric Derivatives|Trigonometric Derivatives]] · [[2SA4 - Other Inverses of Cosine]]

> [!info] Source
> Videos 4.12–4.14 (Playlist 4) and the Week 11 tutorial + solutions (`mat137-f26-tutorial-week11-sol.pdf`).

## The idea

None of the trig functions is injective, so none has an inverse. We **restrict** each one to an interval where it is injective and has the same range, then invert that restriction. The chosen interval becomes the **range** of the inverse function.

## Definitions

| Function | Inverse of the restriction of… | Domain | Range |
|---|---|---|---|
| $\arcsin$ | $\sin x$ to $\left[-\frac\pi2,\frac\pi2\right]$ | $[-1,1]$ | $\left[-\frac\pi2,\frac\pi2\right]$ |
| $\arccos$ | $\cos x$ to $[0,\pi]$ | $[-1,1]$ | $[0,\pi]$ |
| $\arctan$ | $\tan x$ to $\left(-\frac\pi2,\frac\pi2\right)$ | $\mathbb R$ | $\left(-\frac\pi2,\frac\pi2\right)$ |
| $\operatorname{arcsec}$ | $\sec x$ to $\left[0,\frac\pi2\right)\cup\left(\frac\pi2,\pi\right]$ | $(-\infty,-1]\cup[1,\infty)$ | $\left[0,\frac\pi2\right)\cup\left(\frac\pi2,\pi\right]$ |
| $\operatorname{arccsc}$ | $\csc x$ to $\left[-\frac\pi2,0\right)\cup\left(0,\frac\pi2\right]$ | $(-\infty,-1]\cup[1,\infty)$ | $\left[-\frac\pi2,0\right)\cup\left(0,\frac\pi2\right]$ |
| $\operatorname{arccot}$ | $\cot x$ to $(0,\pi)$ | $\mathbb R$ | $(0,\pi)$ |

> [!important] Know arcsin, arccos and arctan by heart
> The tutorial says so explicitly. In words, for arcsin:
> $$\arcsin y=x\iff\begin{cases}x\in\left[-\frac\pi2,\frac\pi2\right]\\[2pt]\sin x=y\end{cases}$$
> and for arccos:
> $$\arccos y=x\iff\begin{cases}x\in[0,\pi]\\[2pt]\cos x=y\end{cases}$$

## Compositions: one direction always works

$$\sin(\arcsin x)=x\ \text{ for all } x\in[-1,1],\qquad \arcsin(\sin x)=x\ \text{ only for } x\in\left[-\tfrac\pi2,\tfrac\pi2\right].$$

Same pattern for every pair: "trig of arc-trig" is the identity on the arc function's domain; "arc-trig of trig" is the identity **only on the restricted interval**.

**Tutorial examples** (all three answers differ):
- $\arccos(\cos2)=2$, because $2\in[0,\pi]$.
- $\arctan(\tan2)=2-\pi$: $\tan$ has period $\pi$ and $2-\pi\in\left(-\frac\pi2,\frac\pi2\right)$.
- $\arcsin(\sin2)=\pi-2$: $\sin2=\sin(\pi-2)$ and $\pi-2\in\left[-\frac\pi2,\frac\pi2\right]$.

> [!tip] Method for $\operatorname{arc}(\text{trig}(a))$
> Find the angle **in the restricted interval** with the same trig value as $a$. Use periodicity and symmetry: $\sin(\pi-a)=\sin a$, $\cos(-a)=\cos a$, $\cos(2\pi-a)=\cos a$, $\tan(a-\pi)=\tan a$.

**Graphs (tutorial Q2):** $\sin(\arcsin x)$ and $\tan(\arctan x)$ are pieces of the line $y=x$ (on $[-1,1]$ and on $\mathbb R$). $\arcsin(\sin x)$ is a zigzag between $\pm\frac\pi2$ (slope $+1$ on $\left[-\frac\pi2,\frac\pi2\right]$, slope $-1$ on $\left[\frac\pi2,\frac{3\pi}2\right]$, repeating). $\arctan(\tan x)$ is a sawtooth: slope $1$ on each $\left(k\pi-\frac\pi2,k\pi+\frac\pi2\right)$, undefined at $\frac\pi2+k\pi$.

## Algebraic formulas (tutorial Q3)

Draw a right triangle **and** check signs using the range of the arc function.

| Expression | Formula | Valid for |
|---|---|---|
| $\arccos(\sin x)$ | $\frac\pi2-x$ | $x\in\left[-\frac\pi2,\frac\pi2\right]$ |
| $\sec(\arccos x)$ | $\frac1x$ | $x\in[-1,0)\cup(0,1]$ |
| $\sin(\arccos x)$ | $\sqrt{1-x^2}$ | $x\in[-1,1]$ |
| $\sin(\arctan x)$ | $\dfrac{x}{\sqrt{1+x^2}}$ | $x\in\mathbb R$ |
| $\cot(\operatorname{arcsec}x)$ | $\dfrac1{\sqrt{x^2-1}}$ for $x>1$, $\ -\dfrac1{\sqrt{x^2-1}}$ for $x<-1$ | $\lvert x\rvert>1$ |

Why $\sin(\arccos x)=+\sqrt{1-x^2}$: let $\theta=\arccos x\in[0,\pi]$. Then $\sin^2\theta=1-\cos^2\theta=1-x^2$, and $\sin\theta\ge0$ on $[0,\pi]$, so take the positive root.

**True or false (tutorial Q4):**
- $\operatorname{arccsc}x=\dfrac1{\arcsin x}$: **false** (at $x=1$: LHS $=\frac\pi2$, RHS $=\frac2\pi$).
- $\operatorname{arccsc}x=\arcsin\frac1x$: **true** for $\lvert x\rvert\ge1$. If $\operatorname{arccsc}x=y$ then $\csc y=x$, so $\sin y=\frac1x$, so $\arcsin\frac1x=y$. Likewise $\operatorname{arcsec}x=\arccos\frac1x$.

## Derivatives

$$\boxed{\frac{d}{dx}\arcsin x=\frac1{\sqrt{1-x^2}}}\qquad\boxed{\frac{d}{dx}\arccos x=-\frac1{\sqrt{1-x^2}}}\qquad(-1<x<1)$$

$$\boxed{\frac{d}{dx}\operatorname{arcsec}x=\frac1{\lvert x\rvert\sqrt{x^2-1}}}\qquad(\lvert x\rvert>1)$$

(And $\frac{d}{dx}\arctan x=\frac1{1+x^2}$, see [[W09 - Inverse Trig - arctan|Inverse Trig - arctan]].) None of arcsin, arccos, arcsec is differentiable at $x=\pm1$: the graphs have vertical tangents there.

### Proof for arcsin (Video 4.13 method)
For $x\in(-1,1)$, $\sin(\arcsin x)=x$. Differentiate with the chain rule:
$$\cos(\arcsin x)\cdot(\arcsin x)'=1.$$
Let $\theta=\arcsin x\in\left(-\frac\pi2,\frac\pi2\right)$. There $\cos\theta>0$, so $\cos\theta=+\sqrt{1-\sin^2\theta}=\sqrt{1-x^2}$. Hence $(\arcsin x)'=\dfrac1{\sqrt{1-x^2}}$. ∎

### Proof for arccos
Same method: $\cos(\arccos x)=x\Rightarrow-\sin(\arccos x)\cdot(\arccos x)'=1$. With $\theta=\arccos x\in(0,\pi)$, $\sin\theta>0$, so $\sin\theta=\sqrt{1-x^2}$ and $(\arccos x)'=-\dfrac1{\sqrt{1-x^2}}$. ∎

### ⭐ Proof for arcsec: where does $\lvert x\rvert$ come from? (tutorial Q5)

**Way 1, via $\operatorname{arcsec}x=\arccos\frac1x$:**
$$\frac{d}{dx}\arccos\frac1x=-\frac1{\sqrt{1-\frac1{x^2}}}\cdot\left(-\frac1{x^2}\right)=\frac1{x^2\sqrt{\frac{x^2-1}{x^2}}}=\frac1{x^2\cdot\frac{\sqrt{x^2-1}}{\lvert x\rvert}}=\frac1{\lvert x\rvert\sqrt{x^2-1}},$$
using $x^2=\lvert x\rvert^2$ and $\sqrt{x^2}=\lvert x\rvert$.

**Way 2, differentiate $\sec(\operatorname{arcsec}x)=x$:**
$$\sec(\operatorname{arcsec}x)\tan(\operatorname{arcsec}x)\cdot(\operatorname{arcsec}x)'=1\implies(\operatorname{arcsec}x)'=\frac1{x\tan(\operatorname{arcsec}x)}.$$
From $\tan^2=\sec^2-1$: $\tan(\operatorname{arcsec}x)=\pm\sqrt{x^2-1}$. The sign:
- $x\ge1$: $\operatorname{arcsec}x\in\left[0,\frac\pi2\right)$, $\tan\ge0$, take $+\sqrt{x^2-1}$.
- $x\le-1$: $\operatorname{arcsec}x\in\left(\frac\pi2,\pi\right]$, $\tan\le0$, take $-\sqrt{x^2-1}$.

So $x\tan(\operatorname{arcsec}x)=\lvert x\rvert\sqrt{x^2-1}$ in both cases. ∎

> [!warning] Sign traps
> Every "$\pm\sqrt{\ }$" must be resolved using the **range** of the arc function. That is the whole point of the absolute value in the arcsec derivative.

## Practice
- [[MAT137 Final Exam Problem Set]] Part B (Week 11 tutorial).
- [[2SA4 - Other Inverses of Cosine]]: what happens if you restrict $\cos$ to a different interval.
