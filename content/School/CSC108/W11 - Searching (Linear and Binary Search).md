---
course: CSC108
lecture: PCRS
date: 2026-11-28
tags:
  - csc108
  - pcrs
  - searching
  - complexity
  - after-tt2
week: W11
---
# W11 — Searching (Linear and Binary Search)

> [!info] From PCRS **Week 11 Prepare** (*Linear Search*, *Binary Search*, *Comparing Search Algorithms*) and **Week 11 Practice** (*Searching*). Builds on [[W11 - Time Complexity and Big-Oh|Time Complexity and Big-Oh]].

## Linear search
Check items one at a time from the front until you find `v` or run out of items. Works on **any** list.
```python
def linear_search(lst: list, value: object) -> int:
    """Return the index of the first occurrence of value in lst, or -1 if
    value is not in lst.

    >>> linear_search([2, 5, 1, -3], 5)
    1
    >>> linear_search([2, 4, 2], 2)
    0
    >>> linear_search([2, 5, 1, -3], 4)
    -1
    >>> linear_search([], 5)
    -1
    """
    i = 0
    while i != len(lst) and lst[i] != value:
        i = i + 1

    if i == len(lst):
        return -1
    else:
        return i
```
- The loop condition has **two** parts: stop at the end of the list, or when the value is found. The order matters: `i != len(lst)` must come first so `lst[i]` never goes out of range (short-circuit `and`).
- `list.index(v)` does the same search but **raises `ValueError`** instead of returning `-1`. Example: `[3.5, 4.5, 2, 4.0].index(4.5)` → `1`.
- Worst case (value missing or last): looks at all $n$ items ⇒ $O(n)$.

> [!example] PCRS: which calls return `-1`?
> `linear_search([4, 2, -8], 8)` (8 isn't there; `-8` is a different value) and `linear_search([], 0)` (empty list). The other two find the value at index `0`.

## Binary search
**Precondition: the list must be sorted.** That is the only reason it can be faster: one comparison with the middle item tells you which half the value can't be in.

```python
def binary_search(L: list, v: object) -> int:
    """Return the index of the first occurrence of v in L, or -1 if v is not
    in L.

    Precondition: L is sorted from smallest to largest.

    >>> binary_search([2, 3, 5, 7], 2)
    0
    >>> binary_search([2, 3, 5, 5], 5)
    2
    >>> binary_search([2, 3, 5, 7], 8)
    -1
    """
    b = 0
    e = len(L) - 1

    while b <= e:
        m = (b + e) // 2
        if L[m] < v:
            b = m + 1
        else:
            e = m - 1

    if b == len(L) or L[b] != v:
        return -1
    else:
        return b
```

### The loop invariant
At every point in the loop:
- everything in `L[0:b]` is $< v$,
- everything in `L[e + 1:]` is $\ge v$,
- `L[b:e + 1]` is the part not checked yet.

When the loop ends, `b == e + 1`, so `b` is the index of the **first** item $\ge v$. Then:
- `b == len(L)` → every item is $< v$, so `v` isn't there.
- otherwise check `L[b] == v`.

> [!example] PCRS: calls that finish with `b == len(L)`
> This happens when **every** item is less than `v`, so `b` moves right past the end:
> - `binary_search([1, 2, 3], 4)` ✔
> - `binary_search([], 3.14159)` ✔ (`b` starts at `0 == len([])`, loop never runs)
> - `binary_search(['a', 'b', 'c', 'c', 'c'], 'c')` ✘ → ends with `b == 2`, the **first** `'c'`
> - `binary_search([1, 2, 3], 0)` ✘ → ends with `b == 0`

> [!example] PCRS: a different invariant
> If instead `b` is the index of the **last** item $< v$ and `e` is the index of the **first** item $\ge v$, nothing is known at the start, so both start **outside** the list:
> ```python
> b = -1
> e = len(L)
> ```

## Comparing the two
Each binary search iteration halves the unchecked section, so for $n$ items it takes about $\log_2 n$ iterations.

| | Linear search | Binary search |
|---|---|---|
| Needs sorted list? | no | **yes** |
| Worst-case iterations | $n$ | about $\log_2 n$ |
| Order | $O(n)$ | $O(\log n)$ |
| $n = 1\,000\,000$ | up to 1,000,000 checks | about 20 checks |

- With 100,000 items, binary search's **first** comparison throws away 50,000 items. Linear search would have to examine **50,000** items to reach the same point.
- Doubling $n$ adds just **one** step to binary search: `math.log(1024, 2)` is `10.0`, so `math.log(2048, 2)` is `11.0`, since $2048 = 2 \cdot 1024 = 2^{11}$.

## Counting steps in one iteration (worst case)
Count the loop condition, each comparison, each `print` and each assignment as 1 step:
```python
while i < len(L):                  # 1
    if i % 2 == 0:                 # 1
        print(i, 'is even')
    elif i % 3 == 0:               # 1
        print(i, 'is not even and is divisible by 3')
    elif i % 5 == 0:               # 1
        print(i, 'is not even nor divisible by 3, but is divisible by 5')   # 1
    i = i + 1                      # 1
```
Worst case = all three conditions get checked **and** a `print` still runs (the `i % 5` branch): $1 + 3 + 1 + 1 = 6$ steps.

## Profiling with `cProfile`
`cProfile.run('some_call()')` prints a table of every function called. Two columns matter:
- **`ncalls`**: how many times the function was called.
- **`tottime`**: total time spent **inside** that function (not counting functions it calls). `cumtime` includes the functions it calls.

> [!example] PCRS profile
> | ncalls | tottime | function |
> |---|---|---|
> | 1 | 0.036 | `gather_every_kth` |
> | 1 | 0.005 | `make_lists` |
> | 110000 | 0.012 | `list.append` |
>
> - Called the most times: **`append`** (110,000).
> - Longest total time: **`gather_every_kth`** (`tottime` 0.036). `exec` has the biggest `cumtime`, but only because it includes everything it called.

## PCRS practice: `find_value_indexes`
Return the indexes from `index_list` where `v` appears in `item_list`. Don't mutate either list.
```python
def find_value_indexes(item_list: list, index_list: list[int],
                       v: object) -> list[int]:
    """Return a list of the indexes from index_list at which v appears in
    item_list.

    Precondition: the values in index_list are valid indexes in item_list.

    >>> find_value_indexes([6, 8, 8, 5, 8], [0, 2, 4], 8)
    [2, 4]
    """
    result = []
    for i in index_list:
        if item_list[i] == v:
            result.append(i)
    return result
```
Building a **new** list (`result`) and never calling `append`/`remove` on the parameters is what keeps them unmutated.

Related: [[W11 - Time Complexity and Big-Oh|Time Complexity and Big-Oh]] · [[W11 - PCRS Practice - Sorting Analysis and Run Time|PCRS Practice - Sorting Analysis and Run Time]] · [[W05A - While Loops|While Loops]]
