---
type: lesson
tool: "[[1 Python core]]"
module: "[[M0.1 Python]]"
source: "https://www.youtube.com/watch?v=-own5uTSKcc"
studied: 2026-12-30
in-my-words: false
recall-day-1: false
recall-day-7: false
recall-day-30: false
recall-score:
cssclasses:
  - lesson
---
# 1. Setup

*Stage 1, First steps · Topic 1 of 53*

**In one sentence:** to run Python code, you write it in a `.py` file and ask the Python program to run that file.

**Why you need it:** you will do this every day. When something fails, you must know which part failed: the file, the folder or the code.

> [!info] Not clear? Watch, then come back
> [![Video 1|240](https://img.youtube.com/vi/-own5uTSKcc/mqdefault.jpg)](https://www.youtube.com/watch?v=-own5uTSKcc)
>
> - [How to Install Python and VS Code on Windows 10/11 (2026)](https://www.youtube.com/watch?v=-own5uTSKcc) · Code With Prof Official · 8 min
>
> Read more: [official docs](https://docs.python.org/3/tutorial/interpreter.html)

## Words to know

| Word | Meaning |
| --- | --- |
| **Source file** | A text file with Python code. Its name ends in `.py` |
| **Python interpreter** | The program that reads your file and runs it |
| **VS Code** | An editor. You write code in it, but it does not run the code itself |
| **Terminal** | A window where you type commands |
| **Folder** | The place where your file is saved |

## 1. Install and check

| Step | What to do |
| --- | --- |
| Install Python | Download it from [python.org](https://www.python.org/downloads/). On Windows, tick **Add python.exe to PATH** |
| Install VS Code | Download it from [code.visualstudio.com](https://code.visualstudio.com/), then add the Python extension |
| Check | Type `python --version` in the terminal. It should show a version number |

If Windows cannot find `python`, close the terminal, open it again, and try `py --version`.

## 2. Run your first file

1. In VS Code, choose **File > Open Folder** and open the folder for your code. For this vault, create `code/01-python` and open it.
2. Choose **File > New File** and save it as `hello.py`.
3. Write one line in it:

```python
print("hello")
```

```text
hello
```

4. Save the file with **Ctrl+S**.
5. Choose **Terminal > New Terminal**. It opens in the same folder.
6. Type `python hello.py` and press Enter.

The Run button (a triangle, top right in VS Code) does step 6 for you. It needs the Python extension.

**Rule:** save the file before you run it. Python reads the saved file, not the text on your screen.

## 3. What Python does with your file

```mermaid
flowchart LR
    A["hello.py"]:::b --> B{"Is the syntax<br/>correct?"}:::p
    B -- No --> C["SyntaxError<br/>no line runs"]:::r
    B -- Yes --> D["Run line 1,<br/>then line 2, ..."]:::g
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef y fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef g fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef r fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef p fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

**Syntax** means the writing rules of Python, such as closing every bracket. Python checks the syntax of the whole file first. Then it runs the lines from top to bottom.

So there are two kinds of errors:

| Error | Example | Do earlier lines run? |
| --- | --- | --- |
| Syntax error | A missing bracket on line 10 | No, nothing runs |
| Runtime error | A wrong name on line 10 | Yes, lines 1 to 9 run first |

## 4. Read an error message

Start with the **last line**. It tells you what went wrong. Then look above it for the line number.

| The last line says | It usually means |
| --- | --- |
| `SyntaxError` | A bracket, quote or colon is missing |
| `IndentationError` | The spaces at the start of a line are wrong |
| `NameError` | You misspelled a name, or used it before creating it |
| `TypeError` | You used types that do not work together |
| `ValueError` | The type is correct, but the value is not possible |

**Rule:** read the last line first, then go to the line number.

## 5. Try one line quickly

Type `python` in the terminal without a file name. You see `>>>`. Now you can type one line and see its result immediately. Type `exit()` to leave.

## Common mistakes

| Mistake | What happens | What to do |
| --- | --- | --- |
| The terminal is in another folder | `No such file or directory` | Move to the correct folder with `cd folder_name` |
| You did not save the file | The old code runs | Save, then run again |

## In AI work

An AI app on a server starts the same way: a command such as `python app.py`. There is no VS Code on the server, so you need to be comfortable with the terminal.

## Code you typed

%% Yours. Type the examples yourself, change something, then paste 5 to 15 lines of your code here. %%

## Practice

Guess first, then open the answer.

> [!example] Practice box
>
> **1. Think.** You run `python hello.py` and see `can't open file ... No such file or directory`. The file exists. What's wrong?
>
> > [!success]- Answer
> > Your terminal is in a different folder. Move with `cd`, then run it again.
>
> **2. Think.** The last line of an error says `NameError: name 'prnt' is not defined`, and above it `line 4`. What do you do?
>
> > [!success]- Answer
> > Go to line 4. You typed `prnt` instead of `print`. The last line says *what*, the line number says *where*.
>
> **3. Think.** Put these in order: Python runs line 1 · you save the file · Python checks the syntax · you type `python app.py`.
>
> > [!success]- Answer
> > Save, type the command, syntax check, run line 1.
>
> **4. Make it, from a blank file.** Exercise 1 in [[01 Foundations/L00 Software Engineering/M0.1 Python/Practice|Practice]]. No answer here: write it, then ask Claude to review.

## Recall

> [!question]- Which program runs your code, VS Code or Python?
> Python. VS Code is only the editor.

> [!question]- Line 10 has a missing bracket. Does line 1 run?
> No. Python checks the syntax of the whole file first.

> [!question]- Which line of an error message do you read first?
> The last line.

## Interview angle

> [!question]- What happens when you run `python app.py`?
> **A strong answer:** Python reads the file and checks its syntax. It translates the code into a simpler form called bytecode. Then it runs the bytecode.
>
> **Then they ask:** Is Python compiled or interpreted? Both. It compiles your code to bytecode, and then the interpreter runs that bytecode.

## Cheat sheet

| Write | Meaning |
| --- | --- |
| `python file.py` | Run a file |
| `python` | Open `>>>` to try single lines |
| `exit()` | Leave `>>>` |
| `cd folder` | Move into a folder |
| **Ctrl+C** | Stop a running program |

Read more: [using the interpreter](https://docs.python.org/3/tutorial/interpreter.html), [errors](https://docs.python.org/3/tutorial/errors.html)

## In my words

%% Yours. Close the note, then write 3 lines from memory. Then tick in-my-words. %%

---
Next: [[02 print and comments]] →
