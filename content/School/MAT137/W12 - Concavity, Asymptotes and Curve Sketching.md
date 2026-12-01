---
course: MAT137
topic: concavity, asymptotes and curve sketching
date: 2026-11-30
tags:
  - MAT137
  - concavity
  - asymptotes
  - curve-sketching
  - derivatives
prereq:
  - "[[W07 - Reading the Graph of f from f'|Reading the Graph of f from f']]"
  - "[[W09 - Local Extrema and Critical Points|Local Extrema and Critical Points]]"
  - "[[W10 - Rolle's Theorem and the Mean Value Theorem|Rolle's Theorem and the Mean Value Theorem]]"
week: W12
---

# Concavity, Asymptotes and Curve Sketching

Related: [[W07 - Reading the Graph of f from f'|Reading the Graph of f from f']] · [[W09 - Local Extrema and Critical Points|Local Extrema and Critical Points]] · [[W11 - L'Hôpital's Rule and Indeterminate Forms|L'Hôpital's Rule and Indeterminate Forms]] · [[W11 - Applied Optimization|Applied Optimization]]

> [!info] Source
> Week 12 part of the slides (`mat137-f26-slides-w11-12.pdf`) and videos 6.13–6.18 on Playlist 6. The slides list the problems; the worked solutions below are written out step by step from the derivatives the slides give.

## Concavity and inflection points

| Idea | Meaning |
|---|---|
| $f$ **concave up** on $I$ | for any $a<b$ in $I$, the graph of $f$ on $(a,b)$ lies **below** the secant line through $(a,f(a))$ and $(b,f(b))$ |
| $f$ **concave down** on $I$ | the graph lies **above** every such secant line |
| **inflection point** (IP) at $c$ | $f$ is continuous at $c$ and the concavity **changes** at $c$ (up on one side, down on the other) |

> [!question] Check the exact wording
> The slides only ask questions about these terms; the precise definitions are in videos 6.13–6.14. The table uses the standard secant-line definition. Check it against the video (strict vs. non-strict inequality) and against [[W00 - 137 Course Definitions and Proof Structures|137 Course Definitions and Proof Structures]] before you quote it on the exam.

### The derivative tests

For $f$ differentiable on an open interval $D$:

$$f \text{ concave up on } D \iff f' \text{ increasing on } D.$$

If $f$ is twice differentiable:

$$\forall x\in D,\ f''(x)>0 \implies f \text{ concave up on } D,\qquad \forall x\in D,\ f''(x)<0 \implies f \text{ concave down on } D.$$

> [!warning] The converses are false
> - Concave up does **not** force $f''>0$: $f(x)=x^4$ is concave up on $\mathbb R$ but $f''(0)=0$.
> - $f''(c)=0$ does **not** give an inflection point: again $x^4$ at $c=0$ (concave up on both sides).
> - An IP does **not** force $f''(c)=0$; $f''(c)$ may not exist. Example: $f(x)=x|x|$ is differentiable, concave down on $(-\infty,0)$, concave up on $(0,\infty)$, but $f''(0)$ does not exist. What *is* true: if $f$ has an IP at $c$ **and** $f''(c)$ exists, then $f''(c)=0$.

So the candidates for inflection points are the points where $f''=0$ **or** $f''$ does not exist. Check the sign of $f''$ on both sides of each one.

### Constructing examples (slide problems)

**Concave up on $(0,\infty)$, continuous, with $\lim_{x\to\infty}f(x)=-\infty$.** Take $f(x)=-\ln x$: $f''(x)=\frac1{x^2}>0$, and $-\ln x\to-\infty$. ($f(x)=-\sqrt x$ also works.) Concave up does not mean "eventually goes up".

