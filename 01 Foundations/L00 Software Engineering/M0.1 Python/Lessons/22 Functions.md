---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=XTVP2gS6ftk"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 22. Functions

*Stage 4, Functions and how Python thinks · Topic 22 of 53*

**In one sentence:** a function is a named block of code that you can run many times.

**Why you need it:** you write the code once and use it everywhere. Small functions are also easier to test and to understand.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/XTVP2gS6ftk/mqdefault.jpg)](https://www.youtube.com/watch?v=XTVP2gS6ftk)
>
> - [Functions in Python](https://www.youtube.com/watch?v=XTVP2gS6ftk) · CampusX · 64 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Define** | Create a function with `def` |
| **Call** | Run the function: `area(3, 4)` |
| **Parameter** | A name in the `def` line that receives a value |
| **Argument** | The value you give when you call the function |
| **Return** | Send a result back to the code that called the function |
| **Scope** | The part of the program where a name can be used |

## 1. Define and call

```python
def area(width, height):
    return width * height

result = area(3, 4)
print(result)
```

```text
12
```

| Step | What happens |
| --- | --- |
| 1 | Python reads `def` and remembers the function. The code inside does not run yet |
| 2 | `area(3, 4)` calls the function. `width` is 3 and `height` is 4 |
| 3 | `return` calculates 12 and sends it back |
| 4 | `result` now refers to 12 |

```mermaid
flowchart LR
    A["area(3, 4)"]:::y --> F["width = 3<br/>height = 4"]:::p --> R["return 12"]:::g --> C["result = 12"]:::b
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 2. `return` is not `print`

```python
def add_print(a, b):
    print(a + b)

def add_return(a, b):
    return a + b

x = add_print(2, 3)
y = add_return(2, 3)
print(x, y)
```

```text
5
None 5
```

`add_print` shows 5 on the screen but returns nothing, so `x` is `None`. `add_return` gives the value back, so `y` is 5 and you can use it again.

**Rule:** if other code needs the result, use `return`.

`return` also ends the function. Lines after it do not run.

## 3. Default values and docstrings

```python
def greet(name, word="Hello"):
    """Return a short greeting."""
    return f"{word}, {name}"

print(greet("Sara"))
print(greet("Sara", "Salam"))
```

```text
Hello, Sara
Salam, Sara
```

`word` has a default value. Python uses it when you do not give that argument.

The text in triple quotes is a **docstring**. It explains the function, and `help(greet)` shows it.

## 4. Scope: where a name can be used

```python
x = "outside"

def show():
    x = "inside"
    return x

print(show())
print(x)
```

```text
inside
outside
```

The `x` inside the function is a different variable. It exists only while the function runs. The outer `x` does not change.

When Python sees a name in a function, it looks for it in this order:

```mermaid
flowchart LR
    L["1. Local<br/>this function"]:::g --> E["2. Enclosing<br/>the function around it"]:::b --> G["3. Global<br/>the file"]:::y --> B["4. Built-in<br/>Python's own names"]:::p
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

**Rule:** give values to a function as arguments, and get results with `return`. Do not change global variables inside it.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| Forgetting `return` | The caller gets `None` | Add `return` |
| Writing `area` without brackets | You get the function, not its result | Call it: `area(3, 4)` |
| Changing a global variable inside a function: `count = count + 1` | `UnboundLocalError`, because assigning makes `count` local | Give `count` as an argument and return the new value |

## In AI work

Small functions, one after the other, make an AI program clear:

```python
def clean(text):
    return text.strip()

def build_prompt(question):
    return f"Answer in one line: {question}"

print(build_prompt(clean("  What is RAG?  ")))
```

```text
Answer in one line: What is RAG?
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
> def f(x):
>     return x + 1
>     print("hi")
>
> print(f(f(1)))
> ```
>
> > [!success]- Answer
> > ```text
> > 3
> > ```
> >
> > The inner call gives 2, the outer gives 3. Nothing after `return` runs.
>
> **2. Fix it.** This prints `None`. You want `10`.
>
> ```python
> def double(n):
>     n * 2
>
> print(double(5))
> ```
>
> > [!success]- Answer
> > ```python
> > def double(n):
> >     return n * 2
> >
> > print(double(5))
> > ```
> >
> > The function calculated the value but did not return it.
>
> **3. Fill the gap.** Return two results at once: the area, and the length around the edge.
>
> ```python
> def measure(w, h):
>     return ___
>
> area, edge = measure(3, 4)
> print(area, edge)
> ```
>
> > [!success]- Answer
> > `w * h, 2 * (w + h)`
> >
> > A comma makes a tuple, and the caller unpacks it.
>
> **4. Make it, from a blank file.** Exercise 22 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the difference between a parameter and an argument?
> A parameter is the name in the `def` line. An argument is the value you give.

> [!question]- What does a function return if there is no `return`?
> `None`.

> [!question]- In which order does Python look for a name?
> Local, enclosing, global, built-in.

## Interview angle

> [!question]- What makes a function easy to test?
> **A strong answer:** It gets all its data from parameters, returns a result, and changes nothing outside. Such a function is called a pure function.
>
> **Then they ask:** But some code must read files or call APIs. Where do you put it? In separate, small functions, so that the main logic stays pure.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `def f(a, b=2):` | `b` has a default value |
| `return a, b` | Return two results |
| `x, y = f()` | Receive two results |
| `f(b=5, a=1)` | Give arguments by name |
| `global x` | Lets a function assign to the global `x`. Avoid it when you can |
| `nonlocal x` | The same, for a variable of the enclosing function |

Read more: [defining functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[21 Built-ins and modules]] · Next: [[23 Flexible arguments]] →
