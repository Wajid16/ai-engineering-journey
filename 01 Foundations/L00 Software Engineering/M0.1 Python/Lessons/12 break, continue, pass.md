---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=lgs_o6mDzdU"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 12. break, continue, pass

*Stage 2, Decisions and loops · Topic 12 of 53*

**In one sentence:** `break` ends a loop, `continue` skips to the next round, and `pass` does nothing.

**Why you need it:** you often want to stop a search when you find the item, or skip data that is not correct.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/lgs_o6mDzdU/mqdefault.jpg)](https://www.youtube.com/watch?v=lgs_o6mDzdU)
>
> - [Break, Continue and Pass Statements in Python](https://www.youtube.com/watch?v=lgs_o6mDzdU) · CampusX · 8 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **`break`** | End the loop now |
| **`continue`** | End this round and start the next one |
| **`pass`** | Do nothing. It fills a block that cannot be empty |

## 1. `continue` skips one round

```python
for n in [4, -1, 7]:
    if n < 0:
        continue
    print(n)
```

```text
4
7
```

For `-1`, Python reaches `continue`. It skips the `print` and goes to the next number.

## 2. `break` ends the loop

```python
for n in [4, 0, 7]:
    if n == 0:
        break
    print(n)
```

```text
4
```

At `0` the loop ends. Python never looks at 7.

## 3. Both together

```python
for n in [4, -1, 7, 0, 9]:
    if n < 0:
        continue
    if n == 0:
        break
    print(n)
```

```text
4
7
```

| `n` | `n < 0`? | `n == 0`? | What happens |
| --- | --- | --- | --- |
| 4 | False | False | Prints 4 |
| -1 | **True** | not checked | `continue`: next number |
| 7 | False | False | Prints 7 |
| 0 | False | **True** | `break`: the loop ends |
| 9 | | | Never reached |

```mermaid
flowchart LR
    N["Next item"]:::b --> C{"What does<br/>Python reach?"}:::p
    C -- continue --> N
    C -- "end of the block" --> N
    C -- break --> X["The loop ends"]:::r
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 4. `pass` does nothing

Python does not allow an empty block. Use `pass` when you want to write the code later:

```python
def send_email():
    pass

print("no error")
```

```text
no error
```

`def` creates a function. You will learn it in topic 22.

## 5. `else` after a loop

A loop can have an `else` block. It runs only if the loop finished **without** a `break`.

```python
for name in ["ali", "sara"]:
    if name == "omar":
        print("found")
        break
else:
    print("omar is not in the list")
```

```text
omar is not in the list
```

**Rule:** read the `else` of a loop as "if there was no `break`".

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| Thinking `break` ends all loops | It ends only the loop it is in | Put the loops in a function and use `return` |
| `continue` in a `while` loop, above the line that changes the value | The loop never stops | Change the value before `continue` |

## In AI work

Skip empty documents, and stop when the token limit is reached:

```python
used = 0
for tokens in [300, 0, 500, 400]:
    if tokens == 0:
        continue
    if used + tokens > 1000:
        break
    used = used + tokens
print(used)
```

```text
800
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
> for n in range(6):
>     if n == 1:
>         continue
>     if n == 4:
>         break
>     print(n)
> ```
>
> > [!success]- Answer
> > ```text
> > 0
> > 2
> > 3
> > ```
> >
> > `continue` skipped 1. `break` ended the loop at 4, so 5 was never reached.
>
> **2. Fix it.** This loop never ends, because `n` stays 2. Fix it.
>
> ```python
> n = 0
> while n < 4:
>     if n == 2:
>         continue
>     print(n)
>     n += 1
> ```
>
> > [!success]- Answer
> > ```python
> > n = 0
> > while n < 4:
> >     if n == 2:
> >         n += 1
> >         continue
> >     print(n)
> >     n += 1
> > ```
> >
> > `continue` skipped the line `n += 1`, so `n` stayed 2. Change `n` before `continue`. A `for n in range(4)` loop is easier, because it changes `n` for you.
>
> **3. Fill the gap.** Print `all good` only if no number was negative.
>
> ```python
> for n in [3, 8, 2]:
>     if n < 0:
>         break
> ___:
>     print("all good")
> ```
>
> > [!success]- Answer
> > `else`
> >
> > `else` on a loop means "there was no break".
>
> **4. Make it, from a blank file.** Exercise 12 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the difference between `break` and `continue`?
> `break` ends the loop. `continue` ends only this round.

> [!question]- When does the `else` of a loop run?
> When the loop ends without a `break`.

> [!question]- What does `pass` do?
> Nothing. It fills an empty block.

## Interview angle

> [!question]- How do you leave two nested loops at the same time?
> **A strong answer:** Put both loops in a function and use `return`.
>
> **Then they ask:** When is `continue` useful? When you check for a bad item at the start of the block and skip it. Then the main code needs less indentation.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `break` | End the loop |
| `continue` | Go to the next round |
| `pass` | Do nothing |
| `for ... else` | `else` runs if there was no `break` |

Read more: [break, continue and else](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements)

> [!success] That's Stage 2
> Your programs can now choose and repeat. Next: containers for different kinds of data.

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[11 for loops and range]] · Next: [[13 Strings, index and slice]] →
