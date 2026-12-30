---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=Hc-Dwy35DRQ"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 14. String operations and methods

*Stage 3, Data structures · Topic 14 of 53*

**In one sentence:** string methods clean, search and change text, and each one gives you a result without changing the original.

**Why you need it:** text from users and models often has extra spaces or different capital letters. You need to clean it before you compare or store it.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/Hc-Dwy35DRQ/mqdefault.jpg)](https://www.youtube.com/watch?v=Hc-Dwy35DRQ) [![Video 2|240](https://img.youtube.com/vi/iMToFoTl2Z8/mqdefault.jpg)](https://www.youtube.com/watch?v=iMToFoTl2Z8)
>
> - [String Operations in Python](https://www.youtube.com/watch?v=Hc-Dwy35DRQ) · CampusX · 9 min
> - [String Functions in Python](https://www.youtube.com/watch?v=iMToFoTl2Z8) · CampusX · 19 min
>
> Read more: [official docs](https://docs.python.org/3/library/stdtypes.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Method** | A function that belongs to a value. You call it with a dot: `s.upper()` |
| **Separator** | The text between parts, like the comma in `a,b,c` |
| **Whitespace** | Spaces, tabs and new lines |

## 1. A method returns a new string

```python
s = "  Hello  "
s.strip()
print(len(s))
s = s.strip()
print(len(s))
```

```text
9
5
```

`strip()` removes spaces from both ends. The first call returns a new string, but we did not save it. So `s` did not change.

**Rule:** save the result: `s = s.strip()`.

## 2. Clean text step by step

You can call several methods, one after the other. Python runs them from left to right.

```python
s = "  Hello World "
print(s.strip().lower())
```

```text
hello world
```

```mermaid
flowchart LR
    A["'  Hello World '"]:::y -- "strip()" --> B["'Hello World'"]:::b -- "lower()" --> C["'hello world'"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 3. `split`: from text to a list

```python
print("red,green,blue".split(","))
print("one   two three".split())
```

```text
['red', 'green', 'blue']
['one', 'two', 'three']
```

`split(",")` cuts the text at every comma. `split()` with nothing inside cuts at any whitespace.

## 4. `join`: from a list to text

```python
parts = ["red", "green", "blue"]
print("-".join(parts))
print(", ".join(parts))
```

```text
red-green-blue
red, green, blue
```

Write the separator first, then `.join(list)`.

**Rule:** `split` makes a list from text. `join` makes text from a list.

## 5. Search and replace

```python
s = "I like tea"
print("tea" in s)
print(s.find("tea"))
print(s.find("milk"))
print(s.replace("tea", "coffee"))
```

```text
True
7
-1
I like coffee
```

`find` gives the position. If the text is not there, it gives `-1`.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `s.strip()` without saving | `s` does not change | `s = s.strip()` |
| `parts.join("-")` | `AttributeError` | `"-".join(parts)` |
| Joining a list of numbers | `TypeError` | Convert each number with `str()` first |

## In AI work

A model may answer `Yes`, ` yes ` or `YES`. Clean the text before you compare:

```python
reply = "  YES \n"
print(reply == "yes")
print(reply.strip().lower() == "yes")
```

```text
False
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
> s = "  Hi  "
> s.strip()
> print(len(s))
> print(len(s.strip()))
> ```
>
> > [!success]- Answer
> > ```text
> > 6
> > 2
> > ```
> >
> > The result of the first `strip()` was not saved, so `s` did not change.
>
> **2. Fix it.** You want `2026-12-30`.
>
> ```python
> parts = ["2026", "12", "30"]
> print(parts.join("-"))
> ```
>
> > [!success]- Answer
> > ```python
> > parts = ["2026", "12", "30"]
> > print("-".join(parts))
> > ```
> >
> > `join` is a string method. Call it on the separator, not on the list.
>
> **3. Fill the gap.** Get the part before the `@`.
>
> ```python
> email = "ali@site.com"
> print(email.___)
> ```
>
> > [!success]- Answer
> > `split("@")[0]`
> >
> > Split into two pieces, then take the first.
>
> **4. Make it, from a blank file.** Exercise 14 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Does `s.upper()` change `s`?
> No. It returns a new string.

> [!question]- What does `split` return?
> A list of strings.

> [!question]- What does `find` return when nothing is found?
> `-1`.

## Interview angle

> [!question]- How do you compare two names that users typed?
> **A strong answer:** First clean both in the same way: remove spaces at the ends and use small letters. Then compare.
>
> **Then they ask:** What else can be different? Extra spaces in the middle, and letters with accents. You may need to clean those too.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `s.upper()`, `s.lower()` | All capitals, all small letters |
| `s.title()` | First letter of each word is a capital |
| `s.count("a")` | How many times `a` appears |
| `s.startswith("ab")` | Does it start with this text? |
| `s.endswith(".pdf")` | Does it end with this text? |
| `s.isdigit()` | Are all characters digits? |
| `s.isalpha()` | Are all characters letters? |

Read more: [string methods](https://docs.python.org/3/library/stdtypes.html#string-methods)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[13 Strings, index and slice]] · Next: [[15 Lists]] →
