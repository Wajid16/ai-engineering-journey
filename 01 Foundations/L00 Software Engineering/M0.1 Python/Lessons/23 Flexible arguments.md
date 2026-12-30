---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=0lu2SY3menU"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 23. Flexible arguments

*Stage 4, Functions and how Python thinks · Topic 23 of 53*

**In one sentence:** `*args` and `**kwargs` let a function accept any number of arguments.

**Why you need it:** many Python libraries use them. You must understand them to read library code and documentation.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/0lu2SY3menU/mqdefault.jpg)](https://www.youtube.com/watch?v=0lu2SY3menU)
>
> - [\*args and \*\*kwargs In Python](https://www.youtube.com/watch?v=0lu2SY3menU) · CodeWithHarry · 15 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Positional argument** | An argument without a name: `f(5)`. Its position decides where it goes |
| **Keyword argument** | An argument with a name: `f(x=5)` |
| **`*args`** | Collects extra positional arguments in a tuple |
| **`**kwargs`** | Collects extra keyword arguments in a dictionary |

## 1. Positional and keyword arguments

```python
def order(item, size="small"):
    return f"{size} {item}"

print(order("tea"))
print(order("tea", "large"))
print(order(size="large", item="tea"))
```

```text
small tea
large tea
large tea
```

With names, the order does not matter.

**Rule:** in a call, write positional arguments first, then keyword arguments.

## 2. Any number of values: `*args`

```python
def show(*args):
    print(args)

show(1, 2, 3)
show()
```

```text
(1, 2, 3)
()
```

The star collects all the values in one tuple. If you give nothing, the tuple is empty.

## 3. Any number of names: `**kwargs`

```python
def show(**kwargs):
    print(kwargs)

show(color="red", size=5)
```

```text
{'color': 'red', 'size': 5}
```

Two stars collect the names and values in one dictionary.

`args` and `kwargs` are only common names. The stars do the work.

## 4. All together

```python
def ask(prompt, *tags, **options):
    print(prompt)
    print(tags)
    print(options)

ask("hi", "a", "b", temperature=0)
```

```text
hi
('a', 'b')
{'temperature': 0}
```

```mermaid
flowchart LR
    A["'hi'"]:::y --> P["prompt = 'hi'"]:::b
    C["'a', 'b'"]:::y --> T["tags = ('a', 'b')"]:::g
    D["temperature=0"]:::y --> O["options = {'temperature': 0}"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

`prompt` takes the first value. `*tags` takes the other values without names. `**options` takes the values with names.

## 5. Stars in a call do the opposite

In a call, a star takes a list or dictionary apart:

```python
def add(a, b):
    return a + b

values = [1, 2]
named = {"a": 10, "b": 20}
print(add(*values))
print(add(**named))
```

```text
3
30
```

`add(*values)` is the same as `add(1, 2)`. `add(**named)` is the same as `add(a=10, b=20)`.

| Where | `*` | `**` |
| --- | --- | --- |
| In `def` | Collects values into a tuple | Collects names and values into a dictionary |
| In a call | Takes a list or tuple apart | Takes a dictionary apart |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `f(name="a", 5)` | `SyntaxError` | Positional first: `f(5, name="a")` |
| Using `**kwargs` in every function | A wrong name gives no error | Write normal parameters when you know the names |
| A list as a default value | All calls share the same list | Use `None`. See [[24 Mutability and references]] |

## In AI work

Store the model settings in one dictionary and use them in every call:

```python
def call_model(prompt, temperature, max_tokens):
    return f"{prompt} | {temperature} | {max_tokens}"

settings = {"temperature": 0, "max_tokens": 200}
print(call_model("hi", **settings))
```

```text
hi | 0 | 200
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
> def f(*args, **kwargs):
>     print(args, kwargs)
>
> f(1, 2, x=3)
> ```
>
> > [!success]- Answer
> > ```text
> > (1, 2) {'x': 3}
> > ```
> >
> > Values without a name go in the tuple. Values with a name go in the dictionary.
>
> **2. Fix it.** `SyntaxError`. Fix the call.
>
> ```python
> def tag(name, size):
>     return f"{name}-{size}"
>
> print(tag(name="a", 5))
> ```
>
> > [!success]- Answer
> > ```python
> > def tag(name, size):
> >     return f"{name}-{size}"
> >
> > print(tag("a", size=5))
> > ```
> >
> > Values without a name must come before values with a name.
>
> **3. Fill the gap.** Pass the whole dictionary as named arguments.
>
> ```python
> def connect(host, port):
>     return f"{host}:{port}"
>
> cfg = {"host": "local", "port": 80}
> print(connect(___))
> ```
>
> > [!success]- Answer
> > `**cfg`
> >
> > Two stars turn the dictionary into `host="local", port=80`.
>
> **4. Make it, from a blank file.** Exercise 23 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What type is `args`?
> A tuple.

> [!question]- What type is `kwargs`?
> A dictionary.

> [!question]- What does `f(*[1, 2])` do?
> It calls `f(1, 2)`.

## Interview angle

> [!question]- When is `**kwargs` a good choice?
> **A strong answer:** When my function passes the options to another function. For my own functions, I write clear parameters, so the reader sees what is allowed.
>
> **Then they ask:** A user writes `temperatur=0` by mistake. What happens? `**kwargs` accepts it without an error. With normal parameters, Python reports the wrong name.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `def f(*args)` | Accept any number of values |
| `def f(**kwargs)` | Accept any names |
| `def f(a, *, b)` | `b` must be given by name |
| `f(*items)`, `f(**d)` | Take a list or dictionary apart |

Read more: [more on defining functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[22 Functions]] · Next: [[24 Mutability and references]] →
