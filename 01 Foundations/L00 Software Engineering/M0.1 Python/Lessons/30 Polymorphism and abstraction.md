---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=10980s"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 30. Polymorphism and abstraction

*Stage 5, Classes and objects · Topic 30 of 53*

**In one sentence:** polymorphism means that the same call works on different objects, and each object does it in its own way.

**Why you need it:** you can add a new kind of object without changing the code that uses it. This is how AI apps switch from one model or database to another.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/Mf2RdpEiXjU/mqdefault.jpg)](https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=10980s)
>
> - [Object-oriented Python](https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=10980s) · CampusX · the last hour (from about 3:03)
>
> Read more: [official docs](https://docs.python.org/3/library/abc.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Polymorphism** | One call, different behaviour. The word means "many forms" |
| **Interface** | The methods that an object promises to have |
| **Duck typing** | Python checks if the method exists, not which class the object has |
| **Abstract class** | A class that only describes an interface. You cannot create objects from it |
| **Abstract method** | A method that every child must write |
| **Special method** | A method with two underscores on each side, like `__len__`. Python calls it for you |

## 1. One call, different behaviour

```python
class Square:
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

class Rectangle:
    def __init__(self, w, h):
        self.w = w
        self.h = h

    def area(self):
        return self.w * self.h

for shape in [Square(3), Rectangle(2, 4)]:
    print(shape.area())
```

```text
9
8
```

| Round | `shape` is a | Python runs |
| --- | --- | --- |
| 1 | `Square` | `Square.area` |
| 2 | `Rectangle` | `Rectangle.area` |

The loop does not know which shape it has. It only calls `area()`.

You have used this already: `len("hi")` and `len([1, 2])` are the same call on different types.

## 2. Why it is better than many `if`s

```mermaid
flowchart LR
    subgraph X["With if"]
        F["total_area()"]:::r --> F1["if square ...<br/>elif rectangle ...<br/>elif circle ..."]:::r
    end
    subgraph Y["With polymorphism"]
        G["total_area()"]:::g --> G1["shape.area()"]:::g
        G1 --> S1["Square"]:::b & S2["Rectangle"]:::b & S3["Circle: new"]:::y
    end
    X ~~~ Y
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

| You add a new shape | With `if` | With polymorphism |
| --- | --- | --- |
| What you change | Every function that has the `if` list | Nothing. You only write the new class |
| Risk | You forget one place | Small |

**Rule:** if you check the type of an object again and again to decide what to do, move the work into a method of each class.

## 3. Duck typing

`Square` and `Rectangle` have no common parent, and it still works. Python only needs an `area` method. The name comes from a saying: if it walks like a duck and sounds like a duck, treat it as a duck.

But if the method is missing, you find out late, when the line runs:

```python
class Circle:
    pass

shapes = [Circle()]
for shape in shapes:
    print(shape.area())
```

```text
AttributeError: 'Circle' object has no attribute 'area'
```

## 4. Make a promise: abstract classes

An abstract class says which methods every child must have. If one is missing, you cannot create the object.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    pass

Circle()
```

```text
TypeError: Can't instantiate abstract class Circle without an implementation for abstract method 'area'
```

(The exact words depend on your Python version. "Instantiate" means "create an object".)

Now with the method:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

    def describe(self):
        return f"area is {self.area()}"

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

print(Square(3).describe())
```

```text
area is 9
```

An abstract class can also have normal methods, like `describe`. All children get them.

| | Duck typing | Abstract class |
| --- | --- | --- |
| Needs a common parent? | No | Yes |
| A missing method fails | When the method is called | When the object is created |
| Good for | Small programs, simple cases | Several people or many classes, where the rules must be clear |

**Abstraction** is the idea behind this: the user of `Shape` knows **what** it can do, and does not need to know **how**.

## 5. Make your objects work with `len`, `==` and `+`

Python's own operators use special methods. If you write the method, the operator works with your class.

```python
class Playlist:
    def __init__(self, songs):
        self.songs = songs

    def __len__(self):
        return len(self.songs)

    def __eq__(self, other):
        if not isinstance(other, Playlist):
            return NotImplemented
        return self.songs == other.songs

    def __add__(self, other):
        return Playlist(self.songs + other.songs)

a = Playlist(["x", "y"])
b = Playlist(["x", "y"])
print(len(a))
print(a == b)
print(len(a + b))
```

```text
2
True
4
```

| You write | Python calls |
| --- | --- |
| `len(a)` | `a.__len__()` |
| `a == b` | `a.__eq__(b)` |
| `a + b` | `a.__add__(b)` |

Without `__eq__`, `a == b` would be `False`. By default, Python only asks: is it the same object?

`NotImplemented` tells Python "I cannot compare with this type". Then `a == 5` gives `False`, and not an error.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| Child method has another name, `get_area` | The common call `area()` fails | Use exactly the same name and parameters |
| `@abstractmethod` without `ABC` | Python does not check anything | `class Shape(ABC):` |
| Writing `__eq__` only | You cannot put the object in a set, or use it as a dictionary key | Add `__hash__`, or use a frozen dataclass (next note) |
| An abstract class with only one child | More code, no benefit | Add it when you have a second child |

## In AI work

Your app should not depend on one company's model. Put each model in its own class with the same method:

```python
from abc import ABC, abstractmethod

class Model(ABC):
    @abstractmethod
    def reply(self, prompt):
        pass

class ShortModel(Model):
    def reply(self, prompt):
        return prompt[:4]

class LoudModel(Model):
    def reply(self, prompt):
        return prompt.upper()

def answer(model, question):
    return model.reply(question.strip())

print(answer(ShortModel(), " what is RAG? "))
print(answer(LoudModel(), " what is RAG? "))
```

```text
what
WHAT IS RAG?
```

In a real app, the two classes would call two different APIs. `answer` never changes. In tests, you use a fake model that costs nothing.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> class Cat:
>     def sound(self):
>         return "meow"
>
> class Robot:
>     def sound(self):
>         return "beep"
>
> for x in [Robot(), Cat()]:
>     print(x.sound())
> ```
>
> > [!success]- Answer
> > ```text
> > beep
> > meow
> > ```
> >
> > There is no common parent. Both objects have a `sound` method, and that is enough.
>
> **2. Fix it.** `TypeError: Can't instantiate abstract class Csv ...`. Why?
>
> ```python
> from abc import ABC, abstractmethod
>
> class Reader(ABC):
>     @abstractmethod
>     def read(self):
>         pass
>
> class Csv(Reader):
>     def load(self):
>         return "rows"
>
> print(Csv().read())
> ```
>
> > [!success]- Answer
> > ```python
> > from abc import ABC, abstractmethod
> >
> > class Reader(ABC):
> >     @abstractmethod
> >     def read(self):
> >         pass
> >
> > class Csv(Reader):
> >     def read(self):
> >         return "rows"
> >
> > print(Csv().read())
> > ```
> >
> > The parent promises a method called `read`. The child wrote `load`, so `read` was still missing.
>
> **3. Fill the gap.** Make `len(box)` work.
>
> ```python
> class Box:
>     def __init__(self, items):
>         self.items = items
>
>     def ___(self):
>         return len(self.items)
>
> print(len(Box([1, 2, 3])))
> ```
>
> > [!success]- Answer
> > `__len__`
> >
> > `len(box)` calls `box.__len__()`.
>
> **4. Make it, from a blank file.** Exercise 30 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is polymorphism?
> The same call works on different objects, and each does it in its own way.

> [!question]- What is duck typing?
> Python checks if the object has the method. Its class does not matter.

> [!question]- What does an abstract class give you?
> A check: you cannot create a child object that misses a required method.

## Interview angle

> [!question]- You support one LLM provider today and will add two more. How do you design the code?
> **A strong answer:** I define one interface, for example a `Model` class with a `reply` method. Each provider gets its own class that hides the details of its API. The rest of the app uses only the interface. A new provider is a new class, and the old code does not change.
>
> **Then they ask:** What is this principle called? The **open/closed principle**: open for new classes, closed for changes in the old code. And what is difficult here? Providers have different features, such as tools or streaming. So keep the interface small, and add only what the app needs.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `class A(ABC):` | An abstract class |
| `@abstractmethod` | Every child must write this method |
| `__str__`, `__repr__` | How the object looks as text |
| `__eq__`, `__lt__` | `==` and `<`. With `__lt__`, `sorted` works too |
| `__len__`, `__getitem__`, `__contains__` | `len(x)`, `x[0]`, `a in x` |
| `__call__` | Use an object like a function: `x()` |
| `typing.Protocol` | Describes an interface without a common parent. See topic 45, type hints |

Read more: [abc](https://docs.python.org/3/library/abc.html), [special methods](https://docs.python.org/3/reference/datamodel.html#special-method-names)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[29 Inheritance]] · Next: [[31 Dataclasses]] →
