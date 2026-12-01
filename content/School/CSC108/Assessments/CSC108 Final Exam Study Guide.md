---
course: CSC108
type: test-prep
test: Final Exam
date: 2026-12-17
tags: [csc108, final, study-guide]
---
# CSC108 Final Exam — Study Guide

> [!warning] Official format and coverage not posted yet
> Piazza @ (Final Exam Schedule released, Oct 23) only links the official exam schedule and says there will be an **exam review at the end of November / beginning of December**. Format and Coverage are **TBA** until then.

## Logistics
- **When:** Thursday, **Dec 17, 2026**, 9–11 AM (from your To-Do; confirm on the official UTM exam schedule linked on Piazza).
- **Where:** RA Gym A/B; DV Gym C (from your To-Do; confirm your room by surname on the official schedule).
- **Aids:** TBA (Test 2 came with an API/reference sheet, `T2_API.pdf`).
- **PCRS still due:** Week 12 Prepare (Dec 1, noon), Week 11 Practice/Perform (Dec 3, 11:59 PM), Week 12 Practice & Perform (Dec 8, 11:59 PM). The Week 12 module ends with "we will likely release one more module for Final Exam practice" — not out yet (as of Nov 28).

## Format
TBA.

## Coverage
**TBA.** For reference only, what's been taught since Test 2 (Nov 12):

| Week | Topic | Note |
|---|---|---|
| 9 | Testing (choosing test cases), Lazy Literature part 2 | [[W09B - Testing - Choosing Test Cases\|Testing - Choosing Test Cases]], [[W08C - Lazy Literature (Random Text Generation)\|Lazy Literature (Random Text Generation)]] |
| 10 | unittest, regex | [[W09 - Testing with unittest and Mutation\|Testing with unittest and Mutation]], [[W09 - Regular Expressions\|Regular Expressions]] |
| 10–11 | Selection, insertion, bubble sort | [[W10 - Sorting Algorithms (Selection, Insertion, Bubble)\|Sorting Algorithms (Selection, Insertion, Bubble)]] |
| 11 | Timing and time complexity; best/worst-case sort analysis | [[W11 - Time Complexity and Big-Oh\|Time Complexity and Big-Oh]], [[W11 - PCRS Practice - Sorting Analysis and Run Time\|PCRS Practice - Sorting Analysis and Run Time]] |
| 11 | Linear and binary search (PCRS) | [[W11 - Searching (Linear and Binary Search)\|Searching (Linear and Binary Search)]] |
| 12 | Classes, `__init__`, `__str__`, `__eq__`, classes that interact (PCRS; lectures Dec 2 and 4 not posted yet) | [[W12 - Classes and Object Oriented Programming\|Classes and Object Oriented Programming]] |
| 12 | Default parameter values, passing functions as arguments (PCRS) | [[W12 - Default Parameters and Functions as Arguments\|Default Parameters and Functions as Arguments]] |
| 12 | Exceptions (`try`/`except`) | PCRS says **bonus, will not be tested** |

Earlier material: [[CSC108 Test 2 Study Guide]], [[Test Cheat Sheet - Methods and Built-ins]].

## Code patterns to know (so far)
```python
# swap two list items (used by every sort)
L[i], L[j] = L[j], L[i]

# unittest skeleton
import unittest
class TestFoo(unittest.TestCase):
    def test_case_name(self):
        self.assertEqual(expected, foo(arg))
unittest.main()

# regex
import re
re.fullmatch(r'[A-Za-z_]\w*', name)   # whole string must match
re.findall(r'\d{3}-\d{4}', txt)       # list of all matches

# binary search core (L must be sorted)
b, e = 0, len(L) - 1
while b <= e:
    m = (b + e) // 2
    if L[m] < v:
        b = m + 1
    else:
        e = m - 1

# a class
class Point:
    def __init__(self, x: int, y: int) -> None:
        self.x = x
        self.y = y

    def __str__(self) -> str:          # used by str() and print()
        return '({0}, {1})'.format(self.x, self.y)

    def __eq__(self, other: 'Point') -> bool:   # used by ==
        return self.x == other.x and self.y == other.y
```

## Top traps
1. Sort functions mutate and return `None`.
2. Selection sort's front = the smallest items, final; insertion sort's front = sorted but can still change; bubble sort's back = the largest items, final.
3. $O(1)$ means the work doesn't grow with $n$, even for a huge constant loop.
4. Loop variable doubling ⇒ $O(\log n)$; nested loops over the list ⇒ $O(n^2)$.
5. `re.match` only checks the start; use `re.fullmatch` for "the whole string".
6. Insertion sort is **linear** on an already sorted list (best case); selection sort is **quadratic** no matter what.
7. Binary search only works on a **sorted** list; linear search works on any list.
8. `__str__` must **return** a string, not print it. Without `__eq__`, `==` compares memory addresses.
9. Never pass `self` yourself: `obj.method(arg)`, not `obj.method(obj, arg)`.
10. A mutable default (`D={'a': 1}`) is shared between calls, so changes pile up.

## Practice materials
**Practice questions and links to past tests: [[CSC108 Final Exam Problem Set]].**
- PCRS Week 10–12 quests (worked answers in the notes above); Lab 9 (Regex, QuickTA) backup exercises in `Practical9.pdf`; Lab 10 (Sorting, Nov 30–Dec 3).
- Past CSC108 exams: library link on the Quercus front page (sign-in required).