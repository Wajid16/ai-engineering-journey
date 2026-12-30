---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=ixmxgUf8yIg"
studied: 2026-12-30
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 7. f-strings

*Stage 1, First steps · Topic 7 of 53*

**In one sentence:** an f-string is text that can contain values from your program.

**Why you need it:** you use it for messages, reports and prompts. It is the easiest way to put a variable inside text.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/ixmxgUf8yIg/mqdefault.jpg)](https://www.youtube.com/watch?v=ixmxgUf8yIg)
>
> - [f-strings in Python](https://www.youtube.com/watch?v=ixmxgUf8yIg) · CodeWithHarry · 9 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/inputoutput.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **f-string** | A string with `f` before the first quote |
| **Braces** | The symbols `{` and `}` |
| **Format** | How a value looks, for example with 2 decimals |

## 1. Put values in text

```python
name = "Sara"
age = 30
print(f"{name} is {age} years old")
print(f"Next year: {age + 1}")
```

```text
Sara is 30 years old
Next year: 31
```

Python replaces each `{...}` with the value inside it. You can also write a calculation inside the braces.

**Rule:** write `f` before the quote. Without it, Python prints the braces as normal text.

## 2. Choose how a number looks

After the value, write a colon `:` and then the format.

```mermaid
flowchart LR
    W["{price:,.2f}"]:::p --> A["price<br/>the value"]:::b
    W --> B[",<br/>commas between thousands"]:::b
    W --> C[".2f<br/>2 decimals"]:::b
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

```python
price = 1234.5
print(f"{price:.2f}")
print(f"{price:,.2f}")
print(f"{0.256:.1%}")
```

```text
1234.50
1,234.50
25.6%
```

| Format | Meaning |
| --- | --- |
| `.2f` | 2 digits after the decimal point |
| `,` | Commas between thousands |
| `.1%` | Show as a percentage with 1 decimal |

## 3. Align text in columns

A number after the colon sets the width. `<` puts the text on the left, and `>` puts it on the right.

```python
print(f"{'pen':<8}{5:>6}")
print(f"{'notebook':<8}{120:>6}")
```

```text
pen          5
notebook   120
```

Both lines use the same widths, so the numbers line up.

## 4. Show a name and its value

```python
total = 42
print(f"{total=}")
```

```text
total=42
```

This is a quick way to check a variable when you look for a mistake.

## 5. The value does not change

```python
x = 3.14159
print(f"{x:.2f}")
print(x)
```

```text
3.14
3.14159
```

The f-string creates new text. `x` still has all its decimals.

**Rule:** use an f-string to show a number. Use `round(x, 2)` if you want to calculate with the rounded number.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| No `f` before the quote | It prints `{name}` | Write `f"..."` |
| `{x.2f}` | `SyntaxError` | Write the colon: `{x:.2f}` |
| You need a real brace in the text | Python thinks it is a value | Write it twice: `{{` and `}}` |

## In AI work

A prompt often has a fixed part and a part that changes:

```python
context = "Lahore is in Pakistan."
question = "Where is Lahore?"
prompt = f"Use only this text: {context}\nQuestion: {question}"
print(prompt)
```

```text
Use only this text: Lahore is in Pakistan.
Question: Where is Lahore?
```

This is the basic form of a RAG prompt: found text plus the user's question.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Predict.** What does it print?
>
> ```python
> n = 7
> print(f"{n} + 1 = {n + 1}")
> print("{n}")
> ```
>
> > [!success]- Answer
> > ```text
> > 7 + 1 = 8
> > {n}
> > ```
> >
> > The second line has no `f`, so Python prints the braces as text.
>
> **2. Fix it.** You want `Pi is 3.14`.
>
> ```python
> pi = 3.14159
> print(f"Pi is {pi.2f}")
> ```
>
> > [!success]- Answer
> > ```python
> > pi = 3.14159
> > print(f"Pi is {pi:.2f}")
> > ```
> >
> > A colon must separate the value from the format.
>
> **3. Fill the gap.** Print `42,000`.
>
> ```python
> n = 42000
> print(f"{n___}")
> ```
>
> > [!success]- Answer
> > `:,`
> >
> > `:,` adds the commas.
>
> **4. Make it, from a blank file.** Exercise 7 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- What does the `f` do?
> It tells Python to replace the braces with values.

> [!question]- How do you show 2 decimals?
> `{x:.2f}`

> [!question]- How do you show a variable's name and value?
> `{x=}`

## Interview angle

> [!question]- Is it safe to build an SQL query with an f-string?
> **A strong answer:** No. A user could type text that changes the query. This attack is called SQL injection. Send the values separately, as query parameters.
>
> **Then they ask:** Do prompts have a similar problem? Yes, it is called prompt injection: user text can contain instructions for the model. There is no complete solution, so limit what the model is allowed to do.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `{x:.2f}` | 2 decimals |
| `{x:,}` | Commas between thousands |
| `{x:.1%}` | Percentage |
| `{x:<10}` | Left, 10 characters wide |
| `{x:>10}` | Right, 10 characters wide |
| `{x=}` | Name and value |

Read more: [f-strings](https://docs.python.org/3/tutorial/inputoutput.html), [all formats](https://docs.python.org/3/library/string.html#format-specification-mini-language)

> [!success] That's Stage 1
> You can take text in, turn it into the right type, work with it, and show it clearly. Next: decisions and loops.

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
← [[06 Operators]] · Next: [[08 if, elif, else]] →
