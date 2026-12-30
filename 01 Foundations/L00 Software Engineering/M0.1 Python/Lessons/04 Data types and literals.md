---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=NQ0JI5IKggI"
studied: 2026-12-30
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 4. Data types and literals

*Stage 1, First steps · Topic 4 of 53*

**In one sentence:** every value has a type, and the type decides what you can do with the value.

**Why you need it:** many beginner errors happen because a value has a different type than you expect. For example, `"5"` is text, not a number.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/NQ0JI5IKggI/mqdefault.jpg)](https://www.youtube.com/watch?v=NQ0JI5IKggI) [![Video 2|240](https://img.youtube.com/vi/u6UpEKy_ocM/mqdefault.jpg)](https://www.youtube.com/watch?v=u6UpEKy_ocM)
>
> - [Data Types in Python](https://www.youtube.com/watch?v=NQ0JI5IKggI) · CampusX · 8 min
> - [Literals in Python](https://www.youtube.com/watch?v=u6UpEKy_ocM) · CampusX · 10 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/introduction.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Type** | The kind of a value, like whole number or text |
| **Literal** | A value written directly in the code, like `42` or `"hi"` |
| **`int`** | A whole number |
| **`float`** | A number with a decimal point |
| **`str`** | Text |
| **`bool`** | `True` or `False` |
| **`None`** | A special value that means "no value" |

## 1. The five basic types

```mermaid
flowchart TD
    V["Value"]:::p --> I["<b>int</b><br/>42"]:::b & F["<b>float</b><br/>3.14"]:::b & S["<b>str</b><br/>'hi'"]:::g & B["<b>bool</b><br/>True"]:::y & N["<b>None</b><br/>no value"]:::r
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

Use `type()` to see the type of any value:

```python
print(type(42))
print(type(3.14))
print(type("42"))
print(type(True))
```

```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

`42` and `"42"` look similar, but the quotes make the second one text.

## 2. The type changes the result

```python
print(1 + 2)
print("1" + "2")
```

```text
3
12
```

| Types | What `+` does |
| --- | --- |
| Two numbers | Adds them |
| Two strings | Joins them |
| A string and a number | `TypeError` |

**Rule:** the same operator can do different things for different types.

## 3. Floats are not always exact

```python
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
```

```text
0.30000000000000004
False
```

Computers store floats in binary (only 0 and 1). The number 0.1 has no exact form in binary, so Python stores a number that is very close to it. After a calculation, you can sometimes see the small difference.

To compare floats, ask if they are close enough:

```python
import math
print(math.isclose(0.1 + 0.2, 0.3))
```

```text
True
```

**Rule:** do not compare floats with `==`. Use `math.isclose`.

## 4. `None` means "no value"

```python
email = None
print(email is None)
```

```text
True
```

`None` is different from `0` and from `""`:

| Value | Meaning |
| --- | --- |
| `0` | A number. The answer is zero |
| `""` | Text. The text is empty |
| `None` | There is no answer |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `true` or `none` | `NameError` | Write `True`, `False` and `None` with a capital letter |
| `"True"` | This is text, not a bool | Remove the quotes |
| Using `float` for money | Small errors can add up | Store whole cents as `int`, or use `Decimal` |

## In AI work

One model reply can contain several types:

```python
tokens = 120          # int
score = 0.87          # float
answer = "Yes"        # str
error = None          # no error happened
print(type(tokens), type(score))
```

```text
<class 'int'> <class 'float'>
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
> print(type(7 / 7))
> print(type("7"))
> print(type(7 > 5))
> ```
>
> > [!success]- Answer
> > ```text
> > <class 'float'>
> > <class 'str'>
> > <class 'bool'>
> > ```
> >
> > `/` always gives a float here, quotes create text, and a comparison gives a bool.
>
> **2. Fix it.** This should print `True`.
>
> ```python
> print(0.1 + 0.2 == 0.3)
> ```
>
> > [!success]- Answer
> > ```python
> > import math
> > print(math.isclose(0.1 + 0.2, 0.3))
> > ```
> >
> > Floats are not always exact, so check if they are close enough.
>
> **3. Fill the gap.** Check whether `x` is a whole number type.
>
> ```python
> x = 42
> print(isinstance(x, ___))
> ```
>
> > [!success]- Answer
> > `int`
> >
> > `isinstance` asks: is this value of that type?
>
> **4. Make it, from a blank file.** Exercise 4 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the type of `"7"`?
> `str`, because of the quotes.

> [!question]- What is the type of `8 / 2`?
> `float`. The result is `4.0`, because `/` with two ints always gives a float.

> [!question]- What does `None` mean?
> There is no value.

## Interview angle

> [!question]- Which type do you use for prices?
> **A strong answer:** Not `float`, because it is not always exact. Use whole cents as `int`, or `Decimal`.
>
> **Then they ask:** Why do AI models use floats? They need speed and little memory, and a very small error in one number does not matter much.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `type(x)` | Show the type of `x` |
| `isinstance(x, int)` | Is `x` an int? Gives `True` or `False` |
| `1_000_000` | The same as `1000000`, but easier to read |
| `x is None` | Check for `None` |

Read more: [built-in types](https://docs.python.org/3/library/stdtypes.html), [float limits](https://docs.python.org/3/tutorial/floatingpoint.html)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[03 Variables and names]] · Next: [[05 Input and type conversion]] →
