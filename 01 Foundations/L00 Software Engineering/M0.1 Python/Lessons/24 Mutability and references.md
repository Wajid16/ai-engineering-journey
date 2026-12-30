---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=GaJ_LmHd0E8"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 24. Mutability and references

*Stage 4, Functions and how Python thinks · Topic 24 of 53*

**In one sentence:** some values can be changed after you create them, and every name that refers to the same value sees the change.

**Why you need it:** without this, a list can change when you don't expect it. It is a common bug and a common interview topic.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/GaJ_LmHd0E8/mqdefault.jpg)](https://www.youtube.com/watch?v=GaJ_LmHd0E8)
>
> - [Python Deep Dive](https://www.youtube.com/watch?v=GaJ_LmHd0E8) · CampusX · 51 min
>
> Read more: [official docs](https://docs.python.org/3/faq/programming.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Object** | A value stored in memory |
| **Reference** | The connection from a name to an object |
| **Mutable** | Can be changed after it is created |
| **Immutable** | Cannot be changed after it is created |

| Mutable | Immutable |
| --- | --- |
| list, dict, set | int, float, str, bool, tuple |

## 1. `=` does not copy a list

```python
a = [1, 2]
b = a
b.append(3)
print(a)
```

```text
[1, 2, 3]
```

We changed the list using `b`, but `a` shows the change too. Follow it line by line:

| Line | `a` shows | `b` shows | Lists in memory |
| --- | --- | --- | --- |
| `a = [1, 2]` | `[1, 2]` | not created yet | 1 |
| `b = a` | `[1, 2]` | `[1, 2]` | 1, the same list |
| `b.append(3)` | `[1, 2, 3]` | `[1, 2, 3]` | still 1 |

`b = a` gives the same list a second name. There is only one list, so both names show the same content.

**Rule:** `=` never copies a list. It only adds another name for it.

## 2. Make a real copy

```python
a = [1, 2]
b = a.copy()
b.append(3)
print(a, b)
```

```text
[1, 2] [1, 2, 3]
```

Now there are two lists, so changing one does not change the other.

```mermaid
flowchart LR
    subgraph S["b = a"]
        a(["a"]):::y --> L["one list"]:::r
        b(["b"]):::y --> L
    end
    subgraph C["b = a.copy()"]
        a2(["a"]):::y --> L1["list 1"]:::g
        b2(["b"]):::y --> L2["list 2"]:::g
    end
    S ~~~ C
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

**Rule:** if you want a separate list, use `.copy()`.

## 3. Change an object, or assign a new one?

These two lines look similar, but they do different things:

| Code | What happens | Do other names see it? |
| --- | --- | --- |
| `b.append(3)` | Changes the same list | Yes |
| `b = [9]` | Makes `b` refer to a new list | No |

```python
a = [1, 2]
b = a
b = [9]
print(a, b)
```

```text
[1, 2] [9]
```

This is also why numbers never cause this problem. A number is immutable, so you can only assign a new one.

## 4. Lists and functions

When you pass a list to a function, Python does not copy it. The function works on the same list.

```python
def add_end(items):
    items.append("END")

words = ["a", "b"]
add_end(words)
print(words)
```

```text
['a', 'b', 'END']
```

Inside the function the list is called `items`. Outside it is called `words`. It is one list with two names, the same as in part 1.

**Rule:** if a function changes a list you gave it, your list changes.

## 5. A list as a default value

```python
def add(item, box=[]):
    box.append(item)
    return box

print(add("a"))
print(add("b"))
```

```text
['a']
['a', 'b']
```

You may expect the second result to be `['b']`. But Python creates the default list **once**, when it reads the `def` line. It does not create a new list for each call.

| Step | The default list |
| --- | --- |
| Python reads `def` | `[]` is created |
| `add("a")` | `['a']` |
| `add("b")` | `['a', 'b']`, the same list again |

The solution is to use `None`, and create the list inside the function:

```python
def add(item, box=None):
    if box is None:
        box = []
    box.append(item)
    return box

print(add("a"))
print(add("b"))
```

```text
['a']
['b']
```

**Rule:** never use a list, dict or set as a default value. Use `None`.

## 6. A list inside a list

`.copy()` copies only the outer list. The inner lists are still shared. This is called a **shallow copy**.

`copy.deepcopy()` copies the inner lists too. This is called a **deep copy**.

```python
import copy

a = [[1], [2]]
shallow = a.copy()
deep = copy.deepcopy(a)
a[0].append(9)
print(shallow)
print(deep)
```

```text
[[1, 9], [2]]
[[1], [2]]
```

| | Outer list | Inner lists |
| --- | --- | --- |
| `b = a` | Shared | Shared |
| `a.copy()` | New | Shared |
| `copy.deepcopy(a)` | New | New |

**Rule:** for a simple list, use `.copy()`. For lists inside lists, use `deepcopy()` if everything must be separate.

> [!tip] See it move
> Paste any code from this note into [Python Tutor](https://pythontutor.com) and click "Next". It draws the names and the lists after every line.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `b = a` to copy a list | Both names share one list | `b = a.copy()` |
| `def f(x, items=[])` | All calls share one list | `items=None`, then create it inside |
| `[[0] * 3] * 3` for a grid | All three rows are the same list | `[[0] * 3 for _ in range(3)]` |

## In AI work

A chat app keeps the messages of each user in a list. If that list is a default value, all users share it. One user could then see another user's messages.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> a = [1]
> b = a
> c = a.copy()
> a.append(2)
> print(b, c)
> print(a is b, a is c)
> ```
>
> > [!success]- Answer
> > ```text
> > [1, 2] [1]
> > True False
> > ```
> >
> > `b` is the same list. `c` is a separate copy.
>
> **2. Fix it.** Each call should start with a new, empty list.
>
> ```python
> def log(msg, lines=[]):
>     lines.append(msg)
>     return lines
>
> log(1)
> print(log(2))
> ```
>
> > [!success]- Answer
> > ```python
> > def log(msg, lines=None):
> >     if lines is None:
> >         lines = []
> >     lines.append(msg)
> >     return lines
> >
> > log(1)
> > print(log(2))
> > ```
> >
> > The default list was made once and shared. Now it's made inside, on each call.
>
> **3. Fill the gap.** Copy a list of lists so nothing is shared.
>
> ```python
> import copy
> a = [[1]]
> b = copy.___(a)
> a[0].append(2)
> print(b)
> ```
>
> > [!success]- Answer
> > `deepcopy`
> >
> > `copy()` would still share the inner list.
>
> **4. Make it, from a blank file.** Exercise 24 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Does `b = a` copy a list?
> No. Both names refer to the same list.

> [!question]- When do you need `deepcopy`?
> When the list contains other lists or dicts, and you want those to be separate too.

> [!question]- When does Python create a default value?
> Once, when it reads the `def` line.

## Interview angle

> [!question]- If you pass a list to a function, can the function change your list?
> **A strong answer:** Yes. The function gets a reference to the same list, so `append` changes it. But if the function assigns a new list to its own name, your list stays the same.
>
> **Then they ask:** How do you protect your list? Copy it first, or write the function so that it returns a new list.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `a == b` | Is the content equal? |
| `a is b` | Is it the same object? |
| `id(a)` | A number that identifies the object |
| `x = x + [4]` | Creates a new list |
| `x += [4]` | Changes the same list |

When no name refers to an object any more, Python removes it from memory. This is called **garbage collection**.

Read more: [Python FAQ](https://docs.python.org/3/faq/programming.html), [copy](https://docs.python.org/3/library/copy.html)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[23 Flexible arguments]] · Next: [[25 lambda, map, filter, sorted]] →
