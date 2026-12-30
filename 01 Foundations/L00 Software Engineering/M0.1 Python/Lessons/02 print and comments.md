---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=u1RKh1kQqaE"
studied: 2026-12-30
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 2. print and comments

*Stage 1, First steps · Topic 2 of 53*

**In one sentence:** `print` shows values on the screen, and a comment is a note in the code that Python ignores.

**Why you need it:** `print` lets you see results and check what your program is doing. Comments help people understand the code later.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/u1RKh1kQqaE/mqdefault.jpg)](https://www.youtube.com/watch?v=u1RKh1kQqaE) [![Video 2|240](https://img.youtube.com/vi/JAigPIhUIM8/mqdefault.jpg)](https://www.youtube.com/watch?v=JAigPIhUIM8)
>
> - [Print Function in Python](https://www.youtube.com/watch?v=u1RKh1kQqaE) · CampusX · 7 min
> - [Comments in Python](https://www.youtube.com/watch?v=JAigPIhUIM8) · CampusX · 3 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/introduction.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Function** | A named action you can use, like `print` |
| **Call** | Use a function, by writing its name and brackets: `print()` |
| **Argument** | A value you give to a function, inside the brackets |
| **String** | Text inside quotes, like `"hi"` |
| **Comment** | Text after `#`. Python ignores it |

## 1. Show values

```python
print("hello")
print("Age:", 30)
```

```text
hello
Age: 30
```

You can give `print` several arguments, separated by commas. It puts one space between them.

## 2. Change the space and the line ending

Each `print` does two things you did not ask for:

- It puts a **space** between the values. This setting is called `sep`.
- It starts a **new line** at the end. This setting is called `end`.

```mermaid
flowchart LR
    A["'a'"]:::b --> S["sep<br/>a space"]:::y --> B["'b'"]:::b --> E["end<br/>a new line"]:::y
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

You can change both:

```python
print("a", "b")
print("a", "b", sep="-")
print("a", end=" ")
print("b")
```

```text
a b
a-b
a b
```

The third `print` ends with a space and not a new line. So the next `print` continues on the same line.

**Rule:** `sep` goes between the values. `end` goes after the last value.

## 3. Special characters in text

A backslash `\` gives the next character a special meaning.

```python
print("one\ntwo")
print("She said \"yes\"")
```

```text
one
two
She said "yes"
```

| Write | Result |
| --- | --- |
| `\n` | A new line |
| `\"` | A quote mark inside the text |

## 4. Write comments

```python
# The API counts attempts from 1, not from 0
attempt = 1
print(attempt)
```

```text
1
```

The code already shows **what** happens. A good comment explains **why**.

| Comment | Useful? |
| --- | --- |
| `# set attempt to 1` | No. The code already says this |
| `# the API counts attempts from 1` | Yes. It gives the reason |

## 5. Plan with comments

Before you write code, write the steps as comments. Then write the code under each step. A plan like this is called **pseudocode**.

```python
# 1. Get the price
price = 200
# 2. Calculate the price of 3 items
total = price * 3
# 3. Show the result
print(total)
```

```text
600
```

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `"Age: " + 30` | `TypeError`. `+` cannot join text and a number | `print("Age:", 30)` |
| `print("city")` when you want the variable | It shows the word *city* | Remove the quotes: `print(city)` |
| `x = print("hi")` | `x` is `None`, because `print` shows a value but does not return one | Store the value first, then print it |

## In AI work

Many chat apps show the answer piece by piece. You can do this with `end=""`:

```python
for piece in ["Hel", "lo", "!"]:
    print(piece, end="")
```

```text
Hello!
```

(You will learn `for` in topic 11.)

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> print("A", "B", sep="")
> print("C", end=" ")
> print("D")
> ```
>
> > [!success]- Answer
> > ```text
> > AB
> > C D
> > ```
> >
> > `sep=""` removes the space. `end=" "` keeps D on the same line.
>
> **2. Fix it.** This crashes. Fix it without changing the output you'd expect.
>
> ```python
> print("Total: " + 7)
> ```
>
> > [!success]- Answer
> > ```python
> > print("Total:", 7)
> > ```
> >
> > `+` can't join text and a number. A comma lets `print` handle both.
>
> **3. Fill the gap.** Print `2026/12/30` with one call.
>
> ```python
> print(2026, 12, 30, ___)
> ```
>
> > [!success]- Answer
> > `sep="/"`
> >
> > `sep` goes between the values.
>
> **4. Make it, from a blank file.** Exercise 2 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What do `sep` and `end` control?
> `sep` is the text between values. `end` is the text after the last value.

> [!question]- What does `print` return?
> `None`.

> [!question]- What should a good comment explain?
> Why the code does something.

## Interview angle

> [!question]- When is a comment not helpful?
> **A strong answer:** When it repeats the code, or when it is old and no longer true. A clear variable name is often better than a comment.
>
> **Then they ask:** Do you use `print` to follow a real app in production? No. Use logging, because it has levels and can write to a file.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `print(a, b)` | Show two values with a space between |
| `print(a, b, sep=",")` | Put a comma between the values |
| `print(a, end="")` | Do not start a new line |
| `"""text"""` | Text that can have several lines |

Read more: [print](https://docs.python.org/3/library/functions.html#print), [strings](https://docs.python.org/3/tutorial/introduction.html#text)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[01 Setup]] · Next: [[03 Variables and names]] →
