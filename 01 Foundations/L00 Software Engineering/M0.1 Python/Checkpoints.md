---
type: checkpoint
tool: "[[1 Python core]]"
cssclasses:
  - lesson
---
# Checkpoints

*One per stage. The topics are mixed on purpose, so you also have to decide **which** idea you need. An interview is similar.*

> [!tip] How to use it
> Try it a day or more after finishing the stage, without opening the notes. 3 of 4 right means move on. Anything you miss, reread only that note.

## Stage 1 First steps

> [!example] Mixed practice
>
> **1. Predict.** What does it print?
>
> ```python
> a = "3"
> b = 4
> print(a * b)
> print(int(a) * b)
> ```
>
> > [!success]- Answer
> > ```text
> > 3333
> > 12
> > ```
> >
> > Text repeats. A number multiplies.
>
> **2. Fix it.** One wrong type causes two problems. You want `Total: 7.50`.
>
> ```python
> price = "2.5"
> print(f"Total: {price * 3:.2f}")
> ```
>
> > [!success]- Answer
> > ```python
> > price = float("2.5")
> > print(f"Total: {price * 3:.2f}")
> > ```
> >
> > `price` was text, so `* 3` repeated it, and `.2f` does not work with text. Converting it to `float` fixes both problems.
>
> **3. Predict.** What does it print?
>
> ```python
> x = 7
> y = x
> x += 3
> print(x % 4, y // 2, x > y)
> ```
>
> > [!success]- Answer
> > ```text
> > 2 3 True
> > ```
> >
> > `x` is 10, `y` is still 7.
>
> **4. Think.** A config file says `DEBUG=False`. Your code does `if debug:` and debug mode is on. Why?
>
> > [!success]- Answer
> > The value is the text `"False"`, which isn't empty, so it counts as true. Compare the text instead: `debug == "True"`.

## Stage 2 Decisions and loops

> [!example] Mixed practice
>
> **1. Predict.** What does it print?
>
> ```python
> for n in range(2, 9, 2):
>     if n == 4:
>         continue
>     if n > 7:
>         break
>     print(n)
> else:
>     print("end")
> ```
>
> > [!success]- Answer
> > ```text
> > 2
> > 6
> > ```
> >
> > 2 prints, 4 is skipped, 6 prints, and at 8 the loop ends. After a `break`, the `else` does not run.
>
> **2. Fix it.** It should count 3 tries, but says 4.
>
> ```python
> tries = 0
> while tries <= 3:
>     tries += 1
> print(tries)
> ```
>
> > [!success]- Answer
> > ```python
> > tries = 0
> > while tries < 3:
> >     tries += 1
> > print(tries)
> > ```
> >
> > With `<=`, the loop also runs when `tries` is 3. That is one round too many.
>
> **3. Think.** `for`, `while` or `match`? (a) Read each line of a file. (b) Wait until a job is finished. (c) Handle five kinds of command.
>
> > [!success]- Answer
> > (a) `for`, (b) `while`, (c) `match`.
>
> **4. Predict.** What does it print?
>
> ```python
> x = 0
> if x:
>     print("yes")
> elif x == 0:
>     print("zero")
> else:
>     print("no")
> ```
>
> > [!success]- Answer
> > ```text
> > zero
> > ```
> >
> > 0 counts as false, so Python checks the next condition.

## Stage 3 Data structures

> [!example] Mixed practice
>
> **1. Think.** Pick the container: (a) IDs you've already processed. (b) Chat messages in order. (c) Price by product name. (d) A fixed latitude and longitude.
>
> > [!success]- Answer
> > (a) set, (b) list, (c) dictionary, (d) tuple.
>
> **2. Predict.** What does it print?
>
> ```python
> d = {"a": [1, 2]}
> d["a"].append(3)
> print(len(d), len(d["a"]))
> print(d["a"][-1])
> ```
>
> > [!success]- Answer
> > ```text
> > 1 3
> > 3
> > ```
> >
> > There is still one key, but its list now has 3 items.
>
> **3. Fix it.** You want the unique words, sorted, as one line: `a b c`.
>
> ```python
> words = ["b", "a", "c", "a"]
> print(" ".join(set(words).sort()))
> ```
>
> > [!success]- Answer
> > ```python
> > words = ["b", "a", "c", "a"]
> > print(" ".join(sorted(set(words))))
> > ```
> >
> > A set has no `sort`. `sorted()` accepts anything you can loop over and gives a list.
>
> **4. Predict.** What does it print?
>
> ```python
> pairs = [("x", 1), ("y", 2)]
> print({k: v * 10 for k, v in pairs if v > 1})
> ```
>
> > [!success]- Answer
> > ```text
> > {'y': 20}
> > ```
> >
> > Python unpacks each pair, keeps it only if `v > 1`, and then adds `k: v * 10`.

