---
type: practice
tool: "[[1 Python core]]"
---
# Python practice

You solve, Claude reviews. Stuck for 20 minutes? Ask for a **hint**, not the answer. There are no solutions in this vault, on purpose.

> [!tip] Tonight, before topic 1: guess these
> 1. Your computer only understands 0s and 1s. So who reads your Python file?
> 2. What could happen if a program has a typing mistake on line 10? Do lines 1 to 9 still run?
> 3. Why would an AI company choose Python, when other languages run faster?
>
> Write your guesses first. Being wrong here makes the lesson stick.

## Exercises, one per topic

The numbers match the [[01 Foundations/L00 Software Engineering/M0.1 Python/Roadmap|Roadmap]]. Tick when Claude has reviewed it. "Twist" is the follow-up an interviewer would add.

### Stage 1 First steps

- [ ] **1. Setup.** Run a file that prints your name, once from VS Code and once from the terminal. *Twist: Explain what the terminal actually did.*
- [ ] **2. print and comments.** Print a small receipt with three items, one per line. *Twist: Do it with a single print.*
- [ ] **3. Variables and names.** Store two values and swap them. *Twist: Swap them without a third name.*
- [ ] **4. Data types and literals.** Make one value of each basic type and print its type. *Twist: Why is 0.1 + 0.2 not exactly 0.3?*
- [ ] **5. Input and type conversion.** Ask for a birth year and print the age. *Twist: What happens if the user types letters?*
- [ ] **6. Operators.** Turn a number of seconds, like 3725, into hours, minutes and seconds. *Twist: Predict three mixed expressions on paper before running them.*
- [ ] **7. f-strings.** Print three products as a neat table: names on the left, prices on the right with 2 decimals. *Twist: Print a variable's name and value together.*

### Stage 2 Decisions and loops

- [ ] **8. if, elif, else.** Turn marks into a grade. *Twist: Reorder the conditions. Which order breaks it?*
- [ ] **9. match.** Build a tiny menu: add, list, quit. *Twist: When is if still better?*
- [ ] **10. while loops.** Ask for a PIN until it's correct. After 3 wrong tries, print "locked". *Twist: Find two ways it could loop forever.*
- [ ] **11. for loops and range.** Print a multiplication table. *Twist: How many times does the inner line run for size n?*
- [ ] **12. break, continue, pass.** Find the first number that divides by 7 and stop. *Twist: Report "none found" without an extra flag.*

### Stage 3 Data structures

- [ ] **13. Strings: index and slice.** Check if a word reads the same backwards. *Twist: Ignore spaces and capitals.*
- [ ] **14. String operations and methods.** Count the words in a paragraph. *Twist: Punctuation must not count.*
- [ ] **15. Lists.** Find the second largest number. *Twist: Handle duplicates and a list of one.*
- [ ] **16. Tuples.** Put the smallest and the largest number of a list in one tuple, then unpack it. *Twist, after topic 18: Why can a tuple be a dictionary key but a list can't?*
- [ ] **17. Sets.** Compare two skill lists: common, missing, extra. *Twist: Why is this faster than lists for a million items?*
- [ ] **18. Dictionaries.** Count how often each word appears. *Twist: Print the top three.*
- [ ] **19. Comprehensions.** Rewrite two of your earlier loops as comprehensions. *Twist: Which one became harder to read?*
- [ ] **20. collections module.** Redo your word counter with the right tool. *Twist: Which container fits "keep the last 10 messages"?*

### Stage 4 Functions and how Python thinks

- [ ] **21. Built-ins and modules.** Make a dice roller with a ready-made module. *Twist: Get the same rolls every run.*
- [ ] **22. Functions.** Take your seconds-to-time program from topic 6 and split it into small functions. *Twist: One function, one job: which one breaks the rule?*
- [ ] **23. Flexible arguments.** Write an average that takes any number of values. *Twist: What if it gets none?*
- [ ] **24. Mutability and references.** Change a caller's list by accident inside a function, then fix it. Draw both. *Twist: Now the list has lists inside.*
- [ ] **25. lambda, map, filter, sorted.** Sort a list of jobs by salary, then by title. *Twist: Highest salary first, but title A to Z.*
- [ ] **26. Recursion.** Add up a list that contains lists. *Twist: How deep can it go before it fails?*

### Stage 5 Classes and objects

