---
course: MAT137
type: test-prep
test: Final Exam
date: 2026-12-13
tags: [mat137, final, problem-set]
---
# MAT137 Final Exam — Problem Set

Study mash for the final. Format and coverage are on [[MAT137 Final Exam Study Guide]] (everything in the course except induction). ⭐ = do these first.

- [ ] Part A: Week 11 lecture problems (optimization, L'Hôpital)
- [ ] Part B: Week 11 tutorial (inverse trig)
- [ ] Part C: Week 12 tutorial (MVT and optimization)
- [ ] Part D: Extra exam review problems (Quercus)
- [ ] Part E: Exam Jam slides (Fall 2025)
- [ ] Past finals and tests (PDF)

---

## Part A: Week 11 lecture problems

Full worked solutions are in [[W11 - Applied Optimization|Applied Optimization]] and [[W11 - L'Hôpital's Rule and Indeterminate Forms|L'Hôpital's Rule and Indeterminate Forms]]; try them first here.

### A1. The farmer
300 m of fencing, a rectangle split down the middle into two equal pens. Largest total area?

> [!success]- Solution
> Side used 3 times $x$, other side $y$: $3x+2y=300$, $A=\frac{x(300-3x)}2$ on $[0,100]$. $A'=150-3x=0\iff x=50$; $A(0)=A(100)=0$. Max area $\boxed{3750\text{ m}^2}$.

### A2. Closest point
Point on $y^2=2x$ closest to $(1,4)$.

> [!success]- Solution
> $D(y)=(\frac{y^2}2-1)^2+(y-4)^2$, $D'(y)=y^3-8$, negative for $y<2$ and positive for $y>2$. Point $\boxed{(2,2)}$.

### A3. Airplane
Fuel cost per hour $\propto v^2$, $\$1200$/h at $600$ km/h; an $\$8$M inspection every $5000$ h. Speed minimizing cost per km?

> [!success]- Solution
> $C(v)=\frac v{300}+\frac{1600}v$, $C'(v)=0\iff v^2=480000$. $\boxed{v=400\sqrt3\approx693\text{ km/h}}$ (sign of $C'$ confirms a global min).

### ⭐ A4. Which are indeterminate?
$\frac00,\ \frac0\infty,\ \frac10,\ \frac\infty\infty,\ 1\cdot\infty,\ \infty\cdot\infty,\ 0\cdot\infty,\ 0^0,\ 1^\infty,\ \infty^0,\ 0^\infty,\ \infty^\infty$

> [!success]- Solution
> Indeterminate: $\frac00,\frac\infty\infty,0\cdot\infty,0^0,1^\infty,\infty^0$. The rest: $\frac0\infty\to0$; $\frac10$ has no finite limit; $1\cdot\infty$, $\infty\cdot\infty$, $\infty^\infty\to\infty$; $0^\infty\to0$ (base $\to0^+$).

### A5. Limits
(a) $\displaystyle\lim_{x\to2}\frac{x^2+2x-6}{x^2+3x-10}$ (b) $\displaystyle\lim_{x\to\infty}x^2\cos\frac2x$ (c) $\displaystyle\lim_{x\to1}(\ln x)\tan\frac{\pi x}2$ (d) $\displaystyle\lim_{x\to1}\Big[\frac2{x^2-1}-\frac1{x-1}\Big]$

> [!success]- Solution
> (a) Top $\to2$, bottom $\to0$: **not** indeterminate; one-sided limits are $\pm\infty$, so no limit. (b) $\infty\cdot1=\infty$, not indeterminate. (c) $\frac{\ln x}{\cot(\pi x/2)}$, L'H: $\boxed{-\frac2\pi}$. (d) Combine: $\frac{-(x-1)}{(x-1)(x+1)}\to\boxed{-\frac12}$.

### ⭐ A6. Exponential forms
(a) $\displaystyle\lim_{x\to\infty}\Big(\frac{x+2}{x-2}\Big)^{3x}$ (b) $\displaystyle\lim_{x\to0^+}x^x$ (c) $\displaystyle\lim_{x\to0}(1+2\sin3x)^{4\cot5x}$

> [!success]- Solution
> Take $\ln$ first. (a) $3x\ln\frac{x+2}{x-2}\to12$, answer $\boxed{e^{12}}$. (b) $x\ln x\to0$, answer $\boxed1$. (c) $\frac{4\ln(1+2\sin3x)}{\tan5x}\to\frac{24}5$, answer $\boxed{e^{24/5}}$.

### ⭐ A7. What's wrong?
"$\lim_{x\to\infty}\frac{x+\sin x}{x}\overset{L'H}=\lim(1+\cos x)$, which doesn't exist, so the original limit doesn't exist."

