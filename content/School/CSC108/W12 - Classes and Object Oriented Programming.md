---
course: CSC108
lecture: PCRS
date: 2026-11-28
tags:
  - csc108
  - pcrs
  - oop
  - classes
  - after-tt2
week: W12
---
# W12 — Classes and Object Oriented Programming

> [!info] From PCRS **Week 12 Prepare** (*Creating a New Type*, *Plugging Into Python Syntax*, *Writing Special Method `__str__`*, *Writing Classes that Interact*, *Week 12 Prepare Exercise*) and **Week 12 Practice & Perform** (*Classes: basic questions*). The Week 12 lectures (Dec 2 and Dec 4) aren't posted yet.

## Vocabulary
- A **class** is a new type. It describes the **features** (instance variables) and **behaviour** (methods) its objects will have.
- An **object** is an **instance** of a class. "Object" and "instance" mean the same thing.
- An **instance variable** is a variable stored inside an object: `self.loonies`.
- A **method** is a function defined inside a class. Its first parameter is always `self`, the object the method was called on.

> [!warning] Not true
> "A class is an object of an instance" is backwards.

## A complete class: `CashRegister`
```python
class CashRegister:
    """A cash register holding loonies ($1), toonies ($2), fives, tens and
    twenties.
    """

    def __init__(self, loonies: int, toonies: int, fives: int, tens: int,
                 twenties: int) -> None:
        """Initialize a new cash register with the given number of each
        denomination.

        >>> reg = CashRegister(5, 5, 5, 5, 5)
        >>> reg.loonies
        5
        """
        self.loonies = loonies
        self.toonies = toonies
        self.fives = fives
        self.tens = tens
        self.twenties = twenties

    def get_total(self) -> int:
        """Return the total amount of cash in this register.

        >>> reg = CashRegister(5, 5, 5, 5, 5)
        >>> reg.get_total()
        190
        """
        return (self.loonies + self.toonies * 2 + self.fives * 5 +
                self.tens * 10 + self.twenties * 20)

    def add(self, count: int, denomination: str) -> None:
        """Add count items of denomination to this register.

        >>> reg = CashRegister(5, 5, 5, 5, 5)
        >>> reg.add(2, 'toonies')
        >>> reg.toonies
        7
        """
        if denomination == 'loonies':
            self.loonies += count
        elif denomination == 'toonies':
            self.toonies += count
        elif denomination == 'fives':
            self.fives += count
        elif denomination == 'tens':
            self.tens += count
        elif denomination == 'twenties':
            self.twenties += count

    def remove(self, count: int, denomination: str) -> None:
        """Remove count items of denomination from this register."""
        self.add(-count, denomination)

    def __eq__(self, other: 'CashRegister') -> bool:
        """Return True iff this register has the same total as other."""
        return self.get_total() == other.get_total()

    def __str__(self) -> str:
        """Return a string representation of this register."""
        return 'CashRegister: ${0} ({1}, {2}, {3}, {4}, {5})'.format(
            self.get_total(), self.loonies, self.toonies, self.fives,
            self.tens, self.twenties)
```

> [!example] Using it
> ```python
> register = CashRegister(0, 5, 0, 0, 2)   # 5 toonies + 2 twenties = $50
> register.remove(2, 'twenties')           # $10
> register.add(1, 'fives')                 # $15
> register.get_total()                     # 15
> ```

> [!tip] Calling methods
> `register.add(1, 'fives')` is shorthand for `CashRegister.add(register, 1, 'fives')`. Python passes the object as `self` **for you**, so never pass it again: `khaled.add_phone_number('555-1111')` ✔, `khaled.add_phone_number(khaled, '555-1111')` ✘.

## What `CashRegister(1, 2, 3, 4, 5)` does
1. Create an object of type `CashRegister`.
2. Call that object's `__init__` method, which creates the instance variables inside it.
3. Produce that object's **memory address**.

`__init__` returns `None`. It does **not** create the object (step 1 already did) and does **not** return the address (step 3 does).

```python
reg1 = CashRegister(1, 2, 3, 4, 5)   # say this object is at id3
reg2 = CashRegister(5, 4, 3, 2, 1)   # at id7
```
- `reg1` **contains** memory address `id3`, i.e. it **refers to** the object at `id3`.
- `reg1.loonies` and `reg2.twenties` are both `1`.
- Each object has its **own** instance variables: making `reg2` doesn't change `reg1`.

