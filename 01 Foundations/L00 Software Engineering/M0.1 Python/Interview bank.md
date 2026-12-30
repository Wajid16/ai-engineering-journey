---
type: interview-bank
tool: "[[1 Python core]]"
---
# Python interview bank

Say your answer **out loud in English** first, then open it. Under 90 seconds each. These are practice questions written for this tool, in the style big tech rounds use. They are not leaked questions. Starting from zero? Come back to each section after its stage in the Roadmap.

## First steps

> [!question]- Why should a function return a value instead of printing it?
> A returned value can be reused, tested and combined with other code. Printing locks it to the screen.
>
> **Then they ask:** What does a function without `return` give back? `None`.

> [!question]- Python is dynamically typed. Is it also strongly typed?
> Yes. Types belong to values and are checked while running, but Python won't quietly mix unrelated types: `"a" + 1` raises a `TypeError`.
>
> **Then they ask:** What does dynamic typing cost a big codebase? Some type bugs appear only at runtime, so teams add type hints and a checker.

> [!question]- What is short-circuit evaluation?
> `and` stops at the first false value and `or` at the first true one, so the right side may never run. That makes `user is not None and user.active` safe.
>
> **Then they ask:** When does `value or default` cause a bug? When `0`, `""` or `False` is a real answer.

> [!question]- Why is `0.1 + 0.2` not exactly `0.3`?
> Floats are stored in binary, and most decimal fractions have no exact binary form, so tiny errors appear.
>
> **Then they ask:** What do you do about money? Use `Decimal` or whole cents. To compare floats, use `math.isclose`.

## Core Python

> [!question]- Why is a dictionary lookup fast, and when is it not?
> The key is hashed, and the hash points almost straight to its slot, so lookup is O(1) on average. Many collisions can push it to O(n) in the worst case.
>
> **Then they ask:** Why can't a list be a key? Because it can change, so its hash could not stay the same.

> [!question]- What is the difference between `is` and `==`?
> `==` asks if the values are equal. `is` asks if both names point to the same object. Use `is` for `None`.
>
> **Then they ask:** Why does `is` sometimes seem to work for small numbers? CPython reuses some small objects. That is an implementation detail, so never rely on it.

> [!question]- What goes wrong with a list as a default argument?
> The default is created once, when the function is defined. Every call that uses it shares the same list, so data leaks between calls. Use `None` and create the list inside.
>
> **Then they ask:** Where would this hurt in a web API? One user's data could show up in another user's request.

> [!question]- Shallow copy or deep copy?
> A shallow copy makes a new outer container, but the inner objects are shared. A deep copy copies the inner ones too, which costs time and memory.
>
> **Then they ask:** When is neither right? When you can avoid changing shared data in the first place.

## Loops, containers and functions

> [!question]- List, tuple, set or dictionary: how do you choose?
> List for ordered things that change. Tuple for a fixed record. Set for uniqueness and fast "is it in there?". Dictionary to look things up by key.
>
> **Then they ask:** What does `x in items` cost in each? O(n) for a list or tuple, O(1) on average for a set or dictionary.

> [!question]- How does Python decide which variable a name means?
> It looks in this order: local, enclosing function, global, built-in. The first match wins.
>
> **Then they ask:** Why do you sometimes get `UnboundLocalError`? Assigning to a name anywhere in a function makes it local in all of it, so reading it earlier fails.

> [!question]- Does Python pass by value or by reference?
> It passes a reference to the object. Changing the object shows outside the function. Giving the name a new value doesn't.
>
> **Then they ask:** How do you protect the caller's list? Work on a copy, or return a new list.

> [!question]- What does memoization fix, and what does it cost?
> It saves answers so the same call is never computed twice. It costs memory, and it only suits functions that always give the same answer for the same input.
>
> **Then they ask:** What goes wrong with an unlimited cache in a server? Memory keeps growing, so set a limit.

## Classes and objects

> [!question]- When do you write a class, and when is a function enough?
> A class when data and behaviour belong together, or when something must be remembered between calls. A function when input goes in and a result comes out.
>
> **Then they ask:** What is a sign that a class was not needed? It has only `__init__` and one method.

> [!question]- What is the difference between a class attribute and an instance attribute?
> A class attribute exists once and all objects share it. An instance attribute belongs to one object. Python looks in the object first, then in the class.
>
> **Then they ask:** What goes wrong with a list as a class attribute? All objects change the same list, so data from one appears in another.

> [!question]- What is the difference between `@classmethod` and `@staticmethod`?
> A class method receives the class as `cls`, so it is good for a second way to create objects. A static method receives neither the object nor the class. It is a helper function inside the class.
>
> **Then they ask:** Why return `cls(...)` and not the class name? Then a child class gets an object of its own type.

> [!question]- Composition or inheritance: how do you decide?
> Inheritance when "is a" is really true and the child works everywhere the parent works. Composition when one object only uses another. If I am not sure, I choose composition, because parts are easier to replace and test.
>
> **Then they ask:** How does this help you test an LLM app? I give the app a fake model from outside, so tests are fast, free and always give the same result.

