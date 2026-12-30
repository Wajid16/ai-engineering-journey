---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=EHxqc8Vy3H8"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 8. if, elif, else

*Stage 2, Decisions and loops · Topic 8 of 53*

**In one sentence:** `if` runs a block of code only when a condition is true.

**Why you need it:** programs must make decisions: is the user logged in, did the call fail, is the score high enough?

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/EHxqc8Vy3H8/mqdefault.jpg)](https://www.youtube.com/watch?v=EHxqc8Vy3H8) [![Video 2|240](https://img.youtube.com/vi/PbpuN5yI68o/mqdefault.jpg)](https://www.youtube.com/watch?v=PbpuN5yI68o)
>
> - [If-else Statements in Python](https://www.youtube.com/watch?v=EHxqc8Vy3H8) · CampusX · 13 min
> - [Indentation in Python](https://www.youtube.com/watch?v=PbpuN5yI68o) · CampusX · 9 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Condition** | An expression that is true or false |
| **Block** | The indented lines that belong together |
| **Indentation** | The spaces at the start of a line. Use 4 |

## 1. `if` and `else`

```python
age = 15
if age >= 18:
    print("adult")
else:
    print("minor")
print("done")
```

```text
minor
done
```

`age >= 18` is false, so Python skips the first block and runs the `else` block. The last line is not indented, so it always runs.

## 2. More than two choices: `elif`

```python
temp = 28
if temp > 35:
    print("hot")
elif temp > 20:
    print("nice")
else:
    print("cold")
```

```text
nice
```

Python checks the conditions from top to bottom:

| Step | Condition | Result | What Python does |
| --- | --- | --- | --- |
| 1 | `28 > 35` | False | Checks the next one |
| 2 | `28 > 20` | **True** | Runs this block, then leaves |
| 3 | `else` | not checked | Skipped |

```mermaid
flowchart LR
    A{"temp > 35?"}:::p -- True --> H["print hot"]:::r
    A -- False --> B{"temp > 20?"}:::p
    B -- True --> N["print nice"]:::g
    B -- False --> C["print cold"]:::b
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

**Rule:** only the first true block runs. So the order of the conditions matters.

## 3. Indentation shows what is inside

```python
score = 40
if score > 50:
    print("passed")
    print("well done")
print("finished")
```

```text
finished
```

The two indented lines are inside the `if`. `print("finished")` is outside.

## 4. Values that count as false

You can write a value without a comparison:

```python
items = []
if items:
    print("we have items")
else:
    print("the list is empty")
```

```text
the list is empty
```

| Counts as false | Counts as true |
| --- | --- |
| `False`, `None`, `0`, `""`, `[]`, `{}` | Almost everything else |

## 5. A short form

When you only choose between two values, you can write it in one line:

```python
age = 20
label = "adult" if age >= 18 else "minor"
print(label)
```

```text
adult
```

## 6. An `if` inside an `if`

```python
logged_in = True
is_admin = False
if logged_in:
    if is_admin:
        print("show settings")
    else:
        print("show profile")
else:
    print("please log in")
```

```text
show profile
```

Python checks the inner `if` only when the outer condition is true. The inner `else` belongs to the inner `if`, because both have the same indentation.

**Rule:** if you only need both conditions to be true, `if a and b:` is easier to read than two levels.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `if x = 5:` | `SyntaxError` | Use `==` to compare |
| No colon after the condition | `SyntaxError` | End the line with `:` |
| Two separate `if`s in place of `elif` | Python checks both, and both blocks can run | Use `elif` when only one block should run |
| A general condition above a specific one | The specific block never runs | Put the most specific condition first |

## In AI work

A search gives a score. If the score is low, it is better to say "I don't know" than to guess:

```python
score = 0.42
if score >= 0.7:
    print("Answer from the document")
else:
    print("I don't know")
```

```text
I don't know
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
> n = 50
> if n > 10:
>     print("A")
> elif n > 40:
>     print("B")
> print("C")
> ```
>
> > [!success]- Answer
> > ```text
> > A
> > C
> > ```
> >
> > The first condition is true, so Python does not check the `elif`. `print("C")` is outside, so it always runs.
>
> **2. Fix it.** A 70-year-old should be `senior`.
>
> ```python
> age = 70
> if age >= 18:
>     print("adult")
> elif age >= 60:
>     print("senior")
> ```
>
> > [!success]- Answer
> > ```python
> > age = 70
> > if age >= 60:
> >     print("senior")
> > elif age >= 18:
> >     print("adult")
> > ```
> >
> > 70 is also bigger than 18, so the first block ran. Put the more specific condition first.
>
> **3. Fill the gap.** Print `empty` when the list has nothing in it.
>
> ```python
> items = []
> if ___:
>     print("empty")
> ```
>
> > [!success]- Answer
> > `not items`
> >
> > An empty list counts as false, so `not items` is true.
>
> **4. Make it, from a blank file.** Exercise 8 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- When does Python check an `elif`?
> Only when all conditions above it are false.

> [!question]- How does Python know which lines are inside the `if`?
> By the indentation.

> [!question]- Does an empty list count as true or false?
> False.

## Interview angle

> [!question]- Your function has many `if`s inside each other. How do you make it easier to read?
> **A strong answer:** Check the bad cases first and `return` immediately. Then the main code does not need extra indentation.
>
> **Then they ask:** What if you have 20 similar cases? Use a dictionary that connects each case to its result.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `if a: ... elif b: ... else: ...` | Only the first true block runs |
| `x if condition else y` | Choose one of two values |
| `if not items:` | True when `items` is empty |

Read more: [if statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[07 f-strings]] · Next: [[09 match]] →