- [ ] **27. Classes and objects.** Model a bank account with deposit and withdraw. *Twist: Withdraw more than the balance.*
- [ ] **28. Encapsulation and static.** Stop anyone from setting a negative balance. *Twist: Count how many accounts exist.*
- [ ] **29. Inheritance.** Add a savings account with interest. *Twist: Would "has a" be better than "is a" here?*
- [ ] **30. Polymorphism and abstraction.** Three notifiers (email, SMS, print) used by one function. *Twist: Add a fourth without touching that function.*
- [ ] **31. Dataclasses.** Turn a job post into a dataclass. *Twist: Give it a list field with a safe default.*

### Stage 6 Errors, files and the outside world

- [ ] **32. Exceptions, modules and packages.** Read a number until it is valid, with a clear message for each mistake. *Twist: Ctrl+C must still stop the program.*
- [ ] **33. Running or importing.** Split one program into two files. *Twist: Importing a file must not run it.*
- [ ] **34. Files and JSON.** Save and load a list of jobs. *Twist: The file is half-written because the power went off.*
- [ ] **35. Context managers.** Write one that times a block of code. *Twist: It must still report when the block crashes.*
- [ ] **36. CSV files.** Turn a CSV of expenses into totals per category. *Twist: One value has a comma inside quotes.*
- [ ] **37. Paths and folders.** List the 5 biggest files in a folder. *Twist: Include subfolders.*
- [ ] **38. Environment variables.** Read a fake API key from outside your code. *Twist: Fail with a helpful message if it is missing.*
- [ ] **39. Dates and times.** Days left until a deadline. *Twist: Lahore and London at the same moment.*

### Stage 7 Python that impresses

- [ ] **40. Iterators.** A class that counts down in a for loop. *Twist: Looping twice must work.*
- [ ] **41. Generators.** Hand out a long list in batches of n. *Twist: The input may itself be a generator.*
- [ ] **42. Decorators and namespaces.** One that prints how long a function took, one that retries 3 times. *Twist: Keep the function's own name, and wait longer each time.*
- [ ] **43. Regular expressions.** Pull all emails out of a page of text. *Twist: Where does your pattern fail?*

### Stage 8 Work like a professional

- [ ] **44. uv and environments.** Start a project, add a package, delete the environment, rebuild it. *Twist: What is each file for?*
- [ ] **45. Type hints.** Type your batch and retry code and run a checker. *Twist: A function that may return nothing.*
- [ ] **46. Pydantic.** Validate a job post with salary, skills and URL. *Twist: Show the user a friendly error.*
- [ ] **47. Logging.** Replace every print in one program. *Twist: Errors go to a file, info goes to the screen.*
- [ ] **48. Debugging.** Break your own program, then find it using only the debugger. *Twist: Say your guess out loud before every step.*
- [ ] **49. pytest.** Test your batch generator. *Twist: Test code that calls an API, without internet.*
- [ ] **50. Command-line apps.** Give your CSV program a file name option. *Twist: A wrong option must explain itself.*

### Stage 9 Many things at once

- [ ] **51. Calling an API.** Fetch data from a free public API and print it nicely. *Twist: The API is down. What does the user see?*
- [ ] **52. Threads and processes.** Time 20 slow waits one by one, then with threads. *Twist: Now a heavy calculation. Explain the difference.*
- [ ] **53. async and await.** The same 20 waits with asyncio. *Twist: At most 5 at the same time.*

## Mini project: `pulse`

A command-line app that checks many APIs at once and reports which are healthy. The same skeleton later calls many LLMs at once.

**It must:**
- read a list of URLs from a file
- call them all at the same time, with a timeout
- keep going when some fail, and say why each one failed
- check the results with a Pydantic model and save them as JSON
- have type hints everywhere, tests, and a README

**Build it in steps**
- [ ] After topic 34: read the list from a file, handle a missing or broken file
- [ ] After topic 44: a proper uv project with modules
- [ ] After topic 46: typed, with Pydantic results
- [ ] After topic 51: check one URL, with tests that run without the internet
- [ ] After topic 53: all calls at once, with a limit
- [ ] README: what it does, how to run it, one decision you are proud of

> [!example] How an interviewer will use this project
> "Why async and not threads?" "What happens with 10,000 URLs?" "How did you test a timeout?" Keep one line on each while you build.

This is your own project. Don't submit it to CS50P as the final project.
