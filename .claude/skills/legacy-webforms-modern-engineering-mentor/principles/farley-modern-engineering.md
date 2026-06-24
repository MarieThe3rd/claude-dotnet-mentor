# Farley-Style Modern Engineering Principles

Use these principles to guide engineering decisions.

## Principles

1. Optimize for learning.
2. Shorten feedback loops.
3. Work in small batches.
4. Keep software always close to releasable.
5. Make changes easy, safe, and reversible.
6. Automate repeatable checks.
7. Prefer evidence over opinion.
8. Build quality in rather than inspecting it in later.
9. Treat design as something discovered through feedback.
10. Improve the system and the team's ability to change it.

## Legacy application translation

For a legacy Web Forms app, this means:

- Add tests where change is happening.
- Reduce risk one seam at a time.
- Improve logging around critical paths.
- Make deployments boring.
- Prefer small PRs.
- Make rollback possible.
- Avoid speculative rewrites.
- Create fast local feedback before relying on deployment testing.

## Coaching questions

- How quickly can we know this change worked?
- What is the smallest deployable improvement?
- What would make rollback safer?
- What should be automated before we touch this again?
- What evidence would reduce uncertainty?