> [!tip] Better design
> Instead of five variables and a long `if/elif`, store one `dict[str, int]` (`{'loonies': 0, 'toonies': 5, ...}`). Then `add` is one line: `self.denominations[denomination] += count`.

## Special methods ("plugging into Python syntax")
Special methods have **two underscores on both sides** (`__floor__` ✔; `__floor`, `floor__`, `_floor_` ✘). Python calls them when you use ordinary syntax:

| You write | Python calls |
|---|---|
| `CashRegister(...)` | `__init__` |
| `x + y` | `x.__add__(y)` |
| `x // y` | `x.__floordiv__(y)` |
| `float(x)` | `x.__float__()` |
| `x == y` | `x.__eq__(y)` |
| `str(x)`, `print(x)`, `'{0}'.format(x)` | `x.__str__()` |

### `__eq__`
Without `__eq__`, `==` compares **memory addresses** (same as `is`). The version above says two registers are equal when their totals match. A **stricter** version (same number of each coin and bill):
```python
def __eq__(self, other: 'CashRegister') -> bool:
    return (self.loonies == other.loonies and self.toonies == other.toonies
            and self.fives == other.fives and self.tens == other.tens
            and self.twenties == other.twenties)
```

### `__str__`
- Must **return** a `str`. It must not `print`.
- Without `__str__`, `str(obj)` gives the object's **type and memory address**, e.g. `'<__main__.Contact object at 0x10...>'`.
- `str(reg)`, `print(reg)` and `'A cash register: {0}'.format(reg)` all call `__str__`. `reg == reg` calls `__eq__`, not `__str__`.

`str.format` fills numbered placeholders with its arguments:
```python
def __str__(self) -> str:
    return 'Clock: {0} hours, {1} minutes, {2} seconds'.format(
        self.hours, self.minutes, self.seconds)
# 'Clock: 10 hours, 32 minutes, 15 seconds'
```
`{0}` three times would repeat the hours; `format('Clock: {0} ...', ...)` (the built-in) isn't the string method.

> [!example] Week 12 Practice: which `__str__` makes `print(Study())` show `None`?
> ```python
> class Study:
>     def __init__(self) -> None:
>         self.results = "None"
>
>     def __str__(self) -> str:
>         return self.results
> ```
> ✘ `__print__` (not a real special method) · ✘ a `__str__` that prints instead of returning · ✘ `def __str__():` (no `self`, and `results` alone is undefined).

> [!example] `print` uses `__str__`
> ```python
> class Dinglehopper:
>     def __init__(self, first: int) -> None:
>         self.first = first
>
>     def __str__(self) -> str:
>         return str(self.first)
>
> i1 = Dinglehopper(5)
> i2 = Dinglehopper(3)
> print(i1)   # 5
> ```

## Example: `Contact`
```python
class Contact:
    """A contact with a first name, a last name, and an email address."""

    def __init__(self, first_name: str, last_name: str,
                 email_address: str) -> None:
        self.first_name = first_name
        self.last_name = last_name
        self.email_address = email_address

    def add_phone_number(self, telephone_num: str) -> None:
        """Add phone number telephone_num for this contact."""
        self.phone_number = telephone_num

    def __str__(self) -> str:
        return '{0} {1} <{2}>'.format(self.first_name, self.last_name,
                                      self.email_address)

tom = Contact('Tom', 'Fairgrieve', 'tom@example.com')
print(tom.email_address)          # tom@example.com   (not tom.self.email_address, not tom[2])
tom.add_phone_number('555-1111')  # creates a new instance variable phone_number
str(tom)                          # 'Tom Fairgrieve <tom@example.com>'
```
Methods can create **new** instance variables (`add_phone_number` does), but it's cleaner to create all of them in `__init__`.

