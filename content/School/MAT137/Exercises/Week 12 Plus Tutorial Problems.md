---
course: MAT137
topic: week 12+ tutorial, L'Hôpital's rule, curve sketching
date: 2026-12-07
tags:
  - MAT137
  - exercises
  - lhopital
  - curve-sketching
prereq:
  - "[[W11 - L'Hôpital's Rule and Indeterminate Forms|L'Hôpital's Rule and Indeterminate Forms]]"
  - "[[W12 - Concavity, Asymptotes and Curve Sketching|Concavity, Asymptotes and Curve Sketching]]"
week: W12
---

# Week 12+ Tutorial Problems

Concept notes: [[W11 - L'Hôpital's Rule and Indeterminate Forms|L'Hôpital's Rule and Indeterminate Forms]] · [[W12 - Concavity, Asymptotes and Curve Sketching|Concavity, Asymptotes and Curve Sketching]]

> [!tip] How to use
> Try each question first. Solutions are folded; click the callout to open. The official solutions were still locked on Quercus on Dec 7, so the ones here are worked out separately (each limit was also checked numerically). Compare with the official ones once they open.

## Q1. Limits: some need L'Hôpital, some don't

**(a)** $\displaystyle\lim_{x\to0}\frac{\tan(3x)}{\ln(1+2x)}$

> [!success]- Solution
> Form $\frac00$. L'Hôpital:
> $$\lim_{x\to0}\frac{3\sec^2(3x)}{\frac{2}{1+2x}}=\frac32$$

**(b)** $\displaystyle\lim_{h\to2}\frac{h^3-5h^2+3h+6}{h^3-h^2-3h+2}$

> [!success]- Solution
> At $h=2$: top $8-20+6+6=0$, bottom $8-4-6+2=0$. Form $\frac00$:
> $$\lim_{h\to2}\frac{3h^2-10h+3}{3h^2-2h-3}=\frac{12-20+3}{12-4-3}=\frac{-5}{5}=-1$$

**(c)** $\displaystyle\lim_{x\to0}\frac{1-\cos(3x)}{x\ln(1+x)}$

> [!success]- Solution
> Split off a limit you know, then use L'Hôpital:
> $$\frac{1-\cos(3x)}{x\ln(1+x)}=\frac{1-\cos(3x)}{x^2}\cdot\frac{x}{\ln(1+x)}$$
> $\displaystyle\lim_{x\to0}\frac{1-\cos(3x)}{x^2}=\lim_{x\to0}\frac{3\sin(3x)}{2x}=\frac92$ and $\displaystyle\lim_{x\to0}\frac{x}{\ln(1+x)}=\lim_{x\to0}(1+x)=1$. Answer: $\dfrac92$.

**(d)** $\displaystyle\lim_{x\to\infty}(x^7-5x^3+2)e^{-x}$

> [!success]- Solution
> Form $\infty\cdot0$. Write $\dfrac{x^7-5x^3+2}{e^x}$ (form $\frac\infty\infty$). Each L'Hôpital step lowers the degree by one and leaves $e^x$ alone; after 7 steps it is $\dfrac{7!}{e^x}\to0$. Answer: $0$.

**(e)** $\displaystyle\lim_{x\to1}\frac{(x-1)\sin x}{e^x\cos x}$

> [!success]- Solution
> **Not** indeterminate: top $\to0$, bottom $\to e\cos1\ne0$. By continuity the limit is $0$. L'Hôpital doesn't apply.

**(f)** $\displaystyle\lim_{x\to0}\frac{\sqrt{x+1}-1}{x}$

> [!success]- Solution
> Conjugate, no L'Hôpital needed:
> $$\frac{(x+1)-1}{x(\sqrt{x+1}+1)}=\frac{1}{\sqrt{x+1}+1}\to\frac12$$

**(g)** $\displaystyle\lim_{x\to\infty}x\tan\frac3x$

> [!success]- Solution
> Form $\infty\cdot0$. Let $t=\frac1x\to0^+$:
> $$\lim_{t\to0^+}\frac{\tan(3t)}{t}=\lim_{t\to0^+}3\sec^2(3t)=3$$