**$g$ continuous on $\mathbb R$ with a local min *and* an IP at $0$.**
$$g(x)=\begin{cases}x^2 & x<0\\ \sqrt x & x\ge0\end{cases}$$
$g(x)\ge0=g(0)$, so local (even global) min at $0$; concave up on $(-\infty,0)$, concave down on $(0,\infty)$, continuous at $0$. So an IP at $0$ (under the definition above, which does not need $g'(0)$ to exist).

## Asymptotes

| Type | Condition |
|---|---|
| vertical $x=a$ | $\lim_{x\to a^+}f(x)=\pm\infty$ or $\lim_{x\to a^-}f(x)=\pm\infty$ |
| horizontal $y=L$ | $\lim_{x\to\infty}f(x)=L$ or $\lim_{x\to-\infty}f(x)=L$ |
| oblique $y=mx+b$ | $\lim_{x\to\infty}\big(f(x)-(mx+b)\big)=0$ (or as $x\to-\infty$) |

To find an oblique asymptote: $m=\lim\frac{f(x)}x$, then $b=\lim\big(f(x)-mx\big)$. Check $+\infty$ and $-\infty$ **separately**; they can differ.

> [!tip] $\sqrt{x^2}=|x|$
> For $x\to-\infty$, $\sqrt{x^2+\dots}=|x|\sqrt{1+\dots}=-x\sqrt{1+\dots}$. Forgetting the minus sign is the classic mistake.

## Curve-sketching checklist

1. Domain (and symmetry: even/odd).
2. Asymptotes: vertical (edges of the domain), horizontal/oblique (limits at $\pm\infty$).
3. $f'$: sign chart → increasing/decreasing, local extrema.
4. $f''$: sign chart → concavity, inflection points.
5. Plot key points, then sketch using **only** this information.

## Worked examples

### 1. $f(x)=xe^{-x^2/2}$
Domain $\mathbb R$; $f$ is odd.

**Monotonicity.** $f'(x)=e^{-x^2/2}+x\cdot(-x)e^{-x^2/2}=(1-x^2)e^{-x^2/2}$.
Since $e^{-x^2/2}>0$, the sign is the sign of $1-x^2$:

| interval | $(-\infty,-1)$ | $(-1,1)$ | $(1,\infty)$ |
|---|---|---|---|
| $f'$ | $-$ | $+$ | $-$ |
| $f$ | decreasing | increasing | decreasing |

Local min at $x=-1$: $f(-1)=-e^{-1/2}$. Local max at $x=1$: $f(1)=e^{-1/2}$.

**Concavity.**
$$f''(x)=-2xe^{-x^2/2}+(1-x^2)(-x)e^{-x^2/2}=x(x^2-3)e^{-x^2/2}.$$

| interval | $(-\infty,-\sqrt3)$ | $(-\sqrt3,0)$ | $(0,\sqrt3)$ | $(\sqrt3,\infty)$ |
|---|---|---|---|---|
| $f''$ | $-$ | $+$ | $-$ | $+$ |
| $f$ | concave down | concave up | concave down | concave up |

Inflection points at $x=-\sqrt3,\ 0,\ \sqrt3$ (values $-\sqrt3e^{-3/2},\ 0,\ \sqrt3e^{-3/2}$).

**Limits.** $\lim_{x\to\pm\infty}xe^{-x^2/2}=0$ (the Gaussian factor wins; e.g. write $\frac{x}{e^{x^2/2}}$ and use L'Hôpital). Horizontal asymptote $y=0$ both ways.

### 2. Unexpected asymptotes: $f(x)=x+\sqrt{x^2+x}$
Domain: $x^2+x\ge0\iff x\le-1$ or $x\ge0$.

**As $x\to\infty$:** $f\to\infty$. Try $m=2$:
$$f(x)-2x=\sqrt{x^2+x}-x=\frac{(x^2+x)-x^2}{\sqrt{x^2+x}+x}=\frac{x}{\sqrt{x^2+x}+x}=\frac{1}{\sqrt{1+\frac1x}+1}\to\frac12.$$
Oblique asymptote $\boxed{y=2x+\tfrac12}$.

**As $x\to-\infty$:** multiply by the conjugate:
$$f(x)=\frac{x^2-(x^2+x)}{x-\sqrt{x^2+x}}=\frac{-x}{x-\sqrt{x^2+x}}.$$
For $x<0$, $\sqrt{x^2+x}=-x\sqrt{1+\frac1x}$, so the denominator is $x\big(1+\sqrt{1+\frac1x}\big)$ and
$$f(x)=\frac{-1}{1+\sqrt{1+\frac1x}}\to-\frac12.$$
Horizontal asymptote $\boxed{y=-\tfrac12}$.

### 3. Fractional exponents: $h(x)=\dfrac{x^{2/3}}{(x-1)^{2/3}}$
Given (slides): $h'(x)=\dfrac{-2}{3x^{1/3}(x-1)^{5/3}}$, $h''(x)=\dfrac{2(6x-1)}{9x^{4/3}(x-1)^{8/3}}$. Domain $x\ne1$, and $h\ge0$.

**Asymptotes.** $x\to1^\pm$: numerator $\to1$, denominator $\to0^+$, so $h\to+\infty$: vertical asymptote $x=1$. As $x\to\pm\infty$: $h=\big(\frac{x}{x-1}\big)^{2/3}\to1$: horizontal asymptote $y=1$.

**Monotonicity.** Sign of $x^{1/3}$ = sign of $x$; sign of $(x-1)^{5/3}$ = sign of $x-1$.

| interval | $(-\infty,0)$ | $(0,1)$ | $(1,\infty)$ |
|---|---|---|---|
| $x^{1/3}(x-1)^{5/3}$ | $+$ | $-$ | $+$ |
| $h'$ | $-$ | $+$ | $-$ |
| $h$ | decreasing | increasing | decreasing |

$h'(0)$ does not exist, so $x=0$ is a critical point; it is a local (and global) min with $h(0)=0$. It is a **cusp**.

**Concavity.** The denominator of $h''$ is $>0$ on the domain (minus $x=0$), so the sign is the sign of $6x-1$: concave down on $(-\infty,0)$ and $(0,\frac16)$; concave up on $(\frac16,1)$ and $(1,\infty)$. IP at $x=\frac16$, where $h=\big(\frac{1/6}{-5/6}\big)^{2/3}=5^{-2/3}$. Not an IP at $0$ (concave down on both sides).

### 4. Lots of asymptotes: $f(x)=\dfrac{x-1}{\sqrt{4x^2-1}}$
Given: $f'(x)=\dfrac{4x-1}{(4x^2-1)^{3/2}}$, $f''(x)=-\dfrac{4(8x^2-3x+1)}{(4x^2-1)^{5/2}}$.

1. **Domain:** $4x^2-1>0\iff|x|>\frac12$.
2. **Asymptotes (four):**
   - $x\to\frac12^+$: top $\to-\frac12$, bottom $\to0^+$, so $f\to-\infty$. Vertical $x=\frac12$.
   - $x\to-\frac12^-$: top $\to-\frac32$, bottom $\to0^+$, so $f\to-\infty$. Vertical $x=-\frac12$.
   - $x\to\infty$: $\sqrt{4x^2-1}=|x|\sqrt{4-\frac1{x^2}}$, so $f\to\frac12$. Horizontal $y=\frac12$.
   - $x\to-\infty$: $|x|=-x$, so $f\to-\frac12$. Horizontal $y=-\frac12$.
3. **Monotonicity:** denominator $>0$, sign of $4x-1$. On $(-\infty,-\frac12)$: $f'<0$, decreasing. On $(\frac12,\infty)$: $f'>0$, increasing. ($x=\frac14$ is not in the domain, so no critical points.)
4. **Concavity:** $8x^2-3x+1$ has discriminant $9-32<0$, so it is always $>0$; hence $f''<0$ and $f$ is concave down on both pieces. No IPs.

### 5. A tricky one: $f(x)=xe^{1/x}$
Given: $f'(x)=\frac{x-1}{x}e^{1/x}$, $f''(x)=\frac{e^{1/x}}{x^3}$. Domain $x\ne0$.

1. **$x\to\pm\infty$:** $f\to\pm\infty$, and with $t=\frac1x\to0$:
   $$f(x)-x=x\big(e^{1/x}-1\big)=\frac{e^t-1}{t}\to1.$$
   Oblique asymptote $\boxed{y=x+1}$ in **both** directions.
2. **$x\to0^+$:** $t=\frac1x\to\infty$ and $f=\frac{e^t}{t}\to\infty$: vertical asymptote $x=0$ (from the right).
   **$x\to0^-$:** $e^{1/x}\to0$ and $x\to0$, so $f\to0$: no asymptote on that side, the graph runs into the origin (which is not on the graph).
3. **Monotonicity:** sign of $\frac{x-1}{x}$: increasing on $(-\infty,0)$, decreasing on $(0,1)$, increasing on $(1,\infty)$. Local min $f(1)=e$.
4. **Concavity:** sign of $x^3$: concave down on $(-\infty,0)$, concave up on $(0,\infty)$. No IP ($0$ is not in the domain).

> [!warning] Sketch with only what you computed
> The slides say "with this (and only this) information". Don't plot points from a calculator; every feature of your sketch should come from a limit or a sign chart.
