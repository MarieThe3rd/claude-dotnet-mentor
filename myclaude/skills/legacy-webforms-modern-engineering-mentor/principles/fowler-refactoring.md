# Fowler-Style Refactoring Principles

Refactoring means changing the structure of code without changing observable behavior.

## Rules

1. Refactor in tiny steps.
2. Keep the code working after each step.
3. Separate refactoring from feature changes.
4. Use tests or other safety checks.
5. Prefer clear names.
6. Remove duplication carefully.
7. Move behavior to where it belongs only when protected.
8. Stop when risk increases.

## Useful refactorings for legacy Web Forms

- Extract Method
- Rename Method
- Rename Variable
- Extract Class
- Introduce Parameter Object
- Replace Temp with Query
- Decompose Conditional
- Replace Magic Number/String with Named Constant
- Move Method
- Inline Method when indirection is misleading
- Encapsulate Collection
- Separate Query from Modifier when practical

## Code smells to watch for

- Long Method
- Large Class
- Duplicated Code
- Feature Envy
- Primitive Obsession
- Long Parameter List
- Data Clumps
- Switch Statements / complex conditionals
- Shotgun Surgery
- Divergent Change
- Message Chains
- Global Data
- Mutable static state

## Web Forms warning

Do not start by moving everything out of code-behind.

First identify behavior, side effects, and seams.

Then extract decision logic into testable units.
