---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=D2h_qI6Tx4M"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 19. Comprehensions

*Stage 3, Data structures · Topic 19 of 53*

**In one sentence:** a comprehension builds a list, set or dictionary from other data in one line.

**Why you need it:** Python programmers use it very often, so you must be able to read it easily.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/D2h_qI6Tx4M/mqdefault.jpg)](https://www.youtube.com/watch?v=D2h_qI6Tx4M)
>
> - [Python Comprehensions](https://www.youtube.com/watch?v=D2h_qI6Tx4M) · CodeWithHarry · 16 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/datastructures.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Comprehension** | A short way to write a loop that builds a collection |
| **Filter** | Keep only some items |
| **Expression** | Code that gives a value, like `n * 2` |

## 1. From a loop to one line

This loop builds a new list:

```python
nums = [1, 2, 3]
result = []
for n in nums:
    result.append(n * 10)
print(result)
```

```text
[10, 20, 30]
```

This comprehension does the same:

```python
nums = [1, 2, 3]
result = [n * 10 for n in nums]
print(result)
```

```text
[10, 20, 30]
```

Read it like this: "give me `n * 10`, for each `n` in `nums`".

**Rule:** the first part is what you want in the new list. The `for` part says where the items come from.

## 2. Keep only some items

Add an `if` at the end:

```python
nums = [1, 2, 3, 4]
print([n * 10 for n in nums if n > 2])
```

```text
[30, 40]
```

| `n` | `n > 2`? | Added to the list |
| --- | --- | --- |
| 1 | False | nothing |
| 2 | False | nothing |
| 3 | True | 30 |
| 4 | True | 40 |

```mermaid
flowchart LR
    A["1. for n in nums<br/>take each item"]:::b --> B["2. if n > 2<br/>keep it?"]:::y --> C["3. n * 10<br/>add this"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

Python works in this order: `for`, then `if`, then the first part.

## 3. Choose between two values

Here the `if` and `else` come at the beginning:

```python
nums = [1, 2, 3, 4]
print(["big" if n > 2 else "small" for n in nums])
```

```text
['small', 'small', 'big', 'big']
```

| Where is the `if`? | What it does | Number of results |
| --- | --- | --- |
| At the end | Keeps or removes an item | Can be fewer |
| At the beginning, with `else` | Chooses the value | The same as before |

## 4. Sets and dictionaries

```python
words = ["hi", "hello", "yes"]
print({len(w) for w in ["hi", "no"]})
print({w: len(w) for w in words})
```

```text
{2}
{'hi': 2, 'hello': 5, 'yes': 3}
```

With `{ }` you get a set. With `key: value` inside, you get a dictionary.

## 5. Without a list: generator expression

If you only need one result, such as a sum, you do not need the brackets of a list:

```python
print(sum(n * n for n in [1, 2, 3]))
```

```text
14
```

Python calculates one value at a time and adds it. It does not store all the values, so it needs less memory. Topic 41 explains this.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `[n if n > 2 for n in nums]` | `SyntaxError` | A filter goes at the end: `[n for n in nums if n > 2]` |
| A very long comprehension | It is hard to read | Write a normal loop |
| Using it only to `print` | It builds a list you do not need | Use a normal `for` loop |

## In AI work

Clean the documents and remove the empty ones:

```python
docs = [" Python ", "", "  SQL"]
clean = [d.strip() for d in docs if d.strip()]
print(clean)
```

```text
['Python', 'SQL']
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
> print([x + 1 for x in [1, 2, 3] if x != 2])
> print(["even" if x % 2 == 0 else "odd" for x in [1, 2]])
> ```
>
> > [!success]- Answer
> > ```text
> > [2, 4]
> > ['odd', 'even']
> > ```
> >
> > An `if` at the end removes items. An `if`/`else` at the beginning keeps all items and chooses the value.
>
> **2. Fix it.** Python says `SyntaxError`. Keep only numbers above 2.
>
> ```python
> print([x if x > 2 for x in [1, 2, 3, 4]])
> ```
>
> > [!success]- Answer
> > ```python
> > print([x for x in [1, 2, 3, 4] if x > 2])
> > ```
> >
> > A filter goes at the end.
>
> **3. Fill the gap.** Map each word to its length.
>
> ```python
> print({___ for w in ["hi", "hello"]})
> ```
>
> > [!success]- Answer
> > `w: len(w)`
> >
> > `key: value` inside braces builds a dictionary.
>
> **4. Make it, from a blank file.** Exercise 19 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Where do you write a filter?
> At the end, after the `for`.

> [!question]- How do you build a dictionary?
> `{key: value for item in items}`

> [!question]- When is a normal loop better?
> When the line is long, or when you do several things for each item.

## Interview angle

> [!question]- Why does `sum(x * x for x in data)` need less memory than `sum([x * x for x in data])`?
> **A strong answer:** The first one creates one value at a time. The second one first builds the complete list in memory.
>
> **Then they ask:** When do you still need the list? When I use the values more than once, or when I need its length.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `[f(x) for x in items]` | A new list |
| `[x for x in items if ok(x)]` | Only some items |
| `{x for x in items}` | A set |
| `{k: v for k, v in pairs}` | A dictionary |
| `[x for row in grid for x in row]` | All items from a list of lists |

Read more: [list comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[18 Dictionaries]] · Next: [[20 collections module]] →
