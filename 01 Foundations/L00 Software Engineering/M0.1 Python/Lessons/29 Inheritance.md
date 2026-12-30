---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=7320s"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 29. Inheritance

*Stage 5, Classes and objects · Topic 29 of 53*

**In one sentence:** with inheritance, a new class gets all the methods of an existing class, and can add or change some.

**Why you need it:** many libraries expect it. In Pydantic you write `class User(BaseModel)`, and in PyTorch `class MyModel(nn.Module)`. You also need to know when **not** to use it, and interviewers ask about that.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/Mf2RdpEiXjU/mqdefault.jpg)](https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=7320s)
>
> - [Object-oriented Python](https://www.youtube.com/watch?v=Mf2RdpEiXjU&t=7320s) · CampusX · the third hour (from about 2:02)
>
> Read more: [official docs](https://docs.python.org/3/tutorial/classes.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Parent class** | The class you inherit from. Also: base class, superclass |
| **Child class** | The class that inherits. Also: subclass |
| **Override** | Write a method in the child that has the same name as in the parent |
| **`super()`** | Gives access to the parent's methods |
| **Composition** | One object keeps another object inside it and uses it |

## 1. Get everything from the parent

```python
class Document:
    def __init__(self, name):
        self.name = name

    def info(self):
        return f"file: {self.name}"

class Pdf(Document):
    def pages(self):
        return 10

p = Pdf("guide.pdf")
print(p.info())
print(p.pages())
```

```text
file: guide.pdf
10
```

`Pdf(Document)` means: `Pdf` is a child of `Document`. We did not write `__init__` or `info` in `Pdf`, but `p` has both.

## 2. Change a method: override

```python
class Document:
    def __init__(self, name):
        self.name = name

    def info(self):
        return f"file: {self.name}"

class Image(Document):
    def info(self):
        return f"image: {self.name}"

print(Document("a.txt").info())
print(Image("cat.png").info())
```

```text
file: a.txt
image: cat.png
```

Python looks for the method in this order and uses the first one it finds:

```mermaid
flowchart LR
    O["Image object<br/>.info()"]:::y --> I["1. Image"]:::g --> D["2. Document"]:::b --> B["3. object<br/>the parent of every class"]:::p
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

`info` is in `Image`, so Python stops there. `__init__` is not in `Image`, so Python finds it in `Document`.

**Rule:** the child's method wins.

## 3. Add to the parent's method: `super()`

Often you want the parent's work **and** something more.

```python
class Document:
    def __init__(self, name):
        self.name = name

    def info(self):
        return f"file: {self.name}"

class Pdf(Document):
    def __init__(self, name, pages):
        super().__init__(name)
        self.pages = pages

    def info(self):
        return super().info() + f", {self.pages} pages"

p = Pdf("guide.pdf", 10)
print(p.info())
```

```text
file: guide.pdf, 10 pages
```

| Line | What happens |
| --- | --- |
| `Pdf("guide.pdf", 10)` | Python runs `Pdf.__init__` |
| `super().__init__(name)` | The parent stores `self.name` |
| `self.pages = pages` | The child stores its own data |
| `super().info()` | Gives `"file: guide.pdf"`. Then the child adds the pages |

**Rule:** if the child has its own `__init__`, call `super().__init__(...)` first. If you forget it, the parent's attributes do not exist.

## 4. Check the type

```python
class Document:
    pass

class Pdf(Document):
    pass

p = Pdf()
print(isinstance(p, Pdf))
print(isinstance(p, Document))
print(type(p) == Document)
```

```text
True
True
False
```

A `Pdf` object is also a `Document`. `isinstance` knows this. `type(p) ==` checks only the exact class.

## 5. "Is a" or "has a"?

There are two ways to reuse a class:

| | Inheritance | Composition |
| --- | --- | --- |
| Say it | A PDF **is a** document | A car **has an** engine |
| Code | `class Pdf(Document)` | `self.engine = Engine()` |
| Connection | Strong: a change in the parent changes every child | Loose: you can replace the part |

```python
class Engine:
    def start(self):
        return "engine on"

class Car:
    def __init__(self, engine):
        self.engine = engine

    def drive(self):
        return self.engine.start() + ", driving"

print(Car(Engine()).drive())
```

```text
engine on, driving
```

Tomorrow you can give the car an `ElectricEngine` with its own `start`. The `Car` class does not change.

**Rule:** use inheritance only when "is a" is really true and the child needs almost everything from the parent. In other cases, use composition.

## 6. Two parents

A class can have more than one parent. Python then needs a fixed search order, called the **MRO** (method resolution order).

```python
class A:
    def hi(self):
        return "A"

class B(A):
    pass

class C(A):
    def hi(self):
        return "C"

class D(B, C):
    pass

print(D().hi())
print([c.__name__ for c in D.__mro__])
```

```text
C
['D', 'B', 'C', 'A', 'object']
```

`B` has no `hi`, so Python goes to `C`, and only then to `A`. A parent always comes after all of its children.

You will rarely write this. But interviewers like it, and libraries use it.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| No `super().__init__(...)` in the child | `AttributeError` later, because the parent's data is missing | Call it first |
| `super().__init__(self, name)` | `TypeError`: too many arguments | Do not write `self`: `super().__init__(name)` |
| Inheriting only to reuse one method | The child gets many methods that make no sense | Use composition |
| Many levels of children | Nobody knows where a method comes from | One or two levels are enough |

## In AI work

An assistant **has a** memory and **has a** model. It is not a kind of memory. So we use composition:

```python
class Memory:
    def __init__(self):
        self.items = []

    def save(self, text):
        self.items.append(text)

class FakeModel:
    def reply(self, text):
        return f"You said: {text}"

class Assistant:
    def __init__(self, model, memory):
        self.model = model
        self.memory = memory

    def ask(self, text):
        self.memory.save(text)
        return self.model.reply(text)

bot = Assistant(FakeModel(), Memory())
print(bot.ask("hi"))
print(bot.memory.items)
```

```text
You said: hi
['hi']
```

To use a real model, give the assistant another object with a `reply` method. For tests, keep `FakeModel`: it is free and fast. Giving an object its parts from outside is called **dependency injection**.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> class Shop:
>     def name(self):
>         return "shop"
>
>     def hello(self):
>         return "Welcome to the " + self.name()
>
> class BookShop(Shop):
>     def name(self):
>         return "book shop"
>
> print(BookShop().hello())
> ```
>
> > [!success]- Answer
> > ```text
> > Welcome to the book shop
> > ```
> >
> > `hello` comes from the parent. But `self` is a `BookShop` object, so `self.name()` starts the search in `BookShop`.
>
> **2. Fix it.** `AttributeError: 'Admin' object has no attribute 'name'`.
>
> ```python
> class User:
>     def __init__(self, name):
>         self.name = name
>
> class Admin(User):
>     def __init__(self, name, level):
>         self.level = level
>
> print(Admin("Sara", 2).name)
> ```
>
> > [!success]- Answer
> > ```python
> > class User:
> >     def __init__(self, name):
> >         self.name = name
> >
> > class Admin(User):
> >     def __init__(self, name, level):
> >         super().__init__(name)
> >         self.level = level
> >
> > print(Admin("Sara", 2).name)
> > ```
> >
> > The child's `__init__` replaced the parent's, so nobody stored `name`.
>
> **3. Think.** Inheritance or composition? (a) A house and its rooms. (b) A `TimeoutError` and an error. (c) A search service and a database.
>
> > [!success]- Answer
> > (a) Composition: a house has rooms. (b) Inheritance: a timeout error is an error. (c) Composition: the service has a database, and you may want to replace it.
>
> **4. Make it, from a blank file.** Exercise 29 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What does `super()` do?
> It gives access to the parent's methods, for example `super().__init__(name)`.

> [!question]- What does "override" mean?
> The child has a method with the same name, and Python uses the child's version.

> [!question]- How do you choose between inheritance and composition?
> "Is a" is inheritance. "Has a" is composition.

## Interview angle

> [!question]- Why do people say "prefer composition over inheritance"?
> **A strong answer:** With inheritance, a change in the parent can break every child, and you cannot change the parent while the program runs. With composition, each part is separate. I can replace it, and I can test it with a fake part. I use inheritance when "is a" is really true, or when a library needs it.
>
> **Then they ask:** What must be true for a good child class? It must work everywhere the parent works, without surprises. This is called the **Liskov substitution principle**. For example, a child should not raise an error for a method that the parent supports.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `class B(A):` | `B` inherits from `A` |
| `super().f()` | Call the parent's `f` |
| `isinstance(x, A)` | Is `x` an `A`, or a child of `A`? |
| `issubclass(B, A)` | Is class `B` a child of class `A`? |
| `B.__mro__` | The search order |

Read more: [inheritance](https://docs.python.org/3/tutorial/classes.html#inheritance), [super](https://docs.python.org/3/library/functions.html#super)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[28 Encapsulation and static]] · Next: [[30 Polymorphism and abstraction]] →
