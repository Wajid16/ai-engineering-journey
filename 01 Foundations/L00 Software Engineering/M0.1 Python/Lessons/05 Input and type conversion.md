---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=15sdH57DtsU"
studied: 2026-12-30
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 5. Input and type conversion

*Stage 1, First steps · Topic 5 of 53*

**In one sentence:** `input()` reads text from the user, and `int()` or `float()` changes that text into a number.

**Why you need it:** data from users, files and APIs often arrives as text. You must convert it before you calculate with it.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/15sdH57DtsU/mqdefault.jpg)](https://www.youtube.com/watch?v=15sdH57DtsU) [![Video 2|240](https://img.youtube.com/vi/YjLFP8pW764/mqdefault.jpg)](https://www.youtube.com/watch?v=YjLFP8pW764)
>
> - [Taking user input in Python](https://www.youtube.com/watch?v=15sdH57DtsU) · CampusX · 10 min
> - [Type Conversion in Python](https://www.youtube.com/watch?v=YjLFP8pW764) · CampusX · 8 min
>
> Read more: [official docs](https://docs.python.org/3/library/functions.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Input** | Data that comes into your program |
| **Convert** | Make a new value of another type |
| **Return** | Give a result back to your code |

## 1. Read from the user

```python
age = input("Your age: ")
print(age)
print(type(age))
```

```text
25
<class 'str'>
```

The text inside `input()` is the question the user sees. In this example the user typed 25.

The type is `str`. The user typed digits, but Python still gives you text.

**Rule:** `input()` always returns a string.

## 2. Convert text to a number

```python
text = input("Your age: ")
age = int(text)
print(age + 1)
```

```text
26
```

| Line | Value | Type |
| --- | --- | --- |
| `text = input(...)` | `"25"` | `str` |
| `age = int(text)` | `25` | `int` |
| `age + 1` | `26` | `int` |

```mermaid
flowchart LR
    U["User types 25"]:::b --> S["input()<br/>gives '25'"]:::y --> C["int()<br/>gives 25"]:::g
    S -. "text is 'abc'" .-> X["int() gives<br/>ValueError"]:::r
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

You can write both steps in one line: `age = int(input("Your age: "))`. Python runs the inner part first: `input()`, then `int()`.

## 3. What each conversion gives

| Code | Result | Reason |
| --- | --- | --- |
| `int("5")` | `5` | The text is a whole number |
| `float("3.5")` | `3.5` | The text is a decimal number |
| `int("3.5")` | `ValueError` | `int` accepts only whole numbers as text |
| `int(3.9)` | `3` | From a float, `int` removes the decimal part. It does not round |
| `str(5)` | `"5"` | Number to text |

**Rule:** to get a whole number from `"3.5"`, convert twice: `int(float("3.5"))`.

## 4. Convert to `bool`

```python
print(bool(""), bool(0), bool(None))
print(bool("hello"), bool(7))
print(bool("False"))
```

```text
False False False
True True
True
```

Empty values, zero and `None` become `False`. All other basic values become `True`.

The last line surprises many people. `"False"` is text with five letters. It is not empty, so the result is `True`.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| Adding two inputs without converting | `"1" + "2"` gives `"12"`, and there is no error | Convert both with `int()` first |
| Writing `int(text)` alone on a line | The result is lost, and `text` is still a string | Save it: `age = int(text)` |
| The user types letters | `ValueError` | You will learn to handle this in topic 32 |

## In AI work

Settings often come from a file as text. A setting `DEBUG=False` arrives as `"False"`:

```python
debug = "False"
print(bool(debug))
print(debug == "True")
```

```text
True
False
```

`bool(debug)` gives the wrong answer. Comparing the text gives the correct one.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> a = "4"
> print(a * 2)
> print(int(a) * 2)
> ```
>
> > [!success]- Answer
> > ```text
> > 44
> > 8
> > ```
> >
> > Text times 2 repeats it. A number times 2 multiplies.
>
> **2. Fix it.** This crashes. Change it so that it prints 7.
>
> ```python
> print(int("7.9"))
> ```
>
> > [!success]- Answer
> > ```python
> > print(int(float("7.9")))
> > ```
> >
> > From text, `int` accepts only whole numbers. Convert to `float` first.
>
> **3. Fill the gap.** Make this print `15`.
>
> ```python
> x = "10"
> print(___ + 5)
> ```
>
> > [!success]- Answer
> > `int(x)`
> >
> > Convert first, then add.
>
> **4. Make it, from a blank file.** Exercise 5 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What type does `input()` return?
> Always `str`.

> [!question]- In `int(input("Age: "))`, what runs first?
> `input()`, because it is inside.

> [!question]- What is `bool("False")`?
> `True`, because the text is not empty.

## Interview angle

> [!question]- Where in a program do you convert and check data from outside?
> **A strong answer:** As soon as it arrives. Then the rest of the program can use the values safely.
>
> **Then they ask:** Do you also check a reply from an LLM? Yes. A model can return the wrong format, so check it before you use it.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `input("Question ")` | Read text from the user |
| `int(x)`, `float(x)` | Convert to a number |
| `str(x)` | Convert to text |
| `bool(x)` | `False` for empty, zero and `None` |

Read more: [input](https://docs.python.org/3/library/functions.html#input), [true and false values](https://docs.python.org/3/library/stdtypes.html#truth-value-testing)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[04 Data types and literals]] · Next: [[06 Operators]] →
