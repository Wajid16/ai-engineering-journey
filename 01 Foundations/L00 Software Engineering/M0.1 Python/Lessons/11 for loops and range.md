---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=mMCelsWjfac"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 11. for loops and range

*Stage 2, Decisions and loops · Topic 11 of 53*

**In one sentence:** a `for` loop goes through a group of items, one at a time.

**Why you need it:** most programs do the same work for each item: each file, each message, each search result.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/mMCelsWjfac/mqdefault.jpg)](https://www.youtube.com/watch?v=mMCelsWjfac) [![Video 2|240](https://img.youtube.com/vi/QU3zhcSBWKU/mqdefault.jpg)](https://www.youtube.com/watch?v=QU3zhcSBWKU)
>
> - [For Loop In Python](https://www.youtube.com/watch?v=mMCelsWjfac) · CampusX · 10 min
> - [Nested Loops in Python](https://www.youtube.com/watch?v=QU3zhcSBWKU) · CampusX · 7 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Loop variable** | The name that refers to the current item |
| **Iterate** | Go through the items one by one |
| **`range`** | Creates a series of numbers |
| **Nested loop** | A loop inside another loop |

## 1. Go through a list

```python
for color in ["red", "green", "blue"]:
    print(color)
```

```text
red
green
blue
```

| Round | `color` | Prints |
| --- | --- | --- |
| 1 | `"red"` | red |
| 2 | `"green"` | green |
| 3 | `"blue"` | blue |

In every round, Python assigns the next item to `color` and runs the block. After the last item, the loop ends.

```mermaid
flowchart LR
    Q{"Is there<br/>a next item?"}:::p -- Yes --> D["color = next item<br/>run the block"]:::g --> Q
    Q -- No --> E["Continue below<br/>the loop"]:::b
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 2. Repeat with numbers: `range`

| Write | Numbers |
| --- | --- |
| `range(4)` | 0, 1, 2, 3 |
| `range(2, 5)` | 2, 3, 4 |
| `range(2, 10, 3)` | 2, 5, 8 |
| `range(3, 0, -1)` | 3, 2, 1 |

The form is `range(start, stop, step)`.

**Rule:** the stop number is never included. For 1 to 5, write `range(1, 6)`.

## 3. Add up values in a loop

```python
total = 0
for n in [10, 20, 5]:
    total = total + n
print(total)
```

```text
35
```

| Round | `n` | `total` after the round |
| --- | --- | --- |
| before | | 0 |
| 1 | 10 | 10 |
| 2 | 20 | 30 |
| 3 | 5 | 35 |

You will use this pattern very often: start with a value, and update it in every round.

## 4. Get the position too: `enumerate`

```python
for i, name in enumerate(["Ali", "Sara"]):
    print(i, name)
```

```text
0 Ali
1 Sara
```

Positions start at 0. To start at 1, write `enumerate(names, start=1)`.

## 5. Go through two lists together: `zip`

```python
for name, city in zip(["Ali", "Sara"], ["Lahore", "London"]):
    print(name, city)
```

```text
Ali Lahore
Sara London
```

`zip` takes the first items together, then the second items, and so on.

## 6. A loop inside a loop

```python
for letter in ["a", "b"]:
    for number in [1, 2]:
        print(letter, number)
```

```text
a 1
a 2
b 1
b 2
```

For each letter, the inner loop runs completely. Then the outer loop goes to the next letter.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `range(5)` when you want 1 to 5 | You get 0 to 4 | `range(1, 6)` |
| Removing items from the list you are looping over | Some items are skipped | Loop over a copy: `for x in items.copy():` |
| `for i in range(len(items))` | It works, but it is harder to read | Use `for item in items`, or `enumerate` |

## In AI work

In RAG, a program prepares each document in a loop:

```python
docs = ["Python guide", "SQL guide"]
for i, doc in enumerate(docs, start=1):
    print(f"Document {i}: {doc}")
```

```text
Document 1: Python guide
Document 2: SQL guide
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
> for i in range(1, 8, 3):
>     print(i)
> ```
>
> > [!success]- Answer
> > ```text
> > 1
> > 4
> > 7
> > ```
> >
> > Start at 1, add 3 each time, and stop before 8.
>
> **2. Fix it.** You want the sum of 1 to 5, which is 15.
>
> ```python
> total = 0
> for n in range(1, 5):
>     total += n
> print(total)
> ```
>
> > [!success]- Answer
> > ```python
> > total = 0
> > for n in range(1, 6):
> >     total += n
> > print(total)
> > ```
> >
> > The stop number is never included, so write 6 to include 5.
>
> **3. Fill the gap.** Print each colour with its position, starting at 0.
>
> ```python
> for i, c in ___(["red", "blue"]):
>     print(i, c)
> ```
>
> > [!success]- Answer
> > `enumerate`
> >
> > `enumerate` gives the position and the item.
>
> **4. Make it, from a blank file.** Exercise 11 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Does `range(5)` include 5?
> No. It gives 0, 1, 2, 3, 4.

> [!question]- When do you use `enumerate`?
> When you need the position and the item.

> [!question]- What does `zip` do when one list is shorter?
> It stops at the end of the shorter list.

## Interview angle

> [!question]- A nested loop is fast with 100 items but very slow with 100,000. Why?
> **A strong answer:** For every item, the inner loop goes through all items again. With 1,000 times more items, there is about 1,000,000 times more work.
>
> **Then they ask:** How can you avoid the inner loop? Often with a set or dictionary, because they can find an item without checking all of them.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `for x in items:` | Go through a list |
| `for ch in "hi":` | Go through the characters |
| `for key in d:` | Go through the keys of a dictionary |
| `for line in file:` | Go through the lines of a file |

Read more: [for](https://docs.python.org/3/tutorial/controlflow.html#for-statements), [range](https://docs.python.org/3/tutorial/controlflow.html#the-range-function)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[10 while loops]] · Next: [[12 break, continue, pass]] →
