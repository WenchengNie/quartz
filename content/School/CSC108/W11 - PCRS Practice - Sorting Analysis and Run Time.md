---
course: CSC108
lecture: PCRS
date: 2026-11-28
tags:
  - csc108
  - pcrs
  - sorting
  - complexity
  - practice
  - after-tt2
week: W11
---
# PCRS Practice — Sorting Analysis and Run Time

> [!info] From PCRS **Week 11 Prepare Parts 2–3** (*Bubble Sort Review*, *Run Time Complexity of Functions*, *Sorting Algorithms*, *Insertion Sort Analysis*, *Selection Sort Analysis*) and **Week 11 Practice/Perform** (*Sorting*). Algorithms are in [[W10 - Sorting Algorithms (Selection, Insertion, Bubble)|Sorting Algorithms (Selection, Insertion, Bubble)]]; Big-Oh is in [[W11 - Time Complexity and Big-Oh|Time Complexity and Big-Oh]].

## 1. How many iterations? ($k$ = `len(L)`)
| # | Loop | Iterations | Running time |
|---|---|---|---|
| 1 | `for value in L:` | $k$ | linear |
| 2 | `for i in range(len(L)):` | $k$ | linear |
| 3 | `while i < len(L): ... i = i + 1` | $k$ | linear |
| 4 | `while i < len(L): ... i = i + 2` | $k/2$ | linear |
| 5 | `while i < len(L): ... i = i + len(L) // 4` | $4$ | **constant** |
| 6 | `for val1 in L:` / `for val2 in L:` (nested) | $k^2$ | **quadratic** |
| 7 | `for i in range(k * k):` | $k^2$ | **quadratic** (one loop, but it runs $k^2$ times) |
| 8 | `for i in range(10):` / `for j in range(len(L)):` | $10k$ | **linear** (outer loop is a constant 10) |

