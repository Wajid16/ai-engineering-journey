---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=39FONNQb-vc"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 18. Dictionaries

*Stage 3, Data structures · Topic 18 of 53*

**In one sentence:** a dictionary stores pairs of a key and a value, and you use the key to find the value.

**Why you need it:** JSON data from APIs and AI models becomes dictionaries in Python. You will use them every day.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/39FONNQb-vc/mqdefault.jpg)](https://www.youtube.com/watch?v=39FONNQb-vc)
>
> - [Python Dictionary](https://www.youtube.com/watch?v=39FONNQb-vc) · CampusX · 17 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/datastructures.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Key** | The name you use to find a value |
| **Value** | The data stored for a key |
| **Pair** | One key with its value |
| **Nested** | One inside another |
| **JSON** | A common text format for sending data between programs |

## 1. Create, read, change

```python
user = {"name": "Sara", "age": 30}
print(user["name"])
user["age"] = 31
user["city"] = "Lahore"
print(user)
```

```text
Sara
{'name': 'Sara', 'age': 31, 'city': 'Lahore'}
```

`user["age"] = 31` changes the value, because the key exists. `user["city"] = "Lahore"` adds a new pair, because the key does not exist yet.

**Rule:** each key appears only once in a dictionary.

## 2. A key that does not exist

```python
user = {"name": "Sara"}
print(user["email"])
```

```text
KeyError: 'email'
```

Use `get` when a key may be missing:

```python
user = {"name": "Sara"}
print(user.get("email"))
print(user.get("email", "no email"))
```

```text
None
no email
```

| Write | If the key is missing |
| --- | --- |
| `d["k"]` | `KeyError` |
| `d.get("k")` | `None` |
| `d.get("k", 0)` | `0`, the value you chose |

## 3. Go through a dictionary

```python
prices = {"pen": 20, "book": 300}
for item, price in prices.items():
    print(item, price)
```

```text
pen 20
book 300
```

`items()` gives each key together with its value.

The pairs come in the order in which you added the keys. Python guarantees this from version 3.7. Changing the value of a key does not move it.

## 4. A dictionary inside a dictionary

```python
reply = {"choices": [{"text": "hi"}]}
print(reply["choices"])
print(reply["choices"][0])
print(reply["choices"][0]["text"])
```

```text
[{'text': 'hi'}]
{'text': 'hi'}
hi
```

```mermaid
flowchart LR
    A["reply"]:::b -- "['choices']" --> B["a list"]:::y -- "[0]" --> C["a dictionary"]:::y -- "['text']" --> D["'hi'"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

**Rule:** read nested data one step at a time. If you get an error, print each step.

## 5. Why it is fast

A dictionary uses the hash of the key, the same idea as in [[17 Sets]]. So finding a key is O(1) on average, even in a very large dictionary. This is also why a key must be a value that cannot change, like a string or a number.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `d["k"]` when the key may be missing | `KeyError` | `d.get("k")` |
| `5 in d` to search for a value | `in` checks only the keys | `5 in d.values()` |
| Adding or removing keys while looping over `d` | `RuntimeError` | Loop over a copy: `for k in list(d):` |

## In AI work

A model's reply often includes how many tokens it used:

```python
response = {"text": "Hello!", "usage": {"input": 12, "output": 3}}
usage = response["usage"]
print(usage["input"] + usage["output"])
```

```text
15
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
> d = {"a": 1}
> d["b"] = 2
> d["a"] = 9
> print(len(d), d["a"])
> print(1 in d)
> ```
>
> > [!success]- Answer
> > ```text
> > 2 9
> > False
> > ```
> >
> > An existing key is updated, not added twice. `in` checks keys, and 1 isn't a key.
>
> **2. Fix it.** Crashes when `age` is missing. Print `unknown` instead.
>
> ```python
> user = {"name": "Ali"}
> print(user["age"])
> ```
>
> > [!success]- Answer
> > ```python
> > user = {"name": "Ali"}
> > print(user.get("age", "unknown"))
> > ```
> >
> > `get` returns the second value when the key is missing.
>
> **3. Fill the gap.** Get the city.
>
> ```python
> data = {"user": {"city": "Lahore"}}
> print(data___)
> ```
>
> > [!success]- Answer
> > `["user"]["city"]`
> >
> > Use one key for each level. Start with the outer one.
>
> **4. Make it, from a blank file.** Exercise 18 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the difference between `d["k"]` and `d.get("k")`?
> If the key is missing, `d["k"]` gives an error and `d.get("k")` gives `None`.

> [!question]- How do you loop over keys and values?
> `for k, v in d.items():`

> [!question]- What does `in` check in a dictionary?
> The keys.

## Interview angle

> [!question]- You have one million orders. How do you group them by customer?
> **A strong answer:** Go through the orders once. Use the customer as the key, and a list of orders as the value. Each lookup is O(1) on average, so the total is O(n).
>
> **Then they ask:** What if the data is too big for memory? Work on it in parts, or let a database do the grouping.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `"k" in d` | Does the key exist? |
| `d.keys()`, `d.values()` | All keys, all values |
| `d.pop("k")` | Remove the pair and return its value |
| `d.update(other)` | Add the pairs of another dictionary |
| `a \| b` | A new dictionary from both. For equal keys, `b` is used |
| `d.setdefault("k", [])` | Return the value. If the key is missing, add `[]` first |

Read more: [dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[17 Sets]] · Next: [[19 Comprehensions]] →
