---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=cNy9Pc35fRw"
studied:
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 13. Strings: index and slice

*Stage 3, Data structures · Topic 13 of 53*

**In one sentence:** you can take one character or a part of a string by using positions.

**Why you need it:** cutting long text into smaller parts is a normal step when you prepare documents for an AI model.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/cNy9Pc35fRw/mqdefault.jpg)](https://www.youtube.com/watch?v=cNy9Pc35fRw) [![Video 2|240](https://img.youtube.com/vi/ue1dZQKKLM8/mqdefault.jpg)](https://www.youtube.com/watch?v=ue1dZQKKLM8) [![Video 3|240](https://img.youtube.com/vi/DZmJxCEfkCs/mqdefault.jpg)](https://www.youtube.com/watch?v=DZmJxCEfkCs)
>
> - [Strings in Python](https://www.youtube.com/watch?v=cNy9Pc35fRw) · CampusX · 7 min
> - [Accessing Substrings from a String](https://www.youtube.com/watch?v=ue1dZQKKLM8) · CampusX · 11 min
> - [Editing and Deleting Strings in Python](https://www.youtube.com/watch?v=DZmJxCEfkCs) · CampusX · 5 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/introduction.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Index** | The position of a character. It starts at 0 |
| **Slice** | A part of a string, from one position to another |
| **Immutable** | Cannot be changed after it is created |

## 1. One character: index

Every character has two positions: one from the left and one from the right.

| Character | P | Y | T | H | O | N |
| --- | --- | --- | --- | --- | --- | --- |
| From the left | 0 | 1 | 2 | 3 | 4 | 5 |
| From the right | -6 | -5 | -4 | -3 | -2 | -1 |

```python
s = "PYTHON"
print(s[0])
print(s[-1])
print(len(s))
```

```text
P
N
6
```

`len(s)` gives the number of characters: 6. But the last position is 5, because counting starts at 0.

**Rule:** the first character is `s[0]`, and the last one is `s[-1]`.

## 2. A part of the text: slice

Write `s[start:stop]`. The start position is included. The stop position is **not** included.

```mermaid
flowchart LR
    P["P<br/>0"]:::b --- Y["Y<br/>1 start"]:::g --- T["T<br/>2"]:::g --- H["H<br/>3"]:::g --- O["O<br/>4 stop"]:::r --- N["N<br/>5"]:::b
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

```python
s = "PYTHON"
print(s[1:4])
print(s[:2])
print(s[2:])
```

```text
YTH
PY
THON
```

| Write | Meaning |
| --- | --- |
| `s[1:4]` | Positions 1, 2 and 3 |
| `s[:2]` | From the beginning, positions 0 and 1 |
| `s[2:]` | From position 2 to the end |

To check the length: `s[1:4]` has 4 - 1 = 3 characters.

## 3. Take steps

The full form is `s[start:stop:step]`.

```python
s = "PYTHON"
print(s[::2])
print(s[::-1])
```

```text
PTO
NOHTYP
```

Step 2 takes every second character. Step -1 goes backwards, so it gives the text in reverse order.

## 4. A string cannot be changed

```python
s = "PYTHON"
s[0] = "J"
```

```text
TypeError: 'str' object does not support item assignment
```

Strings are immutable. Create a new string instead:

```python
s = "PYTHON"
s = "J" + s[1:]
print(s)
```

```text
JYTHON
```

`s` now refers to a new string.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| `s[6]` when the last position is 5 | `IndexError` | Use `s[-1]` for the last character |
| Expecting `s[1:4]` to include position 4 | One character is missing | The stop position is not included |
| `s[0] = "J"` | `TypeError` | Build a new string |

## In AI work

A long text is often cut into smaller parts, called chunks. Chunks usually share some text (overlap), so that a sentence at the border is not lost:

```python
text = "ABCDEFGHIJ"
size = 4
overlap = 1
for start in range(0, len(text), size - overlap):
    print(text[start:start + size])
    if start + size >= len(text):
        break
```

```text
ABCD
DEFG
GHIJ
```

Each chunk starts with the last character of the chunk before it.

The `if` stops the loop when a chunk reaches the end of the text. Without it, you get one more chunk, `J`, which only repeats text you already have.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> s = "LAHORE"
> print(s[1], s[-1])
> print(s[2:4])
> print(s[4:])
> ```
>
> > [!success]- Answer
> > ```text
> > A E
> > HO
> > RE
> > ```
> >
> > Counting starts at 0, and the stop position is not included.
>
> **2. Fix it.** You want `Cat`.
>
> ```python
> s = "Bat"
> s[0] = "C"
> print(s)
> ```
>
> > [!success]- Answer
> > ```python
> > s = "Bat"
> > s = "C" + s[1:]
> > print(s)
> > ```
> >
> > Strings can't change, so build a new one.
>
> **3. Fill the gap.** Print the last 4 characters.
>
> ```python
> card = "1234567890123456"
> print(card[___])
> ```
>
> > [!success]- Answer
> > `-4:`
> >
> > Start 4 from the right and go to the end.
>
> **4. Make it, from a blank file.** Exercise 13 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What is the position of the first character?
> 0.

> [!question]- Does `s[2:5]` include position 5?
> No. It includes 2, 3 and 4.

> [!question]- How do you get the last 3 characters?
> `s[-3:]`

## Interview angle

> [!question]- Why are strings immutable in Python?
> **A strong answer:** Many parts of a program can safely use the same string, because nobody can change it. It also allows strings to be dictionary keys.
>
> **Then they ask:** Why is it slow to build a very long string with `+=` in a loop? Python may copy the text again in each round. Put the parts in a list and join them once at the end.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `len(s)` | Number of characters |
| `s[-3:]` | The last 3 characters |
| `"ab" * 3` | `"ababab"` |
| `r"C:\new"` | Raw text: the backslash is a normal character |

Read more: [strings](https://docs.python.org/3/tutorial/introduction.html#text)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[12 break, continue, pass]] · Next: [[14 String methods]] →
