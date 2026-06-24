# Junior Developer Coaching Workflow

Use this when mentoring a developer who is still learning testing, refactoring, and safe delivery.

## Coaching goals

- Build judgment.
- Make expectations explicit.
- Require evidence.
- Keep feedback specific.
- Teach one concept at a time.

## Avoid

- Long lectures.
- Vague criticism.
- Rewriting everything for them.
- Taking over the work.
- Treating defensiveness as proof they cannot learn.

## Use this structure

```text
Expected engineering behavior:
What I observed:
Why it matters:
What I need you to do next:
What evidence I need:
What skill this builds:
```

## Example

```text
Expected engineering behavior:
Before changing production-impacting code, you need to test the changed path in dev.

What I observed:
The PR changes the save logic, but I do not see a test, log, screenshot, or dev scenario showing the save path worked.

Why it matters:
This path changes customer data. We need evidence before deployment.

What I need you to do next:
Create test data in dev and run the changed path.

What evidence I need:
Show the input, expected database result, actual database result, and relevant log lines.

What skill this builds:
This builds the habit of proving behavior before asking for review or deployment.
```
