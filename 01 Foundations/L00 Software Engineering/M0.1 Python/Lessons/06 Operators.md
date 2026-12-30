---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=cPmiugHYvSI"
studied: 
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 6. Operators

*Stage 1, First steps · Topic 6 of 53*

**In one sentence:** an operator is a symbol or word that calculates with values, compares them or combines conditions.

**Why you need it:** every decision in a program uses comparisons, for example "the call failed **and** we have attempts left".

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/cPmiugHYvSI/mqdefault.jpg)](https://www.youtube.com/watch?v=cPmiugHYvSI)
>
> - [Operators in Python](https://www.youtube.com/watch?v=cPmiugHYvSI) · CampusX · 16 min
>
> Read more: [official docs](https://docs.python.org/3/library/stdtypes.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Operator** | A symbol or word like `+`, `==` or `and` |
| **Expression** | Code that gives a value, like `2 + 3` |
| **Remainder** | The part left over after a whole-number division |
| **Condition** | An expression that is true or false |

## 1. Calculate

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `+` `-` `*` | Add, subtract, multiply | `4 * 3` | `12` |
| `/` | Divide | `7 / 2` | `3.5` |
| `//` | Divide and round down | `7 // 2` | `3` |
| `%` | Remainder | `7 % 2` | `1` |
| `**` | Power | `2 ** 3` | `8` |

`//` and `%` are useful together. For example, put 17 items into boxes of 5:

```python
print(17 // 5)
print(17 % 5)
```

```text
3
2
```

You fill 3 boxes, and 2 items are left over.

To change a variable by some amount, there is a short form:

```python
count = 3
count += 1
print(count)
```

```text
4
```

`count += 1` means `count = count + 1`.

## 2. Compare

A comparison gives `True` or `False`.

| Operator | Question |
| --- | --- |
| `==` | Are they equal? |
| `!=` | Are they different? |
| `<` `>` | Is it smaller? Is it bigger? |
| `<=` `>=` | Is it smaller or equal? Is it bigger or equal? |

```python
age = 20
print(age == 20)
print(18 <= age <= 60)
```

```text
True
True
```

**Rule:** `=` assigns a value. `==` compares two values.

## 3. Combine conditions

| Operator | `True` when |
| --- | --- |
| `a and b` | Both are true |
| `a or b` | At least one is true |
| `not a` | `a` is false |

```python
age = 20
has_ticket = False
print(age >= 18 and has_ticket)
print(age >= 18 or has_ticket)
```

```text
False
True
```

## 4. Python stops early

With `and`, if the left side is false, the answer is already false. So Python does not run the right side. This is called **short-circuit evaluation**.

```mermaid
flowchart LR
    L{"Left side<br/>of 'and'"}:::p -- False --> S["Stop.<br/>The right side does not run"]:::r
    L -- True --> R["Run the right side"]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

This helps you avoid errors:

```python
count = 0
total = 50
print(count != 0 and total / count > 5)
```

```text
False
```

`total / count` would be a division by zero. But `count != 0` is false, so Python never does the division.

`or` also stops early: it stops when the left side is true.

## 5. Check inside, check identity

| Operator | Question | Example |
| --- | --- | --- |
| `in` | Is it inside? | `"a" in "cat"` is `True` |
| `is` | Is it the same object? | `x is None` |

**Rule:** use `is` to check for `None`. Use `==` to compare values.

## 6. Which operator runs first?

From first to last:

1. `**`
2. `*` `/` `//` `%`
3. `+` `-`
4. Comparisons, `in`, `is`
5. `not`
6. `and`
7. `or`

If you are not sure, use brackets: `(2 + 3) * 4`.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `x == "a" or "b"` | It counts as true for every `x`, because `"b"` is text that is not empty | `x in ("a", "b")` |
| `-7 // 2` | The result is `-4`, because `//` rounds down | Remember: down means towards the smaller number |

## In AI work

You often need a default setting:

```python
user_limit = None
limit = user_limit or 10
print(limit)
```

```text
10
```

`None` counts as false, so `or` gives the right side. Be careful: a real `0` also counts as false and would be replaced by 10.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> print(10 - 2 * 3)
> print(7 // 2, 7 % 2)
> print(5 > 3 and 2 > 4)
> ```
>
> > [!success]- Answer
> > ```text
> > 4
> > 3 1
> > False
> > ```
> >
> > Multiply first. 2 goes into 7 three times with 1 left. `and` needs both sides.
>
> **2. Fix it.** This always prints `match`, even for `"z"`. Fix it. (`A if condition else B` chooses one of two values. You will learn it in topic 8.)
>
> ```python
> x = "z"
> print("match" if x == "a" or "b" else "no")
> ```
>
> > [!success]- Answer
> > ```python
> > x = "z"
> > print("match" if x in ("a", "b") else "no")
> > ```
> >
> > `"b"` alone counts as true. `in` checks against both.
>
> **3. Fill the gap.** Add 5 to `score`, the short way.
>
> ```python
> score = 10
> score ___ 5
> print(score)
> ```
>
> > [!success]- Answer
> > `+=`
> >
> > `+=` adds the number to the current value.
>
> **4. Make it, from a blank file.** Exercise 6 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- How do you check that `n` is even?
> `n % 2 == 0`

> [!question]- When does `and` skip the right side?
> When the left side is false.

> [!question]- How do you check for `None`?
> `x is None`

## Interview angle

> [!question]- What is short-circuit evaluation?
> **A strong answer:** `and` and `or` stop when the result is known. You can put a safety check on the left, and the right side runs only when it is safe.
>
> **Then they ask:** What is the risk of `value or default`? If `0` or `""` is a correct value, it gets replaced. Check `value is None` instead.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `x += 1` | Short for `x = x + 1`. Also `-=`, `*=`, `/=` |
| `a < x < b` | `x` is between `a` and `b` |
| `x not in items` | `x` is not inside |
| `x is not None` | `x` has a value |

Read more: [comparisons](https://docs.python.org/3/library/stdtypes.html#comparisons), [operator order](https://docs.python.org/3/reference/expressions.html#operator-precedence)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[05 Input and type conversion]] · Next: [[07 f-strings]] →
