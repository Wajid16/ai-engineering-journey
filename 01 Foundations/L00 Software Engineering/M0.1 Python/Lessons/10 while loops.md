---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=fGckTEH5DPI"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 10. while loops

*Stage 2, Decisions and loops · Topic 10 of 53*

**In one sentence:** a `while` loop repeats a block of code as long as a condition is true.

**Why you need it:** sometimes you don't know how many repeats you need. For example, you repeat until a job is finished or a limit is reached.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/fGckTEH5DPI/mqdefault.jpg)](https://www.youtube.com/watch?v=fGckTEH5DPI) [![Video 2|240](https://img.youtube.com/vi/Ai4fEP-QKSI/mqdefault.jpg)](https://www.youtube.com/watch?v=Ai4fEP-QKSI)
>
> - [While Loop in Python](https://www.youtube.com/watch?v=fGckTEH5DPI) · CampusX · 11 min
> - [Guessing Game in Python](https://www.youtube.com/watch?v=Ai4fEP-QKSI) · CampusX · 9 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Loop** | Code that repeats |
| **Condition** | A question with the answer `True` or `False`, like `count > 0` |
| **Block** | The indented lines inside the loop |
| **Infinite loop** | A loop that never stops |

## 1. How it works

```python
count = 3
while count > 0:
    print(count)
    count = count - 1
print("done")
```

```text
3
2
1
done
```

Python does this:

1. It checks the condition.
2. If the condition is `True`, it runs the block. Then it goes back to step 1.
3. If the condition is `False`, it skips the block and continues below the loop.

```mermaid
flowchart LR
    S["count = 3"]:::b --> Q{"count > 0?"}:::p
    Q -- True --> P["print count"]:::g --> U["count = count - 1"]:::y --> Q
    Q -- False --> E["print done"]:::b
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

Follow it round by round:

| Round | `count` at the start | `count > 0`? | Prints | `count` at the end |
| --- | --- | --- | --- | --- |
| 1 | 3 | True | 3 | 2 |
| 2 | 2 | True | 2 | 1 |
| 3 | 1 | True | 1 | 0 |
| 4 | 0 | **False** | nothing | the loop ends |

**Rule:** Python checks the condition before every round. If it is `False` the first time, the block never runs.

## 2. The three parts of a loop

| Part | In the example | If you forget it |
| --- | --- | --- |
| **Start value** | `count = 3` | `NameError` |
| **Condition** | `count > 0` | Python cannot run the file |
| **Change** | `count = count - 1` | The loop never stops |

Most mistakes are in the third part. If `count` never changes, `count > 0` is always true.

**Rule:** something inside the loop must change, so that the condition can become `False`.

If your program is stuck in an infinite loop, press **Ctrl+C** to stop it.

## 3. Stop from inside, with `break`

`break` ends the loop immediately. It is useful when you find out in the middle of the block that you are finished.

```python
total = 0
while True:
    total = total + 5
    if total >= 15:
        break
print(total)
```

```text
15
```

| Round | `total` | `total >= 15`? | Result |
| --- | --- | --- | --- |
| 1 | 5 | False | Repeat |
| 2 | 10 | False | Repeat |
| 3 | 15 | **True** | `break` ends the loop |

The condition here is `True`, so it never becomes `False`. Only `break` can stop this loop.

**Rule:** if you write `while True`, make sure the program will reach a `break`.

## 4. `while` or `for`?

| Situation | Use |
| --- | --- |
| Repeat until something happens | `while` |
| Go through a list, or repeat a known number of times | `for` (next note) |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| No change inside the loop | It never stops | Change the value in every round |
| `>` in place of `>=`, or the opposite | One round too many or too few | Make a table for the first and last round |

## In AI work

A model can read only a limited number of tokens (small pieces of text). Here each message uses 300 tokens and the limit is 1000. How many messages fit?

```python
used = 0
messages = 0
while used + 300 <= 1000:
    used = used + 300
    messages = messages + 1
print(messages, used)
```

```text
3 900
```

A fourth message would need 1200 tokens, so the condition is `False` and the loop ends.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> n = 1
> while n < 20:
>     n = n * 3
> print(n)
> ```
>
> > [!success]- Answer
> > ```text
> > 27
> > ```
> >
> > 1, 3, 9, 27. At 27 the condition is false, so it stops.
>
> **2. Fix it.** This never ends. Why?
>
> ```python
> n = 5
> while n > 0:
>     print(n)
> ```
>
> > [!success]- Answer
> > ```python
> > n = 5
> > while n > 0:
> >     print(n)
> >     n -= 2
> > ```
> >
> > Nothing changed `n`, so it was always 5 and the condition was always true.
>
> **3. Fill the gap.** Stop when `total` is more than 10.
>
> ```python
> total = 0
> while True:
>     total += 4
>     if total > 10:
>         ___
> print(total)
> ```
>
> > [!success]- Answer
> > `break`
> >
> > 4, 8, 12. Then `break` leaves the loop.
>
> **4. Make it, from a blank file.** Exercise 10 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- When does Python check the condition?
> Before every round, including the first.

> [!question]- Why does a loop never stop?
> Nothing inside the loop makes the condition `False`, and no `break` is reached.

> [!question]- When do you use `while` and not `for`?
> When you don't know how many repeats you need.

## Interview angle

> [!question]- Your program calls an API that sometimes fails. How do you repeat the call safely?
> **A strong answer:** Set a maximum number of attempts. Wait between attempts, and wait longer each time. Repeat only for errors that may go away, like a timeout.
>
> **Then they ask:** Why wait longer each time? The server may be busy. More waiting gives it time to recover.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `while condition:` | Repeat while the condition is true |
| `count -= 1` | Short form of `count = count - 1` |
| `break` | End the loop now |
| `while True:` | Repeat until a `break` |

Read more: [while](https://docs.python.org/3/reference/compound_stmts.html#while)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[09 match]] · Next: [[11 for loops and range]] →
