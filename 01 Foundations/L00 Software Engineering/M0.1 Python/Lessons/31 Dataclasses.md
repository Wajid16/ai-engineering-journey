---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=pn5lA5cTGbI"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 31. Dataclasses

*Stage 5, Classes and objects · Topic 31 of 53*

**In one sentence:** a dataclass is a normal class, but Python writes the `__init__`, the `__repr__` and the `__eq__` for you.

**Why you need it:** many classes only keep data. With a dataclass you write the names of the fields and nothing else. You will see it in most modern Python code.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/pn5lA5cTGbI/mqdefault.jpg)](https://www.youtube.com/watch?v=pn5lA5cTGbI)
>
> - [Python dataclasses](https://www.youtube.com/watch?v=pn5lA5cTGbI) · Krish Naik Hindi · 18 min
>
> Read more: [official docs](https://docs.python.org/3/library/dataclasses.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Field** | One piece of data in the class, like `title` |
| **Type hint** | A note that says which type a value should have, like `title: str` |
| **Decorator** | A line with `@` above a function or class. It adds something to it |
| **Frozen** | Cannot be changed after it is created |

## 1. The same class, two ways

The long way:

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __repr__(self):
        return f"Book(title={self.title!r}, pages={self.pages!r})"

    def __eq__(self, other):
        if not isinstance(other, Book):
            return NotImplemented
        return (self.title, self.pages) == (other.title, other.pages)

print(Book("Python", 300))
print(Book("Python", 300) == Book("Python", 300))
```

```text
Book(title='Python', pages=300)
True
```

With a dataclass:

```python
from dataclasses import dataclass

@dataclass
class Book:
    title: str
    pages: int

print(Book("Python", 300))
print(Book("Python", 300) == Book("Python", 300))
```

```text
Book(title='Python', pages=300)
True
```

```mermaid
flowchart LR
    A["You write<br/>title: str<br/>pages: int"]:::b -- "@dataclass" --> B["__init__"]:::g & C["__repr__"]:::g & D["__eq__"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

`title: str` means "`title` should be a string". Every field needs a type hint. Without it, the dataclass does not see the field.

**Rule:** if a class mainly keeps data, make it a dataclass.

## 2. Default values and methods

```python
from dataclasses import dataclass

@dataclass
class Item:
    name: str
    price: float
    count: int = 1

    def total(self):
        return self.price * self.count

print(Item("pen", 2.5))
print(Item("pen", 2.5, count=4).total())
```

```text
Item(name='pen', price=2.5, count=1)
10.0
```

It is still a normal class, so you can add methods.

**Rule:** fields without a default come first. Otherwise you get a `TypeError`.

## 3. A list as a default

You know from [[24 Mutability and references]] that a list as a default value is shared. A dataclass does not allow it:

```python
from dataclasses import dataclass

@dataclass
class Playlist:
    name: str
    songs: list = []
```

```text
ValueError: mutable default <class 'list'> for field songs is not allowed: use default_factory
```

Do what the message says:

```python
from dataclasses import dataclass, field

@dataclass
class Playlist:
    name: str
    songs: list = field(default_factory=list)

a = Playlist("work")
b = Playlist("sport")
a.songs.append("x")
print(a.songs, b.songs)
```

```text
['x'] []
```

`default_factory` is a function that Python calls for each new object. `list()` gives a new empty list each time. Write `list` without brackets, as with `defaultdict(list)`.

## 4. Type hints are not checked

```python
from dataclasses import dataclass

@dataclass
class Book:
    title: str
    pages: int

b = Book("Python", "many")
print(b.pages)
```

```text
many
```

`pages` should be an `int`, but Python accepts the string. Type hints are only information for people and tools.

To check a value yourself, use `__post_init__`. It runs right after the automatic `__init__`:

```python
from dataclasses import dataclass

@dataclass
class Book:
    title: str
    pages: int

    def __post_init__(self):
        if self.pages <= 0:
            raise ValueError("pages must be more than 0")

Book("Python", -5)
```

```text
ValueError: pages must be more than 0
```

For data from outside (users, APIs, models), use Pydantic. It checks all the types for you. That is topic 46.

## 5. Objects that cannot change: `frozen=True`

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: int
    y: int

names = {Point(0, 0): "start"}
print(names[Point(0, 0)])
p = Point(1, 2)
p.x = 5
```

```text
start
dataclasses.FrozenInstanceError: cannot assign to field 'x'
```

Because a frozen object cannot change, Python can calculate a fixed hash for it. So you can use it as a dictionary key or put it in a set, if its fields allow it too. A normal dataclass gives `TypeError: unhashable type`.

To get a changed version, create a new object: `replace(p, x=5)`.

## 6. Which one do I use?

| Situation | Use |
| --- | --- |
| Data with changing or unknown keys, like raw JSON | A dictionary |
| Known fields, inside your own program | A dataclass |
| Known fields, but the data comes from outside | Pydantic (topic 46) |
| Mostly behaviour, little data | A normal class |

Why not always a dictionary? A wrong key such as `book["titel"]` is hard to notice. With `book.titel`, your editor can warn you before you run the code.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `songs: list = []` | `ValueError` | `field(default_factory=list)` |
| `pages = 0` without a type hint | It becomes a class attribute, not a field | `pages: int = 0` |
| Writing your own `__init__` too | Python keeps yours, and does not create the automatic one | Use `__post_init__` |
| Trusting the type hints | Wrong types come in without an error | Check them, or use Pydantic |

## In AI work

In RAG, each search result has a text, a source and a score. A dataclass makes this clear:

```python
from dataclasses import dataclass, asdict

@dataclass(frozen=True)
class Chunk:
    text: str
    source: str
    score: float

chunks = [
    Chunk("Lists can change.", "lists.md", 0.62),
    Chunk("Tuples cannot change.", "tuples.md", 0.91),
]
best = max(chunks, key=lambda c: c.score)
print(best.source)
print(asdict(best))
```

```text
tuples.md
{'text': 'Tuples cannot change.', 'source': 'tuples.md', 'score': 0.91}
```

`c.score` is easier to read than `c[2]`. `asdict` gives a dictionary, which you can save as JSON.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> from dataclasses import dataclass
>
> @dataclass
> class Color:
>     name: str
>     dark: bool = False
>
> a = Color("red")
> b = Color("red")
> print(a)
> print(a == b, a is b)
> ```
>
> > [!success]- Answer
> > ```text
> > Color(name='red', dark=False)
> > True False
> > ```
> >
> > `==` compares the fields. `is` asks if it is the same object, and these are two objects.
>
> **2. Fix it.** `TypeError: non-default argument 'email' follows default argument`.
>
> ```python
> from dataclasses import dataclass
>
> @dataclass
> class Person:
>     active: bool = True
>     email: str
>
> print(Person(email="a@b.c"))
> ```
>
> > [!success]- Answer
> > ```python
> > from dataclasses import dataclass
> >
> > @dataclass
> > class Person:
> >     email: str
> >     active: bool = True
> >
> > print(Person(email="a@b.c"))
> > ```
> >
> > Fields without a default come first, the same as function parameters.
>
> **3. Fill the gap.** Each student needs a separate, empty dictionary of marks.
>
> ```python
> from dataclasses import dataclass, field
>
> @dataclass
> class Student:
>     name: str
>     marks: dict = ___
>
> print(Student("Ali"))
> ```
>
> > [!success]- Answer
> > `field(default_factory=dict)`
> >
> > Python calls `dict()` for each new student.
>
> **4. Make it, from a blank file.** Exercise 31 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Which three methods does `@dataclass` write for you?
> `__init__`, `__repr__` and `__eq__`.

> [!question]- How do you give a field an empty list as default?
> `field(default_factory=list)`

> [!question]- Does a dataclass check the types?
> No. Use `__post_init__` or Pydantic.

## Interview angle

> [!question]- Dataclass or Pydantic: how do you choose?
> **A strong answer:** For data that my own code creates, a dataclass: it is in the standard library and it is light. For data from outside, like an API request or a model's reply, Pydantic: it checks and converts the types, and reports clear errors.
>
> **Then they ask:** What does `frozen=True` give you? The object cannot change after it is created. It is safer to share, and it can be a dictionary key. But a list inside a frozen object can still change.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `@dataclass` | Create `__init__`, `__repr__`, `__eq__` |
| `@dataclass(frozen=True)` | The object cannot change |
| `@dataclass(order=True)` | `<` and `sorted` work. It compares the fields from first to last |
| `@dataclass(slots=True)` | Uses less memory. You cannot add new attributes later |
| `asdict(obj)` | Make a dictionary |
| `replace(obj, x=5)` | A copy with one field changed |

Read more: [dataclasses](https://docs.python.org/3/library/dataclasses.html), [mutable default values](https://docs.python.org/3/library/dataclasses.html#mutable-default-values)

> [!success] That's Stage 5
> You can model a real thing in code, and explain when a class is the right choice. Next: errors, files and the outside world.

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[30 Polymorphism and abstraction]] · Next in the [[01 Foundations/L00 Software Engineering/M0.1 Python/Roadmap|Roadmap]]: topic 32, Exceptions, modules and packages