> [!question]- What is duck typing, and when do you prefer an abstract class?
> With duck typing, any object with the right methods works. An abstract class finds a missing method earlier, when the object is created. I use it when several people write classes for the same interface.
>
> **Then they ask:** Is there something between the two? Yes, `typing.Protocol`: no common parent, but a type checker can check the methods.

> [!question]- You define `__eq__` in a class. Why can you no longer put its objects in a set?
> Python removes the default `__hash__`, because equal objects must have equal hashes. I add a `__hash__` that uses the same fields, or use a frozen dataclass.
>
> **Then they ask:** Why must those fields not change? The hash would change too, and Python would look for the object in the wrong place.

## Errors and files

> [!question]- When do `else` and `finally` run in a `try` block?
> `else` runs only if no exception happened. `finally` runs either way, so it is for cleanup.
>
> **Then they ask:** What if `finally` contains a `return`? It replaces the original result and even swallows the exception.

> [!question]- Why is a bare `except:` dangerous?
> It also catches Ctrl+C and system exit, and it hides real bugs. Catch the narrowest error you can handle, and let the rest fail loudly.
>
> **Then they ask:** Where is a broad catch acceptable? At the edge of a program, such as a request handler, where you log it and return a clean error.

> [!question]- What does `with` give you?
> Guaranteed cleanup. The object's enter step runs first, and its exit step runs even if the block crashes. Files, locks and database connections use it.
>
> **Then they ask:** Can it hide an exception? Yes, if the exit method returns a true value.

> [!question]- JSON or pickle?
> JSON for anything shared: readable, works in any language, only simple types. Pickle handles Python objects, but loading an untrusted pickle can run code on your machine.
>
> **Then they ask:** Why does that matter in AI? Some model files are pickles, so loading a stranger's model is a security decision.

## Iterators, generators, decorators

> [!question]- Iterable or iterator?
> An iterable can give you an iterator. An iterator remembers its position and hands out the next item until it is used up. A list is an iterable, not an iterator.
>
> **Then they ask:** Why does a second loop over a generator print nothing? It was already used up.

> [!question]- When would you use a generator instead of a list?
> When data is large, endless, or arrives slowly. It produces one item at a time, so memory stays flat.
>
> **Then they ask:** Where do you see this in AI apps? Streaming tokens from an LLM to the screen.

> [!question]- Explain a decorator to a junior.
> It takes a function and returns a new one that adds something around it, such as timing, retries or a login check, without touching the original code.
>
> **Then they ask:** What breaks if you forget `functools.wraps`? The function loses its own name and docstring, which hurts debugging and tools that read them.

## Types, tests, tooling

> [!question]- Do type hints stop wrong types at runtime?
> No. Python ignores them when running. A type checker reads them before you run, and Pydantic uses them to validate real data.
>
> **Then they ask:** So where do you validate? At the edges: API input, files, and LLM output. Inside, trust your types.

> [!question]- How do you test code that calls an LLM or another API?
> Keep your logic separate from the call, and replace the call with a fake in unit tests. Test timeouts and bad replies too. Keep a few real calls in a separate, slower suite.
>
> **Then they ask:** What does a fake not catch? The provider changing its behaviour, which is why evals and integration tests exist.

> [!question]- Why commit a lock file?
> It pins the exact version of every dependency, so your laptop, CI and production run the same thing.
>
> **Then they ask:** What is the cost? You must update it on purpose, especially for security fixes.

## The Hard 5 (this is check 9)

Tell Claude "grill me on Python" when you finish the topics. You pass at 4 of 5.

> [!question]- You must make 1,000 LLM calls. Threads, processes or async?
> The work is waiting on the network, so async or threads both fit. Async handles many waits cheaply in one thread. Limit how many run at once, set timeouts, and retry only temporary errors with growing, slightly random waits. Say the provider's rate limit is the real ceiling.
>
> **Then they ask:** The job crashes at call 700. How do you avoid paying for the first 700 again?

> [!question]- What is the GIL, and when does it hurt you?
> In standard CPython, a lock lets one thread run Python code at a time. Waiting on network or disk releases it, so threads still help there. Heavy pure-Python calculation does not speed up; use processes or libraries that do the work outside Python. Newer versions also offer a build without the GIL.
>
> **Then they ask:** NumPy is fast even with the GIL. Why?

> [!question]- One slow line made your whole async server freeze. Why?
> Async tasks take turns in one thread and only switch at an `await`. A normal blocking call never gives the turn back, so everyone waits. Use an async library, or move the blocking work to a thread.
>
> **Then they ask:** How would you find that line in production?

> [!question]- Your service's memory grows every hour until it dies. Investigate.
> First confirm it with a graph, and see if it follows traffic. Then compare memory snapshots over time to find what is growing. Usual suspects: a cache with no limit, a growing global list, whole files loaded at once, references kept by old tasks. Fix, then prove it with the same graph.
>
> **Then they ask:** You need it stable tonight, before you know the cause. What do you do?

> [!question]- Here is 200 lines of Python you have never seen, with a failing test. Talk me through it.
> Read the test first: what should happen? Run it and read the traceback from the bottom. Follow the data from the input to the failure, say each guess out loud, and check it before changing anything. Make the smallest fix, rerun everything, then name what test was missing.
>
> **Then they ask:** An AI assistant suggests a fix that passes. How do you decide whether to accept it?
