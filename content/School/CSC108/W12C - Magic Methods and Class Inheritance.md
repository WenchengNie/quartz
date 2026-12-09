---
course: CSC108
lecture: OOP Parts 1-3
date: 2026-12-04
tags:
  - csc108
  - oop
  - classes
  - magic-methods
  - inheritance
  - after-tt2
week: W12C
---
# W12C — Magic Methods and Class Inheritance

> [!info] From the lecture slides *Object Oriented Programming Part 1, 2 and 3* on Quercus. Class basics, `__str__` and `__eq__` are in [[W12 - Classes and Object Oriented Programming|Classes and Object Oriented Programming]]; this note adds what the lectures cover beyond PCRS. Part 3 is the last lecture with new material.

## Three words from Part 1

| Word | Meaning |
|---|---|
| **Instantiation** | memory is allocated for an object |
| **Initialization** | values are put into that object's memory |
| **Declaration** | you tell the program there will be an object of a given type with a given name |

An object's data are called **fields**, **members** or **attributes**; its functions are **methods**.

> [!warning] Equal values, different objects
> Without `__eq__`, `Point(2, 3) == Point(2, 3)` is `False`: two different objects. After `q = p`, both names refer to the **same** object, so `q.x = 1` also changes `p.x`, and `p == q` is `True` (aliasing).

### Why use a class?
| Storing students as | Problems (slides) |
|---|---|
| nested lists | must memorize attribute order; finding a student is hard; `data[3]` has no meaningful name; hard to compare; can't support several types of students |
| dictionary of lists | must memorize attribute order; hard to compare; can't support several types of students |
| dictionary of dictionaries | messy to manage and read; hard to modify |

## Private variables and accessor methods
```python
class ClickCounter:
    def __init__(self) -> None:
        self._value = 0

    def get_value(self) -> int:
        return self._value

    def click(self) -> None:
        self._value = self._value + 1

    def reset(self) -> None:
        self._value = 0
```
```python
>>> x = ClickCounter()
>>> x.click()
>>> x.click()
>>> x.click()
>>> x.get_value()
3
>>> x.reset()
>>> x.get_value()
0
```

| Name | Convention |
|---|---|
| `_var` | **private** instance variable: don't touch it from outside the object, use accessor methods |
| `__method__` | a built-in method name that Python recognizes, like `__init__` |

## `__repr__` vs `__str__`

| | `__repr__` | `__str__` |
|---|---|---|
| Used when | the object is **displayed** in the console (`>>> p`) | the object is **printed** (`print(p)`) |
| Should be | unambiguous | can be more user-friendly |
| If missing | you see something like `<__main__.Fraction object at 0x10ef30b70>` | Python uses `__repr__` instead |

> [!example] Lecture question: what does this print?
> ```python
> class Thing:
>     def __init__(self, a: int, b: int):
>         self.val = a * b
>
>     def __repr__(self) -> str:
>         return f'Thing({self.val + 2})'
>
> t = Thing(4, 5)
> print(t)
> ```
> There is no `__str__`, so `print` uses `__repr__`. `self.val` is `20`, so it prints `Thing(22)`.

## Operator table

| Binary | Method | Comparison | Method | Unary | Method |
|---|---|---|---|---|---|
| `+` | `__add__` | `<` | `__lt__` | `-` | `__neg__` |
| `-` | `__sub__` | `<=` | `__le__` | `abs` | `__abs__` |
| `*` | `__mul__` | `==` | `__eq__` | `~` | `__invert__` |
| `**` | `__pow__` | `!=` | `__ne__` | | |
| `//` | `__floordiv__` | `>` | `__gt__` | | |
| `/` | `__truediv__` | `>=` | `__ge__` | | |

> [!example] Lecture question: which is `True`?
> ```python
> def __eq__(self, other: Account) -> bool:
>     return self.gold == 0 and other.gold == 5
> ```
> Only `Account(0) == Account(5)`. `==` does whatever `__eq__` says, so here even `Account(0) == Account(0)` is `False`. The **left** object is `self`, the **right** one is `other`.

## Inheritance
A class can **inherit** from another class: its members (data and methods) are transferred to the new class.

- **Child** class (or **sub**class): the one that inherits.
- **Parent** class (or **base** / **super** class): the one it inherits from.

```python
class Person:
    def __init__(self, name: str, age: int) -> None:
        self.name = name
        self.age = age

    def __str__(self) -> str:
        return f"Hi, I'm {self.name} and I am a Person! " + \
               f"I'm {self.age} years old."


class Student(Person):                     # Student inherits from Person
    def __init__(self, name: str, age: int, gpa: float, sid: int) -> None:
        Person.__init__(self, name, age)   # or: super().__init__(name, age)
        self.CGPA = gpa
        self.ID = sid
```

> [!example] Step by step: `s = Student('Minerva', 20, 3.9, 1234)`
> 1. Python creates a `Student` object and calls `Student.__init__`.
> 2. That calls `Person.__init__`, which sets `name` and `age`.
> 3. Then `CGPA` and `ID` are set.
> 4. `print(s)`: `Student` has no `__str__`, so the one inherited from `Person` runs: `Hi, I'm Minerva and I am a Person! I'm 20 years old.`

> [!warning] `self` with the two forms
> `Person.__init__(self, name, age)` **needs** `self`. `super().__init__(name, age)` must **not** have it.

Abstraction, encapsulation, more inheritance, overriding/overloading and polymorphism are named in the slides as topics for **other** CS courses, not CSC108.

## Practice from the slides

**1. `passing` and `find_student`** (Part 1, Tasks 2 and 3)

> [!success]- Solution
> ```python
> def passing(students: list[Student], grade: int) -> list[Student]:
>     '''Return a list of Students with CGPA >= grade.'''
>     result = []
>     for student in students:
>         if student.CGPA >= grade:
>             result.append(student)      # student.name for the list[str] version
>     return result
>
> def find_student(students: list[Student], name: str) -> bool:
>     '''Return True when there is a Student in students
>     that has student.name == name.'''
>     for student in students:
>         if student.name == name:
>             return True
>     return False
> ```

**2. `Fraction`** (Part 3, Task 1): write `__repr__`, `__add__`, `__mul__` and `__eq__`.

> [!success]- Solution
> My own version; the slides use skeleton code that isn't in the PDF. It doesn't reduce fractions.
> ```python
> from __future__ import annotations
>
> class Fraction:
>     def __init__(self, numer: int, denom: int) -> None:
>         self.numer = numer
>         self.denom = denom
>
>     def __repr__(self) -> str:
>         return f'{self.numer} / {self.denom}'
>
>     def __add__(self, other: Fraction) -> Fraction:
>         return Fraction(self.numer * other.denom + other.numer * self.denom,
>                         self.denom * other.denom)
>
>     def __mul__(self, other: Fraction) -> Fraction:
>         return Fraction(self.numer * other.numer, self.denom * other.denom)
>
>     def __eq__(self, other: Fraction) -> bool:
>         return self.numer * other.denom == other.numer * self.denom
> ```
> `Fraction(1, 2) + Fraction(1, 3)` shows `5 / 6`, and `Fraction(1, 2) == Fraction(2, 4)` is `True`.

Also in the slides: the `Firework` and `Course` classes (Part 2, Tasks 1 and 2).

Related: [[W12 - Classes and Object Oriented Programming|Classes and Object Oriented Programming]] · [[W05 - Aliasing, Loops and Operators|Aliasing, Loops and Operators]] · [[CSC108 Final Exam Study Guide]]