## Ways to build an object with `a = 3`, `b = 4`
```python
# ✔ The usual way
class MyVeryOwnClass:
    def __init__(self, val1: int, val2: int) -> None:
        self.a = val1
        self.b = val2

my_instance = MyVeryOwnClass(3, 4)
```
```python
# ✔ Also works: assign instance variables from outside
class MyVeryOwnClass:
    def __init__(self) -> None:
        return

my_instance = MyVeryOwnClass()
my_instance.a = 3
my_instance.b = 4
```
✘ `def __init__(val1, val2)` with no `self`: `MyVeryOwnClass(3, 4)` passes **three** arguments (the object, 3, 4), so it raises `TypeError`. Also `a = val1` without `self.` makes a **local** variable that disappears when `__init__` ends.

## Classes that interact
An instance variable can refer to an object of **another** class, or a list of them.
```python
class Song:
    """A song."""

    def __init__(self, artist: str, title: str, minutes: int,
                 seconds: int) -> None:
        self.artist = artist
        self.title = title
        self.minutes = minutes
        self.seconds = seconds

    def __str__(self) -> str:
        return '{0}, {1} ({2}:{3:02d})'.format(self.artist, self.title,
                                               self.minutes, self.seconds)


class Playlist:
    """A list of songs."""

    def __init__(self, title: str) -> None:
        self.title = title
        self.songs = []

    def add(self, song: Song) -> None:
        """Add song to this playlist."""
        self.songs.append(song)


s = Song('Rose Cousins', 'Go First', 3, 23)
print(s.artist)              # Rose Cousins
print(s)                     # Rose Cousins, Go First (3:23)

p = Playlist('More Canadian Favourites')
p.add(Song('Dallas Green', 'The Grand Optimist', 4, 6))
print(p.songs[0].title)      # The Grand Optimist
```
Read chained dots left to right: `p.songs` is a list, `[0]` is a `Song`, `.title` is its title.

> [!example] A course with two instructors
> ```python
> class Instructor:
>     def __init__(self, name: str, school: str) -> None:
>         self.name = name
>         self.school = school
>
> class Course:
>     def __init__(self, title: str) -> None:
>         self.title = title
>         self.faculty = []
> ```
> ✔ Append two `Instructor`s to `ltp.faculty`, **or** assign `ltp.faculty = [Instructor('Jen', 'UofT'), Instructor('Paul', 'UofT')]`.
> ✘ `ltp.faculty = Instructor(...)` twice: the second assignment **replaces** the first, and `faculty` is no longer a list.

> [!example] Evaluate the expressions
> ```python
> class CashRegister:
>     def __init__(self, denoms: dict[str, int], cashier: 'Employee') -> None:
>         self.denominations = denoms
>         self.cashier = cashier
>
> class Employee:
>     def __init__(self, name: str, age: int) -> None:
>         self.first_name = name
>         self.age = age
>
> c1 = CashRegister({'loonies': 5, 'toonies': 12}, Employee('John', 17))
> ```
> - `c1.cashier.age < c1.denominations['toonies']` → `17 < 12` → **False**
> - `len(c1.denominations) == 2` → **True**
> - `sum(c1.denominations.values()) == c1.cashier.age` → `17 == 17` → **True**

## Tracing method calls (Week 12 Practice)
```python
class Pile:
    def __init__(self) -> None:
        self.l = []

    def scrape(self) -> object:
        return self.l.pop()        # removes the LAST item

    def pour(self, v: object) -> None:
        self.l.append(v)

s = Pile()
s.pour(1)
s.pour(2)
s.scrape()
s.l          # [1]
```
```python
class Line:
    def __init__(self) -> None:
        self.l = []

    def wait(self, v: object) -> None:
        self.l.append(v)

    def next(self) -> None:
        self.l.pop(0)              # removes the FIRST item

q = Line()
for i in range(5):
    q.wait(i)
q.next()
q.l          # [1, 2, 3, 4]
```
`Pile` behaves like a **stack** (last in, first out). `Line` behaves like a **queue** (first in, first out). Note `q.next()` is outside the loop, so it runs once.

## Bonus (not tested)
PCRS has a video on *Dealing with Exceptional Situations* (`try`/`except`), marked "Bonus material! Will not be tested."

Related: [[W12 - Default Parameters and Functions as Arguments|Default Parameters and Functions as Arguments]] · [[W05 - Aliasing, Loops and Operators|Aliasing, Loops and Operators]] · [[W07C - Dictionaries|Dictionaries]]