**(h)** $\displaystyle\lim_{x\to0}\left(\frac{1}{x\sin x}-\frac{1}{x\tan x}\right)$

> [!success]- Solution
> Combine first:
> $$\frac{1}{x\sin x}-\frac{\cos x}{x\sin x}=\frac{1-\cos x}{x\sin x}$$
> Form $\frac00$. L'Hôpital twice:
> $$\lim_{x\to0}\frac{\sin x}{\sin x+x\cos x}=\lim_{x\to0}\frac{\cos x}{2\cos x-x\sin x}=\frac12$$

**(i)** $\displaystyle\lim_{x\to\infty}\frac{\sqrt{x^4+5x^3}-x^2}{x}$

> [!success]- Solution
> Conjugate:
> $$\frac{5x^3}{x\left(\sqrt{x^4+5x^3}+x^2\right)}=\frac{5x^2}{x^2\left(\sqrt{1+\frac5x}+1\right)}\to\frac52$$

**(j)** $\displaystyle\lim_{x\to\infty}\frac{\sin x}{x}$

> [!success]- Solution
> $-\frac1x\le\frac{\sin x}x\le\frac1x$ for $x>0$, so the limit is $0$ by the Squeeze Theorem. L'Hôpital doesn't help: $\frac{\cos x}{1}$ has no limit.

## Q2. Exponential forms

For each one, take $\ln$, find the limit $L$ of the exponent part, then the answer is $e^L$.

**(a)** $\displaystyle\lim_{x\to0}(\cos x)^{1/x^2}$

> [!success]- Solution
> Form $1^\infty$.
> $$\lim_{x\to0}\frac{\ln\cos x}{x^2}=\lim_{x\to0}\frac{-\tan x}{2x}=\lim_{x\to0}\frac{-\sec^2x}{2}=-\frac12\implies e^{-1/2}$$

**(b)** $\displaystyle\lim_{x\to\infty}x^{\frac{\ln2}{1+\ln x}}$

> [!success]- Solution
> Form $\infty^0$.
> $$\frac{\ln2\cdot\ln x}{1+\ln x}=\frac{\ln2}{\frac{1}{\ln x}+1}\to\ln2\implies e^{\ln2}=2$$

**(c)** $\displaystyle\lim_{x\to0^+}x^{\sqrt x}$

> [!success]- Solution
> Form $0^0$.
> $$\lim_{x\to0^+}\sqrt x\ln x=\lim_{x\to0^+}\frac{\ln x}{x^{-1/2}}=\lim_{x\to0^+}\frac{\frac1x}{-\frac12x^{-3/2}}=\lim_{x\to0^+}-2\sqrt x=0\implies e^0=1$$

**(d)** $\displaystyle\lim_{x\to1}(2-x)^{\tan(\pi x/2)}$

> [!success]- Solution
> The base $\to1$ and the exponent $\to\pm\infty$.
> $$\lim_{x\to1}\frac{\ln(2-x)}{\cot\left(\frac{\pi x}2\right)}=\lim_{x\to1}\frac{\frac{-1}{2-x}}{-\frac\pi2\csc^2\left(\frac{\pi x}2\right)}=\frac{-1}{-\frac\pi2}=\frac2\pi\implies e^{2/\pi}$$

## Q3. Curve sketching

Sketch each one. Look for: domain and axis intersections; even/odd; increasing/decreasing and critical points; concavity and inflection points; behaviour at $\pm\infty$ and **all** asymptotes (including where the graph crosses them); special points such as endpoints, corners, cusps and vertical tangents.

1. $f(x)=x^6(x+3)^3$
2. $f(x)=\dfrac{2x^2}{x^2-1}$
3. $f(x)=x\sqrt{4-x^2}$
4. $f(x)=\dfrac{e^x}{e^x+1}$
5. $f(x)=\dfrac{\sin x}{1+2\cos x}$
6. $f(x)=\ln(1-\ln x)$

> [!warning] No solutions here, on purpose
> The tutorial sheet says these have no posted solutions, because the value is in working out the graph yourself. Don't look them up on Desmos first.
