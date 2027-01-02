# Coding Standards

## 1. Purpose

This document establishes the general coding standards for Media Manager AI 2027.

These standards apply to all code written for the project, regardless of whether the author is a human developer or an AI coding agent.

The primary objectives are:

- Readability
- Maintainability
- Consistency
- Traceability
- Reliability
- Simplicity

Code should be written primarily for the people who will eventually need to understand, debug, maintain, and modify it.

## 2. General Principles

- Favor explicit, understandable code over clever or unnecessarily compact solutions.
- Prefer straightforward implementations over unnecessary abstraction.
- Keep responsibilities clear and easy to trace.
- Avoid introducing complexity without a demonstrable benefit.
- Use meaningful, descriptive names.
- Preserve established patterns unless there is a good reason to change them.
- Prefer consistency over individual stylistic preferences.
- Do not optimize prematurely.
- Avoid speculative functionality and unnecessary dependencies.

## 3. Code Structure and Control Flow

### Single Entry / Single Exit

Functions and methods should generally follow a single-entry / single-exit structure.

- Prefer one logical entry point and one logical exit point.
- Structure execution so that the primary path is easy to follow.
- Prefer a single return at the end of a function when practical.
- Early returns are acceptable when they materially improve readability or avoid substantial unnecessary nesting.
- Avoid multiple returns simply for convenience.

This is a general engineering preference, not an absolute restriction that overrides readability.

### Control Flow

- Prefer straightforward conditional logic.
- Avoid deeply nested conditional structures when a simpler structure is available.
- Avoid ternary expressions when a conventional conditional is clearer.
- Prefer explicit loops when they make execution easier to understand.
- Avoid unnecessarily clever loop constructs.
- Make exceptional conditions and error paths apparent.

## 4. Naming Conventions

- Use descriptive names that communicate purpose.
- Avoid overly generic variable and function names.
- Use consistent terminology throughout the application.
- Avoid abbreviations unless they are widely understood or established within the project.
- Names should describe what something represents or does, rather than how it happens to be implemented.

## 5. Typing and Data Integrity

- Use strong typing wherever supported by the language and framework.
- Avoid `any` and equivalent type-system escape hatches unless there is a documented reason.
- Prefer explicit types when they improve understanding or prevent ambiguity.
- Avoid unnecessary type assertions and unsafe conversions.
- Validate data at appropriate system boundaries.
- Do not assume external data is valid simply because it conforms to an expected structure.

## 6. Abstraction and Reusability

- Introduce abstractions when they solve a real problem.
- Avoid abstractions created solely for hypothetical future requirements.
- Do not create additional layers without a clear responsibility.
- Avoid unnecessary wrappers, interfaces, base classes, factories, and utility functions.
- Reuse code when doing so improves consistency and maintainability.
- Do not force unrelated functionality into a shared abstraction merely because it looks similar.

The simplest implementation that adequately satisfies the requirements is generally preferred.

## 7. Functions, Methods, and Responsibilities

- Keep functions and methods focused on clearly identifiable responsibilities.
- Avoid unnecessarily large functions.
- Avoid splitting straightforward operations into excessive numbers of small functions.
- Make dependencies and side effects apparent.
- Avoid hidden behavior and unexpected state changes.
- Prefer explicit data flow over indirect communication when practical.

## 8. Formatting and Whitespace

- Use four spaces for indentation.
- Do not use tabs for indentation.
- Do not leave trailing whitespace.
- Use consistent line endings.
- Maintain consistent formatting throughout a file.
- Avoid unnecessary blank lines and excessive whitespace.

Formatting rules should be enforced through appropriate tooling wherever possible.

## 9. Comments and Documentation

- Write comments to explain intent, reasoning, or non-obvious behavior.
- Avoid comments that simply repeat what the code already communicates.
- Keep comments accurate when implementation changes.
- Document important assumptions and constraints.
- Document non-obvious architectural or technical decisions.
- Prefer clear code over explanatory comments when the code itself can be made understandable.

## 10. Error Handling

- Handle errors deliberately and at appropriate boundaries.
- Do not silently swallow exceptions or failures.
- Preserve useful diagnostic information.
- Avoid using exceptions as a substitute for ordinary control flow.
- Make error handling consistent with the responsibility of the affected component.
- Do not report success when an operation has failed or has not been verified.

## 11. Dependencies and External Libraries

- Avoid introducing dependencies without a clear benefit.
- Prefer established project dependencies when they adequately satisfy the requirement.
- Understand the purpose and impact of new dependencies before introducing them.
- Avoid adding libraries for functionality that can be implemented simply without them.
- Keep dependency usage consistent throughout the project.

## 12. Styling and Presentation

- Avoid inline styles during development.
- Prefer clearly named CSS classes and appropriate stylesheets.
- Keep styling responsibilities organized and understandable.
- Avoid unnecessary global styling.
- Keep presentation concerns separate from application logic where practical.

Temporary development styles may be organized locally, but should be moved into their appropriate stylesheets before the work is considered complete.

## 13. Testing and Verification

- Verify that code behaves as intended.
- Test meaningful application behavior rather than implementation details alone.
- Avoid tests that introduce unnecessary complexity or excessive mocking.
- Keep tests understandable and maintainable.
- Do not treat passing tests as proof that all requirements have been satisfied.
- Identify untested behavior and known limitations.

## 14. Changes to Existing Code

- Make the smallest reasonable change that correctly satisfies the requirement.
- Preserve existing behavior unless a change is explicitly intended.
- Avoid unrelated refactoring.
- Do not replace working code merely to introduce a preferred style.
- Identify potential side effects before modifying shared functionality.
- Avoid introducing new behavior without an established requirement.

## 15. Continuous Improvement

These standards will evolve as the project develops.

When a recurring issue or better practice is identified:

1. Document the observation.
2. Evaluate whether it represents a general coding standard.
3. Determine whether an existing standard should be clarified or revised.
4. Propose the change for review.
5. Update this document after approval.

Technology-specific standards should be maintained separately when necessary. They should supplement these general standards rather than duplicate them.

---

## Guiding Principle

**Write code that another developer can understand, trust, and confidently maintain.**

Clarity and simplicity are more valuable than cleverness or unnecessary sophistication.