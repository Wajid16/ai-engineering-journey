---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=3660s"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 28. Encapsulation and static

*Stage 5, Classes and objects · Topic 28 of 53*

**In one sentence:** encapsulation means that a class controls how its data is read and changed, so the data stays correct.

**Why you need it:** if any code can write any value into an object, a wrong value can come from anywhere. If the class checks every change, you only have to look in one place.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/Mf2RdpEiXjU/mqdefault.jpg)](https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=3660s)
>
> - [Object-oriented Python](https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=3660s) · CampusX · the second hour (from about 1:01)
>
> Read more: [official docs](https://docs.python.org/3/tutorial/classes.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Encapsulation** | Keep data and its rules together inside the class |
| **Instance attribute** | Belongs to one object: `self.name` |
| **Class attribute** | Belongs to the class. All objects share it |
| **Property** | A method that you use like an attribute, without brackets |
| **Class method** | A method that receives the class, not an object |
| **Static method** | A normal function that is placed inside a class |

## 1. Class attribute or instance attribute?

```python
class Car:
    wheels = 4

    def __init__(self, color):
        self.color = color

a = Car("red")
b = Car("blue")
print(a.color, a.wheels)
print(b.color, b.wheels)
```

```text
red 4
blue 4
```

| | `wheels` | `color` |
| --- | --- | --- |
| Where is it written? | Directly in the class | In `__init__`, with `self.` |
| How many exist? | One, for the whole class | One for each object |
| Use it for | A value that is the same for all | A value that is different for each |

When you read `a.wheels`, Python looks in the object first. If it is not there, Python looks in the class.

Now watch what assigning does:

```python
class Car:
    wheels = 4

a = Car()
b = Car()
a.wheels = 6
print(a.wheels, b.wheels, Car.wheels)
Car.wheels = 3
print(a.wheels, b.wheels, Car.wheels)
```

```text
6 4 4
6 3 3
```

| Line | In object `a` | In object `b` | In the class |
| --- | --- | --- | --- |
| at the start | nothing | nothing | `wheels = 4` |
| `a.wheels = 6` | `wheels = 6` | nothing | `wheels = 4` |
| `Car.wheels = 3` | `wheels = 6` | nothing | `wheels = 3` |

`a.wheels = 6` did not change the class. It created a new attribute in `a`.

**Rule:** to change a class attribute for all objects, assign to it with the class name.

## 2. The shared list problem

```python
class Team:
    members = []

a = Team()
b = Team()
a.members.append("Ali")
print(b.members)
```

```text
['Ali']
```

There is only one list, and both teams use it. `append` changes that list. It is the same idea as in [[24 Mutability and references]].

**Rule:** create lists, dicts and sets in `__init__`: `self.members = []`.

## 3. Names that say "do not touch"

| Name | Meaning |
| --- | --- |
| `self.temp` | Public. Everyone may use it |
| `self._temp` | Internal. Other code should not use it, but Python does not stop them |
| `self.__temp` | Python changes the name to `_ClassName__temp`, so a child class cannot replace it by accident |

```python
class Safe:
    def __init__(self):
        self.__code = 1234

s = Safe()
print(s._Safe__code)
print(s.__code)
```

```text
1234
AttributeError: 'Safe' object has no attribute '__code'
```

The first `print` can still read the value. So two underscores do not make data secret. They only change the name.

**Rule:** normally use one underscore. Never use underscores to protect a password.

## 4. Check every change: `@property`

You want `t.temp = 90` to fail, because the allowed range is 5 to 30.

```python
class Thermostat:
    def __init__(self, temp):
        self.temp = temp

    @property
    def temp(self):
        return self._temp

    @temp.setter
    def temp(self, value):
        if value < 5 or value > 30:
            raise ValueError("temp must be 5 to 30")
        self._temp = value

t = Thermostat(20)
t.temp = 25
print(t.temp)
t.temp = 90
```

```text
25
ValueError: temp must be 5 to 30
```

`raise` stops the code with an error that you choose. Topic 32 explains it.

| You write | Python runs |
| --- | --- |
| `t.temp` | The method under `@property` |
| `t.temp = 25` | The method under `@temp.setter`, with `value = 25` |
| `self.temp = temp` in `__init__` | Also the setter. So the first value is checked too |

```mermaid
flowchart LR
    W["t.temp = value"]:::y --> S{"setter:<br/>5 to 30?"}:::p
    S -- Yes --> D["self._temp = value"]:::g
    S -- No --> E["ValueError<br/>the old value stays"]:::r
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

The real value is in `_temp`. If the setter wrote `self.temp = value`, it would call itself again and again, until a `RecursionError`.

**Rule:** start with a normal attribute. Change it to a property only when you need a check. The code that uses your class stays the same.

## 5. Class methods and static methods

```python
class Date:
    def __init__(self, day, month):
        self.day = day
        self.month = month

    @classmethod
    def from_text(cls, text):
        day, month = text.split("/")
        return cls(int(day), int(month))

    @staticmethod
    def is_month(n):
        return 1 <= n <= 12

d = Date.from_text("25/12")
print(d.day, d.month)
print(Date.is_month(13))
```

```text
25 12
False
```

`cls` is the class, here `Date`. So `cls(25, 12)` is the same as `Date(25, 12)`.

| Kind | First parameter | Use it for |
| --- | --- | --- |
| Normal method | `self`, the object | Work with one object's data. This is the usual kind |
| `@classmethod` | `cls`, the class | A second way to create an object: `from_text`, `from_file` |
| `@staticmethod` | nothing special | A small helper that needs no object and no class |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `members = []` in the class | All objects share one list | Create it in `__init__` |
| `self.temp = value` inside the `temp` setter | `RecursionError` | `self._temp = value` |
| `t.temp()` for a property | `TypeError` | No brackets: `t.temp` |
| `get_temp()` and `set_temp()` for every attribute | It works, but it is not Python style | A normal attribute, or a property |

## In AI work

Wrong model settings should fail in your code, before you pay for a call. In this example the allowed temperature is 0 to 1:

```python
class Settings:
    def __init__(self, temperature):
        self.temperature = temperature

    @property
    def temperature(self):
        return self._temperature

    @temperature.setter
    def temperature(self, value):
        if not 0 <= value <= 1:
            raise ValueError("temperature must be 0 to 1")
        self._temperature = value

Settings(7)
```

```text
ValueError: temperature must be 0 to 1
```

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> class Cup:
>     size = 200
>
> a = Cup()
> b = Cup()
> a.size = 500
> Cup.size = 300
> print(a.size, b.size)
> ```
>
> > [!success]- Answer
> > ```text
> > 500 300
> > ```
> >
> > `a` has its own `size`. `b` has none, so Python reads the value from the class.
>
> **2. Fix it.** Each basket should have its own items. This prints `['tea']`, but you want `[]`.
>
> ```python
> class Basket:
>     items = []
>
>     def add(self, item):
>         self.items.append(item)
>
> a = Basket()
> b = Basket()
> a.add("tea")
> print(b.items)
> ```
>
> > [!success]- Answer
> > ```python
> > class Basket:
> >     def __init__(self):
> >         self.items = []
> >
> >     def add(self, item):
> >         self.items.append(item)
> >
> > a = Basket()
> > b = Basket()
> > a.add("tea")
> > print(b.items)
> > ```
> >
> > `__init__` runs for each object, so each basket gets a new list.
>
> **3. Fill the gap.** Use `area` without brackets.
>
> ```python
> class Room:
>     def __init__(self, w, h):
>         self.w = w
>         self.h = h
>
>     ___
>     def area(self):
>         return self.w * self.h
>
> print(Room(3, 4).area)
> ```
>
> > [!success]- Answer
> > `@property`
> >
> > The area is calculated each time you read it, so it is always correct, even after `w` changes.
>
> **4. Make it, from a blank file.** Exercise 28 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the difference between a class attribute and an instance attribute?
> All objects share a class attribute. Each object has its own instance attribute.

> [!question]- What does one underscore mean, as in `_temp`?
> "Internal, please do not use it from outside." Python does not stop anyone.

> [!question]- What is `@classmethod` mostly used for?
> A second way to create an object, like `Date.from_text("25/12")`.

## Interview angle

> [!question]- Java programmers write getters and setters for every field. Why not in Python?
> **A strong answer:** In Python I start with a normal attribute. If I need a check later, I change it to a property. The other code still writes `obj.x`, so nothing breaks. Getters for everything would only add code.
>
> **Then they ask:** Is a name with two underscores private? No. Python only changes the name to `_ClassName__x`, to avoid conflicts with child classes. You can still read it.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `x = 5` directly in the class | Class attribute |
| `@property` | Read a method like an attribute |
| `@x.setter` | Run this when someone assigns to `x` |
| `@property` without a setter | Read-only: assigning gives `AttributeError` |
| `@classmethod`, `@staticmethod` | A method with `cls`, a method with neither |

Read more: [class and instance variables](https://docs.python.org/3/tutorial/classes.html#class-and-instance-variables), [property](https://docs.python.org/3/library/functions.html#property)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[27 Classes and objects]] · Next: [[29 Inheritance]] →
