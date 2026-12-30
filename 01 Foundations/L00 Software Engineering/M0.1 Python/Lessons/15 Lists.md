---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=l0rgITwCXKg"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 15. Lists

*Stage 3, Data structures · Topic 15 of 53*

**In one sentence:** a list keeps several items in order, and you can change it.

**Why you need it:** chat messages, search results and files usually come in lists.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/l0rgITwCXKg/mqdefault.jpg)](https://www.youtube.com/watch?v=l0rgITwCXKg)
>
> - [Python Lists](https://www.youtube.com/watch?v=l0rgITwCXKg) · CampusX · 34 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/datastructures.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Item** | One value in a list |
| **Index** | The position of an item. It starts at 0 |
| **Append** | Add at the end |
| **O(1)** | The time stays about the same when the list gets longer |
| **O(n)** | The time grows with the number of items |

## 1. Create a list and read items

```python
colors = ["red", "green", "blue"]
print(colors[0])
print(colors[-1])
print(colors[0:2])
print(len(colors))
```

```text
red
blue
['red', 'green']
3
```

Index and slice work the same way as with strings.

## 2. Change a list

Unlike a string, a list can be changed.

```python
x = [1, 2]
x.append(3)
x.insert(0, 9)
x[1] = 5
x.remove(2)
print(x)
```

```text
[9, 5, 3]
```

| Line | The list after it |
| --- | --- |
| `x = [1, 2]` | `[1, 2]` |
| `x.append(3)` | `[1, 2, 3]` |
| `x.insert(0, 9)` | `[9, 1, 2, 3]` |
| `x[1] = 5` | `[9, 5, 2, 3]` |
| `x.remove(2)` | `[9, 5, 3]` |

`remove(2)` removes the first item with the **value** 2. It does not use the position.

## 3. Take an item out with `pop`

```python
x = ["a", "b", "c"]
last = x.pop()
print(last, x)
```

```text
c ['a', 'b']
```

`pop()` removes the last item and returns it.

## 4. `append` or `extend`?

```python
x = [1, 2]
x.append([3, 4])
print(x)
y = [1, 2]
y.extend([3, 4])
print(y)
```

```text
[1, 2, [3, 4]]
[1, 2, 3, 4]
```

`append` adds exactly one item. Here that item is a list. `extend` adds each item separately.

## 5. Sort a list

```python
nums = [3, 1, 2]
print(sorted(nums))
print(nums)
nums.sort()
print(nums)
```

```text
[1, 2, 3]
[3, 1, 2]
[1, 2, 3]
```

| Write | Changes your list? | Returns |
| --- | --- | --- |
| `sorted(nums)` | No | A new sorted list |
| `nums.sort()` | Yes | `None` |

**Rule:** never write `nums = nums.sort()`. It makes `nums` equal to `None`.

## 6. Which operations are slow?

```mermaid
flowchart LR
    A["append at the end"]:::g --> A1["Fast: O(1)<br/>no other item moves"]:::g
    B["insert at the start"]:::r --> B1["Slow for long lists: O(n)<br/>every item moves one place"]:::r
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

`x in my_list` is also O(n), because Python checks the items one by one.

Sometimes the list has no free space left. Then one `append` is slow, because Python may copy all items to a bigger place in memory. This happens rarely, so the average time stays O(1). The exact name for this is **amortized O(1)**.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `nums = nums.sort()` | `nums` becomes `None` | Write only `nums.sort()` |
| `b = a` to copy a list | Both names refer to the same list | `b = a.copy()`. See [[24 Mutability and references]] |
| `x.remove(5)` when 5 is not there | `ValueError` | Check first: `if 5 in x:` |

## In AI work

A chat is a list that gets longer. The program sends the whole list to the model each time:

```python
messages = []
messages.append("user: hi")
messages.append("assistant: hello")
print(len(messages))
print(messages[-1])
```

```text
2
assistant: hello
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
> x = [1, 2]
> x.append([3, 4])
> print(len(x))
> x.extend([5, 6])
> print(len(x))
> ```
>
> > [!success]- Answer
> > ```text
> > 3
> > 5
> > ```
> >
> > `append` adds one item, even if that item is a list.
>
> **2. Fix it.** This prints `None`. You want the sorted list.
>
> ```python
> x = [3, 1, 2]
> x = x.sort()
> print(x)
> ```
>
> > [!success]- Answer
> > ```python
> > x = [3, 1, 2]
> > x.sort()
> > print(x)
> > ```
> >
> > `.sort()` changes the list and gives back nothing.
>
> **3. Fill the gap.** Take the last item out and keep it.
>
> ```python
> stack = ["a", "b", "c"]
> last = stack.___
> print(last, stack)
> ```
>
> > [!success]- Answer
> > `pop()`
> >
> > `pop()` removes and returns.
>
> **4. Make it, from a blank file.** Exercise 15 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the difference between `append` and `extend`?
> `append` adds one item. `extend` adds each item of another list.

> [!question]- What does `nums.sort()` return?
> `None`. It sorts the list itself.

> [!question]- Why is inserting at the start slow?
> All other items must move one place.

## Interview angle

> [!question]- Why is `append` fast and `insert(0, x)` slow?
> **A strong answer:** `append` adds at the end, so the other items stay where they are. It is amortized O(1). `insert(0, x)` moves every item one place.
>
> **Then they ask:** What do you use if you must add at both ends? `collections.deque`.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `x.index(5)` | Position of the first 5 |
| `x.count(5)` | How many times 5 appears |
| `x.reverse()` | Reverse the list itself |
| `del x[0]` | Remove by position |
| `grid[1][0]` | A list of lists: row 1, column 0 |
| `a + b` | A new list with the items of both |

Read more: [more on lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[14 String methods]] · Next: [[16 Tuples]] →
