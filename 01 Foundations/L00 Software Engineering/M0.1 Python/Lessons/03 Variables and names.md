---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=_pNx8uEmHI0"
studied: 2026-12-30
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 3. Variables and names

*Stage 1, First steps · Topic 3 of 53*

**In one sentence:** a variable is a name that refers to a value.

**Why you need it:** your program must remember things, such as a user's question or a model's reply. A name lets you use the value again later.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/_pNx8uEmHI0/mqdefault.jpg)](https://www.youtube.com/watch?v=_pNx8uEmHI0) [![Video 2|240](https://img.youtube.com/vi/QmSL27U7RDc/mqdefault.jpg)](https://www.youtube.com/watch?v=QmSL27U7RDc)
>
> - [Variables in Python](https://www.youtube.com/watch?v=_pNx8uEmHI0) · CampusX · 10 min
> - [Keywords and Identifiers in Python](https://www.youtube.com/watch?v=QmSL27U7RDc) · CampusX · 8 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/introduction.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Value** | A piece of data, like `5` or `"hi"` |
| **Variable** | A name that refers to a value |
| **Assign** | Make a name refer to a value, using `=` |
| **Keyword** | A word Python already uses, like `if` or `class` |

## 1. Create a variable

```python
city = "Lahore"
print(city)
```

```text
Lahore
```

`city` is the name. `"Lahore"` is the value. `=` connects them.

**Rule:** the name goes on the left and the value goes on the right.

## 2. Change a variable

```python
x = 5
x = x + 1
print(x)
```

```text
6
```

In maths, `x = x + 1` is impossible. In Python, `=` does not mean "equal". It means "assign".

Python does the second line in two steps:

1. It calculates the right side: `5 + 1` is `6`.
2. It makes `x` refer to `6`.

**Rule:** Python calculates the right side first. Then it assigns the result to the name.

## 3. Two names, one value

```python
a = 5
b = a
a = 9
print(a, b)
```

```text
9 5
```

Follow it line by line:

| Line | `a` refers to | `b` refers to |
| --- | --- | --- |
| `a = 5` | 5 | not created yet |
| `b = a` | 5 | 5 |
| `a = 9` | **9** | 5 |

```mermaid
flowchart LR
    subgraph S1["After b = a"]
        a1(["a"]):::y --> v1["5"]:::b
        b1(["b"]):::y --> v1
    end
    subgraph S2["After a = 9"]
        a2(["a"]):::y --> v2["9"]:::b
        b2(["b"]):::y --> v3["5"]:::b
    end
    S1 --> S2
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

`b = a` does not connect `b` to `a`. It makes `b` refer to the value that `a` has at that moment. Later, `a` changes to 9, but `b` still refers to 5.

**Rule:** assigning a new value to one name never changes another name.

## 4. Choose a good name

| Rule | Correct | Wrong |
| --- | --- | --- |
| Use only letters, digits and `_` | `user_name` | `user-name` |
| Do not start with a digit | `try2` | `2try` |
| Do not use a keyword | `class_name` | `class` |

Capital letters matter: `name` and `Name` are two different variables.

Python programmers write normal names in small letters (`user_name`) and fixed values in capitals (`MAX_TRIES`).

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| Using a name before you create it | `NameError` | Assign it first, and check the spelling |
| Naming a variable `input`, `str` or `list` | Python's own `input`, `str` or `list` stops working in your file | Choose another name, like `items` |

## In AI work

```python
question = "What is RAG?"
prompt = "Answer in one line: " + question
print(prompt)
```

```text
Answer in one line: What is RAG?
```

Clear names like `question`, `prompt` and `reply` make AI code easy to read.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> x = 3
> y = x
> x = x + 1
> print(x, y)
> ```
>
> > [!success]- Answer
> > ```text
> > 4 3
> > ```
> >
> > `x` now refers to 4. `y` still refers to 3.
>
> **2. Fix it.** Python refuses to run this. Why?
>
> ```python
> 2nd_name = 'Sara'
> print(2nd_name)
> ```
>
> > [!success]- Answer
> > ```python
> > second_name = 'Sara'
> > print(second_name)
> > ```
> >
> > A name can't start with a digit.
>
> **3. Fill the gap.** Give both names a value in one line.
>
> ```python
> city, temp = ___
> print(city, temp)
> ```
>
> > [!success]- Answer
> > `"Lahore", 31`
> >
> > Python matches them by position: first to first, second to second.
>
> **4. Make it, from a blank file.** Exercise 3 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. Before you run it, make a table like the one in part 3. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What does `=` do?
> It calculates the right side, then makes the name on the left refer to the result.

> [!question]- After `a = 5`, `b = a`, `a = 9`, what is `b`?
> `5`. Only `a` was assigned a new value.

> [!question]- Is `2nd_try` a correct name?
> No. A name cannot start with a digit.

## Interview angle

> [!question]- What happens in memory when you write `b = a`?
> **A strong answer:** Python does not copy the value. Both names now refer to the same value.
>
> **Then they ask:** Can this cause a problem? Yes, if the value can change, like a list. A change made with one name is visible with the other. See [[24 Mutability and references]].

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `x = 5` | Create a variable, or give it a new value |
| `a, b = 1, 2` | Assign two names in one line |
| `x = y = 0` | Both names refer to the same value |
| `x = 5`, then `x = "hi"` | Allowed. A name can refer to a value of another type |

Read more: [names and values](https://docs.python.org/3/faq/programming.html), [keywords](https://docs.python.org/3/reference/lexical_analysis.html)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[02 print and comments]] · Next: [[04 Data types and literals]] →
