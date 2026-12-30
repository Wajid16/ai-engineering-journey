---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=Mf2RdpEiXjU"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 27. Classes and objects

*Stage 5, Classes and objects · Topic 27 of 53*

**In one sentence:** a class is a plan for making objects, and an object keeps data together with the functions that work on it.

**Why you need it:** most Python libraries give you classes. FastAPI, Pydantic, PyTorch and the LLM libraries all use them, so you must be able to read and write them.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/Mf2RdpEiXjU/mqdefault.jpg)](https://www.youtube.com/watch?v=Mf2RdpEiXjU)
>
> - [Object-oriented Python](https://www.youtube.com/watch?v=Mf2RdpEiXjU) · CampusX · the first hour (0:00 to about 1:00)
>
> Read more: [official docs](https://docs.python.org/3/tutorial/classes.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Class** | The plan. It says what data and functions each object has |
| **Object** | One thing made from a class. Also called an **instance** |
| **Attribute** | A variable that belongs to an object, like `book.title` |
| **Method** | A function that belongs to a class, like `book.read(50)` |
| **`self`** | The object that the method is working on |
| **`__init__`** | A method that Python runs when you create an object |

You already use classes. `str` is a class, `"hi"` is an object, and `upper()` is a method.

## 1. Create a class and an object

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

b = Book("Python Basics", 300)
print(b.title)
print(b.pages)
```

```text
Python Basics
300
```

| Step | What happens |
| --- | --- |
| 1 | Python reads `class Book:` and remembers the plan. There is no book yet |
| 2 | `Book("Python Basics", 300)` creates a new, empty object |
| 3 | Python calls `__init__`. `self` is the new object, `title` and `pages` are your values |
| 4 | `self.title = title` stores the value in the object |
| 5 | `b` now refers to the finished object |

You give two arguments, but `__init__` has three parameters. Python fills in `self` for you.

**Rule:** a value stays in the object only if you store it with `self.`

By convention, class names start with a capital letter: `Book`, `ChatMessage`.

## 2. Each object has its own data

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

a = Book("Python", 300)
b = Book("SQL", 200)
a.pages = 350
print(a.pages, b.pages)
```

```text
350 200
```

```mermaid
flowchart LR
    C["class Book<br/>the plan"]:::p --> O1["object 1<br/>title = 'Python'<br/>pages = 350"]:::g
    C --> O2["object 2<br/>title = 'SQL'<br/>pages = 200"]:::g
    a(["a"]):::y --> O1
    b(["b"]):::y --> O2
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

One class can make many objects. Changing one object does not change the others.

## 3. Add methods

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages
        self.done = 0

    def read(self, count):
        self.done += count

    def left(self):
        return self.pages - self.done

b = Book("Python", 300)
b.read(50)
b.read(30)
print(b.left())
```

```text
220
```

| Line | `b.done` after it |
| --- | --- |
| `b = Book("Python", 300)` | 0 |
| `b.read(50)` | 50 |
| `b.read(30)` | 80 |
| `b.left()` | 80, and it returns 300 - 80 = 220 |

`done` is not an argument. Every new book simply starts with 0.

The object remembers `done` between the calls. A normal function forgets its variables when it ends.

## 4. What `self` really is

These two lines do the same thing:

```python
class Dog:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} says woof"

d = Dog("Max")
print(d.speak())
print(Dog.speak(d))
```

```text
Max says woof
Max says woof
```

When you write `d.speak()`, Python calls `Dog.speak(d)`. The object before the dot becomes `self`.

**Rule:** the first parameter of a normal method is always `self`.

## 5. Choose how an object looks when you print it

Without help, `print(b)` shows something like `<__main__.Book object at 0x7f...>`. Two special methods change this:

```python
class Book:
    def __init__(self, title):
        self.title = title

    def __str__(self):
        return self.title

    def __repr__(self):
        return f"Book({self.title!r})"

b = Book("Python")
print(b)
print([b])
```

```text
Python
[Book('Python')]
```

| Method | For whom | When Python uses it |
| --- | --- | --- |
| `__str__` | The user | `print(b)`, `f"{b}"` |
| `__repr__` | The programmer | Inside a list, in `>>>`, in error messages |

`!r` in an f-string means "use the `__repr__` form". For text, that adds the quotes.

**Rule:** if you write only one, write `__repr__`. `print` uses it when there is no `__str__`.

## 6. When do you need a class?

| Situation | Use |
| --- | --- |
| One calculation: input in, result out | A function |
| A little data, used once | A dictionary |
| Data and functions that belong together, or data that changes over time | A class |

Do not make a class for everything. A class with only `__init__` and one method is often better as a function.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `def read(count):` without `self` | `TypeError`: takes 1 positional argument but 2 were given | Write `self` first |
| `title = title` in `__init__` | The value is lost. Later, `b.title` gives `AttributeError` | `self.title = title` |
| `b.left` without brackets | You get the method, not its result | `b.left()` |
| `b = a` to copy an object | Both names refer to one object, as in [[24 Mutability and references]] | `copy.copy(a)` |

## In AI work

A chat must remember its messages. This is a good reason to use a class:

```python
class Chat:
    def __init__(self, system):
        self.messages = [{"role": "system", "content": system}]

    def add(self, role, content):
        self.messages.append({"role": role, "content": content})

    def last(self):
        return self.messages[-1]["content"]

chat = Chat("Answer in one line.")
chat.add("user", "What is RAG?")
print(len(chat.messages))
print(chat.last())
```

```text
2
What is RAG?
```

Each user gets a separate `Chat` object, so their messages never mix.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> class Lamp:
>     def __init__(self):
>         self.on = False
>
>     def switch(self):
>         self.on = not self.on
>
> a = Lamp()
> b = Lamp()
> c = a
> a.switch()
> print(a.on, b.on, c.on)
> ```
>
> > [!success]- Answer
> > ```text
> > True False True
> > ```
> >
> > `a` and `b` are two objects. `c` is a second name for the same object as `a`.
>
> **2. Fix it.** `TypeError: User.hello() takes 0 positional arguments but 1 was given`.
>
> ```python
> class User:
>     def __init__(self, name):
>         self.name = name
>
>     def hello():
>         return "hello"
>
> print(User("Sara").hello())
> ```
>
> > [!success]- Answer
> > ```python
> > class User:
> >     def __init__(self, name):
> >         self.name = name
> >
> >     def hello(self):
> >         return "hello"
> >
> > print(User("Sara").hello())
> > ```
> >
> > Python always sends the object as the first argument. The method needs `self` to receive it.
>
> **3. Fill the gap.** Store the name in the object.
>
> ```python
> class City:
>     def __init__(self, name):
>         ___ = name
>
> print(City("Lahore").name)
> ```
>
> > [!success]- Answer
> > `self.name`
> >
> > Without `self.`, the value disappears when `__init__` ends.
>
> **4. Make it, from a blank file.** Exercise 27 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the difference between a class and an object?
> The class is the plan. An object is one thing made from it, with its own data.

> [!question]- What is `self`?
> The object that the method was called on.

> [!question]- When does `__init__` run?
> Each time you create an object, right after Python makes the empty object.

## Interview angle

> [!question]- What happens when you write `Book("Python", 300)`?
> **A strong answer:** Python creates a new object, then calls `__init__` with that object as `self` and my values as the other arguments. `__init__` stores the starting data. Then I get the object back.
>
> **Then they ask:** Does `__init__` create the object? No. A method called `__new__` creates it, and `__init__` fills it. You rarely need to write `__new__` yourself.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `class Name:` | Define a class |
| `self.x = x` | Store a value in the object |
| `vars(obj)` | All attributes of the object, as a dictionary |
| `hasattr(obj, "x")` | Does the object have `x`? |
| `type(obj)` | Which class made this object? |

Read more: [classes](https://docs.python.org/3/tutorial/classes.html#a-first-look-at-classes), [`__repr__`](https://docs.python.org/3/reference/datamodel.html#object.__repr__)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[26 Recursion]] · Next: [[28 Encapsulation and static]] →
