---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=ww2uPkwSjjY"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 25. lambda, map, filter, sorted

*Stage 4, Functions and how Python thinks · Topic 25 of 53*

**In one sentence:** a lambda is a small function without a name, and functions like `sorted`, `map` and `filter` can use it.

**Why you need it:** sorting results by score is a very common task, and a lambda makes it one line.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/ww2uPkwSjjY/mqdefault.jpg)](https://www.youtube.com/watch?v=ww2uPkwSjjY)
>
> - [Lambda Functions in Python](https://www.youtube.com/watch?v=ww2uPkwSjjY) · CampusX · 35 min
>
> Read more: [official docs](https://docs.python.org/3/howto/sorting.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Lambda** | A function written in one expression, without a name |
| **`key`** | A function that tells `sorted` which value to compare |
| **`map`** | Applies a function to every item |
| **`filter`** | Keeps only the items for which a function gives a true result |

## 1. A function is also a value

You can give a function to another function, the same way you give a number or a string.

```python
words = ["banana", "fig", "kiwi"]
print(sorted(words, key=len))
```

```text
['fig', 'kiwi', 'banana']
```

We wrote `len` without brackets. We do not call it. We give it to `sorted`, and `sorted` calls it for each word.

| Word | `len(word)` |
| --- | --- |
| `"banana"` | 6 |
| `"fig"` | 3 |
| `"kiwi"` | 4 |

Then `sorted` puts the words in the order 3, 4, 6.

## 2. Write a lambda

These two functions do the same thing:

```python
def double(x):
    return x * 2

double2 = lambda x: x * 2
print(double(5), double2(5))
```

```text
10 10
```

The form is `lambda parameters: result`. There is no `return` word.

**Rule:** use a lambda for a short function that you need only once. In other cases, use `def`.

## 3. Sort with a lambda

```python
results = [("doc1", 0.4), ("doc2", 0.9), ("doc3", 0.7)]
best = sorted(results, key=lambda r: r[1], reverse=True)
print(best)
```

```text
[('doc2', 0.9), ('doc3', 0.7), ('doc1', 0.4)]
```

`r` is one tuple, such as `("doc1", 0.4)`. `r[1]` is its score. So `sorted` compares the scores. `reverse=True` puts the highest first.

```mermaid
flowchart LR
    A["doc1, doc2, doc3"]:::b -- "key gives" --> K["0.4, 0.9, 0.7"]:::y -- "highest first" --> B["doc2, doc3, doc1"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 4. `map` and `filter`

```python
nums = [1, 2, 3, 4]
print(list(map(lambda n: n * 10, nums)))
print(list(filter(lambda n: n > 2, nums)))
```

```text
[10, 20, 30, 40]
[3, 4]
```

`map` and `filter` do not calculate the results immediately. They wait until you ask for the items. `list()` asks for all of them.

A comprehension does the same work, and most people find it easier to read:

| `map` or `filter` | Comprehension |
| --- | --- |
| `map(lambda n: n * 10, nums)` | `[n * 10 for n in nums]` |
| `filter(lambda n: n > 2, nums)` | `[n for n in nums if n > 2]` |

## 5. Combine all items: `reduce`

```python
from functools import reduce

print(reduce(lambda a, b: a * b, [1, 2, 3, 4]))
```

```text
24
```

| Step | `a` | `b` | `a * b` |
| --- | --- | --- | --- |
| 1 | 1 | 2 | 2 |
| 2 | 2 | 3 | 6 |
| 3 | 6 | 4 | 24 |

The result of each step becomes `a` in the next step.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `key=len()` | `TypeError` | No brackets: `key=len` |
| Printing `map(...)` directly | You see `<map object ...>` | Use `list(map(...))` |
| Using the same `map` object twice | The second time it is empty | Save the result in a list |

## In AI work

After a search, keep only the best results:

```python
results = [("a", 0.4), ("b", 0.9), ("c", 0.7)]
top = sorted(results, key=lambda r: r[1], reverse=True)[:2]
print(top)
```

```text
[('b', 0.9), ('c', 0.7)]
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
> words = ["kiwi", "fig", "banana"]
> print(sorted(words, key=len))
> print(sorted(words)[0])
> ```
>
> > [!success]- Answer
> > ```text
> > ['fig', 'kiwi', 'banana']
> > banana
> > ```
> >
> > With `key=len`, Python compares the lengths. Without it, Python uses alphabetical order.
>
> **2. Fix it.** This prints something like `<map object at 0x...>`.
>
> ```python
> print(map(str.upper, ["a", "b"]))
> ```
>
> > [!success]- Answer
> > ```python
> > print(list(map(str.upper, ["a", "b"])))
> > ```
> >
> > `map` waits until you ask for the items. `list()` asks for all of them.
>
> **3. Fill the gap.** Sort by age, youngest first.
>
> ```python
> people = [("Ali", 30), ("Sara", 25)]
> print(sorted(people, key=___))
> ```
>
> > [!success]- Answer
> > `lambda p: p[1]`
> >
> > Look at position 1 of each item.
>
> **4. Make it, from a blank file.** Exercise 25 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What does `key` do in `sorted`?
> It gives the value to compare for each item.

> [!question]- Why do we write `key=len` and not `key=len()`?
> We give the function to `sorted`. We do not call it ourselves.

> [!question]- What do `map` and `filter` return?
> An object that gives the items one by one. Use `list()` to get a list.

## Interview angle

> [!question]- Python's sort is stable. What does that mean?
> **A strong answer:** Items with the same key stay in their original order.
>
> **Then they ask:** You need only the best 10 of a million items. Do you sort all of them? No. `heapq.nlargest(10, items)` finds them without sorting everything.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `sorted(x, key=f)` | Sort by the result of `f` |
| `sorted(x, reverse=True)` | Biggest first |
| `max(x, key=f)` | The item with the biggest `f` result |
| `key=lambda r: (r[0], r[1])` | Sort by the first value, then by the second |

Read more: [sorting guide](https://docs.python.org/3/howto/sorting.html), [lambda](https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[24 Mutability and references]] · Next: [[26 Recursion]] →
