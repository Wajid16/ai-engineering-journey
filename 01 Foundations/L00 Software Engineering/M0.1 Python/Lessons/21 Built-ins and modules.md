---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=hCMnJT14XTw"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 21. Built-ins and modules

*Stage 4, Functions and how Python thinks · Topic 21 of 53*

**In one sentence:** built-in functions are always ready to use, and modules contain more tools that you import.

**Why you need it:** Python already has code for many common tasks. Using it is faster and safer than writing your own.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/hCMnJT14XTw/mqdefault.jpg)](https://www.youtube.com/watch?v=hCMnJT14XTw) [![Video 2|240](https://img.youtube.com/vi/sM5-_9bJgdw/mqdefault.jpg)](https://www.youtube.com/watch?v=sM5-_9bJgdw)
>
> - [Built-in Functions in Python](https://www.youtube.com/watch?v=hCMnJT14XTw) · CampusX · 11 min
> - [Built-in Modules in Python](https://www.youtube.com/watch?v=sM5-_9bJgdw) · CampusX · 10 min
>
> Read more: [official docs](https://docs.python.org/3/library/functions.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Built-in function** | A function you can use without importing, like `len` |
| **Module** | A file with Python code that you can use in your program |
| **Import** | Make a module available in your file |
| **Standard library** | The modules that are installed with Python |
| **Package** | A folder of modules. Many packages are made by other people, and you install them |

## 1. Useful built-in functions

```python
nums = [4, 9, 2]
print(len(nums), sum(nums))
print(min(nums), max(nums))
print(abs(-5), round(3.7))
```

```text
3 15
2 9
5 4
```

`round` can surprise you when a number is exactly in the middle. It goes to the nearest **even** number:

```python
print(round(2.5), round(3.5))
```

```text
2 4
```

Two more that are very useful:

| Function | Question | Example | Result |
| --- | --- | --- | --- |
| `any` | Is at least one item true? | `any([False, True])` | `True` |
| `all` | Are all items true? | `all([False, True])` | `False` |

```python
scores = [80, 45, 90]
print(any(s < 50 for s in scores))
print(all(s < 50 for s in scores))
```

```text
True
False
```

## 2. Three places where tools come from

```mermaid
flowchart LR
    Y["Your file"]:::b -- "ready" --> A["Built-in functions<br/>print, len, sum"]:::g
    Y -- "import" --> B["Standard library<br/>math, random, json"]:::y
    Y -- "install, then import" --> C["Other packages<br/>requests, pydantic"]:::p
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 3. Three ways to import

```python
import math
print(math.sqrt(16))
```

```text
4.0
```

```python
from math import sqrt
print(sqrt(16))
```

```text
4.0
```

```python
import statistics as st
print(st.mean([2, 4, 6]))
```

```text
4
```

| Style | How you use it | When |
| --- | --- | --- |
| `import math` | `math.sqrt(16)` | Usually. The reader sees where `sqrt` comes from |
| `from math import sqrt` | `sqrt(16)` | When you use one name many times |
| `import statistics as st` | `st.mean(...)` | When the module name is long |

## 4. Find help

In `>>>`, use these two:

- `dir(math)` shows all names in the module.
- `help(math.sqrt)` explains one function.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| Naming your own file `random.py` or `json.py` | Python imports your file and not the real module | Choose another file name |
| `from math import *` | The reader cannot see where a name comes from | Import only the names you need |
| `sqrt(9)` after `import math` | `NameError` | `math.sqrt(9)` |

## In AI work

A simple check for words that must not appear in a model's answer:

```python
banned = ["password", "secret"]
reply = "Here is the secret code"
print(any(word in reply for word in banned))
```

```text
True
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
> print(any([]), all([]))
> print(max([3, 8, 5]), sum([1, 1]))
> ```
>
> > [!success]- Answer
> > ```text
> > False True
> > 8 2
> > ```
> >
> > An empty list has no true item, so `any` is `False`. It also has no false item, so `all` is `True`.
>
> **2. Fix it.** `NameError: name 'sqrt' is not defined`.
>
> ```python
> import math
> print(sqrt(9))
> ```
>
> > [!success]- Answer
> > ```python
> > import math
> > print(math.sqrt(9))
> > ```
> >
> > You imported the module, so write its name first: `math.sqrt`.
>
> **3. Fill the gap.** Import only `ceil`, which rounds up.
>
> ```python
> from ___
> print(ceil(2.1))
> ```
>
> > [!success]- Answer
> > `math import ceil`
> >
> > `from module import name`.
>
> **4. Make it, from a blank file.** Exercise 21 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Which functions need no import?
> The built-in functions, like `len` and `sum`.

> [!question]- What does `all` check?
> If every item is true.

> [!question]- Why should you not name a file `random.py`?
> Python would import your file and not its own `random` module.

## Interview angle

> [!question]- What happens when you import the same module twice?
> **A strong answer:** Python runs the module's code only the first time. Then it keeps the module in memory and uses it again.
>
> **Then they ask:** Why is this important? Code at the top level of a module runs during the first import. So put slow work inside functions.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `import x` | Use as `x.name` |
| `from x import y` | Use as `y` |
| `import x as z` | Use as `z.name` |
| `random.randint(1, 10)` | A random whole number from 1 to 10. Both ends are included |
| `random.choice(items)` | A random item from a list |
| `dir(x)`, `help(x)` | See what is inside, read the explanation |

Read more: [built-in functions](https://docs.python.org/3/library/functions.html), [modules](https://docs.python.org/3/tutorial/modules.html)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[20 collections module]] · Next: [[22 Functions]] →
