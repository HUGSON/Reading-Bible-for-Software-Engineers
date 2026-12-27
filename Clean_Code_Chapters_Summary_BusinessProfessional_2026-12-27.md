# Clean Code — Chapter Brief on the chapters 2, 3, 4 and 6

**Course material:** *Clean Code* by Robert C. Martin
**Scope:** Chapter 2 — Meaningful Names · Chapter 3 — Functions · Chapter 4 — Comments · Chapter 6 — Objects and Data Structures 



---

## 1. Purpose

This brief summarizes the four assigned chapters of *Clean Code* and maps each chapter to the learning outcomes of the course. Use it as pre-reading orientation before studying the full chapters, and as a checklist in code reviews afterwards. Every rule cited below follows the same logic the book defends throughout: code is read far more often than it is written, so the primary cost of software is comprehension, and each practice in these chapters is designed to reduce that cost.

## 2. Chapter 2 — Meaningful Names 

### Explanation

Naming is the most frequent act in programming: every variable, function, class, argument, package, and file carries a name. Martin's argument is that a good name removes the need to reconstruct meaning from surrounding context or comments, because the name itself states the intent. The chapter prescribes: use intention-revealing names; avoid disinformation (never call something `accountList` unless it truly is a list); make meaningful distinctions instead of adding noise words such as `Data`, `Info`, or `a1`/`a2`; prefer pronounceable and searchable names; drop encodings and member prefixes; name classes as nouns and methods as verbs; keep one word per concept instead of mixing `fetch`, `retrieve`, and `get` for the same operation; draw vocabulary from both the solution domain (established computer-science terms) and the problem domain (business terms); and add meaningful context only where a bare name would be ambiguous.

### Summary

A name is clean when it needs no comment beside it. The chapter's rules reduce to one question for every reviewer: does this name clarify intent, or does it force the reader to guess? The expected learning outcome is the ability to judge and improve names systematically — the direct payoff is fewer comments, lower reading cost, and faster onboarding of new team members.

## 3. Chapter 3 — Functions

### Explanation

The first rule is size: functions should be small — rarely twenty lines, ideally two to four. Small size forces clarity, and it makes the second rule enforceable: a function does one thing, at one level of abstraction. Martin's working test is extraction — if you can pull another meaningful function out of a function, you should. Functions should read top-down like a narrative (the Stepdown Rule): each function calls functions from the next level of detail below. Further rules: long, descriptive names are acceptable when they remove the need for documentation; keep argument counts minimal (zero is ideal; avoid flag arguments that hide two behaviors in one function; avoid output arguments); write functions without side effects, because hidden temporal coupling is where bugs breed; separate commands (which change state) from queries (which answer questions); prefer exceptions to error codes so error handling does not clutter the main path, with `try`/`catch` extracted into their own functions; and apply DRY, since duplication is the primary breeding ground of inconsistency.

### Summary

Functions are the first line of modularization in almost every codebase. The expected learning outcome is procedural: given a long, complex function, the reader can decompose it into small, single-purpose functions that read like a story. The review checkpoints are concrete — one level of abstraction per function, no flags, no side effects, no duplicated logic.

## 4. Chapter 4 — Comments

### Explanation

Martin's position is deliberately blunt: "Comments are always failures." The claim is not that comments are never justified, but that the need for one usually means the code failed to express itself, and unlike code, comments are not executed, tested, or maintained — so they rot and drift from the truth they describe. The chapter catalogues the rare justified comments — legal notes, explanations of intent, clarifications, warnings of consequences, TODOs, amplification — against a long list of failures: redundant restatements of the code, noise, journal entries, banner markers, closing-brace markers, attributions and bylines, commented-out code (version control remembers it), HTML inside documentation comments, and nonlocal information the reader cannot act on. In almost every case the remedy is to rewrite the code rather than to explain it: extract a well-named function instead of writing a summary comment, choose a better name instead of adding a clarification, delete instead of keeping dead code alive in comments.

### Summary

When a comment feels necessary, the first response should be an attempt to make the code self-explanatory; write the comment only when the code genuinely cannot carry the meaning — for example, why a non-obvious decision was made. The expected learning outcome is the ability to classify any comment as justified or as a symptom of unclear code, and to convert most comments into code.

## 5. Chapter 6 — Objects and Data Structures

### Explanation

This chapter draws a hard line between two ways of organizing data. Objects hide their data behind abstractions and expose functions that operate on that data; data structures expose their data and contain no meaningful behavior. Neither is universally superior — they support opposite change strategies: procedural code over data structures makes it easy to add new operations without touching existing data types, while object-oriented code makes it easy to add new data types without touching existing functions. The developer's job is to know which kind of change the system is likely to face and to choose the form that makes that change cheap. The chapter adds the Law of Demeter: a method should call only methods of its own object, its parameters, objects it constructs, and its direct components — forbidding train wrecks such as `ctx.getUser().getAccount().debit(amount)` because they couple callers to implementation details. It also warns against hybrids — classes that are half object, half data structure — and describes DTOs as pure data containers whose place is at system boundaries such as serialization and database rows.

### Summary

The expected learning outcome is architectural judgment: the reader can decide how to organize data between classes and methods — when to encapsulate behind an interface and when a plain structure plus functions is the right tool — and can recognize violations in review: train-wreck call chains, exposure of raw internals, and hybrid classes.


