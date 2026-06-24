# Claude Legacy Web Forms Mentor Pack

This zip contains a complete `.claude/` folder for mentoring developers on legacy .NET Framework Web Forms applications.

It is designed around three complementary influences:

- David Farley: modern software engineering, fast feedback, small batches, releasable software, continuous delivery.
- Martin Fowler: disciplined refactoring, code smells, behavior-preserving transformations, clear naming, design improvement.
- Michael Feathers: characterization tests, seams, dependency breaking, sprout/wrap techniques, working safely with legacy code.

The goal is not to make Claude write all the code.

The goal is to make Claude act as a mentor that helps developers:
- understand existing behavior
- identify side effects
- add characterization tests
- find seams
- refactor in small safe steps
- review PRs with evidence
- make legacy systems more stable, testable, maintainable, and releasable

## Folder structure

```text
.claude/
  agents/
    legacy-webforms-mentor.md
    pr-review-mentor.md
    characterization-test-mentor.md

  skills/
    legacy-webforms-modern-engineering-mentor/
      SKILL.md
      principles/
      workflows/
      checklists/
      prompts/
      templates/
      examples/
```

## Example use

```text
Use the legacy-webforms-mentor agent.
I have a 2400-line Web Forms method that validates, calls an API, saves to the database, logs, and sends email.
Help me identify characterization tests and seams before refactoring.
```

```text
Use the pr-review-mentor agent.
Review this PR for a legacy Web Forms app.
Focus on behavior, side effects, testing evidence, rollback risk, and whether the developer understood the AI-generated code.
```