> [!success]- Solution
> L'Hôpital needs $\lim\frac{f'}{g'}$ to exist (or be $\pm\infty$). It doesn't, so the theorem gives no information. Actually $\frac{x+\sin x}x=1+\frac{\sin x}x\to\boxed1$.

---

## Part B: Week 11 tutorial (inverse trig)

### B1. Compute $\arccos(\cos2)$, $\arctan(\tan2)$, $\arcsin(\sin2)$.

> [!success]- Solution
> - $2\in[0,\pi]$, so $\arccos(\cos2)=\boxed2$.
> - $\tan$ has period $\pi$ and $2-\pi\in(-\frac\pi2,\frac\pi2)$, so $\arctan(\tan2)=\boxed{2-\pi}$.
> - $\sin2=\sin(\pi-2)$ and $\pi-2\in[-\frac\pi2,\frac\pi2]$, so $\arcsin(\sin2)=\boxed{\pi-2}$.

### B2. Algebraic formulas
(a) $\sin(\arccos x)$ (b) $\sin(\arctan x)$ (c) $\sec(\arccos x)$

> [!success]- Solution
> (a) $\theta=\arccos x\in[0,\pi]$ so $\sin\theta\ge0$: $\sqrt{1-x^2}$ for $x\in[-1,1]$.
> (b) $\theta\in(-\frac\pi2,\frac\pi2)$, $\cos\theta>0$, $\tan\theta=x$: $\frac{x}{\sqrt{1+x^2}}$ for all $x$.
> (c) $\frac1{\cos(\arccos x)}=\frac1x$ for $x\in[-1,1]$, $x\ne0$.

### B3. True or false: (a) $\operatorname{arccsc}x=\frac1{\arcsin x}$ (b) $\operatorname{arccsc}x=\arcsin\frac1x$

> [!success]- Solution
> (a) **False** (e.g. $x=1$: $\operatorname{arccsc}1=\frac\pi2$ but $\frac1{\arcsin1}=\frac2\pi$). (b) **True** for $|x|\ge1$: if $\theta=\arcsin\frac1x\in[-\frac\pi2,0)\cup(0,\frac\pi2]$ then $\csc\theta=x$, and that is the range used to define arccsc.

The remaining tutorial problems (arcsec derivative, Rolle/local-extrema true-false) have official solutions in `mat137-f26-tutorial-week11-sol.pdf`.

---

## Part C: Week 12 tutorial (MVT and optimization)

From `mat137-f26-tutorial-week12.pdf`. The official solutions file unlocks on Quercus on Wed 2 Dec; the solutions below are worked out here, so compare them with it once it's posted. Background: [[W10 - Rolle's Theorem and the Mean Value Theorem|Rolle's Theorem and the Mean Value Theorem]], [[W11 - Applied Optimization|Applied Optimization]], [[W12 - Concavity, Asymptotes and Curve Sketching|Concavity, Asymptotes and Curve Sketching]].

### ⭐ C1. Three intersections
$f$ is twice differentiable on $\mathbb R$ and its graph meets some straight line at three or more points. Prove $\exists c\in\mathbb R$ with $f''(c)=0$.

> [!success]- Solution
> Let the line be $y=mx+k$ and let $a<b<d$ be three intersection points. Define $g(x)=f(x)-(mx+k)$, twice differentiable on $\mathbb R$, with $g(a)=g(b)=g(d)=0$.
> - Rolle on $[a,b]$: $g$ is continuous on $[a,b]$, differentiable on $(a,b)$, $g(a)=g(b)$, so $\exists p\in(a,b)$ with $g'(p)=0$.
> - Rolle on $[b,d]$: likewise $\exists q\in(b,d)$ with $g'(q)=0$. Note $p<b<q$.
> - $g'$ is differentiable (so continuous) on $[p,q]$ and $g'(p)=g'(q)=0$. Rolle on $g'$: $\exists c\in(p,q)$ with $g''(c)=0$.
>
> Since $g''=f''$ (the line has second derivative $0$), $f''(c)=0$. $\blacksquare$

### C2. Strategy discussion
How do you find the global max/min of a continuous $f$ on an interval $I$ when $I$ is closed, open, or half-open?

> [!success]- Solution
> - **Closed $[a,b]$:** EVT guarantees both exist. Compare $f$ at the critical points in $(a,b)$ and at $a,b$; the largest/smallest values win.
> - **Open or half-open:** no EVT, so extrema may not exist. Use the sign of $f'$: if $f$ increases then decreases with a single critical point $c$, $c$ is a global max. With more critical points, the sign chart alone can't decide; compare values with the **limits** at the open ends (e.g. a local max at $1$ can be beaten if $f\to\infty$ at an open end).

### C3. Hamster beds
Open-top box, square base, volume $1000\text{ cm}^3$. Base material $\$2/\text{cm}^2$, sides $\$3/\text{cm}^2$. Each bed sells for $\$1250$. Profitable?

> [!success]- Solution
> Base side $x>0$, height $y=\frac{1000}{x^2}$. Cost:
> $$C(x)=2x^2+3\cdot4xy=2x^2+\frac{12000}{x},\qquad x\in(0,\infty).$$
> $C'(x)=4x-\frac{12000}{x^2}=0\iff x^3=3000\iff x=\sqrt[3]{3000}\approx14.42$ cm. $C'<0$ before and $C'>0$ after, so this is the global min on $(0,\infty)$.
> Using $x^3=3000$: $\frac{12000}{x}=\frac{4x^3}{x}=4x^2$, so $C_{\min}=6x^2=6\cdot3000^{2/3}\approx\$1248.05$.
> **Yes, but barely:** about $\$1.95$ profit per bed with the cheapest design.

### C4. Insulation over 10 years
Uninsulated: $\$400$/year. With $x$ cm of insulation: $\frac{800}{2+x}$ dollars/year, plus $\$100$ per cm to install. Maximum savings over 10 years?

> [!success]- Solution
> Total 10-year cost $T(x)=100x+\frac{8000}{2+x}$, $x\in[0,\infty)$ (note $T(0)=4000$, the uninsulated cost).
> $T'(x)=100-\frac{8000}{(2+x)^2}=0\iff(2+x)^2=80\iff x=4\sqrt5-2\approx6.94$ cm. $T'<0$ before, $T'>0$ after: global min.
> $T_{\min}=100(4\sqrt5-2)+\frac{8000}{4\sqrt5}=400\sqrt5-200+400\sqrt5=800\sqrt5-200\approx\$1588.85.$
> **Savings:** $4000-(800\sqrt5-200)=4200-800\sqrt5\approx\boxed{\$2411}$.

### C5. NBA commercial
Uses a graph of $h(t)$ (extra sales vs. ad length); see the PDF. Key idea: profit $P(t)=100000\,h(t)-50000t$ on the **closed** interval $[0,60]$, so $P'(t)=0\iff h'(t)=\frac12$ (slope $\frac12$ on the graph). Compare those points with the endpoints.

### ⭐ C6. Challenge: the lake
Circular lake of radius $R$; go from $A$ to the diametrically opposite $B$, rowing (speed $v_2$) to some $C$ then running (speed $v_1>v_2$) along the shore.

> [!success]- Solution
> Let $\theta=\angle CAB\in[0,\frac\pi2]$. The chord $AC$ has length $2R\cos\theta$ and the arc $CB$ subtends a central angle $2\theta$, so it has length $2R\theta$:
> $$T(\theta)=\frac{2R\cos\theta}{v_2}+\frac{2R\theta}{v_1},\qquad T''(\theta)=-\frac{2R\cos\theta}{v_2}<0\text{ on }(0,\tfrac\pi2).$$
> $T$ is concave down, so its one critical point is a **max**, and the min is at an endpoint: $T(0)=\frac{2R}{v_2}$ (row straight across) or $T(\frac\pi2)=\frac{\pi R}{v_1}$ (run the whole way). Run if $\frac{v_1}{v_2}>\frac\pi2$, row if $\frac{v_1}{v_2}<\frac\pi2$, tie if equal. Never mix. (Matches the tutorial's conclusion: always check the endpoints.)

---

## Part D: Extra exam review problems

From `mat137-f26-exam-review.pdf` on the Quercus **Final exam** page. The course says these matter more than past exams, and that you should **not** look at solutions to practice problems unless you're really stuck: checking your own reasoning is the skill they're training. So the solutions below are folded away. Try first, then open. ⭐ = worth trying first (closest to the exam's question types).

> [!example]- Original PDF
> ![[mat137-f26-exam-review.pdf#height=800]]

**D1–D2.** (1) Redo all tutorial, lecture, test, homework, playlist practice and TT extra problems first. (2) Practise computing derivatives, and check them with Wolfram Alpha.

### ⭐ D3. Inverse function derivatives
$f(x)=x^7+4x^3+7$ is injective. Compute $f^{-1}(12)$, $(f^{-1})'(12)$ and $(f^{-1})''(12)$.

> [!success]- Solution
> - $f(1)=1+4+7=12$, so $f^{-1}(12)=\boxed1$.
> - $f'(x)=7x^6+12x^2$, $f'(1)=19$. Inverse function theorem: $(f^{-1})'(12)=\dfrac1{f'(f^{-1}(12))}=\boxed{\dfrac1{19}}$.
> - Write $g=f^{-1}$, so $g'(y)=\dfrac1{f'(g(y))}$. Differentiate with the chain rule:
> $$g''(y)=-\frac{f''(g(y))\,g'(y)}{[f'(g(y))]^2}=-\frac{f''(g(y))}{[f'(g(y))]^3}.$$
> $f''(x)=42x^5+24x$, $f''(1)=66$, so $(f^{-1})''(12)=\boxed{-\dfrac{66}{19^3}=-\dfrac{66}{6859}}$.

### ⭐ D4. Square root of a differentiable function
$f:\mathbb R\to\mathbb R$ is differentiable at $a$ and $f(a)>0$.
(a) Prove $f$ is positive on some interval centred at $a$.
(b) Let $g=\sqrt f$. Prove from the definition that $g'(a)=\dfrac{f'(a)}{2\sqrt{f(a)}}$. (Why do you need (a) first?)

> [!success]- Solution
> **(a)** Differentiable at $a$ implies continuous at $a$. Take $\varepsilon=\frac{f(a)}2>0$: there is $\delta>0$ with $|x-a|<\delta\implies|f(x)-f(a)|<\frac{f(a)}2$, so $f(x)>f(a)-\frac{f(a)}2=\frac{f(a)}2>0$ on $(a-\delta,a+\delta)$.
>
> **Why (a) first:** $g'(a)$ is a limit as $h\to0$, so $g(a+h)=\sqrt{f(a+h)}$ must be defined for all small $h$. Without (a), $f$ could be negative at points arbitrarily close to $a$.
>
> **(b)** For $0<|h|<\delta$, multiply by the conjugate:
> $$\frac{\sqrt{f(a+h)}-\sqrt{f(a)}}h=\frac{f(a+h)-f(a)}h\cdot\frac1{\sqrt{f(a+h)}+\sqrt{f(a)}}.$$
> As $h\to0$: the first factor $\to f'(a)$ (definition). $f$ is continuous at $a$ and $\sqrt{\ }$ is continuous at $f(a)>0$, so the denominator $\to2\sqrt{f(a)}\neq0$. By limit laws, $g'(a)=\dfrac{f'(a)}{2\sqrt{f(a)}}$. $\blacksquare$

### D5. Three intersections with a line
Same as **C1** above (Week 12 tutorial). Solution there.

### ⭐ D6. A constant function
Prove $f(x)=\arcsin\!\Big(\dfrac{1-x}{1+x}\Big)+2\arctan\sqrt x$ is constant on some domain. What is the largest such domain?

> [!success]- Solution
> **Domain.** Need $x\ge0$ (for $\sqrt x$) and $\left|\frac{1-x}{1+x}\right|\le1$. For $x\ge0$, $1+x>0$, and $-1-x\le1-x\le1+x$ holds iff $x\ge0$. So the domain is $[0,\infty)$.
>
> **Derivative on $(0,\infty)$.** Let $u=\frac{1-x}{1+x}$. Then $u'=\frac{-2}{(1+x)^2}$ and
> $$1-u^2=\frac{(1+x)^2-(1-x)^2}{(1+x)^2}=\frac{4x}{(1+x)^2}\implies\sqrt{1-u^2}=\frac{2\sqrt x}{1+x}.$$
> $$\frac{d}{dx}\arcsin u=\frac{u'}{\sqrt{1-u^2}}=-\frac{1}{(1+x)\sqrt x},\qquad \frac{d}{dx}2\arctan\sqrt x=\frac{2}{1+x}\cdot\frac1{2\sqrt x}=\frac1{(1+x)\sqrt x}.$$
> So $f'(x)=0$ on $(0,\infty)$. ($|u|<1$ there, so arcsin is differentiable at $u$.)
>
> **Constant.** $f'=0$ on an interval means $f$ is constant there (corollary of the MVT). $f$ is continuous on $[0,\infty)$, so the constant extends to $0$: $f(x)=f(0)=\arcsin1+0=\boxed{\frac\pi2}$ on $\boxed{[0,\infty)}$, the whole domain, so nothing larger is possible.

### ⭐ D7. Rowboat
River 3 km wide. $B$ is 8 km downstream of $C$ (the point straight across from $A$). Row at 6 km/h, run at 8 km/h. Where should you land?

> [!success]- Solution
> Land at $D$, $x$ km downstream from $C$, $x\in[0,8]$:
> $$T(x)=\frac{\sqrt{9+x^2}}6+\frac{8-x}8,\qquad T'(x)=\frac{x}{6\sqrt{9+x^2}}-\frac18.$$
> $T'=0\iff8x=6\sqrt{9+x^2}\iff28x^2=324\iff x=\frac9{\sqrt7}\approx3.40$.
> Compare with the endpoints (closed interval): $T(0)=1.5$, $T(8)=\frac{\sqrt{73}}6\approx1.424$, $T\big(\frac9{\sqrt7}\big)=1+\frac{\sqrt7}8\approx1.331$.
> **Land $\frac9{\sqrt7}\approx3.4$ km downstream of $C$** (about 1 h 20 min).

### ⭐ D8. Fix the false theorem
"Let $a<b$, $f$ with domain $[a,b]$. If $f'(x)<0$ for all $x\in(a,b)$, then $f$ is decreasing on $[a,b]$." Find a counterexample, and fix it with the weakest extra hypothesis.

> [!success]- Solution
> **Counterexample:** on $[0,1]$, $f(x)=-x$ for $x\in(0,1]$ and $f(0)=-5$. Then $f'=-1<0$ on $(0,1)$, but $f(0)=-5<-1=f(1)$, so $f$ is not decreasing. The problem is a jump at an endpoint.
>
> **Fix:** add "$f$ is continuous at $a$ and at $b$" (from the right/left). Inside $(a,b)$, $f$ is differentiable, hence already continuous, so this is all you need. (The common version, "$f$ continuous on $[a,b]$", is equivalent.)
>
> **Proof:** let $a\le x_1<x_2\le b$. $f$ is continuous on $[x_1,x_2]$ and differentiable on $(x_1,x_2)$, so by the MVT there is $c\in(x_1,x_2)$ with
> $$f(x_2)-f(x_1)=f'(c)(x_2-x_1)<0.$$
> So $f(x_1)>f(x_2)$: $f$ is decreasing on $[a,b]$. $\blacksquare$

### D9. Jimmy and cosine
Jimmy says $\cos$ can't be "decreasing on $[0,\pi]$" because $f'(0)=f'(\pi)=0$. Explain why that's nonsense, then prove $\cos$ is decreasing on $[0,\pi]$ with D8.

> [!success]- Solution
> "Decreasing on an interval" is defined by comparing values: $x_1<x_2\implies f(x_1)>f(x_2)$. There's no such thing as "decreasing at a point", and the derivative test is only a **sufficient** condition. A decreasing function can have $f'=0$ at some points (e.g. $-x^3$ at $0$).
>
> **Proof:** $\cos$ is continuous on $[0,\pi]$ and $(\cos x)'=-\sin x<0$ for $x\in(0,\pi)$. By the fixed theorem in D8, $\cos$ is decreasing on $[0,\pi]$. $\blacksquare$

### D10. Sketch from properties (polynomial)
Odd-degree polynomial, positive leading coefficient, odd, $f(3)=0$, $f(-1)=2$, $f'=0$ only at $-1,0,1$; increasing on $(-\infty,-1]$ and $[1,\infty)$, decreasing on $[-1,1]$; $f''=0$ only at $-0.5,0,0.5$; concave up on $[-0.5,0]$ and $[0.5,\infty)$, down elsewhere.

> [!success]- Key features of the sketch
> - **Zeros:** odd gives $f(0)=0$ and $f(-3)=-f(3)=0$: zeros at $-3,0,3$.
> - **Extrema:** local max $(-1,2)$, local min $(1,-2)$ (by oddness).
> - **Ends:** $\to-\infty$ on the left, $\to+\infty$ on the right.
> - **At $0$:** $f'(0)=0$ but $f$ keeps decreasing through it, so a **horizontal-tangent inflection point**. Concavity is up on $[-0.5,0]$ then down on $[0,0.5]$.
> - **Inflection points** at $x=-0.5,0,0.5$; at $\pm0.5$ the graph is steepest (most negative slope).
> - Check: the max at $-1$ sits in a concave-down region, the min at $1$ in a concave-up region ✓.

### ⭐ D11. Sketch from properties (asymptotes)
$f$ and $f'$ defined for all $x\ne\pm3$; $f$ odd; crosses each axis only once; $f(4)=7$, $f'(0)=f''(0)=0$; vertical asymptotes at $\pm3$; oblique asymptote $y=x$; increasing on $(-\infty,-4]$ and $[4,\infty)$, decreasing elsewhere; concave up on $(-3,0]$ and $(3,\infty)$, down elsewhere; $f(x)>x$ for large $x$.

> [!success]- Key features of the sketch
> - **Only crossing:** the origin (odd and defined at $0$).
> - **Right side:**
>   - $(0,3)$: decreasing and concave down from $(0,0)$ to $-\infty$ as $x\to3^-$.
>   - $(3,\infty)$: comes down from $+\infty$ at $x\to3^+$ to a local min $(4,7)$, then increases and approaches $y=x$ **from above**. Concave up throughout.
> - **Left side by oddness:**
>   - $(-3,0)$: decreasing and concave up from $+\infty$ ($x\to-3^+$) to $(0,0)$.
>   - $(-\infty,-3)$: local max $(-4,-7)$, goes to $-\infty$ as $x\to-3^-$, and approaches $y=x$ **from below** as $x\to-\infty$. Concave down.
> - **At $0$:** horizontal tangent with concavity changing (up on the left, down on the right): a stationary inflection point.
> - Why only one crossing works: $f\ge7$ on $(3,\infty)$ and $f\le-7$ on $(-\infty,-3)$.

### D12. Curve sketching
For each one find: domain, intercepts, symmetry, asymptotes, intervals of increase/decrease and local extrema, concavity and inflection points. (a) is the Week 11 slide problems; see [[W12 - Concavity, Asymptotes and Curve Sketching|Concavity, Asymptotes and Curve Sketching]].

#### (b) $f(x)=x^6(x+3)^3$
> [!success]- Data
> - Domain $\mathbb R$; zeros $0,-3$; $y$-int $0$; no asymptotes ($\to\pm\infty$ at $\pm\infty$).
> - $f'=9x^5(x+3)^2(x+2)$. Increasing $(-\infty,-2]$, decreasing $[-2,0]$, increasing $[0,\infty)$. Local max $(-2,64)$, local min $(0,0)$; $x=-3$ is a horizontal tangent, not an extremum.
> - $f''=18x^4(x+3)(2x+3)(2x+5)$. Down on $(-\infty,-3)$, up on $(-3,-2.5)$, down on $(-2.5,-1.5)$, up on $(-1.5,\infty)$. Inflection points at $x=-3,-2.5,-1.5$. At $x=0$, $f''=0$ but no sign change, so no inflection there.

#### (c) $f(x)=\dfrac{x^3-1}{x^3+1}$
> [!success]- Data
> - Domain $x\ne-1$; zero $x=1$; $y$-int $-1$.
> - VA $x=-1$: $+\infty$ from the left, $-\infty$ from the right. HA $y=1$ both ways. (Rewrite as $1-\frac2{x^3+1}$.)
> - $f'=\dfrac{6x^2}{(x^3+1)^2}\ge0$: increasing on $(-\infty,-1)$ and $(-1,\infty)$. $x=0$ is critical but not an extremum.
> - $f''=\dfrac{12x(1-2x^3)}{(x^3+1)^3}$: up on $(-\infty,-1)$, down on $(-1,0)$, up on $(0,2^{-1/3})$, down on $(2^{-1/3},\infty)$. Inflection points $(0,-1)$ and $(2^{-1/3},-\frac13)$.

#### ⭐ (d) $f(x)=2x-3x^{2/3}$
> [!success]- Data
> - Domain $\mathbb R$; zeros $0$ and $\frac{27}8$; no asymptotes ($f-2x=-3x^{2/3}\to-\infty$, so no oblique asymptote either).
> - $f'=2-2x^{-1/3}=\dfrac{2(x^{1/3}-1)}{x^{1/3}}$, undefined at $0$. Increasing $(-\infty,0]$, decreasing $[0,1]$, increasing $[1,\infty)$.
> - Local max $(0,0)$ is a **cusp** ($f'\to+\infty$ from the left, $-\infty$ from the right). Local min $(1,-1)$.
> - $f''=\frac23x^{-4/3}>0$: concave up on $(-\infty,0)$ and $(0,\infty)$, with no inflection point.

#### (e) $f(x)=\dfrac{\sin x}{1+2\cos x}$
> [!success]- Data
> - Domain $x\ne\pm\frac{2\pi}3+2k\pi$; odd; period $2\pi$; zeros $x=k\pi$.
> - VAs at $x=\pm\frac{2\pi}3+2k\pi$. At $\frac{2\pi}3$: $+\infty$ from the left, $-\infty$ from the right. At $-\frac{2\pi}3$ it's the reverse.
> - $f'=\dfrac{\cos x+2}{(1+2\cos x)^2}>0$: increasing on every interval of the domain, with no extrema.
> - $f''=\dfrac{\sin x\,(2\cos x+7)}{(1+2\cos x)^3}$. On one period: up on $(0,\frac{2\pi}3)$ and $(-\pi,-\frac{2\pi}3)$, down on $(\frac{2\pi}3,\pi)$ and $(-\frac{2\pi}3,0)$. Inflection points at $(k\pi,0)$.

#### (f) $f(x)=\ln(1-\ln x)$
> [!success]- Data
> - Domain: $x>0$ and $\ln x<1$, so $(0,e)$. Zero at $x=1$; no $y$-int.
> - VAs: $x\to0^+$ gives $+\infty$; $x\to e^-$ gives $-\infty$.
> - $f'=-\dfrac1{x(1-\ln x)}<0$: decreasing on the whole domain.
> - $f''=\dfrac{-\ln x}{[x(1-\ln x)]^2}$: up on $(0,1)$, down on $(1,e)$. Inflection point $(1,0)$.

#### (g) $f(x)=\dfrac{3x^2}{x^3-4}$
> [!success]- Data
> - Domain $x\ne\sqrt[3]4\approx1.59$; only intercept $(0,0)$.
> - VA $x=\sqrt[3]4$: $-\infty$ from the left, $+\infty$ from the right. HA $y=0$ both ways.
> - $f'=\dfrac{-3x(x^3+8)}{(x^3-4)^2}$: decreasing $(-\infty,-2]$, increasing $[-2,0]$, decreasing $[0,\sqrt[3]4)$ and $(\sqrt[3]4,\infty)$. Local min $(-2,-1)$, local max $(0,0)$.
> - $f''=\dfrac{6(x^6+28x^3+16)}{(x^3-4)^3}$. Roots: $x^3=-14\pm6\sqrt5$, i.e. $x\approx-3.02$ and $x\approx-0.84$ (not that ugly with $u=x^3$).
> - Concavity: down on $(-\infty,-3.02)$, up on $(-3.02,-0.84)$, down on $(-0.84,\sqrt[3]4)$, up on $(\sqrt[3]4,\infty)$. Inflection points at $x\approx-3.02$ ($f\approx-0.87$) and $x\approx-0.84$ ($f\approx-0.46$).

#### (h) $f(x)=\dfrac1{1+xe^x}$
> [!success]- Data
> - $xe^x\ge-\frac1e$ (its minimum is at $x=-1$), so $1+xe^x>0$: domain $\mathbb R$ and $f>0$. $y$-int $1$; no zeros.
> - HAs: $y=1$ as $x\to-\infty$, $y=0$ as $x\to\infty$. No VA.
> - $f'=-\dfrac{(1+x)e^x}{(1+xe^x)^2}$: increasing $(-\infty,-1]$, decreasing $[-1,\infty)$. Global max $\big(-1,\frac e{e-1}\big)\approx(-1,1.58)$.
> - $f''=\dfrac{e^x\big[e^x(x^2+2x+2)-(x+2)\big]}{(1+xe^x)^3}$. The bracket is $0$ at $x=0$ and at $x\approx-1.73$.
> - Concavity: up on $(-\infty,-1.73)$, down on $(-1.73,0)$, up on $(0,\infty)$. Inflection points at $x\approx-1.73$ ($f\approx1.44$) and $(0,1)$.

#### ⭐ (i) $f(x)=\dfrac{x|x|}{1-x^2}$
> [!success]- Data
> - Domain $x\ne\pm1$; odd; only intercept $(0,0)$.
> - For $x\ge0$, $f=\frac{x^2}{1-x^2}=-1+\frac1{1-x^2}$.
> - VA $x=1$: $+\infty$ from the left, $-\infty$ from the right. VA $x=-1$: $+\infty$ from the left, $-\infty$ from the right.
> - HAs: $y=-1$ as $x\to\infty$, $y=1$ as $x\to-\infty$.
> - $f'=\dfrac{2|x|}{(1-x^2)^2}\ge0$: increasing on each interval of the domain. $f'(0)=0$; check it from the definition: $\frac{f(h)}h=\frac{|h|}{1-h^2}\to0$.
> - $f''$ for $x>0$ is $\dfrac{2(1+3x^2)}{(1-x^2)^3}$, and $f''$ is odd. Concave up on $(-\infty,-1)$, down on $(-1,0)$, up on $(0,1)$, down on $(1,\infty)$.
> - Inflection point at $(0,0)$, even though $f''(0)$ doesn't exist ($\pm2$ from each side).

#### (j) $f(x)=\dfrac{\sqrt{1+x^6}}{1+x^2}$
> [!success]- Data
> - Domain $\mathbb R$; even; $y$-int $1$; $f>0$.
> - **Asymptotes:** $f-x\to0^-$ as $x\to\infty$, so the oblique asymptote is $y=x$, approached from below. By evenness, $y=-x$ as $x\to-\infty$. No VA or HA.
> - $\dfrac{f'}f=\dfrac{x(x^6+3x^4-2)}{(1+x^6)(1+x^2)}$, and with $v=x^2$, $v^3+3v^2-2=(v+1)(v^2+2v-2)$, so $x^2=\sqrt3-1$.
> - Local max $(0,1)$; local (global) mins at $x=\pm\sqrt{\sqrt3-1}\approx\pm0.86$, where $f\approx0.68$.

---

## Part E: Exam Jam slides (Fall 2025)

From `mat137-f25-examjam-slides.pdf`. This is a **separate set of problems** from Part D, with some handwritten partial solutions/hints on the slides. Not transcribed: open the PDF below.

⭐ = worth trying first:
- ⭐ **Definition of the limit, Q1:** six short $\varepsilon$–$\delta$ proofs. The exam has an epsilon-delta question.
- **Definition of the limit, Q2–Q3:** limit-law-style proofs at infinity, e.g. the Squeeze Theorem at $\infty$.
- **Derivatives:** $F=f^{g h}$ via logarithmic differentiation; does $f'(c)>0$ force $f$ increasing near $c$? (No.)
- **Value theorems:** EVT/IVT/Rolle/MVT proofs, e.g. $7x^3+10x-\cos x=0$ has exactly one solution, or a fixed point of $f:[0,1]\to[0,1]$.
- ⭐ **"Shmincreasing" (new definition), Q4(a)–(h):** the exam has a new-definition question, and this is the best practice for it.
- ⭐ **Word problems, Q1–Q4:** cone in a sphere, line through $(4,3)$, Ivan and Emily (related rates), art gallery angle.
- **Bonus:** uniform continuity and Lipschitz (beyond the exam).

> [!example]- Exam Jam slides (Fall 2025)
> ![[mat137-f25-examjam-slides.pdf#height=800]]

---

## Past finals and tests (PDF)

Not transcribed: these are the original PDFs, shown right here. Click a box to open it. The course notes that past exams aren't great study tools in MAT137 (Parts D and E are better), but they show the format.

### Past final exams

From the Quercus **Final exam** page (no solutions posted).

> [!example]- ⭐ Fall 2025 Final Exam (MAT137H, closest to ours)
> ![[mat137h-f25-final-reg.pdf#height=800]]

> [!example]- Fall 2023 Final Exam (MAT137H)
> ![[mat137h-f23-final-reg.pdf#height=800]]

From the UTM past-exams archive (no solutions posted). This is the **full-year MAT137Y** final, so it may include topics beyond our course; skip any questions on material we haven't covered.

> [!example]- MAT137Y Final Exam, April 2023
> ![[MAT137Y Apr 2023 Final Exam.pdf#height=800]]

### Past term tests

> [!example]- Fall 2026 Make-Up Test (our own; for students who missed a term test, so it mixes Test 1 and Test 2 material)
> ![[mat137-f26-makeup.pdf#height=800]]

> [!success]- Fall 2026 Make-Up Test (our own): Solutions
> ![[mat137-f26-makeup-sol.pdf#height=800]]

> [!example]- Fall 2026 Test 2 (our own)
> ![[mat137-f26-test2.pdf#height=800]]

> [!success]- Fall 2026 Test 2 (our own): Solutions
> ![[mat137-f26-test2-sol.pdf#height=800]]

> [!example]- Fall 2026 Test 1 (our own): solutions
> ![[mat137-f26-test1-sol.pdf#height=800]]

> [!example]- Fall 2025 Make-Up Test (covers both term tests, no solutions file)
> ![[mat137h-f25-test-makeup.pdf#height=800]]

> [!example]- Fall 2025 Test 2
> ![[mat137h-f25-test2.pdf#height=800]]

> [!success]- Fall 2025 Test 2: Solutions
> ![[mat137h-f25-test2-sol.pdf#height=800]]

> [!example]- Fall 2023 Test 2
> ![[mat137f-f23-test2.pdf#height=800]]

> [!success]- Fall 2023 Test 2: Solutions
> ![[mat137f-f23-test2-sol.pdf#height=800]]

> [!example]- Fall 2022 Test 2A
> ![[mat137-f22-test2A.pdf#height=800]]

> [!success]- Fall 2022 Test 2A: Solutions
> ![[mat137-f22-test2A-sol.pdf#height=800]]
