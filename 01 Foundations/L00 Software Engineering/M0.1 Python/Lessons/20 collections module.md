---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=586MelBMBoY"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 20. collections module

*Stage 3, Data structures · Topic 20 of 53*

**In one sentence:** the `collections` module has special containers for counting, grouping and working at both ends.

**Why you need it:** these jobs are very common. The special containers make the code shorter and safer.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/586MelBMBoY/mqdefault.jpg)](https://www.youtube.com/watch?v=586MelBMBoY)
>
> - [Python Collections Module Explained](https://www.youtube.com/watch?v=586MelBMBoY) · Quick Research Reviews (QRR) · 11 min
>
> Read more: [official docs](https://docs.python.org/3/library/collections.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Module** | A file with ready code that you can import |
| **`Counter`** | A dictionary that counts items |
| **`defaultdict`** | A dictionary that creates a value for a missing key |
| **`deque`** | A list-like container that is fast at both ends. Say "deck" |
| **`namedtuple`** | A tuple whose parts have names |

## 1. Which one do I need?

```mermaid
flowchart LR
    Q["I want to..."]:::p --> A["count items"]:::b --> A1["Counter"]:::g
    Q --> B["group items"]:::b --> B1["defaultdict"]:::g
    Q --> C["add and remove<br/>at both ends"]:::b --> C1["deque"]:::g
    Q --> D["give names to<br/>the parts of a tuple"]:::b --> D1["namedtuple"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## 2. Count with `Counter`

```python
from collections import Counter

c = Counter("banana")
print(c["a"])
print(c["z"])
print(c.most_common(1))
```

```text
3
0
[('a', 3)]
```

`Counter` counts every letter. A letter that never appears has the count 0, and there is no error. `most_common(1)` gives the most frequent item with its count.

## 3. Group with `defaultdict`

With a normal dictionary, you must first create a list for each new key. `defaultdict(list)` does it for you:

```python
from collections import defaultdict

teams = defaultdict(list)
teams["red"].append("Ali")
teams["blue"].append("Sara")
teams["red"].append("Omar")
print(dict(teams))
```

```text
{'red': ['Ali', 'Omar'], 'blue': ['Sara']}
```

| Line | What happens |
| --- | --- |
| `teams["red"].append("Ali")` | `"red"` is missing, so Python creates `[]`, then adds Ali |
| `teams["blue"].append("Sara")` | `"blue"` is missing, so Python creates `[]`, then adds Sara |
| `teams["red"].append("Omar")` | `"red"` exists, so Python only adds Omar |

## 4. Work at both ends with `deque`

```python
from collections import deque

line = deque(["b", "c"])
line.append("d")
line.appendleft("a")
print(line.popleft())
print(line)
```

```text
a
deque(['b', 'c', 'd'])
```

With a list, adding or removing at the start is slow, because all items move. With a `deque`, both ends are fast.

`deque(maxlen=3)` keeps at most 3 items. When it is full and you append a new item, Python removes the oldest one.

## 5. Names for tuple parts: `namedtuple`

```python
from collections import namedtuple

City = namedtuple("City", "name temp")
c = City("Lahore", 31)
print(c.name)
print(c.temp)
```

```text
Lahore
31
```

`c.name` is easier to understand than `c[0]`.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `defaultdict(list())` | `TypeError` | Give the function without brackets: `defaultdict(list)` |
| Reading a missing key in a `defaultdict` | Python creates that key | To check only, use `key in d` |
| `my_list.pop(0)` in a long loop | It is slow | Use a `deque` and `popleft()` |

## In AI work

Find out which error happens most often in your logs:

```python
from collections import Counter

errors = ["timeout", "rate limit", "timeout"]
print(Counter(errors).most_common(1))
```

```text
[('timeout', 2)]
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
> from collections import Counter
> c = Counter("hello")
> print(c["l"], c["z"])
> ```
>
> > [!success]- Answer
> > ```text
> > 2 0
> > ```
> >
> > A `Counter` gives 0 for an item that is not there.
>
> **2. Fix it.** This crashes with `KeyError`.
>
> ```python
> groups = {}
> groups["a"].append(1)
> print(groups["a"])
> ```
>
> > [!success]- Answer
> > ```python
> > from collections import defaultdict
> > groups = defaultdict(list)
> > groups["a"].append(1)
> > print(groups["a"])
> > ```
> >
> > `defaultdict(list)` creates the missing list for you.
>
> **3. Fill the gap.** Remove the first name and print it.
>
> ```python
> from collections import deque
> q = deque(["ali", "sara"])
> print(q.___)
> ```
>
> > [!success]- Answer
> > `popleft()`
> >
> > `popleft` is fast at the front. A list's `pop(0)` isn't.
>
> **4. Make it, from a blank file.** Exercise 20 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Which one counts items?
> `Counter`.

> [!question]- What does `defaultdict(list)` do for a missing key?
> It creates an empty list for that key.

> [!question]- Why use a `deque` in place of a list?
> Adding and removing at the start is fast.

## Interview angle

> [!question]- How do you keep only the newest events in memory?
> **A strong answer:** Use a `deque` with `maxlen`. Adding is fast, and old events are removed automatically, so memory does not keep growing.
>
> **Then they ask:** What if you need the events from the last 5 minutes? Store the time with each event, and remove old events from the left side.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `Counter(items)` | Count every item |
| `c.most_common(3)` | The 3 most frequent items |
| `defaultdict(int)` | Missing keys start at 0 |
| `d.appendleft(x)`, `d.popleft()` | Add and remove at the start of a `deque` |

Read more: [collections](https://docs.python.org/3/library/collections.html)

> [!success] That's Stage 3
> **Which container?** In order and changing: list. Fixed record: tuple. Unique values or fast checks: set. Find a value by its key: dictionary.

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[19 Comprehensions]] · Next: [[21 Built-ins and modules]] →
