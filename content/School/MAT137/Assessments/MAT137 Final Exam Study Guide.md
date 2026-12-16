---
course: MAT137
type: test-prep
test: Final Exam
date: 2026-12-13
tags: [mat137, final, study-guide]
---
# MAT137 Final Exam — Study Guide

> [!info] Official info is out
> Format, aids and coverage below are from the **Final exam** page on Quercus (updated Dec 3, 2026), the Dec 5 announcement and the office hours page (read Dec 7).

## Logistics
- **When:** Sunday, **Dec 13, 2026** (confirmed by the Dec 5 announcement), 1–4 PM (from your To-Do; confirm on the official UTM final exam schedule).
- **Length:** 3 hours.
- **Where:** RA Gym A/B (from your To-Do; confirm on the official schedule).
- **Weight:** see the syllabus. (The Make-Up Test page says the exam counts **54%** for students whose term-test weight shifted after missing a test.)
- **Aids:** **none of any kind**: no calculator, notes, cheat sheets or extra scrap paper. A basic watch is fine.
- **Bring:** T-Card and something to write with (a sharpener if you use a wooden pencil).

> [!warning] Run by UTM, not by the course
> Exam rules are stricter than term-test rules. Phone and smartwatch must be **off and in your bag or coat**, not on you. Don't write **anything** on the paper before the exam starts, not even your name. Read the Exam Code of Conduct linked on the exam page.

### Office hours before the exam
| Day | Sessions |
|---|---|
| Mon 7 Dec | 11–1 Fabian (MLC) · 3–4 John (MLC) · 3:30–4:30 Nadya (DH 3021) · 5–7 Sanchit (MLC) |
| Tue 8 Dec | 9–12 Sanchit (Zoom) · 5–7 Fabian (MLC) |
| Wed 9 Dec | 11–12 John (Zoom) · 12:30–1:30 Sobia (Zoom) · 2:30–4 Nadya (DH 3021) · 4–5 Giovanni (Zoom) |
| Thu 10 Dec | 10–1 Mike (DH 3000) · 1–3 Ivan (**DH 3000**, moved; updated Dec 9) · 3–5 Ehsaan (DH 3025 on the office hours page; his Dec 10 announcement says DH 3000) |
| Fri 11 Dec | 2–6 Liam (MLC) · 4–7 Sanchit (Zoom) |
| Sat 12 Dec | 11–2 Jacky (Zoom) · 3–5 Liam (Zoom) |

MLC = DH 2027. Zoom links and changes are on the Quercus office hours page.

## Format
**9 questions, 58 points.** The page lists:
- Q1: five True/False, no justification (like the term tests).
- Q2: five short computations.
- Reading information from a graph.
- Curve sketching from given info about a function.
- A word problem (related rates and/or optimization).
- An epsilon-delta proof.
- A problem about a **new definition**.

## Coverage
**Everything in the course:** Playlists 1–6 (**except induction**), all lectures, tutorials, assignments, playlist practice problems and test review problems. Everything on the Term Test 1 and Term Test 2 info pages counts too.

New topics since the tests:

| Topic | What you should be able to do | Note |
|---|---|---|
| Inverses | define and prove injective/surjective/bijective; find an inverse; derivative of an inverse; where the log and inverse trig derivatives come from; when $\arctan(\tan x)=x$ holds (same for sine, cosine) | [[W08 - Inverse Functions\|Inverse Functions]], [[W09 - Inverse Trig - arctan\|Inverse Trig - arctan]], [[W09 - Inverse Trig - arcsin, arccos, arcsec\|arcsin, arccos, arcsec]] |
| Local EVT (Fermat) and Rolle | state both precisely; when they apply; definition of critical point and how endpoints are treated; what Rolle says about roots of $f$ and $f'$ | [[W09 - Local Extrema and Critical Points\|Local Extrema and Critical Points]], [[W10 - Rolle's Theorem and the Mean Value Theorem\|Rolle's Theorem and the Mean Value Theorem]] |
| MVT | state it precisely, know when it applies, do the proofs from class | [[W10 - Rolle's Theorem and the Mean Value Theorem\|Rolle's Theorem and the Mean Value Theorem]] |
| Max, min, optimization | local vs global; closed, open and half-open intervals and why the method changes; applied problems with variables defined, reasoning explained, units | [[W11 - Applied Optimization\|Applied Optimization]] |
| L'Hôpital's rule | all indeterminate forms and how to **prove** a form is indeterminate; state the rule precisely; when it doesn't apply; compute limits in every form seen in class | [[W11 - L'Hôpital's Rule and Indeterminate Forms\|L'Hôpital's Rule and Indeterminate Forms]] |
| Concavity, curve sketching | classify critical points; inflection points; vertical, horizontal and oblique asymptotes; sketch and check for errors | [[W12 - Concavity, Asymptotes and Curve Sketching\|Concavity, Asymptotes and Curve Sketching]] |
| — | 2SA4 | [[2SA4 - Other Inverses of Cosine]] |

