---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=cNvZK0Wyoik"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 26. Recursion

*Stage 4, Functions and how Python thinks · Topic 26 of 53*

**In one sentence:** recursion means that a function calls itself to solve a smaller version of the same problem.

**Why you need it:** some data contains the same kind of data inside it, like folders in folders. Recursion is a natural way to work with it.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/cNvZK0Wyoik/mqdefault.jpg)](https://www.youtube.com/watch?v=cNvZK0Wyoik)
>
> - [Recursion using Python](https://www.youtube.com/watch?v=cNvZK0Wyoik) · CampusX · 45 min
>
> Read more: [official docs](https://docs.python.org/3/library/functools.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Recursion** | A function calls itself |
| **Base case** | The simplest input. The function answers it without calling itself |
| **Recursive step** | The function calls itself with a smaller input |
| **Call stack** | The list of function calls that have started but not finished |
| **Memoization** | Saving results, so the same work is not done twice |

## 1. A first example

The factorial of 4 is `4 * 3 * 2 * 1`, which is 24. You can also say: factorial of 4 is 4 times the factorial of 3. That is the same problem with a smaller number.

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(4))
```

```text
24
```

| Part | In the code |
| --- | --- |
| Base case | `if n <= 1: return 1` |
| Recursive step | `n * factorial(n - 1)` |

Why `n <= 1` and not `n == 1`? The factorial of 0 is also 1. With `n == 1`, `factorial(0)` would call `factorial(-1)`, then `factorial(-2)`, and never reach the base case.

**Rule:** test a recursive function with its smallest input, such as 0 or an empty list.

## 2. Follow the calls

First, each call waits for the next one:

| Call | Needs |
| --- | --- |
| `factorial(4)` | `4 * factorial(3)` |
| `factorial(3)` | `3 * factorial(2)` |
| `factorial(2)` | `2 * factorial(1)` |
| `factorial(1)` | Base case: returns 1 |

Then the results come back in the opposite order:

| Call | Returns |
| --- | --- |
| `factorial(1)` | 1 |
| `factorial(2)` | 2 * 1 = 2 |
| `factorial(3)` | 3 * 2 = 6 |
| `factorial(4)` | 4 * 6 = 24 |

```mermaid
flowchart LR
    A["factorial(4)"]:::b -- calls --> B["factorial(3)"]:::b -- calls --> C["factorial(2)"]:::b -- calls --> D["factorial(1)<br/>base case"]:::g
    D -. "returns 1" .-> C
    C -. "returns 2" .-> B
    B -. "returns 6" .-> A
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

**Rule:** every recursive function needs a base case, and every call must come closer to it.

You can watch the calls in [Python Tutor](https://pythontutor.com). Paste the code and click "Next".

## 3. Without a base case

```python
def down(n):
    return down(n - 1)

down(3)
```

```text
RecursionError: maximum recursion depth exceeded
```

The function never stops calling itself. Python allows about 1,000 waiting calls. Then it stops the program with this error.

## 4. Save results: memoization

In the Fibonacci series, each number is the sum of the two numbers before it: 0, 1, 1, 2, 3, 5, 8.

A simple recursive version calculates the same numbers again and again. `lru_cache` saves each result:

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(50))
```

```text
12586269025
```

| Version | Calls for `fib(50)` |
| --- | --- |
| Without `lru_cache` | More than 40 billion |
| With `lru_cache` | 51 calculations |

The line that starts with `@` is a **decorator**. It adds the saving to the function. Topic 42 explains decorators.

## 5. Recursion or a loop?

| Situation | Use |
| --- | --- |
| Data inside the same kind of data: folders, nested lists | Recursion |
| Simple repetition: count, add up a flat list | A loop |

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| No base case | `RecursionError` | Add it as the first lines of the function |
| Calling itself with the same input | `RecursionError` | Make the input smaller: `n - 1` |
| No `return` before the recursive call | The call gives `None`. Here `factorial(4)` then fails with a `TypeError`, because Python cannot multiply by `None` | `return n * factorial(n - 1)` |

## In AI work

Some tools that cut text into chunks use recursion. They first cut the text by paragraphs. If a part is still too long, they cut that part again by sentences, and then by words. The base case is a part that is short enough.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> def down(n):
>     if n == 0:
>         return
>     down(n - 1)
>     print(n)
>
> down(3)
> ```
>
> > [!success]- Answer
> > ```text
> > 1
> > 2
> > 3
> > ```
> >
> > The `print` comes **after** the recursive call. So each call prints only when the inner call has finished.
>
> **2. Fix it.** `RecursionError`. What's missing?
>
> ```python
> def total(n):
>     return n + total(n - 1)
>
> print(total(4))
> ```
>
> > [!success]- Answer
> > ```python
> > def total(n):
> >     if n == 0:
> >         return 0
> >     return n + total(n - 1)
> >
> > print(total(4))
> > ```
> >
> > There was no base case, so it never stopped.
>
> **3. Fill the gap.** Finish the recursive step: 2 to the power `n`.
>
> ```python
> def power(n):
>     if n == 0:
>         return 1
>     return ___
>
> print(power(5))
> ```
>
> > [!success]- Answer
> > `2 * power(n - 1)`
> >
> > Multiply once, and call the function with a smaller `n`.
>
> **4. Make it, from a blank file.** Exercise 26 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Which two parts does a recursive function need?
> A base case and a recursive step.

> [!question]- What happens without a base case?
> `RecursionError`.

> [!question]- What is memoization?
> Saving results, so the same input is not calculated again.

## Interview angle

> [!question]- When do you use recursion and not a loop?
> **A strong answer:** For nested data, like folders or trees, because the code follows the shape of the data. For simple repetition, I use a loop, because it needs less memory.
>
> **Then they ask:** The data could be 100,000 levels deep. What do you do? Python's recursion limit is about 1,000. So I use a loop and keep my own list of items that I still have to visit.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `if ...: return ...` | Base case, always first |
| `@lru_cache(maxsize=None)` | Save the results of a function |
| `isinstance(x, list)` | Check if an item is a list. Useful for nested data |

Read more: [functools.lru_cache](https://docs.python.org/3/library/functools.html#functools.lru_cache), [recursion limit](https://docs.python.org/3/library/sys.html#sys.getrecursionlimit)

> [!success] That's Stage 4
> You can write reusable code and explain what happens in memory. Next: classes, where data and functions live together.

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[25 lambda, map, filter, sorted]] · Next in the [[01 Foundations/L00 Software Engineering/M0.1 Python/Roadmap|Roadmap]]: topic 27, Classes and objects
