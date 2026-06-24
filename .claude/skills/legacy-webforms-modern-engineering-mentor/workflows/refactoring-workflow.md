# Safe Refactoring Workflow

Use this for Martin Fowler-style behavior-preserving refactoring.

## Before refactoring

Confirm:

- What behavior must not change?
- What test or observation protects it?
- What is the exact smell?
- What is the smallest refactoring?
- How will we verify after the change?

## Refactoring loop

1. Make one tiny change.
2. Run tests.
3. Commit if green.
4. Repeat.

## Commit discipline

Separate commits:

- characterization test
- mechanical refactoring
- behavior change
- cleanup
- logging/observability

Do not combine these unless the change is truly trivial.

## Safe early refactorings

- Rename local variables
- Extract method
- Extract constant
- Decompose conditional
- Introduce small wrapper
- Move pure logic to a new class
- Replace comments with named methods
- Remove dead code only with evidence

## Dangerous early refactorings

Avoid these until protected:

- Replacing data access strategy
- Rewriting event flow
- Changing page lifecycle behavior
- Moving Session/ViewState logic blindly
- Converting to async
- Replacing Web Forms controls
- Changing SQL
- Changing transaction boundaries
