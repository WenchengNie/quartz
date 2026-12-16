---
course: CSC108
type: test-prep
test: Final Exam
date: 2026-12-17
tags: [csc108, final, study-guide]
---
# CSC108 Final Exam — Study Guide

> [!info] Official info is out
> Format, aids and coverage below are from the Piazza post **CSC108 Final Exam Information** (Dec 4, 2026) and the exam cover page on Quercus (`Exam2026_FrontPage.pdf`).

## Logistics
- **When:** Thursday, **Dec 17, 2026**, 9–11 AM (from your To-Do; confirm on the official UTM exam schedule linked on Piazza). The cover page says **2 hours**.
- **Where:** RA Gym A/B; DV Gym C (from your To-Do; confirm your room by surname on the official schedule).
- **Aids:** **none**. An API sheet comes with the exam; it's posted on Quercus (`API_Exam.pdf`, 6 pages), so learn what's on it beforehand.
- **PCRS still due:** Week 12 Prepare (Dec 1, noon), Week 11 Practice/Perform (Dec 3, 11:59 PM), Week 12 Practice & Perform (Dec 8, 11:59 PM). The Week 12 module ends with "we will likely release one more module for Final Exam practice" — not out yet (as of Nov 28).

> [!warning] You need at least 40% on the exam to pass the course
> Otherwise the final mark is set no higher than 47.

- **No clarification questions** are answered during the exam. If a question seems ambiguous, write your assumption in the margin.
- Phones, smart watches and calculators go in the sealed bag provided, under your desk.

### Review session and office hours
| When | What | Where |
|---|---|---|
| Mon 7 Dec | no lecture for LEC0101/0102; 2 hours of office hours instead, anyone welcome | LEC0101/0102 lecture room |
| Tue 8 Dec | no lectures for any section | — |
| **Wed 9 Dec, 2–3 PM** | **Exam Jam review**: logistics, then questions from a mock exam (slides and mock exam now on Quercus) | IB110 or Zoom |
| Thu 10 Dec, 1–2 PM | Engineer | DH 3013 |
| Fri 11 Dec, 10–11 AM | Engineer | Zoom |
| Mon 14 Dec, 12–1 PM | Engineer | Zoom |
| Mon 14 Dec, 2–5 PM | Piunno | CC 4006 |
| Tue 15 Dec, 1–3 PM | Piunno | CC 4006 |
| Tue 15 Dec, 6–7 PM | Engineer | Zoom |
| Wed 16 Dec, 6–7 PM | Engineer | Zoom |

Zoom links are in the Piazza posts.

## Format
- **26 questions, 80 points, 34 pages** (including the cover, scrap pages and reference pages; the scrap and reference pages at the back can be detached).
- Short answer, multiple choice (including **select all**), fill in the blanks, and programming.

## Coverage
**Cumulative: everything from Week 1 to Week 12 is testable.** The teaching team recommends redoing exercises (lecture tasks, labs, PCRS) over re-reading notes.

What's been taught since Test 2 (Nov 12):

| Week | Topic | Note |
|---|---|---|
| 9 | Testing (choosing test cases), Lazy Literature part 2 | [[W09B - Testing - Choosing Test Cases\|Testing - Choosing Test Cases]], [[W08C - Lazy Literature (Random Text Generation)\|Lazy Literature (Random Text Generation)]] |
| 10 | unittest, regex | [[W09 - Testing with unittest and Mutation\|Testing with unittest and Mutation]], [[W09 - Regular Expressions\|Regular Expressions]] |
| 10–11 | Selection, insertion, bubble sort | [[W10 - Sorting Algorithms (Selection, Insertion, Bubble)\|Sorting Algorithms (Selection, Insertion, Bubble)]] |
| 11 | Timing and time complexity; best/worst-case sort analysis | [[W11 - Time Complexity and Big-Oh\|Time Complexity and Big-Oh]], [[W11 - PCRS Practice - Sorting Analysis and Run Time\|PCRS Practice - Sorting Analysis and Run Time]] |
| 11 | Linear and binary search (PCRS) | [[W11 - Searching (Linear and Binary Search)\|Searching (Linear and Binary Search)]] |
| 12 | Classes, `__init__`, `__str__`, `__eq__`, classes that interact (PCRS) | [[W12 - Classes and Object Oriented Programming\|Classes and Object Oriented Programming]] |
| 12 | Private variables, `__repr__`, operator magic methods, inheritance (lectures) | [[W12C - Magic Methods and Class Inheritance\|Magic Methods and Class Inheritance]] |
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

# inheritance: the child calls the parent's __init__
class NamedPoint(Point):
    def __init__(self, x: int, y: int, name: str) -> None:
        super().__init__(x, y)         # or: Point.__init__(self, x, y)
        self.name = name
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
11. `print(obj)` falls back to `__repr__` when there is no `__str__`.

## Practice materials
**Practice questions and links to past tests: [[CSC108 Final Exam Problem Set]].**
- PCRS Week 10–12 quests (worked answers in the notes above); Lab 9 (Regex, QuickTA) backup exercises in `Practical9.pdf`; Lab 10 (Sorting, Nov 30–Dec 3).
- Past CSC108 exams: library link on the Quercus front page (sign-in required).
- **New (Dec 9), Quercus front page, Week 12 ➜ Dec 9 Exam Jam:** **Mock Exam** (`CSC108_Mock_Final.pdf`) and **Exam Jam Slides** (`Final_Exam_Review_Lecture_Slides (2).pdf`). Not downloaded yet; open them on Quercus.
- On the Quercus front page (not downloaded yet): `Files_Worksheet.pdf`, `Dictionaries.pdf`, `REGEX_worksheet.pdf`, `API_Exam.pdf`, and the Lab 10 instructions and starter code.
