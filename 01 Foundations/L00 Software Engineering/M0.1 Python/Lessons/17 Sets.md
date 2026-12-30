---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=XPDzwN1aXAQ"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 17. Sets

*Stage 3, Data structures · Topic 17 of 53*

**In one sentence:** a set keeps each value only once and can check very quickly if a value is inside.

**Why you need it:** use it to remove duplicates and to answer "have I seen this before?".

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/XPDzwN1aXAQ/mqdefault.jpg)](https://www.youtube.com/watch?v=XPDzwN1aXAQ)
>
> - [Python Sets](https://www.youtube.com/watch?v=XPDzwN1aXAQ) · CampusX · 18 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/datastructures.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Duplicate** | A value that appears more than once |
| **Hash** | A number that Python calculates from a value. It shows Python where to look for the value in memory |

## 1. Each value only once

```python
s = {3, 1, 3, 3}
s.add(5)
s.add(1)
print(len(s))
print(5 in s)
```

```text
3
True
```

The set contains 1, 3 and 5. Adding 1 again changes nothing.

A set has no positions, so `s[0]` gives an error. Do not depend on the order of the items.

**Rule:** an empty set is `set()`. `{}` creates an empty dictionary.

## 2. Remove duplicates from a list

```python
names = ["sara", "ali", "sara"]
print(sorted(set(names)))
```

```text
['ali', 'sara']
```

A set does not keep the original order. Here `sorted` puts the names in alphabetical order.

## 3. Compare two sets

```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)
print(a & b)
print(a - b)
```

```text
{1, 2, 3, 4}
{3}
{1, 2}
```

| Write | Meaning | Result |
| --- | --- | --- |
| `a \| b` | In `a`, in `b` or in both | `{1, 2, 3, 4}` |
| `a & b` | In both | `{3}` |
| `a - b` | In `a` but not in `b` | `{1, 2}` |
| `a ^ b` | In only one of them | `{1, 2, 4}` |

## 4. Why a set is fast

```mermaid
flowchart LR
    A["Is 7 in the list?"]:::r --> A1["Check item 1, item 2,<br/>item 3, ..."]:::r
    B["Is 7 in the set?"]:::g --> B1["Calculate the hash of 7"]:::g --> B2["Look in one place"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

A list checks its items one by one, so a longer list needs more time: O(n).

A set calculates the hash of the value, and the hash tells Python where to look. So the time stays about the same, even for millions of items. On average it is O(1).

This works only if the value cannot change. If it changed, its hash would change too. So you can put numbers, strings and tuples of such values in a set, but not lists.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `s = {}` for an empty set | You get a dictionary | `s = set()` |
| `s[0]` | `TypeError`. A set has no positions | Use a list if you need positions |
| `s.add([1, 2])` | `TypeError`. A list can change | Add a tuple: `s.add((1, 2))` |

## In AI work

Creating embeddings (numbers that represent text) costs money. Skip a document that was already processed:

```python
seen = set()
for doc_id in ["a1", "b2", "a1"]:
    if doc_id in seen:
        print("skip", doc_id)
    else:
        seen.add(doc_id)
        print("process", doc_id)
```

```text
process a1
process b2
skip a1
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
> s = {1, 2, 2, 3}
> s.add(3)
> print(len(s))
> print({1, 2} | {2, 3} == {1, 2, 3})
> ```
>
> > [!success]- Answer
> > ```text
> > 3
> > True
> > ```
> >
> > Adding something that's already there does nothing.
>
> **2. Fix it.** `seen` should be an empty set.
>
> ```python
> seen = {}
> seen.add(5)
> print(seen)
> ```
>
> > [!success]- Answer
> > ```python
> > seen = set()
> > seen.add(5)
> > print(seen)
> > ```
> >
> > `{}` makes a dictionary, which has no `add`.
>
> **3. Fill the gap.** Which guests haven't arrived?
>
> ```python
> invited = {"ali", "sara"}
> arrived = {"ali"}
> print(invited ___ arrived)
> ```
>
> > [!success]- Answer
> > `-`
> >
> > `-` keeps what's only on the left.
>
> **4. Make it, from a blank file.** Exercise 17 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- How do you create an empty set?
> `set()`

> [!question]- What does `a & b` give?
> The values that are in both sets.

> [!question]- Why can't you put a list in a set?
> A list can change, so Python cannot calculate a fixed hash for it.

## Interview angle

> [!question]- When do you change a list into a set?
> **A strong answer:** When I need to check many times if a value is inside. Each check is O(1) on average, and not O(n).
>
> **Then they ask:** What are the disadvantages? A set needs more memory, and it does not keep order or duplicates.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `s.discard(x)` | Remove `x`. No error if it is not there |
| `s.remove(x)` | Remove `x`. `KeyError` if it is not there |
| `a <= b` | Are all values of `a` also in `b`? |
| `frozenset(a)` | A set that cannot be changed |
| `list(dict.fromkeys(x))` | Remove duplicates and keep the order |

Read more: [sets](https://docs.python.org/3/tutorial/datastructures.html#sets)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[16 Tuples]] · Next: [[18 Dictionaries]] →
