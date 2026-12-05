---
name: review-process
description: Review the implementation for a given user-flow, functionality, or feature.
disable-model-invocation: true
---

## Prepare

Understand the user-flow, data-flow deeply.
Read the whole repo specific style guide (if exists).

## Review

Check for:

- Functional bugs and regressions in the user and data flows.
- Violations of general UI and coding best practices.
- Violations of repo specific style guide (if exists).
- Security risks.

If you are not sure if a findings is based on a realistic use-case, mark it as uncertain.

Also check for these code smells:

- Mysterious Name — a function, variable, or type whose name doesn't reveal what it does or holds.
- Duplicated Code — the same logic shape appears in more than one hunk or file in the change.
- Feature Envy — a method that reaches into another object's data more than its own.
- Data Clumps — the same few fields or params keep traveling together (a type wanting to be born).
- Primitive Obsession — a primitive or string standing in for a domain concept that deserves its own type.
- Repeated Switches — the same switch/if-cascade on the same type recurs across the change.
- Shotgun Surgery — one logical change forces scattered edits across many files in the diff.
- Divergent Change — one file or module is edited for several unrelated reasons.
- Speculative Generality — abstraction, parameters, or hooks added for needs the spec doesn't have.
- Message Chains — long a.b().c().d() navigation the caller shouldn't depend on.
- Middle Man — a class or function that mostly just delegates onward.
- Refused Bequest — a subclass or implementer that ignores or overrides most of what it inherits.
- Inappropriate Intimacy — a module or abstraction that knows too much about another's private data.
- Entangled modules — modules that depend on each other, so changes ripple.
- Side effects — a function or module that changes state or mutates an object outside its own scope; hidden coupling.
- Significant file growth — a file increases in size significantly (e.g. 20% or 100+ lines), potentially indicating a violation of the Single Responsibility Principle.
- Workaround - code that is added to bypass a limitation or bug rather than addressing the root cause.

Create a concise hand-off document with all the remarks (but do not modify the code).

During the review, do NOT run:
- Frontend- or backend build
- ESLint
- tests
These verifications already have been done during implementation.
