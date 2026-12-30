---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=bthQCK1QAmQ"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 9. match

*Stage 2, Decisions and loops · Topic 9 of 53*

**In one sentence:** `match` compares one value with several patterns and runs the first one that fits.

**Why you need it:** it is easy to read when one value can have many different cases, such as commands or status codes.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/bthQCK1QAmQ/mqdefault.jpg)](https://www.youtube.com/watch?v=bthQCK1QAmQ)
>
> - [Match Case Statements in Python](https://www.youtube.com/watch?v=bthQCK1QAmQ) · CodeWithHarry · 8 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/controlflow.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Pattern** | What you compare the value with |
| **`case`** | One pattern and its block |
| **`_`** | A pattern that fits every value |

## 1. Compare one value

```python
status = 404
match status:
    case 200:
        print("ok")
    case 404:
        print("not found")
    case _:
        print("something else")
```

```text
not found
```

| Pattern | Does 404 fit? | Result |
| --- | --- | --- |
| `200` | No | Try the next one |
| `404` | **Yes** | Run this block, then leave |
| `_` | not checked | Skipped |

`case _` fits everything. Put it last, for values you did not expect.

**Rule:** only the first pattern that fits runs. If no pattern fits, nothing happens.

## 2. Several values in one case

`|` means "or":

```python
status = 403
match status:
    case 401 | 403:
        print("no access")
    case _:
        print("other")
```

```text
no access
```

## 3. Match a structure and take out its parts

`match` can also check the shape of a list or dictionary.

```python
command = ["move", "north"]
match command:
    case ["stop"]:
        print("stopping")
    case ["move", direction]:
        print("moving", direction)
```

```text
moving north
```

```mermaid
flowchart LR
    C["['move', 'north']"]:::b --> A{"Two items,<br/>first is 'move'?"}:::p -- Yes --> D["direction = 'north'"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

The pattern `["move", direction]` fits a list with two items, where the first is `"move"`. Python stores the second item in `direction`.

## 4. `if` or `match`?

| Situation | Use |
| --- | --- |
| Ranges, like `x > 10` | `if` |
| Conditions with different variables | `if` |
| One value with many exact cases | `match` |
| Lists or dictionaries with a known shape | `match` |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| No `case _` | An unexpected value gives no message | Add `case _` at the end |
| `case limit:` to compare with a variable | It does not compare. It fits every value and stores it in `limit`. If another `case` comes after it, you get a `SyntaxError` | Use `if value == limit` |
| Python 3.9 or older | `SyntaxError` | Use Python 3.10 or newer |

## In AI work

An AI agent can either call a tool or give a final answer. `match` separates the two:

```python
reply = {"type": "tool", "name": "search"}
match reply:
    case {"type": "tool", "name": tool}:
        print("run the tool:", tool)
    case {"type": "answer", "text": text}:
        print(text)
```

```text
run the tool: search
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
> day = "sun"
> match day:
>     case "sat" | "sun":
>         print("rest")
>     case _:
>         print("work")
> ```
>
> > [!success]- Answer
> > ```text
> > rest
> > ```
> >
> > `|` means either one.
>
> **2. Fix it.** An unknown role prints nothing. Make it print `guest`.
>
> ```python
> role = "xyz"
> match role:
>     case "admin":
>         print("all")
> ```
>
> > [!success]- Answer
> > ```python
> > role = "xyz"
> > match role:
> >     case "admin":
> >         print("all")
> >     case _:
> >         print("guest")
> > ```
> >
> > `case _` fits every other value.
>
> **3. Fill the gap.** Store the number from the message in `seconds`.
>
> ```python
> msg = ["wait", 5]
> match msg:
>     case ["wait", ___]:
>         print(seconds)
> ```
>
> > [!success]- Answer
> > `seconds`
> >
> > A plain name in a pattern stores the value from that position.
>
> **4. Make it, from a blank file.** Exercise 9 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What does `case _` do?
> It fits every value that did not fit before.

> [!question]- What does `|` mean in a pattern?
> Or.

> [!question]- When is `if` better than `match`?
> For ranges, and for conditions with different variables.

## Interview angle

> [!question]- When do you choose `match`?
> **A strong answer:** When one value has several exact cases, or when I want to check a structure and take out its parts in one step.
>
> **Then they ask:** What happens when no case fits? Nothing, and there is no error. So I add `case _` to report unexpected values.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `case 1:` | The value is 1 |
| `case 1 \| 2:` | The value is 1 or 2 |
| `case [a, b]:` | A list with two items, stored in `a` and `b` |
| `case x if x > 5:` | Fits only when the extra condition is true |
| `case _:` | Everything else |

Read more: [match statements](https://docs.python.org/3/tutorial/controlflow.html#match-statements)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[08 if, elif, else]] · Next: [[10 while loops]] →
