---
course: CSC108
lecture: PCRS
date: 2026-11-28
tags:
  - csc108
  - pcrs
  - functions
  - after-tt2
week: W12
---
# W12 — Default Parameters and Functions as Arguments

> [!info] From PCRS **Week 12 Prepare** (*Passing Functions as Arguments*, *Assigning Parameters Default Values*).

## Passing functions as arguments
A function is an object too, so it can be passed to another function **without calling it** (no parentheses).
```python
from typing import Callable

def apply(func: Callable, L: list) -> object:
    """Apply func to L and return the result."""
    return func(L)

def even_indices(L: list) -> list:
    """Return a list of the values at even indices in L.

    >>> even_indices(['a', 'b', 'c', 'd', 'e'])
    ['a', 'c', 'e']
    """
    return L[::2]

lst = [1, 2, 3, 4, 5]
apply(max, lst)                                   # 5
apply(sum, lst)                                   # 15
apply(print, lst)                                 # prints [1, 2, 3, 4, 5], returns None
apply(even_indices, [10, 11, 12, 13])             # [10, 12]
apply(sum, apply(even_indices, [10, 11, 12, 13])) # sum([10, 12]) == 22
```
- Pass `max`, not `max(...)`. `max(lst)` would pass the **result** `5`, and `apply` would then try to call `5(...)`, a `TypeError`.
- The type annotation for a function parameter is `Callable` (from `typing`).
- Nested calls are evaluated **inside out**: the inner `apply` runs first.

## Default parameter values
A parameter with `= value` is optional. If the caller leaves it out, the default is used.
```python
def letter_opening(name: str, salutation: str = 'Dear', title: str = '') -> str:
    return salutation + ' ' + title + ' ' + name + ','

letter_opening('Santa', title='Mr.')                 # 'Dear Mr. Santa,'  ✔
letter_opening('Santa')                              # 'Dear  Santa,' (two spaces)
letter_opening('Santa', 'Mr.')                       # 'Mr.  Santa,'  ('Mr.' went to salutation)
letter_opening('Santa', salutation='Hi', title='Mr.')  # 'Hi Mr. Santa,'
```
- Arguments fill parameters **left to right** unless you name them (**keyword arguments**: `title='Mr.'`).
- Parameters with defaults must come **after** parameters without defaults.

`print` uses default parameters too: `sep=' '` (between values) and `end='\n'` (after the last value).
```python
print(5, 4, 3, 2, 1, sep=', ', end='blast off!')
# 5, 4, 3, 2, 1blast off!
```
`end` replaces the newline, so there's no `, ` before `blast off!`.

## Trap: mutable default values
The default value is created **once**, when the function is defined, and then **shared** by every call that uses it.
```python
def double_values(D: dict[str, int] = {'a': 1}) -> None:
    """Double each value in D, and print D."""
    for key in D:
        D[key] = D[key] * 2
    print(D)

double_values()   # {'a': 2}
double_values()   # {'a': 4}
double_values()   # {'a': 8}
```
Every call mutates the **same** dict object, so the changes pile up (same idea as aliasing, see [[W05 - Aliasing, Loops and Operators|Aliasing, Loops and Operators]]). The safe pattern:
```python
def double_values(D: dict[str, int] = None) -> None:
    if D is None:
        D = {'a': 1}      # a fresh dict on every call
    for key in D:
        D[key] = D[key] * 2
    print(D)
```

Related: [[W12 - Classes and Object Oriented Programming|Classes and Object Oriented Programming]] · [[W02 - Functions, Scope and Doctests|Functions, Scope and Doctests]]
