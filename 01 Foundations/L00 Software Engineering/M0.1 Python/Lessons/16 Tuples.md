---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=-ePqwviZx4I"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 16. Tuples

*Stage 3, Data structures · Topic 16 of 53*

**In one sentence:** a tuple keeps several values in a fixed order, and you cannot change it.

**Why you need it:** use it for values that belong together, like a name and an age. Functions also use tuples to return several results.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/-ePqwviZx4I/mqdefault.jpg)](https://www.youtube.com/watch?v=-ePqwviZx4I)
>
> - [Python Tuples](https://www.youtube.com/watch?v=-ePqwviZx4I) · CampusX · 12 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/datastructures.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Tuple** | A group of values, usually written in round brackets |
| **Record** | Values that describe one thing, like one person |
| **Unpack** | Give each value its own name |

## 1. Create a tuple

```python
person = ("Sara", 30)
print(person[0])
print(len(person))
```

```text
Sara
2
```

You read items by position, the same as in a list. But you cannot change them:

```python
person = ("Sara", 30)
person[1] = 31
```

```text
TypeError: 'tuple' object does not support item assignment
```

## 2. Unpack a tuple

```python
person = ("Sara", 30)
name, age = person
print(name)
print(age)
```

```text
Sara
30
```

```mermaid
flowchart LR
    T["('Sara', 30)"]:::b --> X["name = 'Sara'"]:::y
    T --> Y["age = 30"]:::y
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

Python gives the first value to the first name and the second value to the second name.

**Rule:** the number of names must be the same as the number of values.

## 3. Unpack the rest with a star

```python
first, *rest = (1, 2, 3, 4)
print(first)
print(rest)
```

```text
1
[2, 3, 4]
```

`first` gets one value. `*rest` gets all the other values, as a list.

## 4. A tuple with one item

```python
print(type((5)))
print(type((5,)))
```

```text
<class 'int'>
<class 'tuple'>
```

**Rule:** the comma makes the tuple, not the brackets.

## 5. List or tuple?

| | List | Tuple |
| --- | --- | --- |
| Can you change it? | Yes | No |
| Use it for | Many items of the same kind | One record with fixed parts |
| Example | `[90, 75, 60]` | `("Lahore", 31.5)` |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `(5)` for a tuple with one item | You get the number 5 | Write `(5,)` |
| Wrong number of names when unpacking | `ValueError` | Count the names, or use a star |
| Thinking a list inside a tuple is also fixed | The inner list can still change | Use a tuple inside too |

## In AI work

A search often returns pairs: the text and its score.

```python
results = [("Python guide", 0.91), ("SQL guide", 0.45)]
for text, score in results:
    print(text, score)
```

```text
Python guide 0.91
SQL guide 0.45
```

The `for` line unpacks each pair.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> a, *b, c = (1, 2, 3, 4)
> print(b)
> print(type((9)))
> ```
>
> > [!success]- Answer
> > ```text
> > [2, 3]
> > <class 'int'>
> > ```
> >
> > `*b` gets the middle values, as a list. `(9)` has no comma, so it's just 9.
>
> **2. Fix it.** This crashes with `too many values to unpack`.
>
> ```python
> name, age = ("Sara", 30, "Lahore")
> print(name, age)
> ```
>
> > [!success]- Answer
> > ```python
> > name, age, _ = ("Sara", 30, "Lahore")
> > print(name, age)
> > ```
> >
> > Three values need three names. `_` is the usual name for "I don't need this one".
>
> **3. Fill the gap.** Loop over the pairs.
>
> ```python
> for ___ in [("a", 1), ("b", 2)]:
>     print(word, n)
> ```
>
> > [!success]- Answer
> > `word, n`
> >
> > You can unpack in the `for` line.
>
> **4. Make it, from a blank file.** Exercise 16 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- How do you write a tuple with one item?
> `(5,)`

> [!question]- What does `a, *b = (1, 2, 3)` give?
> `a` is 1 and `b` is `[2, 3]`.

> [!question]- Can you change a tuple?
> No.

## Interview angle

> [!question]- When do you choose a tuple and not a list?
> **A strong answer:** When the values form one record and should not change. It protects the data, and it shows the reader that the shape is fixed.
>
> **Then they ask:** What if the record has many fields? Positions are hard to remember, so use a named tuple or a dataclass.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `a, b = 1, 2` | Create and unpack a tuple in one line |
| `return a, b` | Return two results as a tuple |
| `t.count(x)`, `t.index(x)` | Count a value, find its position |
| `tuple(my_list)` | Make a tuple from a list |

Read more: [tuples](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[15 Lists]] · Next: [[17 Sets]] →