## Stage 4 Functions and how Python thinks

> [!example] Mixed practice
>
> **1. Predict.** What does it print?
>
> ```python
> def change(items, n):
>     items.append(n)
>     n = 100
>
> x = [1]
> y = 5
> change(x, y)
> print(x, y)
> ```
>
> > [!success]- Answer
> > ```text
> > [1, 5] 5
> > ```
> >
> > `items` and `x` refer to the same list, so the change is visible outside. `n = 100` only changes the local name `n`.
>
> **2. Fix it.** This crashes with `UnboundLocalError`.
>
> ```python
> count = 0
> def add():
>     count = count + 1
>     return count
>
> count = add()
> print(count)
> ```
>
> > [!success]- Answer
> > ```python
> > count = 0
> > def add(count):
> >     return count + 1
> >
> > count = add(count)
> > print(count)
> > ```
> >
> > Assigning inside made `count` local. Give it as an argument and return the new value.
>
> **3. Predict.** What does it print?
>
> ```python
> def f(a, *rest, **opts):
>     return len(rest) + len(opts)
>
> print(f(*[1, 2, 3], x=9))
> ```
>
> > [!success]- Answer
> > ```text
> > 3
> > ```
> >
> > The star gives 1, 2 and 3 as separate arguments. `a` takes 1, `rest` gets two, `opts` gets one.
>
> **4. Think.** Why is a recursive Fibonacci slow, and what single line speeds it up?
>
> > [!success]- Answer
> > It calculates the same numbers again and again. `@lru_cache(maxsize=None)` above the function saves each result.

## Stage 5 Classes and objects

> [!example] Mixed practice
>
> **1. Predict.** What does it print?
>
> ```python
> class Player:
>     team = "A"
>
>     def __init__(self, name):
>         self.name = name
>         self.scores = []
>
> p = Player("Ali")
> q = Player("Sara")
> p.scores.append(5)
> p.team = "B"
> print(q.scores, q.team, p.team)
> ```
>
> > [!success]- Answer
> > ```text
> > [] A B
> > ```
> >
> > `scores` is created in `__init__`, so each player has a separate list. `p.team = "B"` creates a new attribute in `p` only.
>
> **2. Fix it.** This crashes with `AttributeError: 'Truck' object has no attribute 'speed'`.
>
> ```python
> class Vehicle:
>     def __init__(self, speed):
>         self.speed = speed
>
> class Truck(Vehicle):
>     def __init__(self, speed, load):
>         self.load = load
>
> print(Truck(80, 500).speed)
> ```
>
> > [!success]- Answer
> > ```python
> > class Vehicle:
> >     def __init__(self, speed):
> >         self.speed = speed
> >
> > class Truck(Vehicle):
> >     def __init__(self, speed, load):
> >         super().__init__(speed)
> >         self.load = load
> >
> > print(Truck(80, 500).speed)
> > ```
> >
> > The child has its own `__init__`, so it must call the parent's.
>
> **3. Predict.** What does it print?
>
> ```python
> from dataclasses import dataclass
>
> @dataclass
> class Tag:
>     name: str
>
> class Label:
>     def __init__(self, name):
>         self.name = name
>
> print(Tag("x") == Tag("x"), Label("x") == Label("x"))
> ```
>
> > [!success]- Answer
> > ```text
> > True False
> > ```
> >
> > A dataclass gets an `__eq__` that compares the fields. A normal class only asks if it is the same object.
>
> **4. Think.** Choose: function, dictionary, dataclass, abstract class or composition? (a) Three databases that must all have a `search` method. (b) Convert Celsius to Fahrenheit. (c) A user with a name, an email and an age, inside your program. (d) A report service that uses a database.
>
> > [!success]- Answer
> > (a) Abstract class. (b) Function. (c) Dataclass. (d) Composition: the service has a database.

Up: [[M0.1 Python]]