> [!tip] Test for each type
> - **Linear**: double the list ⇒ twice the iterations (Q1–4, Q8). $k/2$ and $10k$ are still linear: constants don't matter.
> - **Constant**: double the list ⇒ **same** iterations (Q5: the step grows with the list, so it's always 4 steps).
> - **Quadratic**: double the list ⇒ **four times** the iterations (Q6, Q7). Don't judge by "is there a nested loop?"; count how many times the body runs.

## 2. Identify the sort from its passes
Start: `[4, 2, 5, 6, 7, 3, 1]`.

| After pass 1 | What happened | Sort |
|---|---|---|
| `[1, 2, 5, 6, 7, 3, 4]` | smallest item (`1`) swapped to the **front** | **selection** |
| `[2, 4, 5, 6, 3, 1, 7]` | largest item (`7`) moved to the **end** by adjacent swaps | **bubble** |
| `[4, 2, 5, 6, 7, 3, 1]` (unchanged), then `[2, 4, 5, ...]` | front section grows by inserting the **next** item into place | **insertion** |

> [!tip] Quick signs
> - **Selection:** front of the list = the smallest items, in final order.
> - **Bubble:** back of the list = the largest items, in final order.
> - **Insertion:** front is sorted, but only among the items seen so far (later items can still go in front). Pass `i = 0` changes nothing.

### Pick the correct sequence of passes
- **Bubble** on `[8, 2, 8, 7, 3, 1, 2]`: pass 1 carries the first `8` to the end → `[2, 8, 7, 3, 1, 2, 8]`, then `[2, 7, 3, 1, 2, 8, 8]`, …
- **Selection** on `[1, 5, 8, 7, 6, 1, 7]`: pass 0 keeps `1` at the front (it's already the smallest; `<` keeps the first one), pass 1 swaps the second `1` into index 1 → `[1, 1, 8, 7, 6, 5, 7]`, …
- **Insertion** on `[6, 8, 2, 1, 1, 9, 4]`: unchanged, unchanged, `[2, 6, 8, 1, 1, 9, 4]`, `[1, 2, 6, 8, 1, 9, 4]`, …

### Bubble sort trace (`lst = [3, 2, 4, 1]`)
- Pass `i = 0`: swap 3/2, keep 3/4, swap 4/1 → `[2, 3, 1, 4]` (largest is now last).
- Pass `i = 1`: keep 2/3, swap 3/1 → `[2, 1, 3, 4]`.
- `lst[j], lst[j + 1] = lst[j + 1], lst[j]` **swaps** the two neighbours (it runs only when the left one is bigger).
- To count swaps: `count = 0` **before** the loops, `count += 1` next to the swap, `print(count)` after sorting.

## 3. Insertion sort analysis
```python
def insert(L: list, i: int) -> None:
    value = L[i]
    while i > 0 and L[i - 1] > value:
        L[i] = L[i - 1]
        i = i - 1
    L[i] = value

def insertion_sort(L: list) -> None:
    for i in range(len(L)):
        insert(L, i)
```

| | Worst case | Best case |
|---|---|---|
| When | `L[i]` is **smaller** than everything in the sorted part | `L[i]` is $\ge$ everything in the sorted part (e.g. list already sorted) |
| Loop iterations on pass $i$ | $i$ | $0$ |
| Assignments on pass $i$ | $2i + 2$ (`value =`, 2 per iteration, final `L[i] =`) | $2$ |
| `insert` in terms of $i$ | **linear** | **constant** |
| Whole `insertion_sort` | **quadratic** | **linear** |

> [!example] Example: pass $i = 4$ (4 passes done)
> Worst case: the loop runs **4** times and does $2(4) + 2 = 10$ assignments. Best case: **0** iterations and **2** assignments.

**Worst-case total.** The last call has `i = len(L) - 1`. The loop runs $0 + 1 + \dots + (n - 1)$ times:
$$\sum_{i=0}^{n-1} i = \frac{n(n-1)}{2} \approx \frac{n^2}{2} \;\Rightarrow\; O(n^2).$$

**Best-case total.** Every call evaluates the loop condition once and stops. For `i = 0` only `i > 0` is checked (1 comparison); for each of the other $n - 1$ calls, `i > 0` and `L[i - 1] > value` are both checked (2 comparisons):
$$1 + 2(n - 1) = 2n - 1 \;\Rightarrow\; O(n).$$

## 4. Selection sort analysis
```python
def get_index_of_smallest(L: list, i: int) -> int:
    index_of_smallest = i
    for j in range(i + 1, len(L)):
        if L[j] < L[index_of_smallest]:
            index_of_smallest = j
    return index_of_smallest

def selection_sort(L: list) -> None:
    for i in range(len(L)):
        index_of_smallest = get_index_of_smallest(L, i)
        L[index_of_smallest], L[i] = L[i], L[index_of_smallest]
```
- `get_index_of_smallest(L, i)` compares $n - i - 1$ pairs (`j` runs from $i + 1$ to $n - 1$).
- **No best or worst case**: it always checks the whole unsorted section, whatever the values are.
- It's **linear** in the size of the unsorted section.
- The last call has `i = len(L) - 1`. Total comparisons:
$$\sum_{i=0}^{n-1} (n - i - 1) = (n-1) + (n-2) + \dots + 0 = \frac{n(n-1)}{2} \;\Rightarrow\; \textbf{quadratic}, \text{ even on a sorted list.}$$

> [!warning] Insertion vs selection on a sorted list
> Insertion sort: linear (best case). Selection sort: still quadratic. That's the trap.

## 5. Coding problems

### `bubble_down`: bubble from `end` back to `start`
```python
def bubble_up(L: list, start: int, end: int) -> None:
    """Bubble up through L[start:end], swapping items that are out of order.

    >>> L = [4, 3, 2, 1, 0]
    >>> bubble_up(L, 0, 3)
    >>> L
    [3, 2, 1, 4, 0]
    """
    for i in range(start, end):
        if L[i] > L[i + 1]:
            L[i], L[i + 1] = L[i + 1], L[i]


def bubble_down(L: list, start: int, end: int) -> None:
    """Bubble down through L from indexes end through start, swapping items
    that are out of place.

    >>> L = [4, 3, 2, 1, 0]
    >>> bubble_down(L, 1, 3)
    >>> L
    [4, 1, 3, 2, 0]
    """
    for i in range(end, start, -1):
        if L[i - 1] > L[i]:
            L[i - 1], L[i] = L[i], L[i - 1]
```
Trace of the doctest: `i = 3` swaps `2, 1` → `[4, 3, 1, 2, 0]`; `i = 2` swaps `3, 1` → `[4, 1, 3, 2, 0]`; stop (`range` excludes `start`, so index 0 is never touched). The **small** item moves toward the front.

### `insert`: just before the rightmost item greater than `v`
```python
def insert(lst: list[int], v: int) -> None:
    """Insert v into lst just before the rightmost item greater than v, or at
    index 0 if no items are greater than v.

    >>> my_list = [3, 10, 4, 2]
    >>> insert(my_list, 5)
    >>> my_list
    [3, 5, 10, 4, 2]
    >>> my_list = [5, 4, 2, 10]
    >>> insert(my_list, 20)
    >>> my_list
    [20, 5, 4, 2, 10]
    """
    i = len(lst) - 1
    while i >= 0 and lst[i] <= v:
        i = i - 1
    # i is now the index of the rightmost item > v, or -1 if there is none
    if i == -1:
        lst.insert(0, v)
    else:
        lst.insert(i, v)
```
Scan from the **right** so the first item $> v$ you meet is the rightmost one.

### Unscramble selection sort
Correct order **5, 2, 3, 4, 6, 1**:
```python
def selection_sort(robot: list) -> None:
    for mr in range(len(robot)):                 # 5
        alderson = mr                            # 2  index of smallest so far
        for elliot in range(mr, len(robot)):     # 3
            if robot[elliot] < robot[alderson]:  # 4
                alderson = elliot                # 6
        robot[mr], robot[alderson] = robot[alderson], robot[mr]  # 1  swap once per pass
```

### Unscramble insertion sort
Correct order **2, 5, 3, 4, 1**:
```python
def insertion_sort(l: list) -> None:
    for i in range(len(l)):                        # 2
        j = i                                      # 5
        while j - 1 >= 0 and l[j] < l[j - 1]:      # 3
            l[j], l[j - 1] = l[j - 1], l[j]        # 4
            j -= 1                                 # 1
```

## 6. File reading review (Week 11 Perform)
```python
from typing import TextIO

def find_active_users(data_stream: TextIO) -> list[str]:
    """Return a list of all active users aged 18 or older in data_stream.
    Each line has the form name,status,age.
    """
    result = []
    for line in data_stream:
        name, status, age = line.strip().split(',')
        if status.strip() == 'active' and int(age) >= 18:
            result.append(name.strip())
    return result
```
With lines `Alice,active,25`, `Bob,inactive,30`, `Charlie,active,17`, `David,active,18` → `['Alice', 'David']` (18 counts: `>=`).

> [!example] Tracing questions
> - `data = "10\n5\n8\n3\n12"`, summing numbers `>= 10`: $10 + 12 =$ **22**.
> - Looping over `"admin,success\nguest,failure\nroot,success\nuser,success"` and **overwriting** `last_success` on each success → finds the **last** successful login (`'user'`).

Related: [[W10 - Sorting Algorithms (Selection, Insertion, Bubble)|Sorting Algorithms (Selection, Insertion, Bubble)]] · [[W11 - Time Complexity and Big-Oh|Time Complexity and Big-Oh]] · [[W11 - Searching (Linear and Binary Search)|Searching (Linear and Binary Search)]] · [[W06A - File IO - Reading and Parsing|File IO - Reading and Parsing]]