Earlier material: see [[MAT137 Test 2 Study Guide]] and [[W00 - 137 Course Definitions and Proof Structures|137 Course Definitions and Proof Structures]].

## Definitions and theorems to know (so far)
- **L'Hôpital's rule** with all four hypotheses (see the note). If $\lim\frac{f'}{g'}$ doesn't exist, the rule says nothing.
- Indeterminate forms: $\frac00,\ \frac\infty\infty,\ 0\cdot\infty,\ \infty-\infty,\ 1^\infty,\ 0^0,\ \infty^0$.
- Local extremum ⇒ critical point (not the converse). Global extrema on $[a,b]$: compare critical points and endpoints.
- Rolle's theorem and the MVT (hypotheses: continuous on $[a,b]$, differentiable on $(a,b)$).

## Top traps
1. Applying L'Hôpital to something that isn't $\frac00$ or $\frac\infty\infty$ (e.g. $\frac{2}{0}$).
2. Concluding "the limit doesn't exist" because $\lim\frac{f'}{g'}$ doesn't exist ($\frac{x+\sin x}{x}\to1$).
3. Using L'Hôpital on $\frac{\sin x}{x}$ is circular.
4. Exponential forms: take $\ln$ first, compute the limit of $g\ln f$, then exponentiate.
5. Optimization: $f'(c)=0$ alone doesn't prove a global max/min. Check endpoints or the sign of $f'$, and state the domain.
6. Wrong **proof structure**. The exam page stresses this most: get the structure of every proof right, even if you can't finish it.

## Practice materials
**Practice problems and links to past tests: [[MAT137 Final Exam Problem Set]].**
- **[[Week 12 Plus Tutorial Problems]]**: L'Hôpital limits with solutions, and six curves to sketch.
- Week 11–12 slides (`Downloads\mat137\lectures\mat137-f26-slides-w11-12.pdf`).
- Week 11 tutorial and solutions (`Downloads\mat137\tutorials`).
- Week 12 tutorial (`Downloads\mat137\tutorials\mat137-f26-tutorial-week12.pdf`; solutions are now open on the Quercus Lectures and tutorials page).
- Past tests: Fall 2026 Test 2 + solutions, Fall 2026 Make-Up Test + solutions, Fall 2025 Make-Up Test (`Downloads\mat137\assessments`).
- From the Quercus **Final exam** page, now in `Downloads\mat137\assessments` and embedded in the Problem Set: extra exam review problems (no full solutions), last year's Exam Jam slides with partial solutions/hints, and the **Fall 2025** and **Fall 2023** final exams (no solutions).
- **New (Dec 9):** Ehsaan Hossain's annotated lecture slides for **Week 10** and **Week 11+12**, with his solutions to the Week 11+12 slide exercises he didn't finish in class. Quercus ➜ Lectures and tutorials ➜ L0101 with Ehsaan Hossain (not downloaded yet: `MAT137 Week 10.pdf`, `MAT137 Week 11 and 12.pdf`).
- Supplementary videos (Week 12 guide): two optimization problems, L'Hôpital examples, curve sketching parts 1 and 2.
